_缓冲canvas用来防止画面重绘闪烁问题(为何我冲没见过重绘闪烁呢)_这句无效

根据BlackGlory的说明，canvas不存在重绘闪烁问题，那么这个缓冲canvas就用来做一些其他事情吧，比如
1. 给canvas打个水印
2. 浪费浏览器资源
3. .........
> 虽然这些直接从主canvas也可以做

一般缓冲canvas都是直接用`createElement`来创建的，所以我们来创建一个

	buf=document.createElement("canvas");

接着用库里的方法来把这个canvas设置为缓冲用的canvas

	gui.setBuffCanvas(buf);

> 注意：如果没有缓冲canvas的话，主canvas被用来绘图和接收事件，如果设置了缓冲，那主canvas就只处理事件。把缓冲的图像绘制到主canvas需要你自己来，像这样:`gui.context.drawImage(buf,0,0);`
