# Khadija Mohamed - Branding & Marketing Portfolio

A modern, responsive portfolio website showcasing branding, marketing, and design work.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Portfolio Sections**:
  - Logos & Branding
  - Web Designs & Mobile App Designs
  - Presentations
  - Widgets & Games
  - Social Media

## Getting Started

Simply open `index.html` in your web browser to view the portfolio.

## Adding Your Work

To add your portfolio images:

1. Create an `images` folder in the project directory
2. Add your images to the folder
3. Replace the placeholder divs in `index.html` with `<img>` tags

Example:
```html
<!-- Replace this: -->
<div class="portfolio-image-placeholder">
    <span>Logo/Branding Image 1</span>
</div>

<!-- With this: -->
<img src="images/logo-branding-1.jpg" alt="Brand Identity Design" class="portfolio-image">
```

Then update the CSS to style the images:
```css
.portfolio-image {
    width: 100%;
    height: 300px;
    object-fit: cover;
}
```

## Customization

- **Colors**: Edit the CSS variables in `styles.css` (lines 7-14) to change the color scheme
- **Content**: Update the text in `index.html` to reflect your information
- **Fonts**: The site uses Google Fonts (Inter). You can change this in the `<head>` section of `index.html`

## Contact

- **Email**: businesskhadija18@gmail.com
- **Location**: Louisiana, USA

## Browser Support

This portfolio works on all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

