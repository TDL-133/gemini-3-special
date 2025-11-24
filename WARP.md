# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a static newsletter website about Google Gemini 3's launch, deployed via GitHub Pages. The entire content is a single-file HTML document with embedded CSS styling, presenting a French-language newsletter analyzing Gemini 3's impact on the AI industry.

**Live Site:** https://tdl-133.github.io/gemini-3-special/

## Repository Structure

```
gemini-3-special/
├── index.html    # Complete newsletter with embedded CSS (single-page application)
└── README.md     # Project documentation
```

## Key Architecture Points

### Single-File Design
The entire website is contained in `index.html` with:
- Embedded CSS in `<style>` tags (no external stylesheets)
- No JavaScript dependencies
- Fully self-contained HTML document
- Responsive design using CSS Grid and media queries

### Content Organization in HTML
The HTML follows a clear sectional structure:
1. **Header**: Title, subtitle, date (lines 53-58)
2. **Hero**: Main headline and introduction (lines 60-63)
3. **Sections**: Content blocks with `.section` class
4. **Performance Stats**: Grid layout with `.stats` class
5. **Quotes**: Styled with `.quote` class and border-left accent
6. **Impact Cards**: `.impact-grid` with responsive cards
7. **Footer**: Sources and credits

### Styling System
- **Color Palette**: Google-inspired blues (#4285f4), professional grays
- **Typography**: System fonts with -apple-system fallback stack
- **Layout**: Max-width container (48rem) with centered content
- **Responsive**: Mobile breakpoint at 768px

## Development Commands

### Viewing Changes Locally
```bash
# Open in default browser
open index.html

# Or serve with Python
python3 -m http.server 8000
# Then visit http://localhost:8000
```

### Version Control
```bash
# Standard git workflow
git add index.html README.md
git commit -m "Update: [description]"
git push origin main

# Check current status
git status
```

### Deployment
**Automatic**: Any push to `main` branch automatically deploys to GitHub Pages
- No build process required
- Changes are live within 1-2 minutes
- Deployment URL: https://tdl-133.github.io/gemini-3-special/

## Content Update Workflow

When updating content in `index.html`:

1. **Preserve structure**: Maintain the existing class hierarchy
2. **Update dates**: Change date references in both header (line 57) and footer (line 288)
3. **Maintain styling consistency**: Use existing CSS classes rather than inline styles
4. **Test responsiveness**: Verify mobile layout by resizing browser window
5. **Validate links**: Ensure all external links in footer are functional

### Key CSS Classes to Use
- `.section` + `.section-title`: For main content blocks
- `.highlight-box`: For callouts and important information
- `.stats` + `.stat`: For numerical data in grid format
- `.quote` + `.quote-author`: For attributed quotations
- `.benchmark-list`: For performance metrics lists
- `.impact-grid` + `.impact-card`: For feature/impact highlights

## Deployment Verification

After pushing changes:
```bash
# Check GitHub Pages status
gh api repos/TDL-133/gemini-3-special/pages

# Or visit Actions tab on GitHub to monitor deployment
```

## Language and Content Notes

- Content language: **French**
- Target audience: Technical professionals interested in AI developments
- Content focus: Analysis of Google Gemini 3 launch, industry reactions, performance benchmarks
- Design aesthetic: Clean, professional, newsletter-style with Google branding influence

## Browser Compatibility

The site uses modern CSS features but maintains broad compatibility:
- CSS Grid (supported in all modern browsers)
- System fonts with fallback stack
- No JavaScript dependencies = no compatibility issues
- Tested for: Chrome, Safari, Firefox, Edge

## File Modification Pattern

When editing `index.html`:
1. Always update the README.md if changing deployment info or major content structure
2. Update both documents according to user preference for documentation
3. Test locally before pushing to production (since it auto-deploys)
4. Keep the single-file architecture—do not split into multiple files without updating deployment strategy
