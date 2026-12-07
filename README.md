# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 2.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<html>
    <head>
        <title>Drawing</title>
        <style>
            canvas{
                border: 5px dotted blue;
                border-radius: 10px;
            }
        </style>
    </head>
    <body>
        <canvas id="MyCanvas" width="700" height="700" style="background: 2px solid red;"></canvas>
        <script> 
            var c=document.getElementById('MyCanvas');
            var ctx=c.getContext('2d');
            ctx.beginPath();
            ctx.arc(350,300,250,0,2*Math.PI);
            ctx.fillStyle='lavender';
            ctx.fill();
            ctx.strokeStyle='black';
            ctx.stroke();

            ctx.beginPath();
            ctx.ellipse(260,240,50,35,0,0,2*Math.PI);
            ctx.fillStyle='white';
            ctx.fill();
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(260,240,20,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.fill();
            
            ctx.beginPath();
            ctx.ellipse(440,240,50,35,0,0,2*Math.PI);
            ctx.fillStyle='white';
            ctx.fill();
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(440,240,20,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.fill();

            ctx.beginPath();
            ctx.moveTo(260, 380);
            ctx.lineTo(440, 380);
            ctx.arc(350, 380, 90, 0, Math.PI);
            ctx.fillStyle='orange';
            ctx.fill();
            ctx.strokeStyle = 'black';
            ctx.stroke();

            ctx.font = 'bold 45px Arial';
            ctx.fillStyle='blue';
            ctx.textAlign='center';
            ctx.fillText("NIKSHITHA 26009747", 350, 630);
        </script>
    </body>
</html>
```
## OUTPUT

![alt text](<Screenshot 2026-12-07 123149-1.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
