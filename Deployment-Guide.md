# FastAPI Deployment Guide with Systemd and Nginx

This guide will walk you through deploying a FastAPI application using Gunicorn with Uvicorn workers, systemd for process management, and Nginx as a reverse proxy with SSL certificates.

## Prerequisites

- Ubuntu/Debian server
- FastAPI application ready for deployment
- Domain name pointing to your server
- Root or sudo access

## Step 1: Project Structure

Ensure your FastAPI project is located at:
```
/home/tayyab/toon/illustration/
```

And your virtual environment is at:
```
/home/tayyab/toon/venv/
```

## Step 2: Create Systemd Socket Configuration

Create the socket file to handle incoming connections:

```bash
sudo nano /etc/systemd/system/illustration.socket
```

Add the following content:

```ini
[Unit]
Description=illustration socket

[Socket]
ListenStream=/run/illustration.sock

[Install]
WantedBy=sockets.target
```

## Step 3: Create Systemd Service Configuration

Create the service file to run your FastAPI application:

```bash
sudo nano /etc/systemd/system/illustration.service
```

Add the following content:

```ini
[Unit]
Description=illustration daemon
Requires=illustration.socket
After=network.target

[Service]
User=tayyab
Group=www-data
WorkingDirectory=/home/tayyab/toon/illustration
ExecStart=/home/tayyab/toon/venv/bin/gunicorn \
          --workers 2 \
          -k uvicorn.workers.UvicornWorker \
          --bind unix:/run/illustration.sock \
          app:app

[Install]
WantedBy=multi-user.target
```

## Step 4: Configure Nginx

Create an Nginx configuration file for your site:

```bash
sudo nano /etc/nginx/sites-available/illustration
```

Add the following configuration:

```nginx
server {
    server_name illustration.xen-studios.com;

    location = /favicon.ico { 
        access_log off; 
        log_not_found off; 
    }
    
    location /output/ {
        root /home/tayyab/toon/illustration;
    }

    location / {
        include proxy_params;
        proxy_connect_timeout 300;
        proxy_read_timeout 300;
        proxy_send_timeout 300;
        send_timeout 300;
        proxy_buffering off;
        proxy_pass http://unix:/run/illustration.sock;
    }
}
```

## Step 5: Enable Nginx Site

Create a symbolic link to enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/illustration /etc/nginx/sites-enabled/
```

Test Nginx configuration:

```bash
sudo nginx -t
```

If successful, reload Nginx:

```bash
sudo systemctl reload nginx
```

## Step 6: Start and Enable Services

Start the socket service:

```bash
sudo systemctl start illustration.socket
sudo systemctl enable illustration.socket
```

Check the socket status:

```bash
sudo systemctl status illustration.socket
```

Verify the socket file exists:

```bash
file /run/illustration.sock
```

Check socket logs if needed:

```bash
sudo journalctl -u illustration.socket
```

## Step 7: Test the Application

Test the Unix socket connection:

```bash
curl --unix-socket /run/illustration.sock localhost
```

Check the service status:

```bash
sudo systemctl status illustration
```

## Step 8: Install SSL Certificate with Certbot

Install Certbot and its Nginx plugin:

```bash
sudo apt install python3 python3-venv libaugeas0
sudo python3 -m venv /opt/certbot/
sudo /opt/certbot/bin/pip install --upgrade pip
sudo /opt/certbot/bin/pip install certbot certbot-nginx
sudo ln -s /opt/certbot/bin/certbot /usr/bin/certbot
```

Obtain SSL certificate:

```bash
sudo certbot --nginx
```

Or for specific domains:

```bash
sudo certbot --nginx -d illustration.xen-studios.com
```

## Step 9: Service Management Commands

### Reload Configuration
When you make changes to the service file:

```bash
sudo systemctl daemon-reload
```

### Restart Service
To restart your application:

```bash
sudo systemctl restart illustration
```

### View Logs
To check application logs:

```bash
sudo journalctl -u illustration -f
```

### Stop/Start Services
```bash
sudo systemctl stop illustration
sudo systemctl start illustration
```

## Troubleshooting

1. **Check socket permissions**: Ensure the socket file has correct permissions
2. **Verify user/group**: Make sure the `tayyab` user and `www-data` group exist
3. **Check application logs**: Use `journalctl` to view detailed error messages
4. **Test Nginx config**: Always run `sudo nginx -t` before reloading
5. **Firewall**: Ensure ports 80 and 443 are open for HTTP/HTTPS traffic

## Notes

- **Socket location**: `/run/illustration.sock`
- **Workers**: Currently set to 2, adjust based on your server resources
- **Timeouts**: Set to 300 seconds for long-running requests

Your FastAPI application should now be running securely with automatic startup, process management, and SSL encryption!
