# Ofthemasterfixed-6248
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="OFTHEMASTERFIXED - Get today's sure football predictions and odds. Trusted and verified daily tips for bettors.">
    <title>OFTHEMASTERFIXED - Sure Odds & Predictions</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #0b3d0b;
            color: #fff;
            margin: 0;
            padding: 0;
            text-align: center;
        }
        header {
            background: #054005;
            padding: 20px;
        }
        h1 {
            margin: 0;
            font-size: 2.5em;
        }
        main {
            padding: 20px;
        }
        footer {
            background: #054005;
            padding: 10px;
            position: fixed;
            width: 100%;
            bottom: 0;
            font-size: 0.9em;
        }
        a.whatsapp {
            color: #25d366;
            text-decoration: none;
            font-weight: bold;
        }
        a.whatsapp:hover {
            text-decoration: underline;
        }
        #predictions-list {
            list-style: none;
            padding: 0;
            margin: 20px auto;
            max-width: 600px;
        }
        #predictions-list li {
            background: #0f4f0f;
            margin: 8px 0;
            padding: 10px;
            border-radius: 8px;
            font-size: 1.1em;
            transition: all 0.2s ease-in-out;
        }
        #predictions-list li:hover {
            background: #166816;
            transform: scale(1.02);
        }
        .total-odds {
            font-weight: bold;
            color: #ffd700;
            font-size: 1.2em;
            margin-top: 15px;
        }
    </style>
</head>
<body>
    <header>
        <h1>OFTHEMASTERFIXED</h1>
        <p>Your source for sure odds & football predictions</p>
    </header>

    <main>
        <h2>Contact Us on WhatsApp</h2>
        <p>
            <a href="https://wa.me/254795658185" target="_blank" class="whatsapp" aria-label="Contact +254795658185 on WhatsApp">+254795658185</a> | 
            <a href="https://wa.me/254743322738" target="_blank" class="whatsapp" aria-label="Contact +254743322738 on WhatsApp">+254743322738</a>
        </p>

        <h2>Today's Top Predictions</h2>
        <ul id="predictions-list"></ul>
        <p id="total-odds" class="total-odds"></p>
    </main>

    <footer>
        © 2025 OFTHEMASTERFIXED — All Rights Reserved
    </footer>

    <script>
        const todayPredictions = [
            { match: "Sunderland Vs. Everton", prediction: "Everton to win", odds: "2.70" },
            { match: "Lazio Vs. Cagliari", prediction: "Lazio to win", odds: "1.65" },
            { match: "Ifk Varnamo Vs. Mjallby AIF", prediction: "Mjallby AIF to win", odds: "1.55" },
            { match: "FC Midtjylland Vs. AGF Aarhus", prediction: "FC Midtjylland to win", odds: "1.82" }
        ];

        const listElement = document.getElementById('predictions-list');
        const totalElement = document.getElementById('total-odds');

        if (listElement) {
            listElement.innerHTML = ''; 

            todayPredictions.forEach(item => {
                const listItem = document.createElement('li');
                listItem.textContent = `${item.match} — ${item.prediction} @ ${item.odds}`;
                listElement.appendChild(listItem);
            });

            // Calculate total combined odds
            const totalOdds = todayPredictions
                .reduce((acc, item) => acc * parseFloat(item.odds), 1)
                .toFixed(2);

            totalElement.textContent = `Total Combined Odds: ${totalOdds}`;
        } 
    </script>
</body>
</html>
