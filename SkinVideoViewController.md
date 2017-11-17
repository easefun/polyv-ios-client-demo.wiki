SkinVideoViewController
--
SkinVideoViewController是继承了PLVMoviePlayerController的播放器，实现了一些常用皮肤控件如播放，暂停，进度条，多码率选择，弹幕输入和显示，屏幕全屏旋转等。

你可以通过两种方式来展示视频

* 弹出浮动窗口，视频不设置在任何viewcontroller

```objective-c
    if (!self.videoController) {
        
        self.videoController = [[SkinVideoViewController alloc] initWithFrame:CGRectMake(0, 0, 320, 240)];
        [self.videoPlayer configObserver];
        __weak typeof(self)weakSelf = self;
        [self.videoController setDimissCompleteBlock:^{
            [weakSelf.videoController stop];
            weakSelf.videoController = nil;
            
        }];
        [self.videoController showInWindow];
    }
    [self.videoController setVid:@""];
```

* 在viewController上放置视频播放器

```objective-c
    self.videoPlayer = [[SkinVideoViewController alloc] initWithFrame:CGRectMake(0, 0, 320, 240)];
    [self.videoPlayer setHeadTitle:self.video.title];
    [self.view addSubview:self.videoPlayer.view];
    [self.videoPlayer setParentViewController:self];
    UIImage*logo = [UIImage imageNamed:@"pvlogo.png"];
    
    [self.videoPlayer setLogo:logo location:PvLogoLocationTopLeft size:CGSizeMake(70,30) alpha:0.8];
    [self.videoPlayer setVid:@""];
```
## 方法

- (instancetype)initWithFrame:(CGRect)frame;  初始化大小

- (void)showInWindow;  浮动弹出窗口

- (void)dismiss; 关闭浮动显示窗口
 
- (void)setVid:(NSString *)vid; 设置要播放的vid

- (void)enableTeaser:(BOOL)enable;设置是否播放片头

- (void)setHeadTitle:(NSString*)headtitle; 设置播放器头部显示标题

- (void)setLogo:(UIImage*)image location:(int)location size:(CGSize)size alpha:(CGFloat)alpha;设置播放器logo

- (void)setNavigationController:(UINavigationController*)navigationController; 如果播放器设置在用navigationController push出来的viewcontroller里面，需要把navigationController设置进来，点击左上角返回按钮，才可以执行popViewControllerAnimated

- (void)setParentViewController:(UIViewController*)viewController;  播放器所在的父窗口

- (void)setParam1:(NSString*)param1;  额外参数，用来跟踪出错用户


## 设置通知监听

播放器所在viewcontroller需要设置和取消监听播放事件通知

```objective-c
    -(void)viewWillAppear:(BOOL)animated{
        [self.videoPlayer configObserver];
    }

    -(void)viewDidDisappear:(BOOL)animated {
     [self.videoPlayer cancelObserver];
    }

```

## 全屏回调

```objective-c
    [self.videoPlayer setFullscreenBlock:^{
       NSLog(@"全屏了");
    }];
    [self.videoPlayer setShrinkscreenBlock:^{
       NSLog(@"小屏");
    }];

```

## 播放/暂停回调

```objective-c
    [self.videoPlayer setPlayButtonClickBlock:^{
        NSLog(@"user click play button");
    }];
    [self.videoPlayer setPauseButtonClickBlock:^{
        NSLog(@"user click pause button");
    }];

```

## 播放完成回调

MPMoviePlayerPlaybackDidFinishNotification通知也会在切换清晰度时调用，所以不可以直接作为视频播放完成的判断依据。在播放器中提供一个接口判断视频播放完成

```objective-c
    [self.videoPlayer setWatchCompletedBlock:^{
        NSLog(@"user watching completed");
    }];

```

## 自动续播(初始setVid时设置)

```objective-c
    [self.videoPlayer setWatchStartTime:sec];

```

## 主动seek到某一播放位置(播放中)

```objective-c
    [self.videoPlayer setCurrentPlaybackTime:sec];

```

