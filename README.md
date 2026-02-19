# Rudra Kushwah - Portfolio Website

A modern, responsive portfolio website showcasing the professional journey, projects, and achievements of Rudra Kushwah, a Full-Stack Software Engineer specializing in distributed systems, performance optimization, and machine learning.

## 🚀 Features

### Frontend (React Portfolio)
- **Responsive Design**: Fully responsive layout that works seamlessly across all devices
- **Dark/Light Theme**: Toggle between dark and light themes with smooth transitions
- **Interactive Sections**:
  - Hero section with key metrics and call-to-action
  - About section highlighting expertise and philosophy
  - Experience timeline with animated progress indicators
  - Projects showcase with detailed descriptions and tech stacks
  - Skills visualization with proficiency levels
  - Achievements and education highlights
  - Contact form with validation
- **Smooth Animations**: Scroll-triggered fade-up animations using Intersection Observer
- **Modern UI Components**: Built with shadcn/ui and Radix UI primitives
- **Performance Optimized**: Fast loading with optimized assets and lazy loading

### Backend (API Service)
- **Status Monitoring API**: RESTful API for tracking application health and status checks
- **MongoDB Integration**: NoSQL database for storing status check data
- **CORS Support**: Configurable cross-origin resource sharing
- **FastAPI Framework**: High-performance async API with automatic documentation

## 🛠️ Tech Stack

### Frontend
- **React 19** - Modern React with hooks and concurrent features
- **TypeScript** - Type-safe JavaScript development
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Beautiful and accessible UI components
- **Radix UI** - Unstyled, accessible UI primitives
- **Lucide React** - Beautiful icon library
- **React Hook Form** - Performant forms with validation
- **Zod** - TypeScript-first schema validation
- **Axios** - HTTP client for API requests
- **Next Themes** - Theme management
- **Recharts** - Data visualization (if used)
- **CRACO** - Create React App Configuration Override

### Backend
- **FastAPI** - Modern, fast web framework for building APIs
- **MongoDB** - NoSQL document database
- **Motor** - Async MongoDB driver for Python
- **Pydantic** - Data validation and serialization
- **Uvicorn** - ASGI web server
- **Python-dotenv** - Environment variable management
- **CORS Middleware** - Cross-origin resource sharing

### DevOps & Tools
- **Docker** - Containerization
- **AWS/Azure** - Cloud platforms
- **GitHub Actions** - CI/CD pipelines
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

## 📁 Project Structure

```
app-main/
├── backend/
│   ├── server.py              # FastAPI application
│   └── requirements.txt       # Python dependencies
├── frontend/
│   ├── public/
│   │   ├── index.html
│   │   └── images/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/            # shadcn/ui components
│   │   │   ├── About.jsx
│   │   │   ├── Achievements.jsx
│   │   │   ├── Contact.jsx
│   │   │   ├── Experience.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Hero.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── Projects.jsx
│   │   │   └── Skills.jsx
│   │   ├── context/
│   │   │   └── ThemeContext.jsx
│   │   ├── data/
│   │   │   └── mock.js        # Portfolio data
│   │   ├── hooks/
│   │   │   ├── use-toast.js
│   │   │   └── useFadeInOnScroll.js
│   │   ├── lib/
│   │   │   └── utils.js
│   │   ├── App.css
│   │   ├── App.js
│   │   ├── index.css
│   │   └── index.js
│   ├── craco.config.js
│   ├── package.json
│   ├── tailwind.config.js
│   └── plugins/
│       ├── health-check/
│       └── visual-edits/
├── tests/
│   └── __init__.py
├── memory/
├── test_reports/
├── backend.pid
├── test_result.md
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **Python 3.8+** (for backend)
- **MongoDB** instance (local or cloud)

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Create environment file:**
   ```bash
   # Create .env file with required variables
   MONGO_URL=mongodb://localhost:27017
   DB_NAME=portfolio_db
   CORS_ORIGINS=http://localhost:3000
   ```

3. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Start the backend server:**
   ```bash
   python server.py
   ```
   The API will be available at `http://localhost:8000`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install --legacy-peer-deps
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```

4. **Open your browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Running Both Services

You can run both services simultaneously:

**Terminal 1 - Backend:**
```bash
cd backend && python server.py
```

**Terminal 2 - Frontend:**
```bash
cd frontend && npm start
```

## 📡 API Documentation

The backend provides the following endpoints:

### Status Check API

- **GET** `/api/` - Health check endpoint
  - Response: `{"message": "Hello World"}`

- **POST** `/api/status` - Create a new status check
  - Body: `{"client_name": "string"}`
  - Response: Status check object with ID and timestamp

- **GET** `/api/status` - Retrieve all status checks
  - Response: Array of status check objects

### API Features
- Automatic OpenAPI documentation at `/docs`
- Interactive API testing at `/redoc`
- CORS enabled for frontend communication
- MongoDB integration for data persistence

## 🎨 Customization

### Portfolio Content
Edit the portfolio data in `frontend/src/data/mock.js`:
- Personal information
- Work experience
- Projects
- Skills and proficiency levels
- Achievements and education

### Styling
- **Tailwind CSS**: Modify classes in component files
- **Theme Colors**: Update CSS variables in `App.css`
- **Animations**: Adjust timing and effects in `useFadeInOnScroll.js`

### Components
- UI components are located in `src/components/ui/`
- Page sections in `src/components/`
- Custom hooks in `src/hooks/`

## 🧪 Testing

### Frontend Tests
```bash
cd frontend
npm test
```

### Backend Tests
```bash
cd backend
# Add your test commands here
```

## 🚀 Deployment

### Frontend Deployment
```bash
cd frontend
npm run build
```
Deploy the `build` folder to your hosting service (Netlify, Vercel, etc.)

### Backend Deployment
- Deploy to cloud platforms like AWS, Azure, or Heroku
- Set environment variables for MongoDB connection
- Use Uvicorn or Gunicorn for production server

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is private and proprietary.

## 👨‍💻 Author

**Rudra Kushwah**
- Email: kushwahrudra919@gmail.com
- LinkedIn: [linkedin.com/in/rudxkush](https://linkedin.com/in/rudxkush)
- GitHub: [github.com/rudxkush](https://github.com/rudxkush)
- Portfolio: [Live Demo](http://localhost:3000)

## 🙏 Acknowledgments

- Built with [Create React App](https://create-react-app.dev/)
- UI components from [shadcn/ui](https://ui.shadcn.com/)
- Icons from [Lucide React](https://lucide.dev/)
- Fonts and styling with [Tailwind CSS](https://tailwindcss.com/)
