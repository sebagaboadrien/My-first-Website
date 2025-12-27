<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ecole des Sciences Nyamagabe</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>

<!-- Top Bar -->
<div class="top-bar">
  <span>Email: info@esnyamagabe.ac.rw</span>
  <span>Phone: +250 790 2326 21</span>
</div>

<!-- Header -->
<header>
  <div class="logo">Ecole des Sciences Nyamagabe</div>
  <nav id="nav">
    <a href="#">Home</a>
    <a href="#about">About</a>
    <a href="#academics">Academics</a>
    <a href="#news">News</a>
    <a href="#contact">Contact</a>
  </nav>
  <div class="menu-btn" onclick="toggleMenu()">☰</div>
</header>

<!-- Hero Section -->
<section class="hero">
  <h1>Welcome to Our Secondary School</h1>
  <p>Discipline • Excellence • Innovation</p>
</section>

<!-- About -->
<section id="about" class="section">
  <h2>About Us</h2>
  <p>We provide quality secondary education preparing students for higher learning and life.</p>
</section>

<!-- Academics -->
<section id="academics" class="section gray">
  <h2>Academics</h2>
  <ul>
    <li>O-Level</li>
    <li>A-Level</li>
    <li>Science Combination</li>
    <li>Arts Combination</li>
  </ul>
</section>

<!-- News -->
<section id="news" class="section">
  <h2>Latest News</h2>
  <div class="cards">
    <div class="card">Opening of New Library</div>
    <div class="card">National Exams Preparation</div>
    <div class="card">Sports Competition</div>
  </div>
</section>

<!-- Contact -->
<section id="contact" class="section gray">
  <h2>Contact Us</h2>
  <form onsubmit="return validateForm()">
    <input type="text" id="name" placeholder="Your Name" />
    <input type="email" id="email" placeholder="Your Email" />
    <textarea placeholder="Message"></textarea>
    <button type="submit">Send</button>
  </form>
</section>

<footer>
  <p>© 2025 Ecole des Sciences Nyamagabe | All Rights Reserved</p>
</footer>

<script src="script.js"></script>
</body>
</html>


