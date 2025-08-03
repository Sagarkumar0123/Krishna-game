# Krishna-game
My krishna bhajan 
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>भक्ति ऐप</title>
  <link rel="stylesheet" href="style.css" />
  <link rel="manifest" href="manifest.json" />
</head>
<body>
  <div class="container">
    <h1>श्रीकृष्ण भजन</h1>
    <img src="krishna.png" alt="Krishna" class="image" />
    <button onclick="playBhajan()">भजन चलाओ</button>
    <audio id="bhajan">
      <source src="bhajan.mp3" type="audio/mp3" />
    </audio>
  </div>
  <script src="script.js"></script>
</body>
</html>
body {
  font-family: sans-serif;
  text-align: center;
  background: #fff8e1;
}

.container {
  margin-top: 50px;
}

.image {
  width: 200px;
  margin-bottom: 20px;
}

button {
  padding: 15px 25px;
  font-size: 18px;
  background: #ff9800;
  color: white;
  border: none;
  border-radius: 10px;
}
function playBhajan() {
  document.getElementById("bhajan").play();
}
