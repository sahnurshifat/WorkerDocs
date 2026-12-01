WorkerDocs PWA (offline demo)
1. Upload this whole folder to any HTTPS host (Netlify Drop, Cloudflare Pages, GitHub Pages, Vercel).
2. Open the site on your phone. Android Chrome: Install app. iPhone Safari: Share, then Add to Home Screen.
3. After the first load it works offline. Data is stored on the device only. Use sample data only.

Sections: Payment History, Tax Information, My ID, Qualifications (front/back card uploads), Bank Details, Share Information, Sharing History.
Updating: the service worker is network-first, so a re-upload reaches users on their next online visit. If you change sw.js, bump the cache name (workerdocs-v2) too.
