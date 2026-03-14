# gemeinsam-die-zukunft-gestallten
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Meine Partei</title>

<style>

body{
font-family:Arial;
margin:0;
background:#f5f7fb;
}

header{
display:flex;
align-items:center;
padding:20px;
background:white;
}

.logo{
height:70px;
margin-right:15px;
}

.title{
font-size:32px;
color:#1e3f8f;
}

nav{
background:#234c8c;
padding:15px;
text-align:center;
}

nav a{
color:white;
margin:15px;
text-decoration:none;
font-weight:bold;
}

nav a:hover{
color:#ffdddd;
}

.hero{
display:flex;
align-items:center;
justify-content:space-between;
padding:80px;
background:#eef2f7;
flex-wrap:wrap;
}

.hero-text{
max-width:500px;
}

.hero h2{
font-size:40px;
color:#234c8c;
}

.button{
background:#c62828;
color:white;
padding:15px 30px;
border-radius:8px;
text-decoration:none;
display:inline-block;
margin-top:20px;
}

.hero img{
width:320px;
}

section{
padding:60px;
max-width:1000px;
margin:auto;
}

h2{
color:#234c8c;
}

.news{
background:white;
padding:20px;
margin:20px 0;
border-radius:8px;
}

form{
background:white;
padding:20px;
border-radius:8px;
}

input, textarea{
width:100%;
padding:10px;
margin:10px 0;
}

button{
background:#234c8c;
color:white;
padding:12px 20px;
border:none;
cursor:pointer;
}

footer{
background:#111;
color:white;
text-align:center;
padding:20px;
margin-top:40px;
}

.lang{
position:absolute;
top:20px;
right:20px;
}

.lang button{
padding:6px 10px;
margin-left:5px;
cursor:pointer;
}

</style>

<script>

function setLang(lang){

if(lang=="en"){
document.getElementById("welcome").innerText="Welcome to our new political party";
document.getElementById("about").innerText="About me";
document.getElementById("program").innerText="Our Program";
}

if(lang=="de"){
document.getElementById("welcome").innerText="Willkommen bei unserer neuen Partei";
document.getElementById("about").innerText="Über mich";
document.getElementById("program").innerText="Unser Programm";
}

}

</script>

</head>

<body>

<div class="lang">
<button onclick="setLang('de')">DE</button>
<button onclick="setLang('en')">EN</button>
</div>

<header>

<img src="logo.png" class="logo">

<h1 class="title">MEINE PARTEI</h1>

</header>

<nav>

<a href="#">Start</a>
<a href="#about">Über mich</a>
<a href="#program">Programm</a>
<a href="#news">News</a>
<a href="#join">Mitglied</a>
<a href="#contact">Kontakt</a>

</nav>

<section class="hero">

<div class="hero-text">

<h2 id="welcome">Willkommen bei unserer neuen Partei</h2>

<p>Gemeinsam gestalten wir die Zukunft.</p>

<a class="button">JETZT MITMACHEN</a>

</div>

<img src="logo.png">

</section>

<section id="about">

<h2>Über mich</h2>

<p>
Hier kannst du später über dich schreiben:  
Wer du bist, warum du die Partei gegründet hast und welche Vision du für Deutschland hast.
</p>

</section>

<section id="program">

<h2 id="program">Unser Programm</h2>

<ul>
<li>Bessere Bildung</li>
<li>Stärkere Wirtschaft</li>
<li>Umweltschutz</li>
<li>Mehr Demokratie</li>
</ul>

</section>

<section id="news">

<h2>News</h2>

<div class="news">
<h3>Unsere Partei wurde gegründet</h3>
<p>Heute beginnt unsere Bewegung für eine bessere Zukunft.</p>
</div>

</section>

<section id="join">

<h2>Mitglied werden</h2>

<form>

<input type="text" placeholder="Name">

<input type="email" placeholder="Email">

<textarea placeholder="Warum möchtest du Mitglied werden?"></textarea>

<button>Senden</button>

</form>

</section>

<section id="contact">

<h2>Kontakt</h2>

<p>Email: kontakt@meinepartei.de</p>

</section>

<footer>

<p>© 2026 Meine Partei</p>

</footer>

</body>
</html>
