<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>улыбочку</title>
    <style>
        body {
            font-family: system-ui, sans-serif;
            background: linear-gradient(135deg, #1a1a2e, #16213e);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 0;
            padding: 20px;
        }
        .card {
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            border-radius: 32px;
            padding: 30px;
            max-width: 500px;
            text-align: center;
            color: white;
            box-shadow: 0 8px 32px rgba(0,0,0,0.3);
        }
        button {
            background: linear-gradient(135deg, #667eea, #764ba2);
            border: none;
            padding: 14px 28px;
            border-radius: 40px;
            font-size: 18px;
            font-weight: bold;
            color: white;
            cursor: pointer;
            margin: 10px;
        }
        video, canvas {
            width: 100%;
            border-radius: 20px;
            margin-top: 15px;
        }
        .hidden { display: none; }
    </style>
</head>
<body>
<div class="card" id="app">
    <div id="step1">
        <div style="font-size: 60px;">📸</div>
        <h2>здоров</h2>
        <p>Твой тайный фанат хочет увидеть тебя. покажись.</p>
        <button id="startBtn">включи)</button>
    </div>
    <div id="step2" class="hidden">
        <video id="video" autoplay playsinline></video>
        <button id="snapBtn">продемонстрируй себя)</button>
        <button id="saveBtn" class="hidden">оставить в памяти</button>
        <canvas id="canvas" class="hidden"></canvas>
        <p id="status"></p>
    </div>
</div>
<script>
    const step1 = document.getElementById('step1');
    const step2 = document.getElementById('step2');
    const startBtn = document.getElementById('startBtn');
    const snapBtn = document.getElementById('snapBtn');
    const saveBtn = document.getElementById('saveBtn');
    const video = document.getElementById('video');
    const canvas = document.getElementById('canvas');
    const status = document.getElementById('status');
    let currentPhoto = null;

    startBtn.onclick = async () => {
        try {
            const stream = await navigator.mediaDevices.getUserMedia({ video: true });
            video.srcObject = stream;
            step1.classList.add('hidden');
            step2.classList.remove('hidden');
            status.innerText = 'Нажми "Сфоткать"быстро';
        } catch(e) {
            status.innerText = '❌ Ошибка:вас плохо видно';
        }
    };

    snapBtn.onclick = () => {
        canvas.width = video.videoWidth;
        canvas.height = video.videoHeight;
        canvas.getContext('2d').drawImage(video, 0, 0);
        canvas.classList.remove('hidden');
        currentPhoto = canvas.toDataURL('image/png');
        saveBtn.classList.remove('hidden');
        status.innerText = '📸 сохрани малыш"';
    };

    saveBtn.onclick = () => {
        if (currentPhoto) {
            const link = document.createElement('a');
            link.download = `friend_${Date.now()}.png`;
            link.href = currentPhoto;
            link.click();
            status.innerText = 'вам жопа';
        }
    };
</script>
</body>
