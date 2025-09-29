<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>I'm Sorry, Gunnu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <nav>
    <a href="index.html">Home</a>
    <a href="memories.html">Memories</a>
    <a href="promise.html">Promise</a>
    <a href="contact.html">Contact</a>
  </nav>

  <header>
    <h1>I'm Sorry, Gunnu</h1>
    <p class="subtitle">A letter from Ansh’s heart to yours</p>
  </header>

  <section>
    <h2>💌 My Heartfelt Apology</h2>
    <p>Gunnu, I know I made a mistake, and I feel it deeply. Every moment without your smile feels incomplete. I never meant to hurt you, and I’m truly sorry.</p>
    <p>You are my peace, my strength, and my joy. I miss your laughter, your warmth, and the way you make everything feel right. Please forgive me.</p>
  </section>

  <div class="heart-container"></div>
  <script src="hearts.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Our Memories</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <nav>
    <a href="index.html">Home</a>
    <a href="memories.html">Memories</a>
    <a href="promise.html">Promise</a>
    <a href="contact.html">Contact</a>
  </nav>

  <header>
    <h1>Our Sweet Memories</h1>
    <p class="subtitle">Moments that still make me smile</p>
  </header>

  <section>
    <p>तुम्हारी हँसी, तुम्हारा साथ, सब कुछ बहुत याद आता है।</p>
    <p>Every photo, every laugh, every hug—we built something beautiful. I cherish it all, Gunnu.</p>
  </section>

  <div class="heart-container"></div>
  <script src="hearts.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Promise</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <nav>
    <a href="index.html">Home</a>
    <a href="memories.html">Memories</a>
    <a href="promise.html">Promise</a>
    <a href="contact.html">Contact</a>
  </nav>

  <header>
    <h1>My Promise to You</h1>
    <p class="subtitle">From Ansh, with love</p>
  </header>

  <section>
    <ul>
      <li>To listen with love</li>
      <li>To speak with kindness</li>
      <li>To never take you for granted again</li>
      <li>To cherish every moment with you</li>
    </ul>
  </section>

  <div class="heart-container"></div>
  <script src="hearts.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Talk to Me</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <nav>
    <a href="index.html">Home</a>
    <a href="memories.html">Memories</a>
    <a href="promise.html">Promise</a>
    <a href="contact.html">Contact</a>
  </nav>

  <header>
    <h1>Can We Start Again?</h1>
    <p class="subtitle">I’m here, Gunnu—with open arms</p>
  </header>

  <section>
    <p>If you're ready, I'm here. Let’s rebuild what we have, stronger than ever.</p>
    <a href="tel:+91XXXXXXXXXX" class="button">Call Me</a>
  </section>

  <div class="heart-container"></div>
  <script src="hearts.js"></script>
</body>
</html>
body {
  font-family: 'Georgia', serif;
  background: linear-gradient(to bottom right, #fff0f5, #ffe6e6);
  color: #4b2e2e;
  margin: 0;
  padding: 0;
  animation: fadeIn 1.5s ease-in;
}
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
nav {
  text-align: center;
  padding: 20px;
  background: #ffd6e0;
}
nav a {
  margin: 0 15px;
  text-decoration: none;
  color: #800040;
  font-weight: bold;
}
header {
  text-align: center;
  padding: 50px 20px;
}
h1 {
  font-size: 2.5em;
  color: #b30059;
}
.subtitle {
  font-size: 1.2em;
  color: #6e3b3b;
}
section {
  max-width: 800px;
  margin: auto;
  padding: 30px;
  background: #ffffffd9;
  border-radius: 15px;
  margin-bottom: 30px;
  box-shadow: 0 0 10px #d48fbf;
}
ul {
  list-style: none;
  padding-left: 0;
}
ul li::before {
  content: "💖 ";
}
.button {
  display: block;
  width: fit-content;
  margin: 30px auto;
  padding: 12px 24px;
  background-color: #b30059;
  color: white;
  text-decoration: none;
  border-radius: 8px;
  font-weight: bold;
}
function createHeart() {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.style.left = Math.random() * 100 + "vw";
  document.querySelector(".heart-container").appendChild(heart);
  setTimeout(() => heart.remove(), 3000);
}
setInterval(createHeart, 500);
/* Add to style.css or embed in each page */
.heart-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
}
.heart {
  position: absolute;
  width: 20px;
  height: 20px;
  background: red;
  transform: rotate(45deg);
  animation: float 3s linear;
}
.heart::before,
.heart::after {
  content: "";
  position: absolute;
  width: 20px;
  height: 20px;
  background: red;
  border-radius: 50%;
}
.heart::before {
  top: -10px;
  left: 0;
}
.heart::after {
  left: -10px;
  top: 0;
}
@keyframes float {
  to {
    transform: translateY(-100vh) rotate(45deg);
    opacity: 0;
  }
}
