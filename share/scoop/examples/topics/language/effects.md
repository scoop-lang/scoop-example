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

`fetch` 声明三项效应。`RequestId` 携带整数，`ask<RequestId>()` 读取当前任务中最内层的绑定。所有载荷效应都要求调用方提供绑定。`Transaction` 是必须满足的无载荷标记，`internal handle` 允许本 Cone 内的事务入口处理它。`Disk` 记录行为，可以继续传播到 `main`。示例只演示契约，事务的开启和提交仍需库自行实现。

`translate` 仅在回调抛出 `Missing` 时才会抛出 `Unavailable`。第一次调用传入空操作，编译器能证明调用正常返回。第二次传入抛出 `Missing` 的回调，调用方捕获转换后的异常。

## 常见误用

从 `handle` 中删去 `RequestId(42)` 或 `Transaction`，程序入口会因未满足的需求报 `E1134`。保留这两项，只删去第二次调用外层的 `try` 和 `catch`，可能逸出的异常默认触发 `W1130`。Cone 项目可在 `Cone.toml` 的 `[diagnostics]` 下写 `unhandled-throw = "error"`，将该告警升级为错误。

显式写 `fun main() !{}` 时，普通标记 `Disk` 也会超出上界。原生应用 DLL 的 `appInit` 始终要求空行。
