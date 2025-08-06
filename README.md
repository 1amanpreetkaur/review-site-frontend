# 🎬 CineReviews - Movie Review Website

A modern, responsive movie review website built with Vue 3 and Bootstrap 5. This project demonstrates the integration of a modern frontend framework with a headless CMS architecture.

## ✨ Features

- **📚 12+ Movie Reviews**: Comprehensive reviews of popular movies across various genres
- **🔍 Advanced Search**: Search by title, director, or genre with real-time filtering
- **📱 Responsive Design**: Optimized for mobile, tablet, and desktop devices
- **⭐ Rating System**: 5-star rating system with visual indicators
- **🎯 Detailed Reviews**: In-depth analysis with movie metadata and recommendations
- **🚀 Fast Performance**: Optimized loading and smooth navigation
- **📊 Statistics**: Review counts, average ratings, and genre coverage

## 🛠️ Technology Stack

- **Frontend Framework**: Vue 3 with Composition API
- **CSS Framework**: Bootstrap 5
- **Icons**: Bootstrap Icons
- **Build Tool**: Vite
- **Routing**: Vue Router 4
- **Deployment**: Netlify / GitHub Pages ready

## 📋 Requirements Fulfilled

This project meets all the specified requirements:

1. ✅ **Headless CMS Integration**: Mock API service simulating CMS data
2. ✅ **REST API Consumption**: Frontend consumes data through API endpoints
3. ✅ **10+ Reviews**: 12 comprehensive movie reviews included
4. ✅ **Search Functionality**: Real-time search by title, director, and genre
5. ✅ **Detailed Review Pages**: Click-through to full review content
6. ✅ **Site Navigation**: Responsive navbar with proper routing
7. ✅ **Responsive Design**: Mobile-first design with Bootstrap grid system
8. ✅ **Modern CSS Framework**: Bootstrap 5 implementation
9. ✅ **JavaScript Framework**: Vue 3 with modern development practices
10. ✅ **Static Site Hosting**: Ready for deployment to GitHub Pages/Netlify

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ 
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd review-site-frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and visit `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist/` directory, ready for deployment.

## 📁 Project Structure

```
src/
├── components/
│   ├── Navbar.vue          # Navigation component
│   └── Footer.vue          # Footer component
├── pages/
│   ├── Home.vue            # Home page with search and reviews list
│   ├── ReviewDetail.vue    # Individual review page
│   └── About.vue           # About page
├── router/
│   └── index.js            # Vue Router configuration
├── services/
│   └── api.js              # API service and mock data
├── App.vue                 # Root component
└── main.js                 # Application entry point
```

## 🎨 Features in Detail

### Home Page
- Hero section with site introduction
- Advanced search with real-time filtering
- Sorting options (title, rating, year)
- Responsive movie cards with ratings and metadata
- Statistics section showing site metrics

### Review Detail Page
- Full movie poster and metadata
- Complete review text with proper formatting
- Star ratings and recommendation system
- Related movie suggestions
- Breadcrumb navigation
- Social sharing capabilities

### Responsive Design
- Mobile-first approach
- Bootstrap 5 grid system
- Optimized images and loading states
- Touch-friendly interface
- Accessible navigation

## 🚀 Deployment Options

### Netlify (Recommended)
1. Connect your GitHub repository to Netlify
2. The `netlify.toml` configuration is already included
3. Automatic deployments on push to main branch

### GitHub Pages
1. Enable GitHub Pages in repository settings
2. The GitHub Actions workflow is already configured
3. Automatic deployment via `.github/workflows/deploy.yml`

### Manual Deployment
1. Run `npm run build`
2. Upload the `dist/` folder to your hosting provider

## 🎯 Performance Optimizations

- Lazy loading for images
- Code splitting with Vue Router
- Optimized bundle size with Vite
- Efficient re-rendering with Vue 3
- Modern CSS with optimized Bootstrap imports

## 🔧 Customization

### Adding New Reviews
Edit the `mockReviews` array in `src/services/api.js` to add new movie reviews.

### Styling Changes
- Global styles in `src/App.vue`
- Component-specific styles in respective `.vue` files
- Bootstrap variables can be customized in main.js

### API Integration
Replace the mock API service in `src/services/api.js` with actual API calls to your headless CMS.

## 📝 Academic Project

This project was developed as part of a web development course, demonstrating:
- Modern frontend development practices
- Responsive web design principles
- Component-based architecture
- API integration patterns
- Deployment and hosting strategies

## 🤝 Contributing

This is an academic project, but suggestions and improvements are welcome!

## 📄 License

This project is for educational purposes.

---

**Built with ❤️ for movie lovers and web development enthusiasts**
