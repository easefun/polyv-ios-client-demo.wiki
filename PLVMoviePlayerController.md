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