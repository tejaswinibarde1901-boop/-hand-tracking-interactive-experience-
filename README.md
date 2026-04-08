# 🎮 AI Gesture Playground

An experimental gesture-based interaction playground built with **MediaPipe Hands**, **Three.js**, and **Canvas API**. This project explores the future of spatial computing and gesture-controlled interfaces.

![Project Banner](https://img.shields.io/badge/Status-Portfolio%20Ready-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## 🌟 Overview

**AI Gesture Playground** is a browser-based interactive experience that lets users control a creative playground using hand gestures captured through a webcam. The system uses MediaPipe Hands for real-time hand tracking and translates gestures into six unique creative interaction modes.

**Perfect for:** UX/Product Designer portfolios, interaction design case studies, AI/ML demonstrations, and spatial computing explorations.

---

## ✨ Features

### 🎨 Six Interaction Modes

1. **Air Drawing**
   - Draw in mid-air using your index finger
   - Erase with a closed fist
   - Change colors with peace sign
   - Clear canvas with open palm
   - Smooth, glowing brush trails

2. **Shape Creator**
   - Use two hands to create dynamic shapes
   - Distance between hands determines shape type
   - Animated, glowing geometric forms
   - Real-time morphing based on hand position

3. **Particle Painter**
   - Finger movements emit glowing particles
   - Fast movement triggers particle bursts
   - Automatic color cycling
   - Gravity and physics simulation

4. **3D Object Sculpting**
   - Pinch gesture spawns 3D objects
   - Spread hands to scale objects
   - Automatic rotation animations
   - Multiple 3D geometries (cube, sphere, torus, octahedron)

5. **Gesture Cursor**
   - Point to move a virtual cursor
   - Pinch to click interactive elements
   - Hover effects on UI buttons
   - Drag and interact with floating elements

6. **AI Shape Recognition**
   - Draw shapes in the air
   - AI detects: circle, square, triangle, star
   - Real-time shape detection
   - Perfect shape overlay when recognized

### 🎯 Technical Features

- **Real-time Hand Tracking** - MediaPipe Hands with 21 landmark detection per hand
- **60 FPS Performance** - Optimized rendering pipeline
- **Gesture Recognition** - Detects 6+ distinct hand gestures
- **Particle System** - Handles thousands of particles with physics
- **3D Rendering** - Three.js integration for spatial objects
- **Modular Architecture** - Clean, separated concerns
- **Responsive Design** - Works on desktop and tablet
- **Audio Feedback** - Web Audio API for interaction sounds
- **Screenshot Export** - Capture and save creations

### 🎨 Design Philosophy

- **Futuristic Aesthetic** - Neon colors, glassmorphism UI
- **Minimal & Bold** - Clear visual hierarchy
- **Distinctive Typography** - Orbitron + Outfit fonts
- **Smooth Animations** - CSS transitions and canvas effects
- **Visual Feedback** - Every interaction has visual response

---

## 🚀 Getting Started

### Prerequisites

- Modern web browser (Chrome, Edge, Safari, Firefox)
- Webcam access
- Good lighting for hand tracking

### Installation

1. **Download the project**
   ```bash
   # Clone or download the repository
   git clone https://github.com/yourusername/ai-gesture-playground.git
   cd ai-gesture-playground
   ```

2. **Open in browser**
   ```bash
   # Simply open index.html in your browser
   # Or use a local server (recommended):
   python -m http.server 8000
   # Then navigate to http://localhost:8000
   ```

3. **Allow camera access**
   - Click "START EXPERIENCE"
   - Grant webcam permissions
   - Position yourself so both hands are visible

### Quick Start

1. Open `index.html` in your browser
2. Click "START EXPERIENCE"
3. Allow camera access
4. Show your hands to the camera
5. Try different interaction modes
6. Experiment with gestures!

---

## 📖 How to Use

### Gestures

| Gesture | Description | Used In |
|---------|-------------|---------|
| ☝️ **Pointing** | Index finger extended | Air Drawing, Cursor |
| ✊ **Fist** | All fingers closed | Erasing |
| ✌️ **Peace** | Two fingers extended | Color change |
| 🖐️ **Open Palm** | All fingers extended | Clear canvas |
| 🤏 **Pinch** | Thumb and index close | Click, Spawn objects |
| 👍 **Thumbs Up** | Thumb extended | Additional gesture |

### Mode-Specific Controls

#### Air Drawing
- **Point** to draw
- **Fist** to erase
- **Peace sign** (hold) to cycle colors
- **Open palm** (hold) to clear

#### Shape Creator
- Use **both hands**
- **Close together** → Circle
- **Medium distance** → Triangle
- **Far apart** → Rectangle/Star

#### Particle Painter
- Move fingers to **emit particles**
- **Fast movement** → Particle burst
- Colors cycle automatically

#### 3D Sculpting
- **Pinch** to spawn object
- **Spread hands** to scale
- Objects rotate automatically

#### Gesture Cursor
- **Point** to move cursor
- **Pinch** to click
- Hover over buttons to interact

#### AI Recognition
- **Draw shapes** in the air
- System recognizes: circle, square, triangle, star
- Recognized shape appears as perfect overlay

---

## 🏗️ Project Structure

```
ai-gesture-playground/
├── index.html              # Main HTML structure
├── styles.css              # Futuristic UI styles
├── main.js                 # Application orchestrator
├── README.md              # This file
└── src/
    ├── utils.js           # Utility functions
    ├── handTracking.js    # MediaPipe integration
    ├── gestureRecognition.js  # Gesture detection
    ├── particleSystem.js  # Particle engine
    ├── airDrawing.js      # Drawing mode
    ├── shapeCreator.js    # Shape generation
    ├── particlePainter.js # Particle painting
    ├── object3D.js        # 3D sculpting (Three.js)
    ├── gestureCursor.js   # Cursor interaction
    ├── aiRecognition.js   # Shape detection AI
    ├── uiController.js    # UI management
    └── soundEngine.js     # Audio feedback
```

---

## 🎨 Design Tokens

### Colors
```css
--neon-cyan: #00ffff
--neon-magenta: #ff00ff
--neon-yellow: #ffff00
--neon-green: #00ff88
--neon-pink: #ff6b6b
--neon-blue: #4d4dff
```

### Typography
- **Display:** Orbitron (900, 700, 400)
- **Body:** Outfit (600, 400, 300)

### Effects
- **Glassmorphism:** `backdrop-filter: blur(20px)`
- **Glow:** `box-shadow` with neon colors
- **Animations:** 60fps canvas rendering

---

## 🛠️ Technical Stack

| Technology | Purpose |
|------------|---------|
| **MediaPipe Hands** | Real-time hand tracking |
| **Three.js** | 3D rendering |
| **Canvas API** | 2D graphics |
| **Web Audio API** | Sound effects |
| **Vanilla JavaScript** | No heavy frameworks |
| **CSS3** | Modern styling |

---

## 🎯 Use Cases

### Portfolio
- UX/Product Designer portfolio piece
- Interaction design case study
- Creative coding showcase
- AI/ML integration example

### Education
- Teaching gesture-based interfaces
- Computer vision demonstrations
- Creative coding workshops
- HCI research

### Experimentation
- Exploring spatial computing
- Testing gesture recognition
- Prototyping AI interactions
- Creative expression tool

---

## 🚧 Future Enhancements

- [ ] **Multi-user Mode** - Collaborative gestures
- [ ] **Custom Gestures** - User-defined gesture training
- [ ] **AR Integration** - WebXR support
- [ ] **Recording Mode** - Save and replay sessions
- [ ] **Generative Art** - AI-generated backgrounds
- [ ] **Mobile Support** - Touch-based fallback
- [ ] **Accessibility** - Keyboard alternatives
- [ ] **Cloud Save** - Store creations online

---

## 📊 Performance

- **FPS:** 60 (target)
- **Latency:** < 50ms gesture detection
- **Hand Tracking:** Up to 2 hands, 21 landmarks each
- **Particles:** Up to 1000 simultaneous
- **3D Objects:** Up to 8 concurrent

---

## 🎓 Learning Resources

### MediaPipe
- [MediaPipe Hands Documentation](https://google.github.io/mediapipe/solutions/hands.html)
- [MediaPipe Hand Landmark Model](https://google.github.io/mediapipe/solutions/hands.html#hand-landmark-model)

### Three.js
- [Three.js Documentation](https://threejs.org/docs/)
- [Three.js Examples](https://threejs.org/examples/)

### Gesture Recognition
- [Building Gesture Recognition](https://www.tensorflow.org/lite/examples/gesture_classification/overview)
- [Hand Gesture Recognition Techniques](https://arxiv.org/abs/2102.02925)

---

## 🤝 Contributing

This is a portfolio project, but suggestions and improvements are welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📄 License

MIT License - Feel free to use this in your portfolio or projects!

---

## 👨‍💻 Author

**Your Name**
- Portfolio: [yourportfolio.com](https://yourportfolio.com)
- LinkedIn: [linkedin.com/in/yourname](https://linkedin.com/in/yourname)
- Twitter: [@yourhandle](https://twitter.com/yourhandle)

---

## 🙏 Acknowledgments

- **MediaPipe Team** - For the incredible hand tracking technology
- **Three.js Contributors** - For the 3D rendering library
- **Design Inspiration** - Apple Vision Pro, Minority Report, Figma

---

## 📸 Screenshots

*Add screenshots of each mode here for your portfolio*

---

## 🎬 Demo Video

*Link to demo video showcasing all modes*

---

## 💡 Tips for Best Experience

1. **Lighting** - Ensure good lighting on your hands
2. **Background** - Plain background works best
3. **Distance** - Sit 2-3 feet from camera
4. **Hands Visible** - Keep both hands in frame
5. **Movement** - Smooth, deliberate gestures work best

---

**Built with ❤️ for the future of spatial computing**
