先创建一个主对象(gui),然后得到canvas节点.

	canvas=document.querySelector("#canvas");
	canvas.height=canvas.offsetHeight;
	canvas.width=canvas.offsetWidth;/*设置尺寸*/
	gui.setCanvas(canvas);
现在这个canvas就被设置成gui的主canvas了