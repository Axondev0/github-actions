# GitHub Actions & Musician Portfolio

A project demonstrating GitHub Actions CI/CD workflows alongside a free, responsive HTML/CSS musician portfolio template.

## 📁 Project Structure

```
.
├── app.py                          # Flask application
├── dockerfile                      # Docker container configuration
├── requirements.txt                # Python dependencies
├── README.md                       # This file
├── .github/
│   └── workflows/
│       └── build.yml              # Docker build & deployment workflow
└── musician-portfolio/
    ├── index.html                 # Main portfolio page
    ├── .github/
    │   └── workflows/
    │       └── validate.yml       # HTML validation workflow
    └── images/                    # Portfolio images
```

## 🎵 Musician Portfolio

A modern, responsive HTML/CSS template for music creators, educators, and artists.

### Features
- **Responsive Design** - Mobile-first, works on all devices
- **Audio Player** - Interactive player with progress bar and volume control
- **Audio Visualizer** - Animated bars synchronized with playback
- **Smooth Animations** - Professional transitions and effects
- **Portfolio Sections** - Hero, About, Services, Work, Testimonials, Contact
- **Newsletter Signup** - Embedded map and subscription form
- **Social Links** - Connect on YouTube, Instagram, TikTok, Twitter, Spotify

### Key Files
- [index.html](musician-portfolio/index.html) - Main portfolio page

## 🐳 Flask Application

A simple Flask web server for serving the portfolio.

```bash
# Run locally
python app.py
```

The app runs on `http://localhost:5000`

## 🔨 Docker Setup

Build and run the Flask app in a Docker container:

```bash
# Build image
docker build -t flask-app:latest .

# Run container
docker run -d -p 5000:5000 flask-app:latest
```

## ⚙️ GitHub Actions Workflows

### 1. Build & Deploy Workflow
**File:** [.github/workflows/build.yml](.github/workflows/build.yml)

Automatically builds a Docker image and deploys it when you push to the repository.

```yaml
# Triggered on: push
# Steps:
#   - Checkout code
#   - Build Docker image
#   - Run container
#   - Test Flask app
```

### 2. HTML Validation Workflow
**File:** [musician-portfolio/.github/workflows/validate.yml](musician-portfolio/.github/workflows/validate.yml)

Validates HTML files and tests the website server.

```yaml
# Triggered on: push
# Steps:
#   - Find all HTML files
#   - List project files
#   - Start local HTTP server
#   - Test website with curl
```

## 🚀 Quick Start

### Local Development

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd github-actions
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Flask app**
   ```bash
   python app.py
   ```

4. **View portfolio** (static HTML)
   ```bash
   cd musician-portfolio
   python3 -m http.server 8000
   # Visit http://localhost:8000
   ```

### Docker

```bash
docker build -t flask-app:latest .
docker run -d -p 5000:5000 flask-app:latest
```

## 📝 Customization

### Audio Player
Replace the sample audio in [index.html](musician-portfolio/index.html):
```html
<audio id="audio" preload="auto">
    <source src="your-track.mp3" type="audio/mpeg">
</audio>
```

### Portfolio Images
Replace placeholder images in the `musician-portfolio/images/` directory:
- `musician-image-01.jpg` - Album cover
- `musician-image-02.jpg` - About section
- `musician-image-03.jpg` - Portfolio work
- etc.

### Contact Form
Update the form action in [index.html](musician-portfolio/index.html) to point to your backend service.

## 🛠️ Technologies Used

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend:** Python Flask
- **DevOps:** Docker, GitHub Actions
- **Design:** Responsive, Mobile-first CSS

## 📋 Requirements

- Python 3.9+
- Docker (optional, for containerization)
- Modern web browser
