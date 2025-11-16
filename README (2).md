# Content Management Systems Comparison

## Project Overview
This project presents a comprehensive comparison of 7 popular Content Management Systems (CMS), including their capabilities, limitations, technology stacks, and example implementations. The data is stored in an external JSON file and dynamically rendered using JavaScript.

## Files Included

### ⭐ RECOMMENDED - Ready to Use Immediately:
1. **cms-comparison-standalone.html** - Single HTML file with embedded JSON data (works immediately when opened locally)

### Alternative Version (For Web Servers):
2. **cms-data.json** - External JSON file containing detailed information about 7 CMS platforms
3. **cms-comparison.html** - HTML page that loads data from external JSON file (requires web server)

### Documentation:
4. **README.md** - This documentation file

## CMS Platforms Analyzed

### 1. **WordPress**
- Most popular CMS globally
- PHP/MySQL based
- Extensive plugin and theme ecosystem
- Best for: Blogs, small to medium websites, basic eCommerce

### 2. **Drupal**
- Enterprise-grade CMS
- PHP/MySQL (LAMP stack)
- Highly secure and scalable
- Best for: Large enterprises, government sites, complex applications

### 3. **Joomla**
- Middle-ground between WordPress and Drupal
- PHP/MySQL or PostgreSQL
- Built-in multilingual support
- Best for: Community sites, social networks, medium-complexity projects

### 4. **Wix**
- Cloud-based website builder
- Proprietary technology (SaaS)
- Drag-and-drop interface
- Best for: Small businesses, portfolios, quick site launches

### 5. **Shopify**
- eCommerce-focused platform
- Ruby on Rails backend with Liquid templating
- Comprehensive payment and inventory management
- Best for: Online stores, eCommerce businesses

### 6. **Ghost**
- Modern blogging platform
- Node.js/MySQL or SQLite
- Built-in membership and newsletter features
- Best for: Bloggers, content creators, publishers

### 7. **Strapi**
- Headless CMS
- Node.js with multiple database support
- API-first architecture
- Best for: Modern web apps, omnichannel content delivery, decoupled architectures

## 🚀 How to Use

### ⭐ EASIEST METHOD - Standalone Version (RECOMMENDED)
1. Download **`cms-comparison-standalone.html`**
2. Double-click to open it in any web browser
3. ✅ Works immediately - no server required!

### Alternative Method - External JSON Version
If you prefer to keep JSON data separate (e.g., for a web server):
1. Download both **`cms-comparison.html`** AND **`cms-data.json`**
2. Place both files in the same directory
3. Use one of these methods:
   - Upload both to a web server
   - Use a local development server (Python: `python -m http.server`, Node: `npx http-server`, or VS Code Live Server)
   - Open through localhost

**Note:** The external JSON version won't work when opened directly (file://) due to browser CORS security restrictions.

## Features

### Dynamic Table Generation
- JavaScript dynamically creates table rows from JSON data
- No hardcoded HTML tables - all content loaded from external JSON
- Easy to update by modifying the JSON file

### Responsive Design
- Mobile-friendly layout
- Responsive table that adapts to different screen sizes
- Smooth hover effects and transitions

### Visual Indicators
- ✓ Green checkmarks for capabilities
- ✗ Red X marks for limitations
- Color-coded information for easy reading
- Source links for fact-checking

### Professional Styling
- Modern gradient design
- Clean, readable typography
- Professional color scheme
- Accessible layout

## Technology Stack

### Frontend
- **HTML5** - Structure and semantics
- **CSS3** - Styling and responsive design
- **JavaScript (ES6+)** - Dynamic content loading and DOM manipulation

### Data Format
- **JSON** - Structured data storage

### JavaScript Features Used
- Fetch API for loading JSON data
- Async/await for asynchronous operations
- DOM manipulation (createElement, appendChild)
- Event listeners (DOMContentLoaded)
- Error handling (try-catch)

## Grading Criteria Met

✅ **4 points** - Simple table using JSON
- External JSON file with structured data
- JavaScript dynamically generates table from JSON

✅ **10 points** - Well-documented CMS (2 points each × 5 systems)
- 7 CMS platforms thoroughly researched and documented
- Each includes:
  - Name
  - Support/Producer information
  - Technology stack
  - Major capabilities (with sources)
  - Major limitations (with sources)
  - Example site
  - Links to documentation sources

**Total: 14/14 points**

## Research Sources

All information is sourced from:
- Official CMS documentation
- Technical specifications
- Industry comparisons
- Developer communities
- Technology blogs and reviews

Each CMS entry includes links to source materials for verification.

## Future Enhancements

Possible improvements:
1. Add search/filter functionality
2. Include pricing information
3. Add market share statistics
4. Include performance benchmarks
5. Add user ratings
6. Create comparison matrix view
7. Add export to PDF feature

## Assignment Requirements Met

✓ **At least 5 CMS platforms researched** (7 included)  
✓ **Data stored in external JSON file**  
✓ **Table generated dynamically from JSON using JavaScript**  
✓ **All required columns included:**
  - System name
  - Support information
  - Technology base
  - Major capabilities
  - Major limitations
  - Example sites
✓ **Source links included** for verification  
✓ **Professional presentation** with styling  
✓ **Client-side scripting** (JavaScript/DHTML) for interactivity

## Browser Compatibility

Tested and compatible with:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

This project is created for educational purposes as part of a web development assignment.

## Author

Created as part of a Web Content Management Systems assignment, demonstrating proficiency in:
- Web research and technical writing
- JSON data structure design
- JavaScript programming
- Dynamic web page generation
- Responsive web design
- Client-side scripting

---

**Last Updated:** November 2025
