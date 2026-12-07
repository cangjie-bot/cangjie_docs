<!--Del_sink-->

# local mode 的使用规则

> **说明：**
>
> local mode 是实验特性。本节示例都按开启 local mode 编写，编译时需要加上 `--experimental --enable-local-mode` 编译选项，参见[开启 local mode](./modal_overview.md#开启-local-mode)。

本节介绍 local mode 的编译期约束。

## 赋值、返回与逃逸

赋值时，除了数据类型相容，还需要满足值的 mode 与生命周期要求。

`Copyable` 是用于标识可按值复制、并在不同 mode 间转换的类型的接口。数值、`Bool`、`Rune` 等类型已经实现了该接口，例如下面的 `Int64` 值可以从 `@ local!` 复制为 `@ ~local`，然后返回。完整规则见 [Copyable 与 demode](./copyable_and_demode.md)。

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func count(): Int64 {
    let n: Int64 @ local! = 42
    let m: Int64 = n // OK，Int64 是 Copyable 类型
    return n + m
}

main() {
    println(count())
}
```

执行结果为：

```text
84
```

以下赋值规则针对非 `Copyable` 类型。

`@ local!` 的值分为外部和内部两类：

- **外部 local!**（external）：函数的 `@ local!` 参数，以及通过它访问到的成员、元组元素和 `VArray` 元素。它们由调用者创建，属于调用者的 local region。
- **内部 local!**（internal）：在当前函数中创建的 `@ local!` 值，属于当前函数的 local region，函数返回时就会释放。

区分二者是为了避免生命周期较长的对象引用生命周期较短的对象：调用者的对象在当前函数返回后可能仍被使用，不能把本函数内创建的 local 对象保存到它的成员中。

在 exclave 之外，非 `Copyable` 类型的外部 local! 不能直接作为实参继续传给其他函数，即使形参是 `@ local?`。这是子类型关系之外的调用约束。

例如，`f` 接收到的外部 local! 参数 `p` 属于 `f` 的调用者。如果允许 `f` 直接把 `p` 传给 `g` 的 `@ local!` 形参，`g` 会把它视为属于直接调用者 `f` 的 local region。此时，`g` 在 exclave 中新建对象并保存到 `p` 的成员里，新对象会分配在 `f` 的 local region，而 `p` 实际属于更外层的调用者。`f` 返回后，`p` 的成员就会引用已释放的对象。

只需读取时，可以先把外部值赋给一个 `@ local?` 局部变量，再传给 `@ local?` 形参；此后对该引用的操作受 `@ local?` 限制，例如不能通过它给非 `Copyable` 成员赋值。需要在调用者的 region 中操作时，使用 exclave。完整示例见[传递 @ local! 参数](#传递--local-参数)。

### 变量的初始化和整体赋值

对于 `var x: T @ mode`，整体赋值 `x = value` 的规则如下。`let` 变量初始化时也需要满足相同的 mode 要求，但初始化后不能再次赋值。

| 目标变量的 mode 及赋值位置 | 可以赋入的值 |
|---|---|
| `@ ~local` | 只能是 `@ ~local` |
| `@ local!` | 只能是 `@ local!`，而且目标和值必须同为内部或同为外部 |
| `@ local?`，在定义该变量的函数或 lambda 内初始化或赋值 | 可以是 `@ ~local`、`@ local!` 或 `@ local?` |
| `@ local?`，在捕获该变量的 lambda 或嵌套函数内部赋值 | 只能是 `@ ~local` |

对于被捕获的、非 `Copyable` 类型的 `@ local?` 变量，在捕获它的 lambda 或嵌套函数内部给它赋值时，只能赋 `@ ~local` 值。不能给它赋一个在该函数中创建的 local 值，否则闭包返回后该变量可能仍引用已释放的对象。`Copyable` 类型的变量不受这条赋值限制。

声明为 `@ local!` 的局部变量总是内部 local!，因此外部 local!（`Copyable` 类型除外）不能用来初始化 `@ local!` 局部变量。需要在局部变量中保留对外部值的引用时，可以把该变量声明为 `@ local?`，示例见[传递 @ local! 参数](#传递--local-参数)。

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func keep(s: String @ local!) {
    let alias: String @ local! = s // Error，不能用外部 local! 初始化内部 local!
}
```

下面的示例中，`@ local?` 变量 `any` 先后接收一个 `@ local!` 数组和一个 `@ ~local` 数组：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func assign() {
    var plain: Array<Int64> = [1, 2, 3] // @ ~local 变量
    var loc: Array<Int64> @ local! = Array<Int64>(2, {i => i * 10}) @ local! // @ local! 变量
    var any: Array<Int64> @ local? = plain // @ local? 变量

    any = loc // OK，@ local? 可以接收 @ local! 的值
    println(any.size)
    any = plain // OK，@ local? 也可以接收 @ ~local 的值
    println(any.size)
}

main() {
    assign()
}
```

执行结果为：

```text
2
3
```

`@ ~local` 与 `@ local!` 变量之间不能互相赋值：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func assign() {
    var plain: Array<Int64> = [1, 2, 3]
    var loc: Array<Int64> @ local! = Array<Int64>(2, {i => i * 10}) @ local!
    plain = loc // Error，@ ~local 变量不能接收 @ local! 的值
    loc = plain // Error，@ local! 变量不能接收 @ ~local 的值
}
```

非 `Copyable` 类型的 local 值不能保存到全局变量或静态成员变量中，因为它们只能采用 `@ ~local` mode；也不能把 local 值直接作为 `@ ~local` 返回值返回：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
var cache: String = ""

func process(): String {
    let s: String @ local! = "temporary"
    let t: String = s // Error，@ local! 的值不能赋给 @ ~local 变量
    cache = s // Error，@ local! 的值不能保存到全局变量中
    return s // Error，@ local! 的值不能作为 @ ~local 返回
}
```

### 成员与实例的 mode

class 和 struct 的实例成员变量声明时不写 mode，它的 mode 由所在实例决定：通过 `@ local!` 的实例访问到的成员是 `@ local!`，通过 `@ local?` 的实例访问到的成员是 `@ local?`。同理，`Array<T> @ local!` 的元素也是 `@ local!`。

元组的 mode 由各元素共同决定：如果元素中既有 `@ local!` 的值又有 `@ ~local` 的值，元组的 mode 是 `@ local?`。

### 实例成员变量的赋值

对于非 `Copyable` 类型的实例成员变量，赋值规则如下：

| 成员的 mode | 可以赋入的值 |
|---|---|
| `@ ~local` | 只能是 `@ ~local` |
| `@ local!` | 只能是 `@ local!`，而且成员和值必须同为内部或同为外部 |
| `@ local?` | 通常不允许赋值 |

外部 `@ local!` 接口成员可以接收外部类值或接口值。该规则适用于 `item = value` 和 `this.item = value` 两种写法。下面的示例将类实例 `this` 赋给接口成员。

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
interface Item {}

class Holder <: Item {
    var item: Item

    exclave init(this @ local!, item: Item @ local!) {
        this.item = item
    }

    func storeSelf(this @ local!) {
        item = this
    }
}

class Empty <: Item {
    exclave init(this @ local!) {}
}

main() {
    let holder: Holder @ local! = Holder(Empty())
    holder.storeSelf()
}
```

将外部结构体值直接赋给外部接口成员会导致编译错误。

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
interface Item {}

struct Value <: Item {}

class Holder {
    var item: Item

    exclave init(this @ local!, item: Item @ local!) {
        this.item = item
    }

    func store(this @ local!, value: Value @ local!) {
        item = value // 错误，不能将结构体直接赋给外部接口成员。
    }
}
```

`@ local?` 的实例实际可能是非 local 的，也可能是 `@ local!` 的：前者的成员不能引用 local 对象，后者的成员必须是 local 对象。无论赋入哪种 mode 的值，都可能不满足其中一种情况，因此不允许赋值。

构造函数、实例成员函数和终结器可以在参数列表开头用 `this @ mode` 指定 `this` 的 mode，具体语法见[构造 local 实例](#构造-local-实例)、[成员函数的 this mode](#成员函数的-this-mode)和[其他限制速查](#其他限制速查)。在 `this @ local?` 构造函数或终结器中，允许给 `this` 的成员赋数据类型相容、任意 mode 的值。

`Copyable` 类型的成员不受上述 mode 限制；`demode` 成员始终采用 `@ ~local` mode，见[demode 成员变量](./copyable_and_demode.md#demode-成员变量)。

数组元素的规则相同：不能给 `@ local?` 数组的非 `Copyable` 元素赋值，`Copyable` 元素不受此限制。下面的示例依次演示：通过 `@ local!` 实例读出的成员也是 `@ local!`，不能保存到全局变量；不能给 `@ local?` 实例或数组的非 `Copyable` 成员、元素赋值；`Copyable` 成员和元素可以赋值：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class Order {
    var item: String
    var count: Int64
    init(item: String, count: Int64) {
        this.item = item
        this.count = count
    }
}

var lastItem: String = ""

func record(o: Order @ local!) {
    lastItem = o.item // Error，o.item 的类型是 String @ local!
}

func update(o: Order @ local?) {
    o.count = 2 // OK，Int64 是 Copyable 类型
    o.item = "pen" // Error，不能给 @ local? 实例的非 Copyable 成员赋值
}

func fill(names: Array<String> @ local?, counts: Array<Int64> @ local?) {
    counts[0] = 0 // OK，Int64 是 Copyable 类型
    names[0] = "none" // Error，不能给 @ local? 数组的非 Copyable 元素赋值
}
```

### 返回值

在函数 `f` 中，`return e` 必须同时满足以下两项要求。

- `e` 的类型是 `f` 返回类型的子类型。
- `e` 至少满足以下一个条件。
    - 位于 [exclave](./exclave.md#返回-local-对象) 中。
    - mode 为 `@ ~local`。
    - mode 为 `@ local!`，且是外部值。
    - mode 为 `@ local?`，且是参数或参数的字段，包括嵌套字段。
    - 类型实现了 `Copyable`。

`String @ local!` 参数和 `String @ ~local` 值都可以返回为 `String @ local?`。`exclave` 可以为调用者创建新的 local 字符串。即使 `Int64 @ local!` 等 `Copyable` 值是在函数内部创建的，也可以按原类型和 mode 返回。

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func fromParameter(s: String @ local!): String @ local? {
    return s
}

func fromExclave(): String @ local! {
    exclave { "new local" }
}

func fromPlain(): String @ local? {
    let s: String = "plain"
    return s
}

func localNumber(): Int64 @ local! {
    let n: Int64 @ local! = 42
    return n
}

main() {
    let local: String @ local! = "parameter"
    println(fromParameter(local))
    println(fromExclave())
    println(fromPlain())
    println(localNumber())
}
```

运行结果如下。

```text
parameter
new local
plain
42
```

将内部 `String @ local!` 值返回为其父类型 `String @ local?` 时，仍不满足第二项要求。声明返回 `String` 的函数返回 `Bool` 时，不满足子类型要求。

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func fromInternal(): String @ local? {
    let s: String @ local! = "internal"
    return s // 错误，s 属于当前函数。
}

func wrongType(flag: Bool): String {
    return flag // 错误，Bool 不能作为 String 返回。
}
```

`@ local?` 的变量或参数可以接收 local 值和非 local 值，但是 `@ local?`的对象的非 `Copyable` 字段不能修改，因此常用于只读取、不保存数据的函数参数：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func describe(s: String @ local?): String {
    if (s.isEmpty()) {
        "empty"
    } else {
        "size ${s.size}"
    }
}

main() {
    let a: String @ local! = "local"
    let b: String = "not local"
    println(describe(a))
    println(describe(b))
}
```

执行结果为：

```text
size 5
size 9
```

由于 `@ local?` 的值可能是 local 的，它不能作为 `@ ~local` 返回值返回：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func keep(s: String @ local?): String {
    return s // Error，@ local? 的值不能作为 @ ~local 返回
}
```

在 exclave 之外，`@ local?` 参数本身，以及通过参数访问到的（包括嵌套的）字段，可以直接作为 `@ local?` 返回值返回。返回值仍受 local 限制，并没有转换为 `@ ~local`：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func identity(s: String @ local?): String @ local? {
    s
}

struct Text {
    let value: String = "nested"
}

struct Message {
    let text: Text = Text()
}

func messageText(message: Message @ local?): String @ local? {
    message.text.value
}

main() {
    let local: String @ local! = "local"
    println(identity(local))
    println(identity("plain"))
    println(messageText(Message()))
}
```

执行结果为：

```text
local
plain
nested
```

数组元素不在此列；`@ local?` 局部变量也不能这样返回，因为它可能引用本函数创建的 local 对象：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func firstOf(xs: Array<String> @ local?): String @ local? {
    xs[0] // Error，数组元素不属于参数的字段
}

func viaLocal(s: String @ local?): String @ local? {
    let v: String @ local? = s
    v // Error，不能返回 @ local? 局部变量
}
```

构造新的数组或元组，与访问外部值的成员不同。数组或元组字面量要采用 `@ local!` mode，所有元素都必须是内部值；不能因为字面量中含有外部 local! 元素，就把整个字面量视为外部 local! 并直接返回。需要将外部 local! 元素组合成 local 返回值时，应在 exclave 中构造并返回，参见[返回 local 对象](./exclave.md#返回-local-对象)。

## 构造 local 实例

对于非 `Copyable` 类型，实例的 mode 由构造函数决定。在 `init` 的参数列表开头写上 `this @ local!` 或 `this @ local?`，该构造函数构造出的就是相应 mode 的实例；不写时等价于 `this @ ~local`。主构造函数总是构造 `@ ~local` 的实例。`Copyable` 类型还可以在普通构造后按值转换 mode，见下方示例。

`this @ local!` 和 `this @ local?` 的构造函数，函数体必须以 exclave 表达式开头，通常直接用 `exclave` 修饰 `init` 来表达（参见 [exclave 表达式](./exclave.md)）。在这样的构造函数中可以给成员赋值，适用[实例成员变量的赋值](#实例成员变量的赋值)中对 `this` 初始化的例外规则。

构造实例时，可以在构造调用之后显式写上 mode，例如 `Order("pen", 2) @ local!`，以选择具有对应 `this` mode 的构造函数。省略 mode 时，编译器可以根据目标类型或匹配的构造函数推断 mode。没有目标类型时，只有存在匹配的 `@ ~local` 构造函数，调用才会默认选择 `@ ~local`。下面展示如何通过变量类型选择构造函数，完整规则见 [mode 自动推断](#mode-自动推断)。

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class Order {
    var item: String
    var count: Int64
    init(item: String, count: Int64) {
        this.item = item
        this.count = count
    }
    exclave init(this @ local!, item: String @ local!, count: Int64) {
        this.item = item
        this.count = count
    }
}

main() {
    let a = Order("book", 1) // @ ~local 实例
    let b = Order("pen", 2) @ local! // @ local! 实例
    let c: Order @ local! = Order("ink", 3) // 根据变量类型选择 this @ local! 的构造函数
    println("${a.item} ${b.item} ${c.item}")
}
```

执行结果为：

```text
book pen ink
```

`this @ local?` 的构造函数用于参数 mode 不确定的情况：它的参数可以声明为 `@ local?`，从而同时接收 local 值和非 local 值并保存到成员中。构造出的实例是 `@ local?` 的，与 local 实例一样随 local region 释放。它不能代替 `this @ local!` 或 `this @ ~local` 的构造函数：如果只有 `this @ local?` 的构造函数，就不能构造 `@ local!` 或 `@ ~local` 的实例。

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class Tag {
    var name: String
    init(name: String) {
        this.name = name
    }
    exclave init(this @ local?, name: String @ local?) {
        this.name = name
    }
}

func size(t: Tag @ local?): Int64 {
    t.name.size
}

func use(text: String @ local?): Int64 {
    let t = Tag(text) @ local? // text 可能是 local 值，也可能不是
    size(t)
}

main() {
    let local: String @ local! = "local"
    println(use(local))
    println(use("plain"))
}
```

执行结果为：

```text
5
5
```

如果非 `Copyable` 类型没有对应 mode 的构造函数，就不能构造该 mode 的实例。例如下面的 `Point` 只有默认 mode 的构造函数：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class Point {
    var x: Int64
    init(x: Int64) {
        this.x = x
    }
}

main() {
    let p = Point(1) @ local! // Error，没有 this @ local! 的构造函数
}
```

`Copyable` 类型可以先使用普通构造函数，再把结果按值复制到其他 mode 的变量中，因此不需要为这种转换添加 local 构造函数。下面的 `P` 只定义了普通构造函数：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
struct P <: Copyable {
    var x: Int64
    init(x: Int64) {
        this.x = x
    }
}

main() {
    let p: P @ local! = P(1) // 先由普通构造函数构造，再按值复制
    let plain = P(2)
    let copied: P @ local! = plain
    println("${p.x} ${copied.x}")
}
```

执行结果为：

```text
1 2
```

在构造调用之后显式写 `P(1) @ local!`，仍表示选择 `this @ local!` 构造函数。如果没有该构造函数，即使 `P` 实现了 `Copyable`，也会报错；需要使用普通构造后复制的方式时，采用上例的变量类型标注写法：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
struct P <: Copyable {
    var x: Int64
    init(x: Int64) {
        this.x = x
    }
}

func create() {
    let p = P(1) @ local! // Error，该调用显式要求 this @ local! 的构造函数
}
```

`this @ local!` 或 `this @ local?` 的构造函数如果没有写成 exclave，编译器会报错：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class Label {
    var text: String
    init(text: String) {
        this.text = text
    }
    init(this @ local!, text: String @ local!) { // Error，函数体必须是 exclave
        this.text = text
    }
}
```

在构造函数中通过 `this(...)` 调用当前类型的另一个构造函数，或通过 `super(...)` 调用父类构造函数时，被调用的构造函数必须与当前构造函数的 `this` mode 相同。在 `this @ local!` 或 `this @ local?` 的构造函数中，该调用还必须是 exclave 块中的第一个表达式：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
open class Base {
    var n: Int64 = 7
    init() {}
    exclave init(this @ local!) {}
}

class Child <: Base {
    exclave init(this @ local!) {
        super() // OK，调用 Base 的 this @ local! 构造函数
    }
}

main() {
    let child = Child() @ local!
    println(child.n)
}
```

执行结果为：

```text
7
```

如果父类只有默认的 `this @ ~local` 构造函数，local 构造函数不能调用它：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
open class Base {
    init() {}
}

class Child <: Base {
    exclave init(this @ local!) {
        super() // Error，没有 this @ local! 的构造函数
    }
}
```

## mode 自动推断

变量类型、函数形参类型和函数返回类型都可以提供目标类型。

### 构造调用

对于未显式标注 mode 的非 `Copyable` 类或结构体的构造调用，编译器在重载决议过程中确定 mode。

1. 没有目标类型时，编译器先判断哪些构造函数与实参匹配。如果有多种 `this` mode 的构造函数都匹配，编译器优先选择匹配的 `@ ~local` 构造函数。如果没有匹配的 `@ ~local` 构造函数，则匹配的 `@ local!` 和 `@ local?` 构造函数在 mode 上优先级相同。
2. 有目标类型时，编译器考虑结果类型是目标类型的子类型的构造函数，子类型检查包含 mode。其他重载条件相同时，优先选择 `this` mode 与目标 mode 完全一致的构造函数。例如，目标为 `@ local?` 时，其他条件相同的 `@ local?` 构造函数优先于 `@ local!` 或 `@ ~local` 构造函数。
3. 选中的构造函数的 `this` mode 决定结果的 mode。如果重载决议无法选出唯一的最佳候选，编译器会报告构造调用歧义。

第一次调用 `Order("ink")` 时，两个构造函数都匹配。由于没有目标类型，编译器优先选择 `@ ~local` 构造函数。第二次调用时，`showKind` 的形参提供了目标类型 `Order @ local!`，编译器因此选择 `this @ local!` 构造函数。

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class Order {
    var kind: Int64
    init(_: String) {
        this.kind = 0
    }
    exclave init(this @ local!, _: String @ local!) {
        this.kind = 1
    }
}

func showKind(order: Order @ local!) {
    println(order.kind)
}

main() {
    let order = Order("ink")
    println(order.kind)
    showKind(Order("ink"))
}
```

执行结果为：

```text
0
1
```

下面的类只有一个 `this @ local!` 构造函数。调用没有目标类型，编译器根据匹配的构造函数推断出 `@ local!`。

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class LocalItem {
    let count: Int64

    exclave init(this @ local!) {
        count = 1
    }
}

main() {
    let item = LocalItem()
    let localItem: LocalItem @ local! = item
    println(localItem.count)
}
```

执行结果为：

```text
1
```

下例的两个构造函数只有 `this` mode 不同，且没有 `@ ~local` 版本。调用 `LocalOrder()` 时，编译器无法从上下文确定实例的 mode，因此报构造调用歧义。可以在调用后显式写出所需的 mode。

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class LocalOrder {
    exclave init(this @ local!) {}
    exclave init(this @ local?) {}
}

main() {
    LocalOrder() @ local! // OK
    LocalOrder() // Error, ambiguous match for constructor call 'LocalOrder'
}
```

### 字面量

编译器可以从目标类型推断字面量表达式的 mode。没有目标类型时，数组和元组字面量使用元素 mode 的公共父 mode，无法推断公共父 mode 时默认为 `@ ~local`。其余字面量默认为 `@ ~local`。

下例中，`show` 的形参类型是 `String @ local!`，编译器据此将字符串字面量的 mode 推断为 `@ local!`。

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func show(label: String @ local!) {
    println(label.size)
}

main() {
    show("label")
}
```

执行结果为：

```text
5
```

如果先用 `let s = "label"` 绑定该字面量，初始化表达式没有目标类型，因此 `s` 的 mode 是 `@ ~local`。随后调用 `show(s)` 会报告类型不匹配。

### 其他情况

其他情况下，如果表达式需要确定 mode，而编译器无法唯一推断，就会报错。

下例中的 lambda 形参 `x` 没有类型标注。两个调用都要求 `x` 的类型为 `String`，但 `useLocal` 要求 `@ local!`，`useHeap` 要求 `@ ~local`。没有一种 mode 能同时满足两个调用的要求，因此编译器无法推断形参类型，并提示需要添加类型标注。

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func useLocal(_: String @ local!) {}
func useHeap(_: String @ ~local) {}

main() {
    let f = { x => // Error, parameters of this lambda expression must have type annotations
        useLocal(x)
        useHeap(x)
    }
}
```

## 成员函数的 this mode

实例成员函数中 `this` 的 mode 也需要确定。在参数列表开头写 `this @mode` 来指定，例如 `func show(this @ local?): String`；不写时等价于 `this @ ~local`。`this @...` 只是对 `this` 的说明，不是参数，调用时不需要也不能为它传值。

通过实例调用成员函数时，实例的 mode 必须是 `this` mode 的子类型：

| 实例的 mode | 可以调用的成员函数 |
|-----------|------------------|
| `@ ~local` | `this @ ~local`（即不写）、`this @ local?` |
| `@ local!` | `this @ local!`、`this @ local?` |
| `@ local?` | `this @ local?` |

因此，如果希望某个只读的成员函数对任何 mode 的实例都可用，应把它声明为 `this @ local?`。

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class Counter {
    var n: Int64 = 0
    init() {}
    exclave init(this @ local!) {}
    func value(): Int64 {
        n
    }
    func reset(this @ local!): Unit {
        n = 0
    }
}

func use(c: Counter @ local?) {
    let a = Counter() @ local!
    a.value() // Error，@ local! 实例不能调用 this @ ~local 的成员函数
    c.value() // Error，@ local? 实例不能调用 this @ ~local 的成员函数
    Counter().reset() // Error，@ ~local 实例不能调用 this @ local! 的成员函数
}
```

同一个成员函数可以只按 `this` mode 重载。在可通过类型检查的候选中，`this` mode 的匹配优先于参数类型：先选择 `this` mode 与实例 mode 最匹配的版本，只有无法据此确定时才继续比较参数类型：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class C {
    init() {}
    exclave init(this @ local!) {}
    func name(this @ ~local): String {
        "this @ ~local"
    }
    func name(this @ local?): String {
        "this @ local?"
    }
    func name(this @ local!): String {
        "this @ local!"
    }
}

func test(p: C @ local?) {
    let a = C()
    let b = C() @ local!
    println(a.name())
    println(b.name())
    println(p.name())
}

main() {
    test(C())
}
```

执行结果为：

```text
this @ ~local
this @ local!
this @ local?
```

实现接口函数或覆盖父类函数时，`this` mode 必须与被实现或被覆盖的函数完全相同：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
interface Shape {
    func area(this @ local?): Int64
}

class Square <: Shape {
    let side: Int64
    init(side: Int64) {
        this.side = side
    }
    public func area(this @ local?): Int64 { // this mode 与 Shape.area 相同
        side * side
    }
}

func areaOf(s: Shape @ local?): Int64 {
    s.area()
}

main() {
    println(areaOf(Square(3)))
}
```

执行结果为：

```text
9
```

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
interface Shape {
    func area(this @ local?): Int64
}

class Square <: Shape { // Error，未实现 area(this @ local?)
    public func area(): Int64 {
        1
    }
}

open class Base {
    public open func id(this @ local?): Int64 {
        1
    }
}

class Derived <: Base {
    public override func id(): Int64 { // Error，this mode 与被覆盖的函数不同
        2
    }
}
```

## 按参数 mode 重载

函数可以只按参数的 mode 重载。标准库中常见的做法是同时提供 `f(x: T)` 和 `f(x: T @ local?)` 两个版本。调用时，编译器选择参数 mode 与实参 mode 最匹配的版本：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func f(_: String): String {
    "f(String)"
}

func f(_: String @ local?): String {
    "f(String @ local?)"
}

func g(_: String @ local!): String {
    "g(String @ local!)"
}

func g(_: String @ local?): String {
    "g(String @ local?)"
}

func test(p: String @ local?) {
    let a: String = "a"
    let b: String @ local! = "b"
    println(f(a))
    println(f(b))
    println(f(p))
    println(g(a))
    println(g(b))
    println(g(p))
}

main() {
    test("p")
}
```

执行结果为：

```text
f(String)
f(String @ local?)
f(String @ local?)
g(String @ local?)
g(String @ local!)
g(String @ local?)
```

即：实参为 `@ ~local` 时优先选 `@ ~local` 版本，没有时选 `@ local?` 版本；实参为 `@ local!` 时优先选 `@ local!` 版本，没有时选 `@ local?` 版本；实参为 `@ local?` 时只能选 `@ local?` 版本。

如果没有任何版本能接收实参的 mode，调用会报错。例如只提供 `@ local!` 版本时，不能传入 `@ ~local` 或 `@ local?` 的实参：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func h(s: String @ local!): Int64 {
    s.size
}

func test(p: String @ local?) {
    let a: String = "a"
    h(a) // Error，没有能接收 @ ~local 实参的 h
    h(p) // Error，没有能接收 @ local? 实参的 h
}
```

## 传递 @ local! 参数

外部与内部 local! 的区别及传参限制，见[赋值、返回与逃逸](#赋值返回与逃逸)。局部变量初始化的限制，见[变量的初始化和整体赋值](#变量的初始化和整体赋值)。

在 exclave 之外，外部 local!（`Copyable` 类型除外）还有两条限制：

- 不能直接作为实参传给其他函数；
- 不能用来调用 `this @ local!` 的成员函数。

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
class Doc {
    var title: String
    init(title: String) {
        this.title = title
    }
    exclave init(this @ local!, title: String @ local!) {
        this.title = title
    }
    exclave func clear(this @ local!): Unit {
        title = ""
    }
}

func size(s: String @ local?): Int64 {
    s.size
}

func process(d: Doc @ local!): Int64 {
    d.clear() // Error，不能通过 @ local! 参数调用 this @ local! 的成员函数
    size(d.title) // Error，不能把 @ local! 参数（或其成员）作为实参传递
}
```

需要传递时，可以采用以下两种写法之一：

- 先把参数赋给一个 `@ local?` 变量，再把该变量传给 `@ local?` 形参；
- 在 [exclave](./exclave.md) 中传递或调用，此时外部 local! 视同内部 local!，可以传给 `@ local!` 形参，也可以调用 `this @ local!` 的成员函数。

通过外部 local! 调用 `this @ local?` 的成员函数、访问 `Copyable` 类型的成员，不受上述限制。

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func size(s: String @ local?): Int64 {
    s.size
}

func sizeL(s: String @ local!): Int64 {
    s.size
}

func forward1(s: String @ local!): Int64 {
    let t: String @ local? = s
    size(t)
}

exclave func forward2(s: String @ local!): Int64 {
    sizeL(s)
}

main() {
    let s: String @ local! = "abc"
    println(forward1(s))
    println(forward2(s))
}
```

执行结果为：

```text
3
3
```

## 闭包与嵌套函数

lambda 表达式和嵌套函数会捕获外部变量，捕获规则如下：

- 不能捕获非 `Copyable` 类型的 `@ local!` 变量。
- 捕获了非 `Copyable` 类型的 `@ local?` 变量的 lambda，其自身的 mode 是 `@ local?`，因此不能逃逸，例如不能赋值给 `@ ~local` 的变量。只捕获 `Copyable` 类型的 local 变量时，lambda 的 mode 仍是 `@ ~local`。
- 不能创建 `@ local!` 的函数对象，即 lambda 的类型不能是 `@ local!` 的函数类型。

`Copyable` 类型的变量按值捕获：闭包保存的是值的副本，不引用 local region 中的对象，因此不受上述限制。例如下面的 lambda 捕获了 `Int64` 类型的 local 变量，它的 mode 仍是 `@ ~local`，可以在函数返回后继续使用：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func makeCounter(): () -> Int64 {
    let n: Int64 @ local! = 42
    {=> n} // OK，Int64 是 Copyable 类型，按值捕获
}

main() {
    println(makeCounter()())
}
```

执行结果为：

```text
42
```

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
var onDone: () -> Int64 = {=> 0}

func run() {
    let text: String @ local! = "abc"
    let view: String @ local? = text
    let byText = {=> text.size} // Error，不能捕获 @ local! 变量
    let byView = {=> view.size}
    onDone = byView // Error，@ local? 的 lambda 不能赋给 @ ~local 变量
    let fixed: (() -> Int64) @ local! = {=> 1} // Error，lambda 的类型不能是 @ local! 的函数类型
}
```

而捕获非 `Copyable` 类型的变量时，闭包引用的是 local region 中的对象，因此受到上述限制：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func makeLabel(): () -> Int64 {
    let s: String @ local! = "abc"
    {=> s.size} // Error，不能捕获 @ local! 变量
}
```

捕获 `@ local?` 变量的 lambda 可以在当前函数内正常调用。写出它的类型时，要给整个函数类型加上括号，写作 `(() -> Int64) @ local?`；`() -> Int64 @ local?` 标注的是返回值的 mode：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func run() {
    let text: String @ local! = "hello"
    let view: String @ local? = text
    let length: (() -> Int64) @ local? = {=> view.size}
    println(length())
}

main() {
    run()
}
```

执行结果为：

```text
5
```

嵌套函数默认是 `@ ~local` 的，与普通仓颉中一样可以自由返回和保存，因此不能捕获非 `Copyable` 类型的 `@ local?` 和 `@ local!` 变量。要捕获非 `Copyable` 类型的 `@ local?` 变量，在 `func` 前写上 `@ local?`。这个 mode 标注的是嵌套函数作为函数对象的 mode，而不是返回值的 mode：下例中 `length` 的类型是 `(() -> Int64) @ local?`，与捕获 `@ local?` 变量的 lambda 一样不能逃逸。无论是否写 `@ local?`，嵌套函数都不能捕获非 `Copyable` 类型的 `@ local!` 变量；`Copyable` 类型的 local 变量不受这些捕获限制：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func run() {
    let text: String @ local! = "hello"
    let view: String @ local? = text
    @ local? func length(): Int64 {
        view.size
    }
    println(length())
}

main() {
    run()
}
```

执行结果为：

```text
5
```

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func run() {
    let text: String @ local! = "hello"
    let view: String @ local? = text
    func length1(): Int64 {
        view.size // Error，@ ~local 的嵌套函数不能捕获 @ local? 变量
    }
    @ local? func length2(): Int64 {
        text.size // Error，不能捕获 @ local! 变量
    }
}
```

## 约束

以下场景对 local 值有额外限制：

- **spawn**：spawn 块中不能使用块外声明的、非 `Copyable` 类型的 `@ local!` 或 `@ local?` 变量，块的结果只能是 `@ ~local` 的值。spawn 块中可以创建自己的 local 对象，它们在块执行结束时释放。spawn 块中不能使用 exclave 表达式。
- **异常**：`throw` 的操作数只能是 `@ ~local` 的值；catch 中绑定的异常变量是 `@ ~local` 的，可以自由保存。
- **泛型**：泛型实参不能带 mode（如 `Array<String @ local!>`）。类型参数也不会带上实参的 mode：传入 `String @ local!` 时，`T` 推断为 `String`，形参 `x: T` 仍是 `@ ~local` 的。如果要接收 local 值，需要写成 `x: T @ local?` 等形式，见下方示例。
- **C 语言互操作**：`@C` 修饰的函数，其参数类型和返回类型只能采用 `@ ~local` mode。
- **exclave 的使用位置**：不能在 spawn 块、`main`、终结器和静态初始化器中直接使用 exclave；也不能在 try 或 catch 块中用 exclave 结束包含该块的函数，详见 [exclave 表达式](./exclave.md#使用限制)。

下面的示例在 spawn 块中使用外层的 `Copyable` 变量，并在块内创建自己的 local 数组。数组在 spawn 块结束时释放，求和结果是可返回的普通 `Int64` 值：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func sumInThread(n: Int64): Int64 {
    let limit: Int64 @ local! = n // Int64 是 Copyable 类型，可以在 spawn 中使用
    let fut = spawn {
        let squares = Array<Int64>(limit, {i => i * i}) @ local! // 属于 spawn 块的 local 对象
        var sum = 0
        for (i in 0..squares.size) {
            sum += squares[i]
        }
        sum
    }
    fut.get()
}

main() {
    println(sumInThread(4))
}
```

执行结果为：

```text
14
```

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func f() {
    let s: String @ local? = "s"
    spawn {
        println(s) // Error，不能使用在 spawn 外声明的 @ local? 变量
    }
}

func g(e: Exception @ local?) {
    throw e // Error，抛出的值必须是 @ ~local 的
}

func id<T>(x: T): Unit {}

func h() {
    let s: String @ local! = "s"
    id(s) // Error，T 推断为 String，因此形参 x: T 是 @ ~local 的
}

@C
func fromC(p: CPointer<Int8> @ local!): Unit {} // Error，@C 函数不能使用模态类型
```

泛型函数要接收 local 值时，把形参标注为 `@ local?`。从 `Array<T> @ local?` 中读出的元素类型是 `T @ local?`，同样受 local 限制；要把元素作为 `T` 返回，需要约束 `T <: Copyable`：

<!-- verify -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func count<T>(xs: Array<T> @ local?): Int64 {
    xs.size
}

func first<T>(xs: Array<T> @ local?): T where T <: Copyable {
    xs[0] // OK，T 是 Copyable 类型，元素按值复制后返回
}

main() {
    let names: Array<String> @ local! = ["a", "b", "c"]
    println(count(names))
    let nums: Array<Int64> @ local! = [7, 8, 9]
    println(first(nums))
}
```

执行结果为：

```text
3
7
```

没有 `Copyable` 约束时，元素不能作为 `T` 返回：

<!-- compile.error -->
<!-- cfg="--experimental --enable-local-mode" -->

```cangjie
func firstAny<T>(xs: Array<T> @ local?): T {
    xs[0] // Error，元素的类型是 T @ local?
}
```

> **注意：**
>
> 通过 `@ local?` 的值调用接口函数时，调用的是接口中 `this @ local?` 的版本，其返回值也可能带有 mode。标准库的部分接口（如 `ToString`）为这类函数提供的默认实现会抛出 `UnimplementedException`。例如对 `x: T @ local?`（`T <: ToString`）调用 `x.toString()` 时，如果实际类型只实现了普通的 `toString()`，程序可以编译通过，但运行时会抛出异常。

## 其他限制速查

以下限制不常遇到，这里只简要列出：

1. 终结器的 `this` mode 必须是所有构造函数 `this` mode 的父类型。例如同时有 `this @ ~local` 和 `this @ local!` 的构造函数时，终结器需写成 `~init(this @ local?)`。
2. 如果一个类型的构造函数能构造出不同 mode 的实例，那么它的非 `Copyable` 类型的成员变量不能在声明处写初始值，`demode` 成员变量除外。
3. 同名的实例成员属性可以按 mode 重载，但它们的数据类型必须相同。
4. `abstract` 函数不能用 `exclave` 修饰。
5. 在 exclave 之外，非 `Copyable` 类型的外部 `@ local!` 参数不能直接作为实参传给其他函数，见[传递 @ local! 参数](#传递--local-参数)。
6. 对 `@ local!` 参数做模式匹配时，绑定得到的变量是 `@ local?` 而不是 `@ local!`。
7. `this` mode 说明用于实例成员函数、构造函数和终结器，不能用于全局函数或静态函数。
8. mode 只能写在构造调用之后，如 `C() @ local!`，写在普通函数调用之后会报错。
9. 实例成员属性的 getter 和 setter 按对应的成员函数调用及重载规则处理，其 `this` mode 与属性类型的 mode 相同。例如 `prop name: String @ local!` 只能通过 `@ local!` 的实例访问；希望任何 mode 的实例都能读取时，可以把属性类型写成 `@ local?`。
10. 主构造函数的普通参数只能采用 `@ ~local` mode。
11. 宏的参数和返回值只能采用 `@ ~local` mode。
12. 效应处理中的 `perform` 操作数只能是 `@ ~local` 的值。

可选参数的默认值表达式不能引用其他参数，也不能捕获非 `Copyable` 类型的 `@ local!` 变量。

<!--DelEnd_sink-->
