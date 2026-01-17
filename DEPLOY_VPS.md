# Hướng dẫn Deploy lên VPS

## 1. Cài đặt trên VPS

### Cài đặt Node.js và PM2
```bash
# Cài Node.js (nếu chưa có)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Cài PM2 để quản lý process
sudo npm install -g pm2
```

### Cài đặt Nginx
```bash
sudo apt update
sudo apt install nginx -y
```

## 2. Setup Project

### Clone và cài đặt dependencies
```bash
cd /var/www
git clone <your-repo-url> abcxyz1
cd abcxyz1
npm install
```

### Build project
```bash
npm run build
```

## 3. Cấu hình Nginx

### Copy nginx config
```bash
sudo cp nginx.conf /etc/nginx/sites-available/abcxyz1
sudo ln -s /etc/nginx/sites-available/abcxyz1 /etc/nginx/sites-enabled/
```

### Test và reload nginx
```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 4. Chạy Server với PM2

```bash
# Start server với PM2
pm2 start server.js --name abcxyz1

# Lưu PM2 config để tự động start khi reboot
pm2 save
pm2 startup
```

## 5. Kiểm tra

- Truy cập http://your-server-ip để kiểm tra
- Check logs: `pm2 logs abcxyz1`
- Check nginx logs: `sudo tail -f /var/log/nginx/abcxyz1-access.log`

## 6. Cập nhật code

```bash
cd /var/www/abcxyz1
git pull
npm install
npm run build
pm2 restart abcxyz1
```

## 7. SSL với Let's Encrypt (Optional)

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```

