# Reach Sellbird's own dashboard from anywhere (Cloudflare Tunnel)

Sellbird's dashboard listens only on 127.0.0.1:5555 on the server. Keep it that way. A tunnel carries it out to a hostname without opening any port, and Cloudflare Access puts a login in front. Steps below need a domain you manage in Cloudflare. Check Cloudflare's current docs for exact menus, they change.

Simplest safe option, no domain needed: `ssh -L 5555:127.0.0.1:5555 ubuntu@SERVER_IP`, then on the server run `sellbird dashboard --url` and open the link on your computer.

Tunnel option:
1. Cloudflare dashboard: Zero Trust > Networks > Tunnels > Create tunnel (Cloudflared). Name it `sellbird`.
2. Install `cloudflared` on the server with the command Cloudflare shows. Use the ARM or AMD package that matches `uname -m`.
3. Public hostname: `sellbird.yourdomain.com`, service `http://127.0.0.1:5555`.
4. Zero Trust > Access > Applications > Self-hosted, same hostname. Policy: Allow only your own email (one-time PIN). Do this BEFORE using the tunnel.
5. Sellbird's link still carries its private token after `#token=`. Anyone with it can use the dashboard, so only get it from `sellbird dashboard --url` on the server, and never paste it in chat. Do not use a "quick tunnel" (trycloudflare.com): it has no login.
6. Keep `sellbird run` off until you are ready. Approvals stay in the Outbox.
