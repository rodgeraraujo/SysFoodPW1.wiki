Welcome to the SysFoodPW1 wiki!

<canvas id="areaCanvas" width="700" height="200" ></canvas>

areaDrawing = {
   var selector = 'areaCanvas';
  
   var rc = getrc(selector);
   var pix = 50;
   var max = d3.max(data);
   var scale = d3.scaleLinear().domain([0,max]).range([100,10])
  
  clear(selector);

  var area = d3.area()
    .x((d,i)=>  i*pix)
    .y1((d,i)=> scale(d))
    .y0(150)
    .curve(d3.curveCardinal)
  
  rc.path(area(data), {fill:'green'});
  
   return html("  ");
 }