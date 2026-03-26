# weddingg
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Avneesh ❤️ Sakshi | Wedding</title>
    <link rel="stylesheet" href="style.css">
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>
</head>
<body onclick="playMusic(); launchFireworks();">

    <div class="royal-overlay"></div>

    <header class="hero">
        <h2 class="hindi-text">शुभ विवाह</h2>
        <h1>Avneesh <span class="heart">❤️</span> Sakshi</h1>
        <p class="date">23 February 2026</p>
        <div class="music-control">Click anywhere for Music & Fireworks 🎆</div>
    </header>

    <section class="upload-section">
        <h3>Mark Your Presence</h3>
        <form id="guestForm">
            <input type="text" id="guestName" placeholder="Your Name" required>
            <select id="guestSide">
                <option value="Bride">Team Bride 💃</option>
                <option value="Groom">Team Groom 🕺</option>
            </select>
            <input type="text" id="relation" placeholder="Relation (e.g. Friend, Cousin)">
            <input type="file" id="guestPhoto" accept="image/*" required>
            <button type="submit" id="submitBtn">Upload & Wish</button>
        </form>
    </section>

    <section class="gallery">
        <h3>Guest Gallery (Live)</h3>
        <div id="guestDisplay" class="grid-container">
            </div>
    </section>

    <audio id="bgMusic" loop>
        <source src="https://www.bensound.com/bensound-music/bensound-love.mp3" type="audio/mpeg">
    </audio>

    <script src="https://www.gstatic.com/firebasejs/9.0.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.0.0/firebase-database-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.0.0/firebase-storage-compat.js"></script>
    <script src="script.js"></script>
</body>
</html>
@import url('https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700&family=Great+Vibes&display=swap');

body {
    margin: 0;
    padding: 0;
    background: #2c0404; /* Deep Royal Maroon */
    background-image: url('https://www.transparenttextures.com/patterns/pinstriped-suit.png'), 
                      url('https://img.freepik.com/free-vector/red-roses-background-design_1284-15340.jpg');
    background-attachment: fixed;
    color: #f1d279; /* Royal Gold */
    font-family: 'Cinzel Decorative', cursive;
    text-align: center;
}

.hero {
    padding: 100px 20px;
    background: rgba(0, 0, 0, 0.5);
    border-bottom: 3px solid #f1d279;
}

.hindi-text { font-size: 2.5rem; margin-bottom: 0; }
h1 { font-family: 'Great Vibes', cursive; font-size: 4rem; margin-top: 10px; }

.upload-section {
    background: rgba(255, 255, 255, 0.1);
    margin: 20px auto;
    padding: 30px;
    width: 80%;
    border-radius: 15px;
    border: 1px solid #f1d279;
}

input, select, button {
    display: block;
    width: 90%;
    margin: 10px auto;
    padding: 12px;
    border-radius: 5px;
    border: none;
}

button {
    background: #f1d279;
    color: #2c0404;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

.grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 15px;
    padding: 20px;
}

.guest-card {
    background: white;
    color: black;
    padding: 10px;
    border-radius: 10px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.5);
}

.guest-card img { width: 100%; border-radius: 5px; }
// Fireworks Logic
function launchFireworks() {
    var duration = 3 * 1000;
    var end = Date.now() + duration;

    (function frame() {
        confetti({
            particleCount: 5,
            angle: 60,
            spread: 55,
            origin: { x: 0 },
            colors: ['#ffd700', '#ff0000']
        });
        confetti({
            particleCount: 5,
            angle: 120,
            spread: 55,
            origin: { x: 1 },
            colors: ['#ffd700', '#ff0000']
        });

        if (Date.now() < end) {
            requestAnimationFrame(frame);
        }
    }());
}

function playMusic() {
    let audio = document.getElementById("bgMusic");
    audio.play().catch(e => console.log("Audio waiting for interaction"));
}

// NOTE: You must paste your Firebase Config here to make the upload live
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT.firebaseio.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "YOUR_ID",
    appId: "YOUR_APP_ID"
};

// Initialize Firebase (Example only - requires real config)
// firebase.initializeApp(firebaseConfig);
// const db = firebase.database();
