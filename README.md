# 🌍 AI Plastic Waste Classifier

A Flask + TensorFlow web application that classifies plastic waste from camera or uploaded images, provides AI-powered reuse and recycling guidance, and locates nearby recycling centers using geolocation.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Flask](https://img.shields.io/badge/Flask-3.1.3-black)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.15.1-orange)
![Keras](https://img.shields.io/badge/Keras-2.15.0-red)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Screenshots](#screenshots)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Running Locally](#running-locally)
- [API Endpoints](#api-endpoints)
- [Model Information](#model-information)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## ✨ Features

- **Plastic Classification**: Real-time classification of 7 plastic types (HDPE, LDPE, OTHER, PET, PP, PS, PVC) using a pre-trained TensorFlow/Keras model
- **Dual Input Modes**: 
  - Camera capture for real-time classification
  - Image upload for static images
- **Structured Guidance**: AI-powered recommendations including:
  - Recycling instructions per plastic type
  - Creative reuse ideas
  - Environmental impact insights
- **Recycler Discovery**: Locate nearby recycling centers using browser geolocation and Overpass API
- **Interactive Map**: Visual display of recycling facilities with Leaflet.js
- **Responsive UI**: Mobile-friendly interface with Tailwind CSS
- **Google Authentication**: Secure login via Supabase Auth with Google OAuth
- **AI Guidance**: Powered by Google Gemini API for intelligent, context-aware advice

## 🛠 Tech Stack

| Component | Technology |
|-----------|-----------|
| **Backend** | Flask 3.1.3 |
| **ML Framework** | TensorFlow 2.15.1, Keras 2.15.0 |
| **Computer Vision** | OpenCV 4.10.0 |
| **Frontend** | HTML5, Tailwind CSS, Vanilla JavaScript |
| **Mapping** | Leaflet.js |
| **Authentication** | Supabase Auth (Google OAuth) |
| **AI Text Generation** | Google Gemini API |
| **Image Processing** | NumPy, PIL |
| **Deployment** | Render, Gunicorn |
| **Python Version** | 3.11.9 |

## 📁 Project Structure

```
AI-Plastic-Wate-Classifier/
├── app.py                          # Main Flask application
├── train_model.py                  # Model training script
├── check_classes.py                # Utility to verify class structure
├── count_images.py                 # Dataset analysis tool
├── plastic_info.py                 # Plastic material information
├── requirements.txt                # Python dependencies
├── runtime.txt                     # Python runtime version
├── render.yaml                     # Render deployment config
├── LICENSE                         # MIT License
├── README.md                       # This file
│
├── services/
│   ├── __init__.py
│   ├── gemini_service.py          # Google Gemini API integration
│   └── recycler_service.py        # Recycling center discovery
│
├── static/
│   └── js/
│       ├── app.js                 # Main app logic
│       ├── auth.js                # Supabase authentication
│       ├── camera.js              # Camera capture functionality
│       ├── map.js                 # Leaflet map integration
│       ├── upload.js              # Image upload handling
│       └── webcam.js              # Webcam utilities
│
├── templates/
│   └── index.html                 # Main UI template
│
├── plastic-ai-project/
│   ├── dataset/                   # Training dataset (if available)
│   └── model/
│       └── plastic_model.h5       # Pre-trained model
│
└── docs/
    └── Screenshots/               # Demo screenshots
        ├── home.png
        ├── Classifier.png
        ├── Result.png
        └── Map.png
```

## 🎯 How It Works

1. **User Access**: User opens the web application in a browser
2. **Authentication**: Public pages load without authentication; protected actions require Google sign-in via Supabase
3. **Image Input**: User captures an image via camera or uploads from device
4. **Preprocessing**: Backend converts image to 224×224 pixels and normalizes pixel values
5. **Model Inference**: TensorFlow model classifies the plastic type with confidence score
6. **AI Guidance**: Gemini API generates contextual reuse/recycling instructions
7. **Recycler Location**: Optional geolocation query to find nearby recycling centers via Overpass API
8. **Map Display**: Results displayed interactively on Leaflet map

## 📸 Screenshots

### Home Page
![Home](docs/Screenshots/home.png)

### Classifier Interface
![Classifier](docs/Screenshots/Classifier.png)

### Classification Result
![Result](docs/Screenshots/Result.png)

### Recycler Map
![Map](docs/Screenshots/Map.png)

## 📋 Prerequisites

- Python 3.11 or higher
- pip (Python package manager)
- Virtual environment tool (venv or virtualenv)
- Modern web browser with camera support (for camera capture)
- Internet connection (for Gemini API and Supabase)

### Required API Keys & Services

1. **Supabase Account**
   - Supabase URL
   - Supabase Anonymous Key
   - Google OAuth configured in Supabase

2. **Google Gemini API Key**
   - [Get API key here](https://ai.google.dev/)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/MohammadAsad123/AI-Plastic-Waste-Classifier.git
cd AI-Plastic-Waste-Classifier
```

### 2. Create Virtual Environment

```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## 🔐 Environment Variables

Create a `.env` file in the project root with the following variables:

```env
# Flask Configuration
FLASK_DEBUG=false
MAX_CONTENT_LENGTH_MB=8

# Supabase Configuration
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key

# Google Gemini API
GOOGLE_API_KEY=your_google_gemini_api_key

# Model Path (optional, defaults to plastic-ai-project/model/plastic_model.h5)
MODEL_PATH=plastic-ai-project/model/plastic_model.h5
```

### Getting API Keys

**Supabase:**
1. Create account at [supabase.com](https://supabase.com)
2. Create new project
3. Go to Settings → API to find URL and keys
4. Configure Google OAuth in Authentication → Providers

**Google Gemini API:**
1. Visit [ai.google.dev](https://ai.google.dev)
2. Click "Get API Key"
3. Create new API key
4. Copy to `.env`

## 🏃 Running Locally

### Start the Application

```bash
# Ensure virtual environment is activated
python app.py
```

The app will start at `http://localhost:5000`

### Run with Gunicorn (Production-like)

```bash
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

### Train a New Model (Optional)

If you have training data in `plastic-ai-project/dataset/`:

```bash
python train_model.py
```

### Dataset Structure for Training

```
plastic-ai-project/dataset/
├── HDPE/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
├── LDPE/
├── OTHER/
├── PET/
├── PP/
├── PS/
└── PVC/
```

## 🔌 API Endpoints

### Public Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Home page with recycling tips |

### Protected Endpoints (Require Authentication)

| Method | Endpoint | Description | Payload |
|--------|----------|-------------|---------|
| POST | `/predict` | Classify plastic from image | `image` (base64) |
| GET | `/recyclers` | Find nearby recycling centers | Query: `lat`, `lng`, `radius` |

### Authentication

All protected endpoints require a Bearer token in the Authorization header:

```
Authorization: Bearer <supabase_session_token>
```

### Example: Classification Request

```bash
curl -X POST http://localhost:5000/predict \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"image": "data:image/jpeg;base64,...base64_image_data..."}'
```

### Example Response

```json
{
  "class": "PET",
  "confidence": 0.95,
  "guidance": "Rinse and dry bottles before recycling...",
  "timestamp": "2026-04-24T10:30:00Z"
}
```

## 🤖 Model Information

### Architecture

- **Base Model**: MobileNetV2 (pretrained on ImageNet)
- **Transfer Learning**: Fine-tuned on plastic waste dataset
- **Input Size**: 224×224 RGB images
- **Output Classes**: 7 plastic types (HDPE, LDPE, OTHER, PET, PP, PS, PVC)
- **Format**: Keras H5

### Model Performance

| Class | Type | Description |
|-------|------|-------------|
| PET | Polyethylene Terephthalate | Drink bottles, food containers |
| HDPE | High-Density Polyethylene | Milk jugs, detergent bottles |
| PVC | Polyvinyl Chloride | Pipes, vinyl records |
| LDPE | Low-Density Polyethylene | Plastic bags, squeeze bottles |
| PP | Polypropylene | Food containers, bottle caps |
| PS | Polystyrene | Foam cups, takeout containers |
| OTHER | Unidentified/Mixed | Unknown plastic compositions |

### Model Path

```
plastic-ai-project/model/plastic_model.h5
```

## 🌐 Deployment

### Deploy to Render

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin master
   ```

2. **Connect to Render**
   - Visit [render.com](https://render.com)
   - Create new Web Service
   - Connect GitHub repository
   - Select branch: `master`

3. **Configure Environment**
   - Add environment variables from `.env`
   - Set Python version: `3.11.9`

4. **Deploy Config** (`render.yaml`)
   ```yaml
   services:
     - type: web
       name: plastic-classifier
       runtime: python
       buildCommand: pip install -r requirements.txt
       startCommand: gunicorn -w 4 -b 0.0.0.0:$PORT app:app
   ```

### Deployment Checklist

- [ ] All environment variables configured
- [ ] Model file included in repository
- [ ] `requirements.txt` updated
- [ ] `runtime.txt` specifies Python 3.11.9
- [ ] GitHub repository is public
- [ ] Supabase & Gemini API keys set in Render

## 🐛 Troubleshooting

### Model Loading Error

**Error**: `FileNotFoundError: plastic_model.h5 not found`

**Solution**:
- Ensure `plastic-ai-project/model/plastic_model.h5` exists
- Set `MODEL_PATH` environment variable to correct path
- Verify file permissions

### Authentication Failing

**Error**: `Invalid or expired authentication token`

**Solution**:
- Verify `SUPABASE_URL` and `SUPABASE_ANON_KEY` in `.env`
- Check Supabase project is active
- Ensure Google OAuth is enabled in Supabase

### Gemini API Errors

**Error**: `Failed to fetch guidance from Gemini`

**Solution**:
- Verify `GOOGLE_API_KEY` is valid and active
- Check API quota hasn't been exceeded
- Ensure internet connection is stable

### Image Too Large

**Error**: `Request Entity Too Large`

**Solution**:
- Increase `MAX_CONTENT_LENGTH_MB` in `.env` (default: 8 MB)
- Compress image before upload
- Verify `MAX_CONTENT_LENGTH_MB` is valid number

### Camera Permission Denied

**Error**: `NotAllowedError: Permission denied`

**Solution**:
- Use HTTPS (required for camera access)
- Check browser camera permissions
- Use supported browser (Chrome, Firefox, Safari)

## 🤝 Contributing

Contributions are welcome! To contribute:

1. **Fork the Repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/AI-Plastic-Wate-Classifier.git
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Changes**
   - Follow existing code style
   - Add comments for complex logic
   - Test thoroughly

4. **Commit & Push**
   ```bash
   git add .
   git commit -m "Add: description of changes"
   git push origin feature/your-feature-name
   ```

5. **Create Pull Request**
   - Describe changes clearly
   - Link any related issues
   - Wait for review

### Development Guidelines

- Use Python 3.11+
- Follow PEP 8 style guide
- Keep functions small and focused
- Add docstrings to functions
- Test before submitting PR

## 📝 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

```
Copyright (c) 2026 Mohammad Asad

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

## 👤 Author

**Mohammad Asad**
- GitHub: [@MohammadAsad123](https://github.com/MohammadAsad123).
- LinkedIn: https://www.linkedin.com/in/mohammad-asad-ansari-b287263a9/

## 🙏 Acknowledgments

- TensorFlow & Keras teams for excellent ML frameworks
- Flask community for lightweight web framework
- Supabase for authentication infrastructure
- Google Gemini API for AI-powered guidance
- OpenStreetMap & Overpass API for recycler data
- Leaflet.js for interactive mapping

## 📞 Support

If you encounter any issues or have questions:

1. Check [Troubleshooting](#troubleshooting) section
2. Review existing [GitHub Issues](https://github.com/MohammadAsad123/AI-Plastic-Waste-Classifier/issues).
3. Create new issue with:
   - Detailed error message
   - Steps to reproduce
   - Environment information
   - Screenshots if applicable

## 🚀 Roadmap

- [ ] Mobile app version
- [ ] Multi-language support
- [ ] Offline model support
- [ ] Advanced recycling center database
- [ ] User statistics dashboard
- [ ] Batch image processing
- [ ] Export recycling recommendations

---

**Made with ♻️ for a sustainable planet**
