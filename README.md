<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Be My Valentine ❤️</title>
    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ff9a9e, #fad0c4);
            font-family: 'Segoe UI', sans-serif;
            text-align: center;
            color: #fff;
        }

        .card {
            background: rgba(255, 255, 255, 0.15);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            max-width: 400px;
        }

        h1 {
            font-size: 2.2rem;
            margin-bottom: 20px;
        }

        button {
            padding: 12px 30px;
            font-size: 1.1rem;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            margin: 10px;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .yes {
            background: #ff4d6d;
            color: white;
        }

        .no {
            background: #ffd6e0;
            color: #ff4d6d;
        }

        button:hover {
            transform: scale(1.08);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        .hidden {
            display: none;
        }

        img {
            margin-top: 20px;
            width: 100%;
            border-radius: 15px;
        }
    </style>
</head>
<body>

<div class="card" id="questionCard">
    <h1>Will you be my Valentine? 💘</h1>
    <button class="yes" onclick="sayYes()">Yes 💖</button>
    <button class="no" onclick="sayNo()">No 😢</button>
</div>

<div class="card hidden" id="yesCard">
    <h1>Knew you would say YES 😍</h1>
    <h2>I love you ❤️</h2>
    <img src="https://media.giphy.com/media/l0MYt5jPR6QX5pnqM/giphy.gif" alt="Romantic GIF">
</div>

<script>
    function sayYes() {
        document.getElementById("questionCard").classList.add("hidden");
        document.getElementById("yesCard").classList.remove("hidden");
    }

    function sayNo() {
        alert("No is not an option 😌❤️ Try again!");
    }
</script>

</body>
</html>
