# ShopHub - E-Commerce Website

A modern, fully-functional e-commerce website built with HTML, CSS, and JavaScript.

## Features

✅ **Product Catalog** - Browse products with filtering and sorting
✅ **Shopping Cart** - Add/remove items and adjust quantities
✅ **Checkout System** - Complete purchase with shipping and payment
✅ **Search & Filter** - Find products by name, category, and price
✅ **Responsive Design** - Works on desktop, tablet, and mobile
✅ **Local Storage** - Cart data persists across sessions
✅ **Contact Page** - Customer support contact form

## Project Structure

```
E-commes/
├── index.html           # Home page with featured products
├── products.html        # Products catalog with filters
├── cart.html           # Shopping cart
├── checkout.html       # Checkout form
├── contact.html        # Contact page
├── styles.css          # All styling
├── app.js              # Main JavaScript functionality
├── products-data.js    # Product data and catalog
└── README.md           # This file
```

## Getting Started

### Option 1: Open in Browser
1. Navigate to the project folder
2. Right-click on `index.html`
3. Select "Open with" → Choose your browser

### Option 2: Use a Local Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (http-server package)
npx http-server
```

Then open `http://localhost:8000` in your browser.

## How to Use

### Browse Products
- Click "Shop" in navigation to view all products
- Use search box to find products
- Filter by category or price range
- Sort products by name or price

### Shopping
- Click "Add to Cart" to add products
- View cart count in navigation
- Go to "Cart" page to review items
- Adjust quantities or remove items

### Checkout
- Click "Proceed to Checkout"
- Enter shipping and payment information
- Complete purchase
- Cart will be cleared after successful order

### Contact
- Click "Contact" to reach customer support
- Fill out the contact form

## Customization

### Add More Products
Edit `products-data.js`:
```javascript
const products = [
    {
        id: 13,
        name: "Your Product",
        category: "electronics", // or "clothing", "accessories"
        price: 99.99,
        description: "Product description",
        rating: 4.5,
        reviews: 100
    },
    // ... more products
];
```

### Change Store Name
- Update `<h1>ShopHub</h1>` in all HTML files
- Update favicon and title tags
- Change brand colors in `styles.css` (`:root` variables)

### Customize Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #007bff;      /* Main brand color */
    --secondary-color: #6c757d;    /* Secondary color */
    --success-color: #28a745;      /* Success/positive */
    --danger-color: #dc3545;       /* Danger/negative */
}
```

### Add Images
Replace the emoji placeholder (📦) with actual product images:
```html
<!-- In product cards, replace: -->
<div style="font-size: 3rem;">📦</div>

<!-- With: -->
<img src="path/to/image.jpg" alt="Product name">
```

## Payment Integration

The checkout currently uses a demo system. To integrate real payments:

1. **Stripe** - Add Stripe.js to `<head>` and update `handleCheckout()` function
2. **PayPal** - Add PayPal SDK and integrate payment button
3. **Square** - Use Square's Web Payments SDK

## Database Integration

To connect a database:

1. Create a backend server (Node.js, Python, PHP, etc.)
2. Build REST APIs for:
   - GET `/api/products` - Fetch products
   - POST `/api/orders` - Create orders
   - GET `/api/orders/:id` - Fetch order details

3. Update JavaScript to call your APIs:
```javascript
// Example: Fetch products from API
fetch('/api/products')
    .then(res => res.json())
    .then(data => displayProducts(data));
```

## Features to Add

- [ ] User accounts and login
- [ ] Product reviews and ratings
- [ ] Wishlist functionality
- [ ] Multiple payment methods
- [ ] Order tracking
- [ ] Email notifications
- [ ] Admin dashboard
- [ ] Product recommendations
- [ ] Coupon/discount codes
- [ ] Newsletter signup

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## License

Free to use and modify for your projects.

## Support

For questions or issues, contact support or check the contact page in the website.

---

**Happy Selling! 🎉**
