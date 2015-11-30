Polyv video Upload
--

视频上传支持断点续传，以下代码演示如何把一个视频压缩，并且上传

```objective-c
    //原始视频地址
    NSURL *videoURL = ... ;
    //压缩之后的临时文件
    NSURL *outputURL = [NSURL fileURLWithPath:[NSTemporaryDirectory() stringByAppendingPathComponent:@"temp.mov"]];
    //压缩之前最好显示UIActivityIndicatorView和UILabel说明正在压缩。。。
    [self convertVideoToLowQuailtyWithInputURL:videoURL outputURL:outputURL handler:^(AVAssetExportSession *exportSession)
     {
        //压缩完毕进行上传
         if (exportSession.status == AVAssetExportSessionStatusCompleted)
         {
             [self.urlTextView setText:nil];
             [self.imageView setImage:nil];
             [self.progressBar setProgress:.0];
             [self dismissViewControllerAnimated:YES
                                      completion:^{
                                          NSString* type = [info valueForKey:UIImagePickerControllerMediaType];
                                          CFStringRef typeDescription = (UTTypeCopyDescription((__bridge CFStringRef)(type)));
                                          NSString* text = [NSString stringWithFormat:NSLocalizedString(@"Uploading %@…", nil), typeDescription];
                                          CFRelease(typeDescription);
                                          [self.statusLabel setText:text];
                                          [self.imageOverlay setHidden:NO];
                                          [self.chooseFileButton setEnabled:NO];
                                          
                                          
                                          [self uploadVideoFromURL:outputURL];
                                      }];

         }
         else
         {
             printf("error\n");
             
         }
    }];

    

```

压缩视频的代码


```objective-c
/**压缩视频大小*/
- (void)convertVideoToLowQuailtyWithInputURL:(NSURL*)inputURL
                                   outputURL:(NSURL*)outputURL
                                     handler:(void (^)(AVAssetExportSession*))handler
{
    [[NSFileManager defaultManager] removeItemAtURL:outputURL error:nil];
    AVURLAsset *asset = [AVURLAsset URLAssetWithURL:inputURL options:nil];
    AVAssetExportSession *exportSession = [[AVAssetExportSession alloc] initWithAsset:asset presetName:AVAssetExportPresetMediumQuality];
    exportSession.outputURL = outputURL;
    exportSession.outputFileType = AVFileTypeQuickTimeMovie;
    [exportSession exportAsynchronouslyWithCompletionHandler:^(void)
     {
         handler(exportSession);
     }];
}
```

上传视频

```objective-c
- (void)uploadVideoFromURL:(NSURL*)url
{
    PLVData*uploadData = [[PLVData alloc] initWithData:[NSData dataWithContentsOfURL:url]];

    PLVResumableUpload *upload = [[PLVResumableUpload alloc] initWithURL:@"http://v.polyv.net:1080/files/" data:uploadData fingerprint:[url absoluteString]];
    NSString * ext = @"mov";
    NSMutableDictionary* extraInfo = [[NSMutableDictionary alloc]init];
    [extraInfo setValue:ext forKey:@"ext"];
    [extraInfo setValue:@"标题" forKey:@"title"];
    [extraInfo setValue:@"视频描述 upload demo video" forKey:@"desc"];
    [upload setExtraInfo:extraInfo];
    upload.progressBlock = [self progressBlock];
    upload.resultBlock = [self resultBlock];
    upload.failureBlock = [self failureBlock];
    [upload start];
}
```

上传进度和结果block代码

```objective-c

- (void(^)(NSInteger bytesWritten, NSInteger bytesTotal))progressBlock
{
    return ^(NSInteger bytesWritten, NSInteger bytesTotal) {
        float progress = (float)bytesWritten / (float)bytesTotal;
        if (isnan(progress)) {
            progress = .0;
        }
        [self.progressBar setProgress:progress];
    };
}

- (void(^)(NSError* error))failureBlock
{
    return ^(NSError* error) {
        NSLog(@"Failed to upload file due to: %@", error);
        [self.chooseFileButton setEnabled:YES];
        NSString* text = self.urlTextView.text;
        text = [text stringByAppendingFormat:@"\n%@", [error localizedDescription]];
        [self.urlTextView setText:text];
        [self.statusLabel setText:NSLocalizedString(@"Failed!", nil)];
        [[[UIAlertView alloc] initWithTitle:NSLocalizedString(@"Error",nil)
                                   message:[error localizedDescription]
                                   delegate:nil cancelButtonTitle:NSLocalizedString(@"OK",nil) otherButtonTitles:nil] show];
    };
}

- (void(^)(NSData* serverResponse))resultBlock
{
    return ^(NSData* serverResponse) {
        
        [self.chooseFileButton setEnabled:YES];
        [self.imageOverlay setHidden:YES];
        self.imageView.alpha = 1;
        NSString* serverResponseTxt= [[NSString alloc] initWithData:serverResponse encoding:NSUTF8StringEncoding];
        

        NSError *e = nil;
        NSArray *jsonArray = [NSJSONSerialization JSONObjectWithData: [serverResponseTxt dataUsingEncoding:NSUTF8StringEncoding] options: NSJSONReadingMutableContainers error: &e];
        
        if (!jsonArray) {
            NSLog(@"Error parsing JSON: %@", e);
        } else {
            for(NSDictionary *item in jsonArray) {
                NSLog(@"Item: %@", item);
            }
        }
        
        
        [self.urlTextView setText:serverResponseTxt];
        
        NSLog(@"%@",serverResponseTxt);

        
       
        
        
        
        
    };
}

```


以上代码可以参考:[UploadDemoViewController](https://github.com/easefun/polyv-ios-client-demo/blob/master/polyvSDK/UploadDemoViewController.m)
