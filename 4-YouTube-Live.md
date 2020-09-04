3.17版本添加了对YouTube Live的支持，但YouTube Live和一般的直播平台很不一样，所以单独拿出来介绍。

首先，YouTube Live并不像其他的一些直播服务一样有“直播间”的概念，对YouTube Live来说，一切皆视频。所以你在看油管直播的时候会发现它的链接和普通的油管视频是一样的格式。好在油管有“Channel”这一概念，而且是唯一的，所以在QlivePlayer中，使用Channel ID对直播进行索引。但问题又来了，油管不仅有`channel/xxxxxxxxxxx`这样的Channel链接，还有`c/xxxxxxxxxx`这样的链接，这两者的区别是前者后面那一串是个类似hash string的东西，人类不可读；而后者是频道主自己定义的，人类可读，是一种vip链接，也就是说不是所有频道都能自定义。后来我还发现了有类似`user/xxxxx`这样的……总之有点没完没了了。不过，好在所有频道都一定有`channel/xxxxxxxxxxx`这种格式的链接，所以只要支持了这种，就能访问到所有频道。综合考虑，我给了油管直播两种前缀：`yt-`和`ytv-`，前者针对的是最基本的hash string式的id，例如`yt-UCHuiy8bXnmK5nisYHUd1J5g`；后者针对是`c/xxxxxxxx`这样的vip链接，例如`ytv-NVIDIA`。前述两个例子对应的http链接便是`https://www.youtube.com/channel/UCHuiy8bXnmK5nisYHUd1J5g`和`https://www.youtube.com/c/NVIDIA`，而这两个链接指向的其实是同一个频道。针对`user/xxxxxx`之类的其他格式的id，我不再做适配，直接找到它们的hash string式id使用（查看网页的源码可找到）。

