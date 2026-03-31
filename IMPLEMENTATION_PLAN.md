# Oud Salman — Salla Twilight Theme Implementation Plan

## Prerequisites (Your Side)

- [ ] Create a Salla merchant account at [salla.com](https://salla.com)
- [ ] Create a Salla Partner account at [salla.partners](https://salla.partners)
- [ ] Choose a plan (Basic @ SAR 260/mo is sufficient to start)
- [ ] Add your 6 products via Salla Dashboard (names, prices, descriptions, images)
- [ ] Configure payment methods (Mada, STC Pay, Apple Pay, Tabby)
- [ ] Set up shipping zones (Saudi cities, GCC if needed)
- [ ] Confirm store domain (e.g., oudsalman.salla.sa or custom domain)

Once done, share the following with me:
- Store URL / store ID
- Partner account access (for theme deployment)
- Any product changes (new names, prices, images, categories)

---

## Phase 1: Environment Setup (~1 hour)

### 1.1 Install Salla CLI
```bash
npm install -g @salla.sa/cli
salla login
```

### 1.2 Scaffold Twilight Theme
```bash
salla theme create oud-salman-theme
cd oud-salman-theme
```

### 1.3 Configure Tailwind
Port existing brand tokens into `tailwind.config.js`:
```js
colors: {
  brand: {
    black: '#0B0B0B',
    gold: '#C8A96A',
    white: '#EDEDED',
    dark: '#121212',
  }
},
fontFamily: {
  playfair: ['"Playfair Display"', 'serif'],
  cormorant: ['"Cormorant Garamond"', 'serif'],
}
```

### 1.4 Configure `twilight.json`
Define theme features, components, and settings (logo, colors, fonts, social links).

---

## Phase 2: Shared Components (~2 hours)

### 2.1 Header (`partials/header.twig`)
- Logo text "Oud Salman" linking to homepage
- Desktop nav: Home, Shop, Our Story, Contact
- Cart icon using Salla's built-in cart count: `{{ cart.count }}`
- Mobile hamburger menu
- Active page highlighting via Twig `{% if page.slug == 'home' %}` conditionals

### 2.2 Footer (`partials/footer.twig`)
- Logo + tagline
- Social links (pull from Salla store settings or theme settings)
- Dynamic copyright year
- Instagram + X icons

### 2.3 Shared Styles
- Move inline CSS into `assets/styles/` — compiled via Webpack
- `.btn-gold`, `.gold-line`, `.product-card`, noise overlay, fade-up animations
- All currently duplicated across 4 files — consolidate into one stylesheet

### 2.4 Shared Scripts
- Lucide icons init
- Mobile menu toggle
- Move into `assets/scripts/app.js`

---

## Phase 3: Homepage (`pages/home.twig`) (~3 hours)

### 3.1 Hero Section
- Full-width background image (configurable via theme settings)
- "Oud Salman" heading + "Curated Rare Oud" subheading
- "Discover Collection" CTA linking to shop page
- Left gradient overlay for text readability

### 3.2 Signature Selection (Dynamic)
Replace hardcoded product cards with Salla product data:
```twig
{% for product in products | slice(0, 4) %}
  <div class="product-card">
    <img src="{{ product.image.url }}" alt="{{ product.name }}" />
    <h3>{{ product.name }}</h3>
    <a href="{{ product.url }}">View Details</a>
  </div>
{% endfor %}
```
- Pull first 4 products (or a specific category/tag)
- Product images, names, links all dynamic

### 3.3 Story Preview
- Static text content (or pull from a CMS page if Salla supports it)
- Hero image reused as background
- "Read Our Story" links to story page

### 3.4 The Oud Experience
- 3-icon feature strip (Long-lasting, Deep Aroma, Carefully Selected)
- Static content, styled with existing classes

### 3.5 CTA Banner
- "Begin Your Journey with the Finest Oud"
- "Shop Now" button linking to shop

---

## Phase 4: Shop Page (`pages/shop.twig`) (~4 hours)

### 4.1 Page Header
- Background image with overlay
- "The Shop" heading

### 4.2 Category Filter (Dynamic)
Replace hardcoded filter buttons with Salla categories:
```twig
<a href="{{ store.url }}/products">All</a>
{% for category in categories %}
  <a href="{{ category.url }}">{{ category.name }}</a>
{% endfor %}
```
- Categories to create in Salla: Oud Chips, Oud Oil, Bakhoor

### 4.3 Product Grid (Dynamic)
```twig
{% for product in products %}
  <div class="product-card">
    <img src="{{ product.image.url }}" alt="{{ product.name }}" />
    <h3>{{ product.name }}</h3>
    <p>{{ product.description | truncate(80) }}</p>
    <span>{{ product.price | money }}</span>
    <salla-add-product-button product-id="{{ product.id }}">
      Add to Cart
    </salla-add-product-button>
  </div>
{% endfor %}
```
- Uses Salla's `<salla-add-product-button>` web component for real cart functionality
- Price formatted with SAR currency via `| money` filter
- Pagination if products exceed page limit

### 4.4 Product Detail Page (`pages/product.twig`)
- Currently doesn't exist in the static site — needs to be created
- Product image gallery, full description, price, options
- Add to cart with quantity selector
- Uses Salla web components for cart interaction

---

## Phase 5: Our Story Page (`pages/page.twig` or custom) (~2 hours)

### 5.1 Page Header
- Hero image background with overlay

### 5.2 Story Content
- 3 alternating text + image chapters
- **Action needed:** Replace all placeholder text with real content
- Chapter 3 needs a real image

### 5.3 Values Strip
- Authenticity, Passion, Heritage icons + descriptions
- **Action needed:** Replace placeholder descriptions

### 5.4 CTA Section
- "View Collection" linking to shop

---

## Phase 6: Contact Page (`pages/contact.twig`) (~2 hours)

### 6.1 Contact Info Cards
- WhatsApp, Email, Location, Social links
- **Action needed:** Replace placeholder contact details:
  - Real WhatsApp number: `[+966 XX XXX XXXX]`
  - Real email: `[info@oudsalman.com]`
  - Real location: `[City, Saudi Arabia]`
  - Real Instagram/X URLs

### 6.2 Contact Form
- Wrap in proper `<form>` with Salla's contact form handling
- Or integrate with a Salla app for form submissions
- Fields: First Name, Last Name, Email, Phone, Subject, Message

### 6.3 FAQ Accordion
- **Action needed:** Replace 3 placeholder Q&As with real content
- Suggested topics:
  - Shipping & delivery times
  - Authenticity guarantee
  - Returns & exchanges

---

## Phase 7: Cart & Checkout (~2 hours)

### 7.1 Cart (Salla Web Components)
- `<salla-cart-summary>` — cart sidebar/modal
- `<salla-cart-item>` — individual items
- Style with brand colors via CSS variables
- No custom code needed — Salla handles logic

### 7.2 Checkout
- Fully handled by Salla
- Style the checkout page via Salla dashboard settings (colors, logo)
- Payment methods configured in Salla: Mada, Apple Pay, STC Pay, Tabby, Visa/MC, COD

### 7.3 Order Confirmation
- Salla-generated confirmation page + email
- Customize email templates in Salla dashboard

---

## Phase 8: Polish & QA (~1 day)

### 8.1 Responsive Testing
- Mobile (375px), Tablet (768px), Desktop (1280px+)
- Test all pages, cart flow, checkout

### 8.2 Performance
- Ensure Tailwind is compiled (not CDN) — Twilight handles this via Webpack
- Optimize images (WebP where supported)
- Verify no duplicate CSS/JS

### 8.3 SEO
- Add meta descriptions to all pages
- Add OG tags (title, description, image) for social sharing
- Ensure proper heading hierarchy (h1 > h2 > h3)
- Add favicon

### 8.4 Missing Assets
- [ ] Real product images (currently only 2 images for 6 products)
- [ ] Favicon / brand icon
- [ ] OG share image

### 8.5 Arabic / RTL (Optional)
- Salla supports Arabic out of the box
- If bilingual store needed, Twilight handles RTL via dir="rtl"
- Fonts may need Arabic variants

---

## Phase 9: Launch (~2 hours)

### 9.1 Theme Publishing
```bash
salla theme publish
```
- Submit for review on Salla Theme Store (if public)
- Or install directly on your store (private theme)

### 9.2 Domain Setup
- Point custom domain to Salla (CNAME record)
- SSL handled by Salla automatically

### 9.3 Go-Live Checklist
- [ ] All products added with real images and descriptions
- [ ] Payment methods tested (place test order)
- [ ] Shipping zones configured
- [ ] Contact info is real (WhatsApp, email, address)
- [ ] Social links point to real accounts
- [ ] Story page has real content (not placeholders)
- [ ] FAQ has real answers
- [ ] Favicon uploaded
- [ ] Google Analytics / Meta Pixel connected (via Salla apps)

---

## Content You Need to Provide

| Item | Current State | Action |
|------|--------------|--------|
| Product images | 2 shared across 6 products | Need unique image per product |
| Story text (3 chapters) | Placeholder brackets | Write real brand story |
| Value descriptions | Placeholder | Write real descriptions |
| FAQ (3 questions) | Placeholder | Write real Q&A |
| WhatsApp number | `[+966 XX XXX XXXX]` | Provide real number |
| Email | `[info@oudsalman.com]` | Confirm or change |
| Location | `[City, Saudi Arabia]` | Provide real city |
| Instagram URL | `#` | Provide real link |
| X/Twitter URL | `#` | Provide real link |
| Favicon | Missing | Provide or I create from logo |

---

## Timeline Summary

| Phase | Task | Estimate |
|-------|------|----------|
| 1 | Environment setup | 1 hour |
| 2 | Shared components (header, footer, styles) | 2 hours |
| 3 | Homepage | 3 hours |
| 4 | Shop + product detail page | 4 hours |
| 5 | Our Story page | 2 hours |
| 6 | Contact page | 2 hours |
| 7 | Cart & checkout styling | 2 hours |
| 8 | Polish & QA | 4-6 hours |
| 9 | Launch | 2 hours |
| **Total** | | **~3-4 days** |

---

## File Structure (Expected)

```
oud-salman-theme/
  twilight.json              # Theme config
  tailwind.config.js         # Brand tokens
  webpack.config.js          # Build config
  assets/
    styles/
      app.css                # Main stylesheet (consolidated)
    scripts/
      app.js                 # Main JS (consolidated)
    images/
      hero.jpeg
      image1.jpeg
      image2.jpeg
  layouts/
    master.twig              # Base layout (head, body wrapper)
  partials/
    header.twig              # Nav + mobile menu
    footer.twig              # Footer
    product-card.twig        # Reusable product card component
  pages/
    home.twig                # Homepage
    shop.twig                # Product listing
    product.twig             # Single product detail (NEW)
    page.twig                # Generic page (Our Story)
    contact.twig             # Contact page
```

---

*This plan is ready to execute once you confirm your Salla account is set up.*
