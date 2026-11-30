<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>EL CARTAIO</title>
<style>
* {
    box-sizing: border-box;
}

html, body {
    margin: 0;
    padding: 0;
    background: #000;
    overflow-x: hidden;
    font-family: Arial, sans-serif;
}

/* CONTENITORI VIDEO (1 a destra e 1 a sinistra) */
.video-box {
    position: fixed;
    width: 240px;
    height: 520px;
    top: 50%;
    transform: translateY(-50%);
    border-radius: 14px;
    border: 2px solid #ff0000;
    box-shadow: 0 0 20px #ff0000, 0 0 40px #ffff00;
    background: #0a0a0a;
    overflow: hidden;
    z-index: 9999;
}

/* POSIZIONE */
.video-left { left: 15px; }
.video-right { right: 15px; }

/* VIDEO BASE E OVERLAY */
.video-box video {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

/* OVERLAY VIDEO */
.overlay-video {
    position: absolute;
    width: 100%;
    height: 100%;
    top: 0;
    left: 0;
    opacity: 0;
    transition: opacity 0.6s ease;
    pointer-events: none;
    z-index: 2;
}

/* TESTO DINAMICFM (sempre sopra ai video) */
.video-text {
    position: absolute;
    bottom: 12px;
    left: 0;
    width: 100%;
    text-align: center;
    color: #fff;
    font-size: 22px;
    font-weight: bold;
    text-shadow: 0 0 8px #fff, 0 0 15px #ff0000;
    pointer-events: none;
    z-index: 3;
    animation: wave 3s ease-in-out infinite;
}

/* ANIMAZIONE ONDA */
@keyframes wave {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    25% { transform: translateY(-4px) rotate(-1deg); }
    75% { transform: translateY(4px) rotate(1deg); }
}

/* Adattamento automatico su schermi piccoli/telefoni */
@media (max-width: 600px) {
    .video-box {
        width: 130px;
        height: 280px;
    }
    .video-text {
        font-size: 16px;
    }
}
</style>
</head>
<body>

<!-- RETTANGOLO SINISTRO -->
<div class="video-box video-left">
    <video autoplay loop muted playsinline>
        <source src="https://i.imgur.com/lRUv4ik.mp4" type="video/mp4">
    </video>
    
    <!-- Overlay bianca3 sinistra -->
    <div class="overlay-video" id="whiteLeft">
        <video autoplay loop muted playsinline>
            <source src="https://i.imgur.com/lRUv4ik.mp4" type="video/mp4">
        </video>
    </div>

    <div class="video-text">BUONE</div>
</div>

<!-- RETTANGOLO DESTRO -->
<div class="video-box video-right">
    <video autoplay loop muted playsinline>
        <source src="https://i.imgur.com/lRUv4ik.mp4" type="video/mp4">
    </video>
    
    <!-- Overlay bianca3 destra -->
    <div class="overlay-video" id="whiteRight">
        <video autoplay loop muted playsinline>
            <source src="https://i.imgur.com/lRUv4ik.mp4" type="video/mp4">
        </video>
    </div>

    <div class="video-text">FESTE</div>
</div>

<script>
const whiteLeft  = document.getElementById('whiteLeft');
const whiteRight = document.getElementById('whiteRight');

function avviaCicloOverlay() {
    // 0s - 15s: Overlay attivo a SINISTRA
    whiteLeft.style.opacity = '1';
    whiteRight.style.opacity = '0';

    // 15s - 30s: Overlay attivo a DESTRA
    setTimeout(() => {
        whiteLeft.style.opacity = '0';
        whiteRight.style.opacity = '1';
    }, 15000);

    // 30s - 45s: Entrambi gli overlay nascosti (si vedono i video base)
    setTimeout(() => {
        whiteLeft.style.opacity = '0';
        whiteRight.style.opacity = '0';
    }, 30000);
}

// Parte subito e si ripete in modo pulito ogni 45 secondi
avviaCicloOverlay();
setInterval(avviaCicloOverlay, 45000);
</script>

</body>
</html>
