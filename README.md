#  Firework - Interactive Fireworks Effects Web Application

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language](https://img.shields.io/badge/Language-JavaScript-yellow.svg)](https://github.com/DaoQuan03/firework)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)]()

> A modern interactive web application that allows users to create stunning fireworks effects across the entire screen. This project combines JavaScript, HTML5 Canvas, and CSS to deliver an impressive visual experience.

##  Key Features

- **Dynamic Fireworks Effects**: Create beautiful fireworks with smooth particle effects that naturally fall with gravity
- **Mouse Interaction**: Click anywhere on the screen to generate fireworks at that location
- **Keyboard Shortcuts**: Support for hotkeys to create special effects
- **Dynamic Background Music**: Background audio integration for an immersive experience
- **Responsive Design**: Works seamlessly across all screen sizes and devices
- **Diverse Color Palette**: Fireworks effects with rich and randomized colors
- **High Performance**: Optimized Canvas rendering for smooth motion

##  Quick Start

### System Requirements
- Modern web browser (Chrome, Firefox, Safari, Edge)
- HTML5 Canvas support
- JavaScript enabled

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/DaoQuan03/firework.git
   cd firework
   ```

2. **Run the application**
   - Method 1: Open `index.html` directly in your browser
   - Method 2: Use a local server (recommended):
     ```bash
     # With Python 3
     python -m http.server 8000
     
     # Or with Node.js
     npx http-server
     ```
   - Open your browser and navigate to: `http://localhost:8000`

##  Project Structure

```
firework/
├── index.html          # Main HTML file - page layout
├── scripts.js          # JavaScript logic - fireworks and interaction handling
├── style.css           # CSS stylesheet - styling and design
├── Music.mp3           # Background music file
└── README.md           # Project documentation
```

### File Details

#### **index.html** (7.8 KB)
- HTML5 structure of the application
- Canvas element for rendering effects
- Audio tag for background music
- CSS and JavaScript links

#### **scripts.js** (71.4 KB)
- Main logic for creating and managing firework particles
- Mouse and keyboard event handling
- Animation loop (requestAnimationFrame)
- Physics calculations: gravity, velocity, collision
- Random color management

#### **style.css** (5.8 KB)
- User interface styling
- Responsive design for different devices
- CSS animations if needed
- Optimized color theme

#### **Music.mp3** (3.7 MB)
- Audio file to enhance user experience

## 🎮 How to Use

### Basic Interaction
- **Mouse Click**: Click anywhere on the screen to create fireworks at that position
- **Mouse Drag**: Drag your mouse to create fireworks trails

### Keyboard Shortcuts
- **Space**: Create fireworks at the center of the screen
- **C**: Clear all effects
- **M**: Toggle background music on/off
- **P**: Pause/Resume effects

## 🛠️ Technologies Used

| Technology | Percentage | Description |
|-----------|-----------|-------------|
| JavaScript | 84% | Core logic, event handling, animation |
| HTML | 9.2% | Page structure and layout |
| CSS | 6.8% | Styling and responsive design |

##  Customization

### Change Colors
Open `scripts.js` and find the `getRandomColor()` function to customize the color palette:
```javascript
const colors = ['#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A'];
```

### Adjust Effects
- Fireworks speed: Modify gravity and initial velocity values
- Particle quantity: Adjust the number of particles generated
- Particle duration: Change the opacity fade-out effect

### Change Background Music
Replace the `Music.mp3` file with another audio file of the same name

##  Performance

- **FPS**: Optimized for 60 FPS on most devices
- **Memory**: Efficient particle management with automatic cleanup
- **CPU**: Uses requestAnimationFrame for performance optimization

## 🌐 Live Demo

If you've enabled GitHub Pages, the application can be accessed at:
```
https://DaoQuan03.github.io/firework/
```

##  Contributing

We welcome contributions! If you'd like to improve the project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

##  Planned Improvements

- [ ] Touch support for mobile devices
- [ ] Advanced filters and effects
- [ ] Custom music file upload
- [ ] Settings UI
- [ ] Auto-demo mode
- [ ] Video export functionality
- [ ] Mobile device optimization

##  License

This project is licensed under the [MIT License](LICENSE) - see the LICENSE file for details.

##  Author Information

- **GitHub**: [@DaoQuan03](https://github.com/DaoQuan03)
- **Repository**: [firework](https://github.com/DaoQuan03/firework)

##  Support

If you encounter issues or have questions:
- Open a [GitHub Issue](https://github.com/DaoQuan03/firework/issues)
- Check existing issues for solutions
- Provide detailed error information and your environment details

##  Acknowledgments

- Thank you to everyone who uses and supports this project
- Inspiration from other interactive visualization projects

---

**Version**: 1.0.0  
**Last Updated**: 2026-03-09  
**Status**: Actively Developed

⭐ If you like this project, please give it a star!
