<!DOCTYPE html>
<html>
<head>
    <title>Question</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
            color: white;
            overflow: hidden;
        }

        h1 {
            font-size: 42px;
            margin-bottom: 60px;
        }

        .container {
            text-align: center;
        }

        button {
            padding: 14px 30px;
            font-size: 18px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            position: absolute;
        }

        #yes {
            background-color: #1e90ff;
            color: white;
            left: 45%;
            top: 60%;
            transform: scale(1);
            transition: 0.2s;
        }

        #yes:hover {
            background-color: #187bcd;
        }

        #no {
            background-color: #333;
            color: white;
            left: 55%;
            top: 60%;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Will you be my girlfriend?</h1>
    <button id="yes">Yes</button>
    <button id="no">No</button>
</div>

<script>
    const noBtn = document.getElementById("no");
    const yesBtn = document.getElementById("yes");

    let scale = 1;

    function moveNo() {
        const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
        const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
        noBtn.style.left = x + "px";
        noBtn.style.top = y + "px";

        scale += 0.2;
        yesBtn.style.transform = "scale(" + scale + ")";
    }

    document.addEventListener("mousemove", function(e) {
        const rect = noBtn.getBoundingClientRect();
        const dx = e.clientX - (rect.left + rect.width / 2);
        const dy = e.clientY - (rect.top + rect.height / 2);
        const distance = Math.sqrt(dx * dx + dy * dy);

        if (distance < 120) {
            moveNo();
        }
    });

    noBtn.addEventListener("click", function(e) {
        e.preventDefault();
        moveNo();
    });

    yesBtn.addEventListener("click", function() {
        document.body.innerHTML = `
            <div style="
                height:100vh;
                display:flex;
                justify-content:center;
                align-items:center;
                font-size:48px;">
                I was hoping you'd say yes.
            </div>
        `;
    });
</script>

</body>
</html>
