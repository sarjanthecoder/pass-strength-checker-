# 🔐 Password Strength Meter with Speedometer UI

A stunning, tech-themed password strength checker featuring an animated speedometer gauge that visually represents password security in real-time.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

### 🎯 Interactive Speedometer
- **Dynamic Needle Animation**: Smoothly rotates from left (weak) to right (strong)
- **Color-Coded Gauge**: Visual feedback with gradient colors
- **Real-Time Updates**: Instant response as you type

### 💪 Three Strength Levels

| Strength | Color | Speed | Score Range |
|----------|-------|-------|-------------|
| **Weak** | 🔴 Red | Slow | 0-39% |
| **Medium** | 🟠 Orange | Mid | 40-69% |
| **Strong** | 🟢 Green | High | 70-100% |

### ✅ Smart Password Validation
Real-time checking for:
- ✓ Minimum 8 characters
- ✓ Uppercase letters (A-Z)
- ✓ Lowercase letters (a-z)
- ✓ Numbers (0-9)
- ✓ Special characters (!@#$%^&*)

### 🎨 Modern Design
- **Cyberpunk Theme**: Neon cyan/teal color scheme
- **Glassmorphism**: Blurred backdrop effects
- **Smooth Animations**: CSS transitions and transforms
- **Responsive Layout**: Works on all devices
- **Interactive Elements**: Hover effects and glowing shadows

## 🚀 Quick Start

### Installation

1. **Download the HTML file** or copy the code
2. **Open in any modern browser** (Chrome, Firefox, Safari, Edge)
3. **No dependencies required** - Pure HTML, CSS, and JavaScript!

```bash
# Clone or download
git clone https://github.com/yourusername/password-strength-meter.git

# Open the file
cd password-strength-meter
open index.html
```

### Usage

1. Enter a password in the input field
2. Watch the speedometer needle move based on strength
3. Check the requirements list to see what's needed
4. Click the eye icon 👁️ to toggle password visibility

## 🎮 How It Works

### Password Scoring System

The strength calculation awards points for meeting criteria:

```javascript
Base Points:
- 8+ characters: 20 points
- Uppercase letters: 20 points
- Lowercase letters: 20 points
- Numbers: 20 points
- Special characters: 20 points

Bonus Points:
- 12+ characters: +10 points
- 16+ characters: +10 points

Maximum Score: 100 points
```

### Strength Thresholds

```javascript
Score < 40:  Weak (Red)
Score 40-69: Medium (Orange)
Score ≥ 70:  Strong (Green)
```

## 🛠️ Customization

### Change Colors

Edit the CSS variables in the `<style>` section:

```css
/* Weak Password */
color: #ff3333;

/* Medium Password */
color: #ffaa00;

/* Strong Password */
color: #00ff88;

/* Primary Theme Color */
color: #00f2ff;
```

### Adjust Strength Criteria

Modify the `calculateStrength()` function:

```javascript
function calculateStrength(password) {
    // Add your custom rules here
    if (password.length >= 10) score += 15;
    if (/[A-Z].*[A-Z]/.test(password)) score += 10; // Multiple uppercase
}
```

### Change Speedometer Sensitivity

Adjust rotation range in `updateMeter()`:

```javascript
// Default: -90deg to 90deg (180° range)
const rotation = -90 + (strength * 1.8);

// More sensitive: -120deg to 120deg (240° range)
const rotation = -120 + (strength * 2.4);
```

## 📱 Browser Support

| Browser | Version | Support |
|---------|---------|---------|
| Chrome | 90+ | ✅ Full |
| Firefox | 88+ | ✅ Full |
| Safari | 14+ | ✅ Full |
| Edge | 90+ | ✅ Full |

## 🎯 Use Cases

- **User Registration Forms**: Help users create secure passwords
- **Security Dashboards**: Password audit tools
- **Educational Demos**: Teach password security best practices
- **Portfolio Projects**: Showcase UI/UX skills
- **Security Training**: Interactive password security workshops

## 📋 Components Breakdown

### Navigation Bar
- Sticky positioning
- Glassmorphism effect
- Responsive menu links
- Gradient logo with glow

### Speedometer Gauge
- SVG-based circular gauge
- Animated needle with physics
- Dynamic color transitions
- Glowing effects

### Password Input
- Toggle visibility button
- Focus state animations
- Secure input field
- Real-time validation

### Requirements Checklist
- Live status updates
- Checkmark indicators
- Color-coded feedback
- Clear typography

### Footer
- Social media links
- Copyright information
- Hover animations
- Consistent branding

## 🔒 Security Notes

⚠️ **Important**: This is a client-side demonstration tool only!

- Passwords are **NOT** stored or transmitted
- All validation happens in the browser
- No data leaves your device
- For production use, always validate passwords server-side
- Never trust client-side validation alone

## 🎨 Design Philosophy

The interface follows modern web design principles:

1. **Visual Hierarchy**: Clear focus on the speedometer
2. **Progressive Disclosure**: Information revealed as needed
3. **Immediate Feedback**: Real-time validation
4. **Aesthetic Usability**: Beautiful and functional
5. **Accessibility**: High contrast ratios and clear typography

## 🚀 Performance

- **Lightweight**: < 10KB total size
- **Zero Dependencies**: No external libraries
- **Fast Rendering**: Optimized CSS animations
- **Smooth Interactions**: 60fps animations
- **Instant Load**: No HTTP requests

## 📄 License

MIT License - Feel free to use in personal and commercial projects!

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation

## 📞 Contact

- **GitHub**: [@yourusername](https://github.com/sarjanthecoder)
- **Email**: sarjan6325@gmail.com


## 🌟 Acknowledgments

- Inspired by modern cyberpunk aesthetics
- Built with passion for web security
- Designed for developers, by developers

---

**Made with 💙 by [sarjan p**

*Last Updated: October 2025*
