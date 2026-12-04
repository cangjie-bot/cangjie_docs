# 仓颉-ArkTS 互操作

> **注意**：
>
> ArkTS 互操作特性为实验特性，仅支持 OHOS 目标，编译时需要开启 `--experimental` 选项，并且未来可能发生变化。

为了兼容 HarmonyOS 应用生态，仓颉支持与 ArkTS 双向互操作：

- **仓颉调用 ArkTS**：在仓颉侧为 ArkTS 模块中已有的函数、类、接口、枚举与全局变量手写带 `@ArkTS` 注解与 `foreign` 修饰符的顶层声明（`foreign` 声明），之后像调用仓颉函数一样调用它们。
- **ArkTS 调用仓颉**：在仓颉侧的 `public` 顶层函数上加 `@ArkTS` 注解（非 `foreign` 声明），编译为动态库后由 ArkTS 导入调用。

## 核心概念

### 注解与声明形式

`@ArkTS` 是编译器内置注解，用于标记互操作声明，有两种用法：

- 与 `foreign` 修饰符一起修饰 `class`、`interface`、`enum`、`func` 顶层声明，表示 ArkTS 侧已存在的声明，即 `foreign` 声明。
- 修饰不带 `foreign` 修饰符的顶层 `public` 声明，表示定义在仓颉侧、可被 ArkTS 调用的声明，即非 `foreign` 声明。目前只有无参、显式返回 `Unit` 的函数可以作为入口导出，详见[在 ArkTS 侧调用仓颉](#在-arkts-侧调用仓颉)。

`@ArkTS` 既可修饰单条声明，也可修饰 `foreign` 块。约束如下：

- 同一个声明不允许多次标注 `@ArkTS`。
- 同一 `@ArkTS` 注解中不允许多次给出同一选项的值。
- 带 `@ArkTS` 的声明不能被 `extend` 扩展。
- `@ArkTS` 只能用于顶层声明；局部声明、成员声明上的 `@ArkTS`，以及 `extend` 一个 `@ArkTS` 声明均为非法声明。
- `foreign` 声明及其成员不支持类型推断，必须显式标注类型；可见性不得为 `private`。
- `foreign class` 不允许带 `sealed` 修饰符，也不允许带用户泛型；`foreign` 声明不允许带 `unsafe` 修饰符。

修饰 `foreign` 块时，块级选项按选项逐个合并到块内每条声明；同一选项同时出现在块级与声明级时以声明级为准。

### 互操作类型

ArkTS 兼容类型包括：

- 带 `@ArkTS` 的 `foreign class`、`foreign interface`、`foreign enum` 声明及其包装类型。
- 可与 ArkTS 原始类型映射的仓颉类型：`Int8`、`Int16`、`Int32`、`Int64`、`UInt8`、`UInt16`、`UInt32`、`UInt64`、`Float16`、`Float32`、`Float64`、`BigInt`、`Rune`、`Bool`、`Unit`、`Nothing`、`String`。`Nothing` 只用于返回位置：用作参数类型，或出现在参数的 `Array`、元组等嵌套位置时报“不支持”诊断。返回位置不受此限制，`Array<Nothing>`、`(Int32, Nothing)` 这类嵌套返回类型可以声明，生成代码按 never 合同处理；`Option<Nothing>` 不被接受。
- `Option<T>`、`Array<T>`、元素个数大于等于 2 的元组，以及上述类型的 `type` 别名，其中各类型参数均需为 ArkTS 兼容类型。

仓颉的函数类型 `(T1, ..., Tn) -> R` 即使入参与返回类型都满足约束，函数类型本身也不是 ArkTS 兼容类型，不能跨边界传递。

## 在仓颉侧使用 ArkTS

在仓颉侧调用 ArkTS，需要为 ArkTS 模块中的声明手写对应的 `foreign` 声明，再由编译器据此生成转换胶水代码。下面先介绍 `@ArkTS` 的选项，再按声明种类说明写法。

### @ArkTS 注解与选项

`@ArkTS` 接受四个可选选项，语法为 `@ArkTS[option: value, ...]`。各选项的含义与约束如下：

| 选项 | 取值 | 作用 | 约束 |
|------|------|------|------|
| `module` | 字符串 | 指定声明所在的 ArkTS 模块 | 仅用于 `foreign` 声明；省略时取声明所在仓颉包的 `package` 名；非空；取值须能被模块加载器解析：系统模块名（如 `@ohos.hilog`、`@kit.ArkUI`）、`lib*.so` 形式的动态库名，或相对应用模块的模块路径（如 `entry/src/main/ets/utils`，不含扩展名）；不接受 `./`、`../`、以 `/` 开头的绝对路径、盘符路径与 UNC 路径，也不能包含 `\` |
| `foreignName` | 字符串 | 指定声明在 ArkTS 侧的实际名称 | 仅对 `foreign` 声明生效；非空；映射 ArkTS 默认导出时取 `"default"`；成员改名使用 `@ForeignName` |
| `namespace` | 字符串 | 指定声明所在的命名空间路径 | 非空；多层嵌套以点分形式给出，例如 `"a.b"` |
| `globalVar` | 布尔 | 指定 `foreign func` 是否映射 ArkTS 全局变量 | 默认 `false`；取 `true` 时仅用于无参 `foreign func` |

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
package utils

import arkts.lang.*

// 用 `module` 指定 ArkTS 模块路径（相对应用模块，不含扩展名）；
// 省略时取声明所在仓颉包的包名
@ArkTS[module: "entry/src/main/ets/utils"]
public foreign func formatDate(timestamp: Float64, locale!: Option<String> = None): String

// 用 `foreignName` 绑定名称不同的 ArkTS 声明
@ArkTS[module: "entry/src/main/ets/models", foreignName: "$Person"]
public foreign class Person {
    public mut prop name: String
}

// 用 `namespace` 添加命名空间路径
@ArkTS[module: "entry/src/main/ets/utils", namespace: "text"]
public foreign func trim(input: String): String

// 用 `globalVar` 读取 ArkTS 全局变量
@ArkTS[module: "entry/src/main/ets/config", globalVar: true]
public foreign func VERSION(): String
```

### 声明 foreign 函数

`foreign func` 映射 ArkTS 的顶层函数。除[注解与声明形式](#注解与声明形式)中的通用约束外，还需要满足：

- 无函数体；不允许带泛型；不允许带 `const` 修饰符。
- 命名参数必须包含默认值，类型必须是 `Option<T>`。
- 参数和返回类型必须是 ArkTS 兼容类型。

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
@ArkTS
public foreign func add(a: Float64, b: Float64): Float64

@ArkTS
public foreign func findUser(id: Float64): Option<String>
```

ArkTS 的可选参数映射为仓颉侧带默认值的命名参数 `x!: Option<T> = None`。当函数带剩余参数或映射到仓颉侧的函数具有 `open` 语义时，可选参数只能映射为无默认值的非命名参数 `x: Option<T>`。剩余参数使用 `@RestParam` 注解，见[成员与函数注解](#成员与函数注解)。

### 声明 foreign 类

`foreign class` 映射 ArkTS 的顶层类。需要满足：

- 父类型必须是带 `@ArkTS` 注解的类或接口，至多有一个父类。
- 构造器、成员函数不能有函数体；成员函数必须显式标注返回类型；成员属性不能提供 `getter`/`setter`。
- 成员声明的签名必须是 ArkTS 兼容类型，成员可见性不得为 `private`。
- 不允许出现主构造函数、静态初始化器、成员变量、终结器、`const` 函数，以及索引操作符以外的操作符重载函数。

ArkTS 类的成员到 `foreign class` 成员的映射如下：

| ArkTS 成员 | 仓颉成员 |
|-----------|---------|
| `constructor(a: T)` | `init(a: T')` |
| `x: T` | `open mut prop x: T'` |
| `readonly x: T` | `open prop x: T'` |
| `get x(): T` / `set x(v: T)` | `open mut prop x: T'` |
| `set x(v: T)` | `@WriteOnly open mut prop x: T'` |
| `x(a: T): R` | `open func x(a: T'): R'` |
| `[k: K]: V` | `open operator func[](k: K'): Option<V'>` 与 `open operator func[](k: K', value!: V'): Unit` |

表中成员上的 `open` 不是必需修饰符：ArkTS 类的成员总是可覆写，仓颉侧按是否需要在子类中重写该成员决定是否加 `open`。需要 `open` 语义时，承载成员的 `foreign class` 也必须声明为 `open` 或 `abstract`，否则 `open` 会被忽略。

静态字段、访问器与成员函数按对应实例成员的规则映射，并加 `static` 修饰符。`foreign class` 可以不声明 `init`，此时该类不能从仓颉侧构造，但仍可接收和使用 ArkTS 侧创建的实例。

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

### 声明 foreign 接口

`foreign interface` 映射 ArkTS 的 `interface` 以及对象类型。需要满足：

- 父类型必须带 `@ArkTS` 注解；禁止出现静态成员声明与 `mut func` 成员；
- 成员函数不能带默认实现；成员属性不能提供 `getter`/`setter`；
- 禁止出现调用和索引操作符以外的操作符重载函数。

实例成员的映射规则如下：

| ArkTS 成员 | 仓颉成员 |
|-----------|---------|
| `x: T` | `mut prop x: T'` |
| `readonly x: T` | `prop x: T'` |
| `x(a: T): R` | `func x(a: T'): R'` |
| `[k: K]: V` | `operator func[](k: K'): Option<V'>` 与 `operator func[](k: K', value!: V'): Unit` |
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

### 声明 foreign 枚举

`foreign enum` 映射 ArkTS 的 `enum`、`const enum` 以及非可空联合类型。需要满足：

- 不允许声明超接口；
- 构造器不能有关联值，也不能包含非穷尽构造器 `...`（由非可空联合类型映射生成的 `foreign enum` 不受关联值限制，其带参构造器即关联值载体）；
- 不允许出现构造器以外的成员声明；
- ArkTS 成员值必须能在编译期确定为常量表达式。

ArkTS 枚举成员映射为仓颉枚举构造器，初始值通过 `@RawValue` 注解给出：

- 数值成员可以省略 `@RawValue`：首个成员省略时取 0，其后每个省略成员取前一数值成员的值加 1，显式值与省略值可以混用；
- 字符串成员必须包含 `@RawValue`；
- 数值成员与字符串成员可以出现在同一个 `foreign enum` 中；
- 布尔字面量仅用于非可空联合类型的映射。

省略的成员值只能在数值成员之间连续递增：字符串或布尔成员之后的省略值无法确定，编译期报错。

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

上例中 `Busy` 省略 `@RawValue`，其值由前一个数值成员递增得到，即 1。

### 读取 ArkTS 全局变量

ArkTS 的 `export const`、`export let`、`export var` 映射为带 `globalVar: true` 选项、无参的 `foreign func`。该声明需要显式标注返回类型，返回类型必须是 ArkTS 兼容类型，`globalVar: true` 不改变仓颉侧的调用形式与函数类型。

每次调用变量形式的 `foreign func` 都读取 ArkTS 变量的当前值，不缓存结果。

读取结果的处理取决于返回类型：

- 返回类型为 `Option<T>` 时，目标导出缺失、值为 `undefined` 或 `null` 都返回 `None`，不抛 `ForeignRuntimeException`，这几种情况无法区分。声明了 `namespace` 时，namespace 路径本身缺失仍抛该异常。
- 返回类型不是 `Option<T>` 时，目标导出缺失抛 `ForeignRuntimeException`。返回类型为 `Nothing` 且目标返回时同样抛出。

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
@ArkTS[module: "entry/src/main/ets/config", globalVar: true]
public foreign func VERSION(): String

func printVersion(): Unit {
    println(VERSION())
}
```

### 成员与函数注解

`@ForeignName` 用于成员属性与成员函数，接受一个字符串字面量，指定该成员在 ArkTS 侧的实际名称。类的成员名若不是合法仓颉标识符，或需要与 ArkTS 侧名称不同，使用该注解。

`@WriteOnly` 用于 `foreign class` 的 `mut prop` 成员属性，表示该属性具有只写语义。带该注解的属性仅允许作为赋值表达式的赋值目标，其余操作均报编译错误。由 `set x(v: T)` 映射得到的成员属性均带该注解。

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

`@RestParam` 用于 `@ArkTS foreign` 声明（顶层函数、类与接口成员、构造器）的最后一个非命名参数，表示该参数映射为 ArkTS 侧的剩余参数。修饰的参数类型必须是 `Array<T>`，每个函数至多标注一次。该注解不改变仓颉侧的调用方式：末位形参类型为 `Array<T>`，既可以按变长参数语法逐个传入实参，也可以直接传入数组。

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
@ArkTS
public foreign func sumAll(@RestParam nums: Array<Float64>): Float64

func sum(): Float64 {
    sumAll(1.0, 2.0, 3.0)
}
```

### 声明映射

由 ArkTS 声明到仓颉 `foreign` 声明的映射如下：

| ArkTS 声明 | 仓颉声明 |
|-----------|---------|
| `function foo` | `@ArkTS foreign func foo` |
| `class A` | `@ArkTS foreign class A` |
| `interface A` | `@ArkTS foreign interface A` |
| `enum A` | `@ArkTS foreign enum A` |
| `let A` / `var A` / `const A` | `@ArkTS[globalVar: true] foreign func A()` |

声明名不同时，用 `foreignName` 选项或 `@ForeignName` 注解给出 ArkTS 侧名称；声明位于命名空间时，用 `namespace` 选项给出命名空间路径。

## 在 ArkTS 侧调用仓颉

在仓颉侧定义的非 `foreign` 声明由编译器生成模块注册与类型转换胶水代码。当前只支持函数入口，ArkTS 侧调用它所需的签名需要手写声明文件提供。

### 定义导出函数

非 `foreign` 声明定义在仓颉侧，有函数体，支持类型推断。只有带 `public` 修饰的声明导出到 ArkTS。

导出声明需满足：

- 声明必须是顶层 `public` 函数。
- 函数必须无参数，并显式声明 `Unit` 返回类型。

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
@ArkTS
public func welcome(): Unit {
    println("Hello from Cangjie")
}
```

## 异常

跨边界的运行时失败分为两类：

- 跨边界值的类型或取值无法转换时，抛出 `std.core` 的 `ExternConversionException`。`std.core` 由编译器隐式导入，因此该类型无需显式 import。异常信息区分“类型不匹配”与“取值非法”（整数越界、整型收到非整数值、非法码点等），并给出期望类型与实际的类型或值。
- ArkTS 侧抛出异常、目标成员或变量不存在、声明返回类型为 `Nothing` 且目标返回时，抛出 `ForeignRuntimeException`；互操作库自身的外部错误码 `34300002` 同样转换为该异常。该类型由 `arkts.lang` 包提供，捕获它需要在源文件中 `import arkts.lang.*`。

> **注意**：
>
> 在 OpenHarmony 上，`ExternConversionException` 由启用了 ArkTS 互操作构建条件（`arkts_interop=on`）的标准库提供；使用未启用该条件的标准库时，编译器生成转换代码会报 `sema_arkts_foreign_runtime_unavailable`。

模块加载失败不属于上述两类：`requireArkModule` 抛出的 `BusinessException`（如模块名不存在时的 `34300006`）在转换之前就发生，会原样抛出，不会被下面两个 `catch` 捕获。

仓颉侧抛出的异常跨边界传入 ArkTS 侧时，由互操作库包装为 ArkTS 侧的错误，`message` 含仓颉异常类型与信息。

<!-- compile -->
<!-- cfg="--experimental" -->

```cangjie
import arkts.lang.*

// module 取 ArkTS 侧模块路径，不含扩展名；裸名只对系统模块白名单有效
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

## 编译与构建

编译含 `@ArkTS` 声明的代码需要开启 `--experimental` 实验特性，且编译目标必须是 OHOS。

除编译开关外，运行应用还需要对应的系统 API 级别。仓颉调用 ArkTS 时，加载 ArkTS 模块依赖 `JSContext.requireArkModule`，该接口从 API 23 开始提供。因此只要用到调用 ArkTS 的方向，应用的 API 级别就不能低于 23。只导出供 ArkTS 调用的入口不受此限制：导出方向使用 `JSModule.registerFunc`，该接口从 API 22 开始提供。

此外还需要使用启用了 ArkTS 互操作能力的 SDK。该能力在构建编译器时通过 `CANGJIE_ENABLE_ARKTS_INTEROP` 开关决定，默认关闭；未启用该能力的编译器即使收到 `--experimental` 和 OHOS 目标，也只会把 `@ArkTS` 等注解当作普通宏名，无法编译互操作声明。请使用随 HarmonyOS SDK 提供的、已开启该能力的编译器。

编译器和标准库是两个独立的开关。构建标准库时还需要开启 ArkTS 互操作构建条件（例如 `--build-args "--cfg=arkts_interop=on"`）；否则 `std.core` 不提供 `ExternConversionException`，生成的 `@ArkTS` 转换代码会被拒绝并报 `sema_arkts_foreign_runtime_unavailable`。两者都开启后，OHOS 上的互操作声明才能完整编译。

该能力依赖两个语言支撑包 `arkts.lang` 与 `cj_arkts_context_v1`，需随工程一同提供：

```shell
git clone https://gitcode.com/Cangjie-TPC/Cangjie_ArkTS_Interop_Usabiliy
```

该仓库以 CJPM 动态模块形式提供这两个包。构建产物为 `modules/arkts` 与 `modules/cj_arkts_context_v1` 两个目录，各含 `.cjo` 与动态库，构建方法见仓库 README。

构建之外，还要把这两个模块接入本工程的编译，否则 `import arkts.lang.*` 找不到包：

- 直接调用 `cjc` 时，用 `--import-path` 指向 `modules/`，用 `-L` 指向两个库目录，再加 `-l arkts.lang`、`-l cj_arkts_context_v1` 建立链接。`-L` 只添加搜索路径，库本身要靠 `-l` 链接。生成的代码会引用 `cj_arkts_context_v1` 的符号，所以即使源文件没有 import 它也要链接。
- 用 cjpm 时，在 `cjpm.toml` 中按目标登记 `bin-dependencies` 的 `path-option`，导入路径与链接都由 cjpm 配置。

ArkTS 调用仓颉时，入口必须编译为动态库，因此还要用 `--output-type=dylib` 指定输出类型，并用 `-o` 指定产物名：

```shell
cjc --experimental --target=aarch64-linux-ohos --output-type=dylib \
    --import-path <支撑包目录>/modules \
    -L <支撑包目录>/modules/arkts -L <支撑包目录>/modules/cj_arkts_context_v1 \
    -l arkts.lang -l cj_arkts_context_v1 \
    interop.cj -o libinterop.so
```

`--import-path` 解决 `.cjo` 的查找，`-L` 与 `-l` 解决链接期的库查找。两者都是编译期配置，与把 `.so` 打包进 HAP 的步骤相互独立。

`cjc` 默认按可执行程序编译（`--output-type` 默认为 `exe`），不指定 `dylib` 时不会生成 `.so`，ArkTS 侧也就无法导入。

用 cjpm 构建时，需要同时配置 `--experimental`、动态库输出类型、支撑包路径，并在构建时指定 OHOS 目标：

```toml
[package]
  compile-option = "--experimental"
  output-type = "dynamic"

[target.aarch64-linux-ohos.bin-dependencies]
  path-option = ["<支撑包目录>/modules/arkts", "<支撑包目录>/modules/cj_arkts_context_v1"]
```

```shell
cjpm build --target=aarch64-linux-ohos
```

`bin-dependencies` 按目标登记，`path-option` 中的目录提供 `.cjo` 与库，cjpm 会据此同时配置导入路径与链接路径。`output-type` 取 `executable`、`static`、`dynamic` 之一，默认是 `executable`；只有设为 `dynamic` 才会产出动态库。

用 `cjc` 单独产出 `.so` 后，还需把它打包进应用模块的原生库，ArkTS 侧才能加载。在模块的 `build-profile.json5` 中配置仓颉构建，由构建流程收集产物：

```json5
// entry/build-profile.json5
{
  "buildOption": {
    "cangjieOptions": { "path": "./cjpm.toml", "abiFilters": ["arm64-v8a"] }
  }
}
```

其中 `cjpm.toml` 的 `output-type` 设为 `dynamic`，构建时 `lib{包名}.so` 会随 HAP 一同打包到 `libs/<架构>/` 下。

支撑包自身的动态库同样要打包：`arkts.lang` 与 `cj_arkts_context_v1` 产出的 `libarkts.so`、`libarkts.lang.so`、`libcj_arkts_context_v1.so` 需按架构复制到所属模块的 `libs/<架构>/` 下，并各自只打包一份。`libcj_arkts_context_v1.so` 在整个应用内只能存在一份，所有使用方须解析到同一份副本。

## 示例

下面是一个双向互操作的完整示例。ArkTS 侧提供被调用的模块，放在应用模块的 `ets` 目录下。示例同时包含两个方向，因此编译配置的 API 级别不能低于 23，原因见上一节：

```typescript
// entry/src/main/ets/utils.ts
export function formatDate(timestamp: number, locale?: string): string {
    return new Date(timestamp).toLocaleString(locale)
}

export const VERSION: string = "1.0.0"
```

`module` 选项要写成模块路径（相对应用模块，不含扩展名），不能只写本地模块的裸文件名：单段名称只接受系统模块名与 `lib*.so` 形式的动态库名，本地模块用裸名会在运行时报 `34300006`。该文件只被仓颉在运行时加载，因此还要在 `build-profile.json5` 里登记为运行时依赖，否则不会随应用一起打包：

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

仓颉侧既声明调用 ArkTS 侧的函数与全局变量，也导出一个供 ArkTS 调用的最小入口：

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

// 导出给 ArkTS 的最小非 foreign 入口。
@ArkTS
public func welcome(): Unit {
    println("Hello from Cangjie, ArkTS " + VERSION())
}
```

为导出的入口手写声明文件与包描述，供 ArkTS 导入：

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

同时在模块级 `oh-package.json5` 的 `dependencies` 中登记这个本地包，ArkTS 侧才能把 `libinterop.so` 解析到上面的声明文件：

```json5
// entry/oh-package.json5
{
  "dependencies": {
    "libinterop.so": "file:src/main/cangjie/types/libinterop"
  }
}
```

ArkTS 侧导入仓颉动态库对应的模块并调用：

```typescript
// Index.ets
import { welcome } from 'libinterop.so'

welcome()
```
