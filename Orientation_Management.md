## 项目基本设置

配置设置支持方向（Device Orientation）：横屏竖屏都需要支持。

![](https://ws2.sinaimg.cn/large/006tKfTcgy1fj2wocdf4jj30e004wwef.jpg)

且 iOS 系统必须允许旋转屏幕。

## 全局设置方案 - 父控制器统一控制子控制器的旋转方向

父控制器，如容器视图控制器（UINavigationController、UINavigationController等），可统一管理其子视图控制器的屏幕旋转。

具体实现参见项目中的 [`RootViewViewController`](https://github.com/easefun/polyv-ios-client-demo/blob/master/polyvSDK/Classes/Main/RootViewViewController.m)。

我们在该 **父控制器** 添加如下代码：

```objective-c
// 哪些子控制器支持自动转屏
- (BOOL)shouldAutorotate{
	UIViewController *vc = self.viewControllers[self.selectedIndex];
	if ([vc isMemberOfClass:[UINavigationController class]]) {
		UIViewController *topVC = ((UINavigationController *)vc).topViewController;
		if ([topVC isMemberOfClass:[DetailViewController2 class]] || [topVC isMemberOfClass:[DetailViewController class]]) {
			return YES;
		}
	}
	return NO;
}

// 子控制支持哪些屏幕方向
- (UIInterfaceOrientationMask)supportedInterfaceOrientations{
	UIViewController *vc = self.viewControllers[self.selectedIndex];
	if ([vc isMemberOfClass:[UINavigationController class]]){
		UINavigationController *nav = (UINavigationController *)vc;
		if ([nav.topViewController isMemberOfClass:[DetailViewController2 class]] || [nav.topViewController isMemberOfClass:[DetailViewController class]]) {
			return UIInterfaceOrientationMaskAllButUpsideDown;
		}else { // 其他子控制器支持转屏方向
			return UIInterfaceOrientationMaskPortrait;
		}
	}
	return UIInterfaceOrientationMaskPortrait;
}
```

**说明**

- 上述代码只允许 `DetailViewController2` 和 `DetailViewController` 自动旋转屏幕（或者准确的说是让旋转屏幕时只有这两个控制器作出响应），其他子控制器只支持竖屏；

- 上述是通过匹配类的方式确定某个控制器类的对象，只是作为一种参考方式，你也可以灵活运用其他方式确定控制器的旋转方向。

## 局部设置方案 - 在视图控制器中控制屏幕旋转

通过实现以下三个方法可实现视图控制器对屏幕旋转的管理：

- `- shouldAutorotate`
- `- supportedInterfaceOrientations`
- `- preferredInterfaceOrientationForPresentation`

但当我们的视图控制器包含在容器视图控制器中时，就手足无措了。我们可以通过分类覆盖容器视图控制器这几个方法的实现。具体实现参见 [UINavigationController+Orientation](https://github.com/easefun/polyv-ios-client-demo/blob/master/polyvSDK/Classes/Main/UINavigationController%2BOrientation.m)、[UITabBarController+Orientation](https://github.com/easefun/polyv-ios-client-demo/blob/master/polyvSDK/Classes/Main/UITabBarController%2BOrientation.m)。即在分类中添加如下代码，或直接把这两个分类拖入工程编译。

目前 Demo 中就采用了这种方案。该方案，可以灵活分别设置视图控制器的旋转，更符合实际需求。

注意：一旦在工程中加入分类，在编译过程中就会覆盖该类所有对象的默认实现。

UINavigationController 分类：

```objective-c
//// .h
- (BOOL)shouldAutorotate;
- (UIInterfaceOrientationMask)supportedInterfaceOrientations;
- (UIInterfaceOrientation)preferredInterfaceOrientationForPresentation;

//// .m
- (BOOL)shouldAutorotate{
	return self.topViewController.shouldAutorotate;
}
- (UIInterfaceOrientationMask)supportedInterfaceOrientations{
	return self.topViewController.supportedInterfaceOrientations;
}
- (UIInterfaceOrientation)preferredInterfaceOrientationForPresentation{
	return self.topViewController.preferredInterfaceOrientationForPresentation;
}
```

UITabBarController 分类：

```objective-c
//// .h
- (BOOL)shouldAutorotate;
- (UIInterfaceOrientationMask)supportedInterfaceOrientations;

//// .m
- (BOOL)shouldAutorotate{
	return self.selectedViewController.shouldAutorotate;
}
- (UIInterfaceOrientationMask)supportedInterfaceOrientations{
	return self.selectedViewController.supportedInterfaceOrientations;
}
```

## 关于 `SkinVideoViewController` 的两种模式的旋转方式

`SkinVideoViewController` 在使用时有两种方式：

- 添加到视图（`UIView`）上；

- 添加到窗口上（`- showInWindow`）。

这两种方式在全屏时，分别使用两种不同实现方式：

- 添加到视图上的 `SkinVideoViewController` 是随父控制器（即所在的视图控制器）旋转而旋转、全屏的，如 `DetailViewController2` 和 `DetailViewController` 中的实现，因此要设置 `DetailViewController2` 和 `DetailViewController` 支持自动旋转；

- 添加到窗口上的 `SkinVideoViewController` 不受父控制器影响，旋转屏幕或点击全屏按钮都可以全屏/退出全屏，如 `DownloadListTableViewController` 中的实现。