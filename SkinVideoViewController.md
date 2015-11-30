SkinVideoViewController
--
SkinVideoViewController是继承了PLVMoviePlayerController的播放器，实现了一些常用皮肤控件如播放，暂停，进度条，多码率选择，弹幕输入和显示，屏幕全屏旋转等。

你可以通过两种方式来展示视频

1. 弹出浮动窗口，视频不设置在任何viewcontroller

```objective-c
    self.videoPlayer = [[SkinVideoViewController alloc] initWithFrame:CGRectMake(0, 0, 320, 240)];
    [self.videoPlayer setVid:@""];
    [self.videoPlayer showInWindow];
```
2. 在viewController上放置视频播放器

```objective-c
    self.videoPlayer = [[SkinVideoViewController alloc] initWithFrame:CGRectMake(0, 0, 320, 240)];
    [self.videoPlayer setHeadTitle:self.video.title];
    [self.view addSubview:self.videoPlayer.view];
    [self.videoPlayer setParentViewController:self];
    [self.videoPlayer setVid:@""];
```
 



