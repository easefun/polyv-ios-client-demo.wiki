## iOS ATS 支持
保利威视点播 iOS SDK 现已全面支持 ATS（App Transport Security），所有 API 以及视频文件都已使用 HTTPS 协议。用户需使用最新版本iOS SDK即可完成 ATS 升级。



## 配置

在项目 info.plist 中添加以下内容：

```xml
	<!-- 添加配置 -->
	<key>NSAppTransportSecurity</key>
	<dict>
		<key>NSExceptionDomains</key>
		<dict>
			<key>localhost</key>
			<dict>
				<key>NSTemporaryExceptionAllowsInsecureHTTPSLoads</key>
				<false/>
				<key>NSIncludesSubdomains</key>
				<true/>
				<key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
				<true/>
				<key>NSTemporaryExceptionMinimumTLSVersion</key>
				<string>1.0</string>
				<key>NSTemporaryExceptionRequiresForwardSecrecy</key>
				<false/>
			</dict>
		</dict>

	</dict>
```