# 🎮 EJS PULSE

<div align="center">
  <div class="ejs-banner">
    <div class="pixel-border">
      <img src="./assets/logo.png" alt="EJS Pulse Logo" class="ejs-logo">
      <div class="glow-effect"></div>
      <div class="scan-line"></div>
    </div>
    <h1 class="pixel-title">
      <span class="letter letter-1">E</span>
      <span class="letter letter-2">J</span>
      <span class="letter letter-3">S</span>
      <span class="separator">▸</span>
      <span class="letter letter-4">P</span>
      <span class="letter letter-5">U</span>
      <span class="letter letter-6">L</span>
      <span class="letter letter-7">S</span>
      <span class="letter letter-8">E</span>
    </h1>
    <div class="pixel-particles">
      <span class="px px-1">█</span>
      <span class="px px-2">▓</span>
      <span class="px px-3">▒</span>
      <span class="px px-4">░</span>
      <span class="px px-5">█</span>
      <span class="px px-6">▓</span>
      <span class="px px-7">▒</span>
      <span class="px px-8">░</span>
    </div>
  </div>
  
  <p class="tagline">⚡ Level up your EJS templating game with intelligent syntax & smart snippets ⚡</p>
  
  <div class="badges">
    <img src="https://img.shields.io/badge/VS_Code-Extension-0078D4?style=for-the-badge&logo=visual-studio-code" alt="VS Code">
    <img src="https://img.shields.io/badge/EJS-Templates-B4CA65?style=for-the-badge&logo=ejs" alt="EJS">
    <img src="https://img.shields.io/badge/License-MIT-00FF88?style=for-the-badge" alt="License">
  </div>
</div>

<style>
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap');

.ejs-banner {
  position: relative;
  padding: 40px 20px;
  background: linear-gradient(180deg, #0a0a0a 0%, #1a1a2e 100%);
  border-radius: 20px;
  margin: 20px 0;
  overflow: hidden;
}

.ejs-banner::before {
  content: '';
  position: absolute;
  top: -2px;
  left: -2px;
  right: -2px;
  bottom: -2px;
  background: linear-gradient(45deg, #00ff88, #0066ff, #ff0066, #00ff88);
  border-radius: 20px;
  z-index: -1;
  animation: borderRotate 4s linear infinite;
  background-size: 300% 300%;
}

@keyframes borderRotate {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.pixel-border {
  position: relative;
  display: inline-block;
  padding: 20px;
  background: #0a0a0a;
  box-shadow: 
    0 0 20px rgba(0, 255, 136, 0.3),
    0 0 40px rgba(0, 102, 255, 0.2),
    inset 0 0 20px rgba(0, 255, 136, 0.1);
  border: 4px solid;
  border-image: linear-gradient(45deg, #00ff88, #0066ff) 1;
  image-rendering: pixelated;
}

.ejs-logo {
  width: 180px;
  height: 180px;
  position: relative;
  z-index: 2;
  animation: logoFloat 3s ease-in-out infinite;
  filter: drop-shadow(0 0 30px #00ff88);
  image-rendering: crisp-edges;
}

@keyframes logoFloat {
  0%, 100% {
    transform: translateY(0px) scale(1);
    filter: drop-shadow(0 0 30px #00ff88);
  }
  50% {
    transform: translateY(-15px) scale(1.05);
    filter: drop-shadow(0 0 50px #0066ff);
  }
}

.glow-effect {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 200px;
  height: 200px;
  transform: translate(-50%, -50%);
  background: radial-gradient(circle, rgba(0, 255, 136, 0.3) 0%, transparent 70%);
  animation: pulse 2s ease-in-out infinite;
  z-index: 1;
}

@keyframes pulse {
  0%, 100% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.5;
  }
  50% {
    transform: translate(-50%, -50%) scale(1.3);
    opacity: 0.8;
  }
}

.scan-line {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 3px;
  background: linear-gradient(90deg, transparent, #00ff88, transparent);
  animation: scan 3s linear infinite;
  z-index: 3;
  box-shadow: 0 0 10px #00ff88;
}

@keyframes scan {
  0% { top: 0; }
  100% { top: 100%; }
}

.pixel-title {
  font-family: 'Press Start 2P', cursive;
  font-size: 2.5rem;
  margin: 30px 0 20px;
  letter-spacing: 8px;
  text-shadow: 
    0 0 10px #00ff88,
    0 0 20px #0066ff,
    4px 4px 0px #000;
  image-rendering: pixelated;
}

.letter {
  display: inline-block;
  animation: letterBounce 2s ease-in-out infinite;
  background: linear-gradient(180deg, #00ff88 0%, #0066ff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.letter-1 { animation-delay: 0s; }
.letter-2 { animation-delay: 0.1s; }
.letter-3 { animation-delay: 0.2s; }
.letter-4 { animation-delay: 0.4s; }
.letter-5 { animation-delay: 0.5s; }
.letter-6 { animation-delay: 0.6s; }
.letter-7 { animation-delay: 0.7s; }
.letter-8 { animation-delay: 0.8s; }

@keyframes letterBounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.separator {
  color: #ff0066;
  animation: blink 1s step-end infinite;
  margin: 0 10px;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

.pixel-particles {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 0;
}

.px {
  position: absolute;
  font-family: 'Press Start 2P', cursive;
  font-size: 1.5rem;
  animation: pixelFloat 4s ease-in-out infinite;
  opacity: 0.6;
}

.px-1 { top: 10%; left: 5%; color: #00ff88; animation-delay: 0s; }
.px-2 { top: 20%; right: 8%; color: #0066ff; animation-delay: 0.5s; }
.px-3 { top: 40%; left: 3%; color: #ff0066; animation-delay: 1s; }
.px-4 { top: 60%; right: 5%; color: #00ff88; animation-delay: 1.5s; }
.px-5 { top: 80%; left: 10%; color: #0066ff; animation-delay: 2s; }
.px-6 { top: 25%; right: 15%; color: #ff0066; animation-delay: 2.5s; }
.px-7 { top: 70%; left: 15%; color: #00ff88; animation-delay: 3s; }
.px-8 { top: 50%; right: 10%; color: #0066ff; animation-delay: 3.5s; }

@keyframes pixelFloat {
  0%, 100% {
    transform: translateY(0px) rotate(0deg);
    opacity: 0.3;
  }
  25% {
    transform: translateY(-20px) rotate(90deg);
    opacity: 0.7;
  }
  50% {
    transform: translateY(-40px) rotate(180deg);
    opacity: 1;
  }
  75% {
    transform: translateY(-20px) rotate(270deg);
    opacity: 0.7;
  }
}

.tagline {
  font-family: 'VT323', monospace;
  font-size: 1.5rem;
  color: #00ff88;
  text-shadow: 0 0 10px #00ff88;
  margin: 20px 0;
  animation: flicker 3s ease-in-out infinite;
}

@keyframes flicker {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.8; }
}

.badges {
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
  margin-top: 20px;
}

.badges img {
  animation: badgeFloat 2s ease-in-out infinite;
}

.badges img:nth-child(1) { animation-delay: 0s; }
.badges img:nth-child(2) { animation-delay: 0.3s; }
.badges img:nth-child(3) { animation-delay: 0.6s; }

@keyframes badgeFloat {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-5px); }
}
</style>

---

## 🎯 Features

<table>
<tr>
<td width="50%">

### 🎨 Syntax Highlighting
```ejs
<% // Execute code %>
<%= // Output escaped %>
<%- // Output unescaped %>
<%# // Comments %>
```
▸ Advanced EJS tag recognition  
▸ Full JavaScript syntax support  
▸ Nested structure handling  
▸ Smart color coding

</td>
<td width="50%">

### ⚡ Smart Snippets
```ejs
Type: ejsfor + Tab
Result: Loop structure
Type: ejsif + Tab  
Result: Conditional block
```
▸ 12+ code snippets  
▸ Context-aware suggestions  
▸ Time-saving shortcuts  
▸ Customizable behavior

</td>
</tr>
</table>

### 🚀 Developer Experience
- ✨ Full **Emmet** support within EJS templates
- 🧠 **IntelliSense** for EJS-specific syntax
- 🔍 Error detection and highlighting
- 🎯 Quick navigation between blocks
- ⚡ Optimized for large files

---

## 📦 Installation

### 🎮 From VS Code Marketplace
```bash
# Method 1: Command Palette
Ctrl+Shift+P → Extensions: Install Extensions → Search "EJS Pulse"

# Method 2: Quick Open
Ctrl+P → ext install codewithevilxd.ejs-pulse
```

### 🛠️ Manual Installation
```bash
git clone https://github.com/codewithevilxd/ejs-pulse.git
cd ejs-pulse
npm install
npm run package
code --install-extension ejs-pulse-1.0.0.vsix
```

---

## ⚙️ Configuration

Add to your `settings.json`:

```json
{
  "files.associations": {
    "*.ejs": "html"
  },
  "emmet.includeLanguages": {
    "ejs": "html"
  },
  "[ejs]": {
    "editor.defaultFormatter": "vscode.html-language-features",
    "editor.formatOnSave": true
  }
}
```

---

## 📚 Snippets Reference

| Prefix | Trigger | Output |
|--------|---------|--------|
| 🎯 `ejs` | Basic execution | `<% code %>` |
| 📤 `ejsout` | Escaped output | `<%= value %>` |
| 🔓 `ejsesc` | Unescaped output | `<%- html %>` |
| 💬 `ejscom` | Comment | `<%# comment %>` |
| 📥 `ejsinc` | Include template | `<%- include('file') %>` |
| 🔁 `ejsfor` | For loop | `<% for(let i = 0; i < n; i++) { %>` |
| 🔄 `ejseach` | forEach loop | `<% items.forEach(item => { %>` |
| ➡️ `ejsforof` | for...of loop | `<% for(const item of items) { %>` |
| 🔑 `ejsforin` | for...in loop | `<% for(const key in object) { %>` |
| ❓ `ejsif` | If statement | `<% if(condition) { %>` |
| ⚡ `ejsifelse` | If-else block | `<% if(cond) { %> ... <% } else { %>` |
| 🎲 `ejster` | Ternary operator | `<%= condition ? true : false %>` |

---

## 💡 Usage Examples

### 🎮 Basic Template
```ejs
<!DOCTYPE html>
<html lang="en">
<head>
    <title><%= title %></title>
</head>
<body>
    <header>
        <h1>Welcome, <%= user.name %>! 🎉</h1>
        <p>Level: <%= user.level %></p>
    </header>

    <% if(user.posts.length > 0) { %>
        <section class="posts">
            <h2>Your Posts (%= user.posts.length %):</h2>
            <ul>
            <% user.posts.forEach(post => { %>
                <li>
                    <h3><%= post.title %></h3>
                    <p><%- post.content %></p>
                </li>
            <% }) %>
            </ul>
        </section>
    <% } else { %>
        <div class="empty-state">
            <p>No posts yet 📝</p>
            <a href="/create">Create your first post!</a>
        </div>
    <% } %>
</body>
</html>
```

### 🔄 Loop Examples
```ejs
<!-- ⚡ Traditional for loop -->
<div class="products-grid">
<% for(let i = 0; i < products.length; i++) { %>
    <div class="product-card">
        <h3><%= products[i].name %></h3>
        <p class="price">$<%= products[i].price %></p>
        <span class="badge">Item #<%= i + 1 %></span>
    </div>
<% } %>
</div>

<!-- 🎯 forEach loop -->
<div class="products-list">
<% products.forEach((product, index) => { %>
    <article class="product">
        <h3><%= product.name %></h3>
        <p><%= product.description %></p>
        <span class="price">$<%= product.price %></span>
    </article>
<% }) %>
</div>

<!-- ✨ for...of loop -->
<% for(const product of products) { %>
    <div class="product-minimal">
        <%= product.name %> - $<%= product.price %>
    </div>
<% } %>
```

### 🎲 Conditional Rendering
```ejs
<!-- Ternary operator -->
<p class="status">
    Status: <%= user.isActive ? '🟢 Online' : '🔴 Offline' %>
</p>

<!-- If-else statement -->
<% if(user.role === 'admin') { %>
    <button class="admin-panel">⚙️ Admin Dashboard</button>
<% } else if(user.role === 'moderator') { %>
    <button class="mod-panel">🛡️ Moderator Tools</button>
<% } else { %>
    <button class="user-panel">👤 User Profile</button>
<% } %>
```

---

## 🔗 Resources

- 📖 [Official EJS Documentation](https://ejs.co/)
- 💻 [EJS GitHub Repository](https://github.com/mde/ejs)
- 🎓 [Template Engine Guide](https://strongloop.com/strongblog/compare-javascript-templates-jade-handlebars-dustjs-and-more/)

---

## 🤝 Contributing

We'd love your help making EJS Pulse even better!

```bash
# Fork the repository
# Create your feature branch
git checkout -b feature/AmazingFeature

# Commit your changes
git commit -m 'Add some AmazingFeature'

# Push to the branch
git push origin feature/AmazingFeature

# Open a Pull Request
```

**Ways to contribute:**
- 🐛 Report bugs and issues
- 💡 Suggest new features
- 🔧 Submit pull requests
- 📚 Improve documentation

---

## 💬 Support

<div align="center">

**Need help? We're here for you!**

[![Issues](https://img.shields.io/badge/🐛_Report_Bug-GitHub_Issues-red?style=for-the-badge)](https://github.com/codewithevilxd/ejs-pulse/issues)
[![Discussions](https://img.shields.io/badge/💬_Get_Help-Discussions-blue?style=for-the-badge)](https://github.com/codewithevilxd/ejs-pulse/discussions)

</div>

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

### 🎮 Made with 💚 by developers, for developers

**Star ⭐ this repo if you find it useful!**

[![GitHub Stars](https://img.shields.io/github/stars/codewithevilxd/ejs-pulse?style=social)](https://github.com/codewithevilxd/ejs-pulse)
[![GitHub Forks](https://img.shields.io/github/forks/codewithevilxd/ejs-pulse?style=social)](https://github.com/codewithevilxd/ejs-pulse/fork)

</div>