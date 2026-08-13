<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Flappy Cat 🐱</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      overflow: hidden;
      background: #75c9f5;
      font-family: Arial, sans-serif;
      user-select: none;
      touch-action: manipulation;
    }

    #game {
      display: block;
      width: 100vw;
      height: 100vh;
      cursor: pointer;
    }

    #ui {
      position: fixed;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 10;
      text-align: center;
      color: white;
      text-shadow: 2px 3px 4px rgba(0,0,0,.5);
      pointer-events: none;
    }

    #score {
      font-size: 48px;
      font-weight: bold;
    }

    #message {
      position: fixed;
      inset: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 20;
      background: rgba(20, 40, 70, .25);
    }

    .panel {
      background: rgba(255,255,255,.95);
      padding: 30px;
      border-radius: 25px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,.3);
      max-width: 380px;
      margin: 20px;
    }

    .panel h1 {
      font-size: 42px;
      color: #555;
      margin-bottom: 10px;
    }

    .panel p {
      color: #555;
      font-size: 18px;
      line-height: 1.5;
      margin: 8px 0;
    }

    button {
      margin-top: 20px;
      border: none;
      background: #ff9f43;
      color: white;
      padding: 14px 30px;
      font-size: 20px;
      font-weight: bold;
      border-radius: 15px;
      cursor: pointer;
      box-shadow: 0 5px 0 #d97822;
    }

    button:active {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #d97822;
    }

    .hidden {
      display: none !important;
    }
  </style>
</head>

<body>

<canvas id="game"></canvas>

<div id="ui">
  <div id="score">0</div>
</div>

<div id="message">
  <div class="panel">
    <h1>🐱 Flappy Cat</h1>
    <p>Ayuda a la gatita a volar por la ciudad.</p>
    <p>🖱️ Haz clic, toca la pantalla o presiona ESPACIO.</p>
    <p>🌳 Esquiva los árboles.</p>
    <p>🧶 Esquiva los rascadores.</p>
    <p>☁️ ¡Y cuidado con las nubes!</p>
    <button id="startButton">JUGAR</button>
  </div>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const scoreElement = document.getElementById("score");
const message = document.getElementById("message");
const startButton = document.getElementById("startButton");

let W, H;
let gameRunning = false;
let score = 0;
let bestScore = Number(localStorage.getItem("flappyCatBest") || 0);

let lastTime = 0;
let spawnTimer = 0;
let cloudTimer = 0;

const gravity = 1450;
const jumpForce = -440;

const cat = {
  x: 0,
  y: 0,
  width: 58,
  height: 48,
  velocity: 0,
  rotation: 0
};

let obstacles = [];
let clouds = [];
let buildings = [];

function resize() {
  const dpr = Math.min(window.devicePixelRatio || 1, 2);

  W = window.innerWidth;
  H = window.innerHeight;

  canvas.width = W * dpr;
  canvas.height = H * dpr;

  canvas.style.width = W + "px";
  canvas.style.height = H + "px";

  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

  cat.x = W * 0.23;

  createBuildings();
}

window.addEventListener("resize", resize);

function createBuildings() {
  buildings = [];

  let x = 0;

  while (x < W + 200) {
    const width = 55 + Math.random() * 90;
    const height = 130 + Math.random() * (H * 0.32);

    buildings.push({
      x,
      width,
      height,
      color: [
        "#78909c",
        "#607d8b",
        "#546e7a",
        "#90a4ae",
        "#455a64"
      ][Math.floor(Math.random() * 5)]
    });

    x += width + 8;
  }
}

function resetGame() {
  score = 0;
  scoreElement.textContent = score;

  cat.x = W * 0.23;
  cat.y = H * 0.45;
  cat.velocity = 0;
  cat.rotation = 0;

  obstacles = [];
  clouds = [];

  spawnTimer = 0;
  cloudTimer = 1.5;

  gameRunning = true;

  message.classList.add("hidden");

  lastTime = performance.now();
}

function jump() {
  if (!gameRunning) return;

  cat.velocity = jumpForce;
}

function startGame() {
  resetGame();
  jump();
}

startButton.addEventListener("click", startGame);

canvas.addEventListener("pointerdown", () => {
  if (gameRunning) {
    jump();
  }
});

window.addEventListener("keydown", e => {
  if (e.code === "Space" || e.code === "ArrowUp") {
    e.preventDefault();

    if (!gameRunning) {
      startGame();
    } else {
      jump();
    }
  }
});

function spawnObstacle() {
  const gap = Math.max(150, H * 0.25 - score * 1.2);

  const minTop = 100;
  const maxTop = H - gap - 150;

  const topHeight =
    minTop + Math.random() * Math.max(30, maxTop - minTop);

  obstacles.push({
    x: W + 100,
    width: 100,
    topHeight,
    gap,
    passed: false
  });
}

function spawnCloud() {
  const size = 35 + Math.random() * 35;

  clouds.push({
    x: W + size,
    y: 90 + Math.random() * (H - 250),
    width: size * 1.8,
    height: size,
    speed: 150 + Math.random() * 80
  });
}

function update(dt) {
  cat.velocity += gravity * dt;
  cat.y += cat.velocity * dt;

  cat.rotation = Math.max(
    -0.45,
    Math.min(0.9, cat.velocity / 700)
  );

  const obstacleSpeed = 280 + Math.min(score * 3, 170);

  spawnTimer -= dt;

  if (spawnTimer <= 0) {
    spawnObstacle();

    // Cada vez aparecen algo más rápido.
    spawnTimer = Math.max(1.25, 2.0 - score * 0.015);
  }

  for (const obstacle of obstacles) {
    obstacle.x -= obstacleSpeed * dt;

    if (
      !obstacle.passed &&
      obstacle.x + obstacle.width < cat.x
    ) {
      obstacle.passed = true;
      score++;

      scoreElement.textContent = score;
    }
  }

  obstacles = obstacles.filter(o => o.x + o.width > -50);

  cloudTimer -= dt;

  if (cloudTimer <= 0) {
    spawnCloud();

    // Al avanzar aparecen más nubes.
    cloudTimer =
      Math.max(1.4, 3.2 - score * 0.025);
  }

  for (const cloud of clouds) {
    cloud.x -= cloud.speed * dt;
  }

  clouds = clouds.filter(c => c.x + c.width > -100);

  checkCollisions();
}

function checkCollisions() {

  // Suelo y cielo.
  if (
    cat.y < 0 ||
    cat.y + cat.height > H
  ) {
    gameOver();
    return;
  }

  const catBox = {
    x: cat.x - cat.width / 2 + 8,
    y: cat.y - cat.height / 2 + 6,
    width: cat.width - 16,
    height: cat.height - 12
  };

  // Obstáculos.
  for (const obstacle of obstacles) {

    const topRect = {
      x: obstacle.x,
      y: 0,
      width: obstacle.width,
      height: obstacle.topHeight
    };

    const bottomY =
      obstacle.topHeight + obstacle.gap;

    const bottomRect = {
      x: obstacle.x,
      y: bottomY,
      width: obstacle.width,
      height: H - bottomY
    };

    if (
      rectsOverlap(catBox, topRect) ||
      rectsOverlap(catBox, bottomRect)
    ) {
      gameOver();
      return;
    }
  }

  // Nubes.
  for (const cloud of clouds) {
    const cloudBox = {
      x: cloud.x + 5,
      y: cloud.y + 5,
      width: cloud.width - 10,
      height: cloud.height - 5
    };

    if (rectsOverlap(catBox, cloudBox)) {
      gameOver();
      return;
    }
  }
}

function rectsOverlap(a, b) {
  return (
    a.x < b.x + b.width &&
    a.x + a.width > b.x &&
    a.y < b.y + b.height &&
    a.y + a.height > b.y
  );
}

function gameOver() {
  if (!gameRunning) return;

  gameRunning = false;

  if (score > bestScore) {
    bestScore = score;
    localStorage.setItem(
      "flappyCatBest",
      bestScore
    );
  }

  message.innerHTML = `
    <div class="panel">
      <div style="font-size:70px">🐱</div>
      <h1>¡Miau! 💥</h1>
      <p>Puntuación: <strong>${score}</strong></p>
      <p>Récord: <strong>${bestScore}</strong></p>
      <button id="restartButton">JUGAR DE NUEVO</button>
    </div>
  `;

  message.classList.remove("hidden");

  document
    .getElementById("restartButton")
    .addEventListener("click", startGame);
}

/* =========================
   DIBUJO DEL ESCENARIO
========================= */

function drawSky() {
  const gradient = ctx.createLinearGradient(0, 0, 0, H);

  gradient.addColorStop(0, "#4db8ed");
  gradient.addColorStop(0.55, "#87d5f5");
  gradient.addColorStop(1, "#c8efff");

  ctx.fillStyle = gradient;
  ctx.fillRect(0, 0, W, H);
}

function drawSun() {
  const x = W - 120;
  const y = 100;

  const glow = ctx.createRadialGradient(
    x, y, 20,
    x, y, 100
  );

  glow.addColorStop(0, "rgba(255,240,130,.9)");
  glow.addColorStop(1, "rgba(255,240,130,0)");

  ctx.fillStyle = glow;
  ctx.beginPath();
  ctx.arc(x, y, 100, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = "#ffe47a";

  ctx.beginPath();
  ctx.arc(x, y, 42, 0, Math.PI * 2);
  ctx.fill();
}

function drawBuildings() {

  const groundY = H - 65;

  for (const b of buildings) {

    const y = groundY - b.height;

    ctx.fillStyle = b.color;
    ctx.fillRect(
      b.x,
      y,
      b.width,
      b.height
    );

    // Techo.
    ctx.fillStyle = "rgba(255,255,255,.15)";
    ctx.fillRect(
      b.x + b.width * .25,
      y - 8,
      b.width * .5,
      8
    );

    // Ventanas.
    const windowSize = 8;
    const gapX = 18;
    const gapY = 23;

    for (
      let wx = b.x + 10;
      wx < b.x + b.width - 10;
      wx += gapX
    ) {
      for (
        let wy = y + 15;
        wy < groundY - 10;
        wy += gapY
      ) {

        const lit =
          Math.random() > 0.35;

        ctx.fillStyle = lit
          ? "#fcefa6"
          : "#273b48";

        ctx.fillRect(
          wx,
          wy,
          windowSize,
          windowSize + 5
        );
      }
    }
  }

  // Suelo de la ciudad.
  ctx.fillStyle = "#37474f";
  ctx.fillRect(0, groundY, W, 65);

  // Línea de calle.
  ctx.fillStyle = "#ffd54f";

  for (let x = 0; x < W; x += 70) {
    ctx.fillRect(x, groundY + 29, 35, 5);
  }
}

function drawCloud(cloud) {

  ctx.save();

  ctx.fillStyle = "rgba(255,255,255,.88)";

  const x = cloud.x;
  const y = cloud.y;
  const w = cloud.width;
  const h = cloud.height;

  ctx.beginPath();

  ctx.arc(
    x + w * .25,
    y + h * .58,
    h * .35,
    0,
    Math.PI * 2
  );

  ctx.arc(
    x + w * .5,
    y + h * .38,
    h * .5,
    0,
    Math.PI * 2
  );

  ctx.arc(
    x + w * .75,
    y + h * .58,
    h * .34,
    0,
    Math.PI * 2
  );

  ctx.fill();

  ctx.restore();
}

/* =========================
   ÁRBOLES
========================= */

function drawTree(x, groundY) {

  // Tronco.
  ctx.fillStyle = "#795548";

  ctx.fillRect(
    x + 35,
    groundY - 90,
    30,
    90
  );

  // Ramas.
  ctx.strokeStyle = "#5d4037";
  ctx.lineWidth = 13;
  ctx.lineCap = "round";

  ctx.beginPath();
  ctx.moveTo(x + 50, groundY - 55);
  ctx.lineTo(x + 20, groundY - 105);
  ctx.moveTo(x + 52, groundY - 45);
  ctx.lineTo(x + 82, groundY - 100);
  ctx.stroke();

  // Copa.
  const leaves = [
    [25, -125, 38],
    [65, -130, 42],
    [50, -160, 40],
    [90, -110, 35],
    [10, -100, 32]
  ];

  for (const [dx, dy, r] of leaves) {

    ctx.fillStyle = [
      "#2e7d32",
      "#388e3c",
      "#43a047",
      "#1b5e20"
    ][Math.floor(Math.random() * 4)];

    ctx.beginPath();
    ctx.arc(
      x + dx,
      groundY + dy,
      r,
      0,
      Math.PI * 2
    );
    ctx.fill();
  }
}

function drawBottomObstacle(obstacle) {

  const ground = H;
  const top = obstacle.topHeight + obstacle.gap;

  // Zona inferior.
  const treeBase = ground;

  const treeX = obstacle.x + obstacle.width / 2 - 50;

  drawTree(treeX, treeBase);

  // Varios arbustos para llenar el obstáculo.
  ctx.fillStyle = "#236b2b";

  for (let i = 0; i < 4; i++) {

    ctx.beginPath();

    ctx.arc(
      obstacle.x + 10 + i * 28,
      ground - 15 - Math.random() * 25,
      25,
      0,
      Math.PI * 2
    );

    ctx.fill();
  }
}

/* =========================
   RASCADOR PARA GATOS
========================= */

function drawScratcher(x, bottomY) {

  const width = 100;

  // Poste.
  ctx.fillStyle = "#c79263";

  ctx.fillRect(
    x + 36,
    0,
    28,
    bottomY - 20
  );

  // Tela enrollada.
  ctx.fillStyle = "#e8a6c7";

  ctx.fillRect(
    x + 28,
    30,
    44,
    90
  );

  // Líneas de tela.
  ctx.strokeStyle = "#b96f9a";
  ctx.lineWidth = 4;

  for (let y = 40; y < 120; y += 14) {

    ctx.beginPath();

    ctx.moveTo(x + 28, y);
    ctx.lineTo(x + 72, y);

    ctx.stroke();
  }

  // Plataforma.
  ctx.fillStyle = "#8d6e63";

  ctx.fillRect(
    x + 12,
    bottomY - 20,
    78,
    20
  );

  // Pelota colgante.
  ctx.strokeStyle = "#795548";
  ctx.lineWidth = 3;

  ctx.beginPath();
  ctx.moveTo(x + 85, 65);
  ctx.lineTo(x + 85, 105);
  ctx.stroke();

  ctx.fillStyle = "#ffcc80";

  ctx.beginPath();
  ctx.arc(
    x + 85,
    115,
    10,
    0,
    Math.PI * 2
  );

  ctx.fill();
}

function drawObstacles() {

  for (const obstacle of obstacles) {

    // Rascador superior.
    drawScratcher(
      obstacle.x,
      obstacle.topHeight
    );

    // Árbol inferior.
    drawBottomObstacle(obstacle);
  }
}

/* =========================
   GATA
========================= */

function drawCat() {

  ctx.save();

  ctx.translate(
    cat.x,
    cat.y
  );

  ctx.rotate(cat.rotation);

  // Cola.
  ctx.strokeStyle = "#7c7c7c";
  ctx.lineWidth = 10;
  ctx.lineCap = "round";

  ctx.beginPath();
  ctx.moveTo(25, 8);
  ctx.quadraticCurveTo(
    55, -10,
    45, -30
  );
  ctx.stroke();

  // Cuerpo.
  ctx.fillStyle = "#d5d5d5";

  ctx.beginPath();

  ctx.ellipse(
    0,
    5,
    29,
    21,
    0,
    0,
    Math.PI * 2
  );

  ctx.fill();

  // Pecho blanco.
  ctx.fillStyle = "#ffffff";

  ctx.beginPath();

  ctx.ellipse(
    7,
    7,
    14,
    16,
    0,
    0,
    Math.PI * 2
  );

  ctx.fill();

  // Cabeza.
  ctx.fillStyle = "#c9c9c9";

  ctx.beginPath();

  ctx.arc(
    -20,
    -15,
    24,
    0,
    Math.PI * 2
  );

  ctx.fill();

  // Oreja izquierda.
  ctx.beginPath();

  ctx.moveTo(-38, -28);
  ctx.lineTo(-36, -54);
  ctx.lineTo(-18, -36);
  ctx.closePath();

  ctx.fill();

  // Oreja derecha.
  ctx.beginPath();

  ctx.moveTo(-18, -37);
  ctx.lineTo(-4, -55);
  ctx.lineTo(2, -27);
  ctx.closePath();

  ctx.fill();

  // Interior de orejas.
  ctx.fillStyle = "#f1a9bd";

  ctx.beginPath();
  ctx.moveTo(-34, -34);
  ctx.lineTo(-33, -47);
  ctx.lineTo(-24, -36);
  ctx.closePath();
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(-14, -37);
  ctx.lineTo(-6, -47);
  ctx.lineTo(-4, -33);
  ctx.closePath();
  ctx.fill();

  // Mancha gris.
  ctx.fillStyle = "#999999";

  ctx.beginPath();

  ctx.ellipse(
    -20,
    -27,
    10,
    7,
    -.4,
    0,
    Math.PI * 2
  );

  ctx.fill();

  // Ojos.
  ctx.fillStyle = "#2f3e46";

  ctx.beginPath();
  ctx.arc(-28, -17, 4, 0, Math.PI * 2);
  ctx.fill();

  ctx.beginPath();
  ctx.arc(-10, -17, 4, 0, Math.PI * 2);
  ctx.fill();

  // Nariz.
  ctx.fillStyle = "#e989a8";

  ctx.beginPath();

  ctx.moveTo(-21, -9);
  ctx.lineTo(-16, -5);
  ctx.lineTo(-26, -5);
  ctx.closePath();

  ctx.fill();

  // Boca.
  ctx.strokeStyle = "#555";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.moveTo(-21, -5);
  ctx.lineTo(-21, 1);
  ctx.moveTo(-21, 1);
  ctx.lineTo(-27, 4);
  ctx.moveTo(-21, 1);
  ctx.lineTo(-15, 4);
  ctx.stroke();

  // Bigotes.
  ctx.strokeStyle = "#555";
  ctx.lineWidth = 1;

  for (let i = -1; i <= 1; i++) {

    ctx.beginPath();
    ctx.moveTo(-27, -7 + i * 5);
    ctx.lineTo(-48, -12 + i * 8);
    ctx.stroke();

    ctx.beginPath();
    ctx.moveTo(-15, -7 + i * 5);
    ctx.lineTo(5, -12 + i * 8);
    ctx.stroke();
  }

  // Patitas.
  ctx.fillStyle = "#bdbdbd";

  ctx.beginPath();
  ctx.ellipse(8, 22, 10, 6, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.beginPath();
  ctx.ellipse(-15, 23, 10, 6, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.restore();
}

/* =========================
   BUCLE PRINCIPAL
========================= */

function draw() {

  ctx.clearRect(0, 0, W, H);

  drawSky();
  drawSun();
  drawBuildings();

  for (const cloud of clouds) {
    drawCloud(cloud);
  }

  drawObstacles();
  drawCat();
}

function gameLoop(time) {

  const dt = Math.min(
    (time - lastTime) / 1000,
    0.033
  );

  lastTime = time;

  if (gameRunning) {
    update(dt);
  }

  draw();

  requestAnimationFrame(gameLoop);
}

resize();
createBuildings();

cat.y = H * .45;

requestAnimationFrame(gameLoop);
</script>

</body>
</html>
