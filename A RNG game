<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Relic Rollers</title>

<style>
  body {
    font-family: Arial, sans-serif;
    background: #121212;
    color: #ffffff;
    text-align: center;
    padding: 20px;
  }

  h1 {
    color: #ffd700;
  }

  button {
    padding: 12px 20px;
    margin: 10px;
    font-size: 16px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
  }

  button:focus {
    outline: 3px solid #00ffff;
  }

  .roll { background: #4CAF50; color: white; }
  .roll5 { background: #2196F3; color: white; }

  .stats, .log {
    margin-top: 20px;
    padding: 15px;
    background: #1e1e1e;
    border-radius: 10px;
  }

  .rarity {
    font-weight: bold;
  }
</style>
</head>

<body>

<h1>🎰 Relic Rollers</h1>

<div class="stats" aria-live="polite">
  <p>Score: <span id="score">0</span></p>
  <p>Luck: <span id="luck">1.0</span></p>
  <p>Combo: <span id="combo">0</span></p>
</div>

<button class="roll" onclick="roll()">Roll Once</button>
<button class="roll5" onclick="rollMultiple()">Roll 5x</button>

<div class="log" aria-live="assertive" id="log">
  Ready to roll!
</div>

<script>
let score = 0;
let luck = 1.0;
let combo = 0;

const rarities = [
  { name: "Common", chance: 50, mult: 1, color: "#ccc" },
  { name: "Uncommon", chance: 25, mult: 2, color: "#4caf50" },
  { name: "Rare", chance: 15, mult: 4, color: "#2196f3" },
  { name: "Epic", chance: 7, mult: 8, color: "#9c27b0" },
  { name: "Legendary", chance: 2.5, mult: 20, color: "#ffd700" },
  { name: "Mythic", chance: 0.5, mult: 100, color: "#ff0000" }
];

function getRarity() {
  let roll = Math.random() * 100;

  // Apply luck boost
  roll /= luck;

  let cumulative = 0;
  for (let r of rarities) {
    cumulative += r.chance;
    if (roll <= cumulative) return r;
  }
  return rarities[0];
}

function getEffect() {
  let roll = Math.random() * 100;
  if (roll < 1) return "jackpot";
  if (roll < 4) return "chain";
  if (roll < 9) return "luck";
  if (roll < 19) return "double";
  return null;
}

function applyComboBonus(value) {
  if (combo >= 5) return value * 1.25;
  if (combo >= 3) return value * 1.10;
  return value;
}

function roll() {
  let rarity = getRarity();
  let base = Math.floor(Math.random() * 10) + 1;
  let value = base * rarity.mult;

  let effect = getEffect();

  if (rarity.name === "Common") {
    combo = 0;
  } else if (["Rare", "Epic", "Legendary", "Mythic"].includes(rarity.name)) {
    combo++;
  }

  value = applyComboBonus(value);

  let message = `${rarity.name} roll (${base}) → ${Math.floor(value)} points`;

  if (effect === "double") {
    value *= 2;
    message += " 💥 DOUBLE!";
  }

  if (effect === "jackpot") {
    value *= 10;
    message += " 🎰 JACKPOT!";
  }

  if (effect === "luck") {
    luck += 0.2;
    message += " 🍀 Luck boosted!";
  }

  if (effect === "chain") {
    message += " 🔁 Chain roll!";
    setTimeout(roll, 500);
  }

  score += Math.floor(value);

  updateUI(message, rarity.color);
}

function rollMultiple() {
  for (let i = 0; i < 5; i++) {
    setTimeout(roll, i * 300);
  }
}

function updateUI(message, color) {
  document.getElementById("score").textContent = score;
  document.getElementById("luck").textContent = luck.toFixed(1);
  document.getElementById("combo").textContent = combo;

  let log = document.getElementById("log");
  log.innerHTML = `<span style="color:${color}">${message}</span>`;
}
</script>

</body>
</html>
