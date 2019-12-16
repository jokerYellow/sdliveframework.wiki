Welcome to the sdliveframework wiki!

* [常见问题](https://github.com/jokerYellow/sdliveframework/wiki/常见问题)
* [离线下载](https://github.com/jokerYellow/sdliveframework/wiki/离线下载)


SDLiveProject 是尚直播的 iOS 端 SDK ，可以观看尚直播平台的直播以及点播，集成方便。

## 功能
- [x] 在线观看直播
- [x] 发送弹幕
- [x] 在线观看点播
- [x] 离线观看点播
- [x] 获取音频文件下载链接
- [x] 在线观看碎片化视频

## 安装条件
- iOS7.0 +
- [CocoaPods](https://cocoapods.org)

## 安装
在 `Podfile` 添加
* 持续获取最新版本

```ruby
pod 'SDLiveFramework',:git=>'https://github.com/jokerYellow/sdliveframework.git'
```

* 稳定版本 

```ruby
pod 'SDLiveFramework',:git=>'https://github.com/jokerYellow/sdliveframework.git',:tag=>'1.1.2'
```
 
> **如果主工程有引入欢拓**，请在安装尚直播之后测试欢拓功能是否正常，有问题请联系[尚直播技术人员 huangyaqing@sunlands.com](huangyaqing@sunlands.com)
