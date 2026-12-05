<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Feliz mes mi amor</title>
<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  body {
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    background: radial-gradient(circle at center, #1b0b36 0%, #090414 65%, #030108 100%);
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    color: #ffffff;
    user-select: none;
    touch-action: none;
  }

  canvas {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
    z-index: 1;
  }

  .titulo {
    position: fixed;
    top: 7%;
    left: 50%;
    transform: translateX(-50%);
    z-index: 3;
    text-align: center;
    pointer-events: none;
    width: 92%;
  }

  .titulo h1 {
    font-size: clamp(1.8rem, 6vw, 3.6rem);
    font-weight: 800;
    letter-spacing: 1px;
    color: #fff;
    text-shadow:
      0 0 12px rgba(255, 105, 180, 0.9),
      0 0 28px rgba(186, 85, 211, 0.75),
      0 0 50px rgba(138, 43, 226, 0.55);
    animation: flotar 3.5s ease-in-out infinite;
  }

  @keyframes flotar {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-7px); }
  }

  .player {
    position: fixed;
    bottom: 24px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 4;
    width: min(92vw, 430px);
    background: rgba(20, 11, 38, 0.72);
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    border: 1px solid rgba(255, 160, 220, 0.28);
    border-radius: 22px;
    padding: 14px 18px;
    box-shadow: 0 10px 35px rgba(0, 0, 0, 0.55), 0 0 24px rgba(255, 105, 180, 0.18);
  }

  .player-top {
    display: flex;
    align-items: center;
    gap: 14px;
  }

  .btn-play {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    border: none;
    background: linear-gradient(135deg, #ff5ca8, #9d4edd);
    color: #fff;
    font-size: 1.15rem;
    cursor: pointer;
    flex-shrink: 0;
    display: grid;
    place-items: center;
    box-shadow: 0 0 18px rgba(255, 92, 168, 0.65);
    transition: transform 0.15s ease, filter 0.15s ease;
  }

  .btn-play:active {
    transform: scale(0.94);
  }

  .song-info {
    flex: 1;
    min-width: 0;
  }

  .song-title {
    font-size: 0.96rem;
    font-weight: 700;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .song-artist {
    font-size: 0.8rem;
    color: rgba(255, 220, 245, 0.78);
    margin-top: 2px;
  }

  .progress-wrap {
    margin-top: 12px;
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 0.74rem;
    color: rgba(255, 230, 248, 0.8);
  }

  input[type="range"] {
    flex: 1;
    accent-color: #ff69b4;
    cursor: pointer;
    height: 5px;
  }

  .hint {
    position: fixed;
    bottom: 118px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 3;
    font-size: 0.78rem;
    color: rgba(255, 225, 245, 0.7);
    text-align: center;
    pointer-events: none;
    width: 90%;
  }
</style>
</head>
<body>

<canvas id="galaxy"></canvas>

<div class="titulo">
  <h1>Feliz mes mi amor</h1>
</div>

<div class="hint">Arrastra o toca la galaxia para moverte y crear estrellas</div>

<div class="player">
  <div class="player-top">
    <button class="btn-play" id="btnPlay" aria-label="Reproducir o pausar">▶</button>
    <div class="song-info">
      <div class="song-title">La llevaré en mis sueños</div>
      <div class="song-artist">Samuel Morales</div>
    </div>
  </div>
  <div class="progress-wrap">
    <span id="currentTime">0:00</span>
    <input type="range" id="progress" min="0" max="100" value="0" step="0.1">
    <span id="duration">0:00</span>
  </div>
</div>

<!-- Cambia el src si tu archivo .mp3 en GitHub tiene otro nombre exacto -->
<audio id="audio" preload="metadata" src="samuel-morales.mp3"></audio>

<script>
const canvas = document.getElementById('galaxy');
const ctx = canvas.getContext('2d');

let width, height, cx, cy;
function resize() {
  width = canvas.width = window.innerWidth;
  height = canvas.height = window.innerHeight;
  cx = width / 2;
  cy = height / 2;
}
window.addEventListener('resize', resize);
resize();

const palabras = [
  "Feliz mes mi amor",
  "Te amo",
  "Mi vida",
  "Eres mi todo",
  "Por siempre",
  "Mi corazón",
  "Hermosa",
  "Juntos"
];

const colores = ["#ff77c8", "#c77dff", "#ffd166", "#80ffdb", "#ff9ebb", "#ffffff"];

const estrellas = Array.from({ length: 260 }, () => ({
  angle: Math.random() * Math.PI * 2,
  radius: 25 + Math.pow(Math.random(), 0.75) * Math.min(width, height) * 0.48,
  speed: (0.0008 + Math.random() * 0.0022) * (Math.random() < 0.5 ? 1 : -1),
  size: 0.8 + Math.random() * 2.3,
  color: colores[Math.floor(Math.random() * colores.length)],
  alpha: 0.35 + Math.random() * 0.65
}));

const frasesFlotantes = Array.from({ length: 14 }, (_, i) => ({
  text: palabras[i % palabras.length],
  angle: (i / 14) * Math.PI * 2,
  radius: 75 + (i % 4) * 58,
  speed: (i % 2 === 0 ? 1 : -1) * (0.0012 + (i % 3) * 0.0004),
  size: i === 0 ? 18 : 13 + (i % 3) * 2,
  color: colores[i % colores.length]
}));

let rotX = 0.35;
let rotY = 0;
let isDragging = false;
let lastX = 0, lastY = 0;

function onDown(x, y) {
  isDragging = true;
  lastX = x;
  lastY = y;
  for (let i = 0; i < 12; i++) {
    estrellas.push({
      angle: Math.random() * Math.PI * 2,
      radius: Math.hypot(x - cx, y - cy) * 0.6 + Math.random() * 45,
      speed: (0.002 + Math.random() * 0.003) * (Math.random() < 0.5 ? 1 : -1),
      size: 1.5 + Math.random() * 2.5,
      color: colores[Math.floor(Math.random() * colores.length)],
      alpha: 1
    });
    if (estrellas.length > 360) estrellas.shift();
  }
}

function onMove(x, y) {
  if (!isDragging) return;
  const dx = x - lastX;
  const dy = y - lastY;
  rotY += dx * 0.006;
  rotX += dy * 0.006;
  rotX = Math.max(-1.1, Math.min(1.1, rotX));
  lastX = x;
  lastY = y;
}

function onUp() {
  isDragging = false;
}

canvas.addEventListener('mousedown', e => onDown(e.clientX, e.clientY));
window.addEventListener('mousemove', e => onMove(e.clientX, e.clientY));
window.addEventListener('mouseup', onUp);

canvas.addEventListener('touchstart', e => {
  if (e.touches.length > 0) onDown(e.touches[0].clientX, e.touches[0].clientY);
}, { passive: true });
window.addEventListener('touchmove', e => {
  if (e.touches.length > 0) onMove(e.touches[0].clientX, e.touches[0].clientY);
}, { passive: true });
window.addEventListener('touchend', onUp);

function draw() {
  ctx.fillStyle = "rgba(8, 4, 18, 0.24)";
  ctx.fillRect(0, 0, width, height);

  const glow = ctx.createRadialGradient(cx, cy, 4, cx, cy, 110);
  glow.addColorStop(0, "rgba(255, 140, 215, 0.55)");
  glow.addColorStop(0.5, "rgba(157, 78, 221, 0.22)");
  glow.addColorStop(1, "rgba(157, 78, 221, 0)");
  ctx.fillStyle = glow;
  ctx.beginPath();
  ctx.arc(cx, cy, 110, 0, Math.PI * 2);
  ctx.fill();

  for (const s of estrellas) {
    s.angle += s.speed;
    const x3d = Math.cos(s.angle) * s.radius;
    const z3d = Math.sin(s.angle) * s.radius;
    const y3d = z3d * Math.sin(rotX);
    const screenX = cx + x3d * Math.cos(rotY) - z3d * Math.sin(rotY) * 0.35;
    const screenY = cy + y3d * 0.72;

    ctx.globalAlpha = s.alpha;
    ctx.fillStyle = s.color;
    ctx.beginPath();
    ctx.arc(screenX, screenY, s.size, 0, Math.PI * 2);
    ctx.fill();
  }

  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  for (const f of frasesFlotantes) {
    f.angle += f.speed;
    const x3d = Math.cos(f.angle) * f.radius;
    const z3d = Math.sin(f.angle) * f.radius;
    const depth = (z3d + f.radius) / (2 * f.radius);
    const scale = 0.72 + depth * 0.45;
    const screenX = cx + x3d * Math.cos(rotY);
    const screenY = cy + z3d * Math.sin(rotX) * 0.65;

    ctx.globalAlpha = 0.45 + depth * 0.55;
    ctx.font = `700 ${Math.round(f.size * scale)}px 'Segoe UI', sans-serif`;
    ctx.fillStyle = f.color;
    ctx.shadowColor = f.color;
    ctx.shadowBlur = 10;
    ctx.fillText(f.text, screenX, screenY);
    ctx.shadowBlur = 0;
  }

  ctx.globalAlpha = 1;
  requestAnimationFrame(draw);
}
draw();

const audio = document.getElementById('audio');
const btnPlay = document.getElementById('btnPlay');
const progress = document.getElementById('progress');
const currentTimeEl = document.getElementById('currentTime');
const durationEl = document.getElementById('duration');

function formatTime(sec) {
  if (!isFinite(sec) || sec < 0) return "0:00";
  const m = Math.floor(sec / 60);
  const s = Math.floor(sec % 60);
  return `${m}:${s < 10 ? "0" : ""}${s}`;
}

btnPlay.addEventListener('click', async () => {
  try {
    if (audio.paused) {
      await audio.play();
      btnPlay.textContent = "❚❚";
    } else {
      audio.pause();
      btnPlay.textContent = "▶";
    }
  } catch (err) {
    alert("Revisa que el archivo de audio (.mp3) esté subido en el repositorio y coincida con el nombre en src.");
  }
});

audio.addEventListener('loadedmetadata', () => {
  durationEl.textContent = formatTime(audio.duration);
});

audio.addEventListener('timeupdate', () => {
  if (audio.duration) {
    progress.value = (audio.currentTime / audio.duration) * 100;
    currentTimeEl.textContent = formatTime(audio.currentTime);
  }
});

progress.addEventListener('input', () => {
  if (audio.duration) {
    audio.currentTime = (progress.value / 100) * audio.duration;
  }
});

audio.addEventListener('ended', () => {
  btnPlay.textContent = "▶";
  progress.value = 0;
});
</script>
</body>
</html>
