# Drip-Check<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#f7f5ef" />
  <title>FORME — Everyday, considered</title>

  <style>
    /* QUICK CUSTOMIZATION: change these colors and sizing */
    :root {
      --paper: #f7f5ef;
      --ink: #20211e;
      --muted: #74756e;
      --accent: #bc583b;
      --line: #deddd5;
      --card: #eeece5;
      --radius: 4px;
      --page-width: 1440px;
      --font: "Helvetica Neue", Helvetica, Arial, sans-serif;
    }

    * { box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font-family: var(--font);
    }

    button, a { font: inherit; }
    button { color: inherit; }
    a { color: inherit; text-decoration: none; }

    .announcement {
      padding: 10px 20px;
      background: var(--ink);
      color: white;
      text-align: center;
      font-size: 11px;
      letter-spacing: .12em;
      text-transform: uppercase;
    }

    .site-header {
      position: sticky;
      z-index: 5;
      top: 0;
      border-bottom: 1px solid var(--line);
      background: var(--paper);
    }

    .nav {
      width: min(var(--page-width), 100%);
      height: 76px;
      margin: auto;
      padding: 0 5%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
    }

    .logo {
      font-size: 27px;
      font-weight: 800;
      letter-spacing: -.09em;
    }

    .nav-links {
      display: flex;
      gap: 32px;
      align-items: center;
      font-size: 12px;
      letter-spacing: .08em;
      text-transform: uppercase;
    }

    .nav-links a:hover, .text-link:hover { color: var(--accent); }

    .cart-button {
      border: 0;
      background: transparent;
      cursor: pointer;
      font-size: 12px;
      letter-spacing: .08em;
      text-transform: uppercase;
    }

    .hero {
      width: min(var(--page-width), 100%);
      margin: auto;
      padding: 38px 5% 70px;
    }

    .hero-image {
      position: relative;
      min-height: min(650px, 69vw);
      overflow: hidden;
      display: flex;
      align-items: flex-end;
      background:
        linear-gradient(0deg, rgba(0,0,0,.48), transparent 55%),
        url("https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=2000&q=85")
        center 43% / cover;
      color: white;
    }

    .hero-copy {
      max-width: 650px;
      padding: clamp(28px, 6vw, 76px);
    }

    .eyebrow {
      margin: 0 0 16px;
      font-size: 11px;
      letter-spacing: .18em;
      text-transform: uppercase;
    }

    .hero h1 {
      max-width: 600px;
      margin: 0 0 20px;
      font-size: clamp(48px, 8vw, 100px);
      font-weight: 500;
      letter-spacing: -.075em;
      line-height: .9;
    }

    .hero-copy p:not(.eyebrow) {
      max-width: 360px;
      margin: 0 0 28px;
      color: rgba(255,255,255,.88);
      font-size: 15px;
      line-height: 1.6;
    }

    .button {
      display: inline-flex;
      min-height: 48px;
      padding: 0 22px;
      align-items: center;
      justify-content: center;
      border: 1px solid var(--ink);
      border-radius: var(--radius);
      background: var(--ink);
      color: white;
      cursor: pointer;
      font-size: 11px;
      letter-spacing: .12em;
      text-transform: uppercase;
      transition: .2s ease;
    }

    .button:hover { background: var(--accent); border-color: var(--accent); }
    .button-light { border-color: white; background: white; color: var(--ink); }
    .button-light:hover { color: white; }

    .section {
      width: min(var(--page-width), 100%);
      margin: auto;
      padding: 40px 5% 85px;
    }

    .section-heading {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 20px;
      margin-bottom: 28px;
    }

    .section-heading h2 {
      margin: 0;
      font-size: clamp(32px, 4vw, 48px);
      font-weight: 500;
      letter-spacing: -.06em;
    }

    .section-heading p {
      margin: 0;
      color: var(--muted);
      font-size: 13px;
    }

    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 24px;
    }

    .filter-button {
      padding: 10px 15px;
      border: 1px solid var(--line);
      border-radius: 99px;
      background: transparent;
      cursor: pointer;
      font-size: 11px;
      letter-spacing: .06em;
      text-transform: uppercase;
    }

    .filter-button.active,
    .filter-button:hover {
      border-color: var(--ink);
      background: var(--ink);
      color: white;
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 18px;
    }

    .product-card { min-width: 0; }

    .product-image-wrap {
      position: relative;
      overflow: hidden;
      background: var(--card);
      aspect-ratio: 4 / 5;
    }

    .product-image {
      width: 100%;
      height: 100%;
      display: block;
      object-fit: cover;
      transition: transform .45s ease;
    }

    .product-card:hover .product-image { transform: scale(1.035); }

    .product-tag {
      position: absolute;
      top: 12px;
      left: 12px;
      padding: 7px 9px;
      background: var(--paper);
      font-size: 9px;
      letter-spacing: .1em;
      text-transform: uppercase;
    }

    .add-button {
      position: absolute;
      right: 12px;
      bottom: 12px;
      left: 12px;
      min-height: 42px;
      border: 0;
      background: rgba(247,245,239,.96);
      cursor: pointer;
      font-size: 10px;
      letter-spacing: .1em;
      text-transform: uppercase;
      transition: .2s ease;
    }

    .add-button:hover { background: var(--ink); color: white; }

    .product-info {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      padding-top: 13px;
      font-size: 13px;
    }

    .product-name { margin: 0 0 5px; }
    .product-category { color: var(--muted); font-size: 11px; }
    .product-price { white-space: nowrap; }

    .story {
      display: grid;
      grid-template-columns: 1fr 1fr;
      min-height: 440px;
      background: #e9e6dc;
    }

    .story-image {
      min-height: 360px;
      background: url("https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=1200&q=85")
        center / cover;
    }

    .story-copy {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      justify-content: center;
      padding: clamp(32px, 7vw, 90px);
    }

    .story-copy h2 {
      max-width: 440px;
      margin: 0 0 18px;
      font-size: clamp(36px, 5vw, 62px);
      font-weight: 500;
      letter-spacing: -.07em;
      line-height: .98;
    }

    .story-copy p {
      max-width: 390px;
      margin: 0 0 26px;
      color: #62635d;
      font-size: 14px;
      line-height: 1.7;
    }

    .newsletter {
      padding: 80px 5%;
      text-align: center;
    }

    .newsletter h2 {
      margin: 0 0 12px;
      font-size: clamp(32px, 5vw, 55px);
      font-weight: 500;
      letter-spacing: -.06em;
    }

    .newsletter p {
      margin: 0 auto 24px;
      color: var(--muted);
      font-size: 14px;
    }

    .newsletter-form {
      display: flex;
      max-width: 430px;
      margin: auto;
      gap: 8px;
    }

    .newsletter-form input {
      width: 100%;
      min-width: 0;
      padding: 0 14px;
      border: 1px solid var(--line);
      border-radius: var(--radius);
      background: transparent;
      font: inherit;
    }

    .site-footer {
      padding: 28px 5%;
      border-top: 1px solid var(--line);
    }

    .footer-inner {
      width: min(var(--page-width), 100%);
      margin: auto;
      display: flex;
      justify-content: space-between;
      gap: 16px;
      color: var(--muted);
      font-size: 11px;
    }

    .toast {
      position: fixed;
      z-index: 20;
      right: 20px;
      bottom: 20px;
      padding: 14px 18px;
      background: var(--ink);
      color: white;
      opacity: 0;
      pointer-events: none;
      transform: translateY(10px);
      transition: .25s ease;
      font-size: 13px;
    }

    .toast.show { opacity: 1; transform: translateY(0); }

    .cart-panel {
      position: fixed;
      z-index: 10;
      top: 0;
      right: 0;
      width: min(420px, 100%);
      height: 100vh;
      padding: 24px;
      background: var(--paper);
      box-shadow: -20px 0 60px rgba(0,0,0,.12);
      transform: translateX(105%);
      transition: transform .3s ease;
      display: flex;
      flex-direction: column;
    }

    .cart-panel.open { transform: translateX(0); }

    .cart-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-bottom: 20px;
      border-bottom: 1px solid var(--line);
    }

    .cart-top h2 { margin: 0; font-size: 22px; font-weight: 500; }

    .close-cart {
      border: 0;
      background: transparent;
      cursor: pointer;
      font-size: 24px;
    }

    .cart-items { overflow-y: auto; flex: 1; }

    .cart-item {
      display: grid;
      grid-template-columns: 72px 1fr auto;
      gap: 12px;
      align-items: center;
      padding: 16px 0;
      border-bottom: 1px solid var(--line);
      font-size: 12px;
    }

    .cart-item img {
      width: 72px;
      height: 88px;
      object-fit: cover;
    }

    .cart-item p { margin: 0 0 6px; }
    .cart-item .muted { color: var(--muted); }
    .remove-item { border: 0; background: none; color: var(--muted); cursor: pointer; }

    .cart-bottom { padding-top: 18px; }
    .cart-total { display: flex; justify-content: space-between; margin-bottom: 16px; }
    .cart-bottom .button { width: 100%; }

    @media (max-width: 800px) {
      .product-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .nav { height: 66px; }
      .nav-links { gap: 16px; }
      .story { grid-template-columns: 1fr; }
      .story-image { min-height: 340px; }
    }

    @media (max-width: 520px) {
      .announcement { font-size: 9px; }
      .nav { padding: 0 5%; }
      .nav-links { gap: 12px; font-size: 10px; }
      .nav-links a:nth-child(2) { display: none; }
      .logo { font-size: 24px; }
      .hero { padding: 20px 4% 48px; }
      .hero-image { min-height: 590px; background-position: 55% center; }
      .section { padding: 35px 4% 60px; }
      .section-heading { align-items: flex-start; flex-direction: column; }
      .product-grid { gap: 22px 10px; }
      .product-info { font-size: 12px; }
      .product-tag { top: 8px; left: 8px; }
      .add-button { right: 7px; bottom: 7px; left: 7px; min-height: 38px; }
      .newsletter-form { flex-direction: column; }
      .newsletter-form input { min-height: 46px; }
      .footer-inner { flex-direction: column; }
    }
  </style>
</head>

<body>
  <div class="announcement">Complimentary shipping on orders over $100</div>

  <header class="site-header">
    <nav class="nav" aria-label="Main navigation">
      <a class="logo" href="#" id="brandLogo">FORME</a>
      <div class="nav-links">
        <a href="#shop">Shop</a>
        <a href="#story">Our approach</a>
      </div>
      <button class="cart-button" id="openCart" aria-label="Open shopping bag">
        Bag (<span id="cartCount">0</span>)
      </button>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="hero-image">
        <div class="hero-copy">
          <p class="eyebrow">The everyday collection</p>
          <h1>Less, but better.</h1>
          <p>Thoughtful essentials, made for the rhythm of real life.</p>
          <a class="button button-light" href="#shop">Explore the collection</a>
        </div>
      </div>
    </section>

    <section class="section" id="shop">
      <div class="section-heading">
        <div>
          <p class="eyebrow">Considered essentials</p>
          <h2>Shop the collection</h2>
        </div>
        <p>Easy pieces. Better days.</p>
      </div>

      <div class="filters" id="filters" aria-label="Filter products"></div>
      <div class="product-grid" id="productGrid"></div>
    </section>

    <section class="section" id="story">
      <div class="story">
        <div class="story-image" role="img" aria-label="A model wearing everyday clothing"></div>
        <div class="story-copy">
          <p class="eyebrow">Our approach</p>
          <h2>Good clothes. No complications.</h2>
          <p>
            We believe a considered wardrobe starts with pieces you reach for
            again and again. Comfortable fabrics, timeless shapes, and details
            that earn their place.
          </p>
          <a class="text-link" href="#shop">Find your everyday →</a>
        </div>
      </div>
    </section>

    <section class="newsletter">
      <p class="eyebrow">A little note from us</p>
      <h2>Stay in the loop.</h2>
      <p>New arrivals, thoughtful edits, and 10% off your first order.</p>
      <form class="newsletter-form" id="newsletterForm">
        <input type="email" aria-label="Email address" placeholder="Your email address" required />
        <button class="button" type="submit">Sign me up</button>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <div class="footer-inner">
      <span id="footerBrand">FORME</span>
      <span>Made for everyday. © <span id="year"></span></span>
      <span>Instagram &nbsp; · &nbsp; Contact</span>
    </div>
  </footer>

  <aside class="cart-panel" id="cartPanel" aria-label="Shopping bag" aria-hidden="true">
    <div class="cart-top">
      <h2>Your bag</h2>
      <button class="close-cart" id="closeCart" aria-label="Close bag">×</button>
    </div>
    <div class="cart-items" id="cartItems"></div>
    <div class="cart-bottom">
      <div class="cart-total"><span>Subtotal</span><strong id="cartTotal"></strong></div>
      <button class="button" id="checkoutButton">Continue to checkout</button>
    </div>
  </aside>

  <div class="toast" id="toast" role="status"></div>

  <script>
    // CUSTOMIZE YOUR STORE HERE
    const STORE = {
      name: "FORME",
      currency: "USD",
      products: [
        {
          id: 1,
          name: "The Everyday Tee",
          category: "Tops",
          price: 38,
          tag: "Bestseller",
          image: "https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=900&q=80"
        },
        {
          id: 2,
          name: "Relaxed Linen Shirt",
          category: "Tops",
          price: 84,
          tag: "New",
          image: "https://images.unsplash.com/photo-1598033129183-c4f50c736f10?auto=format&fit=crop&w=900&q=80"
        },
        {
          id: 3,
          name: "Studio Trousers",
          category: "Bottoms",
          price: 96,
          tag: "",
          image: "https://images.unsplash.com/photo-1506629905607-d9e5a3c0c6f3?auto=format&fit=crop&w=900&q=80"
        },
        {
          id: 4,
          name: "Weekend Knit",
          category: "Knitwear",
          price: 112,
          tag: "New",
          image: "https://images.unsplash.com/photo-1576566588028-4147f3842f27?auto=format&fit=crop&w=900&q=80"
        }
      ]
    };

    const productGrid = document.getElementById("productGrid");
    const filters = document.getElementById("filters");
    const cartPanel = document.getElementById("cartPanel");
    const cartItemsElement = document.getElementById("cartItems");
    const toast = document.getElementById("toast");

    let activeCategory = "All";
    let cart = [];

    document.title = `${STORE.name} — Everyday, considered`;
    document.getElementById("brandLogo").textContent = STORE.name;
    document.getElementById("footerBrand").textContent = STORE.name;
    document.getElementById("year").textContent = new Date().getFullYear();

    function formatPrice(amount) {
      return new Intl.NumberFormat(undefined, {
        style: "currency",
        currency: STORE.currency
      }).format(amount);
    }

    function renderFilters() {
      const categories = ["All", ...new Set(STORE.products.map(product => product.category))];
      filters.innerHTML = categories.map(category => `
        <button class="filter-button ${category === activeCategory ? "active" : ""}"
          data-category="${category}">${category}</button>
      `).join("");

      filters.querySelectorAll("button").forEach(button => {
        button.addEventListener("click", () => {
          activeCategory = button.dataset.category;
          renderFilters();
          renderProducts();
        });
      });
    }

    function renderProducts() {
      const visibleProducts = activeCategory === "All"
        ? STORE.products
        : STORE.products.filter(product => product.category === activeCategory);

      productGrid.innerHTML = visibleProducts.map(product => `
        <article class="product-card">
          <div class="product-image-wrap">
            <img class="product-image" src="${product.image}" alt="${product.name}" loading="lazy" />
            ${product.tag ? `<span class="product-tag">${product.tag}</span>` : ""}
            <button class="add-button" data-add="${product.id}">Add to bag</button>
          </div>
          <div class="product-info">
            <div>
              <p class="product-name">${product.name}</p>
              <span class="product-category">${product.category}</span>
            </div>
            <span class="product-price">${formatPrice(product.price)}</span>
          </div>
        </article>
      `).join("");

      productGrid.querySelectorAll("[data-add]").forEach(button => {
        button.addEventListener("click", () => addToCart(Number(button.dataset.add)));
      });
    }

    function addToCart(id) {
      const product = STORE.products.find(item => item.id === id);
      const existing = cart.find(item => item.id === id);

      if (existing) existing.quantity += 1;
      else cart.push({ ...product, quantity: 1 });

      renderCart();
      showToast(`${product.name} added to your bag`);
    }

    function renderCart() {
      const count = cart.reduce((sum, item) => sum + item.quantity, 0);
      const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);

      document.getElementById("cartCount").textContent = count;
      document.getElementById("cartTotal").textContent = formatPrice(total);

      cartItemsElement.innerHTML = cart.length
        ? cart.map(item => `
          <div class="cart-item">
            <img src="${item.image}" alt="" />
            <div>
              <p>${item.name}</p>
              <p class="muted">${formatPrice(item.price)} · Qty ${item.quantity}</p>
            </div>
            <button class="remove-item" data-remove="${item.id}" aria-label="Remove ${item.name}">Remove</button>
          </div>
        `).join("")
        : `<p class="muted">Your bag is currently empty.</p>`;

      cartItemsElement.querySelectorAll("[data-remove]").forEach(button => {
        button.addEventListener("click", () => {
          cart = cart.filter(item => item.id !== Number(button.dataset.remove));
          renderCart();
        });
      });
    }

    function showToast(message) {
      toast.textContent = message;
      toast.classList.add("show");
      window.setTimeout(() => toast.classList.remove("show"), 2200);
    }

    function setCartOpen(isOpen) {
      cartPanel.classList.toggle("open", isOpen);
      cartPanel.setAttribute("aria-hidden", String(!isOpen));
    }

    document.getElementById("openCart").addEventListener("click", () => setCartOpen(true));
    document.getElementById("closeCart").addEventListener("click", () => setCartOpen(false));
    document.getElementById("checkoutButton").addEventListener("click", () => {
      showToast(cart.length ? "Connect your checkout provider to take orders." : "Your bag is empty.");
    });

    document.getElementById("newsletterForm").addEventListener("submit", event => {
      event.preventDefault();
      event.currentTarget.reset();
      showToast("Thanks for signing up!");
    });

    renderFilters();
    renderProducts();
    renderCart();
  </script>
</body>
</html>
