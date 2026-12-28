# Mitra & Anil — Wedding Invitation 💍

Beautiful wedding invitation website for **B.Sai Mitra** and **J.T.Anil**'s wedding on **Saturday, 24th January 2027** at M.R.K. A/C Function Hall, Ballari.

🌐 **Live Site**: https://jtsanthosh0007.github.io/-mitra/

## ✨ Features

- 🎨 Elegant traditional Indian wedding design with animations
- 🌍 Multi-language support (English, Kannada, Telugu)
- 📱 Fully responsive - works on all devices
- 🎵 Background music player
- 📍 Interactive venue map with Google Maps integration
- ⏰ Live countdown to the wedding
- 💌 RSVP form for guests (requires backend)
- 🔗 Personalized invitations with `?to=Name` parameter
- 🎭 Smooth scroll animations with Lenis

## 🏗️ Project Structure

```
├── frontend/          # React application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/        # Page components
│   │   ├── lib/          # Utilities and content
│   │   └── App.js        # Main app component
│   ├── public/
│   │   └── assets/       # Images, videos, and static files
│   └── package.json
│
├── backend/           # FastAPI server
│   ├── server.py         # API endpoints for RSVP
│   ├── requirements.txt  # Python dependencies
│   └── .env.example      # Environment variables template
│
└── .github/
    └── workflows/
        └── deploy.yml    # Automated deployment to GitHub Pages
```

## 🚀 Quick Start

### Frontend Development

1. **Navigate to frontend folder**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   yarn install
   # or
   npm install
   ```

3. **Create environment file**
   ```bash
   cp .env.example .env
   ```

4. **Start development server**
   ```bash
   yarn start
   # or
   npm start
   ```

5. **Open in browser**
   - Local: http://localhost:3000
   - View with personalization: http://localhost:3000/?to=YourName

### Backend Development (Optional - for RSVP feature)

1. **Navigate to backend folder**
   ```bash
   cd backend
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Create environment file**
   ```bash
   cp .env.example .env
   ```

4. **Start MongoDB** (required)
   ```bash
   # Install and run MongoDB locally
   mongod
   ```

5. **Start backend server**
   ```bash
   python server.py
   # or
   uvicorn server:app --port 8001 --reload
   ```

## 🌐 Deployment

### Automatic Deployment (GitHub Actions)

This project is configured to automatically deploy to GitHub Pages when you push to the `main` branch.

1. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Set Source to `gh-pages` branch
   - Save

2. **Push to main branch**
   ```bash
   git add .
   git commit -m "Your commit message"
   git push origin main
   ```

3. **GitHub Actions will automatically:**
   - Build the React app
   - Deploy to GitHub Pages
   - Your site will be live at: `https://[username].github.io/[-mitra]/`

### Manual Build

```bash
cd frontend
PUBLIC_URL=/-mitra yarn build
cd build
cp index.html 404.html
touch .nojekyll
```

Then deploy the `build/` folder to your hosting service.

## 🎨 Customization

### Update Wedding Details

Edit `frontend/src/lib/content.js` to update:
- Names and family details
- Event dates and times
- Venue information
- Contact numbers
- Blessings and messages

The file contains content in three languages: English (`en`), Kannada (`kn`), and Telugu (`te`).

### Replace Images

Place your images in `frontend/public/assets/`:
- `couple.webp` - Couple illustration
- `ganesha.webp` - Ganesha blessing image
- `garland.webp` - Decorative garland
- `gopuram.webp` - Temple gopuram
- `elephants.webp` - Elephant decorations

### Change Colors & Styling

Edit `frontend/src/App.css` and component styles for color schemes and fonts.

## 📝 Environment Variables

### Frontend (`.env`)
```env
REACT_APP_BACKEND_URL=http://localhost:8001
REACT_APP_RSVP_WHATSAPP=
```

### Backend (`.env`)
```env
MONGO_URL=mongodb://localhost:27017
DB_NAME=wedding
CORS_ORIGINS=*
RSVP_ADMIN_KEY=your-secret-key
```

## 🛠️ Tech Stack

**Frontend:**
- React 19
- React Router for navigation
- Tailwind CSS for styling
- shadcn/ui components
- Framer Motion for animations
- Lenis for smooth scrolling
- Lucide React for icons

**Backend:**
- FastAPI (Python)
- MongoDB for database
- Motor (async MongoDB driver)
- Uvicorn server

## 📱 Personalized Invitations

Share personalized links with guests:
```
https://jtsanthosh0007.github.io/-mitra/?to=Rajesh
https://jtsanthosh0007.github.io/-mitra/?to=Priya%20Family
```

The guest's name will appear in the invitation!

## 👨‍💻 Development

**Available Scripts:**

```bash
# Frontend
yarn start       # Start dev server
yarn build       # Build for production
yarn test        # Run tests

# Backend
python server.py           # Start backend server
pytest                     # Run backend tests
black . && isort .        # Format Python code
```

## 📄 License

This project is personal and created for the wedding of Mitra & Anil.

## 💝 Wedding Details

- **Bride**: Chi.Kum.Sou. B.Sai Mitra
- **Groom**: Chi. J.T.Anil
- **Date**: Saturday, 24th January 2027
- **Time**: 9:00 AM - 9:45 AM (Kumbha Lagnam)
- **Venue**: M.R.K. A/C Function Hall, Near R.T.O. Office, Radio Park, Ballari

**With the Blessings of:**
Late Smt Bollu Narayanamma & Late Sri Bollu Palakshi Reddy

**Parents:**
- Smt Bollu Kavitha & Sri Bollu Dhanunjaya Reddy
- Smt. J.T.Saroja & Snj. T.Ramanjineya Shetty

---

Made with ❤️ for Mitra & Anil's Special Day
