# IT Projects Portfolio

A modern, responsive website to showcase your IT projects and technical work.

## About

This is a static website built with HTML, CSS, and JavaScript, designed to be published on GitHub Pages.

## Features

- 📱 Responsive design that works on all devices
- 🎨 Clean, professional styling
- ⚡ Fast loading times (no dependencies)
- 🔍 Easy to customize
- 📝 Multiple pages (Home, Projects)

## Getting Started

### Enable GitHub Pages

1. Go to your repository settings
2. Navigate to **Pages** (in the left sidebar)
3. Under "Build and deployment", select:
   - **Source**: Deploy from a branch
   - **Branch**: `main` (or your default branch)
   - **Folder**: `/ (root)`
4. Click **Save**

Your site will be published at: `https://eggmaninfinity.github.io/IT-Projects`

### Customization

#### Edit Your Projects

Open `projects.html` and update the project cards with your own information:

```html
<article class="project-card">
    <div class="project-header">
        <h3>Your Project Name</h3>
        <span class="project-tag">Technology Category</span>
    </div>
    <p class="project-description">Your project description</p>
    <div class="project-tech">
        <span class="tech-badge">Tech 1</span>
        <span class="tech-badge">Tech 2</span>
    </div>
    <a href="#" class="project-link">Learn More →</a>
</article>
```

#### Customize Styling

Edit `css/style.css` to change:
- Colors (look for `--primary-color`, `--secondary-color`)
- Fonts
- Spacing
- Layout

#### Update Home Page

Edit `index.html` to:
- Change the hero section title and description
- Update the features section
- Modify contact information

## File Structure

```
.
├── index.html          # Home page
├── projects.html       # Projects showcase page
├── css/
│   └── style.css       # Styling for all pages
├── README.md           # This file
└── .gitignore          # Git configuration
```

## Adding More Pages

1. Create a new HTML file (e.g., `about.html`)
2. Copy the navigation structure from `index.html`
3. Update the page content
4. Add a link to the navbar in `index.html` and `projects.html`

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript (ready to be added)

## Deployment

Once GitHub Pages is enabled, your site will automatically deploy when you push changes to the `main` branch.

## Tips

- Keep descriptions concise and impactful
- Use relevant technology tags for each project
- Add links to your GitHub repositories or live demos
- Consider adding screenshots or project images
- Update your contact links (GitHub, LinkedIn, etc.)

## License

This project is open source and available under the MIT License.

## Support

For GitHub Pages documentation, visit: https://docs.github.com/en/pages
