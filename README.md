# 3D Garage

An interactive 3D car showcase application featuring BMW models. Browse and explore detailed 3D car models with smooth interactions and a modern cyan-themed interface.

## Features

- Interactive 3D car viewer with full camera controls
- Switch between multiple BMW models (M3, M2, M4, M5)
- Auto-rotating models for better viewing
- Modern UI with glassmorphism effects
- Responsive design for different screen sizes
- Smooth animations and hover effects

## Available Cars

- BMW M3 G80 2025
- BMW M2 Competition Widebody
- BMW M4 ADRO Bodykit
- BMW M5 Carbon Storm

## Technologies

- HTML5
- CSS3 (flexbox, gradients, backdrop-filter)
- JavaScript (ES6)
- Model Viewer 3.3.0 (Google's web component for 3D rendering)
- GLB/GLTF 3D model format

## Project Structure

```
g80m3/
├── index.html          # Main HTML file with inline JavaScript
├── styles.css          # All styling and animations
├── README.md           # This file
└── car/                # 3D model directory
    ├── bmw_m3_g80_2025.glb
    ├── bmw_m2_competition_grays_widebody.glb
    ├── bmw_m4_adro_bodykit.glb
    └── bmw_m5__the_carbon_storm.glb
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, but recommended)

### Installation

1. Clone or download this repository
   ```
   git clone <repository-url>
   cd g80m3
   ```

2. Serve the files using a local web server

   Using Python:
   ```
   python -m http.server 8000
   ```

   Using Node.js:
   ```
   npx http-server
   ```

   Or use VS Code Live Server extension

3. Open in browser
   - Navigate to http://localhost:8000
   - Or open index.html directly in your browser

## Usage

1. Click on any car button in the navigation area to select a model
2. Interact with the 3D model:
   - Click and drag to rotate the camera
   - Scroll to zoom in/out
   - Right-click and drag to pan (desktop)
   - Models auto-rotate when idle
3. The selected car name is displayed below the viewer

## Customization

### Changing Colors

Edit the color scheme in styles.css:
- Main accent color: #00ffff (cyan)
- Background gradient: linear-gradient(#000011, #001a2e)
- Button colors: rgba(0, 255, 255, 0.1) with rgba(0, 255, 255, 0.3) border

### Adding New Cars

1. Add your GLB/GLTF file to the car/ directory
2. Add a new button in index.html within the .car-buttons div:
   ```html
   <button class="car-btn" data-car="car/your_car.glb" data-name="Your Car Name">
       Your Car Name
   </button>
   ```

### Model Viewer Settings

Modify the model-viewer attributes in index.html:
- auto-rotate: Enable/disable auto-rotation
- camera-controls: Enable/disable camera controls
- interaction-policy: Set interaction behavior

## Browser Compatibility

- Chrome/Edge (recommended)
- Firefox
- Safari
- Internet Explorer (not supported)

## License

This project is open source and available for personal and commercial use.
