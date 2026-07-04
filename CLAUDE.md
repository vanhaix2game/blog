# Blog Project - CLAUDE.md

## Overview
Blog cá nhân đơn giản sử dụng HTML, CSS, JavaScript thuần.
Không sử dụng framework, tập trung vào performance và SEO.

## Tech Stack
- HTML5 (Semantic)
- CSS3 (Flexbox, Grid, Responsive)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter)

## Project Structure
```
blog/
├── index.html          # Trang chính
├── style.css           # Styles
├── script.js           # JavaScript
├── posts/              # Thư mục bài viết (tương lai)
├── images/             # Thư mục hình ảnh
└── README.md           # Documentation
```

## Code Style Rules
- HTML: Sử dụng semantic tags (article, section, nav, header, footer)
- CSS: BEM naming convention (block__element--modifier)
- JavaScript: ES6+ features, không var, sử dụng const/let
- Indent: 2 spaces
- Quotes: Double quotes cho HTML attributes, single quotes cho JS

## Design Principles
- Mobile-first responsive design
- Accessibility (ARIA labels, semantic HTML)
- Performance (lazy loading images, minimal dependencies)
- SEO friendly (meta tags, structured data)

## Common Commands
```bash
# Local development
python -m http.server 8000

# Deploy to GitHub Pages
git add . && git commit -m "Update" && git push
```

## Content Guidelines
- Language: Vietnamese
- Tone: Professional nhưng thân thiện
- Categories: Công nghệ, Kinh nghiệm, Tutorial

## Don'ts
- Không thêm comments unless asked
- Không sử dụng framework (React, Vue, etc.)
- Không hardcode URLs
- Không commit secrets/keys
