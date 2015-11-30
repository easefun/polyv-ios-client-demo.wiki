Polyv iOS sdk集成文档
--
##简介
polyv-ios-sdk替开发者解决在iOS下开发保利威视视频应用的授权，播放，下载，上传等问题。

##开发前准备
需要在保利威视后台打开系统设置->接口API，找到`userId`,`writetoken`,`readtoken`,`secretkey`


##安装

* 下载本项目zip包解压，将libpolyvSDK.a和libpolyvSDK目录拖动到自己项目中.

* 选择项目->Build Phases->Link Binary With Libraries，点击下方+号，分别添加`MobileCoreServices.framework`,`SystemConfiguration.framework`,`libz.dylib`,`libsqlite3.0.dylib`

##PolyvSettings初始化

初始化最好写在AppDelegate里面，避免执行initVideoSettings多次。
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{    // Override point for customization after application launch.
    //设置下载目录
    [[PolyvSettings sharedInstance] setDownloadDir:[NSHomeDirectory() stringByAppendingPathComponent:@"Documents/plvideo/a"]];
    //执行初始化
    [[PolyvSettings sharedInstance] initVideoSettings:@"DFZhoOnkQf" Readtoken:@"nsJ7ZgQMN0-QsVkscukWt-qLfodxoDFm" Writetoken:@"Y07Q4yopIVXN83n-MPoIlirBKmrMPJu0" UserId:@"sl8da4jjbx"];
    
    
    return YES;
}

- (void)applicationDidBecomeActive:(UIApplication *)application
{
    //重载设置
     [[PolyvSettings sharedInstance]  reloadSettings];
}
```
secretkey等变量直接写入代码中，仅供测试使用。
实际使用中，建议从app服务器获取加密后的token，在app解密后再做初始化操作。


##播放器
