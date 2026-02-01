<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shoes Brand</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      color: #222;
    }
    header {
      background: #000;
      color: #fff;
      padding: 15px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    nav a {
      color: #fff;
      margin-left: 20px;
      text-decoration: none;
      font-weight: bold;
    }
    .hero {
      background: linear-gradient(to right, #111, #333);
      color: #fff;
      padding: 80px 20px;
      text-align: center;
    }
    .hero h1 {
      font-size: 40px;
      margin-bottom: 10px;
    }
    .hero p {
      font-size: 18px;
      margin-bottom: 20px;
    }
    .btn {
      padding: 12px 25px;
      background: #fff;
      color: #000;
      border: none;
      cursor: pointer;
      font-weight: bold;
    }
    .section {
      padding: 50px 20px;
      text-align: center;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
      max-width: 1000px;
      margin: auto;
    }
    .card {
      background: #fff;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    .card img {
      width: 100%;
      border-radius: 6px;
    }
    footer {
      background: #000;
      color: #fff;
      text-align: center;
      padding: 15px;
      margin-top: 40px;
    }
  </style>
</head>
<body><header>
  <div><strong>Shoes</strong></div>
  <nav>
    <a href="#">Home</a>
    <a href="#products">Products</a>
    <a href="#contact">Contact</a>
  </nav>
</header><section class="hero">
  <h1>Step Into Comfort</h1>
  <p>Premium quality shoes made for everyday life</p>
  <button class="btn">Shop Now</button>
</section><section class="section" id="products">
  <h2>Our Collection</h2>
  <div class="products">
    <div class="card">
      <img src="https://via.placeholder.com/300x200" alt="Shoes" />
      <h3>Casual Shoes</h3>
      <p>Comfortable and stylish</p>
    </div>
    <div class="card">
      <img src="https://via.placeholder.com/300x200" alt="Shoes" />
      <h3>Sports Shoes</h3>
      <p>Built for performance</p>
    </div>
    <div class="card">
      <img src="https://via.placeholder.com/300x200" alt="Shoes" />
      <h3>Formal Shoes</h3>
      <p>Clean and classic look</p>
    </div>
  </div>
</section><section class="section" id="contact">
  <h2>Contact Us</h2>
  <p>Email: example@email.com</p>
  <p>Phone: +91 XXXXX XXXXX</p>
</section><footer>
  <p>© 2026 Shoes Brand. All Rights Reserved.</p>
</footer></body>
</html>
