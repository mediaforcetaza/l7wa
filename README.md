<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sex Positions and Dares</title>

<style>
body {
  margin: 0;
  text-align: center;
  font-family: -apple-system, sans-serif;
  color: white;
  padding: 30px;

  /* Romantic Background Image */
  background: url('https://i.pinimg.com/736x/0b/fc/b5/0bfcb59b49921ebe0e7121828b67516c.jpg') no-repeat center center fixed;
  background-size: cover;
}

/* Dark overlay for better readability */
body::before {
  content: "";
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  z-index: -1;
}

h1 {
  font-size: 28px;
  margin-bottom: 10px;
}

h3 {
  font-size: 20px;
  margin-bottom: 8px;
}

/* Stylish Buttons */
button {
  padding: 16px 24px;
  font-size: 17px;
  margin: 10px;
  border-radius: 12px;
  border: none;
  color: white;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 6px 15px rgba(0,0,0,0.3);
}

/* Hover effects */
button:hover {
  transform: scale(1.05);
  box-shadow: 0 8px 20px rgba(0,0,0,0.4);
}

/* Button styles by type */
.said {
  background: linear-gradient(135deg, #007aff, #00c6ff);
}

.majda {
  background: linear-gradient(135deg, #ff2d55, #ff7096);
}

.upload {
  background: linear-gradient(135deg, #34c759, #6efc8a);
  color: black;
}

.delete {
  background: linear-gradient(135deg, #555, #888);
}

.sound-toggle {
  background: linear-gradient(135deg, #ffcc00, #ffeb3b);
  color: black;
}

img {
  width: 250px;
  max-width: 90%;
  margin-top: 20px;
  border-radius: 20px;
}

#result {
  margin-top: 20px;
  word-wrap: break-word;
}

/* Animation for text and images */
@keyframes fadeInScale {
  0% { opacity: 0; transform: scale(0.8); }
  100% { opacity: 1; transform: scale(1); }
}

.animated-text {
  animation: fadeInScale 0.6s ease-in-out;
}

/* Timer styling */
#timer {
  margin-top: 15px;
  font-size: 24px;
  font-weight: bold;
  color: #ffcc00;
}

/* Countdown bar */
#progress-container {
  width: 80%;
  height: 20px;
  background: rgba(255,255,255,0.3);
  border-radius: 10px;
  margin: 10px auto;
  overflow: hidden;
}

#progress-bar {
  height: 100%;
  width: 100%;
  background: #ff2d55;
  border-radius: 10px;
  transition: width 1s linear;
}
</style>
</head>

<body>

<h1>Sex Positions and Dares</h1>

<h3>Positions</h3>
<button class="said" onclick="chooseSaidPosition()">Said Position</button>
<button class="majda" onclick="chooseMajdaPosition()">Majda Position</button>

<h3>Dares</h3>
<button class="said" onclick="chooseSaidDare()">Said Dare</button>
<button class="majda" onclick="chooseMajdaDare()">Majda Dare</button>

<br><br>

<button class="upload" onclick="startUpload()">Upload Pictures</button>
<button class="delete" onclick="deleteAll()">🗑 Delete All</button>
<button class="sound-toggle" id="soundBtn" onclick="toggleSound()">Sound: ON</button>

<input type="file" id="uploadInput" accept="image/*" style="display:none">

<div id="result"></div>
<div id="timer"></div>
<div id="progress-container" style="display:none;">
  <div id="progress-bar"></div>
</div>

<!-- Audio for timer end -->
<audio id="endSound" src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_0b6df3d14c.mp3?filename=people-stop-rest-84947.mp3" preload="auto"></audio>

<script>
let saidPositions = JSON.parse(localStorage.getItem("saidPositions")) || [];
let majdaPositions = JSON.parse(localStorage.getItem("majdaPositions")) || [];

const saidDares = [
  "Do 15 pushups",
  "Dance for 1 minute",
  "Call someone randomly"
];

const majdaDares = [
  "Sing a song",
  "Do 10 squats",
  "Act like a movie character"
];

let uploadTarget = "";
let soundEnabled = true; // Sound ON by default
let countdownInterval;

// Toggle sound
function toggleSound() {
  soundEnabled = !soundEnabled;
  document.getElementById("soundBtn").textContent = "Sound: " + (soundEnabled ? "ON" : "OFF");
}

// Image Upload
function startUpload() {
  const choice = prompt("Type 'Said' or 'Majda' to upload picture for:");
  if (!choice) return;

  if (choice.toLowerCase() === "said") uploadTarget = "said";
  else if (choice.toLowerCase() === "majda") uploadTarget = "majda";
  else { alert("Please type Said or Majda"); return; }

  document.getElementById("uploadInput").click();
}

document.getElementById("uploadInput").addEventListener("change", function(event) {
  const file = event.target.files[0];
  const reader = new FileReader();

  reader.onload = function(e) {
    if (uploadTarget === "said") {
      saidPositions.push(e.target.result);
      localStorage.setItem("saidPositions", JSON.stringify(saidPositions));
    } else {
      majdaPositions.push(e.target.result);
      localStorage.setItem("majdaPositions", JSON.stringify(majdaPositions));
    }
    alert("Picture added!");
  };

  if (file) reader.readAsDataURL(file);
});

// Positions
function chooseSaidPosition() {
  if (saidPositions.length === 0) { alert("Upload Said pictures first!"); return; }
  const random = saidPositions[Math.floor(Math.random() * saidPositions.length)];
  document.getElementById("result").innerHTML = "<img src='" + random + "' class='animated-text'>";
  document.getElementById("timer").textContent = "";
  document.getElementById("progress-container").style.display = "none";
}

function chooseMajdaPosition() {
  if (majdaPositions.length === 0) { alert("Upload Majda pictures first!"); return; }
  const random = majdaPositions[Math.floor(Math.random() * majdaPositions.length)];
  document.getElementById("result").innerHTML = "<img src='" + random + "' class='animated-text'>";
  document.getElementById("timer").textContent = "";
  document.getElementById("progress-container").style.display = "none";
}

// Dares with Countdown + Sound option
function startDare(dareArray) {
  const randomDare = dareArray[Math.floor(Math.random() * dareArray.length)];

  let time = parseInt(prompt("Set timer in seconds:"));
  if (isNaN(time) || time <= 0) { alert("Please enter a valid number of seconds."); return; }

  document.getElementById("result").innerHTML = "<h2 class='animated-text'>" + randomDare + "</h2>";

  const timerDiv = document.getElementById("timer");
  const progressBar = document.getElementById("progress-bar");
  const progressContainer = document.getElementById("progress-container");
  const endSound = document.getElementById("endSound");

  progressContainer.style.display = "block";
  progressBar.style.width = "100%";

  let remaining = time;

  clearInterval(countdownInterval);
  timerDiv.textContent = "⏱ " + remaining + "s remaining";

  // Unlock sound on iOS
  if(soundEnabled) endSound.play().then(()=>endSound.pause()).catch(()=>{});

  countdownInterval = setInterval(() => {
    remaining--;
    timerDiv.textContent = "⏱ " + remaining + "s remaining";
    progressBar.style.width = ((remaining / time) * 100) + "%";

    if (remaining <= 0) {
      clearInterval(countdownInterval);
      timerDiv.textContent = "⏱ Time's up!";
      progressBar.style.width = "0%";

      // Play sound only if enabled
      if(soundEnabled) {
        endSound.currentTime = 0;
        endSound.play().catch(err => console.log("Sound blocked:", err));
      }
    }
  }, 1000);
}

function chooseSaidDare() { startDare(saidDares); }
function chooseMajdaDare() { startDare(majdaDares); }

// Delete All
function deleteAll() {
  if (confirm("Delete ALL pictures for both?")) {
    saidPositions = [];
    majdaPositions = [];
    localStorage.removeItem("saidPositions");
    localStorage.removeItem("majdaPositions");
    document.getElementById("result").innerHTML = "";
    document.getElementById("timer").textContent = "";
    document.getElementById("progress-container").style.display = "none";
    alert("All pictures deleted.");
  }
}
</script>

</body>
</html>
