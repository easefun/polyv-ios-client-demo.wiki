SkinVideoViewController播放器增加问答模块
--

## 清空答题记录

如果答题完成，不需要继续弹出的话，注释掉这一行:

```objective-c
[self.videoControl.pvExamView resetExamHistory];
```

## 根据问答设置出现时间，弹出问题

```objective-c

- (void)monitorVideoPlayback
{
    double currentTime = floor(self.currentPlaybackTime);
    double totalTime = floor(self.duration);
    [self setTimeLabelValues:currentTime totalTime:totalTime];
    self.videoControl.progressSlider.value = ceil(currentTime);
    
    //以下是弹出问答，如果不需要问答，可以删除以下代码
    NSUserDefaults *userDefaults = [NSUserDefaults standardUserDefaults];
    if(_pvVideo.isInteractiveVideo){
        PvExam * examShouldShow;
        for(PvExam* exam in _videoExams)
        {
            if (exam.seconds<currentTime && ![[userDefaults stringForKey:[NSString stringWithFormat:@"exam_%@",exam.examId]] isEqualToString:@"Y"]) {
                examShouldShow = exam;
                break;
            }
            
        }
        if (examShouldShow) {
            [self pause];
            [self showExam:examShouldShow];
            
            
        }
        
        
        
    }
    
    
}
```