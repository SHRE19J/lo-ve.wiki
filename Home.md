<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Valentine's Card</title>
    <style>
        body {
            text-align: center;
            background-color: #ffccdc;
            font-family: 'Arial', sans-serif;
        }
        .card {
            margin: 50px auto;
            padding: 20px;
            background: white;
            border-radius: 15px;
            box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.2);
            width: 60%;
            position: relative;
        }
        h1 {
            color: #ff4081;
        }
        p {
            font-size: 18px;
            color: #555;
        }
        .gif {
            width: 80%;
            border-radius: 10px;
        }
        .heart {
            position: absolute;
            color: red;
            font-size: 20px;
            animation: float 5s infinite;
        }
        @keyframes float {
            0% { transform: translateY(0); opacity: 1; }
            50% { transform: translateY(-100px); opacity: 0.5; }
            100% { transform: translateY(-200px); opacity: 0; }
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>Happy Valentine's Day, Jaabi! ❤️</h1>
        <p>ഇരുണ്ട് മൂടിക്കട്ടിയ കാര്‍മേഘത്തിന്റെ നെഞ്ചിലേയ്ക്ക് വെളിച്ചത്തിന്റെ മിന്നലായ് പതിക്കുന്ന പ്രതിഭാസത്തെ പ്രണയമാക്കിയാല്‍ ഭൂമിയിലെ ഞാനാകുന്ന കാര്‍മേഘത്തിലേയ്ക്ക് എത്തിനോക്കിയ പ്രകാശമാണ് നീ. 💖</p>
        <img class="gif" src="https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif" alt="Love GIF">
    </div>
    <script>
        function createHeart() {
            const heart = document.createElement("div");
            heart.classList.add("heart");
            heart.innerHTML = "❤️";
            heart.style.left = Math.random() * 100 + "vw";
            heart.style.animationDuration = Math.random() * 2 + 3 + "s";
            document.body.appendChild(heart);
            setTimeout(() => heart.remove(), 5000);
        }
        setInterval(createHeart, 500);
    </script>
</body>
</html>

