# Cangjie-ArkTS Interoperability

**NOTE:** The ArkTS interoperability feature is experimental. It is supported only for the OHOS target, requires the `--experimental` compiler option, and may change in future releases.

To ensure compatibility with the HarmonyOS application ecosystem, Cangjie supports bidirectional interoperability with ArkTS:

- **Calling ArkTS from Cangjie**: On the Cangjie side, write top-level declarations that carry both the `@ArkTS` annotation and the `foreign` modifier for existing functions, classes, interfaces, enums, and global variables in ArkTS modules (that is, `foreign` declarations), and then call them like Cangjie functions.
- **Calling Cangjie from ArkTS**: On the Cangjie side, annotate a top-level `public` function with `@ArkTS` (a non-`foreign` declaration), compile it into a dynamic library, and let ArkTS import and call it.

## Core Concepts

### Annotations and Declaration Forms

`@ArkTS` is a built-in compiler annotation used to mark interoperability declarations. It has two uses:

- Together with the `foreign` modifier, it modifies top-level `class`, `interface`, `enum`, and `func` declarations, indicating declarations that already exist on the ArkTS side. These are `foreign` declarations.
- Without the `foreign` modifier, it modifies a top-level `public` declaration, indicating a declaration defined in Cangjie that ArkTS can call. These are non-`foreign` declarations. Only a parameterless function with an explicit `Unit` return type can currently be exported as an entry. For details, see [Calling Cangjie from ArkTS](#calling-cangjie-from-arkts).

`@ArkTS` can modify a single declaration or a `foreign` block. The constraints are as follows:

- The same declaration cannot be annotated with `@ArkTS` more than once.
- The same option cannot appear more than once in one `@ArkTS` annotation.
- A declaration annotated with `@ArkTS` cannot be extended by `extend`.
- `@ArkTS` can only be used on top-level declarations. `@ArkTS` on local or member declarations, and extending a declaration annotated with `@ArkTS`, are invalid declarations.
- `foreign` declarations and their members do not support type inference and must have explicit types. Their visibility must not be `private`.
- A `foreign class` must not have the `sealed` modifier or user-defined generic parameters, and a `foreign` declaration must not have the `unsafe` modifier.

When `@ArkTS` modifies a `foreign` block, the block options are merged into every declaration in the block option by option, and a declaration-level value wins when the same option appears on both.

### Interoperability Types

ArkTS-compatible types include:

- `@ArkTS` `foreign class`, `foreign interface`, and `foreign enum` declarations and their wrapper types.
- Cangjie types that can map to ArkTS primitive types: `Int8`, `Int16`, `Int32`, `Int64`, `UInt8`, `UInt16`, `UInt32`, `UInt64`, `Float16`, `Float32`, `Float64`, `BigInt`, `Rune`, `Bool`, `Unit`, `Nothing`, and `String`. `Nothing` is used only in return positions: using it as a parameter type (including inside an `Array` or tuple in a parameter position) reports a "not supported" diagnostic, while return positions are not subject to that restriction, so nested return types such as `Array<Nothing>` and `(Int32, Nothing)` may be declared and the generated code follows the never contract. `Option<Nothing>` is not accepted.
- `Option<T>`, `Array<T>`, tuples with at least two elements, and `type` aliases of these types, where every type argument must be an ArkTS-compatible type.

Even if its parameter and return types satisfy the constraints, the Cangjie function type `(T1, ..., Tn) -> R` itself is not an ArkTS-compatible type and cannot cross the boundary.

## Using ArkTS from Cangjie

To call ArkTS from Cangjie, write the corresponding `foreign` declarations by hand for the declarations in the ArkTS module; the compiler then generates the conversion glue code from them. The rest of this section first introduces the `@ArkTS` options and then describes the declarations by kind.

### The @ArkTS Annotation and Options

`@ArkTS` accepts four optional options in the syntax `@ArkTS[option: value, ...]`. Their meanings and constraints are as follows:

| Option | Value | Purpose | Constraint |
|--------|-------|---------|------------|
| `module` | String | Specifies the ArkTS module that contains the declaration | Only for `foreign` declarations; when omitted, the `package` name of the Cangjie package is used; must be non-empty; the value must be resolvable by the module loader: a system module name (such as `@ohos.hilog` or `@kit.ArkUI`), a `lib*.so` dynamic-library name, or a module path relative to the application module (such as `entry/src/main/ets/utils`, without the extension); `./`, `../`, `/`-rooted absolute paths, drive-letter paths and UNC paths are refused, and the value must not contain `\` |
| `foreignName` | String | Specifies the actual name of the declaration on the ArkTS side | Only applies to `foreign` declarations; must be non-empty; use `"default"` when mapping an ArkTS default export; use `@ForeignName` to rename members |
| `namespace` | String | Specifies the namespace path that contains the declaration | Must be non-empty; nested levels are given in dot-separated form, such as `"a.b"` |
| `globalVar` | Boolean | Specifies whether a `foreign func` maps an ArkTS global variable | Defaults to `false`; when `true`, it can only be used on a parameterless `foreign func` |

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
package utils

import arkts.lang.*

// Select the ArkTS module path with `module` (relative to the application module,
// without the extension); omit it to use the package name
@ArkTS[module: "entry/src/main/ets/utils"]
public foreign func formatDate(timestamp: Float64, locale!: Option<String> = None): String

// Bind a differently named ArkTS declaration with `foreignName`
@ArkTS[module: "entry/src/main/ets/models", foreignName: "$Person"]
public foreign class Person {
    public mut prop name: String
}

// Add a namespace path with `namespace`
@ArkTS[module: "entry/src/main/ets/utils", namespace: "text"]
public foreign func trim(input: String): String

// Read an ArkTS global variable with `globalVar`
@ArkTS[module: "entry/src/main/ets/config", globalVar: true]
public foreign func VERSION(): String
```

### Declaring Foreign Functions

`foreign func` maps an ArkTS top-level function. In addition to the general constraints in [Annotations and Declaration Forms](#annotations-and-declaration-forms), it must satisfy the following:

- It has no function body, must not be generic, and must not have the `const` modifier.
- Named parameters must have default values, and their types must be `Option<T>`.
- Parameters and return types must be ArkTS-compatible types.

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
@ArkTS
public foreign func add(a: Float64, b: Float64): Float64

@ArkTS
public foreign func findUser(id: Float64): Option<String>
```

An ArkTS optional parameter maps to a Cangjie named parameter with a default value, `x!: Option<T> = None`. When the function has a rest parameter, or the function it maps to has `open` semantics on the Cangjie side, an optional parameter can only map to a positional parameter without a default value, `x: Option<T>`. Use the `@RestParam` annotation for rest parameters; see [Member and Function Annotations](#member-and-function-annotations).

### Declaring Foreign Classes

`foreign class` maps an ArkTS top-level class. It must satisfy the following:

- The parent type must be an `@ArkTS` class or interface, and there is at most one parent class.
- Constructors and member functions must not have a function body; member functions must declare an explicit return type; member properties must not provide a `getter`/`setter`.
- Member signatures must be ArkTS-compatible types, and member visibility must not be `private`.
- Primary constructors, static initializers, member variables, finalizers, `const` functions, and operator overloads other than the index operator are not allowed.

ArkTS class members map to `foreign class` members as follows:

| ArkTS Member | Cangjie Member |
|--------------|----------------|
| `constructor(a: T)` | `init(a: T')` |
| `x: T` | `open mut prop x: T'` |
| `readonly x: T` | `open prop x: T'` |
| `get x(): T` / `set x(v: T)` | `open mut prop x: T'` |
| `set x(v: T)` | `@WriteOnly open mut prop x: T'` |
| `x(a: T): R` | `open func x(a: T'): R'` |
| `[k: K]: V` | `open operator func[](k: K'): Option<V'>` and `open operator func[](k: K', value!: V'): Unit` |

The `open` modifier on the members in the table is not required: ArkTS class members are always overridable, so on the Cangjie side you decide whether to add `open` according to whether the member needs to be overridden in a subclass. When `open` semantics are needed, the `foreign class` carrying the member must also be declared `open` or `abstract`; otherwise the `open` is ignored.

Static fields, accessors, and member functions follow the rules for the corresponding instance members and take the `static` modifier. A `foreign class` may omit `init`; such a class cannot be constructed from Cangjie but can still receive and use instances created on the ArkTS side.

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
import arkts.lang.*

@ArkTS[module: "entry/src/main/ets/models"]
public foreign open class Person {
    public init(name: String, age: Float64)
    public mut prop name: String
    public prop age: Float64
    public open func sayHi(): String
}
```

### Declaring Foreign Interfaces

`foreign interface` maps an ArkTS `interface` as well as object types. It must satisfy the following:

- The parent type must carry the `@ArkTS` annotation; static member declarations and `mut func` members are not allowed.
- Member functions must not carry a default implementation; member properties must not provide a `getter`/`setter`.
- Operator overloads other than the call and index operators are not allowed.

Instance members map as follows:

| ArkTS Member | Cangjie Member |
|--------------|----------------|
| `x: T` | `mut prop x: T'` |
| `readonly x: T` | `prop x: T'` |
| `x(a: T): R` | `func x(a: T'): R'` |
| `[k: K]: V` | `operator func[](k: K'): Option<V'>` and `operator func[](k: K', value!: V'): Unit` |
| `(a: T): R` | `operator func()(a: T'): R'` |

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
import arkts.lang.*

@ArkTS[module: "entry/src/main/ets/models"]
public foreign interface IPerson {
    mut prop name: String
    mut prop age: Float64
    func sayHi(): String
}

@ArkTS[module: "entry/src/main/ets/math"]
public foreign interface Comparator {
    operator func()(a: Float64, b: Float64): Float64
}
```

### Declaring Foreign Enums

`foreign enum` maps an ArkTS `enum`, `const enum`, and non-nullable union types. It must satisfy the following:

- Declaring super interfaces is not allowed.
- Constructors must not have associated values and must not include the non-exhaustive constructor `...` (a `foreign enum` generated from a non-nullable union type is not subject to the associated-value restriction; its constructors with parameters are the associated-value carriers).
- Member declarations other than constructors are not allowed.
- ArkTS member values must be determinable as constant expressions at compile time.

ArkTS enum members map to Cangjie enum constructors, with the initial value given by the `@RawValue` annotation:

- Numeric members may omit `@RawValue`: when the first member omits it, the value is 0, and each subsequent omitted member takes the previous numeric member's value plus 1. Explicit and omitted values can be mixed.
- String members must include `@RawValue`.
- Numeric and string members can appear in the same `foreign enum`.
- Boolean literals are used only for mapping non-nullable union types.

An omitted member value can only continue the increment between numeric members: an omitted value after a string or boolean member cannot be determined, and the compiler reports an error.

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
@ArkTS
public foreign enum Status {
    | @RawValue[0] Idle
    | Busy
    | @RawValue["failed"] Failed
}
```

In the example above, `Busy` omits `@RawValue`, so its value is incremented from the previous numeric member, that is, 1.

### Reading ArkTS Global Variables

ArkTS `export const`, `export let`, and `export var` map to a parameterless `foreign func` with the `globalVar: true` option. The declaration must declare an explicit return type, and the return type must be an ArkTS-compatible type. `globalVar: true` does not change the call form or function type on the Cangjie side.

Each call to a variable-form `foreign func` reads the current value of the ArkTS variable and does not cache the result.

The result depends on the return type:

- With an `Option<T>` return type, a missing target export, a value of `undefined`, and a value of `null` all yield `None`, and no `ForeignRuntimeException` is thrown; these cases cannot be told apart. When a `namespace` is declared, a missing namespace path still throws that exception.
- With any other return type, a missing target export throws `ForeignRuntimeException`. A `Nothing` return type whose target returns throws it as well.

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
@ArkTS[module: "entry/src/main/ets/config", globalVar: true]
public foreign func VERSION(): String

func printVersion(): Unit {
    println(VERSION())
}
```

### Member and Function Annotations

`@ForeignName` applies to member properties and member functions and accepts a string literal that specifies the member's actual name on the ArkTS side. Use this annotation when a class member name is not a valid Cangjie identifier or must differ from the ArkTS-side name.

`@WriteOnly` applies to a `mut prop` member property of a `foreign class` and indicates that the property is write-only. A property with this annotation can only be the target of an assignment expression; all other operations report a compile error. Member properties mapped from `set x(v: T)` all carry this annotation.

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
import arkts.lang.*

@ArkTS[module: "entry/src/main/ets/models"]
public foreign class Account {
    @ForeignName["user_name"]
    public mut prop userName: String

    @WriteOnly
    public mut prop password: String
}
```

`@RestParam` applies to the last positional parameter of an `@ArkTS foreign` declaration (a top-level function, a class or interface member, or a constructor) and indicates that the parameter maps to an ArkTS rest parameter. The annotated parameter type must be `Array<T>`, and each function can be annotated at most once. The annotation does not change how the declaration is called on the Cangjie side: when the last parameter type is `Array<T>`, arguments can be passed one by one with variadic syntax or as an array directly.

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
@ArkTS
public foreign func sumAll(@RestParam nums: Array<Float64>): Float64

func sum(): Float64 {
    sumAll(1.0, 2.0, 3.0)
}
```

### Declaration Mapping

ArkTS declarations map to Cangjie `foreign` declarations as follows:

| ArkTS Declaration | Cangjie Declaration |
|-------------------|---------------------|
| `function foo` | `@ArkTS foreign func foo` |
| `class A` | `@ArkTS foreign class A` |
| `interface A` | `@ArkTS foreign interface A` |
| `enum A` | `@ArkTS foreign enum A` |
| `let A` / `var A` / `const A` | `@ArkTS[globalVar: true] foreign func A()` |

When the declaration names differ, use the `foreignName` option or the `@ForeignName` annotation to give the ArkTS-side name. When the declaration is inside a namespace, use the `namespace` option to give the namespace path.

## Calling Cangjie from ArkTS

For a non-`foreign` declaration defined in Cangjie, the compiler generates module registration and type conversion glue code. Only the function entry is currently supported, and ArkTS needs a handwritten declaration file to provide the signature it calls.

### Defining the Exported Function

A non-`foreign` declaration is defined in Cangjie, has a function body, and supports type inference. Only declarations with the `public` modifier are exported to ArkTS.

The exported declaration must satisfy the following:

- It must be a top-level `public` function.
- The function must be parameterless and declare an explicit `Unit` return type.

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
@ArkTS
public func welcome(): Unit {
    println("Hello from Cangjie")
}
```

## Exceptions

Runtime failures across the boundary fall into two categories:

- When the type or value of a cross-boundary value cannot be converted, `std.core`'s `ExternConversionException` is thrown. `std.core` is imported implicitly by the compiler, so this type needs no explicit import. The exception message distinguishes "type mismatch" from "invalid value" (integer out of range, non-integer value for an integer type, invalid code point, and so on) and gives the expected type and the actual type or value.
- When ArkTS throws an exception, when a target member or variable does not exist, or when the declared return type is `Nothing` and the target returns, `ForeignRuntimeException` is thrown; the interoperability library's own external error code `34300002` is converted to this exception as well. This type is provided by the `arkts.lang` package, so catching it requires `import arkts.lang.*` in the source file.

> **NOTE:**
>
> On OpenHarmony, `ExternConversionException` is provided by a standard library built with the ArkTS interop condition (`arkts_interop=on`). With a standard library built without it, the compiler reports `sema_arkts_foreign_runtime_unavailable` when generating conversion code.

A module loading failure belongs to neither category: the `BusinessException` raised by `requireArkModule` (for example `34300006` when the module name does not exist) happens before any conversion and is rethrown as is, so neither `catch` below handles it.

When a Cangjie exception crosses the boundary into ArkTS, the interoperability library wraps it as an ArkTS-side error whose `message` contains the Cangjie exception type and information.

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
import arkts.lang.*

// module takes the ArkTS-side module path without an extension; a bare name only resolves against the system module whitelist
@ArkTS[module: "entry/src/main/ets/utils"]
public foreign func parseNumber(text: String): Int32

func safeParse(text: String): Option<Int32> {
    try {
        Some(parseNumber(text))
    } catch (e: ExternConversionException) {
        println("conversion failed: ${e}")
        None
    } catch (e: ForeignRuntimeException) {
        println("ArkTS call failed: ${e}")
        None
    }
}
```

## Compilation and Building

Compiling code that contains `@ArkTS` declarations requires the `--experimental` feature and an OHOS compilation target.

Beyond the compile-time switch, running the application also needs a matching system API level. Calling ArkTS from Cangjie loads the ArkTS module through `JSContext.requireArkModule`, which is available from API 23 onward, so an application that only calls ArkTS must target API 23 or later. Entries that are only exported for ArkTS to call are not subject to this limit: the export direction uses `JSModule.registerFunc`, which is available from API 22 onward.

It also requires an SDK whose compiler was built with the ArkTS interoperability capability. That capability is decided at compiler build time by the `CANGJIE_ENABLE_ARKTS_INTEROP` switch and is off by default; a compiler built without it treats `@ArkTS` and the other annotations as ordinary macro names even with `--experimental` and an OHOS target, so it cannot compile interoperability declarations. Use the compiler shipped with the HarmonyOS SDK, which has the capability enabled.

The compiler and the standard library are separate switches. Building the standard library also requires the ArkTS interop condition (for example `--build-args "--cfg=arkts_interop=on"`). Otherwise `std.core` does not provide `ExternConversionException`, and the generated `@ArkTS` conversion code is rejected with `sema_arkts_foreign_runtime_unavailable`. Both are required for the interoperability declarations to compile completely on OHOS.

The capability depends on two language support packages, `arkts.lang` and `cj_arkts_context_v1`, which must be provided along with the project:

```shell
git clone https://gitcode.com/Cangjie-TPC/Cangjie_ArkTS_Interop_Usabiliy
```

The repository provides both packages as CJPM dynamic modules. The build produces the two directories `modules/arkts` and `modules/cj_arkts_context_v1`, each holding a `.cjo` and a dynamic library; see its README for how to build them.

Building is not the whole story: both modules must also be wired into this project's compilation, or `import arkts.lang.*` cannot find the package:

- With `cjc` directly, point `--import-path` at `modules/`, point `-L` at the two library directories, and add `-l arkts.lang` and `-l cj_arkts_context_v1` to link them. `-L` only adds a search path; the libraries themselves are linked by `-l`. The generated code references `cj_arkts_context_v1` symbols, so that library must be linked even when the source file never imports it.
- With cjpm, register `bin-dependencies`' `path-option` per target in `cjpm.toml`; cjpm derives both the import path and the link from it.

When ArkTS calls Cangjie, the entry must be compiled into a dynamic library, so also pass `--output-type=dylib` to select the output type and `-o` to name the artifact:

```shell
cjc --experimental --target=aarch64-linux-ohos --output-type=dylib \
    --import-path <support-package-dir>/modules \
    -L <support-package-dir>/modules/arkts \
    -L <support-package-dir>/modules/cj_arkts_context_v1 \
    -l arkts.lang -l cj_arkts_context_v1 \
    interop.cj -o libinterop.so
```

`--import-path` resolves the `.cjo` lookup, while `-L` and `-l` resolve the link-time lookup. Both are compile-time configuration, independent of packaging the `.so` files into the HAP.

`cjc` builds an executable by default (`--output-type` defaults to `exe`); without `dylib` no `.so` is produced and ArkTS cannot import it.

When building with cjpm, configure `--experimental`, the dynamic-library output type, and the support-package paths, and specify the OHOS target at build time:

```toml
[package]
  compile-option = "--experimental"
  output-type = "dynamic"

[target.aarch64-linux-ohos.bin-dependencies]
  path-option = ["<support-package-dir>/modules/arkts", "<support-package-dir>/modules/cj_arkts_context_v1"]
```

```shell
cjpm build --target=aarch64-linux-ohos
```

`bin-dependencies` is registered per target, and the directories in `path-option` provide the `.cjo` files and the libraries; cjpm configures both the import path and the link path from them. `output-type` takes one of `executable`, `static`, or `dynamic` and defaults to `executable`; only `dynamic` produces a dynamic library.

A `.so` produced by `cjc` alone also has to be packaged as a native library of the application module before ArkTS can load it. Configure the Cangjie build in the module's `build-profile.json5` so that the build collects the products:

```json5
// entry/build-profile.json5
{
  "buildOption": {
    "cangjieOptions": { "path": "./cjpm.toml", "abiFilters": ["arm64-v8a"] }
  }
}
```

With `output-type` set to `dynamic` in `cjpm.toml`, `lib{package}.so` is packaged with the HAP under `libs/<architecture>/`.

The support packages' own shared libraries must be packaged as well: copy `libarkts.so`, `libarkts.lang.so` and `libcj_arkts_context_v1.so` into the owning module's `libs/<architecture>/` for each architecture, packaging each library exactly once. Only one copy of `libcj_arkts_context_v1.so` may exist in the whole application, and every consumer must resolve to that same copy.

## Example

The following is a complete example of bidirectional interoperability. ArkTS provides the module being called, placed in the application module's `ets` directory. The example covers both directions, so its build configuration must target an API level of at least 23; see the previous section for the reason:

```typescript
// entry/src/main/ets/utils.ts
export function formatDate(timestamp: number, locale?: string): string {
    return new Date(timestamp).toLocaleString(locale)
}

export const VERSION: string = "1.0.0"
```

The `module` option takes the module path relative to the application module, without the extension, not a bare file name for a local module: a single-segment name is accepted only for a system module name or a `lib*.so` dynamic library name, so a local module declared that way fails at run time with `34300006`. Because only Cangjie loads this file at run time, it must also be registered as a runtime-only source in `build-profile.json5` so that it ships with the application:

```json5
// entry/build-profile.json5
{
  "buildOption": {
    "arkOptions": {
      "runtimeOnly": { "sources": ["./src/main/ets/utils.ts"] }
    }
  }
}
```

The Cangjie side both declares calls to the ArkTS functions and global variable and exports a minimal entry for ArkTS to call:

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
// interop.cj
package interop

import arkts.lang.*

@ArkTS[module: "entry/src/main/ets/utils"]
public foreign func formatDate(timestamp: Float64, locale!: Option<String> = None): String

@ArkTS[module: "entry/src/main/ets/utils", globalVar: true]
public foreign func VERSION(): String

// A minimal non-foreign entry exported to ArkTS.
@ArkTS
public func welcome(): Unit {
    println("Hello from Cangjie, ArkTS " + VERSION())
}
```

Write the declaration file and package descriptor for the exported entry so that ArkTS can import it:

```typescript
// src/main/cangjie/types/libinterop/Index.d.ts
export declare function welcome(): void
```

```json5
// src/main/cangjie/types/libinterop/oh-package.json5
{
  "name": "libinterop.so",
  "types": "./Index.d.ts",
  "version": "1.0.0",
  "description": ""
}
```

Also register this local package in the module-level `oh-package.json5` `dependencies`, so that ArkTS resolves `libinterop.so` to the declaration file above:

```json5
// entry/oh-package.json5
{
  "dependencies": {
    "libinterop.so": "file:src/main/cangjie/types/libinterop"
  }
}
```

ArkTS imports the module that corresponds to the Cangjie dynamic library and calls it:

```typescript
// Index.ets
import { welcome } from 'libinterop.so'

welcome()
```
