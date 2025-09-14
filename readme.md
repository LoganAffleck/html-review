# HTML Mastery Final Project: Personal Digital Encyclopedia

If viewing this markdown file in VS Code, download the [Markdown Preview extension](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced). Open a preview of the doc by pressing `ctrl+k` and then `v`

## 🎯 Project Overview

You will create a comprehensive, multi-page personal website that demonstrates mastery of HTML5 fundamentals. This project simulates real-world web development scenarios and will serve as a portfolio piece showcasing your HTML expertise.
<!--  -->
**Key Challenge**: Build a fully functional, accessible website using **ONLY HTML** - no CSS or JavaScript needed at this time. We'll come back to this project and add CSS after completing that unit in FCC!

**Completed Example**: There's a "Completed Example" directory which you can explore to understand the requirements of the project so that you can have a visual of what we're making. You can right-click on the index.html and start the live server to explore the example build. It doesn't have any final resources and uses example content provided by AI. 

---

## 📁 Required Project Structure

Your project must follow this file organization style:

```
html-final-project/
├── index.html                 (Main Wikipedia-style page about you)
├── achievements.html          (Academic/personal achievements timeline)
├── multimedia-showcase.html   (Video, audio, images, and embeds)
├── data-tables.html          (Complex data presentation)
├── contact-form.html         (Comprehensive contact form)
├── thank-you.html            (Form submission confirmation)
├── site-map.html             (Navigation and accessibility hub)
└── assets/
    ├── images/
    │   ├── profile-photo.jpg
    │   ├── achievement-photo.jpg
    │   ├── gallery-image1.jpg
    │   ├── gallery-image2.jpg
    │   └── interactive-map.jpg
    ├── videos/
    │   ├── introduction-video.mp4
    │   └── demo-video.webm
    ├── audio/
    │   └── [your-chosen-audio].mp3
    └── documents/
        └── sample-document.pdf
```

**File Naming Rules:**
- All files and folders must use lowercase letters
- Use hyphens (-) instead of spaces
- Use descriptive, meaningful names

---

## 🌐 Global Requirements (Apply to ALL Pages)

### Document Structure & Metadata
Every HTML page must include standard boilerplate, which you can get by typing `!` then `Enter` into an empty `.html` file.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="[Unique 50-150 character description]">
    <meta name="author" content="[Your Name]">
    <title>[Unique, descriptive page title - 50-60 characters]</title>
</head>
```

### Required Semantic Structure
Each page must use these semantic HTML5 elements appropriately:

- `<header>` - Page header with site branding
- `<nav>` - Primary navigation (identical across all pages)
- `<main>` - Primary page content
- `<article>` - Main content articles
- `<section>` - Logical content sections
- `<aside>` - Supplementary content/sidebars
- `<footer>` - Page footer with contact info and copyright

### Navigation Requirements
- Identical navigation menu on every page using `<nav>` with `role="navigation"`
- Must be an unordered list (`<ul>`) of links
- Include links to all 6 main pages
- Use relative paths (e.g., `href="contact-form.html"`)
- Current page link should use `aria-current="page"`

### Accessibility Standards (Critical)
- **Alt Text**: Every `<img>` tag must have meaningful `alt` attributes (use `alt=""` for decorative images)
- **Form Labels**: All form controls must have associated `<label>` elements using `for` and `id` attributes
- **ARIA Attributes**: Use appropriate ARIA roles, labels, and descriptions
- **Heading Hierarchy**: Logical heading structure (h1 → h2 → h3, no skipping levels)
- **Link Purpose**: Links must be descriptive (avoid "click here")
- **Tab Order**: Logical focus order for keyboard navigation
- **Skip Links**: Include a table of contents at the top of the page to skip to different sections of the page using `#links`

### HTML Validation
- All pages must pass the [W3C HTML Validator](https://validator.w3.org/) with **zero errors**
- All pages must pass basic accessibility tests using [WAVE Web Accessibility Evaluator](https://wave.webaim.org/)

---

## 📄 Individual Page Requirements

### 1. Home Page (index.html)
**Purpose**: Wikipedia-style personal article demonstrating content structure and semantic markup.

**Required Elements:**
- `<h1>` with your full name
- Personal photo with descriptive alt text
- At least 4 content sections using `<section>` with `<h2>` headings:
  - "Early Life" or "Background"
  - "Education"
  - "Interests and Hobbies"
  - "Future Goals"

**Specific HTML Requirements:**
- **Lists**: Include both ordered (`<ol>`) and unordered (`<ul>`) lists
- **Quote**: Use `<blockquote>` with a meaningful quote and `<cite>` for attribution
- **Emphasis**: Demonstrate `<strong>`, `<em>`, and `<mark>` appropriately
- **Abbreviations**: Use `<abbr>` with `title` attribute for at least one acronym
- **Time Element**: Use `<time>` tag with `datetime` attribute for dates

**Infobox**
Create a Wikipedia-style information box at the bottom of the page containing:
- Your photo
- Key facts using description list format:
  - Born: [Date and location]
  - Education: [Current school/program]
  - Field of Study: [Your major/focus]
  - Languages: [Languages you speak]
  - Interests: [3-4 key interests]

### 2. Achievements Timeline (achievements.html)
**Purpose**: Showcase personal/academic achievements using advanced HTML structure.

**Required Elements:**
- Timeline of 5-7 achievements using nested `<article>` elements
- Each achievement must include:
  - `<h3>` for achievement title
  - `<time>` element with proper `datetime` attribute
  - `<p>` description with at least 50 words
  - Related image with descriptive alt text

**Advanced HTML Requirements:**
- **SVG Integration**: Include at least one inline SVG graphic
- **Details/Summary**: Use `<details>` and `<summary>` for expandable content
- **Progress Element**: Use `<progress>` tags to show completion levels
- **Address Element**: Include contact information using `<address>`

### 3. Multimedia Showcase (multimedia-showcase.html)
**Purpose**: Demonstrate mastery of multimedia and embedded content.

**Required Media Elements:**

**Video Section:**
- Embed `introduction-video.mp4` using `<video>` tag
- Must include `controls`, `poster` image, and fallback text
- Add captions using `<track>` element with [WebVTT file](https://www.descript.com/tools/add-vtt-to-video) 

**Audio Section:**
- Embed any MP3 audio file of your choice using `<audio>` tag (could be a favorite song, podcast clip, or personal recording)
- Include `controls` and fallback text
- Provide transcript or description in expandable `<details>` element

**External Embed Section:**
- YouTube video embed using `<iframe>` with proper `title` attribute
- Google Maps location embed using `<iframe>`
- Slide share or similar document embed

**Image Gallery:**
- At least 4 images with responsive `<picture>` elements
- Use `<figure>` and `<figcaption>` for image descriptions
- Create an interactive image map using `<map>` and `<area>` tags with at least 3 clickable regions, such as an image with multiple points of interest

### 4. Data Tables (data-tables.html)
**Purpose**: Master complex table structures and data presentation.

**Required Data Set:**
You must create a table displaying information about **"Top 10 Most Popular Programming Languages"** with the following data:

| Language | Year Created | Primary Use | Difficulty Level | Average Salary (USD) | Market Share (%) | Creator/Company |
|----------|--------------|-------------|------------------|---------------------|------------------|-----------------|
| JavaScript | 1995 | Web Development | Beginner | $75,000 | 25.2 | Brendan Eich |
| Python | 1991 | Data Science/AI | Beginner | $85,000 | 19.8 | Guido van Rossum |
| Java | 1995 | Enterprise Apps | Intermediate | $80,000 | 16.1 | Sun Microsystems |
| TypeScript | 2012 | Web Development | Intermediate | $78,000 | 12.4 | Microsoft |
| C# | 2000 | Desktop/Web Apps | Intermediate | $82,000 | 8.9 | Microsoft |
| C++ | 1985 | System Programming | Advanced | $88,000 | 7.6 | Bjarne Stroustrup |
| PHP | 1995 | Web Backend | Beginner | $65,000 | 6.2 | Rasmus Lerdorf |

**Table Requirements:**
- Use `<table>` with proper `<caption>` describing the data
- Include `<thead>`, `<tbody>`, and optionally `<tfoot>`
- Use `<th scope="col">` for column headers
- Use `<th scope="row">` for row headers (language names)
- Implement at least one `colspan` or `rowspan` for grouping related data
- Add `summary` attribute for accessibility
- Use `<colgroup>` and `<col>` elements to group related columns

**Creative Freedom:**
You may organize this data however you choose - for example:
- Group languages by difficulty level using `rowspan`
- Group columns by category (e.g., "Technical Info" and "Market Data") using `colspan`
- Add a footer row with averages or totals
- Sort the data by any column you prefer
- Add additional styling hooks with `class` attributes

**Accessibility Requirements:**
- Table must have a descriptive caption
- Use `scope` attributes appropriately for all header cells
- Include `summary` attribute describing the table structure
- Ensure complex relationships use `headers` attribute if needed

### 5. Contact Form (contact-form.html)
**Purpose**: Build a comprehensive, accessible form demonstrating all input types and validation.

**Form Structure Requirements:**
The form must use POST method, submit to thank-you.html, include data-netlify="true" attribute, and use novalidate for custom validation.

**Required Form Sections (use `<fieldset>` and `<legend>`):**

**Personal Information Fieldset:**
- First Name: text input, name="first-name", required field
- Last Name: text input, name="last-name", required field  
- Email: email input, name="email", required field with email validation
- Phone: telephone input, name="phone", optional field
- Date of Birth: date input, name="birth-date", optional field
- Website/Portfolio: URL input, name="website", optional field with URL validation

**Contact Preferences Fieldset:**
- Preferred Contact Method: radio button group, name="contact-method", required selection from:
  - Email (value="email")
  - Phone (value="phone") 
  - Text Message (value="text")
- Best Time to Contact: checkbox group, name="contact-time", multiple selections allowed from:
  - Morning 9 AM - 12 PM (value="morning")
  - Afternoon 12 PM - 5 PM (value="afternoon")
  - Evening 5 PM - 8 PM (value="evening")
  - Weekend (value="weekend")

**Inquiry Details Fieldset:**
- Subject: dropdown select, name="subject", with optgroup sections:
  - General Inquiries group:
    - Question about HTML (value="html-question")
    - Technical Support (value="tech-support")
    - Collaboration Opportunity (value="collaboration")
  - Academic group:
    - Tutoring Request (value="tutoring")
    - Study Group (value="study-group")
    - Project Partnership (value="project-partner")
- Priority Level: range slider, name="priority", minimum value 1, maximum value 5, default value 3
- Message: textarea, name="message", required field, minimum 10 characters

**Additional Form Controls:**
- File Upload: file input, name="attachment", accepts PDF, DOC, and DOCX files only
- Newsletter Signup: checkbox, name="newsletter", value="yes", optional
- Terms Agreement: checkbox, name="terms", value="agreed", required field
- Submit Button: submit button with text "Send Message"
- Reset Button: reset button with text "Clear Form"

**Form Validation & Accessibility:**
- Use `required` attribute appropriately
- Add `pattern` attribute for format validation
- Include `placeholder` text for guidance
- Use `aria-describedby` for error messages
- Associate all form controls with labels using `for` and `id`
- Group related radio buttons and checkboxes properly

### 6. Thank You Page (thank-you.html)
**Purpose**: Form submission confirmation and user experience completion.

**Required Elements:**
- Success message using `<h1>`
- Summary of submitted information (without sensitive data)
- "Return to Home" link using `<a href="index.html">`

### 7. Site Map (site-map.html)
**Purpose**: Demonstrate site structure.

**Required Elements:**
- Complete site navigation using nested `<ul>` lists
- Page descriptions using definition lists
- **Accessibility Features Section:**
  - Skip links (`<a href="#main">Skip to main content</a>`)

---

## 🎨 Content Guidelines

### Writing Requirements
- **Tone**: Professional but personable, something you could see becoming a portfolio piece.
- **Accuracy**: All personal information should be realistic but can be fictional

### Image Requirements
- **Resolution**: Minimum 800px width for main images
- **Format**: Use appropriate formats (JPEG for photos, PNG for graphics, SVG for icons, WebP for modern browsers)
- **Optimization**: Images should be web-optimized (under 500KB each)
    - **Free Optimization Tool**: Use [Squoosh.app](https://squoosh.app/) - a free web-based image optimizer by Google that can convert images to WebP, compress file sizes, and resize images while maintaining quality
- **Attribution**: If using stock photos, include proper attribution

### Video/Audio Requirements
- **Captions**: Video and audio content must include captions or transcripts

---

## 🚀 Deployment & Testing Requirements

### Pre-Deployment Checklist
1. **HTML Validation**: All pages pass W3C HTML Validator
2. **Accessibility Testing**: All pages pass WAVE evaluation
3. **Cross-Browser Testing**: Test in Chrome, Firefox, Safari, and Edge
4. **Mobile Testing**: Verify functionality on mobile devices
5. **Link Testing**: All internal and external links work correctly
6. **Form Testing**: Submit test data through your contact form

### Netlify Deployment Process

**Step 1: GitHub Setup**
1. Create a GitHub account if you don't have one
2. Create a new repository named `html-final-project`
3. Upload all your project files maintaining the folder structure
4. Ensure your main page is named `index.html`

**Step 2: Netlify Connection**
1. Create a free Netlify account
2. Connect your GitHub account to Netlify
3. Deploy your repository
4. Verify your site loads correctly at the provided URL

**Step 3: Form Activation**
1. Add `data-netlify="true"` to your form tag
2. Redeploy your site
3. Submit a test form and verify it appears in Netlify's Forms dashboard
4. Set up email notifications for form submissions


## 💡 Pro Tips for Success

### Development Best Practices
- **Test Frequently**: Validate your HTML after each major section
- **Mobile First**: Test on mobile devices throughout development
- **Backup Regularly**: Commit changes to GitHub frequently

### Common Pitfalls to Avoid
- **Missing Alt Text**: Every image needs meaningful alt text
- **Form Label Errors**: Every form control needs an associated label
- **Validation Errors**: Check for unclosed tags and proper nesting
- **Broken Links**: Test all relative paths carefully

### Accessibility Excellence
- Use heading hierarchy logically (don't skip levels)
- Ensure sufficient color contrast for text
- Test with actual screen reader software if possible

---

## 🆘 Getting Help

### Resources
- **W3C HTML Validator**: https://validator.w3.org/
- **WAVE Accessibility Evaluator**: https://wave.webaim.org/
- **MDN HTML Reference**: https://developer.mozilla.org/en-US/docs/Web/HTML
- **WebAIM Accessibility Guidelines**: https://webaim.org/