# Web Editor with Syntax Highlighting & Code Beautifier

A powerful, lightweight web-based code editor with real-time syntax highlighting, code formatting, and live preview functionality. Perfect for web development, prototyping, and learning HTML, CSS, and JavaScript.

![Web Editor Preview](https://via.placeholder.com/800x400/0078d4/ffffff?text=Web+Editor+Preview)

## ✨ Features

### 🎨 Syntax Highlighting
- **HTML**: Tags, attributes, strings, and comments with color coding
- **CSS**: Selectors, properties, values, and `!important` declarations
- **JavaScript**: Keywords, strings, numbers, functions, operators, and comments
- **Real-time highlighting** that updates as you type
- **Scroll synchronization** between editor and highlighted text

### 🔧 Code Formatting
- **HTML Beautifier**: Proper indentation, tag hierarchy, and self-closing tag handling
- **CSS Beautifier**: Clean formatting for selectors, properties, and nested rules
- **JavaScript Beautifier**: Function declarations, brace formatting, and consistent indentation
- **One-click formatting** with dedicated buttons for each language

### 👁️ Live Preview
- **Real-time updates** as you type in any editor
- **Secure iframe rendering** with proper script execution
- **Responsive preview** that adapts to your code changes
- **No external dependencies** - everything runs in the browser

### 🎯 User Experience
- **Split-screen layout** with editors on the left, preview on the right
- **Professional code editor feel** with monospace fonts and proper spacing
- **Intuitive interface** with clearly labeled sections
- **Responsive design** that works on different screen sizes

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No additional software or dependencies required

### Installation
1. **Download or clone** the project files
2. **Open `index.html`** in your web browser
3. **Start coding!** The editor is ready to use immediately

### File Structure
```
web-editor/
├── index.html          # Main editor file
├── css/
│   └── style.css      # External styles (optional)
└── javascript/
    └── app.js         # External scripts (optional)
```

## 💻 Usage

### Basic Usage
1. **Write HTML** in the HTML Editor panel
2. **Add CSS styles** in the CSS Editor panel  
3. **Include JavaScript** in the JavaScript Editor panel
4. **View results** in the Live Preview panel in real-time

### Code Formatting
- Click **"Format HTML"** to beautify your HTML code
- Click **"Format CSS"** to clean up your CSS formatting
- Click **"Format JS"** to properly indent your JavaScript

### Example Workflow
```html
<!-- Type in HTML Editor -->
<div class="container"><h1>Hello World</h1><p>Welcome to my site</p></div>

<!-- Click "Format HTML" to get -->
<div class="container">
  <h1>Hello World</h1>
  <p>Welcome to my site</p>
</div>
```

## 🎨 Syntax Highlighting Colors

### HTML
- ![#0066cc](https://via.placeholder.com/15/0066cc/000000?text=+) **Blue Bold**: Tags (`<div>`, `<h1>`)
- ![#cc6600](https://via.placeholder.com/15/cc6600/000000?text=+) **Orange**: Attributes (`class`, `id`)
- ![#009900](https://via.placeholder.com/15/009900/000000?text=+) **Green**: Attribute values and strings
- ![#999999](https://via.placeholder.com/15/999999/000000?text=+) **Gray Italic**: Comments (`<!-- -->`)

### CSS
- ![#cc0066](https://via.placeholder.com/15/cc0066/000000?text=+) **Purple Bold**: Selectors (`.class`, `#id`)
- ![#0066cc](https://via.placeholder.com/15/0066cc/000000?text=+) **Blue**: Properties (`color`, `margin`)
- ![#009900](https://via.placeholder.com/15/009900/000000?text=+) **Green**: Values (`20px`, `#fff`)
- ![#cc0000](https://via.placeholder.com/15/cc0000/000000?text=+) **Red Bold**: `!important`
- ![#999999](https://via.placeholder.com/15/999999/000000?text=+) **Gray Italic**: Comments (`/* */`)

### JavaScript
- ![#0000cc](https://via.placeholder.com/15/0000cc/000000?text=+) **Blue Bold**: Keywords (`function`, `var`, `if`)
- ![#009900](https://via.placeholder.com/15/009900/000000?text=+) **Green**: Strings (`"text"`, `'text'`)
- ![#cc6600](https://via.placeholder.com/15/cc6600/000000?text=+) **Orange**: Numbers (`123`, `3.14`)
- ![#cc0066](https://via.placeholder.com/15/cc0066/000000?text=+) **Purple Bold**: Function names
- ![#666666](https://via.placeholder.com/15/666666/000000?text=+) **Gray**: Operators (`+`, `-`, `=`)
- ![#999999](https://via.placeholder.com/15/999999/000000?text=+) **Gray Italic**: Comments (`//`, `/* */`)

## 🔧 Technical Details

### Architecture
- **Pure HTML/CSS/JavaScript** - no external frameworks or libraries
- **Overlay technique** for syntax highlighting using positioned elements
- **Event-driven updates** for real-time preview and highlighting
- **Regex-based parsing** for lightweight syntax highlighting

### Browser Compatibility
- ✅ **Chrome** 60+
- ✅ **Firefox** 55+
- ✅ **Safari** 12+
- ✅ **Edge** 79+

### Performance
- **Lightweight**: ~15KB total file size
- **Fast rendering**: Real-time updates with minimal lag
- **Memory efficient**: No heavy dependencies or frameworks
- **Responsive**: Smooth scrolling and typing experience

## 🎯 Use Cases

### Development
- **Rapid prototyping** of web interfaces
- **Code snippets** testing and sharing
- **Learning** HTML, CSS, and JavaScript
- **Debugging** small code blocks

### Education
- **Teaching** web development concepts
- **Interactive coding** exercises
- **Live demonstrations** of code changes
- **Student practice** environment

### Professional
- **Client presentations** with live code editing
- **Code review** sessions
- **Quick mockups** and proof of concepts
- **Interview** coding challenges

## 📝 Customization

### Adding Custom Styles
Add your own CSS to enhance the editor appearance:
```css
/* Add to css/style.css */
.editor-section {
    /* Your custom styles */
}
```

### Extending Functionality
The code is modular and easy to extend:
```javascript
// Add new formatting options
function formatCustom() {
    // Your custom formatting logic
}
```

### Theme Customization
Modify the syntax highlighting colors in the CSS:
```css
.html-tag { color: your-color; }
.css-selector { color: your-color; }
.js-keyword { color: your-color; }
```

## 🤝 Contributing

Contributions are welcome! Here are some ways you can help:

### Ideas for Contributions
- 🎨 **Dark/Light theme** toggle
- 💾 **Local storage** for saving work
- 📁 **File import/export** functionality
- 🔧 **Additional formatting** options
- 🎯 **More syntax highlighting** features
- 📱 **Mobile responsiveness** improvements

### Development Setup
1. Fork the repository
2. Make your changes
3. Test thoroughly across different browsers
4. Submit a pull request with a clear description

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Inspired by popular code editors like CodePen and JSFiddle
- Built with modern web standards and best practices
- Designed for simplicity and ease of use

## 📞 Support

If you encounter any issues or have questions:
1. Check the browser console for error messages
2. Ensure you're using a modern browser
3. Verify that JavaScript is enabled
4. Try refreshing the page

---

**Happy Coding!** 🚀

Made with ❤️ for the web development community.
