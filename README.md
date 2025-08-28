# 🚀 FastAPI Deployment on EC2 with Nginx, SSL & CORS

## 1. Prepare EC2 Instance
Launch an Ubuntu EC2 instance (`t2.micro` is fine for testing).

Allow inbound ports in Security Group:

- `22` → SSH  
- `80` → HTTP  
- `443` → HTTPS  

SSH into your instance:
```bash
ssh -i your-key.pem ubuntu@your-ec2-ip


## 2. Install Dependencies

sudo apt update && sudo apt upgrade -y
sudo apt install -y python3-pip python3-venv nginx certbot python3-certbot-nginx git

## 3. Setup FastAPI App
cd ~
git clone https://github.com/your/repo.git fastapi-app
cd fastapi-app
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

## 4. Run with Uvicorn (systemd service)

cd ~
git clone https://github.com/your/repo.git fastapi-app
cd fastapi-app
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

sudo nano /etc/systemd/system/fastapi.service

### Edit the service add the following

[Unit]
Description=FastAPI app
After=network.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/fastapi-app
Environment="PATH=/home/ubuntu/fastapi-app/venv/bin"
ExecStart=/home/ubuntu/fastapi-app/venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000

[Install]
WantedBy=multi-user.target

### Enable and start

sudo systemctl daemon-reload
sudo systemctl enable fastapi
sudo systemctl start fastapi
sudo systemctl status fastapi

## 5.Configure Nginx Reverse Proxy

`sudo nano /etc/nginx/sites-available/fastapi
`
Enable the site
` sudo ln -s /etc/nginx/sites-available/fastapi /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
`
## 6 Setup SSL with Let’s Encrypt
 
` sudo certbot --nginx -d yourdomain.com

Certbot will:
  Install SSL cert
  Auto-configure Nginx
  Setup auto-renewal
  Check renewal:
`sudo certbot renew --dry-run`

## 8. CORS Issue (Nginx Handling Instead of FastAPI)

Handle CORS directly in Nginx instead of FastAPI, update your config:
`
server {
    server_name api.yourdomain.com;

    location / {
        # Handle preflight requests
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' 'https://app.jobslate.com' always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization' always;
            add_header 'Access-Control-Max-Age' 1728000 always;
            add_header 'Content-Type' 'text/plain; charset=utf-8' always;
            add_header 'Content-Length' 0 always;
            return 204;
        }

        # Add CORS headers for actual requests
        add_header 'Access-Control-Allow-Origin' 'https://app.jobslate.com' always;
        add_header 'Access-Control-Allow-Credentials' 'true' always;

        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/api.yourapp.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.jobslate.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}
`
Note: Database on this is hosted locally. You may configure your own 
