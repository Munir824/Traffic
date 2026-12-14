TRAFFIC - installable web app

To install it as an app in Chrome it must be served over HTTPS (or localhost):
1. Upload this whole folder to any static host (Netlify Drop, GitHub Pages, Cloudflare Pages, Vercel...).
2. Open the web address in Chrome. Use
   Chrome's menu > "Install app" / "Add to Home screen".
Quick test on a computer: run  python3 -m http.server  inside this folder and open http://localhost:8000
