## 运行

在保存文件的目录执行以下命令。

```sh
scoop run --release main.scoop
```

## 预期结果

```text
42
unavailable
```

## 关键说明

`read` 和 `missing` 都声明为 `Action`，调用 `translate` 时各自传播不同的效应。`Action.run` 是普通抽象方法，可以省略效应行。编译器按接收者推导这次调用的行。`SavedAction` 的只读属性 `block` 保留每个实例传入的回调行。构造时只保存回调，调用 `run()` 时才执行它。

1. `read` 在 `handle` 外创建，在 `handle` 内执行。`fetch` 的 `ask<RequestId>()` 读到当前任务绑定的 `42`。载荷效应 `RequestId` 和标为 `required` 的 `Transaction` 在这里得到满足。普通标记 `Disk` 可以传播到 `main`。
2. `missing` 在绑定范围外执行，不需要 `RequestId` 或 `Transaction`。它抛出 `Missing`，`translate` 将其转换为 `Unavailable`，由 `main` 捕获。只有这次调用需要处理 `Unavailable`。

`ask<RequestId>()` 只能推导出 `RequestId` 需求，所以 `fetch` 在声明中额外写出 `Transaction` 和 `Disk`。`internal handle` 允许本 Cone 处理 `Transaction`。实际的事务开启和提交仍由库负责。

## 常见误用

- 给 `Action.run` 加上 `!{}` 会要求所有实现都满足空行。`SavedAction.run` 允许执行有需求的回调，因而违反覆写契约（`E1135`）。
- 从 `handle` 中删去 `RequestId(42)` 或 `Transaction`，入口会报 `E1134`。只在创建 `read` 时提供绑定也无法满足执行时的查询。
- 去掉 `translate(missing)` 外层的 `try` 和 `catch`，可能逸出的 `Unavailable` 默认触发 `W1130`。Cone 项目可在 `Cone.toml` 的 `[diagnostics]` 下写 `unhandled-throw = "error"`，将该告警升级为错误。
- 显式写 `fun main() !{}` 时，普通标记 `Disk` 也会超出上界（`E1131`）。原生应用 DLL 的 `appInit` 始终要求空行。
