polyv sdk需要userid, readtoken, writetoken ,secretkey几个参数才能解密播放视频。

一般这些参数放在服务器上，app在启动之前从服务器获取到。

为了防止app端嗅探这几个参数，需要对传输的内容加密，

- 以下是php的例子：

http://demo.polyv.net/demo/appkey2.php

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


- 在sdk里面获取已加密的内容
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
  NSData* data = [NSData dataWithContentsOfURL:[NSURL URLWithString:@"http://demo.polyv.net/demo/appkey2.php"]];
  NSString*aeskey=@"1234567812345678";
  NSString*ivstring=@"1234567812345678";
    
  NSString*base64String =[[NSString alloc] initWithData:data encoding:NSUTF8StringEncoding];
  NSString *newBase64String = [[base64String componentsSeparatedByCharactersInSet:[NSCharacterSet newlineCharacterSet]]     componentsJoinedByString:@""];
  NSData *decodedData = [[NSData alloc] initWithBase64EncodedString:newBase64String options:0];
  NSData* bytes = [ivstring dataUsingEncoding:NSUTF8StringEncoding];
  Byte *iv = (Byte *)[bytes bytes];
  NSData*endata = [PolyvUtil AES128DecryptedDataWithKey:aeskey iv:iv data:decodedData];
  NSString * decryptString = [[NSString alloc] initWithData:endata encoding:NSUTF8StringEncoding];
  NSArray *config = [decryptString componentsSeparatedByString:@","];
  //设置下载目录
  [[PolyvSettings sharedInstance] setDownloadDir:[NSHomeDirectory() stringByAppendingPathComponent:@"Documents/plvideo/a"]];
  [[PolyvSettings sharedInstance] initVideoSettings:[config objectAtIndex:1] Readtoken:[config objectAtIndex:2] Writetoken:[config objectAtIndex:3] UserId:[config objectAtIndex:0]];
```

** Polyv后台提供的加密串只做演示使用，由于加密方式是固定的，所以容易被破解，正式使用要求自己做按以上方式做加密字符串。**
