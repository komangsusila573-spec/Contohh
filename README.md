<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday Praja Sayanggg 💖</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #ffe0ec, #fff3f9);
      color: #333;
      text-align: center;
      overflow-x: hidden;
    }
    header {
      padding: 60px 20px 20px;
      opacity: 0;
      animation: fadeIn 2s ease forwards;
    }
    h1 {
      font-size: 2.5em;
      color: #ff4b6e;
      animation: glow 2s infinite alternate;
    }
    @keyframes glow {
      from { text-shadow: 0 0 10px #ff9bb0; }
      to { text-shadow: 0 0 25px #ff4b6e; }
    }
    p {
      font-size: 1.1em;
    }
    .gallery {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px;
      padding: 20px;
      opacity: 0;
      animation: fadeIn 3s ease 1.5s forwards;
    }
    .gallery img {
      width: 260px;
      height: 340px;
      object-fit: cover;
      border-radius: 15px;
      box-shadow: 0 6px 15px rgba(0,0,0,0.2);
      transition: transform 0.3s;
    }
    .gallery img:hover {
      transform: scale(1.05);
    }
    .message-box {
      max-width: 700px;
      background: white;
      margin: 40px auto;
      padding: 25px;
      border-radius: 15px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
      opacity: 0;
      animation: fadeIn 3s ease 3s forwards;
    }
    .message-box h2 {
      color: #ff4b6e;
      font-size: 1.6em;
    }
    footer {
      margin-top: 40px;
      padding: 20px;
      font-size: 0.9em;
      color: #777;
      opacity: 0;
      animation: fadeIn 3s ease 5s forwards;
    }

    /* Balon animasi */
    .balloon {
      position: absolute;
      bottom: -150px;
      width: 80px;
      height: 100px;
      background-color: #ff8ba7;
      border-radius: 50%;
      animation: floatUp 8s ease-in infinite;
      opacity: 0.8;
    }
    @keyframes floatUp {
      0% { transform: translateY(0) rotate(0); opacity: 0.8; }
      100% { transform: translateY(-120vh) rotate(360deg); opacity: 0; }
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <!-- Musik -->
  <audio autoplay loop>
    <source src="ulangtahun.mp3" type="audio/mpeg">
    Browser kamu tidak mendukung audio.
  </audio>

  <header>
    <h1>🎂 Happy Birthday Praja Sayanggg 💖</h1>
    <p>Semoga harimu seindah senyummu dan secerah masa depanmu 🌸</p>
  </header>

  <!-- Galeri foto -->
  <section class="gallery">
    <img src="6478D3FA-BE71-4978-B681-D73070A323F6.jpeg" alt="Foto 1">
    <img src="A0743F42-5BB9-4298-B093-1578C7FAF92E.jpeg" alt="Foto 2">
    <img src="0196724C-1570-4968-A02E-B5C0F1A80E79.jpeg" alt="Foto 3">
    <img src="4AF88FEA-2750-40BB-B620-0D9877147938.jpeg" alt="Foto 4">
    <img src="AF990FCD-F144-42A2-9B61-15D40C995DBD.jpeg" alt="Foto 5">
  </section>

  <!-- Pesan cinta -->
  <div class="message-box">
    <h2>💌 Pesan Spesial 💌</h2>
    <p>
      Terimakasih telah hadir dihidupku ya sayanggg,  
      makasih kamu udah memberikan banyak pembelajaran baru tentang banyak hal. 💞  
      Semoga di usiamu yang baru ini kamu sehat selalu,  
      jadi makin dewasa, makin ceria, makin sabar,  
      makin sayang sama aku, dan dilancarkan dalam mewujudkan cita-citamu.  
      <br><br>
      🎉 <strong>Happy birthday sayanggg!</strong> 🎈
    </p>
  </div>

  <footer>
    Dibuat dengan ❤️ oleh seseorang yang sangat mencintaimu
  </footer>

  <!-- Script balon & confetti -->
  <script>
    function createBalloon() {
      const balloon = document.createElement("div");
      balloon.classList.add("balloon");
      const colors = ["#ff8ba7", "#ffb3c6", "#ffd6e8", "#ffc8a2", "#ffacc7"];
      balloon.style.left = Math.random() * window.innerWidth + "px";
      balloon.style.background = colors[Math.floor(Math.random() * colors.length)];
      balloon.style.animationDuration = 6 + Math.random() * 5 + "s";
      document.body.appendChild(balloon);
      setTimeout(() => balloon.remove(), 8000);
    }
    setInterval(createBalloon, 800);

    function confetti() {
      const conf = document.createElement("div");
      conf.style.position = "fixed";
      conf.style.width = "10px";
      conf.style.height = "10px";
      conf.style.background = "hsl(" + Math.random() * 360 + ",100%,80%)";
      conf.style.left = Math.random() * window.innerWidth + "px";
      conf.style.top = "-10px";
      conf.style.borderRadius = "50%";
      conf.style.opacity = 0.8;
      conf.style.transition = "top 4s ease-out, opacity 4s ease-out";
      document.body.appendChild(conf);
      setTimeout(() => {
        conf.style.top = window.innerHeight + "px";
        conf.style.opacity = 0;
      }, 100);
      setTimeout(() => conf.remove(), 4000);
    }
    setInterval(confetti, 200);
  </script>

</body>
</html>
