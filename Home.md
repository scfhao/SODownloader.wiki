# SODownloader 

SODownloader 是基于 AFNetwroking 3.x 进行封装的下载工具，可以让你很方便地在 iOS 项目中国年集成文件下载功能。

SODownloader 支持断点续传、后台下载，你可以对下载进度、下载速度、下载状态、下载队列进行 KVO 观察，支持同时下载多个文件并指定可同时下载数量；由于是基于 AFNetworking 进行封装的，所以还支持 AFNetworking 自带的比如请求头自定义、下载文件 MIME Type 检查；但我觉得最主要的还是使用起来特别简单。

## 示例

可以下载 SODownloader 的[示例工程](https://github.com/scfhao/SODownloader)，示例工程中对 SODownloader 的大部分功能的使用进行了示范。

## 集成

SODownloader 支持 CocoaPods，仅需在您项目的 Podfile 中添加下面的命令并执行`pod install`即可。SODownloader 基于 AFNetworking 3.x，如果您的项目正在使用 AFNetworking 2.x，需要先升级您的项目到 AFNetworking 3.x，如果您的项目中没有使用 AFNetworking，集成 SODownloader 时，CocoaPods 会自动帮你安装 AFNetworking 3.

```
pod "SODownloader"
```
