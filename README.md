# WPForms Landing Page - Developer Challenge

**Developer:** Jin Kang

A pixel-perfect responsive landing page for WPForms "Form Pages" feature, built from Figma design specifications.

## 🚀 Features

- **Pixel-perfect design** implementation from Figma
- **Fully responsive** - works on desktop, tablet, and mobile
- **YouTube video modal** - click play button to watch demo video
- **SASS/SCSS** - organized and maintainable stylesheets
- **Gulp build system** - automated CSS compilation and minification
- **Modern markup** - semantic HTML5, no frameworks

## 📁 Project Structure

```
jinkang-awesomemotive-challenge-2/
├── assets/                 # Images, icons, and SVG files
│   ├── icons/             # Feature and UI icons
│   ├── screenshot-*.png   # Product screenshots
│   └── *.svg              # Vector graphics
├── src/
│   └── scss/
│       └── style.scss     # Main SCSS source file
├── dist/
│   └── css/
│       ├── style.css      # Compiled CSS
│       ├── style.min.css  # Minified CSS
│       └── *.map          # Source maps
├── index.html             # Main HTML page
├── package.json           # NPM dependencies
├── gulpfile.js            # Gulp build configuration
├── .gitignore            # Git ignore rules
└── README.md             # This file
```

## 🛠️ Setup & Installation

### Prerequisites

- Node.js (v14 or higher)
- NPM (comes with Node.js)

### Installation Steps

1. **Clone or download the repository**

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Build CSS from SCSS**
   ```bash
   npm run build
   ```

4. **Open the page**
   - Simply open `index.html` in your browser
   - Or use a local server (e.g., Live Server in VS Code)

## 🔧 Development

### Available Scripts

- `npm run build` - Compile SCSS to CSS (production)
- `npm run watch` - Watch SCSS files and compile on changes
- `npm run gulp` - Run Gulp default task (watch mode)
- `npm run sass` - Compile SCSS using Sass CLI with watch
- `npm run sass:build` - Compile SCSS using Sass CLI (one-time)

### Development Workflow

1. **Start watching for changes:**
   ```bash
   npm run watch
   ```

2. **Edit SCSS files** in `src/scss/style.scss`

3. **CSS will auto-compile** to `dist/css/`

4. **Refresh browser** to see changes


### Key SCSS Features

- **Variables** for consistent colors and spacing
- **Mixins** for responsive breakpoints and transitions
- **Nesting** for cleaner, more readable code
- **BEM-inspired** class naming convention

## 🎥 YouTube Video Integration

The landing page includes a custom YouTube video modal:

1. Click the **play button** on the laptop illustration
2. Modal opens with embedded YouTube video
3. Video **autoplays** when modal opens
4. Close by:
   - Clicking the **X** button
   - Clicking **outside** the video
   - Pressing **Escape** key

To change the video, edit the `youtubeVideoId` variable in `index.html`:

```javascript
const youtubeVideoId = 'IyNPe7tJEWk'; // Replace with your video ID
```

## 📱 Responsive Design

The page adapts to three main breakpoints:

- **Desktop**: 1000px max-width container
- **Tablet**: 960px and below (2-column grids)
- **Mobile**: 640px and below (single column)

### Responsive Features

- Grid layouts adjust from 3 columns → 2 columns → 1 column
- Font sizes scale down appropriately
- Buttons stack vertically on mobile
- Images resize fluidly
- Touch-friendly interactive elements

## 🎯 Design Specifications

- **Font Families**: 
  - Headings: Arvo (serif)
  - Body: Lato (sans-serif)
  - Helvetica Neue (system font fallback)
- **Primary Color**: #E27730 (Orange)
- **Backgrounds**: 
  - Light: #F8F8F8
  - White: #FFFFFF
- **Text Colors**: 
  - Primary: #444444
  - Secondary: #777777
  - Light: #AAAAAA
- **Accent Color**: #036AAB (Blue)
- **Border Color**: #DDDDDD
- **Container**: 1000px max-width
- **Border Radius**: 3-6px for various elements
- **Shadows**: Layered box-shadows for depth and elevation


## 📝 Technical Requirements Met

✅ HTML landing page from Figma design  
✅ Modern markup and styling techniques  
✅ No CSS frameworks (Bootstrap, Tailwind)  
✅ YouTube video plays on play button click  
✅ Fully responsive (desktop, tablet, mobile)  
✅ CSS written in SASS/SCSS  
✅ Source and compiled CSS included  
✅ Gulp for SASS compilation  
✅ Development resources included (package.json, .gitignore, etc.)  
✅ Developer name in folder structure  


## 📦 Deliverables

- ✅ `index.html` - Main landing page
- ✅ `src/scss/style.scss` - Source SCSS
- ✅ `dist/css/style.css` - Compiled CSS
- ✅ `dist/css/style.min.css` - Minified CSS
- ✅ `package.json` - NPM configuration
- ✅ `gulpfile.js` - Gulp build script
- ✅ `.gitignore` - Git ignore rules
- ✅ `README.md` - Documentation


## 📧 Contact

**Developer:** Jin Kang  
**Project:** AwesomeMotive Developer Challenge  


