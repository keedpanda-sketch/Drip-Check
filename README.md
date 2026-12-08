# Drip-Check:root {
  --paper: #f2f0e8;
  --ink: #11120f;
  --muted: #77786f;
  --accent: #c6ff00;
  --line: #c9c8be;
  --card: #e4e2d9;
  --radius: 0px;
  --page-width: 1440px;
  --font: "Arial Black", Impact, "Helvetica Neue", sans-serif;
}

.announcement {
  background: var(--accent);
  color: var(--ink);
  font-weight: 800;
  letter-spacing: .16em;
}

.nav {
  text-transform: uppercase;
}

.logo {
  font-style: italic;
  letter-spacing: -.11em;
}

.nav-links,
.cart-button {
  font-weight: 800;
}

.hero-image {
  background:
    linear-gradient(90deg, rgba(0,0,0,.65), rgba(0,0,0,.08) 85%),
    linear-gradient(0deg, rgba(0,0,0,.48), transparent 60%),
    url("https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=2000&q=85")
    center 43% / cover;
}

.hero h1 {
  max-width: 700px;
  font-weight: 900;
  font-style: italic;
  text-transform: uppercase;
  letter-spacing: -.09em;
  line-height: .82;
}

.eyebrow {
  font-weight: 900;
  letter-spacing: .22em;
}

.button {
  border-color: var(--accent);
  background: var(--accent);
  color: var(--ink);
  font-weight: 900;
  font-style: italic;
}

.button:hover {
  border-color: white;
  background: white;
  color: var(--ink);
}

.button-light {
  border-color: white;
  background: white;
}

.section-heading h2,
.story-copy h2,
.newsletter h2 {
  font-weight: 900;
  font-style: italic;
  text-transform: uppercase;
}

.filter-button {
  border-color: var(--ink);
  font-weight: 800;
}

.filter-button.active,
.filter-button:hover {
  border-color: var(--accent);
  background: var(--accent);
  color: var(--ink);
}

.product-image-wrap {
  background: #d8d6cc;
}

.product-image {
  filter: contrast(1.06) saturate(.88);
}

.product-tag {
  background: var(--accent);
  color: var(--ink);
  font-weight: 900;
}

.add-button {
  background: var(--ink);
  color: white;
  font-weight: 900;
}

.add-button:hover {
  background: var(--accent);
  color: var(--ink);
}

.story {
  background: var(--ink);
  color: var(--paper);
}

.story-copy p {
  color: #c4c4bb;
}

.text-link:hover {
  color: var(--accent);
}

.newsletter {
  background: var(--accent);
}

.newsletter p {
  color: #34372b;
}

.newsletter-form input {
  border-color: var(--ink);
}

.newsletter .button {
  border-color: var(--ink);
  background: var(--ink);
  color: white;
}

.newsletter .button:hover {
  background: white;
  color: var(--ink);
}
