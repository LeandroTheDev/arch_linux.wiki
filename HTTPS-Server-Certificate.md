- sudo pacman -S certbot certbot-nginx nginx
- edit ``/etc/nginx/sites-enabled/your-server-name.conf``
```
server {
    listen 80;
    server_name your.server.domain;

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name your.server.domain;

    ssl_certificate /etc/letsencrypt/live/your.server.domainfullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your.server.domain/privkey.pem;

    location / {
        proxy_pass http://localhost:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```
- sudo systemctl enable nginx
- sudo systemctl start nginx
- don't forget to open the ports 80 and 443!
- sudo certbot --nginx -d your.server.domain