# Personal Portfolio Website

A modern, responsive personal portfolio website built with HTML, CSS, and JavaScript. Ready for deployment on Netlify.

## Features

- 🎨 Modern and clean design
- 📱 Fully responsive (mobile, tablet, desktop)
- ✨ Smooth animations and transitions
- 🚀 Fast loading and optimized
- ♿ Accessible and semantic HTML
- 🎯 Smooth scrolling navigation
- 📧 Contact section with social links

## Sections

1. **Home/Hero** - Introduction and call-to-action
2. **About** - Personal information and technologies
3. **Skills** - Technical skills showcase
4. **Projects** - Featured projects portfolio
5. **Contact** - Get in touch section

## Technologies Used

- HTML5
- CSS3 (with CSS Variables)
- JavaScript (Vanilla JS)
- Font Awesome Icons
- Google Fonts (Poppins)

## Deployment to Netlify

### Method 1: Drag and Drop (Easiest)

1. Go to [Netlify](https://www.netlify.com/)
2. Sign up or log in
3. Drag and drop your project folder onto the Netlify dashboard
4. Your site will be live in seconds!

### Method 2: Git Integration

1. Push your code to GitHub/GitLab/Bitbucket
2. Go to Netlify and click "New site from Git"
3. Connect your repository
4. Netlify will automatically detect the build settings (no build needed for static sites)
5. Click "Deploy site"

### Method 3: Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy

# For production deployment
netlify deploy --prod
```

## Customization

### Update Personal Information

1. **Name**: Replace "Animesh" and "Animesh Bhawnani" in `index.html`
2. **Email**: Update email addresses in the contact section
3. **Social Links**: Update GitHub, LinkedIn, and other social media links
4. **Projects**: Modify project cards with your actual projects
5. **Skills**: Update skills section with your technologies

### Color Scheme

Edit CSS variables in `style.css`:

```css
:root {
    --primary-color: #00adb5;      /* Main accent color */
    --secondary-color: #222831;     /* Secondary color */
    --dark-bg: #0a192f;             /* Dark background */
    --light-bg: #f8f9fa;            /* Light background */
}
```

### Add Your Photo

Replace the placeholder icons with your actual image:

1. Add your image to the project folder
2. Update the `.image-placeholder` divs in HTML with `<img>` tags
3. Style accordingly in CSS

## File Structure

```
Personal Portfolio/
│
├── index.html      # Main HTML file
├── style.css       # Stylesheet
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available for personal use.

## Contact

For questions or suggestions, feel free to reach out!

---

**Note**: Remember to update all placeholder content (email, social links, projects) before deploying to production.

