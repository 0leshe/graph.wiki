# Base function
## graph.create(number:x, number:y, number:width, number:height, number:BG, number: FG) table:canvas
Create canvas. BG is background color of our graph. FG is color of lines.
### canvas:setPoint(number:x, number:y) number:index
Creates point on our canvas. Index if index of our point in canvas.points.
### canvas:setLine(number:indexPoint1, number:indexPoint2) number:index
Requires 2 index of points. Returns index of our line of canvas.lines
### canvas:update()
Redraws all lines. Need to be call every time we ended changing lines on our canvas.