SODownloader 是基于 AFNetwroking 3.x 进行封装的下载工具，可以让你很方便地在 iOS 项目中国年集成文件下载功能。

SODownloader 支持断点续传、后台下载，你可以对下载进度、下载速度、下载状态、下载队列进行 KVO 观察，支持同时下载多个文件并指定可同时下载数量；由于是基于 AFNetworking 进行封装的，所以还支持 AFNetworking 自带的比如请求头自定义、下载文件 MIME Type 检查；但我觉得最主要的还是使用起来特别简单。

## 示例

可以下载 SODownloader 的[示例工程](https://github.com/scfhao/SODownloader)，示例工程中对 SODownloader 的大部分功能的使用进行了示范。

## 集成

SODownloader 支持 CocoaPods，仅需在您项目的 Podfile 中添加下面的命令并执行`pod install`即可。SODownloader 基于 AFNetworking 3.x，如果您的项目正在使用 AFNetworking 2.x，需要先升级您的项目到 AFNetworking 3.x，如果您的项目中没有使用 AFNetworking，集成 SODownloader 时，CocoaPods 会自动帮你安装 AFNetworking 3.

```
pod "SODownloader"
```

## 用法

[这里](https://github.com/scfhao/SODownloader/wiki/SODownloader-使用介绍)对 SODownloader 的使用方式进行了较为详细的介绍，示例工程中各处的中文注释也比较多。如果仍有使用方面的问题可以[邮件](mailto:scfhao@126.com)与我交流。

## 来由

做过几次下载功能后，感觉下载可以走一个通用的逻辑，于是在 2016 年中优化项目中的下载功能时，在 AFNetworking 的基础上，把下载用的功能封装了起来，这就是 SODownloader。在稍后的这一年里，一直在断断续续对它进行修改，最近又简化（删减）了一次下载控制的调用方法后，感觉 SODownloader 提供的 API 可以固定下来了，所以就打了个 0.1.0 的 Tag，然后就通过 CocoaPods 发布出来了。

## 去向

我本人在公司的产品中就是使用 SODownloader 实现的下载功能，所以大家也可以放心的在自己的项目中使用 SODownloader。由于本人能力有限，SODownloader 存在 bug 在所难免，所以欢迎各位对 SODownloader 提出建议、指出问题。
