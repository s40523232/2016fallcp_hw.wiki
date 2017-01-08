如何使用for迴圈?

<pre class="brush: python">
#用for迴圈畫出所有的"lineWidth = 7"

for i in range(3):
    ctx.beginPath()
    ctx.lineWidth = 7
    ctx.moveTo(98+i*180, 75)
    ctx.lineTo(200+i*180, 75)
    ctx.moveTo(98+i*180, 250)
    ctx.lineTo(200+i*180, 250)
    ctx.strokeStyle = "blue"
    ctx.stroke()
    ctx.closePath()
   
    
#用for迴圈畫出所有的"lineWidth = 1"

for l in range(5):
# l 為y軸的垂直線間隔
    for i in range(3):
    # i 為往x軸方向多 i 個表格
        for x in range(6):
        # x 為x軸的水平線間隔
            for y in range(2):
            # y 為往y方向多 y 個表格
                ctx.beginPath()
                ctx.lineWidth = 1
                ctx.moveTo(99+i*180, 100+l*25)
                ctx.lineTo(200+i*180, 100+l*25)
                ctx.moveTo(99+i*180, 275+l*25)
                ctx.lineTo(200+i*180, 275+l*25)
                ctx.moveTo(99+x*20+i*180, 75+y*175)
                ctx.lineTo(99+x*20+i*180, 200+y*175)
                ctx.strokeStyle = "blue"
                ctx.stroke()
                ctx.closePath()
</pre>