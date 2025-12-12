
# 🏋️ Gym & Diet Management System

A modern, full-stack gym and diet management system built with **React**, **Tailwind CSS**, **Framer Motion**, and **JSON Server**.

## ✨ Features

### 🔐 Three User Roles

1. **Admin Portal**
   - Manage users and trainers
   - CRUD operations for diet and workout plans
   - View memberships and payments
   - System-wide analytics and reports

2. **Trainer Portal**
   - View assigned clients
   - Create and update workout plans
   - Create and update diet plans
   - Approve daily logs
   - Track client progress

3. **User Portal**
   - View personalized workout plans
   - Access daily diet plans
   - Track meals and hydration
   - Monitor progress and achievements
   - View payment history

### 🎨 UI/UX Features

- **Modern Design**: Clean, white, card-based dashboard UI
- **Smooth Animations**: Framer Motion powered transitions
- **Responsive Layout**: Works on all screen sizes
- **Interactive Charts**: Recharts for data visualization
- **Glassmorphism Effects**: Modern visual aesthetics

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. **Clone or navigate to the project directory**

2. **Install Backend Dependencies**
```bash
cd backend
npm install
```

3. **Install Frontend Dependencies**
```bash
cd ../frontend
npm install
```

### Running the Application

**Option 1: Run Both Servers Separately**

Terminal 1 - Backend:
```bash
cd backend
npm start
```

Terminal 2 - Frontend:
```bash
cd frontend
npm run dev
```

**Option 2: Use the provided batch file (Windows)**
```bash
start-app.bat
```

### Access the Application

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3000

## 👥 Demo Credentials

### Admin Login
- Email: `admin@gym.com`
- Password: `admin`

### Trainer Login
- Email: `mike@gym.com`
- Password: `password123`

### User Login
- Email: `john@example.com`
- Password: `password123`

## 📁 Project Structure

```
gym-diet-system/
├── backend/
│   ├── db.json           # JSON Server database
│   ├── server.js         # Backend server
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/   # Reusable components
│   │   │   ├── Sidebar.jsx
│   │   │   ├── Topbar.jsx
│   │   │   └── StatCard.jsx
│   │   ├── pages/        # Page components
│   │   │   ├── LandingPage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── AdminUsers.jsx
│   │   │   ├── AdminTrainers.jsx
│   │   │   ├── AdminDietPlans.jsx
│   │   │   ├── AdminWorkoutPlans.jsx
│   │   │   ├── TrainerDashboard.jsx
│   │   │   └── UserDashboard.jsx
│   │   ├── layouts/      # Layout components
│   │   │   └── DashboardLayout.jsx
│   │   ├── services/     # API services
│   │   │   ├── config.js
│   │   │   ├── userService.js
│   │   │   ├── trainerService.js
│   │   │   ├── dietService.js
│   │   │   ├── workoutService.js
│   │   │   ├── membershipService.js
│   │   │   ├── paymentService.js
│   │   │   ├── notificationService.js
│   │   │   ├── logService.js
│   │   │   └── attendanceService.js
│   │   ├── context/      # React Context
│   │   │   └── AuthContext.jsx
│   │   ├── App.jsx       # Main app component
│   │   ├── main.jsx      # Entry point
│   │   └── index.css     # Global styles
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── vite.config.js
│   └── package.json
│
└── README.md
```

## 🛠️ Tech Stack

### Frontend
- **React** - UI library
- **React Router DOM** - Routing
- **Tailwind CSS** - Styling
- **Framer Motion** - Animations
- **Lucide React** - Icons
- **Recharts** - Charts and graphs
- **Vite** - Build tool

### Backend
- **JSON Server** - Mock REST API

## 📊 API Endpoints

All endpoints are available at `http://localhost:3000`

- `/users` - User management
- `/trainers` - Trainer management
- `/dietPlans` - Diet plan management
- `/workoutPlans` - Workout plan management
- `/memberships` - Membership management
- `/payments` - Payment records
- `/notifications` - Notifications
- `/achievements` - User achievements
- `/dailyLogs` - Daily activity logs
- `/attendance` - Attendance records
- `/calories` - Calorie tracking
- `/chat` - Chat messages

## 🎯 Key Features Implementation

### Authentication
- Context-based authentication
- Role-based access control
- Protected routes
- Persistent login (localStorage)

### Dashboard Components
- **StatCard**: Reusable statistics display
- **Charts**: Line charts, bar charts, pie charts
- **Tables**: Sortable, searchable data tables
- **Cards**: Animated, interactive cards

### Animations
- Page transitions
- Card hover effects
- Sidebar reveal
- Background gradient animations
- Stagger animations for lists

## 🔧 Customization

### Colors
Edit `tailwind.config.js` to customize the color scheme:
```js
theme: {
  extend: {
    colors: {
      primary: "#3b82f6", // Change this
    },
  },
}
```

### API URL
Edit `frontend/src/services/config.js`:
```js
export const API_URL = "http://localhost:3000";
```

## 📝 Development

### Adding New Pages
1. Create component in `src/pages/`
2. Import in `App.jsx`
3. Add route in appropriate role section

### Adding New API Services
1. Create service file in `src/services/`
2. Follow existing service pattern
3. Import and use in components

## 🐛 Troubleshooting

### Port Already in Use
If port 3000 or 5173 is already in use:
- Backend: Change port in `backend/server.js`
- Frontend: Vite will automatically suggest an alternative port

### Module Not Found
```bash
cd frontend
rm -rf node_modules package-lock.json
npm install
```

### Tailwind Not Working
Ensure `index.css` is imported in `main.jsx` and contains:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## 📄 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork, modify, and use this project for your own purposes!

---

**Built with ❤️ for fitness enthusiasts and gym management**
## cd "c:\Users\garla\Downloads\New folder\backend"
npm start
## cd "c:\Users\garla\Downloads\New folder\frontend"
npm run dev
## cd "c:\Users\garla\Downloads\New folder"
.\start-app.bat