# Kavyajeet:<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Be My Girlfriend?</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
            color: #333;
            text-align: center;
            padding: 50px;
        }
        .container {
            max-width: 600px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        img {
            max-width: 100%;
            height: auto;
            border-radius: 10px;
        }
        button {
            padding: 10px 20px;
            margin: 10px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        .yes {
            background-color: #4CAF50;
            color: white;
        }
        .no {
            background-color: #f44336;
            color: white;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Hey Shalija</h1>
        <p>I've been wanting to tell you this for a while...</p>
        <img="https://via.placeholder.com/400x300?text=Your+Photo+Here" alt="A special photo of us or something meaningful">
        <p>Will you be my girlfriend.?</p>
        <button class="yes" onclick="alert('Yay! I knew you\'d say yes!')">Yes!</button>
        <button class="no" onclick="alert('Oh no! But I\'ll keep trying ;)')">No</button>
        <p>Love, Kavyajeet</p>
    </div>
</body>
</html><script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
<script>
    function celebrate() {
        confetti();
        alert('Yay! I knew you\'d say yes!');
    }
    document.querySelector('.yes').onclick = celebrate;
</script>
