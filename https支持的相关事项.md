## iOS ATS 支持
保利威视点播 iOS SDK 现已全面支持 ATS（App Transport Security），所有 API 以及视频文件都已使用 HTTPS 协议。用户需使用最新版本iOS SDK即可完成 ATS 升级。

## 注意事项

如果需要全站升级https，包括pc端，移动web，android。

需要联系Polyv客服升级开通，需要事先升级polyv的最新或[iOS sdk（v1.2）](https://github.com/easefun/polyv-ios-client-demo/releases/tag/v1.2)，以及[android sdk（v1.0.31）](https://github.com/easefun/polyv-android-sdk-demo/releases/tag/v1.0.31)（如果有采用android sdk）。

如果没有升级sdk而开通https播放，因android sdk之前版本不支持https协议，客户端会出现无法播放视频的情况。

旧版iOS sdk则会出现离线播放视频时，实际需要网络的情况。

