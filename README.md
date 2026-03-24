<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Skyler IT</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f5f7fa;
}

header {
    background: linear-gradient(to right, #0a1f44, #007bff);
    color: white;
    padding: 40px 20px;
    text-align: center;
}

header h1 {
    margin: 0;
    font-size: 40px;
}

header p {
    font-size: 18px;
}

nav {
    background: #111;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    margin: 15px;
    text-decoration: none;
    font-weight: bold;
}

.hero {
    padding: 50px 20px;
    text-align: center;
}

.hero h2 {
    font-size: 30px;
}

.hero button {
    padding: 15px 25px;
    background: #007bff;
    color: white;
    border: none;
    border-radius: 5px;
    font-size: 16px;
}

.section {
    padding: 30px;
}

.card {
    background: white;
    margin: 15px;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.services {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}

footer {
    background: #0a1f44;
    color: white;
    text-align: center;
    padding: 15px;
}

.whatsapp {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: green;
    color: white;
    padding: 15px;
    border-radius: 50%;
    text-decoration: none;
    font-size: 20px;
}
</style>
</head>

<body>

<header>
    <h1>Skyler IT</h1>
    <p>Professional IT Services & Solutions</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#services">Services</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
</nav>

<div class="hero">
    <h2>Your Trusted IT Partner</h2>
    <p>Fast, Reliable & Affordable IT Services</p>
    <button onclick="window.location.href='#contact'">Get Service</button>
</div>

<div id="services" class="section">
    <h2 style="text-align:center;">Our Services</h2>
    <div class="services">
        <div class="card">Website Design & Development</div>
        <div class="card">Computer & Laptop Repair</div>
        <div class="card">Software Installation</div>
        <div class="card">Networking Solutions</div>
        <div class="card">IT Support</div>
    </div>
</div>

<div id="about" class="section">
    <div class="card">
        <h2>About Skyler IT</h2>
        <p>Skyler IT provides professional IT solutions including website development, computer repair, and networking services. We are committed to delivering high-quality services to our clients.</p>
    </div>
</div>

<div class="section">
    <div class="card">
        <h2>Why Choose Us</h2>
        <ul>
            <li>Fast Service</li>
            <li>Affordable Pricing</li>
            <li>Professional Support</li>
            <li>Customer Satisfaction</li>
        </ul>
    </div>
</div>

<div id="contact" class="section">
    <div class="card">
        <h2>Contact Us</h2>
        <p>📞 Phone: 0741954852</p>
        <p>📧 Email: skylerit@gmail.com</p>
        <p>📍 Location: Available Worldwide</p>
    </div>
</div>

<footer>
    <p>© 2026 Skyler IT. All rights reserved.</p>
</footer>

<a class="whatsapp" href="https://wa.me/256741954852">💬</a>

</body>
</html>
