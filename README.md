# Landmark Tax and Bookkeeping Services Website

This folder is ready to upload to GitHub and connect to Netlify.

## Files Included

- `index.html` - Homepage
- `about.html` - About page
- `services.html` - Services page
- `blog.html` - Blog listing page
- `contact.html` - Contact page with Netlify form
- `css/styles.css` - Main website styling
- `js/main.js` - Header/menu behavior
- `images/` - Logo files
- `blog/sample-post.html` - Example blog post
- `blog/post-template.html` - Copy this for future monthly posts

## How to Add a Monthly Blog Post

1. Open the `blog` folder.
2. Copy `post-template.html`.
3. Rename it using the blog topic, for example:
   `bookkeeping-tips-for-churches.html`
4. Open the renamed file and update:
   - Page title
   - Meta description
   - Blog headline
   - Published date
   - Article content
5. Open `blog.html`.
6. Copy one existing `<article class="post-card">...</article>` block.
7. Paste it into the blog grid.
8. Update the title, summary, date/category, and link to your new blog post.

## Netlify Contact Form

The contact forms are already set up with:

`data-netlify="true"`

Once the site is deployed to Netlify, form submissions should appear inside the Netlify dashboard under Forms.
