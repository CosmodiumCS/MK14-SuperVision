# MK14-SuperVision

> An open-source mapping platform for visualizing public surveillance cameras and transit data in real-time

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Disclaimer](#disclaimer)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [What Can SuperVision Track?](#what-can-supervision-track)
- [Data Policy](#data-policy)
- [Contributors](#contributors)
- [License](#license)

---

## 🎯 Overview

**MK14-SuperVision** is an open-source web application that centralizes and visualizes publicly available surveillance data on an interactive map. Built using Flask and Leaflet.js, it demonstrates the concept of "Public Data Hacking" (PDH) - exploiting publicly available data sources to create powerful visualization tools.

The application maps:
- Traffic and security cameras from various locations
- Live transit vehicle positions (buses, trains, etc.)
- Other publicly available geographic data

All data sources are **legally obtained** from public APIs and open data repositories.

---

## ✨ Features

- 🗺️ **Interactive Map Interface** - Powered by Leaflet.js with multiple tile layer options
- 📹 **Camera Visualization** - Plot traffic and security cameras from multiple regions
- 🚌 **Live Transit Tracking** - Real-time vehicle positions (currently using test data)
- 🔄 **Auto-refresh** - Automatic updates every 30 seconds for live data
- 📱 **Responsive Design** - Works on desktop and mobile browsers
- 🎨 **Customizable Layers** - Toggle between different map styles and data layers
- 📊 **Marker Clustering** - Efficiently display large numbers of markers

---

## ⚠️ Disclaimer

SuperVision serves to aid security research and demonstrate the level of government surveillance that exists today. This project was created for educational purposes and to raise awareness about publicly available surveillance data.

**Note:** The map may take 20-30 seconds to fully render due to the large amount of data being processed.

---

## 🚀 Installation

### Prerequisites

- Python 3.9 or higher
- pip (Python package manager)
- A modern web browser (Chrome, Firefox, Safari, Edge)

### Step 1: Clone the Repository

```bash
git clone https://github.com/CosmodiumCS/MK14-SuperVision.git
cd MK14-SuperVision
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Set Up Environment Variables (Optional)

Create a `.env` file in the project root for API keys (if needed):

```env
CTA_KEY=your_cta_api_key_here
```

---

## 💻 Usage

### Running the Application

1. **Start the Flask server:**

```bash
python mk14.py
```

2. **Open your browser and navigate to:**

```
http://localhost:5000/mk14/
```

The application will start in debug mode, showing detailed error messages if any issues occur.

### Accessing the API

The transit API endpoint is available at:

```
http://localhost:5000/mk14/api/transit
```

This returns JSON data with vehicle positions (currently using test data).

---

## ⚙️ Configuration

### Adding Camera Data

Camera data files are stored in the `static/cameras/` directory. The application supports:

- **JSON files** (`.json`) - Simple coordinate-based camera data
- **GeoJSON files** (`.geojson`) - Standard geographic data format

Example camera files are included:
- `alberta.json`
- `london.geojson`
- `maryland.json`
- `nothern-ireland.geojson`
- `toronto.json`
- `virginia.geojson`

### Enabling CTA Transit Data

To enable real Chicago Transit Authority (CTA) bus tracking:

1. Obtain a CTA API key from [CTA Bus Tracker](http://www.ctabustracker.com/bustime/home.jsp)
2. Add it to your `.env` file as `CTA_KEY`
3. Uncomment the CTA API code in `mk14.py` (lines 44-88)
4. Comment out the test data section (lines 46-51)

---

## 📁 Project Structure

```
MK14-SuperVision/
├── mk14.py                 # Main Flask application
├── requirements.txt        # Python dependencies
├── .env                    # Environment variables (create this)
├── templates/
│   └── index.html         # Main web interface
├── static/
│   ├── cameras/           # Camera data files (JSON/GeoJSON)
│   ├── css/               # Stylesheets
│   ├── js/                # JavaScript files
│   └── assets/            # Images and icons
├── assets/                # Project assets
├── README.md              # This file
└── LICENSE                # License information
```

---

## 🎯 What Can SuperVision Track?

### 📹 Cameras

SuperVision plots traffic, security, and surveillance cameras from various public data sources. Camera locations are displayed as markers on the map, and clicking them provides links to live camera feeds where available.

Supported regions include:
- Alberta, Canada
- London, UK
- Maryland, USA
- Northern Ireland
- Toronto, Canada
- Virginia, USA

### 🚌 Transit Vehicles

The application can track live transit vehicle positions. Currently, the CTA (Chicago Transit Authority) integration is available but commented out. When enabled, it will:

- Fetch all active bus routes
- Display real-time bus positions
- Update every 30 seconds automatically

### 🚢 Other Vehicles

The framework supports tracking various vehicle types:
- Buses
- Trains
- Boats
- Aircraft (framework ready)

---

## 🔒 Data Policy

- **Location Data**: SuperVision may request your device's approximate location to show nearby data. This is optional and handled by your browser.
- **User Data Collection**: SuperVision **does not** collect, store, or transmit any user data. All code is open-source and can be audited.
- **Public Data Only**: All data sources are publicly available APIs and open data repositories.

---

## 🛠️ Development

### Debug Mode

The application runs in debug mode by default. To disable it, modify `mk14.py`:

```python
app.run(debug=False, host='0.0.0.0', port=5000)
```

### Adding New Data Sources

1. Add camera data files to `static/cameras/`
2. The application automatically detects and loads `.json` and `.geojson` files
3. For transit data, add new API endpoints in `mk14.py`

### Customizing the Map

Edit `templates/index.html` to:
- Change map tile layers
- Modify marker icons
- Adjust update intervals
- Customize clustering behavior

---

## 👥 Contributors

### Main Contributors

- **Original Concept**: Shepherd
- **Original Development**: [Blue Cosmo](https://github.com/CosmodiumCS) / CosmodiumCS
- **Modified & Fixed Version**: [h9zdev](https://github.com/h9zdev)

### Project History

The original concept involved manually mapping camera locations to KML files for Google Earth. This project evolved that idea into a dynamic, open-source web application capable of mapping multiple data sources simultaneously and displaying live data in real-time.

The current version has been modified and fixed by [h9zdev](https://github.com/h9zdev) to improve cross-platform compatibility, fix template rendering issues, and enhance error handling for better stability on Windows and other operating systems.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🔗 Resources

- [CosmodiumCS Website](https://cosmodiumcs.com)
- [YouTube Channel](https://www.youtube.com/c/CosmodiumCS)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Leaflet.js Documentation](https://leafletjs.com/)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contributors

We appreciate all contributions! See the [Contributors](#contributors) section above for the main contributors to this project.

---

**© 2022-2024 by Cosmodium CyberSecurity, LLC**

---

*Built with ❤️ for security research and public awareness*
