<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>You’re Invited 🎂</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Poppins:wght@300;400&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      background: linear-gradient(135deg, #111, #2a2a2a);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Poppins', sans-serif;
      color: white;
    }

    .invite {
      background: rgba(255,255,255,0.08);
      backdrop-filter: blur(12px);
      border-radius: 24px;
      padding: 40px;
      width: 90%;
      max-width: 420px;
      text-align: center;
      animation: fadeIn 1.5s ease;
      box-shadow: 0 20px 60px rgba(0,0,0,0.5);
    }

    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 34px;
      margin-bottom: 10px;
    }

    .hosts {
      font-size: 14px;
      opacity: 0.85;
      margin-bottom: 25px;
    }

    .divider {
      width: 50px;
      height: 2px;
      background: white;
      margin: 20px auto;
      opacity: 0.6;
    }

    .details p {
      margin: 10px 0;
      font-size: 15px;
    }

    .highlight {
      font-weight: 600;
    }

    .dress {
      margin-top: 15px;
      font-size: 14px;
      opacity: 0.9;
    }

    .quirky {
      margin: 25px 0;
      font-style: italic;
      font-size: 14px;
      opacity: 0.8;
    }

    .rsvp {
      margin-top: 30px;
    }

    .rsvp h3 {
      font-weight: 400;
      margin-bottom: 15px;
    }

    button {
      border: none;
      padding: 12px 22px;
      margin: 8px;
      border-radius: 30px;
      cursor: pointer;
      font-size: 14px;
      transition: all 0.3s ease;
    }

    .yes {
      background: white;
      color: black;
    }

    .hell-yes {
      background: #ff5fa2;
      color: white;
    }

    button:hover {
      transform: scale(1.08);
    }

    .thankyou {
      display: none;
      margin-top: 25px;
      font-size: 16px;
      animation: pop 0.6s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes pop {
      0% { transform: scale(0.8); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
  </style>
</head>

<body>

  <div class="invite">
    <h1>Birthday Soirée 🎂</h1>
    <p class="hosts">Hosted by <strong>Vishal, Aryan & Rohan</strong></p>

    <div class="divider"></div>

    <div class="details">
      <p>🕓 <span class="highlight">4 PM onwards</span></p>
      <p>🏠 House Party: <span class="highlight">Padmavati Springs 201</span></p>
      <p>🍽️ Dinner: <span class="highlight">Rooftop Berries, Bandra</span></p>
    </div>

    <p class="dress">🤍 Dress Code: <strong>White Tops</strong></p>

    <p class="quirky">
      Please leave all your problems at home,<br>
      bring good energy, bad jokes,<br>
      and stay till we forget what time it is.
    </p>

    <div class="rsvp">
      <h3>Are you coming?</h3>
      <button class="yes" onclick="rsvp()">Yes</button>
      <button class="hell-yes" onclick="rsvp()">Hell Yes 🔥</button>
    </div>

    <p class="thankyou" id="thankyou">
      🎉 Locked in. See you there. No backing out now.
    </p>
  </div>

  <script>
    function rsvp() {
      document.getElementById("thankyou").style.display = "block";
      confetti();
    }

    function confetti() {
      for (let i = 0; i < 40; i++) {
        const conf = document.createElement("div");
        conf.style.position = "fixed";
        conf.style.left = Math.random() * 100 + "vw";
        conf.style.top = "-10px";
        conf.style.width = "6px";
        conf.style.height = "6px";
        conf.style.background = ["#fff", "#ff5fa2", "#ffd700"][Math.floor(Math.random()*3)];
        conf.style.animation = "fall 2.5s linear";
        document.body.appendChild(conf);

        setTimeout(() => conf.remove(), 2500);
      }
    }

    const style = document.createElement("style");
    style.innerHTML = `
      @keyframes fall {
        to {
          transform: translateY(100vh) rotate(360deg);
          opacity: 0;
        }
      }
    `;
    document.head.appendChild(style);
  </script>

</body>
</html>
