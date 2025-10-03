# Visibly - Modern Creator Portfolio Template

**Version:** 1.0.0  
**Author:** Visibly Team  
**License:** Regular License (see License section)

---

## 📖 Introduction

**Visibly** is a modern, minimalist portfolio website designed for creators, designers, developers, and freelancers who want to showcase their work professionally. Built with cutting-edge web technologies, Visibly offers a sleek, responsive design with an intuitive content management system that requires zero coding knowledge.

### Who is Visibly for?

- **Designers** showcasing UI/UX projects and case studies
- **Developers** presenting web and mobile applications
- **Freelancers** building their personal brand
- **Creative Professionals** sharing their portfolio and insights
- **Agencies** creating client portfolio sites

### Key Features

✨ **Modern Design** - Clean, minimalist aesthetic with professional typography  
📱 **Fully Responsive** - Perfect on desktop, tablet, and mobile devices  
🎨 **Portfolio Showcase** - Dynamic project grid with detailed case studies  
📝 **Built-in Blog** - Share insights, tutorials, and thought leadership  
📧 **Contact Form** - Professional contact page (ready for integration)  
🔧 **CMS-Lite System** - Edit content via simple JSON files - no coding required  
⚡ **Lightning Fast** - Built on React + Vite for optimal performance  
🎯 **SEO Ready** - Clean markup and meta tags for search engines

---

## 🚀 Installation & Setup

### Prerequisites

You'll need **Node.js** (version 16 or higher) installed on your computer.  
👉 [Download Node.js here](https://nodejs.org/)

### Step 1: Extract the Package

Unzip the `visibly-template.zip` file to your desired location on your computer.

### Step 2: Install Dependencies

Open your terminal/command prompt, navigate to the project folder, and run:

```bash
cd visibly-template
npm install
```

This will install all required packages (may take 1-2 minutes).

### Step 3: Start Development Server

To preview the site locally:

```bash
npm run dev
```

Your site will open at `http://localhost:5173` (or similar).  
Any changes you make will auto-refresh the browser.

### Step 4: Build for Production

When you're ready to deploy:

```bash
npm run build
```

This creates an optimized `dist` folder with all your production files.

### Step 5: Deploy to Hosting

Upload the contents of the `dist` folder to any web hosting service:

- **Netlify** (Recommended - Free tier available)
- **Vercel** (Excellent for React apps)
- **GitHub Pages**
- **Traditional hosting** (cPanel, FTP, etc.)

---

## 📂 Project Structure

```
visibly-template/
├── public/
│   ├── data/
│   │   ├── projects.json    ← Edit your portfolio projects here
│   │   ├── posts.json        ← Edit your blog posts here
│   │   └── README.md         ← CMS guide
│   └── robots.txt
├── src/
│   ├── assets/               ← Your images go here
│   ├── components/           ← Site components
│   ├── pages/                ← Page templates
│   └── index.css             ← Global styles & design tokens
├── README.md                 ← This file
└── package.json
```

---

## 🎨 Editing Portfolio Projects

### Location
`public/data/projects.json`

### Structure

Each project is an object with the following fields:

```json
{
  "id": 1,
  "title": "E-Commerce Platform",
  "tagline": "Transforming Online Shopping Experience",
  "description": "Modern, responsive web application...",
  "thumbnail": "/src/assets/project-web-design.jpg",
  "heroImage": "/src/assets/project-web-design.jpg",
  "tags": ["Web Design", "Development", "UX/UI"],
  "category": "web",
  "role": "Lead UX/UI Designer",
  "tools": ["Figma", "React", "TypeScript"],
  "timeline": "Jan 2025 – Mar 2025",
  "client": "RetailTech Solutions",
  "challenge": "The problem statement...",
  "solution": "How you solved it...",
  "process": [
    {
      "step": "Research",
      "description": "What you did in this phase",
      "image": "/src/assets/project-image.jpg"
    }
  ],
  "results": [
    {
      "metric": "45%",
      "description": "Increase in conversion rate"
    }
  ],
  "gallery": [
    "/src/assets/image1.jpg",
    "/src/assets/image2.jpg"
  ],
  "testimonial": "Client quote here...",
  "clientName": "Client Name, Title at Company"
}
```

### Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `id` | Number | Unique identifier (1, 2, 3...) |
| `title` | String | Project name |
| `tagline` | String | Short catchy description |
| `description` | String | Brief overview (1-2 sentences) |
| `thumbnail` | String | Image path for grid view |
| `heroImage` | String | Large image for detail page |
| `tags` | Array | Keywords (e.g., ["Web Design", "UX/UI"]) |
| `category` | String | "web", "apps", or "branding" |
| `role` | String | Your role in the project |
| `tools` | Array | Tools used (e.g., ["Figma", "React"]) |
| `timeline` | String | Duration (e.g., "Jan 2025 – Mar 2025") |
| `client` | String | Client name |
| `challenge` | String | The problem you solved |
| `solution` | String | Your approach |
| `process` | Array | Process steps with images |
| `results` | Array | Key metrics/outcomes |
| `gallery` | Array | Additional project images |
| `testimonial` | String | Client quote |
| `clientName` | String | Client name + title |

### How to Add a New Project

1. Open `public/data/projects.json`
2. Copy an existing project object (from `{` to `}`)
3. Paste it at the end of the array (before the final `]`)
4. Add a comma after the previous project
5. Update all fields with your new project data
6. Increment the `id` to the next number
7. Save the file
8. Refresh your browser to see changes

### Image Guidelines

- Place images in `src/assets/`
- Use descriptive filenames (e.g., `project-ecommerce-hero.jpg`)
- Recommended formats: JPG (photos), PNG (graphics), WebP (best compression)
- Optimize images before uploading (aim for < 500KB)
- Reference images as: `/src/assets/your-image.jpg`

---

## 📝 Editing Blog Posts

### Location
`public/data/posts.json`

### Structure

Each blog post is an object with these fields:

```json
{
  "id": 1,
  "title": "The Power of Minimalist Design",
  "excerpt": "Exploring how simplicity creates impact...",
  "thumbnail": "https://images.unsplash.com/...",
  "category": "Design",
  "date": "March 15, 2024",
  "readTime": "5 min read",
  "featured": true,
  "content": "<p>Full article content here...</p>"
}
```

### Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `id` | Number | Unique identifier |
| `title` | String | Article title |
| `excerpt` | String | Short summary (1-2 sentences) |
| `thumbnail` | String | Image URL or path |
| `category` | String | "Design", "Development", or "UX" |
| `date` | String | Publication date (e.g., "March 15, 2024") |
| `readTime` | String | Estimated time (e.g., "5 min read") |
| `featured` | Boolean | Show in featured section (true/false) |
| `content` | String | Full article in HTML format |

### How to Add a New Blog Post

1. Open `public/data/posts.json`
2. Copy an existing post object
3. Paste at the end of the array (before `]`)
4. Add comma after previous post
5. Update all fields with your content
6. Increment the `id`
7. Save and refresh

### Writing Content

The `content` field accepts HTML. Common tags:

```html
<p>Paragraph text here.</p>

<h2>Main Heading</h2>
<h3>Subheading</h3>

<ul>
  <li><strong>Bold item</strong> with description</li>
  <li>Another point</li>
</ul>

<blockquote>
  "A quote or callout"
</blockquote>

<a href="https://example.com">Link text</a>
```

**Tip:** Write your article in a Markdown editor first, then convert to HTML using online tools.

---

## ⚙️ Global Settings & Customization

### Updating Personal Information

**Location:** `src/pages/Index.tsx`, `src/pages/About.tsx`

- Hero section text
- About page bio
- Skills and expertise
- Professional background

### Navigation Links

**Location:** `src/components/Navigation.tsx`

The navigation automatically includes all main pages. To add/remove pages:
1. Add route in `src/App.tsx`
2. Add link in `Navigation.tsx`

### Footer Customization

**Location:** `src/components/Footer.tsx`

Update:
- Tagline text
- Social media links
- Quick links
- Contact information

### Social Media Links

Update social links in:
- `src/components/Footer.tsx`
- `src/pages/Contact.tsx`

Replace placeholder URLs with your actual profiles.

### Color Scheme

**Location:** `src/index.css`

Visibly uses CSS custom properties for theming. Update color values in the `:root` section:

```css
:root {
  --primary: 210 100% 50%;  /* Main brand color */
  --secondary: 210 40% 30%; /* Secondary accent */
  --accent: 340 80% 55%;    /* Highlight color */
  /* ... more colors */
}
```

Colors use HSL format: `hue saturation% lightness%`

### Typography

**Location:** `src/index.css` and `index.html`

- Font families are defined in `index.css`
- Google Fonts are loaded in `index.html` (head section)
- To change fonts, update the Google Fonts link and CSS variables

### Logo & Branding

1. Create your logo (SVG or PNG)
2. Place in `src/assets/`
3. Update reference in `src/components/Navigation.tsx`

---

## 🎯 Best Practices

### Content Management

✅ **Keep JSON Valid**
- Always check for missing commas
- Validate JSON at [JSONLint.com](https://jsonlint.com)
- Keep backup copies before major edits

✅ **Image Optimization**
- Compress images before uploading
- Use appropriate formats (JPG for photos, PNG for graphics)
- Aim for file sizes under 500KB
- Consider WebP for best compression

✅ **Consistent Naming**
- Use lowercase filenames
- Replace spaces with hyphens: `project-name.jpg`
- Be descriptive: `about-portrait.jpg` not `img1.jpg`

✅ **Content Writing**
- Keep project taglines under 60 characters
- Write clear, benefit-focused descriptions
- Use active voice
- Proofread before publishing

### Performance

⚡ **Fast Loading**
- Optimize all images
- Limit number of projects/posts shown initially
- Use lazy loading (built-in)

⚡ **Mobile First**
- Test on actual mobile devices
- Ensure touch targets are large enough
- Verify text is readable without zooming

### SEO

🔍 **Search Engine Optimization**
- Use descriptive page titles
- Write meaningful meta descriptions
- Include relevant keywords naturally
- Add alt text to all images

---

## 🔧 Troubleshooting

### Site Not Loading

**Problem:** Blank page or errors after changes  
**Solution:**
1. Check browser console (F12) for errors
2. Validate JSON files at JSONLint.com
3. Ensure all commas and brackets are correct
4. Restart development server (`npm run dev`)

### Images Not Showing

**Problem:** Images appear as broken links  
**Solution:**
1. Verify file path matches exactly (case-sensitive)
2. Confirm image exists in `src/assets/`
3. Check file extension (jpg vs jpeg vs png)
4. Clear browser cache (Ctrl+F5 or Cmd+Shift+R)

### Blog Posts Not Appearing

**Problem:** New blog post doesn't show  
**Solution:**
1. Validate `posts.json` syntax
2. Ensure `id` is unique
3. Check comma placement between objects
4. Hard refresh browser
5. Restart dev server

### JSON Syntax Errors

**Common Mistakes:**
- Missing comma between objects
- Extra comma after last item
- Unescaped quotes in text (use `\"` inside strings)
- Missing closing bracket `}` or `]`

**How to Fix:**
1. Copy your JSON content
2. Go to [JSONLint.com](https://jsonlint.com)
3. Paste and click "Validate"
4. Fix highlighted errors

### Build Errors

**Problem:** `npm run build` fails  
**Solution:**
1. Delete `node_modules` folder
2. Run `npm install` again
3. Try build again
4. Check for TypeScript errors in terminal

### Deployment Issues

**Problem:** Site works locally but not after deployment  
**Solution:**
1. Ensure you uploaded the entire `dist` folder
2. Check if hosting requires specific configuration
3. Verify image paths are correct
4. Clear CDN/hosting cache

---

## 🛠️ Advanced Customization

### Adding New Pages

1. Create new component in `src/pages/`
2. Add route in `src/App.tsx`:
   ```tsx
   <Route path="/your-page" element={<YourPage />} />
   ```
3. Add navigation link in `src/components/Navigation.tsx`

### Integrating Contact Form

Visibly includes a contact form UI. To make it functional:

**Option 1: Email Service (Recommended)**
- Use [Formspree](https://formspree.io)
- Use [EmailJS](https://www.emailjs.com)
- Use [Web3Forms](https://web3forms.com)

**Option 2: Backend Integration**
- Connect to your own API
- Update form handler in `src/pages/Contact.tsx`

### Adding Analytics

**Google Analytics:**
1. Get tracking ID from Google Analytics
2. Add script to `index.html` (head section)

**Other Platforms:**
- Plausible Analytics
- Fathom Analytics
- Simple Analytics

### Custom Domain

After deployment, point your domain to hosting provider:
1. Update DNS A records
2. Configure SSL certificate
3. Test thoroughly

---

## 📦 What's Included

### Files & Folders

```
✓ Fully functional React application
✓ All source code (unminified, commented)
✓ Sample portfolio projects (6 projects)
✓ Sample blog posts (6 articles)
✓ Placeholder images
✓ Complete documentation
✓ Design system & components
```

### Pages Included

- **Home** - Hero section with featured work
- **About** - Professional bio and experience
- **Projects** - Portfolio grid with filtering
- **Project Detail** - Full case study template
- **Blog** - Insights and articles feed
- **Blog Post** - Article reading page
- **Contact** - Contact form and information
- **404** - Custom error page

### Components

✓ Responsive navigation with mobile menu  
✓ Footer with social links  
✓ Project cards and grids  
✓ Blog post cards  
✓ Testimonial sections  
✓ Call-to-action banners  
✓ Loading states  
✓ Error boundaries

---

## 🎨 Design System

Visibly uses a consistent design system with:

- **Typography Scale** - Harmonious font sizes
- **Color Palette** - Professional, accessible colors
- **Spacing System** - Consistent margins and padding
- **Component Library** - Reusable UI elements
- **Responsive Breakpoints** - Mobile, tablet, desktop
- **Dark/Light Mode Ready** - Easy to implement themes

---

## 📄 Credits & License

### Technologies Used

- **React** - UI framework
- **Vite** - Build tool
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling framework
- **React Router** - Navigation
- **Lucide React** - Icon system
- **shadcn/ui** - UI components

### Image Credits

Sample images in the template are from:
- [Unsplash](https://unsplash.com) - Free stock photography

**IMPORTANT:** Replace all placeholder images with your own before publishing.

### Fonts

- System fonts (optimized for performance)
- [Google Fonts](https://fonts.google.com) - Free fonts

### Icons

- [Lucide Icons](https://lucide.dev) - Open source icon library

---

## 📜 License

### Regular License

This Regular License grants you, the purchaser, an ongoing, non-exclusive, worldwide license to make use of the Visibly template.

**You CAN:**
✅ Create one website/application for yourself or a client  
✅ Modify the template to fit your needs  
✅ Use the template for commercial projects  
✅ Keep using the template indefinitely

**You CANNOT:**
❌ Resell, redistribute, or share the template files  
❌ Create multiple websites with a single purchase  
❌ Share your access with other developers  
❌ Use the template in a product offered for sale  
❌ Extract components to create a sub-template

**Multiple Sites:** Each website requires a separate license.

For full license terms, visit: [CodeCanyon License](https://codecanyon.net/licenses/standard)

---

## 🆘 Support

### Documentation

- **Quick Start:** See Installation & Setup section above
- **Content Guide:** `public/data/README.md`
- **Video Tutorials:** [Coming soon]

### Getting Help

**Before Requesting Support:**
1. Read this documentation thoroughly
2. Check the Troubleshooting section
3. Validate your JSON files
4. Clear browser cache

**Support Channels:**
- 📧 Email: support@visibly.com (replace with actual)
- 💬 Support Portal: [Your support URL]
- ⏱️ Response Time: Within 24-48 hours (business days)

**What We Support:**
✅ Installation and setup issues  
✅ Bug fixes and technical problems  
✅ Questions about existing features  
✅ Guidance on customization

**What's Not Covered:**
❌ Custom development work  
❌ Third-party plugin issues  
❌ Hosting/server problems  
❌ Theme customization requests

### Updates

Updates are free for the lifetime of your license.

**To Update:**
1. Backup your custom content and files
2. Download latest version from CodeCanyon
3. Merge your customizations carefully

---

## 🚀 Quick Start Checklist

Ready to launch your portfolio? Follow this checklist:

### Content
- [ ] Update all text in About page (`src/pages/About.tsx`)
- [ ] Add your projects to `public/data/projects.json`
- [ ] Add your blog posts to `public/data/posts.json`
- [ ] Replace all placeholder images in `src/assets/`
- [ ] Update social media links
- [ ] Add your contact information

### Branding
- [ ] Customize color scheme in `src/index.css`
- [ ] Add your logo
- [ ] Update page titles and meta descriptions
- [ ] Verify all links work

### Technical
- [ ] Test on mobile devices
- [ ] Validate all JSON files
- [ ] Optimize all images
- [ ] Set up contact form integration
- [ ] Add analytics tracking
- [ ] Test in different browsers

### Launch
- [ ] Build production version (`npm run build`)
- [ ] Deploy to hosting
- [ ] Set up custom domain
- [ ] Test live site thoroughly
- [ ] Submit to search engines

---

## 💡 Tips for Success

### Make It Your Own
Don't just use the template as-is. Customize colors, fonts, and content to reflect your unique brand and personality.

### Quality Over Quantity
3 amazing projects are better than 10 mediocre ones. Showcase your absolute best work.

### Keep It Updated
Regularly add new projects and blog posts to show you're active and growing.

### Tell Your Story
Use the About page to connect personally. Share your journey, not just your resume.

### Performance Matters
Fast-loading sites rank better and keep visitors engaged. Optimize everything.

### Mobile First
Most visitors will view your site on mobile. Make sure it looks perfect on small screens.

---

## 📞 Final Notes

Thank you for choosing **Visibly**! We've crafted this template with care to help you create a stunning portfolio that showcases your work professionally.

If you enjoy using Visibly, we'd appreciate:
- ⭐ A rating on CodeCanyon
- 💬 Sharing your feedback
- 🔗 Showing us your finished site!

**Good luck with your portfolio!**

---

**Version History:**
- v1.0.0 (2025) - Initial release

---

*This template is not affiliated with or endorsed by any of the technologies mentioned in this documentation.*