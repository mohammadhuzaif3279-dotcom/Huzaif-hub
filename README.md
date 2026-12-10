# Huzaif-hub
Provide important notes for class 9th

<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Huzaif Study Hub - Class 9 Notes</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
body {
  font-family: Arial, sans-serif;
  background: #f3f5fb;
  color: #17213b;
}
header {
  background: linear-gradient(120deg,#102b63,#3478e8);
  color: white;
  text-align: center;
  padding: 30px 15px;
}
header h1 { font-size: 30px; }
header p { margin-top: 10px; }

nav {
  background: #102b63;
  text-align: center;
  padding: 13px;
}
nav a {
  color: white;
  text-decoration: none;
  margin: 10px;
  font-weight: bold;
}
.container {
  max-width: 950px;
  margin: auto;
  padding: 20px;
}
.welcome {
  background: white;
  padding: 22px;
  border-radius: 14px;
  margin: 15px 0;
  text-align: center;
}
h2 { margin: 22px 0 15px; }
.subjects {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 15px;
}
.card {
  background: white;
  padding: 20px;
  border-radius: 13px;
  box-shadow: 0 3px 12px #00000010;
}
.card h3 { margin-bottom: 10px; }
.note {
  border-top: 1px solid #ddd;
  padding-top: 12px;
  margin-top: 12px;
}
.tag {
  font-size: 12px;
  font-weight: bold;
  color: #087b47;
}
.premium { color: #b77900; }
button {
  background: #2468d9;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 7px;
  margin-top: 10px;
  cursor: pointer;
}
button:hover { background: #164da9; }
footer {
  background: #102b63;
  color: white;
  text-align: center;
  padding: 22px;
  margin-top: 30px;
}
</style>
</head>

<body>

<header>
  <h1>HUZAIF STUDY HUB</h1>
  <p>Class 9 Notes | Study Smart, Score Better!</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#subjects">Subjects</a>
  <a href="#premium">Premium</a>
</nav>

<div class="container">

<section class="welcome" id="home">
  <h2>Welcome Students! 📚</h2>
  <p>Class 9 ke best notes ek hi jagah.</p>
  <p>Free aur Premium dono tarah ke study materials.</p>
</section>

<h2 id="subjects">📖 Class 9 Subjects</h2>

<div class="subjects">

<div class="card">
  <h3>📘 English</h3>
  <div class="note">
    <p>Chapter 1 Revision Notes</p>
    <span class="tag">FREE</span><br>
    <button onclick="showNote('English Chapter 1: Add your English notes here.')">Read Notes</button>
  </div>
  <div class="note">
    <p>Chapter 2 Complete Notes</p>
    <span class="tag premium">PREMIUM 🔒</span><br>
    <button onclick="premium()">Get Premium</button>
  </div>
</div>

<div class="card">
  <h3>📕 Hindi</h3>
  <div class="note">
    <p>Hindi Chapter 1</p>
    <span class="tag">FREE</span><br>
    <button onclick="showNote('Hindi Chapter 1: Add your Hindi notes here.')">Read Notes</button>
  </div>
  <div class="note">
    <p>Hindi Complete Revision</p>
    <span class="tag premium">PREMIUM 🔒</span><br>
    <button onclick="premium()">Get Premium</button>
  </div>
</div>

<div class="card">
  <h3>📐 Mathematics</h3>
  <div class="note">
    <p>Number Systems</p>
    <span class="tag">FREE</span><br>
    <button onclick="showNote('Mathematics: Number Systems. Add your notes here.')">Read Notes</button>
  </div>
  <div class="note">
    <p>Complete Solutions</p>
    <span class="tag premium">PREMIUM 🔒</span><br>
    <button onclick="premium()">Get Premium</button>
  </div>
</div>

<div class="card">
  <h3>🔬 Science</h3>
  <div class="note">
    <p>Matter in Our Surroundings</p>
    <span class="tag">FREE</span><br>
    <button onclick="showNote('Science: Matter in Our Surroundings. Add your notes here.')">Read Notes</button>
  </div>
  <div class="note">
    <p>Full Chapter Question Bank</p>
    <span class="tag premium">PREMIUM 🔒</span><br>
    <button onclick="premium()">Get Premium</button>
  </div>
</div>

<div class="card">
  <h3>🌍 Social Science</h3>
  <div class="note">
    <p>Geography Revision</p>
    <span class="tag">FREE</span><br>
    <button onclick="showNote('SST Geography: Add your notes here.')">Read Notes</button>
  </div>
  <div class="note">
    <p>Complete SST Notes</p>
    <span class="tag premium">PREMIUM 🔒</span><br>
    <button onclick="premium()">Get Premium</button>
  </div>
</div>

<div class="card">
  <h3>🖥️ Information Technology</h3>
  <div class="note">
    <p>IT Basic Notes</p>
    <span class="tag">FREE</span><br>
    <button onclick="showNote('IT Basic Notes: Add your notes here.')">Read Notes</button>
  </div>
  <div class="note">
    <p>IT Complete Question Bank</p>
    <span class="tag premium">PREMIUM 🔒</span><br>
    <button onclick="premium()">Get Premium</button>
  </div>
</div>

<div class="card">
  <h3>🕉️ Sanskrit</h3>
  <div class="note">
    <p>Sanskrit Grammar</p>
    <span class="tag">FREE</span><br>
    <button onclick="showNote('Sanskrit Grammar: Add your notes here.')">Read Notes</button>
  </div>
  <div class="note">
    <p>Complete Sanskrit Notes</p>
    <span class="tag premium">PREMIUM 🔒</span><br>
    <button onclick="premium()">Get Premium</button>
  </div>
</div>

</div>

<section class="welcome" id="premium">
  <h2>⭐ Premium Notes</h2>
  <p>Get detailed notes, important questions and revision material.</p>
  <p>Premium access will be available after payment verification.</p>
  <button onclick="premium()">Contact for Premium Access</button>
</section>

</div>

<footer>
  <p>© 2026 Huzaif Study Hub</p>
  <p>Made for Class 9 Students ❤️</p>
</footer>

<script>
function showNote(message) {
  alert(message);
}

function premium() {
  alert("Premium notes are locked. Please contact the website owner with your parent or guardian's help.");
}
</script>

</body>
</html>
