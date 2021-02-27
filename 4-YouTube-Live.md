3.17版本添加了对YouTube Live的支持。

为了能正常播放YouTube Live，需要安装两个可选依赖：`python-protobuf`和`streamlink`。

可使用YouTube Channel或视频的链接对直播进行访问，如：`https://www.youtube.com/channel/UCHuiy8bXnmK5nisYHUd1J5g`或者`https://www.youtube.com/watch?v=xxxxxxxxxxx`。上述两个链接对应在gui程序中的代码则是：`yt-UCHuiy8bXnmK5nisYHUd1J5g`与`ytv-xxxxxxxxxxx`。

YouTube LiveChat的支持采用了[pytchat](https://github.com/taizan-hokuto/pytchat)的实现，特此感谢。