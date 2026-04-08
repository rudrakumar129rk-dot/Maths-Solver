<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Interactive Math Studio - Rudra Kumar</title>
    
    <script src="https://unpkg.com/mathjs@11.8.0/lib/browser/math.js"></script>
    <script defer src="https://unpkg.com/mathlive"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        :root {
            --primary: #007AFF;
            --accent: #34C759;
            --bg: #F2F2F7;
            --card: #FFFFFF;
        }

        body {
            font-family: -apple-system, system-ui, sans-serif;
            background-color: var(--bg);
            margin: 0; padding: 15px;
            display: flex; flex-direction: column; align-items: center;
        }

        .app-container {
            width: 100%; max-width: 480px;
            background: var(--card);
            border-radius: 24px;
            padding: 24px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            box-sizing: border-box;
            position: relative; /* Needed for positioning the credit */
        }

        /* --- New Style for the Creator Credit --- */
        .creator-credit {
            font-size: 0.75rem;
            color: #8E8E93;
            text-align: center;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            margin-bottom: 5px;
            margin-top: -5px; /* Pulls it closer to the top edge of the card */
            font-weight: 500;
        }

        h1 { 
            font-size: 1.4rem; 
            text-align: center; 
            margin-top: 0; 
            margin-bottom: 20px; 
            color: #1C1C1E; 
        }

        math-field {
            width: 100%; font-size: 1.4rem; padding: 12px;
            border-radius: 16px; border: 2px solid #E5E5EA;
            background: #fff; margin-bottom: 15px;
            transition: border-color 0.3s;
        }

        math-field:focus-within { border-color: var(--primary); }

        .btn-row { display: flex; gap: 10px; margin-bottom: 20px; }

        button {
            flex: 1; height: 50px; border-radius: 14px; border: none;
            font-weight: 600; font-size: 1rem; cursor: pointer;
            transition: transform 0.1s, opacity 0.2s;
        }

        .solve-btn { background: var(--primary); color: white; }
        .clear-btn { background: #E5E5EA; color: #3A3A3C; }
        button:active { transform: scale(0.96); opacity: 0.9; }

        #result-display {
            background: #F8F9FA; border-radius: 16px; padding: 15px;
            text-align: center; margin-bottom: 20px;
        }

        #output-val { font-size: 1.8rem; font-weight: bold; color: var(--primary); }

        canvas { width: 100% !important; border-radius: 12px; margin-top: 10px; display: none; }

        .history-section { border-top: 1px solid #EEE; margin-top: 10px; padding-top: 15px; }
        .history-item { 
            font-size: 0.85rem; color: #666; display: flex; 
            justify-content: space-between; margin-bottom: 8px;
        }
    </style>
</head>
<body>

<div class="app-container">
    <div class="creator-credit">Made by Rudra Kumar</div>
    
    <h1>Math Studio</h1>
    
    <math-field id="math-input" virtual-keyboard-mode="onfocus">x^2 - 4</math-field>

    <div class="btn-row">
        <button class="clear-btn" onclick="clearAll()">Clear</button>
        <button class="solve-btn" onclick="processMath()">Solve & Graph</button>
    </div>

    <div id="result-display">
        <div style="font-size: 0.7rem; color: #888; text-transform: uppercase;">Result</div>
        <div id="output-val">0</div>
        <canvas id="mathChart"></canvas>
    </div>

    <div class="history-section">
        <div style="font-weight: bold; font-size: 0.9rem; margin-bottom: 10px;">Recent Calculations</div>
        <div id="history-list"></div>
    </div>
</div>

<script>
    let myChart = null;

    function processMath() {
        const mf = document.getElementById('math-input');
        const output = document.getElementById('output-val');
        const expr = mf.getValue('ascii-math');

        // Haptic Feedback (for supported mobile browsers)
        if (window.navigator.vibrate) window.navigator.vibrate(10);

        try {
            const result = math.evaluate(expr);
            const formattedResult = math.format(result, { precision: 4 });
            output.innerText = formattedResult;
            
            addToHistory(expr, formattedResult);

            // Graphing Check
            if (expr.includes('x')) {
                renderGraph(expr);
            } else {
                if (document.getElementById('mathChart')) {
                    document.getElementById('mathChart').style.display = 'none';
                }
            }
        } catch (err) {
            output.innerText = "Error";
            console.error(err);
        }
    }

    function renderGraph(equation) {
        const ctx = document.getElementById('mathChart');
        ctx.style.display = 'block';

        // Set up the x range and map it to y values
        const xValues = math.range(-10, 10, 0.5).toArray();
        const yValues = xValues.map(x => {
            try { return math.evaluate(equation, { x }); } 
            catch { return null; }
        });

        // Destroy previous chart instance before creating a new one
        if (myChart) myChart.destroy();

        myChart = new Chart(ctx, {
            type: 'line',
            data: {
                labels: xValues,
                datasets: [{
                    label: 'f(x)',
                    data: yValues,
                    borderColor: '#007AFF',
                    tension: 0.4,
                    fill: false,
                    pointRadius: 0
                }]
            },
            options: {
                responsive: true,
                scales: { 
                    x: { display: false }, 
                    y: { grid: { color: '#E5E5EA' } } 
                },
                plugins: { legend: { display: false } }
            }
        });
    }

    function addToHistory(q, a) {
        const list = document.getElementById('history-list');
        const item = document.createElement('div');
        item.className = 'history-item';
        item.innerHTML = `<span>${q}</span><strong>${a}</strong>`;
        list.prepend(item);
        if (list.children.length > 3) list.lastChild.remove();
    }

    function clearAll() {
        document.getElementById('math-input').value = "";
        document.getElementById('output-val').innerText = "0";
        if (myChart) {
            myChart.destroy();
            document.getElementById('mathChart').style.display = 'none';
        }
    }
</script>

</body>
</html>
