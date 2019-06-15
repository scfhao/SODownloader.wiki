虽然 iOS 12 是去年发布的系统，现在 iOS 13 的 beta 版本也发布了，但在 iOS 12 上出现的这两个问题一直到今天（2019/06/15）我才抽出空来修复。在这里记录一下，也算是与有缘看到这些文字的人做的交流。这两个问题分别是：

1. 读取 resumeData 的方式的变化。
2. 从后台进入前台后，下载相关的回调不被系统调用。

## 先说第一个问题

resumeData 是暂停一个任务后，系统生成的一个关于下载信息的 data，其实际内容是个 NSDictionary 对象，在 iOS 12 之前的系统中，只需要简单的使用`dictionaryWithContentsOfFile`即可获取这个字典对象，而在 iOS 12 上，这个方式就失效了，这个问题其实在去年十月份左右就已经发现了，由于某些原因没做处理，只是简单的绕过了。而现在关于这个问题的解决方案在网上已经可以说是满天飞了，于是很容易就写出了解决的代码：

```
// 见`-[SODownloader resumeDataForItem:]`方法。
NSData *resumeData = [NSData dataWithContentsOfFile:resumePath];
NSKeyedUnarchiver *unarchiver = [[NSKeyedUnarchiver alloc]initForReadingFromData:resumeData error:&decodeError];
NSDictionary *resumeInfo = [unarchiver decodeTopLevelObjectOfClasses:[NSSet setWithObjects:[NSDictionary class], [NSData class], nil] forKey:@"NSKeyedArchiveRootObjectKey" error:&decodeError];
```

上面代码中方法`decodeTopLevelObjectOfClasses:forKey:error:`的classes参数不能为空，且需要同时包含 NSDictionary 和 NSData 两个类，经过测试发现如果这个参数传 nil 或者只传 NSDictionary 或 NSData 其中之一，就无法读取到 NSDictionary 对象。但是我参考了两个号称修复了此问题的下载框架，虽然使用了 NSKeyedUnarchiver，但实际并未解决此问题。

## 下面第二个问题

第二个问题是有人半个月前向我反馈的，这个问题存在与 iOS 12 中，属于系统的 bug，App 从后台回到前台后，NSURLSessionDownloadDelegate 中的`-URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite:`代理方法不再被调用，而在 App 再次进入后台的短暂瞬间该代理方法被调用若干次。

这个问题表现在从后台回到前台后，界面中的下载进度条不走了，下载状态也不会变化了，刚接到这个反馈时，我还以为是自己代码出的问题，但是在之前的系统中明明没遇到过有这个问题，调试半天未果后就没再理会这个问题。后来网上搜了一下才发现这是系统的bug，目前别人提出的解决方案都是在应用回到前台后，先让下载任务暂停，然后再继续下载。我一向比较反感这类解决方案，未到最后时刻，绝不能做出这样的妥协。结合应用到了后台后，上面提到的代理方法会突然被调用若干次的现象，于是做了如下猜想：系统调用下载代理的方法写错时机了，本该在前台调用的写成了后台，说不定只要在应用进入前台后，发一条应用已进入后台的通知，系统以为自己进入后台，接着下载相关的代理方法被正常调用。今天尝试了一下，果然是可以，看来上面的猜想十之八九是成立的，于是就有了 SODownloader 关于该问题的解决方案：

```
- (void)applicationDidBecomeActive:(NSNotification *)notification {
    double systemVersion = [[UIDevice currentDevice].systemVersion doubleValue];
    if (systemVersion >= 12.0) {
        [[NSNotificationCenter defaultCenter]postNotificationName:UIApplicationDidEnterBackgroundNotification object:nil];
    }
}
```

上述两个问题就描述完了，下面完全是闲话。

在这里向反馈第二个问题的哥们道个歉，他反馈这个问题时期望我可以很快修复这个问题，结果我半个月后才修复，当我找到解决办法再去联系他时，他已经自行解决这个问题了。刚毕业的那几年，虽然感觉时间过得越来越快，但是属于自己的时间还是很多的，但至于现在的我，虽然不是996，但属于自己的时间却越来越少了，就像是身体被蜘蛛网缠上了，千丝万缕，千头万绪，而生活就是那只大蜘蛛，它还在持续不断的吐丝。。。（真不是为自己的拖延症找借口）