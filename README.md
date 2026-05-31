# adr-hazard-placard
ADR Hazard Placard Generator for Fire Department
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>UN Hazard Placard Generator</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: #1e1e1e;
    color: white;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 30px;
}

h1 {
    margin-bottom: 20px;
}

.input-box {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

input {
    padding: 10px;
    font-size: 16px;
    width: 150px;
}

button {
    padding: 10px 15px;
    font-size: 16px;
    cursor: pointer;
}

.placard {
    width: 300px;
    height: 200px;
    background: #ff9900;
    border: 6px solid black;
    display: flex;
    flex-direction: column;
}

.top, .bottom {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 32px;
    font-weight: bold;
    color: black;
}

.bottom {
    border-top: 6px solid black;
}

.info {
    margin-top: 20px;
    width: 300px;
    background: #2c2c2c;
    padding: 10px;
    border-radius: 8px;
}
</style>
</head>

<body>

<h1>UN Hazard Placard Generator</h1>

<div class="input-box">
    <input id="hazard" placeholder="Kemler (e.g. 33)" />
    <input id="un" placeholder="UN Number (e.g. 1203)" />
</div>

<button onclick="generate()">Generate</button>
<button onclick="clearAll()">Clear</button>

<div class="placard">
    <div class="top" id="top">--</div>
    <div class="bottom" id="bottom">----</div>
</div>

<div class="info" id="info">
    Enter a UN number to see details.
</div>

<script>
// =========================
// UN DATABASE (expandable)
// =========================
// In real use: replace this with full JSON file or API
const unDatabase = {
    "1203": {
        name: "Gasoline",
        class: "3",
        hazards: ["Highly flammable liquid", "Vapor explosion risk"]
    },
    "3282": {
        name: "Toxic liquid, organic, n.o.s.",
        class: "6.1",
        hazards: ["Toxic if swallowed", "Toxic in contact with skin"]
    },
    "1170": {
        name: "Ethanol",
        class: "3",
        hazards: ["Highly flammable liquid"]
    }
};

// =========================
// CORE FUNCTIONS
// =========================

function generate() {
    const hazard = document.getElementById("hazard").value;
    const un = document.getElementById("un").value;

    // update placard
    document.getElementById("top").innerText = hazard || "--";
    document.getElementById("bottom").innerText = un || "----";

    // lookup UN data
    const data = unDatabase[un];

    if (data) {
        document.getElementById("info").innerHTML = `
            <b>${data.name}</b><br>
            Class: ${data.class}<br><br>
            Hazards:<br>
            ${data.hazards.map(h => "• " + h).join("<br>")}
        `;
    } else {
        document.getElementById("info").innerHTML =
            "No matching UN entry found in database.";
    }
}

function clearAll() {
    document.getElementById("hazard").value = "";
    document.getElementById("un").value = "";
    document.getElementById("top").innerText = "--";
    document.getElementById("bottom").innerText = "----";
    document.getElementById("info").innerText = "Enter a UN number to see details.";
}
</script>

</body>
</html>
