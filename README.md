# Student Grade Calculator

A polished static grade calculator web app with a clean Tailwind UI.

## ✅ Project Overview
This project lets users enter a student name and marks for Math, Physics, and Chemistry, then calculates:
- Total marks out of 300
- Average percentage
- Final letter grade
- Pass/Fail status

## 🎨 Features
- Responsive Tailwind CSS UI
- Smooth result reveal animation
- Inline validation for missing student name
- Grade color highlight based on average score

## 🚀 Run Locally
1. Open `index.html` in your browser.
2. Or serve it from a local development server:
   - With Python 3:
     ```sh
     python -m http.server 8000
     ```
   - Then visit: `http://localhost:8000`

## 📦 Repository Setup
1. Open a terminal in this folder.
2. Initialize Git:
   ```sh
   git init
   git add .
   git commit -m "Initial commit: add student grade calculator"
   ```
3. Create a new GitHub repository and add it as a remote:
   ```sh
   git remote add origin https://github.com/<your-username>/grade-calculator.git
   git branch -M main
   git push -u origin main
   ```

## 🌐 Deployment
You can deploy this static app to GitHub Pages, Netlify, or Vercel.

### GitHub Pages
1. Push to GitHub.
2. In repo settings, enable GitHub Pages from the `main` branch.

### Netlify / Vercel
1. Connect your repository.
2. Set build command to none.
3. Use `index.html` as the publish root.

## 🧩 Notes
- The app is intentionally static and requires no build tools.
- Tailwind is loaded from CDN for fast setup.

## 📄 License
MIT License
