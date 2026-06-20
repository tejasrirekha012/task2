/* =========================
   CSS VARIABLES (LIGHT MODE)
========================= */

:root{
  --bg:#f5f7fb;
  --surface:#ffffff;
  --primary:#2563eb;
  --secondary:#0f172a;
  --text:#334155;
  --border:#dbe4ee;
  --shadow:0 8px 25px rgba(0,0,0,0.08);

  --heading-size:2.5rem;
  --subheading-size:1.5rem;

  --radius:12px;

  --transition:0.3s ease;
}

/* =========================
   DARK MODE
========================= */

body.dark-mode{
  --bg:#0f172a;
  --surface:#1e293b;
  --primary:#3b82f6;
  --secondary:#ffffff;
  --text:#dbe4ee;
  --border:#334155;
}

/* =========================
   GLOBAL RESET
========================= */

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html{
  scroll-behavior:smooth;
}

body{
  font-family:Segoe UI,sans-serif;
  background:var(--bg);
  color:var(--text);
  line-height:1.7;
  transition:var(--transition);
}

/* =========================
   GRID LAYOUT
========================= */

.wrapper{
  min-height:100vh;

  display:grid;

  grid-template-columns:250px 1fr;

  grid-template-areas:
  "sidebar main";
}

.sidebar{
  grid-area:sidebar;
}

.main{
  grid-area:main;
}

/* =========================
   SIDEBAR
========================= */

.sidebar{

  background:var(--surface);

  padding:30px;

  position:sticky;

  top:0;

  height:100vh;

  border-right:1px solid var(--border);

  box-shadow:var(--shadow);
}

.logo{
  font-size:2rem;

  font-weight:700;

  color:var(--primary);

  margin-bottom:40px;
}

nav ul{
  list-style:none;
}

nav li{
  margin-bottom:20px;
}

nav a{

  text-decoration:none;

  color:var(--text);

  font-weight:600;

  transition:var(--transition);
}

nav a:hover{

  color:var(--primary);

  padding-left:8px;
}

/* =========================
   MAIN CONTENT
========================= */

.main{
  padding:50px;
}

/* =========================
   HERO SECTION
========================= */

.hero{

  min-height:80vh;

  display:flex;

  flex-direction:column;

  justify-content:center;

  align-items:center;

  text-align:center;
}

.hero h1{

  font-size:var(--heading-size);

  color:var(--secondary);

  margin-bottom:15px;
}

.hero p{

  max-width:700px;

  font-size:1.1rem;
}

.hero button{

  margin-top:30px;

  padding:14px 28px;

  border:none;

  cursor:pointer;

  border-radius:var(--radius);

  background:var(--primary);

  color:#fff;

  font-size:1rem;

  transition:var(--transition);
}

.hero button:hover{

  transform:translateY(-4px);

  box-shadow:var(--shadow);
}

/* =========================
   CARD LAYOUT
========================= */

.card-grid{

  display:grid;

  gap:25px;

  grid-template-columns:
  repeat(auto-fit,minmax(300px,1fr));

  margin-top:30px;
}

.card{

  background:var(--surface);

  padding:25px;

  border-radius:var(--radius);

  border:1px solid var(--border);

  box-shadow:var(--shadow);

  transition:var(--transition);
}

.card:hover{

  transform:translateY(-6px);
}

.card h3{

  color:var(--secondary);

  margin-bottom:15px;
}

/* =========================
   PROJECTS
========================= */

.project-grid{

  display:grid;

  gap:25px;

  grid-template-columns:
  repeat(auto-fit,minmax(350px,1fr));
}

.project{

  background:var(--surface);

  border-radius:var(--radius);

  overflow:hidden;

  box-shadow:var(--shadow);
}

.project img{

  width:100%;

  display:block;
}

.project-content{

  padding:20px;
}

/* =========================
   FLEXBOX
========================= */

.flex{

  display:flex;

  gap:20px;

  flex-wrap:wrap;

  align-items:center;

  justify-content:space-between;
}

/* =========================
   CONTACT FORM
========================= */

form{

  display:flex;

  flex-direction:column;

  gap:18px;

  max-width:700px;

  margin:auto;
}

input,
textarea{

  padding:14px;

  border:1px solid var(--border);

  border-radius:10px;

  background:var(--surface);

  color:var(--text);

  outline:none;
}

input:focus,
textarea:focus{

  border:2px solid var(--primary);
}

textarea{

  resize:none;

  height:180px;
}

button{

  padding:14px;

  border:none;

  cursor:pointer;

  border-radius:10px;

  background:var(--primary);

  color:#fff;

  font-size:1rem;
}

/* =========================
   FOOTER
========================= */

footer{

  margin-top:80px;

  text-align:center;

  padding:30px;

  border-top:1px solid var(--border);
}

/* =========================
   TABLET
========================= */

@media screen and (max-width:992px){

.wrapper{

grid-template-columns:1fr;

grid-template-areas:

"sidebar"

"main";
}

.sidebar{

height:auto;

position:relative;
}

.main{

padding:35px;
}

.hero h1{

font-size:2rem;
}

}

/* =========================
   MOBILE
========================= */

@media screen and (max-width:768px){

.main{

padding:25px;
}

.hero{

min-height:60vh;
}

.hero h1{

font-size:1.8rem;
}

.hero p{

font-size:1rem;
}

.project-grid,

.card-grid{

grid-template-columns:1fr;
}

.flex{

flex-direction:column;

align-items:flex-start;
}

}

/* =========================
   SMALL DEVICES
========================= */

@media screen and (max-width:480px){

.logo{

font-size:1.5rem;
}

.hero h1{

font-size:1.5rem;
}

button{

width:100%;
}

}
<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>About</title>

<link rel="stylesheet" href="style.css">

</head>

<body>

<div class="wrapper">

<aside class="sidebar">

<h2 class="logo">My Portfolio</h2>

<nav>

<ul>

<li><a href="index.html">Home</a></li>

<li><a href="about.html">About</a></li>

<li><a href="projects.html">Projects</a></li>

<li><a href="contact.html">Contact</a></li>

</ul>

</nav>

</aside>

<main class="main">

<h1>About Me</h1>

<div class="card-grid">

<div class="card">

<h3>Education</h3>

<p>B.Tech Student</p>

</div>

<div class="card">

<h3>Skills</h3>

<p>HTML, CSS, JavaScript</p>

</div>

<div class="card">

<h3>Experience</h3>

<p>Frontend Development</p>

</div>

</div>

</main>

</div>

</body>

</html>
<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Contact</title>

<link rel="stylesheet" href="style.css">

</head>

<body>

<div class="wrapper">

<aside class="sidebar">

<h2 class="logo">My Portfolio</h2>

<nav>

<ul>

<li><a href="index.html">Home</a></li>

<li><a href="about.html">About</a></li>

<li><a href="projects.html">Projects</a></li>

<li><a href="contact.html">Contact</a></li>

</ul>

</nav>

</aside>

<main class="main">

<h1>Contact Me</h1>

<form>

<input type="text" placeholder="Full Name" required>

<input type="email" placeholder="Email Address" required>

<textarea placeholder="Your Message"></textarea>

<button type="submit">

Send Message

</button>

</form>

</main>

</div>

</body>

</html>
<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="description" content="Personal Portfolio">

<title>Portfolio | Home</title>

<link rel="stylesheet" href="style.css">

</head>

<body>

<div class="wrapper">

<aside class="sidebar">

<h2 class="logo">My Portfolio</h2>

<nav>

<ul>

<li><a href="index.html">Home</a></li>

<li><a href="about.html">About</a></li>

<li><a href="projects.html">Projects</a></li>

<li><a href="contact.html">Contact</a></li>

</ul>

</nav>

</aside>

<main class="main">

<section class="hero">

<h1>Hello, I'm Tejasri</h1>

<p>Web Developer | UI Designer | Student</p>

<button>Download Resume</button>

</section>

</main>

</div>

</body>

</html>
<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Projects</title>

<link rel="stylesheet" href="style.css">

</head>

<body>

<div class="wrapper">

<aside class="sidebar">

<h2 class="logo">My Portfolio</h2>

<nav>

<ul>

<li><a href="index.html">Home</a></li>

<li><a href="about.html">About</a></li>

<li><a href="projects.html">Projects</a></li>

<li><a href="contact.html">Contact</a></li>

</ul>

</nav>

</aside>

<main class="main">

<h1>Projects</h1>

<div class="project-grid">

<div class="project">

<div class="project-content">

<h3>Portfolio Website</h3>

<p>Responsive portfolio using HTML and CSS.</p>

</div>

</div>

<div class="project">

<div class="project-content">

<h3>Landing Page</h3>

<p>Modern landing page using Flexbox.</p>

</div>

</div>

<div class="project">

<div class="project-content">

<h3>Dashboard UI</h3>

<p>Responsive admin dashboard using CSS Grid.</p>

</div>

</div>

</div>

</main>

</div>

</body>

</html>
