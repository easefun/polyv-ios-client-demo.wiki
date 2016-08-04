# Polyv iOS SDK集成指南
--

## SDK更新说明

2016-08-4
 
#### 新增内容

- 添加截图指示器
- 添加播放完成的回调方法
- 添加是否显示弹幕和播放速率的接口
- 添加自动续播功能和起始播放位置的接口
- sdk中数据请求增加备用节点
- sdk添加下载代理中下载速率接口
- sdk中添加判断是否存在本地视频文件的接口

#### 优化更新

* 优化PLVSlider
* 优化cell的刷新方法
* 选择清晰度后隐藏码率的view
* 更新截图功能, 所有视屏都可使用
* 优化切换分辨率时滑块跳动的问题
* 更新在窗口模式下全屏隐藏状态栏
* 更新AppDelegate.m中app加密串的使用示例
* 更新PvUrlSessionDonload中isStop默认值为true

#### 修复问题
 
- 修复某些控制器dismiss崩溃问题
- 修复播放器退出后未被销毁的问题
- 修复弱网情况下观看本地视频加载缓慢问题
- 修复获取播放的总时间可能存在偏少的问题
- 修复在窗口模式下切换视频源导致崩溃的问题
- 修复使用代码暂停或设置码率时皮肤状态没改变的问题

2016-05-13

- 增加截图指示器
- 增加显示下载速率
- 数据请求增加备用节点
- 优化下载百分比的逻辑计算
- 优化刷新表格的逻辑、PLVSlider
- 窗口模式下全屏时隐藏状态栏
- 修复某些控制器dismiss崩溃问题
- 修复下载过程中出现停顿的问题

2016-05-03

- 增加设备旋转全屏；
- 增加弹幕；
- 增加跑马灯；
- 增加倍速播放；
- 增加非加密视频截图；
- 增加手势控制播放进度、音量、亮度；
- 优化播放器界面细节；
- 优化进度滑杆体验；

2016-01-27

* 解决部分iOS设备旋转问题，增加logo设置，片头播放设置
* 优化离线下载，支持同时多个视频下载
* 解决无网络播放引起崩溃的bug


2015-12-29

* 修复视频旋转问题，视频上传修改为只返回vid

2015-11-30

* 增加PvUrlSessionDownload，实现后台下载


##简介
polyv-ios-sdk替开发者解决在iOS下开发保利威视视频应用的授权，播放，下载，上传等问题。

完整可运行demo可以在此处下载：https://github.com/easefun/polyv-ios-client-demo

##开发前准备
登录保利威视后台，【设置】->【API接口】，复制SDK加密串到AppDelegate.m相关代码中进行PolyvSettings初始化配置，才能正确使用SDK里面的播放、下载和上传自己账号下的视频。


##安装

* 下载本项目zip包解压，将libpolyvSDK.a和libpolyvSDK目录拖动到自己项目中.

* 选择项目->Build Phases->Link Binary With Libraries，点击下方+号，分别添加`MobileCoreServices.framework`,`SystemConfiguration.framework`,`libz.dylib`,`libsqlite3.0.dylib`

##iOS 9
iOS 9只允许访问https内容，需要特殊配置下。

右键点击项目的plist文件->Open As Source Code:
```xml
	<key>NSAppTransportSecurity</key>
	<dict>
		<key>NSAllowsArbitraryLoads</key>
		<true/>
	</dict>
```
加入以上内容，允许app访问http内容。

##PolyvSettings初始化

初始化最好写在AppDelegate里面，避免执行initVideoSettings多次。
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{    // Override point for customization after application launch.
 
    // 配置sdk加密串 NSString *appKey1 = @"你的app sdk加密串";
    NSString *appKey = @"iPGXfu3KLEOeCW4KXzkWGl1UYgrJP7hRxUfsJGldI6DEWJpYfhaXvMA+32YIYqAOocWd051v5XUAU17LoVlgZCSEVNkx11g7CxYadcFPYPozslnQhFjkxzzjOt7lUPsWF/CO2xt5xZemQCBkkSKLGA==";
    NSData *data = [appKey dataUsingEncoding:NSUTF8StringEncoding];
    NSArray *config =[PolyvUtil decryptUserConfig:data];
    // 设置下载目录
    [[PolyvSettings sharedInstance] setDownloadDir:[NSHomeDirectory() stringByAppendingPathComponent:@"Documents/plvideo/a"]];
    [[PolyvSettings sharedInstance] initVideoSettings:[config objectAtIndex:1] Readtoken:[config objectAtIndex:2] Writetoken:[config objectAtIndex:3] UserId:[config objectAtIndex:0]];    
    
    /* // 配置sdk加密串示例(从app服务器获取)
    NSData* data = [NSData dataWithContentsOfURL:[NSURL URLWithString:@"http://demo.polyv.net/demo/appkey.php"]];
    NSArray*config =[PolyvUtil decryptUserConfig:data];
    if ([config count]!=4) {
        NSLog(@"加载token失败");
    }else{
        [[PolyvSettings sharedInstance] setDownloadDir:[NSHomeDirectory() stringByAppendingPathComponent:@"Documents/plvideo/a"]];
        [[PolyvSettings sharedInstance] initVideoSettings:[config objectAtIndex:1] Readtoken:[config objectAtIndex:2] Writetoken:[config objectAtIndex:3] UserId:[config objectAtIndex:0]];
    }  */

    return YES;
}

- (void)applicationDidBecomeActive:(UIApplication *)application
{
    //重载设置
     [[PolyvSettings sharedInstance]  reloadSettings];
}
```
appKey等变量直接写入代码中，供测试使用。
实际使用中，建议从app服务器获取加密后的token，在app解密后再做初始化操作。

以下演示如何从web服务器访问获取加密后的key，并且解密初始化，其中key和vi需要服务器加密端和app协商一致。

```objective-c
    NSString* urlstring = [NSString stringWithFormat:@"http://token.myapp.com/encrypted"];
    NSURL* url = [NSURL URLWithString:urlstring];
    NSMutableURLRequest* request = [NSMutableURLRequest requestWithURL:url cachePolicy:NSURLRequestReloadIgnoringCacheData timeoutInterval:10.0];
    [request setHTTPMethod:@"GET"];
    
    [NSURLConnection
     sendAsynchronousRequest:request
     queue:[[NSOperationQueue alloc] init]
     completionHandler:^(NSURLResponse *response,
                         NSData *data,
                         NSError *error)
     {
         NSHTTPURLResponse *httpResponse = (NSHTTPURLResponse *)response;
         
         if ([data length] >0 && error == nil && [httpResponse statusCode] == 200)
         {
			 Byte iv[] = { ... };
			 NSString * key = @"";
             
			              NSData*decryptedData = [PolyvUtil AES128DecryptedDataWithKey:@"" iv:iv data:data];
			              NSDictionary * jsondata = [NSJSONSerialization
			                                         JSONObjectWithData:decryptedData
			                                         options:0
			                                         error:&error];
			              NSString* userId = [jsondata objectForKey:@"userId"];
			              NSString* readtoken = [jsondata objectForKey:@"readtoken"];
			              NSString* writetoken = [jsondata objectForKey:@"writetoken"];
			              NSString* secretkey = [jsondata objectForKey:@"secretkey"];
                          [[PolyvSettings sharedInstance] setDownloadDir:[NSHomeDirectory() stringByAppendingPathComponent:@"Documents/plvideo/a"]];
    //执行初始化
                          [[PolyvSettings sharedInstance] initVideoSettings:secretkey Readtoken:readtoken Writetoken:@writetoken UserId:userId];
             
         }
         else
         {
             NSLog(@"获取token失败");
		 }
         
     }];
```

Polyv提供的解决方案：

在Polyv后端系统设置拷贝“app sdk加密串”保存到自己网站上，设置访问权限，本例为 http://demo.polyv.net/demo/appkey.php

```objective-c
    NSData* data = [NSData dataWithContentsOfURL:[NSURL URLWithString:@"http://demo.polyv.net/demo/appkey.php"]];
    NSArray*config =[PolyvUtil decryptUserConfig:data];
    if ([config count]!=4) {
        NSLog(@"加载token失败");
        
    }else{
        [[PolyvSettings sharedInstance] setDownloadDir:[NSHomeDirectory() stringByAppendingPathComponent:@"Documents/plvideo/a"]];
        [[PolyvSettings sharedInstance] initVideoSettings:[config objectAtIndex:1] Readtoken:[config objectAtIndex:2] Writetoken:[config objectAtIndex:3] UserId:[config objectAtIndex:0]];
    }
    
```




##SDK使用

### demo项目

   sdk的大部分调用演示都在 https://github.com/easefun/polyv-ios-client-demo 里面包括了，可以下载demo项目参考。

### SDK 视频播放器

播放器分两种：

1. <a href="https://github.com/easefun/polyv-ios-sdk/wiki/PLVMoviePlayerController">PLVMoviePlayerController播放器</a>

2. <a href="https://github.com/easefun/polyv-ios-sdk/wiki/SkinVideoViewController">自定义皮肤播放器</a>

### 视频下载

视频下载器支持断点续传，后台下载，<a href="https://github.com/easefun/polyv-ios-sdk/wiki/download">具体说明</a>

### 视频上传

上传通过http上传，支持断点续传

<a href="https://github.com/easefun/polyv-ios-sdk/wiki/upload">视频上传参考 </a>

