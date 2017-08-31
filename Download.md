Polyv Video Downloader
--

视频下载分加密视频和非加密视频下载，加密视频下载的文件为m3u8,非加密视频为mp4

下载的类有新旧两个版本，分别为VideoDownloader,PvUrlSessionDownload.

_VideoDownloader因不支持后台下载，不再维护，新版的PvUrlSessionDownload使用NSURLSession支持后台下载，需要ios7以上支持。_

这里只演示如何使用PvUrlSessionDownload下载视频。


调用方式：

```objective-c
    _vid = @"";
    //初始化下载器，level的取值分别为流畅 1，高清 2，超清3
    _downloader = [[PvUrlSessionDownload alloc]initWithVid:_vid level:1];
    //设置下载代理为自身，需要实现四个代理方法
    [_downloader setDownloadDelegate:self];
    //开始下载视频
     [_downloader start];
```

<!-- //如果设置的码率不存在，就会下载默认最高清的码率，该码率参数可以通过_downloader.level获得 -->

代理方法设置

```objective-c
#pragma download delegate
// 下载失败回调
- (void)dataDownloadFailed:(PvUrlSessionDownload *)downloader withVid:(NSString *)vid reason:(NSString *)reason {
}

// 实时获取下载进度百分比回调
- (void)dataDownloadAtPercent:(PvUrlSessionDownload *)downloader withVid:(NSString *)vid percent: (NSNumber *)aPercent {
}

// 实时下载速率回调
- (void)dataDownloadAtRate:(PvUrlSessionDownload *)downloader withVid:(NSString *)vid rate:(NSNumber *)aRate {
}

// 下载状态回调
- (void)downloader:(PvUrlSessionDownload *)downloader withVid:(NSString *)vid didChangeDownloadState:(PLVDownloadState)state {
    switch (state) {
        case PLVDownloadStatePreparing:{
            
        }break;
        case PLVDownloadStateReady:{
            NSLog(@"%@ 任务创建", vid);
        }break;
        case PLVDownloadStateRunning:{
            NSLog(@"%@ 任务开始", vid);
        }break;
        case PLVDownloadStateStopping:{
            NSLog(@"%@ 正在停止", vid);
        }break;
        case PLVDownloadStateStopped:{
            NSLog(@"%@ 任务停止", vid);
        }break;
        case PLVDownloadStateSuccess:{
           NSLog(@"%@ 任务完成", vid);
        }break;
        case PLVDownloadStateFailed:{
            
        }break;
        default:{}break;
    }
}
```

要实现后台下载，需要在AppDelegate 和 PvUrlSessionDownload对象所在位置做一些配置

__`AppDelegate.m`__

```objective-c
-(void)application:(UIApplication *)application handleEventsForBackgroundURLSession:(NSString *)identifier completionHandler:(nonnull void (^)())completionHandler
{
    // 后台会话完成时，发布通知
    NSDictionary *userInfo = @{PLVSessionIdKey: identifier,
                               PLVBackgroundSessionCompletionHandlerKey: completionHandler};
    
    [[NSNotificationCenter defaultCenter] postNotificationName:PLVBackgroundSessionUpdateNotification object:self userInfo:userInfo];
}
```

__PvUrlSessionDownload对象所在位置__

```objective-c
// 监听通知
    [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(handleBackgroundSession:) name:PLVBackgroundSessionUpdateNotification object:nil];

// 响应通知
- (void)handleBackgroundSession:(NSNotification *)notification {
    // AppDelegate 执行 -application:handleEventsForBackgroundURLSession:completionHandler: 才把 block 属性赋值
    if ([notification.userInfo[PLVSessionIdKey] isEqualToString:_downloader.sessionId]) {
        _downloader.completeBlock = notification.userInfo[PLVBackgroundSessionCompletionHandlerKey];
    }
}
```