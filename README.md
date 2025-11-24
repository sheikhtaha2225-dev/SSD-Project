# SSD-Project
# 🚀 How to Start the Secure Chatbot Project

## Quick Start Guide

Follow these steps to get the secure chatbot running on your machine.

---

## Prerequisites

- **Node.js 18+** and npm (for frontend)
- **Python 3.11+** (for backend)
- **SQLite 3** (usually pre-installed)

---

## Step 1: Start the Backend API

Open a terminal and run:

```bash
# Navigate to the API directory
cd secure-chatbot/services/api

# Create a virtual environment (if you haven't already)
python -m venv venv

# Activate the virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the API server
uvicorn main:app --reload --port 8000
```

✅ **Success indicators:**
- You should see: `Uvicorn running on http://127.0.0.1:8000`
- Visit `http://localhost:8000/docs` to see the API documentation
- The database will be automatically seeded with default roles and an admin user

**Keep this terminal open** - the API needs to keep running.

---

## Step 2: Start the Frontend

Open a **new terminal** (keep the backend running) and run:

```bash
# Navigate to the frontend directory
cd secure-chatbot/frontend

# Install dependencies (first time only)
npm install

# Start the development server
npm run dev
```

✅ **Success indicators:**
- You should see: `Local: http://localhost:3000`
- The browser may automatically open to the login page

---

## Step 3: Log In

1. Open your browser and go to: **http://localhost:3000**
2. You'll see the login page
3. Use these default credentials:

| Field | Value |
|-------|-------|
| **Username** | `admin` |
| **Password** | `Admin123!` |
| **MFA Code** | `123456` |

4. After entering username and password, you'll be prompted for MFA
5. Enter the MFA code: `123456`
6. You'll be redirected to the Dashboard

---

## What You'll See

- **Dashboard**: Overview of messages, blocked queries, audit entries, and active users
- **Chat**: Secure chatbot interface with policy enforcement
- **Admin Panel**: Manage users, policies, and system settings (Admin role only)
- **Audit Logs**: View tamper-evident audit trail (Admin/Auditor/Operator roles)
- **Team Info**: Project information and team details

---

## Optional: Environment Variables

Create a `.env` file in the project root (`secure-chatbot/.env`) to customize settings:

```env
# JWT Security
JWT_SECRET_KEY=your-super-secret-key-change-this-in-production
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_MINUTES=10080

# CORS (comma-separated origins)
CORS_ORIGINS=http://localhost:3000

# Database (defaults to database/mydatabase.db)
DATABASE_URL=sqlite:///../database/mydatabase.db
```

**Note:** The app works with defaults, so this is optional for development.

---

## Optional: Docker Compose

If you prefer running everything in Docker:

```bash
# From project root
cd secure-chatbot
docker-compose up --build
```

This will:
- Build and run the API in a container
- Mount the database for persistence
- Expose the API on port 8000

You'll still need to run the frontend separately (or add it to docker-compose).

---

## Troubleshooting

### Backend Issues

**Port 8000 already in use:**
```bash
# Use a different port
uvicorn main:app --reload --port 8001
# Then update frontend/vite.config.ts proxy target to http://localhost:8001
```

**Database errors:**
- Ensure `database/mydatabase.db` exists
- The database is auto-created and seeded on first startup
- If issues persist, delete the database file and restart the API

**Module not found:**
```bash
# Reinstall dependencies
pip install -r requirements.txt
```

### Frontend Issues

**Port 3000 already in use:**
- Change port in `frontend/vite.config.ts`:
  ```typescript
  server: {
    port: 3001,
  }
  ```

**API connection errors:**
- Verify backend is running at `http://localhost:8000`
- Check browser console for CORS errors
- Ensure `CORS_ORIGINS` includes `http://localhost:3000`

**npm install fails:**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

---

## Default Accounts

The system automatically seeds these accounts:

| Role | Username | Password | MFA Code |
|------|----------|----------|----------|
| Admin | `admin` | `Admin123!` | `123456` |

**⚠️ Security Note:** Change these credentials immediately in production!

---

## Next Steps

1. **Explore the UI**: Navigate through Dashboard, Chat, Admin Panel, and Audit Logs
2. **Test Chat**: Send messages and see policy enforcement in action
3. **Review Audit Logs**: Check the tamper-evident audit trail
4. **Manage Users**: Create new users or modify existing ones (Admin only)
5. **Configure Policies**: Enable/disable security policies (Admin only)

---

## Development Commands

### Backend
```bash
# Run with auto-reload
uvicorn main:app --reload --port 8000

# Run tests
pytest tests/

# Format code
black .
flake8 .
```

### Frontend
```bash
# Development server
npm run dev

# Production build
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

---

## Need Help?

- Check `README.md` for architecture details
- Review `RUN.md` for more detailed instructions
- See `docs/` folder for security documentation

---

**Happy coding! 🎉**

