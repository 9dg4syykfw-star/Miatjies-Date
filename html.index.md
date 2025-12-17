# 🏃🏽‍♂️  
  
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
  <title>Miatjies 💕</title>  
  <style>  
    body {  
      margin: 0;  
      font-family: 'Segoe UI', sans-serif;  
      background: linear-gradient(135deg, #fce4ec, #f8bbd0);  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      height: 100vh;  
      text-align: center;  
      color: #5a2a44;  
    }  
  
    .card {  
      background: #fff;  
      padding: 30px;  
      border-radius: 20px;  
      max-width: 350px;  
      box-shadow: 0 15px 30px rgba(0,0,0,0.1);  
      animation: fadeIn 1.5s ease;  
    }  
  
    h1 {  
      font-size: 1.8em;  
      margin-bottom: 10px;  
    }  
  
    p {  
      font-size: 1.05em;  
      margin-bottom: 25px;  
    }  
  
    .buttons {  
      display: flex;  
      justify-content: center;  
      gap: 15px;  
    }  
  
    button {  
      border: none;  
      padding: 12px 20px;  
      border-radius: 25px;  
      font-size: 1em;  
      cursor: pointer;  
      transition: transform 0.2s;  
    }  
  
    #yesBtn {  
      background: #f48fb1;  
      color: white;  
    }  
  
    #noBtn {  
      background: #e0e0e0;  
      color: #555;  
      position: relative;  
    }  
  
    button:hover {  
      transform: scale(1.05);  
    }  
  
    @keyframes fadeIn {  
      from { opacity: 0; transform: translateY(20px); }  
      to { opacity: 1; transform: translateY(0); }  
    }  
  </style>  
</head>  
<body>  
  
  <div class="card">  
    <h1>Miatjies 💕</h1>  
    <p>  
      From the moment you walked into my life, you made everything softer,  
      brighter, and a little more magical. I smile more because of you…  
      and I’d love to steal some time together.  
      <br><br>  
      Love,<br>  
      <strong>Ryantjies</strong>  
    </p>  
  
    <h2>Will you go on a date with me? 🌸</h2>  
  
    <div class="buttons">  
      <button id="yesBtn" onclick="sayYes()">Yes 💖</button>  
      <button id="noBtn" onmouseover="moveNo()">No 🙈</button>  
    </div>  
  </div>  
  
  <script>  
    function sayYes() {  
      document.body.innerHTML = `  
        <div style="  
          display:flex;  
          justify-content:center;  
          align-items:center;  
          height:100vh;  
          text-align:center;  
          background:linear-gradient(135deg,#fce4ec,#f8bbd0);  
          font-family:'Segoe UI',sans-serif;  
          color:#5a2a44;  
        ">  
          <div>  
            <h1>Yayyy! 💕🌸</h1>  
            <p style="font-size:1.2em;">  
              You just made Ryantjies the happiest person ever.  
              <br><br>  
              I can’t wait to spend time with you 💖  
            </p>  
          </div>  
        </div>  
      `;  
    }  
  
    function moveNo() {  
      const noBtn = document.getElementById('noBtn');  
      const x = Math.random() * 200 - 100;  
      const y = Math.random() * 200 - 100;  
      noBtn.style.transform = `translate(${x}px, ${y}px)`;  
    }  
  </script>  
  
</body>  
</html>  
