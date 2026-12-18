# Mustafa Çınar Yakan
# Cam oyunu
#<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cam Köprü Oyunu</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, sans-serif;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at top, #1e293b, #090d16);
      color: #f8fafc;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 24px 16px 40px;
    }

    header {
      text-align: center;
      max-width: 640px;
      margin-bottom: 20px;
    }

    h1 {
      font-size: 1.8rem;
      letter-spacing: 0.5px;
      margin-bottom: 8px;
    }

    p {
      color: #cbd5e1;
      font-size: 0.95rem;
      line-height: 1.45;
    }

    .hud {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
      justify-content: center;
      margin: 16px 0 24px;
    }

    .badge {
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid rgba(148, 163, 184, 0.25);
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 0.9rem;
    }

    .bridge {
      display: flex;
      flex-direction: column-reverse;
      gap: 12px;
      width: 100%;
      max-width: 420px;
      padding: 20px;
      border-radius: 16px;
      background: rgba(15, 23, 42, 0.6);
      border: 1px solid rgba(148, 163, 184, 0.2);
    }

    .row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      align-items: center;
      position: relative;
    }

    .row-label {
      position: absolute;
      left: -34px;
      font-size: 0.78rem;
      color: #94a3b8;
      width: 26px;
      text-align: right;
    }

    .glass {
      height: 54px;
      border-radius: 10px;
      border: 1px solid rgba(186, 230, 253, 0.45);
      background: linear-gradient(
        135deg,
        rgba(186, 230, 253, 0.28),
        rgba(56, 189, 248, 0.12)
      );
      backdrop-filter: blur(4px);
      color: #e0f2fe;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      transition: transform 0.12s ease, background 0.2s ease, opacity 0.25s ease;
    }

    .glass:hover:not(:disabled) {
      transform: translateY(-2px);
      background: linear-gradient(
        135deg,
        rgba(186, 230, 253, 0.42),
        rgba(56, 189, 248, 0.22)
      );
    }

    .glass:disabled {
      cursor: default;
    }

    .glass.safe {
      background: rgba(34, 197, 94, 0.25);
      border-color: rgba(74, 222, 128, 0.75);
      color: #dcfce7;
    }

    .glass.broken {
      background: rgba(239, 68, 68, 0.16);
      border-color: rgba(248, 113, 113, 0.5);
      color: #fecaca;
      opacity: 0.35;
      text-decoration: line-through;
    }

    .status-box {
      margin-top: 22px;
      text-align: center;
      min-height: 56px;
    }

    .status-msg {
      font-size: 1rem;
      font-weight: 600;
      margin-bottom: 10px;
    }

    .btn-restart {
      padding: 10px 18px;
      border-radius: 10px;
      border: none;
      background: #ec4899;
      color: #fff;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-restart:hover {
      background: #db2777;
    }
  </style>
</head>
<body>
  <header>
    <h1>Cam Köprü Oyunu</h1>
    <p>Her adımda Sol veya Sağ camı seç. Kırılgan cama basarsan düşersin; son sırayı geçersen kazanırsın.</p>
  </header>

  <div class="hud">
    <div class="badge">Adım: <span id="stepDisplay">1</span> / <span id="totalDisplay">8</span></div>
    <div class="badge">Deneme: <span id="attemptDisplay">1</span></div>
    <div class="badge">En İyi: <span id="bestDisplay">0</span> adım</div>
  </div>

  <main class="bridge" id="bridge"></main>

  <div class="status-box">
    <div class="status-msg" id="statusMsg">1. adımdan başla.</div>
    <button class="btn-restart" id="restartBtn" type="button">Yeniden Başlat</button>
  </div>

  <script>
    const TOTAL_STEPS = 8;
    const bridgeEl = document.getElementById("bridge");
    const stepDisplay = document.getElementById("stepDisplay");
    const totalDisplay = document.getElementById("totalDisplay");
    const attemptDisplay = document.getElementById("attemptDisplay");
    const bestDisplay = document.getElementById("bestDisplay");
    const statusMsg = document.getElementById("statusMsg");
    const restartBtn = document.getElementById("restartBtn");

    totalDisplay.textContent = TOTAL_STEPS;

    let safeSides = [];
    let currentStep = 0;
    let attempt = 1;
    let bestStep = Number(localStorage.getItem("camKopruBest") || 0);
    let gameOver = false;

    bestDisplay.textContent = bestStep;

    function generateBridge() {
      // Her sıra için 0 (Sol) veya 1 (Sağ) güvenli tarafı seçer
      safeSides = Array.from({ length: TOTAL_STEPS }, () =>
        Math.random() < 0.5 ? 0 : 1
      );
    }

    function updateHud() {
      stepDisplay.textContent = Math.min(currentStep + 1, TOTAL_STEPS);
      attemptDisplay.textContent = attempt;
      bestDisplay.textContent = bestStep;
    }

    function renderBridge() {
      bridgeEl.innerHTML = "";

      for (let rowIndex = 0; rowIndex < TOTAL_STEPS; rowIndex++) {
        const rowEl = document.createElement("div");
        rowEl.className = "row";

        const labelEl = document.createElement("span");
        labelEl.className = "row-label";
        labelEl.textContent = `${rowIndex + 1}.`;
        rowEl.appendChild(labelEl);

        ["Sol", "Sağ"].forEach((sideText, sideIndex) => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = "glass";
          btn.textContent = sideText;
          btn.dataset.row = rowIndex;
          btn.dataset.side = sideIndex;

          // Sadece aktif sıradaki camlara tıklanabilir
          btn.disabled = gameOver || rowIndex !== currentStep;

          btn.addEventListener("click", () => handlePick(rowIndex, sideIndex, btn));
          rowEl.appendChild(btn);
        });

        bridgeEl.appendChild(rowEl);
      }
    }

    function unlockRow(rowIndex) {
      const buttons = bridgeEl.querySelectorAll(`.glass[data-row="${rowIndex}"]`);
      buttons.forEach((b) => {
        if (!b.classList.contains("broken")) {
          b.disabled = gameOver;
        }
      });
    }

    function lockRow(rowIndex) {
      const buttons = bridgeEl.querySelectorAll(`.glass[data-row="${rowIndex}"]`);
      buttons.forEach((b) => {
        b.disabled = true;
      });
    }

    function handlePick(rowIndex, sideIndex, btn) {
      if (gameOver || rowIndex !== currentStep) return;

      if (safeSides[rowIndex] === sideIndex) {
        btn.classList.add("safe");
        btn.disabled = true;
        lockRow(rowIndex);

        currentStep++;
        if (currentStep > bestStep) {
          bestStep = currentStep;
          localStorage.setItem("camKopruBest", String(bestStep));
        }
        updateHud();

        if (currentStep >= TOTAL_STEPS) {
          gameOver = true;
          statusMsg.textContent = "Tebrikler! Köprüyü sağ salim geçtin.";
        } else {
          unlockRow(currentStep);
          statusMsg.textContent = `${currentStep + 1}. adıma geçtin. Devam et!`;
        }
      } else {
        // Kırılgan cam seçildi: oyun sıfırlanır ve yeni köprü üretilir
        btn.classList.add("broken");
        gameOver = true;
        statusMsg.textContent = `${rowIndex + 1}. adımda cam kırıldı! Yeni deneme başlıyor...`;

        setTimeout(() => {
          attempt++;
          startNewRun(true);
        }, 900);
      }
    }

    function startNewRun(keepAttempt = false) {
      if (!keepAttempt) {
        attempt = 1;
      }
      currentStep = 0;
      gameOver = false;
      generateBridge();
      updateHud();
      renderBridge();
      statusMsg.textContent = "1. adımdan başla.";
    }

    restartBtn.addEventListener("click", () => startNewRun(false));

    startNewRun(false);
  </script>
</body>
</html>
