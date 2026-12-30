## 运行

在保存文件的目录执行：

```sh
scoop run --release main.scoop
```

## 预期结果

程序 stdout：

```text
Ada
Scoop
```

## 关键说明

Named 声明一个可调用能力；Person 和 Label 都显式列出接口并使用 public override 实现。只拥有同名方法不构成 conformance。接口中的 public 方法与实现方法的可见性要一致。

`person: Named` 保存接口视图；Label 是 struct，传给接口参数时通过值装箱提供该视图。修改这里的类型时，可以增加实例字段，但调用者仍只依赖 displayName 合同。

`Named.displayName` 可以省略效应行。`printName` 接收 `Named` 后调用这个方法，编译器仍能按传入的值推导效应。这里两种实现都只返回字段，所以两次调用都是空行。不同实例带有不同效应的例子见 `language/effects`。

## 常见误用

只有要让所有实现都保证空行时，才在接口方法上写 `!{}`。如果接口写了更宽的上界，通过接口调用时就按这个上界检查，即使当前实现只返回一个字段。

公开接口的成员仍需显式写 `public`，实现方法要写 `public override`。公开类的构造器也要单独指定可见性，见 `language/visibility`。
