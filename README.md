# HeatMoRe SCADA Interface Prototype

This repository contains the interactive frontend prototype for the **HeatMoRe SCADA System**. It was built to demonstrate the user interface, navigation flows, and layout for multi-furnace monitoring, control, and analytics.

## 🚀 Live Demo
This project is designed to be easily deployed on static hosting platforms like **Netlify**, Vercel, or GitHub Pages.

### Netlify Deployment Instructions:
1. Connect your Netlify account to this GitHub repository.
2. Leave the **Build Command** blank (it's a static HTML site).
3. Set the **Publish Directory** to the root (`/`) or leave it blank.
4. Click **Deploy Site**.

## 🛠️ Technologies Used
* **HTML5**: Semantic and accessible structure.
* **Tailwind CSS**: Utility-first styling (via CDN) for rapid UI development, theming, and responsive design.
* **Vanilla JavaScript**: Lightweight interactions, real-time clock updates, and dynamic UI elements.
* **Google Fonts & Material Symbols**: Typography (IBM Plex Sans) and standardized iconography.

## 📁 Repository Structure
* `index.html`: Main entry point (auto-redirects to the Overview dashboard).
* `overview.html`: Global multi-furnace monitoring dashboard.
* `live_monitor.html`: Detailed real-time monitoring interface.
* `control.html`: Furnace operation and configuration screen.
* `recipes.html`: Recipe loading and batch parameter management.
* `live_trend.html`: Historical and live data visualization charts.
* `alarms.html`: System alerts and intervention management.
* `history.html`: Historical logs and reporting.
* `batch_summary.html`: Post-process batch analytics and summaries.
* `image.png`: HeatMoRe brand logo.
* `favimage.png`: Website favicon.

## 🎨 Design System
The prototype utilizes a custom Material Design 3 inspired color palette defined in the Tailwind configuration block within each file. It features a robust dark/light mode structure with specific colors allocated for varying furnace states (Running, Idle, Alarm).
