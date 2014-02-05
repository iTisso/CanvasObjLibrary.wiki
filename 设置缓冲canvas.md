缓冲canvas用来防止画面重绘闪烁问题(为何我冲没见过重绘闪烁呢)

一般缓冲canvas都是直接用`createElement`来创建的，所以我们来创建一个
	buf=document.createElement("canvas");

接着用库里的方法来把这个canvas设置为缓冲用的canvas
	gui.setBuffCanvas(buf);

> 注意：如果没有缓冲canvas的话，主canvas被用来绘图和接收事件，如果设置了缓冲，那主canvas就只处理事件。把缓冲的图像绘制到主canvas需要你自己来，像这样:`gui.context.drawImage(buf,0,0);`
