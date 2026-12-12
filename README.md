# apna-online-store
My Online Shopping Website
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Apna Online Store</title>
<style>
body {
  font-family: Arial;
  margin: 0;
  background: #f4f4f4;
}
header {
  background: #111827;
  color: white;
  padding: 20px;
  text-align: center;
}
nav {
  background: orange;
  padding: 12px;
  text-align: center;
}
nav a {
  color: white;
  margin: 10px;
  text-decoration: none;
}
h2 {
  text-align: center;
}
.products {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 15px;
  padding: 15px;
}
.product {
  background: white;
  width: 140px;
  padding: 15px;
  text-align: center;
  border-radius: 10px;
}
.product img {
  width: 100%;
  height: 110px;
  object-fit: contain;
}
button {
  background: orange;
  border: none;
  padding: 10px;
  border-radius: 5px;
}
</style>
</head>
<body>

<header>
<h1>Apna Online Store 🛒</h1>
<p>Welcome to our Shopping Website</p>
</header>

<nav>
<a href="#">Home</a>
<a href="#products">Products</a>
<a href="#contact">Contact</a>
</nav>

<h2 id="products">Our Products</h2>

<div class="products">
<div class="product">
<img src="https://placehold.co/200x150?text=Shoes">
<h3>Shoes</h3>
<p>₹999</p>
<button>Add to Cart</button>
</div>

<div class="product">
<img src="https://placehold.co/200x150?text=Watch">
<h3>Watch</h3>
<p>₹599</p>
<button>Add to Cart</button>
</div>

<div class="product">
<img src="https://placehold.co/200x150?text=Phone">
<h3>Mobile</h3>
<p>₹9999</p>
<button>Add to Cart</button>
</div>
</div>

<footer id="contact">
<p>© 2026 Apna Online Store</p>
</footer>

</body>
</html>
