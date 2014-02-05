First create a main obj(gui),then get the canvas node.

	canvas=document.querySelector("#canvas");
	canvas.height=canvas.offsetHeight;
	canvas.width=canvas.offsetWidth;/*set size first*/
	gui.setCanvas(canvas);
now the canvas has been set as gui's main canvas