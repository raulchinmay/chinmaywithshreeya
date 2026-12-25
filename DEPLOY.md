# chinmaywithshreeya.com deployment

Repo: raulchinmay/chinmaywithshreeya (CNAME already committed)
Domain: Namecheap, 1 year, auto-renew to verify OFF, verification email to click.

## GitHub Pages (Chase, in repo)
Settings > Pages > Build and deployment: Deploy from a branch > main / (root) > Save.
Custom domain: chinmaywithshreeya.com > Save. Enforce HTTPS once DNS check is green.

## Namecheap DNS (Chase login; no password in chat)
Domain List > chinmaywithshreeya.com > Manage > Advanced DNS.
Delete parking/redirect host records, then add:
- A Record, Host @, Value 185.199.108.153, TTL Automatic
- A Record, Host @, Value 185.199.109.153, TTL Automatic
- A Record, Host @, Value 185.199.110.153, TTL Automatic
- A Record, Host @, Value 185.199.111.153, TTL Automatic
- CNAME Record, Host www, Value raulchinmay.github.io, TTL Automatic

## RSVP + guest photos
GitHub Pages is static. Use Google Apps Script (see apps-script/Code.gs):
deploy as Web App, execute as Chase, access Anyone. RSVPs append to a Google Sheet;
photos save to a Drive folder. Static page POSTs JSON to the Web App URL.
Album window in current invite: uploads 9-14 Feb 2027 (hidden close to confirm).

## Surprise rule
Do not tell Shreeya/Laddoo about domain/website. Share final website directly.
