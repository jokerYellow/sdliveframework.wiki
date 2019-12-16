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

## 使用方法

  ### - 环境配置，在调用初始化方法之前配置

  ```objective-c
  //SDLiveConfigDevelop 开发环境【内部环境】
  //SDLiveConfigQA 测试环境
  //SDLiveConfigProduct 生产环境
  [SDLiveManager setConfigType:SDLiveConfigProduct];
  ```

  ### - 初始化

```objective-c
//初始化环境
[SDLiveManager setConfigType:SDLiveConfigProduct];
//初始化登录实例
SDLiveLoginInfoModel* model =  [[SDLiveLoginInfoModel alloc] init];
model.roomId = 1010;
model.userId = @"userId";
model.userRole = SDLiveUserRoleStudent;
model.userName = @"jack";
model.partnerId = @"partnerId";
model.terminalType = SDLiveClientIOSType;
model.ts = ceil([[NSDate date] timeIntervalSince1970]);
model.userAvatar = @"headUrl";
model.sign = @"xxxxxx";

//初始化直播Manager，如果是点播，则传入SDLiveVideoType
self.liveManager = [[SDLiveManager alloc] initLiveWith:model type:SDVideoLiveType]; 
//配置直播代理
self.liveManager.delegate = self;
//配置弹幕代理
self.liveManager.imDelegate = self;
//对播放器进行布局
[self.view addSubview:self.liveManager.playerView];
//对课件进行布局
[self.view addSubview:self.liveManager.pageView];
 
//播放
[self.liveManager play];
```

### - 基础功能
   
 发送弹幕【直播】

  ```objective-c
  [self.liveManager sendMessage: @"hello,world!"];
  ```
   
  暂停播放【点播】

  ```objective-c
  [self.liveManager pause];
  ```
  
  继续播放【点播】

  ```objective-c
  [self.liveManager resume];
  ```
    
  停止播放，停止之后，无法恢复播放，会释放相关的内存
  一般情况下，在控制器销毁的时候，不用调用该方法
  在SDLiveManager的dealloc方法里，内部会调用该方法

  ```objective-c
  [self.liveManager stop];
  ```
 
  拖拽播放，内部会对time做floor(time)处理，比如上次播放到10s了，这次需要继续在10s处播放【点播】

  ```objective-c
  [self.liveManager dragTo:10];
  ```

  调整倍速，点播下可用【点播】
  
  ```objective-c
  self.liveManager.playSpeed = 1.5;
  ```

