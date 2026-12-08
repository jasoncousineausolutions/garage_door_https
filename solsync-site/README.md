# solsync.ca

Static one-page site for Sol Sync. No build step.

## Deploy on Cloudflare Pages
1. Move this folder into its own repo (recommended), or keep it here.
2. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git.
3. Build command: none. Output directory: `/` (or `solsync-site` if kept in a shared repo).
4. After first deploy: Pages project → Custom domains → add `solsync.ca` and `www.solsync.ca`.
5. At easyDNS, change the domain's nameservers to the two Cloudflare gives you when you add `solsync.ca` as a site (Free plan).
6. Optional: Cloudflare → Email → Email Routing to forward `ilona@solsync.ca` to her Gmail.
