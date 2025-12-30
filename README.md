# Faridism Production - React Clone

A complete React clone of the [Faridism.com](https://faridism.com/) website, featuring all pages, navigation, and functionality with modern design and responsive layout.

## 🌟 Features

### Complete Page Structure
- **Home Page**: Hero section, services grid, USP cards, 3-step process, customer reviews, and CTA
- **About Us**: Company story, values, and why choose us sections
- **Our Team**: Team member profiles with hover effects
- **Packages Overview**: All 9 photography service categories
- **Individual Package Pages**: Detailed pricing tiers for each service
- **Contact Us**: Contact form and business information

### Design & Styling
- **Exact Color Matching**: Primary yellow (#FFC300), black, and white color scheme
- **Typography**: Archivo Black for headings, Work Sans for body text
- **Animations**: Smooth hover effects, transitions, and scroll animations
- **Responsive Design**: Mobile-first approach with hamburger menu
- **Modern UI**: Cards, gradients, shadows, and curved section dividers

### Interactive Features
- Sticky navigation with dropdown menus
- Scroll-to-top button
- Hover effects on cards and images
- Mobile-responsive hamburger menu
- Smooth scrolling and page transitions

## 📦 Technologies Used

- **React 18**: Modern React with hooks
- **React Router DOM**: Client-side routing
- **Vite**: Fast build tool and dev server
- **CSS3**: Custom CSS with CSS variables
- **Google Fonts**: Archivo Black & Work Sans

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
cd faridism-clone
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to:
```
http://localhost:5173
```

### Build for Production

```bash
npm run build
```

The production-ready files will be in the `dist` folder.

## 📁 Project Structure

```
faridism-clone/
├── public/
├── src/
│   ├── components/
│   │   ├── Navigation.jsx
│   │   ├── Navigation.css
│   │   ├── Footer.jsx
│   │   └── Footer.css
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Home.css
│   │   ├── AboutUs.jsx
│   │   ├── AboutUs.css
│   │   ├── OurTeam.jsx
│   │   ├── OurTeam.css
│   │   ├── Packages.jsx
│   │   ├── Packages.css
│   │   ├── PackagePage.jsx
│   │   ├── PackagePage.css
│   │   ├── ContactUs.jsx
│   │   └── ContactUs.css
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
└── README.md
```

## 🎨 Design System

### Colors
- **Primary Yellow**: `#FFC300`
- **Primary Dark**: `#E6B000`
- **Black**: `#000000`
- **White**: `#FFFFFF`
- **Text**: `#333333`
- **Text Light**: `#666666`
- **Gray Light**: `#F5F5F5`

### Typography
- **Headings**: Archivo Black, sans-serif
- **Body**: Work Sans, sans-serif

### Spacing Scale
- XS: 0.5rem
- SM: 1rem
- MD: 2rem
- LG: 4rem
- XL: 6rem

## 📱 Pages & Routes

| Route | Page | Description |
|-------|------|-------------|
| `/` | Home | Main landing page with hero and services |
| `/about-us` | About Us | Company information and values |
| `/our-team` | Our Team | Team member profiles |
| `/packages` | Packages | Overview of all service packages |
| `/packages/solemnization` | Solemnization | Detailed package page |
| `/packages/wedding-reception` | Wedding Reception | Detailed package page |
| `/packages/pre-wedding` | Pre/Post Wedding | Detailed package page |
| `/packages/engagement` | Engagement | Detailed package page |
| `/packages/special-event` | Special Event | Detailed package page |
| `/packages/new-born` | New Born | Detailed package page |
| `/packages/studio` | Studio | Detailed package page |
| `/packages/graduation` | Graduation | Detailed package page |
| `/packages/portraiture` | Portraiture | Detailed package page |
| `/contact-us` | Contact Us | Contact form and information |

## 🎯 Key Features Implemented

### Navigation
- ✅ Sticky header with scroll effect
- ✅ Dropdown menus for "About Us" and "Our Packages"
- ✅ Mobile hamburger menu
- ✅ Active route highlighting

### Home Page
- ✅ Full-screen hero with parallax effect
- ✅ Service cards with hover animations
- ✅ USP section with quote marks
- ✅ 3-step process with large numbers
- ✅ Customer reviews grid
- ✅ Multiple CTAs

### Package Pages
- ✅ Dynamic routing for all 9 services
- ✅ Pricing tiers (Basic, Premium, Deluxe)
- ✅ Feature lists with checkmarks
- ✅ "Book Now" CTAs

### Contact Page
- ✅ Functional contact form
- ✅ Contact information cards
- ✅ Social media links
- ✅ Form validation

### Responsive Design
- ✅ Mobile-first approach
- ✅ Breakpoints at 768px
- ✅ Hamburger menu on mobile
- ✅ Stacked layouts on small screens

## 🔧 Customization

### Changing Colors
Edit the CSS variables in `src/index.css`:
```css
:root {
  --color-primary: #FFC300;
  --color-primary-dark: #E6B000;
  /* ... other colors */
}
```

### Adding New Pages
1. Create a new component in `src/pages/`
2. Add the route in `src/App.jsx`
3. Update navigation in `src/components/Navigation.jsx`

### Modifying Package Content
Edit the `packages` object in `src/pages/PackagePage.jsx` to update pricing, features, or add new packages.

## 📝 SEO Optimization

The site includes:
- Meta description and keywords
- Open Graph tags for social sharing
- Semantic HTML structure
- Descriptive page titles
- Alt text for images

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

This is a clone project created for educational purposes. The original design belongs to [Faridism Production](https://faridism.com/).

## 🤝 Contributing

This is a demonstration project. Feel free to fork and modify for your own use.

## 📧 Contact

For questions or feedback about this clone project, please refer to the original [Faridism website](https://faridism.com/contact-us/).

---

**Note**: This is a front-end clone. Images are sourced from Unsplash. For a production deployment, replace placeholder images with actual photography from Faridism Production.
