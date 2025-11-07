<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Acessar Câmera — Exemplo</title>
  <style>
    /* CSS simples e limpo */
    body { font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; margin: 2rem; background:#f7f7f7; color:#111 }
    .card { background:#fff; padding:1rem; border-radius:10px; box-shadow:0 6px 18px rgba(0,0,0,.06); max-width:540px; margin:auto }
    video { width:100%; height:auto; background:#000; border-radius:6px; display:block; }
    .controls { display:flex; gap:.5rem; margin-top:.75rem }
    button { padding:.5rem .8rem; border-radius:8px; border:1px solid #ddd; background:#fff; cursor:pointer }
    button.primary { border-color:#0b6; font-weight:600 }
    .info { margin-top:.5rem; font-size:.9rem; color:#444 }
    .error { color:#b00; font-weight:600; }
  </style>
</head>
<body>
  <main class="card">
    <h2>Acessar câmera</h2>
    <video id="video" playsinline autoplay></video>

    <div class="controls">
      <button id="startBtn" class="primary">Abrir câmera</button>
      <button id="stopBtn">Parar câmera</button>
      <button id="screenshotBtn">Capturar foto</button>
    </div>

    <p class="info" id="status">Status: aguarda ação do usuário.</p>
    <p class="error" id="error" style="display:none"></p>

    <canvas id="canvas" style="display:none"></canvas>
  </main>

  <script>
    const startBtn = document.getElementById('startBtn');
    const stopBtn  = document.getElementById('stopBtn');
    const screenshotBtn = document.getElementById('screenshotBtn');
    const video = document.getElementById('video');
    const status = document.getElementById('status');
    const errorEl = document.getElementById('error');
    const canvas = document.getElementById('canvas');

    let stream = null;

    async function startCamera() {
      errorEl.style.display = 'none';
      try {
        // Pede permissão ao usuário: o browser vai mostrar o prompt
        stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" }, audio: false });
        video.srcObject = stream;
        status.textContent = 'Status: câmera ativa.';
      } catch (err) {
        // Trate erros de permissão / dispositivo
        if (err.name === 'NotAllowedError' || err.name === 'SecurityError') {
          errorEl.textContent = 'Permissão negada. Permita o acesso à câmera nas configurações do navegador.';
        } else if (err.name === 'NotFoundError') {
          errorEl.textContent = 'Nenhuma câmera encontrada neste dispositivo.';
        } else {
          errorEl.textContent = 'Erro ao acessar a câmera: ' + err.message;
        }
        errorEl.style.display = 'block';
        status.textContent = 'Status: inativo.';
        stream = null;
      }
    }

    function stopCamera() {
      if (!stream) {
        status.textContent = 'Status: nada para parar.';
        return;
