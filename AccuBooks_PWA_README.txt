AccuBooks Pro PWA — Install Instructions
=========================================

Files:
  AccuBooks_Pro_PWA.html      — Main app
  accubooks-manifest.webmanifest
  accubooks-sw.js
  accubooks-icon-192.png
  accubooks-icon-512.png

To install as PWA (Add to Home Screen / Install App):
  Service workers require http://localhost or HTTPS (not file://).

  1. Open PowerShell in this Downloads folder
  2. Run: python -m http.server 8080
  3. Open browser: http://localhost:8080/AccuBooks_Pro_PWA.html
  4. Click "Install" banner or browser Install icon

The app works offline after first load. All data stays in your browser (localStorage).
