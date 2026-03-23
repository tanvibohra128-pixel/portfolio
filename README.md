# Personal Portfolio Website (HTML/CSS/JS)

A modern, responsive personal portfolio website built with vanilla HTML, CSS, and JavaScript.

## Features

- **Frontend**: Pure HTML, CSS, and JavaScript
- **Backend**: Node.js with Express, MongoDB for data storage
- **UI/UX**: Clean, minimalist design with dark/light mode toggle
- **Responsive**: Fully responsive design for mobile and desktop
- **Sections**: Hero, About, Skills, Projects, Experience, Contact
- **Contact Form**: Integrated contact form with backend submission
- **Dynamic Projects**: Projects fetched from backend API
- **SEO Friendly**: Optimized for search engines
- **Animations**: Smooth CSS animations and transitions

## Tech Stack

### Frontend
- HTML5
- CSS3 (Modern CSS with Grid, Flexbox, Custom Properties)
- Vanilla JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts (Inter)

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- CORS
- Dotenv

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or MongoDB Atlas)

### Installation

1. Clone the repository
2. Install backend dependencies:
   ```bash
   cd backend
   npm install
   ```
3. Install frontend dependencies (for development server):
   ```bash
   cd portfolio-html
   npm install
   ```

### Environment Setup

Create a `.env` file in the backend directory:
```
MONGODB_URI=mongodb://localhost:27017/portfolio
PORT=5000
```

### Running the Application

1. Start the backend server:
   ```bash
   cd backend
   npm run dev
   ```

2. Start the frontend development server:
   ```bash
   cd portfolio-html
   npm run dev
   ```

Open [http://localhost:3000](http://localhost:3000) to view the portfolio.

## Project Structure

```
portfolio-html/
├── index.html          # Main HTML file
├── styles.css          # Main stylesheet
├── script.js           # Main JavaScript file
├── package.json        # Dependencies and scripts
└── README.md          # This file

backend/
├── models/
│   ├── Project.js
│   └── Contact.js
├── routes/
│   ├── projects.js
│   └── contact.js
├── server.js
├── package.json
└── .env
```

## Features Explained

### Dark/Light Mode
- Toggle between dark and light themes
- Preference saved in localStorage
- Smooth transitions between themes

### Responsive Design
- Mobile-first approach
- Flexible grid layouts
- Optimized for all screen sizes

### Contact Form
- Client-side validation
- AJAX submission to backend
- Success/error feedback

### Dynamic Projects
- Fetched from REST API
- Loading states and error handling
- Responsive project cards

### Smooth Animations
- CSS transitions and transforms
- Intersection Observer for scroll animations
- Hover effects and micro-interactions

## Customization

- Update personal information in `index.html`
- Modify colors and styles in `styles.css`
- Add new sections or features in `script.js`
- Customize the backend API endpoints

## Deployment

### Frontend (Netlify/Vercel)
1. Upload the `portfolio-html` folder to your hosting provider
2. Update API URLs in `script.js` to point to your deployed backend

### Backend (Render/Railway)
1. Deploy the `backend` folder to Render or Railway
2. Update MongoDB URI for production

### Database (MongoDB Atlas)
1. Create a MongoDB Atlas cluster
2. Update the `MONGODB_URI` in production environment

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the [MIT License](LICENSE).