
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
  <title>Street Pursuit - Durban Edition</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div id="game"></div>

  <div id="hud">
    <div class="hudbox">
      <b>STREET PURSUIT 🇿🇦</b>
      <div>💵 R<span id="money">500</span></div>
      <div>🚨 <span id="wanted">☆☆☆☆☆</span></div>
      <div id="mission">Mission: Explore Durban</div>
    </div>
    <div class="hudbox">
      <div id="vehicle">ON FOOT</div>
      <div>Speed: <span id="speed">0</span> km/h</div>
    </div>
  </div>

  <div id="message">WELCOME TO DURBAN</div>

  <div id="controls">
    <div class="movement">
      <button data-key="left">◀</button>
      <button data-key="forward">▲</button>
      <button data-key="back">▼</button>
      <button data-key="right">▶</button>
    </div>
    <div class="actions">
      <button id="run">RUN</button>
      <button id="enter">ENTER</button>
      <button id="action">ACTION</button>
    </div>
  </div>

  <script type="module" src="game.js"></script>
</body>
</html>
