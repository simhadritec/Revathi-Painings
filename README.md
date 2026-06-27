# Revathi-Painings
it is a painting shop, here available all the painters
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Revathi Paintings | Professional House Painting</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{
background:#f5f7fb;
color:#333;
}

header{
position:fixed;
top:0;
left:0;
width:100%;
display:flex;
justify-content:space-between;
align-items:center;
padding:18px 8%;
background:#0d47a1;
color:#fff;
z-index:1000;
box-shadow:0 5px 15px rgba(0,0,0,.15);
}

header h2{
font-size:28px;
}

nav a{
text-decoration:none;
color:white;
margin-left:20px;
font-weight:500;
}

nav a:hover{
color:#FFD54F;
}

.hero{
height:100vh;
background:linear-gradient(rgba(0,0,0,.55),rgba(0,0,0,.55)),
url("https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?w=1600");
background-size:cover;
background-position:center;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
color:white;
padding:20px;
}

.hero h1{
font-size:60px;
margin-bottom:20px;
}

.hero p{
font-size:22px;
margin-bottom:30px;
}

.btn{
background:#ff9800;
padding:15px 35px;
color:white;
text-decoration:none;
border-radius:30px;
font-weight:bold;
}

.btn:hover{
background:#f57c00;
}

section{
padding:90px 8%;
}

.title{
text-align:center;
font-size:38px;
color:#0d47a1;
margin-bottom:50px;
}

.colors{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
gap:20px;
}

.color{
height:120px;
border-radius:15px;
display:flex;
align-items:flex-end;
justify-content:center;
padding:10px;
font-weight:bold;
box-shadow:0 5px 15px rgba(0,0,0,.15);
}

.gallery{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:25px;
}

.card{
background:white;
border-radius:15px;
overflow:hidden;
box-shadow:0 10px 20px rgba(0,0,0,.1);
transition:.4s;
}

.card:hover{
transform:translateY(-10px);
}

.card img{
width:100%;
height:220px;
object-fit:cover;
}

.card h3{
padding:20px;
color:#1565c0;
}

.card p{
padding:0 20px 20px;
}

.services{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.service{
background:white;
padding:30px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
text-align:center;
}

.service h3{
color:#1565c0;
margin-bottom:15px;
}

.contact{
background:#0d47a1;
color:white;
padding:50px;
border-radius:20px;
text-align:center;
}

.contact p{
margin:10px 0;
font-size:18px;
}

footer{
margin-top:40px;
background:#062c6b;
color:white;
text-align:center;
padding:20px;
}

@media(max-width:768px){

.hero h1{
font-size:38px;
}

nav{
display:none;
}

}

</style>

</head>

<body>

<header>

<h2>🎨 Revathi Paintings</h2>

<nav>
<a href="#about">About</a>
<a href="#colors">Colors</a>
<a href="#designs">Designs</a>
<a href="#services">Services</a>
<a href="#contact">Contact</a>
</nav>

</header>

<section class="hero">

<div>

<h1>Revathi Paintings</h1>

<p>Professional Interior & Exterior House Painting Services</p>

<a href="#contact" class="btn">Contact Us</a>

</div>

</section>

<section id="about">

<h2 class="title">About Us</h2>

<p style="text-align:center;font-size:18px;max-width:900px;margin:auto;">
Revathi Paintings offers premium interior and exterior painting services with modern color combinations,
designer wall textures, waterproof coating, and decorative finishes.
Our experienced painters ensure high-quality workmanship using premium paints and professional techniques.
</p>

</section>

<section id="colors">

<h2 class="title">Popular Paint Colors</h2>

<div class="colors">

<div class="color" style="background:#ffffff;color:black;">White</div>

<div class="color" style="background:#F5F5DC;">Cream</div>

<div class="color" style="background:#FFD54F;">Yellow</div>

<div class="color" style="background:#EF5350;color:white;">Red</div>

<div class="color" style="background:#E91E63;color:white;">Pink</div>

<div class="color" style="background:#8E24AA;color:white;">Purple</div>

<div class="color" style="background:#1565C0;color:white;">Royal Blue</div>

<div class="color" style="background:#29B6F6;">Sky Blue</div>

<div class="color" style="background:#26A69A;">Teal</div>

<div class="color" style="background:#43A047;">Green</div>

<div class="color" style="background:#795548;color:white;">Brown</div>

<div class="color" style="background:#424242;color:white;">Grey</div>

</div>

</section>

<section id="designs">

<h2 class="title">House Painting Designs</h2>

<div class="gallery">

<div class="card">

<img src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?w=800">

<h3>Modern Living Room</h3>

<p>Elegant designer wall colors with premium finish.</p>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1484154218962-a197022b5858?w=800">

<h3>Luxury Bedroom</h3>

<p>Soft shades and feature walls for stylish bedrooms.</p>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1494526585095-c41746248156?w=800">

<h3>Exterior Painting</h3>

<p>Weatherproof premium exterior paints with modern finish.</p>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1460317442991-0ec209397118?w=800">

<h3>Texture Painting</h3>

<p>Designer texture walls with luxurious appearance.</p>

</div>

</div>

</section>

<section id="services">

<h2 class="title">Our Services</h2>

<div class="services">

<div class="service">

<h3>🏠 Interior Painting</h3>

<p>Beautiful interior wall painting.</p>

</div>

<div class="service">

<h3>🏡 Exterior Painting</h3>

<p>Long-lasting exterior coatings.</p>

</div>

<div class="service">

<h3>🎨 Texture Painting</h3>

<p>Designer texture wall finishes.</p>

</div>

<div class="service">

<h3>💧 Waterproof Coating</h3>

<p>Protect your home from leakage.</p>

</div>

<div class="service">

<h3>✨ Wall Putty</h3>

<p>Smooth wall preparation before painting.</p>

</div>

<div class="service">

<h3>🖌 Decorative Painting</h3>

<p>Premium decorative wall designs.</p>

</div>

</div>

</section>

<section id="contact">

<div class="contact">

<h2>Contact Revathi Paintings</h2>

<br>

<p><strong>Owner:</strong> Mangatutti Satyam</p>

<p>📞 Primary: <strong><a href="tel:9989671926" style="color:white;">9989671926</a></strong></p>

<p>📞 Secondary: <strong><a href="tel:9866419338" style="color:white;">9866419338</a></strong></p>

<p>📍 <strong>Location:</strong> Visakhapatnam, Andhra Pradesh</p>

<br>

<a href="tel:9989671926" class="btn">📞 Call Now</a>

</div>

</section>

<footer>

© 2026 REVATHI PAINTINGS | Professional House Painting Services

</footer>

</body>
</html>
