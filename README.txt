┌─────────────────────────────────────────────────────────┐
│   CHESTERTONS INDIA — GODADDY DEPLOYMENT PACKAGE        │
│   Ready to upload and launch immediately                 │
└─────────────────────────────────────────────────────────┘

CONTENTS
────────
index.html       Main website (all 9 pages, self-contained)
favicon.svg      Brand favicon (purple C mark)
.htaccess        Apache config (compression, cache, security)
robots.txt       SEO crawler instructions
sitemap.xml      XML sitemap (update domain before launch)
README.txt       This file

HOW TO DEPLOY ON GODADDY (5 steps)
───────────────────────────────────
1. Log in to GoDaddy → My Products → Web Hosting → Manage
2. Open File Manager → navigate to public_html folder
3. DELETE any existing index.html or index.php in public_html
4. Upload ALL files in this ZIP to public_html
5. Visit your domain — the site is live immediately

AFTER LAUNCH — UPDATE THESE
────────────────────────────
• sitemap.xml     Replace "chestertonsindia.com" with your actual domain
• robots.txt      Replace "chestertonsindia.com" with your actual domain
• .htaccess       Uncomment the HTTPS redirect lines after SSL is enabled
                  Uncomment www→non-www redirect and update domain name
• index.html      Search for "TBC" — update phone numbers and Mumbai address
                  when confirmed

TECHNICAL NOTES
───────────────
• The site is a single HTML file — no database, no PHP, no Node.js required
• All fonts (Adobe Caslon Pro), logos, and images are self-contained (embedded)
• The only external dependencies are Unsplash images (require internet connection)
• To replace Unsplash images with your own: swap the src= URLs in index.html
• Compatible with: GoDaddy shared hosting, Business hosting, VPS, WordPress hosting
• Tested on: Chrome, Safari, Firefox, Edge, iOS Safari, Android Chrome

CONTACT FIELDS TO FILL IN
──────────────────────────
Search "TBC" in index.html to find all placeholder content:
• Mumbai office address
• Phone number
• WhatsApp number
• Any team member actual photos (replace initials with real images)

CUSTOM DOMAIN SSL
──────────────────
In GoDaddy cPanel → SSL/TLS → enable free Let's Encrypt SSL
Then uncomment the HTTPS redirect in .htaccess

SUPPORT
───────
For any issues with the site, contact your web developer.
The site was built for Chestertons India Pvt. Ltd. — April 2026.
