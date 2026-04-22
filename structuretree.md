# 🌳 Smart Recycling Web Portal - Project Structure

**Repository:** denji77/smart-recycling-web-portal  
**Last Updated:** October 16, 2025

---

## 📂 Complete Directory Structure

```
smart-recycling-web-portal/
│
├── 📄 .gitignore                    # Root-level Git ignore (protects all .env, secrets, cache)
├── 📄 README.md                     # Main project documentation
├── 📄 SECURITY.md                   # Security policies and best practices
├── 🔒 check-secrets.ps1             # PowerShell script to verify no secrets are committed
├── 🌐 projectimp.html               # Project implementation summary/demo page
│
├── 🤖 model/                        # AI/ML Model Directory (FastVLM-0.5B)
│   ├── 📄 .gitignore                # Model-specific Git ignore (weights, tokens, cache)
│   ├── 📄 .gitattributes            # Git LFS configuration for large files
│   ├── 🔐 .env                      # Python environment variables (IGNORED by git)
│   │
│   ├── 📚 Documentation
│   │   ├── README.md                # Model setup and usage instructions
│   │   ├── CODE_OF_CONDUCT.md       # Community guidelines
│   │   ├── LICENSE                  # Model license
│   │   ├── SECURITY.md              # Model security policies
│   │   └── SUPPORT.md               # Support and help resources
│   │
│   ├── 🧠 Model Files (FastVLM/Florence-2)
│   │   ├── config.json              # Model configuration
│   │   ├── model.safetensors        # Model weights (SafeTensors format)
│   │   ├── pytorch_model.bin        # PyTorch model weights (binary)
│   │   ├── tokenizer.json           # Tokenizer vocabulary
│   │   ├── tokenizer_config.json    # Tokenizer configuration
│   │   └── vocab.json               # Vocabulary mappings
│   │
│   ├── 🐍 Python Scripts
│   │   ├── run.py                   # Main inference script with 3-pass classification
│   │   │                            # + Living things filter (animals/people/plants)
│   │   ├── run-backup.py            # Backup version 1
│   │   ├── run-backup-2.py          # Backup version 2
│   │   ├── preload_model.py         # Preloads model for faster startup
│   │   └── classification.js        # JavaScript classification logic (legacy)
│   │
│   ├── 📊 Data Files
│   │   └── recyclable_items.json    # Database of 1000+ recyclable items
│   │                                # with categories, materials, and estimated values
│   │
│   ├── 🖼️ images/                   # Test/demo images for model testing
│   │   ├── 2.jpg
│   │   ├── 3ia.jpg
│   │   ├── 4.jpg
│   │   ├── 5.jpg
│   │   ├── 7.jpg
│   │   ├── 8.jpg
│   │   ├── 9.jpg
│   │   ├── 10.jpg
│   │   └── 11.jpg
│   │
│   ├── 🔧 my_florence2/             # Florence-2 custom implementation
│   │   ├── __init__.py              # Python package initializer
│   │   ├── configuration_florence2.py   # Model configuration class
│   │   ├── modeling_florence2.py        # Model architecture implementation
│   │   ├── processing_florence2.py      # Image/text processing utilities
│   │   ├── preprocessor_config.json     # Preprocessing configuration
│   │   └── __pycache__/             # Python bytecode cache (IGNORED)
│   │
│   ├── 📷 Picsart_23-09-01_14-30-40-597.jpg   # Sample/reference image
│   └── 🗑️ __pycache__/              # Python bytecode cache (IGNORED)
│
│
├── 🌐 webapp/                       # Full-Stack Web Application
│   ├── 📄 .gitignore                # Webapp Git ignore (env, secrets, docs, uploads)
│   ├── 📄 README.md                 # Webapp documentation (UPDATED)
│   ├── 📄 package.json              # Frontend dependencies (React, Vite, Tailwind)
│   ├── 📄 package-lock.json         # Locked dependency versions
│   │
│   ├── ⚙️ Configuration Files
│   │   ├── vite.config.js           # Vite build configuration
│   │   ├── tailwind.config.js       # Tailwind CSS configuration
│   │   ├── postcss.config.js        # PostCSS configuration
│   │   └── index.html               # HTML entry point (Vite)
│   │
│   ├── 🚀 Launch Scripts
│   │   ├── start.bat                # Windows batch launcher (double-click to start)
│   │   └── start.ps1                # PowerShell launcher (right-click → Run with PowerShell)
│   │
│   ├── 📖 Documentation (IGNORED by git - internal use only)
│   │   ├── START_HERE.md            # Quick start guide
│   │   ├── QUICK_START.md           # 5-minute setup instructions
│   │   ├── HOW_TO_RUN.md            # Detailed running instructions
│   │   ├── TROUBLESHOOTING.md       # Common issues and fixes
│   │   ├── ACTIVITY_LOGGING_SYSTEM.md       # Activity logging documentation
│   │   ├── ACTIVITY_LOG_COMPLETE.md         # Activity log implementation details
│   │   ├── ACTIVITY_LOG_QUICK_REF.md        # Activity log quick reference
│   │   ├── LIVING_THINGS_FILTER.md          # Living things filter explanation
│   │   ├── BUG_FIX_REPORT.md        # Bug fixes changelog
│   │   ├── FRONTEND_FIX.md          # Frontend fixes documentation
│   │   ├── MODEL_FIX.md             # Model integration fixes
│   │   └── MODEL_INTEGRATION_FIXED.md       # Model integration resolution
│   │
│   ├── 🖥️ server/                   # Backend API (Node.js + Express + MongoDB)
│   │   ├── 📄 .gitignore            # Server Git ignore (env, uploads, temp files)
│   │   ├── 🔐 .env                  # Server environment variables (IGNORED)
│   │   ├── 📄 .env.example          # Environment variables template (tracked)
│   │   ├── 📄 package.json          # Backend dependencies (Express, Mongoose, Multer)
│   │   ├── 📄 package-lock.json     # Locked backend dependencies
│   │   │
│   │   ├── 📚 Backend Documentation
│   │   │   ├── README.md            # Backend setup instructions
│   │   │   ├── API_DOCUMENTATION.md # Complete API reference
│   │   │   ├── BACKEND_COMPLETE.md  # Backend implementation summary
│   │   │   └── IMPLEMENTATION_SUMMARY.md    # Implementation details
│   │   │
│   │   ├── 🔧 Core Backend Files
│   │   │   ├── index.js             # Express server entry point
│   │   │   │                        # - 11+ API endpoints
│   │   │   │                        # - MongoDB connection
│   │   │   │                        # - Image & ActivityLog schemas
│   │   │   │                        # - logActivity() helper function
│   │   │   │                        # - CORS, Multer middleware
│   │   │   │
│   │   │   └── model_inference.js   # Python model bridge
│   │   │                            # - Spawns Python subprocess
│   │   │                            # - Handles model inference
│   │   │                            # - Path resolution with __dirname
│   │   │                            # - Error handling & logging
│   │   │
│   │   ├── 🧪 Test Files
│   │   │   ├── test_backend.js      # Backend endpoint tests
│   │   │   └── test_model_integration.js    # Model integration tests
│   │   │
│   │   └── 📁 node_modules/         # Backend dependencies (IGNORED)
│   │
│   ├── ⚛️ src/                      # React Frontend Source
│   │   ├── 📄 main.jsx              # Vite entry point, renders <App />
│   │   ├── 📄 App.jsx               # Root React component with React Router
│   │   ├── 📄 index.js              # Additional entry file
│   │   ├── 🎨 index.css             # Global styles (Tailwind imports)
│   │   │
│   │   ├── 🧩 components/           # Reusable UI Components
│   │   │   ├── Navbar.jsx           # Top navigation bar with links
│   │   │   ├── Footer.jsx           # Site footer
│   │   │   ├── WasteAnalyzer.jsx    # Multi-image upload & analysis component
│   │   │   ├── AnalysisResult.jsx   # Displays analysis results with styling
│   │   │   ├── CommunityFeed.jsx    # Community activity feed with pagination
│   │   │   └── ActivityLog.jsx      # Activity dashboard with statistics
│   │   │                            # - Total uploads/analyses
│   │   │                            # - Active users counter
│   │   │                            # - Recyclability pie chart
│   │   │                            # - Top categories leaderboard
│   │   │                            # - Most active users
│   │   │                            # - Time filters (24h/7d/30d/all)
│   │   │                            # - Filterable feed (uploads/analyses/all)
│   │   │
│   │   ├── 📄 pages/                # Route Pages
│   │   │   ├── Home.jsx             # Landing page
│   │   │   ├── About.jsx            # About page
│   │   │   ├── RecyclingInfo.jsx    # Material guide & recycling education
│   │   │   ├── Map.jsx              # Recycling centers map (placeholder)
│   │   │   ├── Contact.jsx          # Contact form
│   │   │   ├── Login.jsx            # User login page
│   │   │   ├── Register.jsx         # User registration page
│   │   │   ├── Admin.jsx            # Admin dashboard (future)
│   │   │   └── PickupRequest.jsx    # Waste pickup request form
│   │   │
│   │   ├── 🖼️ assets/               # Static assets (currently empty)
│   │   │   └── (empty)              # Future: logos, icons, images
│   │   │
│   │   └── 🔧 utils/                # Frontend utilities (currently empty)
│   │       └── (empty)              # Future: api.js, validators.js, formatters.js
│   │
│   └── 📁 node_modules/             # Frontend dependencies (IGNORED)
│
└── 🗂️ .git/                        # Git repository metadata (hidden)
```

---

## 📊 Technology Stack Overview

### 🤖 AI Model Layer (`model/`)
- **Model**: FastVLM-0.5B (Apple's Fast Vision-Language Model)
- **Framework**: PyTorch + Transformers (HuggingFace)
- **Language**: Python 3.12
- **Classification**: 3-pass algorithm (exact → fuzzy → word scoring)
- **Filter**: Living things pre-filter (animals, people, plants)
- **Database**: 1000+ recyclable items in JSON

### 🌐 Backend Layer (`webapp/server/`)
- **Runtime**: Node.js (ES Modules)
- **Framework**: Express.js 4.21.2
- **Database**: MongoDB + Mongoose 8.9.4
- **File Upload**: Multer 1.4.5-lts.1
- **API**: 11+ RESTful endpoints
- **Features**: 
  - Activity logging system
  - Image storage
  - User tracking
  - Statistics aggregation

### ⚛️ Frontend Layer (`webapp/src/`)
- **Library**: React 18.2.0
- **Build Tool**: Vite 4.5.14
- **Routing**: React Router 6.30.1
- **Styling**: Tailwind CSS 3.3.2
- **Features**:
  - Multi-image upload
  - Real-time analysis
  - Activity dashboard
  - Community feed
  - Material guide

---

## 🔑 Key Files Explained

### Core Application Files

| File | Purpose | Key Features |
|------|---------|-------------|
| `model/run.py` | AI inference engine | 3-pass classification, living things filter |
| `webapp/server/index.js` | Backend API server | 11 endpoints, ActivityLog schema, MongoDB |
| `webapp/server/model_inference.js` | Python-Node bridge | Spawns Python process, handles inference |
| `webapp/src/App.jsx` | React root component | React Router, all route definitions |
| `webapp/src/components/WasteAnalyzer.jsx` | Upload component | Multi-image upload, API integration |
| `webapp/src/components/ActivityLog.jsx` | Statistics dashboard | Real-time stats, charts, leaderboards |

### Configuration Files

| File | Purpose |
|------|---------|
| `model/config.json` | FastVLM model configuration |
| `model/recyclable_items.json` | 1000+ recyclable items database |
| `webapp/vite.config.js` | Vite build settings, proxy config |
| `webapp/tailwind.config.js` | Tailwind CSS customization |
| `webapp/server/.env` | Backend secrets (MongoDB URI, etc.) |
| `model/.env` | Python secrets (HuggingFace tokens) |

### Security Files

| File | Purpose |
|------|---------|
| `.gitignore` (root) | Protects all .env, secrets, cache |
| `webapp/.gitignore` | Protects frontend/backend secrets + docs |
| `model/.gitignore` | Protects model weights, tokens |
| `webapp/server/.gitignore` | Protects server secrets, uploads |
| `check-secrets.ps1` | Verifies no secrets in git commits |
| `SECURITY.md` | Security policies |

---