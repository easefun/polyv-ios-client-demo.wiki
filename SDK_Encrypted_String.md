## SDK 加密串的设计

polyv SDK 需要用户提供 `userid`、`readtoken`、`writetoken`、`secretkey`几个配置信息才能解密播放视频。

一般这些参数放在服务器上，APP 在启动之前从服务器获取并配置。

为防止 APP 端被嗅探这几个参数，需要对传输的内容进行加密。因此，就有了 `SDK加密串 `——在服务器端进行加密，APP端对应的进行解密。保利威视后台提供的 `SDK加密串 ` 只是一种固定的加密方式，仅做演示使用。

## 正式使用解决方案

用户基于安全，应在自己的服务器设计自己的加密方式，并对应的在 APP 做相应的解密操作。如下例子：

### 服务器端 PHP 加密例子：

[http://demo.polyv.net/demo/appkey2.php](http://demo.polyv.net/demo/appkey2.php)

```php
<?php
	$privateKey = "1234567812345678";//用来加密传输内容的key，需要跟app里面解密的aeskey一致
	$iv     = "1234567812345678";

	$userid = "你的userid";
	$secretkey = "你的secretkey";
	$readtoken = "你的readtoken";
	$writetoken = "你的writetoken";
	$plainstring = $userid.",".$secretkey.",".$readtoken.",".$writetoken;

	$encrypted = mcrypt_encrypt(MCRYPT_RIJNDAEL_128, $privateKey, $plainstring, MCRYPT_MODE_CBC, $iv);

	echo(base64_encode($encrypted));
?>
```

### APP 端解密并配置：

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
	NSData* data = [NSData dataWithContentsOfURL:[NSURL URLWithString:@"http://demo.polyv.net/demo/appkey2.php"]];
	NSString *aeskey = @"1234567812345678";
	NSString *ivstring = @"1234567812345678";
	
	NSString *base64String = [[NSString alloc] initWithData:data encoding:NSUTF8StringEncoding];
	NSString *newBase64String = [[base64String componentsSeparatedByCharactersInSet:[NSCharacterSet newlineCharacterSet]]     componentsJoinedByString:@""];
	NSData *decodedData = [[NSData alloc] initWithBase64EncodedString:newBase64String options:0];
	NSData *bytes = [ivstring dataUsingEncoding:NSUTF8StringEncoding];
	Byte *iv = (Byte *)[bytes bytes];
	NSData *endata = [PolyvUtil AES128DecryptedDataWithKey:aeskey iv:iv data:decodedData];
	NSString *decryptString = [[NSString alloc] initWithData:endata encoding:NSUTF8StringEncoding];
	NSArray *config = [decryptString componentsSeparatedByString:@","];
	
	// 配置用户信息
	[[PolyvSettings sharedInstance] setDownloadDir:[NSHomeDirectory() stringByAppendingPathComponent:@"Documents/plvideo/a"]];
	[[PolyvSettings sharedInstance] initVideoSettings:[config objectAtIndex:1] Readtoken:[config objectAtIndex:2] Writetoken:[config objectAtIndex:3] UserId:[config objectAtIndex:0]];
	return YES;
}
```