# 1. Elastic IP

Check whether you already finished this before allocating a new one (unassociated Elastic IPs incur a charge, and since Feb 2024 AWS charges for all public IPv4 addresses anyway).

Check: EC2 console → Instances → select your instance. If the Elastic IP field is populated, you’re done. Or EC2 → Elastic IPs and see whether one is listed and associated with your instance.
If not: Elastic IPs → Allocate Elastic IP address → Allocate. Then select it → Actions → Associate Elastic IP address → pick your instance → Associate.
Afterward, use the new address everywhere. Associating replaces the old auto-assigned public IP, so the one you’ve been testing with will stop working.

# 2. HTTPS/WSS 

You will need a domain. It won’t issue certs for a bare IP. A cheap domain (or a free subdomain from something like DuckDNS) pointed at your Elastic IP works. This is another reason to do the Elastic IP first.

Caddy is the simplest path since it handles certs and WebSocket proxying automatically:

yourdomain.com {
    reverse_proxy localhost:8000
}

Then:

Security group: open 80 and 443 (both IPv4 and IPv6). Port 80 is required for the certificate challenge.
Point your domain’s A record at the Elastic IP.
sudo systemctl enable --now caddy (or reload after editing the Caddyfile).
Once https://yourdomain.com works, including the WebSocket, close port 8000 in the security group.
Change the service to bind locally so the app can’t be reached directly even if the group is misconfigured: --host 127.0.0.1 in ExecStart, then sudo systemctl daemon-reload && sudo systemctl restart gameboard.

# 2.a: Install Caddy

Caddy isn’t in the default Amazon Linux repos, so use the static binary. Check your architecture first:

bash:

>uname -m   # x86_64 → amd64, aarch64 → arm64

bash:

>sudo curl -L -o /usr/local/bin/caddy \
>  "https://caddyserver.com/api/download?os=linux&arch=amd64"   # use arm64 if aarch64
>sudo chmod +x /usr/local/bin/caddy
>caddy version
>
>sudo groupadd --system caddy
>sudo useradd --system --gid caddy --create-home --home-dir /var/lib/caddy \
>  --shell /usr/sbin/nologin caddy
>sudo mkdir -p /etc/caddy

# 2.b: Caddyfile
bash:

>sudo tee /etc/caddy/Caddyfile >/dev/null <<'EOF'
>yourhost.example.com {
>    reverse_proxy 127.0.0.1:8000
>}
>EOF

Replace the hostname. Caddy upgrades WebSocket connections automatically, so /ws needs no special config.

# 2.c: systemd unit
bash:

>sudo tee /etc/systemd/system/caddy.service >/dev/null <<'EOF'
>[Unit]
>Description=Caddy
>After=network-online.target
>Wants=network-online.target
>
>[Service]
>User=caddy
>Group=caddy
>ExecStart=/usr/local/bin/caddy run --environ --config /etc/caddy/Caddyfile
>ExecReload=/usr/local/bin/caddy reload --config /etc/caddy/Caddyfile --force
>AmbientCapabilities=CAP_NET_BIND_SERVICE
>Restart=on-failure
>LimitNOFILE=1048576
>
>[Install]
>WantedBy=multi-user.target
>EOF
>
>sudo systemctl daemon-reload
>sudo systemctl enable --now caddy
>sudo journalctl -u caddy -f

In the logs you should see it obtain a certificate within a few seconds. If it fails, the usual causes are DNS not pointing at the instance yet, or port 80/443 not open in the security group.