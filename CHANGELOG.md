## 2026-12-11 v3.8.24
- 更新 API 定义到 3.18.2

## 2026-11-24 v3.8.23
- 补齐一些由于自动生成错误遗漏的接口

## 2026-11-09 v3.8.22
- 更新 API 定义到 3.17.6

## 2026-07-27 v3.8.21
- 更新 API 定义到 3.17.0

## 2026-04-22 v3.8.20
- 更新 API 定义到 3.15.2

## 2026-03-13 v3.8.19
- 更新 API 定义到 3.14.3

## 2026-02-25 v3.8.18
- 解决依赖安全问题

## 2026-02-12 v3.8.17
- 更新 API 定义到 3.14.2

## 2026-02-02 v3.8.16
- 更新 API 定义到 3.14.1
- 修改 `RequestOption.dataType` 不太恰当的枚举值

## 2026-01-09 v3.8.15
- 更新 API 定义到 3.13.1
- 依照更新过的 `Platform` 枚举值更新测试用例

## 2025-12-16 v3.8.14
- 更新 API 定义到 3.12.1

## 2025-12-03 v3.8.13
- 更新 API 定义到 3.12.0

## 2025-08-18 v3.8.12
- 更新 API 定义到 3.9.1

## 2025-04-14 v3.8.11
- 更新 API 定义到 3.8.0

## 2025-03-17 v3.8.10
- 更新 API 定义到 3.7.10

## 2025-02-08 v3.8.9
- 解决依赖安全问题

## 2025-02-08 v3.8.8
- 修复 `setTimeout` 和 `setInterval` 的参数 ([wechat-miniprogram/api-typings#323](https://github.com/wechat-miniprogram/api-typings/issues/323))
- 更新 API 定义到 3.7.7

## 2024-09-24 v3.8.7
- 更新 API 定义到 3.6.1

## 2024-09-24 v3.8.6
- 更新 API 定义到 3.5.7
- 补齐 `wx.getPhoneNumber` 定义

## 2024-08-08 v3.8.5
- 更新 API 定义到 3.5.2

## 2023-10-17 v3.8.4
- 更新 API 定义到 3.2.3

## 2023-10-17 v3.8.3
- 更新 API 定义到 3.1.2

## 2023-08-24 v3.8.2
- 更新 API 定义到 3.0.1

## 2023-08-04 v3.8.1
- 修正场景值文档链接

## 2023-08-04 v3.8.0
- 更新 API 定义到 3.0.0
- 补齐 `WXWebAssembly` 定义

## 2023-06-26 v3.7.4
- 更新 API 定义到 2.32.0

## 2023-04-10 v3.7.3
- 更新 API 定义到 2.30.4
- 移除 `getFriendCloudStorage` 等开放数据域接口的 Promisify 定义及对应测试用例，因为它们的实现实际上并不支持 Promisify，此前为文档和定义有误

## 2023-02-02 v3.7.2
- 补充几个接口缺失的 `errMsg` 字段

## 2023-01-12 v3.7.1
- 更新 API 定义到 2.29.1

## 2022-09-09 v3.6.0
- 更新 API 定义到 2.26.0
- 更改了部分监听方法及其参数的命名

## 2022-06-24 v3.5.0
- 更新 API 定义到 2.24.6

## 2022-01-20 v3.4.2
- 更新 API 定义到 2.21.3

## 2021-08-02 v3.4.1
- 更新 API 定义到 2.19.0
- 重新整理了注释，包括：
  - 将支持和废弃情况挪到前面，使其更不容易因为接口说明太长而被忽略
  - 移除文首、文末和多余（连续超过两个）的空行
  - 修复几个链接

## 2021-07-07 v3.4.0
- 更新 API 定义到 2.18.0
- 自动化测试迁移到 GitHub Actions
- 更新来自文档代码示例的测试用例
- 更新 npm 依赖以解决安全问题
- 修复 [api-typings/#202](https://github.com/wechat-miniprogram/api-typings/issues/202)

## 2021-04-21 v3.3.1
- 更新 API 定义到 2.16.1

## 2021-03-03 v3.3.0
- 同步 API 定义到基础库 2.15.0
- 支持泛型（[api-typings#177](https://github.com/wechat-miniprogram/api-typings/issues/177)）
- 支持索引签名，以支持 `wx.requestSubscribeMessage`（[api-typings#175](https://github.com/wechat-miniprogram/api-typings/issues/175)）

## 2021-01-12 v3.2.0
- 同步 API 定义到基础库 2.14.1

## 2020-06-15 v2.11.0
- 同步 API 定义到基础库 2.11.0
- 该版本继续合并了一部分完全相同的 interface / callback，是一个 **破坏性改动**，原本字面上引用了这些 interface / callback 的代码可能会报错。

## 2020-05-21 v2.10.4
- 同步 API 定义到基础库 2.10.4
- 在之前的版本中，分属于不同接口的两个 interface / callback 即使完全相同，也会拥有不同的名字。在这次更新中，他们将合并为同一个（如 `GetLastRoomInfoSuccessCallbackDataResultRoomInfoRoomMemberInfo` 和 `GetRoomInfoSuccessCallbackDataResultRoomInfoRoomMemberInfo` 都变成了 `RoomMemberInfo`）。这是一个 **破坏性改动**，原本字面上引用了这些 interface / callback 的代码可能会报错。
- 更新了小程序·云开发的 API 定义

## 2020-03-26 v2.10.3
- 同步 API 定义到基础库 2.10.3

## 2020-03-18 v2.10.2-1
- 支持 API Promise 化调用

## 2020-02-26 v2.10.2
- 同步 API 定义到基础库 2.10.2
- 将命名空间从 `wx` 更改为更正式的 `WechatMinigame`，这是一个 **破坏性改动**，原本字面上引用了 `wx` 命名空间的代码可能失效
- 添加自动化测试