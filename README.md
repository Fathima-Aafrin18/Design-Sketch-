<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Website Design Sketch Demo</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#f2f2f2;
    padding:40px;
}

.wrapper{
    max-width:1200px;
    margin:auto;
}

.section{
    border:2px dashed #555;
    background:#fff;
    padding:30px;
    margin-bottom:30px;
}

/* Header */

header{
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.logo{
    width:140px;
    height:50px;
    border:2px dashed #555;
    display:flex;
    justify-content:center;
    align-items:center;
    font-weight:bold;
}

nav{
    display:flex;
    gap:15px;
}

nav div{
    border:2px dashed #555;
    padding:10px 18px;
}

/* Hero */

.hero{
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:40px;
}

.hero-left{
    flex:1;
}

.hero-left h1{
    margin-bottom:20px;
}

.hero-left p{
    margin-bottom:30px;
}

.buttons{
    display:flex;
    gap:20px;
}

.button{
    width:140px;
    height:45px;
    border:2px dashed #555;
    display:flex;
    justify-content:center;
    align-items:center;
}

.hero-image{
    width:350px;
    height:260px;
    border:2px dashed #555;
    display:flex;
    justify-content:center;
    align-items:center;
}

/* About */

.about{
    display:flex;
    gap:30px;
}

.photo{
    width:220px;
    height:220px;
    border:2px dashed #555;
    display:flex;
    justify-content:center;
    align-items:center;
}

.about-text{
    flex:1;
    border:2px dashed #555;
    padding:20px;
}

/* Services */

.cards{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
}

.card{
    height:170px;
    border:2px dashed #555;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:18px;
}

/* Projects */

.projects{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
}

.project{
    height:180px;
    border:2px dashed #555;
    display:flex;
    justify-content:center;
    align-items:center;
}

/* Skills */

.skills{
    display:flex;
    flex-wrap:wrap;
    gap:15px;
}

.skill{
    border:2px dashed #555;
    padding:10px 20px;
}

/* Contact */

.contact input,
.contact textarea{
    width:100%;
    padding:15px;
    margin-top:15px;
    border:2px dashed #555;
}

.contact textarea{
    height:140px;
    resize:none;
}

.contact button{
    margin-top:20px;
    width:180px;
    height:50px;
    border:2px dashed #555;
    background:white;
    cursor:pointer;
}

/* Footer */

footer{
    text-align:center;
    font-weight:bold;
}

/* Responsive */

@media(max-width:900px){

.hero,
.about{
    flex-direction:column;
}

.hero-image{
    width:100%;
}

.cards,
.projects{
    grid-template-columns:1fr 1fr;
}

}

@media(max-width:600px){

header{
    flex-direction:column;
    gap:20px;
}

nav{
    flex-wrap:wrap;
    justify-content:center;
}

.cards,
.projects{
    grid-template-columns:1fr;
}

.buttons{
    flex-direction:column;
}

.photo{
    width:100%;
}

}
</style>

</head>
<body>

<div class="wrapper">

<!-- Header -->

<div class="section">

<header>

<div class="logo">LOGO</div>

<nav>
<div>Home</div>
<div>About</div>
<div>Projects</div>
<div>Contact</div>
</nav>

</header>

</div>

<!-- Hero -->

<div class="section hero">

<div class="hero-left">

<h1>HERO SECTION</h1>

<p>
Hello, I'm Your Name<br>
Creative Web Developer
</p>

<div class="buttons">

<div class="button">Get Started</div>

<div class="button">Portfolio</div>

</div>

</div>

<div class="hero-image">
Illustration / Image
</div>

</div>

<!-- About -->

<div class="section about">

<div class="photo">
Photo
</div>

<div class="about-text">

<h2>ABOUT ME</h2>

<br>

<p>
Short introduction goes here.
</p>

<br>

<p>
✔ Skills<br>
✔ Experience<br>
✔ Education
</p>

</div>

</div>

<!-- Services -->

<div class="section">

<h2 style="margin-bottom:20px;">SERVICES</h2>

<div class="cards">

<div class="card">Web Development</div>

<div class="card">UI / UX Design</div>

<div class="card">AI Applications</div>

</div>

</div>

<!-- Projects -->

<div class="section">

<h2 style="margin-bottom:20px;">PROJECTS</h2>

<div class="projects">

<div class="project">Project 1</div>

<div class="project">Project 2</div>

<div class="project">Project 3</div>

</div>

</div>

<!-- Skills -->

<div class="section">

<h2 style="margin-bottom:20px;">SKILLS</h2>

<div class="skills">

<div class="skill">HTML</div>
<div class="skill">CSS</div>
<div class="skill">JavaScript</div>
<div class="skill">Python</div>
<div class="skill">React</div>
<div class="skill">Git</div>
<div class="skill">SQL</div>

</div>

</div>

<!-- Contact -->

<div class="section contact">

<h2>CONTACT</h2>

<input type="text" placeholder="Your Name">

<input type="email" placeholder="Your Email">

<textarea placeholder="Your Message"></textarea>

<button>Send Message</button>

</div>

<!-- Footer -->

<div class="section">

<footer>
FOOTER
</footer>

</div>

</div>

</body>
</html>
