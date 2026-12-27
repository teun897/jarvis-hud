
<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>J.A.R.V.I.S.</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: radial-gradient(circle, #102b45, #020812 70%);
      color: #00d9ff;
      font-family: Arial, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      overflow: hidden;
    }

    h1 {
      font-size: 42px;
      letter-spacing: 8px;
      text-shadow: 0 0 20px #00d9ff;
    }

    #clock {
      font-size: 28px;
      margin: 10px;
    }

    .circle {
      width: 190px;
      height: 190px;
      border: 5px solid #00d9ff;
      border-radius: 50%;
      margin: 30px;
      box-shadow: 0 0 25px #00d9ff,
                  inset 0 0 25px #00d9ff;
      animation: pulse 2s infinite;
    }

    @keyframes pulse {
      50% {
        box-shadow: 0 0 55px #00d9ff,
                    inset 0 0 40px #00d9ff;
      }
    }

    button {
      background: transparent;
      color: #00d9ff;
      border: 2px solid #00d9ff;
      padding: 15px 28px;
      border-radius: 30px;
      font-size: 17px;
      margin: 10px;
      box-shadow: 0 0 15px #00d9ff;
    }

    #status {
      margin: 20px;
      font-size: 17px;
    }
  </style>
</head>

<body>
  <h1>J.A.R.V.I.S.</h1>
  <div id="clock">00:00:00</div>

  <div class="circle"></div>

  <p id="status">Systeem staat klaar.</p>

  <button onclick="startJarvis()">START JARVIS</button>
  <button onclick="speakJarvis()">SPREEK</button>

  <script>
    function updateClock() {
      document.getElementById("clock").textContent =
        new Date().toLocaleTimeString("nl-NL");
    }

    setInterval(updateClock, 1000);
    updateClock();

    function startJarvis() {
      document.getElementById("status").textContent =
        "Goedendag. J.A.R.V.I.S. is online.";
      speak("Goedendag. J.A.R.V.I.S. is online.");
    }

    function speakJarvis() {
      speak("Ik sta tot uw dienst.");
    }

    function speak(message) {
      if ("speechSynthesis" in window) {
        const voice = new SpeechSynthesisUtterance(message);
        voice.lang = "nl-NL";
        speechSynthesis.speak(voice);
      }
    }
  </script>
</body>
</html>

