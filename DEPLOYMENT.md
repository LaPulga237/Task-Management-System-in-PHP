# Vercel Deployment Guide

This project has been converted to work with Vercel using Node.js and Express.

## Prerequisites
- Node.js 18+ installed locally
- Vercel account and CLI
- MySQL database (can use PlanetScale or similar MySQL hosting)

## Local Setup

1. Install dependencies:
```bash
npm install
```

2. Create `.env` file with your database credentials:
```
DB_HOST=your-db-host.com
DB_USER=your-db-user
DB_PASS=your-db-password
DB_NAME=task_management_db
PORT=3000
```

3. Run locally:
```bash
npm start
```

## Deploying to Vercel

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Deploy
```bash
vercel
```

### Step 3: Configure Environment Variables in Vercel Dashboard
1. Go to your Vercel project settings
2. Add environment variables:
   - `DB_HOST` - Your database host
   - `DB_USER` - Database username
   - `DB_PASS` - Database password
   - `DB_NAME` - Database name
   - `NODE_ENV` - Set to `production`

### Step 4: Configure Database Access
Ensure your database server allows connections from Vercel's IP addresses:
- For PlanetScale MySQL: Add Vercel IP addresses in security settings
- For other hosts: Configure firewall rules to allow Vercel connections

## Database Migration from localhost
To move from local MySQL to a cloud database:
1. Export local database: `mysqldump -u root task_management_db > backup.sql`
2. Import to cloud database using your provider's interface
3. Update `DB_HOST` environment variable to point to cloud database

## Troubleshooting

### "Cannot find module" errors
```bash
npm install
```

### Database connection errors
- Verify environment variables are set correctly in Vercel dashboard
- Check that your database server allows remote connections
- Ensure database host is accessible from Vercel (not localhost)

### File not found (404) errors
- Ensure HTML files are in the `public/` directory
- Update routes in server.js if needed

## Converting HTML files to API calls

The PHP files have been converted to API endpoints. Update your HTML/JavaScript files to use:
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/tasks/:userId` - Get user's tasks
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/:taskId` - Update task
- `DELETE /api/tasks/:taskId` - Delete task

Example JavaScript fetch calls:
```javascript
// Register
fetch('/api/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name, email, password })
})

// Login
fetch('/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email, password })
})

// Get tasks
fetch(`/api/tasks/${userId}`)

// Create task
fetch('/api/tasks', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ user_id, title, description })
})
```
