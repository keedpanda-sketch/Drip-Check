# Drip-Check<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>THREAD & FORM — Clothing</title>
  <style>
    :root {
      --accent: #c15d43;
      --ink: #25231f;
      --muted: #77736e;
      --paper: #f8f6f2;
      --line: #e8e3dc;
      --white: #fff;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      color: var(--ink);
      background: var(--paper);
      font-family: Arial, Helvetica, sans-serif;
    }

    button, input { font: inherit; }
    button { cursor: pointer; }

    .announcement {
      padding: 10px 16px;
      color: white;
      background: var(--ink);
      text-align: center;
      font-size: 11px;
      letter-spacing: 1.5px;
      text-transform: uppercase;
    }

    header {
      height: 76px;
      padding: 0 6%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--paper);
      border-bottom: 1px solid var(--line);
    }

    .brand {
      color: var(--ink);
      font-family: Georgia, serif;
      font-size: 23px;
      font-weight: bold;
      letter-spacing: 2px;
      text-decoration: none;
    }

    nav { display: flex; gap: 28px; }
    nav a {
      color: var(--ink);
      font-size: 12px;
      letter-spacing: 1px;
      text-decoration: none;
      text-transform: uppercase;
    }
    nav a:hover { color: var(--accent); }

    .header-actions { display: flex; align-items: center; gap: 10px; }

    .pill-button {
      border: 1px solid var(--ink);
      border-radius: 30px;
      padding: 10px 16px;
      color: var(--ink);
      background: transparent;
      font-size: 12px;
      transition: .2s ease;
    }

    .pill-button:hover, .pill-button.dark {
      color: white;
      background: var(--ink);
    }

    .cart-count { font-weight: bold; }

    .hero {
      min-height: 530px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      background: #e9e3d9;
    }

    .hero-copy {
      padding: 70px 10% 70px 14%;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      justify-content: center;
    }

    .eyebrow {
      margin: 0 0 18px;
      color: var(--accent);
      font-size: 11px;
      font-weight: bold;
      letter-spacing: 2px;
      text-transform: uppercase;
    }

    .hero h1 {
      max-width: 500px;
      margin: 0;
      font-family: Georgia, serif;
      font-size: clamp(46px, 6vw, 76px);
      font-weight: normal;
      line-height: .98;
    }

    .hero-copy > p:not(.eyebrow) {
      max-width: 390px;
      margin: 22px 0 28px;
      color: #625d57;
      font-size: 15px;
      line-height: 1.7;
    }

    .shop-link {
      display: inline-block;
      padding: 14px 22px;
      color: white;
      background: var(--accent);
      border: 0;
      text-decoration: none;
      font-size: 11px;
      font-weight: bold;
      letter-spacing: 1.3px;
      text-transform: uppercase;
    }
    .shop-link:hover { filter: brightness(.92); }

    .hero-image {
      min-height: 530px;
      background-position: center;
      background-size: cover;
    }

    .section {
      padding: 76px 6%;
    }

    .section-heading {
      margin-bottom: 30px;
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 16px;
    }

    .section-heading h2 {
      margin: 0;
      font-family: Georgia, serif;
      font-size: clamp(32px, 4vw, 43px);
      font-weight: normal;
    }

    .section-heading p {
      margin: 0;
      color: var(--muted);
      font-size: 13px;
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
      aspect-ratio: 4 / 5;
      background: #e9e5df;
    }

    .product-image {
      width: 100%;
      height: 100%;
      display: block;
      object-fit: cover;
      transition: transform .4s ease;
    }

    .product-card:hover .product-image { transform: scale(1.035); }

    .product-tag {
      position: absolute;
      top: 12px;
      left: 12px;
      padding: 7px 9px;
      color: var(--ink);
      background: rgba(255,255,255,.9);
      font-size: 9px;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    .product-info {
      padding: 13px 2px;
      display: flex;
      justify-content: space-between;
      gap: 10px;
    }

    .product-info h3 {
      margin: 0 0 5px;
      font-size: 13px;
      font-weight: normal;
    }

    .product-info p {
      margin: 0;
      color: var(--muted);
      font-size: 12px;
    }

    .product-price { font-size: 13px; }

    .add-button {
      width: 100%;
      padding: 11px;
      color: var(--ink);
      background: transparent;
      border: 1px solid var(--line);
      font-size: 10px;
      letter-spacing: 1px;
      text-transform: uppercase;
    }
    .add-button:hover { color: white; background: var(--ink); }

    .story {
      padding: 65px 8%;
      color: white;
      background: var(--ink);
      text-align: center;
    }

    .story .eyebrow { color: #e8a38d; }
    .story h2 {
      max-width: 680px;
      margin: 0 auto 16px;
      font-family: Georgia, serif;
      font-size: clamp(31px, 4vw, 48px);
      font-weight: normal;
    }
    .story p {
      max-width: 560px;
      margin: auto;
      color: #cbc7c0;
      font-size: 14px;
      line-height: 1.8;
    }

    footer {
      padding: 24px 6%;
      display: flex;
      justify-content: space-between;
      gap: 14px;
      color: var(--muted);
      font-size: 11px;
    }

    /* Customization panel */
    .editor-toggle {
      position: fixed;
      z-index: 20;
      right: 20px;
      bottom: 20px;
      padding: 14px 18px;
      color: white;
      background: var(--accent);
      border: 0;
      border-radius: 30px;
      box-shadow: 0 5px 20px #0002;
      font-size: 12px;
      font-weight: bold;
    }

    .editor {
      position: fixed;
      z-index: 30;
      inset: 0 0 0 auto;
      width: min(410px, 100%);
      overflow-y: auto;
      padding: 22px;
      background: white;
      box-shadow: -12px 0 40px #0002;
      transform: translateX(105%);
      transition: transform .25s ease;
    }

    .editor.open { transform: translateX(0); }

    .editor-header {
      position: sticky;
      top: -22px;
      z-index: 2;
      margin: -22px -22px 20px;
      padding: 19px 22px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: white;
      border-bottom: 1px solid var(--line);
    }

    .editor-header h2 {
      margin: 0;
      font-family: Georgia, serif;
      font-size: 23px;
      font-weight: normal;
    }

    .close-editor {
      width: 34px;
      height: 34px;
      border: 1px solid var(--line);
      border-radius: 50%;
      background: white;
      font-size: 20px;
    }

    .editor-section {
      margin-bottom: 23px;
      padding-bottom: 20px;
      border-bottom: 1px solid var(--line);
    }

    .editor-section h3 {
      margin: 0 0 14px;
      font-size: 11px;
      letter-spacing: 1.2px;
      text-transform: uppercase;
    }

    .field { margin-bottom: 12px; }
    .field label {
      display: block;
      margin-bottom: 6px;
      color: var(--muted);
      font-size: 11px;
    }

    .field input[type="text"],
    .field input[type="number"],
    .field input[type="color"] {
      width: 100%;
      min-height: 38px;
      padding: 8px 10px;
      border: 1px solid var(--line);
      border-radius: 3px;
      background: white;
    }

    .field input[type="color"] { padding: 4px; }
    .field input[type="file"] {
      width: 100%;
      color: var(--muted);
      font-size: 11px;
    }

    .product-edit {
      margin-bottom: 12px;
      padding: 12px;
      background: var(--paper);
      border: 1px solid var(--line);
    }

    .product-edit-top {
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 12px;
      font-weight: bold;
    }

    .remove-product {
      padding: 5px 8px;
      color: #a33;
      background: transparent;
      border: 1px solid #e2caca;
      font-size: 10px;
    }

    .add-product {
      width: 100%;
      padding: 11px;
      color: white;
      background: var(--ink);
      border: 0;
      font-size: 11px;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    .editor-note {
      color: var(--muted);
      font-size: 11px;
      line-height: 1.6;
    }

    @media (max-width: 780px) {
      header { padding: 0 5%; }
      nav { gap: 12px; }
      nav a { font-size: 10px; }
      .hero { grid-template-columns: 1fr; }
      .hero-copy { padding: 55px 8%; }
      .hero-image { min-height: 390px; }
      .section { padding: 55px 5%; }
      .product-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 22px 12px; }
    }

    @media (max-width: 480px) {
      header { height: auto; min-height: 70px; flex-wrap: wrap; gap: 10px; padding: 14px 5%; }
      .brand { font-size: 19px; }
      nav { order: 3; width: 100%; justify-content: space-between; padding-bottom: 3px; }
      .header-actions .pill-button { padding: 8px 11px; }
      .hero-image { min-height: 310px; }
      .section-heading { align-items: flex-start; flex-direction: column; }
      footer { flex-direction: column; }
    }
  </style>
</head>
<body>
  <div class="announcement">Free shipping on orders over $100</div>

  <header>
    <a class="brand" id="brandDisplay" href="#">THREAD & FORM</a>
    <nav>
      <a href="#shop">Shop</a>
      <a href="#story">Our Story</a>
      <a href="#footer">Contact</a>
    </nav>
    <div class="header-actions">
      <button class="pill-button" id="cartButton">Bag (<span class="cart-count">0</span>)</button>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="hero-copy">
        <p class="eyebrow" id="heroEyebrow">The new collection</p>
        <h1 id="heroTitle">Wear what feels like you.</h1>
        <p id="heroDescription">Thoughtful everyday pieces, made for wherever the day takes you. Find your new favorites in our latest collection.</p>
        <a class="shop-link" href="#shop">Shop the collection</a>
      </div>
      <div class="hero-image" id="heroImage" role="img" aria-label="Fashion collection"></div>
    </section>

    <section class="section" id="shop">
      <div class="section-heading">
        <div>
          <p class="eyebrow">Made to be worn</p>
          <h2>Shop the collection</h2>
        </div>
        <p>Easy pieces. Better days.</p>
      </div>
      <div class="product-grid" id="productGrid"></div>
    </section>

    <section class="story" id="story">
      <p class="eyebrow">A little more considered</p>
      <h2>Good clothes. Good feelings. No fuss.</h2>
      <p>We believe getting dressed should feel easy. Discover versatile pieces designed to work hard in your wardrobe and feel like you, every day.</p>
    </section>
  </main>

  <footer id="footer">
    <span id="footerBrand">THREAD & FORM</span>
    <span>Questions? hello@example.com</span>
    <span>© 2025 — Made for everyday</span>
  </footer>

  <button class="editor-toggle" id="openEditor">✦ Customize this site</button>

  <aside class="editor" id="editor" aria-label="Website customization panel">
    <div class="editor-header">
      <h2>Customize your store</h2>
      <button class="close-editor" id="closeEditor" aria-label="Close editor">×</button>
    </div>

    <section class="editor-section">
      <h3>Store details</h3>
      <div class="field">
        <label for="brandInput">Store name</label>
        <input id="brandInput" type="text" value="THREAD & FORM">
      </div>
      <div class="field">
        <label for="eyebrowInput">Small heading</label>
        <input id="eyebrowInput" type="text" value="The new collection">
      </div>
      <div class="field">
        <label for="titleInput">Main headline</label>
        <input id="titleInput" type="text" value="Wear what feels like you.">
      </div>
      <div class="field">
        <label for="descriptionInput">Headline description</label>
        <input id="descriptionInput" type="text" value="Thoughtful everyday pieces, made for wherever the day takes you. Find your new favorites in our latest collection.">
      </div>
      <div class="field">
        <label for="colorInput">Accent color</label>
        <input id="colorInput" type="color" value="#c15d43">
      </div>
      <div class="field">
        <label for="heroUpload">Change hero picture</label>
        <input id="heroUpload" type="file" accept="image/*">
      </div>
    </section>

    <section class="editor-section">
      <h3>Products</h3>
      <div id="productEditorList"></div>
      <button class="add-product" id="addProduct">+ Add a product</button>
    </section>

    <p class="editor-note">Changes appear immediately on this page. Uploaded pictures and edits are temporary and will reset when you refresh.</p>
  </aside>

  <script>
    const starterProducts = [
      {
        name: "The Everyday Shirt",
        price: 68,
        tag: "Bestseller",
        image: "https://images.unsplash.com/photo-1598033129183-c4f50c736f10?auto=format&fit=crop&w=900&q=85"
      },
      {
        name: "Soft Knit Sweater",
        price: 92,
        tag: "New",
        image: "https://images.unsplash.com/photo-1576566588028-4147f3842f27?auto=format&fit=crop&w=900&q=85"
      },
      {
        name: "Weekend Trousers",
        price: 84,
        tag: "Easy favorite",
        image: "https://images.unsplash.com/photo-1541099649105-f69ad21f3246?auto=format&fit=crop&w=900&q=85"
      },
      {
        name: "The Daily Tote",
        price: 46,
        tag: "Everyday",
        image: "https://images.unsplash.com/photo-1590874103328-eac38a683ce7?auto=format&fit=crop&w=900&q=85"
      }
    ];

    let products = starterProducts.map(product => ({ ...product }));
    let cartCount = 0;

    const grid = document.getElementById("productGrid");
    const editorList = document.getElementById("productEditorList");

    document.getElementById("heroImage").style.backgroundImage =
      'url("https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=1600&q=90")';

    function renderProducts() {
      grid.innerHTML = products.map((product, index) => `
        <article class="product-card">
          <div class="product-image-wrap">
            <img class="product-image" src="${escapeAttribute(product.image)}" alt="${escapeAttribute(product.name)}">
            ${product.tag ? `<span class="product-tag">${escapeHTML(product.tag)}</span>` : ""}
          </div>
          <div class="product-info">
            <div>
              <h3>${escapeHTML(product.name)}</h3>
              <p>Designed for everyday</p>
            </div>
            <span class="product-price">$${Number(product.price || 0).toFixed(2)}</span>
          </div>
          <button class="add-button" data-add="${index}">Add to bag</button>
        </article>
      `).join("");

      grid.querySelectorAll("[data-add]").forEach(button => {
        button.addEventListener("click", () => {
          cartCount++;
          document.querySelector(".cart-count").textContent = cartCount;
          button.textContent = "Added to bag ✓";
          setTimeout(() => button.textContent = "Add to bag", 1100);
        });
      });

      renderProductEditor();
    }

    function renderProductEditor() {
      editorList.innerHTML = products.map((product, index) => `
        <div class="product-edit">
          <div class="product-edit-top">
            <span>Product ${index + 1}</span>
            <button class="remove-product" data-remove="${index}">Remove</button>
          </div>
          <div class="field">
            <label>Product name</label>
            <input type="text" data-name="${index}" value="${escapeAttribute(product.name)}">
          </div>
          <div class="field">
            <label>Price</label>
            <input type="number" min="0" step="0.01" data-price="${index}" value="${Number(product.price)}">
          </div>
          <div class="field">
            <label>Product picture</label>
            <input type="file" accept="image/*" data-image="${index}">
          </div>
        </div>
      `).join("");

      editorList.querySelectorAll("[data-name]").forEach(input => {
        input.addEventListener("input", event => {
          const index = Number(event.target.dataset.name);
          products[index].name = event.target.value;
          renderProductCardsOnly();
        });
      });

      editorList.querySelectorAll("[data-price]").forEach(input => {
        input.addEventListener("input", event => {
          const index = Number(event.target.dataset.price);
          products[index].price = event.target.value;
          renderProductCardsOnly();
        });
      });

      editorList.querySelectorAll("[data-image]").forEach(input => {
        input.addEventListener("change", event => {
          const file = event.target.files && event.target.files[0];
          if (!file) return;
          products[Number(event.target.dataset.image)].image = URL.createObjectURL(file);
          renderProductCardsOnly();
        });
      });

      editorList.querySelectorAll("[data-remove]").forEach(button => {
        button.addEventListener("click", () => {
          products.splice(Number(button.dataset.remove), 1);
          renderProducts();
        });
      });
    }

    function renderProductCardsOnly() {
      const currentFocus = document.activeElement;
      const fieldType = currentFocus?.dataset?.name !== undefined ? "name"
        : currentFocus?.dataset?.price !== undefined ? "price" : null;
      const index = fieldType ? currentFocus.dataset[fieldType] : null;
      const cursor = currentFocus?.selectionStart;

      grid.innerHTML = products.map((product, i) => `
        <article class="product-card">
          <div class="product-image-wrap">
            <img class="product-image" src="${escapeAttribute(product.image)}" alt="${escapeAttribute(product.name)}">
            ${product.tag ? `<span class="product-tag">${escapeHTML(product.tag)}</span>` : ""}
          </div>
          <div class="product-info">
            <div><h3>${escapeHTML(product.name)}</h3><p>Designed for everyday</p></div>
            <span class="product-price">$${Number(product.price || 0).toFixed(2)}</span>
          </div>
          <button class="add-button" data-add="${i}">Add to bag</button>
        </article>
      `).join("");

      grid.querySelectorAll("[data-add]").forEach(button => {
        button.addEventListener("click", () => {
          cartCount++;
          document.querySelector(".cart-count").textContent = cartCount;
          button.textContent = "Added to bag ✓";
          setTimeout(() => button.textContent = "Add to bag", 1100);
        });
      });

      // Keep the text cursor in the editor while the preview updates.
      if (fieldType && index !== null) {
        const selector = fieldType === "name" ? `[data-name="${index}"]` : `[data-price="${index}"]`;
        const input = editorList.querySelector(selector);
        if (input) {
          input.focus();
          if (cursor !== null) input.setSelectionRange(cursor, cursor);
        }
      }
    }

    function escapeHTML(value) {
      return String(value).replace(/[&<>"']/g, character => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      })[character]);
    }

    function escapeAttribute(value) {
      return escapeHTML(value);
    }

    document.getElementById("brandInput").addEventListener("input", event => {
      document.getElementById("brandDisplay").textContent = event.target.value || "YOUR STORE";
      document.getElementById("footerBrand").textContent = event.target.value || "YOUR STORE";
    });

    document.getElementById("eyebrowInput").addEventListener("input", event => {
      document.getElementById("heroEyebrow").textContent = event.target.value;
    });

    document.getElementById("titleInput").addEventListener("input", event => {
      document.getElementById("heroTitle").textContent = event.target.value;
    });

    document.getElementById("descriptionInput").addEventListener("input", event => {
      document.getElementById("heroDescription").textContent = event.target.value;
    });

    document.getElementById("colorInput").addEventListener("input", event => {
      document.documentElement.style.setProperty("--accent", event.target.value);
    });

    document.getElementById("heroUpload").addEventListener("change", event => {
      const file = event.target.files && event.target.files[0];
      if (file) {
        document.getElementById("heroImage").style.backgroundImage =
          `url("${URL.createObjectURL(file)}")`;
      }
    });

    document.getElementById("addProduct").addEventListener("click", () => {
      products.push({
        name: "New product",
        price: 50,
        tag: "New",
        image: "https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=900&q=85"
      });
      renderProducts();
    });

    document.getElementById("openEditor").addEventListener("click", () => {
      document.getElementById("editor").classList.add("open");
    });

    document.getElementById("closeEditor").addEventListener("click", () => {
      document.getElementById("editor").classList.remove("open");
    });

    document.getElementById("cartButton").addEventListener("click", () => {
      alert(`Your bag has ${cartCount} item${cartCount === 1 ? "" : "s"}.`);
    });

    renderProducts();
  </script>
</body>
</html>
