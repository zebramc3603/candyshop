# Sweet Treats - Online Candy Shop 🍭

A responsive, feature-rich online candy shop built with vanilla HTML, CSS, and JavaScript.

## Features

- **Product Catalog**: Browse a selection of delicious candies with emojis and descriptions
- **Shopping Cart**: Add, remove, and manage items in your cart
- **Persistent Storage**: Your cart is saved using localStorage
- **Checkout**: Complete and review your order
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Interactive UI**: Smooth animations and hover effects for better user experience

## Project Structure

```
CandyShop/
├── index.html           # Main HTML file
├── css/
│   └── style.css       # Styling and layout
├── js/
│   └── script.js       # Interactivity and cart logic
├── README.md           # This file
└── .github/
    └── copilot-instructions.md
```

## Technologies Used

- **HTML5**: Semantic markup for structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6)**: Vanilla JS for all interactivity
- **LocalStorage API**: For persistent cart storage

## Getting Started

1. **Open the project**: Open `index.html` in your web browser
2. **Browse candies**: Scroll through our candy selection
3. **Add to cart**: Click "Add to Cart" on any product
4. **View cart**: Click the cart button in the header to view your items
5. **Checkout**: Review your order and complete the purchase

## Features in Detail

### Product Catalog
- 8 different candy products
- Each product has an emoji icon for visual appeal
- Prices and descriptions for each item

### Shopping Cart
- Add items with custom quantities
- Increase/decrease quantities with +/- buttons
- Remove individual items
- Real-time total calculation
- Cart badge shows item count

### Cart Persistence
- Your cart is automatically saved to localStorage
- Cart items persist even after closing the browser
- Clears automatically after checkout

### Responsive Design
- Mobile-first approach
- Optimized for screens 768px and below
- Touch-friendly buttons and controls
- Flexible grid layout for products

## Customization

### Add More Products
Edit the `products` array in `js/script.js`:
```javascript
{
    id: 9,
    name: "Your Candy",
    price: 4.99,
    emoji: "🍬",
    description: "Your description here"
}
```

### Change Colors
Modify the color scheme in `css/style.css`. Main colors:
- Primary: `#667eea` (purple-blue)
- Secondary: `#764ba2` (purple)
- Accent: `#ff6b6b` (red)

### Modify Checkout Process
Update the `checkout()` function in `js/script.js` to integrate with a real payment gateway.

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## Future Enhancements

- Category filtering
- Search functionality
- Product reviews and ratings
- User authentication
- Real payment integration
- Order history
- Discount codes
- Image uploads for products

## License

MIT License - Feel free to use this project for personal or commercial purposes.

## Support

For issues or questions, please open an issue in the repository.

---

Made with ❤️ for candy lovers everywhere! 🍭
