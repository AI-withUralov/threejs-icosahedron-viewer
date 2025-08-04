🧊 Icosahedron Wireframe with OrbitControls – Three.js
This project renders a 3D icosahedron geometry using Three.js, with both solid and wireframe views combined. It includes interactive camera controls via OrbitControls and lighting effects to enhance the 3D visualization.

✨ Features
✅ Responsive WebGL canvas

✅ Flat-shaded IcosahedronGeometry with wireframe overlay

✅ Interactive orbit controls with damping

✅ Hemisphere lighting for realistic shading

🛠️ Tech Stack
Three.js

JavaScript (ES6 Modules)

WebGL Renderer

OrbitControls (from jsm module)

📁 File Structure

project-root/
├── index.html # Load and display the scene
├── main.js # The Three.js logic (this file)
├── /jsm/controls/ # OrbitControls module (ESM version)
🔍 Description
The scene includes:

A PerspectiveCamera positioned along the z-axis.

A Scene with:

MeshStandardMaterial for the icosahedron

A white wireframe overlay slightly scaled up

A HemisphereLight for ambient and directional lighting

OrbitControls to allow users to pan, zoom, and rotate the camera.

A smooth animation loop with requestAnimationFrame.

🔧 How to Run
Make sure you have a local server (e.g., VSCode Live Server or Python's http.server) because ES modules don't work via file://.

Clone or download the project.

Serve index.html via local server.

Open your browser and interact with the 3D object!

📸 Preview

<img width="2156" height="1460" alt="image" src="https://github.com/user-attachments/assets/532c5a88-e25b-4314-b1e5-0db66d18d2a9" />


📦 Dependencies
Make sure to use the correct OrbitControls.js from the Three.js examples directory under jsm/controls/.

You can get it from:
https://github.com/AI-withUralov/threejs-icosahedron-viewer

📄 License
MIT License
