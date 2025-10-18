# The Complete Piping Solution Website

A professional, responsive website for industrial piping and cable management solutions.

## 🌟 Features

- **Fully Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean and professional design with smooth animations
- **Dynamic Product Catalog** - Products loaded from JSON file for easy management
- **SEO Optimized** - Proper meta tags and semantic HTML structure
- **Fast Loading** - Optimized assets and minimal dependencies
- **Professional Color Scheme** - Brand color #027bc2 throughout the design

## 📁 Project Structure

```
rh/
├── index.html              # Home page
├── about.html              # About us page
├── products.html           # Products listing page
├── product_details.html    # Dynamic product details page
├── contact.html            # Contact page
├── products.json           # Product data file
├── LOGO-03.png            # Company logo
├── css/
│   └── style.css          # Main stylesheet
├── js/
│   └── script.js          # JavaScript functionality
└── assets/
    └── images/            # Product images
```

## 🚀 Getting Started

### Option 1: Direct Opening
Simply open `index.html` in your web browser.

### Option 2: Using a Local Server
For better functionality (especially for JSON loading), use a local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (if you have http-server installed)
npx http-server -p 8000

# Using PHP
php -S localhost:8000
```

Then open your browser and navigate to `http://localhost:8000`

## 📄 Pages Overview

### 1. **Home Page (index.html)**
- Hero section with call-to-action
- Why Choose Us section with infographics
- About us preview
- Featured products showcase

### 2. **About Page (about.html)**
- Company mission and vision
- Quality assurance information
- Track record and achievements
- Why choose us benefits

### 3. **Products Page (products.html)**
- Dynamic product grid loaded from JSON
- Product categories information
- Cable tray specifications table
- Filter and search capabilities (can be extended)

### 4. **Product Details Page (product_details.html)**
- Dynamic product information from URL parameter
- Product image and specifications
- Related products section
- Call-to-action for quotes

### 5. **Contact Page (contact.html)**
- Contact form with validation
- Company contact information
- Business hours
- Map placeholder (ready for Google Maps integration)

## 🎨 Customization

### Updating Colors
Edit the CSS variables in `css/style.css`:

```css
:root {
  --primary-color: #027bc2;      /* Main brand color */
  --secondary-color: #005a94;    /* Darker shade */
  --accent-color: #03a9f4;       /* Lighter accent */
}
```

### Adding Products
Edit `products.json` to add, remove, or modify products:

```json
{
  "id": 1,
  "name": "Product Name",
  "category": "Category",
  "image": "assets/images/image.jpeg",
  "description": "Product description",
  "dimension": "Specifications",
  "thickness": "Thickness values",
  "finishing": "Finish options",
  "application": "Use cases",
  "brand": "Brand name"
}
```

### Updating Contact Information
Search and replace the following placeholders across all HTML files:
- `info@kaptechsolutions.com` - Your email
- `+91-XXXXXXXXXX` - Your phone number
- `Your Address Here` - Your physical address

### Adding Google Maps
In `contact.html`, replace the map placeholder:

```html
<iframe 
  src="YOUR_GOOGLE_MAPS_EMBED_URL" 
  width="100%" 
  height="400" 
  style="border:0;" 
  allowfullscreen="" 
  loading="lazy">
</iframe>
```

## 🔧 Technical Details

### Technologies Used
- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript (ES6+)
- JSON for data management

### Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Key Features Implementation

#### Responsive Navigation
- Desktop: Horizontal menu
- Mobile: Hamburger menu with toggle

#### Dynamic Product Loading
- Products loaded asynchronously from `products.json`
- Product details page uses URL parameters
- Fallback images for missing product images

#### Form Validation
- Client-side validation on contact form
- Required field checks
- Email format validation

## 📱 Responsive Breakpoints

- **Desktop**: > 768px
- **Tablet**: 481px - 768px
- **Mobile**: < 480px

## 🎯 SEO Features

- Semantic HTML5 elements
- Meta descriptions on all pages
- Alt text for all images
- Proper heading hierarchy
- Clean URL structure

## 🔄 Future Enhancements

Potential additions:
- Product search and filter functionality
- Shopping cart integration
- Multi-language support
- Blog section
- Customer testimonials
- Live chat integration
- WhatsApp integration
- Newsletter subscription

## 📝 Content Management

To update content:

1. **Text Content**: Edit HTML files directly
2. **Products**: Update `products.json`
3. **Images**: Add to `assets/images/` and reference in JSON
4. **Styles**: Modify `css/style.css`
5. **Functionality**: Update `js/script.js`

## 🐛 Troubleshooting

### Products not loading
- Ensure you're running on a local server (not just opening HTML file)
- Check browser console for errors
- Verify `products.json` has valid JSON syntax

### Images not displaying
- Check image paths in `products.json`
- Ensure images exist in `assets/images/`
- Verify image file extensions match

### Responsive issues
- Clear browser cache
- Check viewport meta tag is present
- Test on actual devices, not just browser resize

## 📞 Support

For any questions or issues, contact:
- Email: info@kaptechsolutions.com
- Phone: +91-XXXXXXXXXX

## 📄 License

Copyright © 2025 Kaptech Solutions. All rights reserved.

