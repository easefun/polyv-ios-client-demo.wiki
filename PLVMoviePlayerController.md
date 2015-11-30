PLVMoviePlayerController
--
继承自MPMoviePlayerController，你可以当作MPMoviePlayerController使用，详情可参考苹果官方文档：https://developer.apple.com/library/prerelease/ios/documentation/MediaPlayer/Reference/MPMoviePlayerController_Class/index.html

你可以通过URL或文件地址设置播放视频。
例如：
```objective-c
PLVMoviePlayerController *player =
        [[PLVMoviePlayerController alloc] initWithContentURL: myURL];
[player prepareToPlay];
[player.view setFrame: myView.bounds];  // player's frame must match parent's
[myView addSubview: player.view];
// ...
[player play];
```
_iOS9之后MPMoviePlayerController虽然刚刚被Deprecated，但短期内MPMoviePlayerController还是可以持续使用。_
_Polyv iOS SDK正在跟进，准备推出新的播放器。_

##方法

initWithVid  传递vid并初始化一个播放器

setVid 播放器设置vid

getLevel 获取当前视频的有多少个码率

switchLevel 切换码率

initWithLocalMp4 播放本地mp4，mp4必须下载完成

videoInfoDidLoaded 视频信息加载完成会执行此方法，同时发出NotificationVideoInfoLoaded通知

getPid 当前播放的sessionId

getVid 当前播放的视频的vid

##创建和初始化对象

* 方法名：

`-(id)initWithVid:(NSString*)vid;`

>参数说明：
`vid:视频ID`

>返回：PLVMoviePlayerController播放器对象，播放自适应码率的视频(根据当前网络带宽情况自动选择)

* 方法名:

`-(id)initWithVid:(NSString*)vid level:(int)level;`

>参数说明：
`vid:视频ID`
`level：指定码率 范围：1，2，3选其中之一，分别代表流畅，高清，超清码率`

>返回：PLVMoviePlayerController播放器对象

```objective-c
  NSString* _vid = @"";

  self.videoPlayer = [[PLVMoviePlayerController alloc]initWithVid:_vid];
  [self.view addSubview:self.videoPlayer.view];
  [self.videoPlayer.view setFrame:CGRectMake(0,0,320,240)];
```

###控制播放

* 准备播放 加载视频数据到缓存，当调用play方法时如果没有准备好会自动调用此方法

> - (void) prepareToPlay

* 播放

> - (void)play;

* 暂停

> - (void)pause;

* 停止

> - (void)stop;

* 向前定位

> - (void)beginSeekingForward

* 向后定位

> - (void) beginSeekingBackward

* 停止快进/快退

> - (void) endSeeking

* seek到某个时间点，参数：秒

> - (void) setCurrentPlaybackTime

* 设置播放速率，默认1为正常播放速率

> - (void) setCurrentPlaybackRate


##访问视频时长

* 视频总长度(秒)
>@property(nonatomic, readonly) NSTimeInterval duration

* 视频可播放时长，进度条已经缓存部分(秒)
>@property(nonatomic, readonly) NSTimeInterval playableDuration

* 当前播放进度的秒数(秒)
> @property(nonatomic) NSTimeInterval currentPlaybackTime;


##事件通知

要收到播放器播放中各种事件通知，需要设置接收事件类型，例如:

```objective-c
    //设置视频网络加载状态改变
    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(movieLoadStateDidChange:)
                                                 name:MPMoviePlayerLoadStateDidChangeNotification
                                               object:nil];
    
    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(moviePlayBackDidFinish:)
                                                 name:MPMoviePlayerPlaybackDidFinishNotification
                                               object:nil];
      
    [[NSNotificationCenter defaultCenter] addObserver:self
                                             selector:@selector(moviePlayerPlaybackStateDidChangeNotification:)
                                                 name:MPMoviePlayerPlaybackStateDidChangeNotification
                                               object:nil];

...

- (void) movieLoadStateDidChange:(NSNotification*)notification
{

    MPMoviePlayerController *moviePlayer = [notification object];
 
    if ([moviePlayer loadState] != MPMovieLoadStateUnknown) {
        NSLog(@"视频加载完成了");
        
    }
    
}

```

* MPMoviePlayerScalingModeDidChangeNotification	    视频缩放填充模式发生改变
* MPMoviePlayerPlaybackDidFinishNotification	    视频播放完成或用户手动退出，具体完成原因可以通过通知userInfo中的key为MPMoviePlayerPlaybackDidFinishReasonUserInfoKey的对象获取
* MPMoviePlayerPlaybackStateDidChangeNotification	    播放状态改变，可配合playbakcState属性获取具体状态
* MPMoviePlayerLoadStateDidChangeNotification	    视频网络加载状态改变
* MPMoviePlayerNowPlayingMovieDidChangeNotification	    当前播放的媒体内容发生改变
* MPMoviePlayerWillEnterFullscreenNotification	    将要进入全屏
* MPMoviePlayerDidEnterFullscreenNotification	    进入全屏后
* MPMoviePlayerWillExitFullscreenNotification	    将要退出全屏
* MPMoviePlayerDidExitFullscreenNotification	    退出全屏后
* MPMoviePlayerIsAirPlayVideoActiveDidChangeNotification	    当媒体开始通过AirPlay播放或者结束AirPlay播放
* MPMoviePlayerReadyForDisplayDidChangeNotification	    视频显示状态改变
* MPMovieMediaTypesAvailableNotification	    确定了媒体可用类型后
* MPMovieSourceTypeAvailableNotification	    确定了媒体来源后
* MPMovieDurationAvailableNotification	    确定了媒体播放时长后
* MPMovieNaturalSizeAvailableNotification	    确定了媒体的实际尺寸后
* MPMoviePlayerThumbnailImageRequestDidFinishNotification	    缩略图请求完成之后
* MPMediaPlaybackIsPreparedToPlayDidChangeNotification	    做好播放准备后