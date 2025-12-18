# 🚀 Deployment Guide

This guide covers multiple options for deploying the Hospital EHR System.

## 📋 Table of Contents
- [GitHub Pages](#github-pages)
- [Netlify](#netlify)
- [Vercel](#vercel)
- [Local Server](#local-server)
- [Production Deployment](#production-deployment)

---

## 🌐 GitHub Pages

The easiest way to deploy since the app is a single HTML file.

### Method 1: Direct Deployment

1. **Push your code to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click `Settings` → `Pages`
   - Under "Source", select `main` branch
   - Click `Save`

3. **Access your site**
   - Your site will be available at: `https://yourusername.github.io/medical-ehr-system/`
   - May take a few minutes to deploy

### Method 2: GitHub Actions (Optional)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

---

## 🎯 Netlify

Fast and easy deployment with continuous integration.

### Quick Deploy

1. **Sign up/Login to Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Sign up with GitHub

2. **New Site from Git**
   - Click "New site from Git"
   - Choose GitHub
   - Select your repository

3. **Configure Build Settings**
   ```
   Build command: (leave empty)
   Publish directory: ./
   ```

4. **Deploy!**
   - Click "Deploy site"
   - Your site will be live at: `your-site-name.netlify.app`

### Netlify CLI Method

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Deploy
netlify deploy --prod
```

### Custom Domain (Optional)

1. Go to `Site settings` → `Domain management`
2. Click `Add custom domain`
3. Follow DNS configuration instructions

---

## ▲ Vercel

Similar to Netlify with excellent performance.

### Deploy with Vercel

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   vercel
   ```

4. **Production Deploy**
   ```bash
   vercel --prod
   ```

### Vercel Dashboard Method

1. Go to [vercel.com](https://vercel.com)
2. Click "Import Project"
3. Select your GitHub repository
4. Configure:
   ```
   Framework Preset: Other
   Build Command: (leave empty)
   Output Directory: ./
   ```
5. Click "Deploy"

---

## 💻 Local Server

For development and testing.

### Python Server

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Access at: `http://localhost:8000`

### Node.js Server

```bash
# Install http-server globally
npm install -g http-server

# Run server
http-server

# Or with specific port
http-server -p 8000
```

### PHP Server

```bash
php -S localhost:8000
```

### Using VS Code

1. Install "Live Server" extension
2. Right-click `index.html`
3. Select "Open with Live Server"

---

## 🏭 Production Deployment

**⚠️ CRITICAL**: Before production deployment with real patient data:

### Prerequisites Checklist

- [ ] Backend API implemented
- [ ] Database configured with encryption
- [ ] HTTPS/SSL certificate installed
- [ ] Authentication system active
- [ ] HIPAA compliance verified
- [ ] Security audit completed
- [ ] Backup system configured
- [ ] Monitoring/logging enabled
- [ ] Legal review completed
- [ ] Staff training completed

### Recommended Architecture

```
┌─────────────┐
│   Client    │ (React Frontend)
│  (Browser)  │
└──────┬──────┘
       │ HTTPS
       ▼
┌─────────────┐
│   Nginx/    │ (Reverse Proxy + SSL)
│   Apache    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Backend   │ (Node.js/Python/Java)
│     API     │ (REST/GraphQL)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Database   │ (PostgreSQL/MySQL)
│  Encrypted  │
└─────────────┘
```

### Server Configuration

#### Nginx Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src 'self' https:; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://unpkg.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com;" always;

    root /var/www/ehr-system;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}
```

#### Apache Configuration

```apache
<VirtualHost *:443>
    ServerName your-domain.com
    DocumentRoot /var/www/ehr-system

    SSLEngine on
    SSLCertificateFile /path/to/cert.pem
    SSLCertificateKeyFile /path/to/key.pem

    # Security Headers
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-XSS-Protection "1; mode=block"
    Header always set Referrer-Policy "no-referrer-when-downgrade"

    <Directory /var/www/ehr-system>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    # Enable compression
    <IfModule mod_deflate.c>
        AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript
    </IfModule>
</VirtualHost>
```

### Environment Variables

Create `.env` file (when adding backend):

```env
NODE_ENV=production
DATABASE_URL=postgresql://user:password@localhost:5432/ehrdb
JWT_SECRET=your-super-secret-key-change-this
ENCRYPTION_KEY=your-encryption-key
API_PORT=3000
ALLOWED_ORIGINS=https://your-domain.com
```

### SSL Certificate

#### Using Let's Encrypt (Free)

```bash
# Install Certbot
sudo apt-get update
sudo apt-get install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d your-domain.com

# Auto-renewal
sudo certbot renew --dry-run
```

### Monitoring

Set up monitoring with:
- **Uptime**: UptimeRobot, Pingdom
- **Performance**: New Relic, Datadog
- **Errors**: Sentry, Rollbar
- **Analytics**: Google Analytics, Matomo

### Backup Strategy

```bash
# Daily database backup
0 2 * * * /usr/local/bin/backup-database.sh

# Weekly full system backup
0 3 * * 0 /usr/local/bin/backup-full.sh
```

---

## 🔧 Troubleshooting

### GitHub Pages Not Working
- Ensure `index.html` is in root directory
- Check if GitHub Pages is enabled in settings
- Verify branch is set correctly
- Clear browser cache

### CORS Issues
- Add appropriate CORS headers in server config
- Use same domain for frontend and backend
- Or configure backend to allow your frontend domain

### Assets Not Loading
- Check file paths are correct
- Verify CDN links are accessible
- Check browser console for errors
- Test with browser dev tools

### Performance Issues
- Enable GZIP compression
- Use CDN for static assets
- Optimize images
- Implement caching headers
- Consider using a CDN like Cloudflare

---

## 📊 Performance Optimization

### Before Deployment

1. **Minify** (if adding build process):
   ```bash
   # HTML minification
   html-minifier --collapse-whitespace index.html -o dist/index.html
   ```

2. **Enable Compression**:
   ```nginx
   gzip on;
   gzip_types text/plain text/css application/json application/javascript;
   ```

3. **Set Cache Headers**:
   ```nginx
   location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
       expires 1y;
   }
   ```

---

## 🔒 Security Checklist

- [ ] HTTPS enabled
- [ ] Security headers configured
- [ ] CORS properly configured
- [ ] Rate limiting enabled
- [ ] Firewall rules set
- [ ] Regular security updates
- [ ] Backup system active
- [ ] Monitoring enabled
- [ ] Audit logging active
- [ ] Incident response plan ready

---

## 📞 Support

For deployment issues:
1. Check server logs
2. Review error messages
3. Test locally first
4. Open GitHub issue
5. Contact hosting support

---

**Remember**: This demo version doesn't require complex deployment. For production with real patient data, follow all security and compliance requirements!
