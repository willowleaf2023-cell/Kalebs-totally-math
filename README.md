<!DOCTYPE html>
<html>
<head>
  <title>Kaleb's Totally Retro Games</title>
  <style>
    body {
      background: #1a1a1a;
      color: #00ff99;
      font-family: "Courier New", monospace;
      text-align: center;
      padding: 20px;
    }
    h1 { font-size: 40px; text-shadow: 0 0 8px #00ff99; }
    .btn {
      display: inline-block;
      background: black;
      border: 2px solid #00ff99;
      color: #00ff99;
      padding: 10px 20px;
      margin: 8px;
      font-size: 20px;
      cursor: pointer;
      border-radius: 5px;
      transition: 0.2s;
    }
    .btn:hover {
      background: #00ff99;
      color: black;
    }
    iframe {
      margin-top: 20px;
      width: 100%;
      height: 520px;
      border: 3px solid #00ff99;
      border-radius: 6px;
    }
  </style>
</head>
<body>

<h1>Kaleb's Totally Retro Games</h1>
<p>Select a retro-style game to play:</p>

<button class="btn" onclick="loadGame('pong')">Retro Pong</button>
<button class="btn" onclick="loadGame('snake')">Retro Snake</button>
<button class="btn" onclick="loadGame('breakout')">Breakout</button>

<div id="game"></div>

<script>
function loadGame(game) {
  let code = "";

  /* --- Retro Pong --- */
  if (game === "pong") {
    code = `
      <iframe srcdoc="
        <body style='background:black;'>
        <canvas id='c' width='600' height='400' style='border:2px solid #00ff99;'></canvas>
        <script>
          const canvas = document.getElementById('c');
          const ctx = canvas.getContext('2d');

          let paddle = { x: 10, y: 150, w: 10, h: 80 };
          let ball = { x: 300, y: 200, dx: 3, dy: 3, r: 8 };

          document.addEventListener('mousemove', e => {
            let rect = canvas.getBoundingClientRect();
            paddle.y = e.clientY - rect.top - paddle.h/2;
          });

          function draw() {
            ctx.fillStyle = 'black';
            ctx.fillRect(0,0,600,400);

            // paddle
            ctx.fillStyle = '#00ff99';
            ctx.fillRect(paddle.x, paddle.y, paddle.w, paddle.h);

            // ball
            ctx.beginPath();
            ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI*2);
            ctx.fill();

            // move ball
            ball.x += ball.dx;
            ball.y += ball.dy;

            // top and bottom bounce
            if (ball.y < 0 || ball.y > 400) ball.dy *= -1;

            // paddle collision
            if (ball.x < paddle.x + paddle.w &&
                ball.y > paddle.y &&
                ball.y < paddle.y + paddle.h) {
                  ball.dx *= -1;
                }

            // right wall bounce
            if (ball.x > 600) ball.dx *= -1;

            // reset if missed
            if (ball.x < 0) {
              ball.x = 300; ball.y = 200;
            }

            requestAnimationFrame(draw);
          }
          draw();
        <\/script>
      </iframe>
    `;
  }

  /* --- Retro Snake --- */
  if (game === "snake") {
    code = `
      <iframe srcdoc="
        <body style='background:black;'>
        <canvas id='s' width='400' height='400' style='border:2px solid #00ff99;'></canvas>
        <script>
          const c = document.getElementById('s');
          const ctx = c.getContext('2d');

          let size = 20;
          let snake = [{x: 200, y: 200}];
          let food = randomPos();
          let dx = size, dy = 0;

          document.addEventListener('keydown', e => {
            if (e.key === 'ArrowUp' && dy === 0) { dx=0; dy=-size; }
            if (e.key === 'ArrowDown' && dy === 0) { dx=0; dy=size; }
            if (e.key === 'ArrowLeft' && dx === 0) { dx=-size; dy=0; }
            if (e.key === 'ArrowRight' && dx === 0) { dx=size; dy=0; }
          });

          function randomPos() {
            return {
              x: Math.floor(Math.random()*20)*20,
              y: Math.floor(Math.random()*20)*20
            };
          }

          function game() {
            ctx.fillStyle = 'black';
            ctx.fillRect(0,0,400,400);

            // Move snake
            let head = {x: snake[0].x + dx, y: snake[0].y + dy};
            snake.unshift(head);

            // Food eaten?
            if (head.x === food.x && head.y === food.y) {
              food = randomPos();
            } else {
              snake.pop();
            }

            // Draw food
            ctx.fillStyle = '#ff0066';
            ctx.fillRect(food.x, food.y, size, size);

            // Draw snake
            ctx.fillStyle = '#00ff99';
            snake.forEach(s => ctx.fillRect(s.x, s.y, size, size));

            // Walls or self = reset
            if (head.x < 0 || head.x >= 400 || head.y < 0 || head.y >= 400) snake = [{x:200, y:200}];
            for (let i = 1; i < snake.length; i++) {
              if (snake[i].x === head.x && snake[i].y === head.y) {
                snake = [{x:200, y:200}];
              }
            }

            setTimeout(game, 80);
          }
          game();
        <\/script>
      </iframe>
    `;
  }

  /* --- Breakout --- */
  if (game === "breakout") {
    code = `
      <iframe srcdoc="
        <body style='background:black;'>
        <canvas id='b' width='600' height='400' style='border:2px solid #00ff99;'></canvas>
        <script>
          const c = document.getElementById('b');
          const ctx = c.getContext('2d');

          let paddle = {x: 260, w: 80, h: 10, y: 380};
          let ball = {x:300, y:200, dx:3, dy:-3, r:8};

          let bricks = [];
          for (let i=0;i<5;i++){
            for (let j=0;j<10;j++){
              bricks.push({x:j*60, y:i*20, w:58, h:18, alive:true});
            }
          }

          document.addEventListener('mousemove', e => {
            let rect = c.getBoundingClientRect();
            paddle.x = e.clientX - rect.left - paddle.w/2;
          });

          function loop(){
            ctx.fillStyle='black';
            ctx.fillRect(0,0,600,400);

            // Paddle
            ctx.fillStyle='#00ff99';
            ctx.fillRect(paddle.x, paddle.y, paddle.w, paddle.h);

            // Ball
            ctx.beginPath();
            ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI*2);
            ctx.fill();

            ball.x+=ball.dx; ball.y+=ball.dy;

            if(ball.x<0||ball.x>600) ball.dx*=-1;
            if(ball.y<0) ball.dy*=-1;

            // Paddle bounce
            if(ball.y>paddle.y-ball.r &&
               ball.x>paddle.x &&
               ball.x<paddle.x+paddle.w)
               ball.dy*=-1;

            // Death
            if(ball.y>400){
              ball.x=300; ball.y=200;
            }

            // Bricks
            bricks.forEach(b=>{
              if(b.alive &&
                 ball.x>b.x && ball.x<b.x+b.w &&
                 ball.y>b.y && ball.y<b.y+b.h){
                  ball.dy*=-1;
                  b.alive=false;
              }
              if(b.alive){
                ctx.fillRect(b.x,b.y,b.w,b.h);
              }
            });

            requestAnimationFrame(loop);
          }
          loop();
        <\/script>
      </iframe>
    `;
  }

  document.getElementById("game").innerHTML = code;
}
</script>

</body>
</html>
