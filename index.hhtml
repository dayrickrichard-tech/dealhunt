
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DealHunt — Black Friday Every Day</title>
<meta name="description" content="Discover amazing deals on electronics, gaming, fashion and more. Black Friday every day.">
<style>
:root {
  --bg: #080b09;
  --card: #111612;
  --green: #b8ff3b;
  --text: #f5f7f4;
  --muted: #929b92;
  --border: #252d26;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: Arial, Helvetica, sans-serif;
}
a { color: inherit; text-decoration: none; }
button, input { font: inherit; }
button { cursor: pointer; }

.topbar {
  background: var(--green);
  color: #080b09;
  text-align: center;
  padding: 10px;
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 1px;
}
header {
  max-width: 1200px;
  margin: auto;
  padding: 24px 5%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  border-bottom: 1px solid var(--border);
}
.logo {
  font-size: 28px;
  font-weight: 900;
  letter-spacing: -1.5px;
}
.logo span { color: var(--green); }
nav {
  display: flex;
  gap: 25px;
  color: #c3c9c3;
  font-size: 14px;
}
nav a:hover { color: var(--green); }
.region {
  background: #171d18;
  color: white;
  border: 1px solid #343d35;
  padding: 10px 14px;
  border-radius: 8px;
}
.hero {
  max-width: 1200px;
  margin: auto;
  padding: 75px 5% 55px;
}
.tag {
  display: inline-block;
  border: 1px solid #38452b;
  color: var(--green);
  background: #141c10;
  padding: 8px 12px;
  border-radius: 30px;
  font-size: 12px;
  font-weight: bold;
  letter-spacing: 1px;
}
h1 {
  font-size: clamp(48px, 8vw, 92px);
  line-height: .98;
  letter-spacing: -5px;
  margin: 25px 0;
  max-width: 850px;
}
h1 span { color: var(--green); }
.hero p {
  color: var(--muted);
  font-size: 17px;
  line-height: 1.7;
  max-width: 520px;
}
.search {
  display: flex;
  max-width: 600px;
  margin-top: 30px;
  background: #141914;
  border: 1px solid #303a31;
  border-radius: 12px;
  padding: 6px;
}
.search input {
  flex: 1;
  min-width: 0;
  padding: 15px;
  color: white;
  background: transparent;
  border: none;
  outline: none;
}
.search button {
  background: var(--green);
  color: #080b09;
  border: none;
  border-radius: 8px;
  padding: 0 22px;
  font-weight: 800;
}
.stats {
  display: flex;
  gap: 30px;
  margin-top: 30px;
  color: var(--muted);
  font-size: 13px;
}
.stats strong { color: white; }

main {
  max-width: 1200px;
  margin: auto;
  padding: 0 5% 80px;
}
.section-head {
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 20px;
  margin: 30px 0 25px;
}
h2 {
  font-size: 30px;
  margin: 0;
  letter-spacing: -1px;
}
.section-head p {
  color: var(--muted);
  margin: 8px 0 0;
  font-size: 14px;
}
.categories {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 30px;
}
.category {
  background: #141914;
  color: #c4cbc4;
  border: 1px solid #2a332b;
  border-radius: 30px;
  padding: 11px 18px;
  font-size: 13px;
}
.category.active,
.category:hover {
  background: var(--green);
  color: #080b09;
  border-color: var(--green);
  font-weight: bold;
}
.grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
}
.product {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 16px;
  overflow: hidden;
  transition: transform .2s, border-color .2s;
}
.product:hover {
  transform: translateY(-5px);
  border-color: #536344;
}
.product-image {
  height: 190px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: radial-gradient(circle, #263126, #121713 70%);
  font-size: 65px;
  position: relative;
}
.discount {
  position: absolute;
  top: 13px;
  left: 13px;
  background: var(--green);
  color: #080b09;
  padding: 7px 10px;
  border-radius: 6px;
  font-size: 12px;
  font-weight: 900;
}
.product-info { padding: 18px; }
.product-category {
  color: var(--green);
  font-size: 11px;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 1px;
}
.product h3 {
  font-size: 16px;
  margin: 10px 0;
}
.prices {
  display: flex;
  align-items: center;
  gap: 9px;
  margin: 15px 0;
}
.price { font-size: 22px; font-weight: 900; }
.old-price {
  color: #778077;
  text-decoration: line-through;
  font-size: 13px;
}
.buy {
  display: block;
  text-align: center;
  background: #222b22;
  color: var(--green);
  padding: 12px;
  border-radius: 8px;
  font-size: 13px;
  font-weight: bold;
}
.buy:hover { background: var(--green); color: #080b09; }
.demo {
  color: #7d877d;
  font-size: 10px;
  margin-top: 10px;
  text-align: center;
}
.empty {
  grid-column: 1 / -1;
  text-align: center;
  padding: 50px;
  color: var(--muted);
}
.newsletter {
  margin-top: 80px;
  background: #151c15;
  border: 1px solid #2d382d;
  border-radius: 20px;
  padding: 45px;
  text-align: center;
}
.newsletter h2 { font-size: 36px; }
.newsletter p { color: var(--muted); line-height: 1.6; }
.newsletter .tag { margin-bottom: 15px; }
footer {
  border-top: 1px solid var(--border);
  padding: 35px 5%;
  color: var(--muted);
  font-size: 13px;
  text-align: center;
}
footer strong { color: white; }
footer a { color: var(--green); }

@media (max-width: 900px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
  nav { display: none; }
  h1 { letter-spacing: -3px; }
}
@media (max-width: 500px) {
  .hero { padding-top: 50px; }
  .grid { gap: 10px; }
  .product-image { height: 140px; font-size: 48px; }
  .product-info { padding: 12px; }
  .product h3 { font-size: 14px; }
  .price { font-size: 18px; }
  .newsletter { padding: 30px 20px; }
  .section-head { align-items: start; flex-direction: column; }
}
</style>
</head>
<body>

<div class="topbar">
  BLACK FRIDAY EVERY DAY — DISCOVER THE BEST DEALS
</div>

<header>
  <a class="logo" href="#">DEAL<span>HUNT</span></a>

  <nav>
    <a href="#deals">Today's deals</a>
    <a href="#categories">Categories</a>
    <a href="#about">About</a>
  </nav>

  <select class="region" id="region" aria-label="Choose country">
    <option value="US">🇺🇸 USA · USD</option>
    <option value="CA">🇨🇦 Canada · CAD</option>
  </select>
</header>

<section class="hero">
  <div class="tag">YOUR DAILY DEAL DESTINATION</div>

  <h1>BIG DEALS.<br><span>EVERY DAY.</span></h1>

  <p>
    Discover amazing finds, unbeatable prices and products
    worth buying. Your next great deal is just a click away.
  </p>

  <div class="search">
    <input id="search" type="search"
      placeholder="Search products, brands, categories..."
      aria-label="Search deals">
    <button onclick="renderDeals()">Search</button>
  </div>

  <div class="stats">
    <span><strong>2</strong> Countries</span>
    <span><strong>6</strong> Categories</span>
    <span><strong>24/7</strong> Deal hunting</span>
  </div>
</section>

<main>
  <section id="categories">
    <div class="section-head">
      <div>
        <h2>Explore categories</h2>
        <p>Find something worth buying.</p>
      </div>
    </div>

    <div class="categories">
      <button class="category active" data-category="All">All deals</button>
      <button class="category" data-category="Tech">Tech</button>
      <button class="category" data-category="Gaming">Gaming</button>
      <button class="category" data-category="Home">Home</button>
      <button class="category" data-category="Fashion">Fashion</button>
      <button class="category" data-category="Sports">Sports</button>
    </div>
  </section>

  <section id="deals">
    <div class="section-head">
      <div>
        <h2>Today's deals</h2>
        <p>Discover products and shop smarter.</p>
      </div>
    </div>

    <div class="grid" id="dealGrid"></div>
  </section>

  <section class="newsletter" id="about">
    <div class="tag">NEVER MISS A DEAL</div>
    <h2>Good deals don't wait.</h2>
    <p>
      We're building a better way to discover great products
      without spending hours searching.
    </p>
  </section>
</main>

<footer>
  <strong>DEALHUNT</strong><br><br>
  Black Friday every day.<br><br>
  <span>Prices and offers must be verified before purchase.</span>
</footer>

<script>
const deals = [
  {
    name: "Wireless Headphones",
    category: "Tech",
    icon: "🎧",
    us: [79.99, 129.99],
    ca: [109.99, 179.99],
    search: "wireless headphones"
  },
  {
    name: "Gaming Keyboard",
    category: "Gaming",
    icon: "⌨️",
    us: [49.99, 89.99],
    ca: [69.99, 119.99],
    search: "gaming keyboard"
  },
  {
    name: "Smart Home Light",
    category: "Home",
    icon: "💡",
    us: [19.99, 39.99],
    ca: [29.99, 54.99],
    search: "smart home light"
  },
  {
    name: "Everyday Hoodie",
    category: "Fashion",
    icon: "🧥",
    us: [34.99, 59.99],
    ca: [44.99, 79.99],
    search: "everyday hoodie"
  },
  {
    name: "Running Shoes",
    category: "Sports",
    icon: "👟",
    us: [59.99, 99.99],
    ca: [79.99, 139.99],
    search: "running shoes"
  },
  {
    name: "Portable Speaker",
    category: "Tech",
    icon: "🔊",
    us: [39.99, 69.99],
    ca: [54.99, 94.99],
    search: "portable bluetooth speaker"
  },
  {
    name: "Gaming Mouse",
    category: "Gaming",
    icon: "🖱️",
    us: [24.99, 49.99],
    ca: [34.99, 69.99],
    search: "gaming mouse"
  },
  {
    name: "Desk Organizer",
    category: "Home",
    icon: "🗄️",
    us: [14.99, 29.99],
    ca: [19.99, 39.99],
    search: "desk organizer"
  }
];

let selectedCategory = "All";

function renderDeals() {
  const country = document.getElementById("region").value;
  const query = document.getElementById("search").value.toLowerCase();
  const currency = country === "US" ? "USD" : "CAD";

  const filtered = deals.filter(deal => {
    const matchesCategory =
      selectedCategory === "All" ||
      deal.category === selectedCategory;

    const matchesSearch =
      deal.name.toLowerCase().includes(query) ||
      deal.category.toLowerCase().includes(query);

    return matchesCategory && matchesSearch;
  });

  const grid = document.getElementById("dealGrid");

  if (filtered.length === 0) {
    grid.innerHTML = '<div class="empty">No products found. Try another search.</div>';
    return;
  }

  grid.innerHTML = filtered.map(deal => {
    const prices = country === "US" ? deal.us : deal.ca;
    const price = prices[0];
    const oldPrice = prices[1];
    const discount = Math.round((1 - price / oldPrice) * 100);

    const format = value =>
      new Intl.NumberFormat(country === "US" ? "en-US" : "en-CA", {
        style: "currency",
        currency: currency
      }).format(value);

    const link =
      "https://www.google.com/search?tbm=shop&q=" +
      encodeURIComponent(deal.search + " " +
      (country === "US" ? "USA" : "Canada"));

    return `
      <article class="product">
        <div class="product-image">
          <span class="discount">-${discount}%</span>
          ${deal.icon}
        </div>
        <div class="product-info">
          <div class="product-category">${deal.category}</div>
          <h3>${deal.name}</h3>
          <div class="prices">
            <span class="price">${format(price)}</span>
            <span class="old-price">${format(oldPrice)}</span>
          </div>
          <a class="buy" href="${link}" target="_blank"
             rel="noopener noreferrer">Find this product ↗</a>
          <div class="demo">DEMO PRICES — NOT VERIFIED</div>
        </div>
      </article>
    `;
  }).join("");
}

document.querySelectorAll(".category").forEach(button => {
  button.addEventListener("click", () => {
    document.querySelectorAll(".category").forEach(item =>
      item.classList.remove("active")
    );

    button.classList.add("active");
    selectedCategory = button.dataset.category;
    renderDeals();
  });
});

document.getElementById("region").addEventListener("change", renderDeals);

document.getElementById("search").addEventListener("input", renderDeals);

renderDeals();
</script>

</body>
</html>
