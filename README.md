# piaquiz
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>PiaQuiz</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    body { font-family: Arial, sans-serif; max-width: 480px; margin: auto; padding: 1rem; background: #f7f7fc; }
    .hidden { display: none; }
    .question { margin-bottom: 1rem; background: white; padding: 1rem; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); }
    button { background: #7a52ff; color: white; border: none; padding: 0.6rem 1rem; border-radius: 5px; cursor: pointer; }
    .score { font-weight: bold; font-size: 1.2rem; }
  </style>
</head>
<body>
  <h1>PiaQuiz</h1>
  <div id="greet"></div>
  <div id="quiz-container">
    <div id="question-box"></div>
    <div id="controls"></div>
  </div>
  <div id="result" class="hidden">
    <p class="score" id="final-score"></p>
    <p id="message"></p>
    <button id="replay">Jogar de novo</button>
    <div>
      <input type="text" id="share-link" readonly style="width:100%"/>
      <button id="copy-link">Copiar link</button>
    </div>
    <p>Maior placar: <span id="best-score">0</span></p>
  </div>
  <script src="script.js"></script>
</body>
</html>