<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Be My Valentine 💖</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      height: 100vh;
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
    }

    .card {
      background: white;
      padding: 30px;
      border-radius: 20px;
      width: 320px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.2);
    }

    h1 {
      color: #ff4d6d;
    }

    input {
      padding: 10px;
      width: 80%;
      border-radius: 10px;
      border: 1px solid #ccc;
      margin-top: 10px;
    }

    button {
      margin: 10px;
      padding: 10px 20px;
      border-radius: 20px;
      border: none;
      background: #ff4d6d;
      color: white;
      font-size: 16px;
      cursor: pointer;
    }

    #noBtn {
      background: #adb5bd;
      position: relative;
    }

    .hidden {
      display: none;
    }
  </style>
</head>
<body>

  <!-- Name Page -->
  <div class="card" id="namePage">
    <h1>Hey you 💌</h1>
    <p>Enter your name first</p>
    <input id="nameInput" placeholder="Your name..." />
    <br><br>
    <button onclick="goNext()">Continue 💖</button>
  </div>

  <!-- Valentine Page -->
  <div class="card hidden" id="valentinePage">
    <h1 id="question"></h1>
    <button onclick="yesClicked()">Yes 😍</button>
    <button id="noBtn" onmouseover="moveNo()">No 🙈</button>
  </div>

  <!-- Final Page -->
  <div class="card hidden" id="finalPage">
    <h1>Yayyyy 💞🥹</h1>
    <p>You just made my Valentine’s Day perfect 💖</p>
    <p>Forever yours 🌹</p>
  </div>

<script>
  let loverName = "";

  function goNext() {
    loverName = document.getElementById("nameInput").value;
    if (!loverName) return alert("Please enter your name 💕");

    document.getElementById("namePage").classList.add("hidden");
    document.getElementById("valentinePage").classList.remove("hidden");
    document.getElementById("question").innerText =
      `Will you be my Valentine, ${loverName}? 💘`;
  }

  function moveNo() {
    const btn = document.getElementById("noBtn");
    const x = Math.random() * 200 - 100;
    const y = Math.random() * 200 - 100;
    btn.style.transform = `translate(${x}px, ${y}px)`;
  }

  function yesClicked() {
    document.getElementById("valentinePage").classList.add("hidden");
    document.getElementById("finalPage").classList.remove("hidden");
  }
</script>

</body>
</html>
