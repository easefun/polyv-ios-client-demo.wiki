Polyv Video Downloader
--

视频下载分加密视频和非加密视频下载，加密视频下载的文件为m3u8,非加密视频为mp4

下载的类有新旧两个版本，分别为VideoDownloader,PvUrlSessionDownload.

_VideoDownloader因不支持后台下载，不再维护，新版的PvUrlSessionDownload使用NSURLSession支持后台下载，需要ios7以上支持。_

这里只演示如何使用PvUrlSessionDownload下载视频。

PvUrlSessionDownload只能同时下载单个视频，多个视频下载，需要一个完成之后再接下一个。

调用方式：
```objective-c
    _vid = @"";
    //初始化下载器
    _downloader = [PvUrlSessionDownload sharedInstance];
    //设置下载代理为自身，需要实现四个代理方法
    [_downloader setDownloadDelegate:self];
   
    //要配合AppDelegate设置实现后端下载
    [_downloader setCompleteBlock:^{
        AppDelegate *appDelegate = (AppDelegate *)[[UIApplication sharedApplication] delegate];
        
        if(appDelegate.backgroundSessionCompletionHandler)
        {
            void (^handler)() = appDelegate.backgroundSessionCompletionHandler;
            
            appDelegate.backgroundSessionCompletionHandler = nil;

            handler();
        }
        
    }];
    //开始下载流畅码率视频，level的取值分别为流畅 1，高清 2，超清3
    //如果设置的码率不存在，就会下载默认最高清的码率，该码率参数可以通过_downloader.level获得
     [_downloader startNewDownlaodVideo:_vid level:1];
```

代理方法设置

```objective-c
#pragma download delegate
//下载被停止
- (void) dataDownloadStop:(PvUrlSessionDownload*)downloader withVid:(NSString *)vid{
    
}
//下载完成
- (void) downloadDidFinished:(PvUrlSessionDownload*)downloader withVid: (NSString *) vid{
  
}
- (void) dataDownloadFailed:(PvUrlSessionDownload*)downloader withVid: (NSString *) vid reason:(NSString *)reason{
 //下载失败
    
}

- (void) dataDownloadAtPercent:(PvUrlSessionDownload*)downloader withVid:(NSString*)vid percent:(NSNumber *) percent{
    //下载进度
}

```

要实现后端下载，需要在AppDelegate里面做一些配置

```objective-c
//AppDelegate.h里面增加属性
@property (copy) void (^backgroundSessionCompletionHandler)();

//AppDelegate.m里面添加实现
-(void)application:(UIApplication *)application handleEventsForBackgroundURLSession:(nonnull NSString *)identifier completionHandler:(nonnull void (^)())completionHandler
{
    self.backgroundSessionCompletionHandler = completionHandler;
}
```

