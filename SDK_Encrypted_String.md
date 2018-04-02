## 如何传递secretkey 和 SDK加密串的设计

polyv SDK 需要用户提供 `userid`、`readtoken`、`writetoken`、`secretkey`几个配置信息才能解密播放视频。

一般这些参数放在服务器上，APP 在启动之前从服务器获取并配置。

为防止 APP 端被嗅探这几个参数，需要对传输的内容进行加密。因此，就有了 `SDK加密串 `——在服务器端进行加密，APP端对应的进行解密。保利威视后台提供的 `SDK加密串 ` 只是一种固定的加密方式，仅做演示使用。

## 正式使用解决方案

用户基于安全，应在自己的服务器设计自己的加密方式，并对应的在 APP 做相应的解密操作。并保证接口https协议。如下例子：

### 服务器端 PHP 加密例子：

[https://demo.polyv.net/demo/appkey2.php](https://demo.polyv.net/demo/appkey2.php)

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
### Java例子:

```java
            String plainString = userid + "," + secretkey + "," + readtoken
                    + "," + writetoken;

            String key = "1234567812345678";
            String iv = "1234567812345678";

            Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");
            int blockSize = cipher.getBlockSize();

            byte[] dataBytes = plainString.getBytes();
            int plaintextLength = dataBytes.length;
            if (plaintextLength % blockSize != 0) {
                plaintextLength = plaintextLength + (blockSize - (plaintextLength % blockSize));
            }

            byte[] plaintext = new byte[plaintextLength];
            System.arraycopy(dataBytes, 0, plaintext, 0, dataBytes.length);

            SecretKeySpec keyspec = new SecretKeySpec(key.getBytes(), "AES");
            IvParameterSpec ivspec = new IvParameterSpec(iv.getBytes());

            cipher.init(Cipher.ENCRYPT_MODE, keyspec, ivspec);
            byte[] encrypted = cipher.doFinal(plaintext);
            String baseString = Base64.encode(encrypted);
            System.out.println(baseString);



```
### iOS 端解密和配置：

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
	NSData *data = [NSData dataWithContentsOfURL:[NSURL URLWithString:@"http://demo.polyv.net/demo/appkey2.php"]];
	NSString *aesKey = @"1234567812345678";
	NSString *aesIv = @"1234567812345678";
	
	NSArray *config = [PolyvUtil decryptUserConfig:data key:aesKey iv:aesIv];
	
	// 配置用户信息
	[[PolyvSettings sharedInstance] setDownloadDir:[NSHomeDirectory() stringByAppendingPathComponent:@"Documents/plvideo/a"]];
	[[PolyvSettings sharedInstance] initVideoSettings:[config objectAtIndex:1] Readtoken:[config objectAtIndex:2] Writetoken:[config objectAtIndex:3] UserId:[config objectAtIndex:0]];
	return YES;
}
```
### Android 端解密和配置
```java
public class PolyvApplication extends Application {
        @Override
	public void onCreate() {
             new LoadConfigTask().execute();
             PolyvSDKClient client = PolyvSDKClient.getInstance();
             //初始化SDK设置
             client.initSetting(getApplicationContext());
        }

        private class LoadConfigTask extends AsyncTask<String, String, String> {

	    @Override
	    protected String doInBackground(String... params) {
		String config = PolyvSDKUtil.getUrl2String("http://demo.polyv.net/demo/appkey2.php");
		if (TextUtils.isEmpty(config)) {
		    try {
			throw new Exception("没有取到数据");
		    } catch (Exception e) {
			e.printStackTrace();
		    }
		}

		return config;
	}

	@Override
	protected void onPostExecute(String config) {
		PolyvSDKClient client = PolyvSDKClient.getInstance();
		String iv = "1234567812345678";
		String aeskey = "1234567812345678";
		client.setConfig(config, aeskey, iv);
	}
    }
}
```

### 保证服务端接口稳定

服务器端接口不稳定可能引起加密串无法获取，app播放视频会出现无法解码播放的错误。
程序上对接口请求需要做多次重试。


- 一个建议是（加密串和一些不会经常改动的配置）利用CDN加速和缓存，保证高可用性。

 - 另外一个方案做多一个备点地址，例如：
https://demo.polyv.net/demo/appkey2.php 请求和重试都失败，程序需要去请求
https://demo-backup.polyv.net/demo/appkey2.php
