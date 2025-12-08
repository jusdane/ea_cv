# CV Template

A minimalistic, Nordic-inspired CV template built with Markdown and rendered as a website.

## Features

- **Markdown-based**: Easy to update and maintain
- **Nordic minimalism**: Clean, simple design with ample whitespace
- **Web-rendered**: Beautiful HTML output with responsive design
- **Print-friendly**: Optimized for printing

## Usage

1. Edit `cv.md` with your information
2. Open `index.html` in a web browser
3. The markdown will be automatically converted and displayed

## Local Development

For local development, you may need to serve the files through a local server due to CORS restrictions when loading the markdown file:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## Customization

The design can be customized by editing the CSS variables in `index.html`:

- `--color-text`: Main text color
- `--color-text-light`: Secondary text color
- `--color-accent`: Accent color
- `--color-border`: Border color
- `--max-width`: Maximum content width
- `--spacing-unit`: Base spacing unit

## Structure

- `cv.md`: Your CV content in Markdown format
- `index.html`: HTML template with styling and markdown rendering
- `README.md`: This file

