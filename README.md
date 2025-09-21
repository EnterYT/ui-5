# Kazakhstan Housing Company - Vue.js Homepage

A modern, responsive homepage for the Kazakhstan Housing Company (Казахстанская Жилищная Компания) built with Vue.js 3. This project recreates the official company website with a clean, professional design and comprehensive functionality.

![Vue.js](https://img.shields.io/badge/Vue.js-3.x-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 🏠 Project Overview

This Vue.js application provides a complete homepage for the Kazakhstan Housing Company, featuring:

- **Modern Design**: Clean, professional interface with smooth animations
- **Responsive Layout**: Works perfectly on desktop, tablet, and mobile devices
- **Comprehensive Sections**: All major company services and information
- **Interactive Elements**: Hover effects, animations, and dynamic content
- **Multi-language Support**: Language switcher (Kazakh, Russian, English)

## 📋 Table of Contents

- [Features](#-features)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Development](#-development)
- [Building for Production](#-building-for-production)
- [Components Overview](#-components-overview)
- [Customization](#-customization)
- [Browser Support](#-browser-support)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### 🎨 Design Features
- **Professional UI/UX**: Clean, modern design with consistent branding
- **Color Scheme**: Green (#42b883) and light blue accents
- **Typography**: Clear, readable fonts with proper hierarchy
- **Animations**: Smooth transitions and hover effects
- **Responsive Design**: Mobile-first approach with breakpoints

### 🏗️ Functionality
- **Header Navigation**: Two-tier navigation with language switcher
- **Hero Banner**: Company branding with call-to-action buttons
- **Services Section**: 6 main company services with detailed descriptions
- **Digital Services**: Housing portal with carousel navigation
- **Statistics**: Company achievements and financial contributions
- **News & Announcements**: Latest company updates and news
- **Partners**: Useful resources and partner organizations
- **Comprehensive Footer**: Contact info, links, and social media

### 📱 Responsive Features
- **Mobile Optimized**: Touch-friendly interface
- **Tablet Support**: Optimized layouts for medium screens
- **Desktop Enhanced**: Full-featured experience on large screens
- **Cross-browser Compatible**: Works on all modern browsers

## 🗂️ Project Structure

```
untitled/
├── public/
│   └── favicon.ico
├── src/
│   ├── assets/
│   │   ├── base.css
│   │   ├── logo.svg
│   │   └── main.css
│   ├── components/
│   │   ├── footer/
│   │   │   ├── Footer.vue
│   │   │   ├── FooterBottom.vue
│   │   │   ├── FooterColumn.vue
│   │   │   └── FooterLogo.vue
│   │   ├── home/
│   │   │   ├── AboutSection.vue
│   │   │   ├── AnnouncementsSection.vue
│   │   │   ├── ContributionSection.vue
│   │   │   ├── DigitalServices.vue
│   │   │   ├── Header.vue
│   │   │   ├── HeroBanner.vue
│   │   │   ├── NewsSection.vue
│   │   │   ├── Partners.vue
│   │   │   ├── SearchBar.vue
│   │   │   └── ServicesList.vue
│   │   └── views/
│   │       └── HomeView.vue
│   ├── App.vue
│   └── main.js
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## 🚀 Installation

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Setup Steps

1. **Clone the repository** (if applicable):
   ```bash
   git clone <repository-url>
   cd untitled
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start development server**:
   ```bash
   npm run dev
   ```

4. **Open your browser** and navigate to:
   ```
   http://localhost:5173
   ```

## 🛠️ Development

### Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

### Development Server
The development server will automatically:
- Hot reload when you make changes
- Show compilation errors in the browser
- Provide Vue DevTools integration

### File Structure Guidelines
- **Components**: Place reusable components in appropriate folders
- **Views**: Page-level components go in the `views` folder
- **Assets**: Static files like images and styles in the `assets` folder
- **Styling**: Use scoped styles in components for better maintainability

## 📦 Building for Production

### Build Command
```bash
npm run build
```

This will create a `dist` folder with optimized files ready for deployment.

### Preview Production Build
```bash
npm run preview
```

### Deployment Options
- **Static Hosting**: Netlify, Vercel, GitHub Pages
- **CDN**: Upload `dist` folder contents to any CDN
- **Server**: Deploy to any web server that serves static files

## 🧩 Components Overview

### Header Component (`Header.vue`)
- Top navigation with company info and language switcher
- Main navigation with service categories
- Search functionality and housing portal button
- Fully responsive design

### Hero Banner (`HeroBanner.vue`)
- Company branding and introduction
- Animated visual elements
- Call-to-action buttons
- Gradient background with floating animations

### Services List (`ServicesList.vue`)
- 6 main company services
- Interactive cards with hover effects
- Icons and detailed descriptions
- Grid layout with responsive design

### Digital Services (`DigitalServices.vue`)
- Housing portal showcase
- Carousel navigation
- Interactive elements
- Professional gradient design

### Contribution Section (`ContributionSection.vue`)
- Company statistics and achievements
- Large numbers with visual impact
- Professional icons and descriptions
- Grid layout with hover effects

### News Section (`NewsSection.vue`)
- Latest company news and updates
- Grid layout with news cards
- Date stamps and icons
- "All news" navigation link

### Footer (`Footer.vue`)
- Comprehensive contact information
- Organized link sections
- Social media integration
- Three-column responsive layout

## 🎨 Customization

### Colors
The main color scheme is defined in the CSS variables. To change colors:

1. **Primary Green**: `#42b883` - Used for buttons, links, and accents
2. **Secondary Green**: `#369870` - Used for hover states
3. **Background**: `#f8f9fa` - Light gray for sections
4. **Text**: `#333` - Dark gray for main text

### Typography
- **Font Family**: Arial, sans-serif (can be changed in `App.vue`)
- **Font Sizes**: Responsive sizing with rem units
- **Font Weights**: 400 (normal), 500 (medium), 600 (semi-bold), 700 (bold)

### Content Updates
To update content:

1. **Services**: Edit the `services` array in `ServicesList.vue`
2. **News**: Update the `newsList` array in `NewsSection.vue`
3. **Statistics**: Modify the `contributions` array in `ContributionSection.vue`
4. **Partners**: Change the `partners` array in `Partners.vue`

### Adding New Sections
1. Create a new component in the appropriate folder
2. Import and add it to `HomeView.vue`
3. Follow the existing styling patterns
4. Ensure responsive design

## 🌐 Browser Support

- **Chrome**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+
- **Mobile Browsers**: iOS Safari 14+, Chrome Mobile 90+

## 🤝 Contributing

### Development Guidelines
1. Follow Vue.js best practices
2. Use semantic HTML
3. Ensure responsive design
4. Test on multiple devices
5. Maintain consistent code style

### Code Style
- Use Vue 3 Composition API with `<script setup>`
- Prefer scoped styles
- Use meaningful component and variable names
- Add comments for complex logic

### Pull Request Process
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is created for educational and demonstration purposes. Please ensure you have the proper rights to use any company branding or content.

## 📞 Support

For questions or issues:
- Check the [Vue.js documentation](https://vuejs.org/)
- Review the [Vite documentation](https://vitejs.dev/)
- Open an issue in the repository

## 🎯 Future Enhancements

Potential improvements:
- [ ] Add routing for multiple pages
- [ ] Implement a CMS for content management
- [ ] Add internationalization (i18n)
- [ ] Integrate with a backend API
- [ ] Add unit and integration tests
- [ ] Implement PWA features
- [ ] Add dark mode support
- [ ] Optimize for SEO

---

**Built with ❤️ using Vue.js 3 and Vite**#   u i - 5  
 