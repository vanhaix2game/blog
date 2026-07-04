# Blog Post Skill

## Description
Create and manage blog posts for the personal blog project.

## When to Use
- Creating new blog posts
- Updating existing posts
- Managing post metadata

## Steps
1. Define post title and category
2. Create HTML structure with semantic tags
3. Add proper meta tags for SEO
4. Include featured image with lazy loading
5. Add to index.html posts section

## Template
```html
<article class="post-card">
  <div class="post-image">
    <img src="IMAGE_URL" alt="ALT_TEXT" loading="lazy">
  </div>
  <div class="post-content">
    <span class="post-category">CATEGORY</span>
    <h3><a href="POST_URL">TITLE</a></h3>
    <p>EXCERPT</p>
    <div class="post-meta">
      <span class="date">DATE</span>
      <span class="read-time">X phút đọc</span>
    </div>
  </div>
</article>
```

## Guidelines
- Follow CLAUDE.md code style
- Use Vietnamese for content
- Include reading time estimate
- Add proper alt text for images
