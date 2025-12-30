# StudyTab Deployment Analysis - Complete Guide

> **Target:** DigitalOcean Bangalore | Domain: studytab.in | Budget: $20-50/month
> **Audience:** Beginner | **Scale:** 100-1000 users

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Infrastructure Architecture](#2-infrastructure-architecture)
3. [Cost Breakdown](#3-cost-breakdown)
4. [Domain & DNS Setup](#4-domain--dns-setup)
5. [SSL/HTTPS Configuration](#5-sslhttps-configuration)
6. [Server Setup](#6-server-setup)
7. [Docker Deployment](#7-docker-deployment)
8. [CI/CD Pipeline](#8-cicd-pipeline)
9. [Monitoring & Logging](#9-monitoring--logging)
10. [Backup Strategy](#10-backup-strategy)
11. [Security Hardening](#11-security-hardening)
12. [Scaling Roadmap](#12-scaling-roadmap)
13. [Step-by-Step Deployment Checklist](#13-step-by-step-deployment-checklist)
14. [Troubleshooting](#14-troubleshooting)

---

## 1. Executive Summary

### What You're Deploying

| Component | Technology | Required for MVP |
|-----------|------------|------------------|
| Database | PostgreSQL 16 + pgvector | YES |
| Cache | Redis 7 | YES |
| API | Elysia/Bun (port 3001) | YES |
| Frontend | Vite/React (nginx, port 80/443) | YES |
| Search | Elasticsearch | NO (not implemented) |
| Realtime | PartyKit | NO (skeleton only) |
| Storage | Cloudflare R2 | OPTIONAL (for file uploads) |

### Recommended Architecture (Single VPS)

```
                    [Internet]
                        |
                   [Cloudflare]  <-- Free CDN + DDoS protection
                        |
              [DigitalOcean Droplet]
                   Bangalore
                        |
        +---------------+---------------+
        |               |               |
    [nginx]         [Redis]      [PostgreSQL]
    :80/:443         :6379          :5432
        |
   [Elysia API]
      :3001
```

### Why Single VPS (Not Managed Services)?

| Approach | Monthly Cost | Pros | Cons |
|----------|--------------|------|------|
| **Single VPS (Recommended)** | $24-48 | Full control, cheaper, learn DevOps | Manual maintenance |
| Managed DB + Managed Redis + App Platform | $60-100+ | Zero maintenance | Over budget |
| Serverless (Vercel + Neon + Upstash) | $0-30 | Free tiers | Cold starts, vendor lock-in |

**Verdict:** Single VPS fits your budget and gives you full control. You'll learn valuable DevOps skills.

---

## 2. Infrastructure Architecture

### DigitalOcean Bangalore (BLR1)

**Why Bangalore?**
- Lowest latency for Indian users (your primary audience)
- DigitalOcean has a datacenter in BLR1 region
- Compliance: Data stays in India (important for some users)

### Droplet Sizing

| Tier | Specs | Monthly Cost | Handles |
|------|-------|--------------|---------|
| **Basic (Start Here)** | 2 vCPU, 2GB RAM, 50GB SSD | $18 | 100-500 users |
| **Standard** | 2 vCPU, 4GB RAM, 80GB SSD | $24 | 500-2000 users |
| **Growth** | 4 vCPU, 8GB RAM, 160GB SSD | $48 | 2000-5000 users |

**Recommendation:** Start with **$24/month (2 vCPU, 4GB RAM)** - gives headroom for PostgreSQL + Redis + API + nginx.

### Resource Allocation

```
Total: 4GB RAM
├── PostgreSQL: 1.5GB (shared_buffers=384MB, effective_cache=1GB)
├── Redis: 256MB (maxmemory 256mb)
├── Bun/Elysia API: 1GB
├── nginx: 128MB
└── OS + Buffer: 1GB
```

---

## 3. Cost Breakdown

### Monthly Costs (Estimated)

| Item | Provider | Cost/Month | Notes |
|------|----------|------------|-------|
| **Droplet** | DigitalOcean | $24 | 2 vCPU, 4GB, BLR1 |
| **Domain** | GoDaddy/.in registrar | ~$8-12/year (~$1/mo) | studytab.in |
| **DNS + CDN** | Cloudflare | FREE | Essential for security |
| **SSL** | Let's Encrypt | FREE | Auto-renewing |
| **Backups** | DO Snapshots | $4.80 | 20% of droplet cost |
| **Monitoring** | Uptime Robot | FREE | Basic uptime alerts |
| **Email** | Resend/Mailgun | FREE tier | 100 emails/day free |
| **Object Storage** | Cloudflare R2 | FREE tier | 10GB free, no egress fees |
| **TOTAL** | | **~$30-35/month** | |

### One-Time Costs

| Item | Cost | Notes |
|------|------|-------|
| Domain (studytab.in) | ~$600-800 INR/year | Check prices on GoDaddy, Namecheap, BigRock |
| Initial setup time | Your time | ~4-6 hours first time |

### Cost Optimization Tips

1. **Use Cloudflare (free)** - Reduces bandwidth, caches static assets
2. **Reserved Droplets** - Pay yearly for 20% discount
3. **Snapshots over managed backup** - Cheaper, manual but effective
4. **R2 over S3** - Zero egress fees (huge savings)

---

## 4. Domain & DNS Setup

### Step 1: Buy Domain (studytab.in)

**Recommended Registrars for .in domains:**

| Registrar | Price/Year | Notes |
|-----------|------------|-------|
| BigRock | ~₹549 | Indian company, good support |
| GoDaddy | ~₹699 | Popular, sometimes has deals |
| Namecheap | ~₹600 | Good privacy, global |
| Google Domains | ~₹700 | Clean UI, auto-privacy |

**What to buy:**
- `studytab.in` (primary)
- Optional: `studytab.co.in` (redirect to .in)

### Step 2: Move DNS to Cloudflare (FREE)

**Why Cloudflare?**
- Free CDN (caches static files globally)
- Free DDoS protection
- Free SSL (though we'll use Let's Encrypt)
- Easy DNS management
- Analytics

**Process:**
1. Create Cloudflare account (free)
2. Add site: studytab.in
3. Cloudflare gives you 2 nameservers (e.g., `ada.ns.cloudflare.com`)
4. Go to your registrar → Update nameservers to Cloudflare's
5. Wait 24-48 hours for propagation

### Step 3: DNS Records

```
Type    Name            Value                   Proxy
A       @               <DROPLET_IP>            Proxied (orange cloud)
A       www             <DROPLET_IP>            Proxied
A       api             <DROPLET_IP>            Proxied
CNAME   www             studytab.in             Proxied
```

**Cloudflare Settings:**
- SSL/TLS: Full (strict)
- Always Use HTTPS: ON
- Auto Minify: JS, CSS, HTML
- Brotli: ON

---

## 5. SSL/HTTPS Configuration

### Option A: Cloudflare SSL (Simplest)

If using Cloudflare proxy (recommended):
- Cloudflare handles HTTPS on the edge
- Your server can run HTTP internally
- Set SSL mode to "Full (strict)" in Cloudflare
- Still install Let's Encrypt for origin certificate

### Option B: Let's Encrypt (Direct SSL)

**Using Certbot with nginx:**

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d studytab.in -d www.studytab.in -d api.studytab.in

# Auto-renewal (certbot adds cron automatically)
sudo certbot renew --dry-run
```

**Certificate locations:**
```
/etc/letsencrypt/live/studytab.in/fullchain.pem
/etc/letsencrypt/live/studytab.in/privkey.pem
```

### Recommendation

Use **BOTH**:
1. Cloudflare for edge SSL (visitors → Cloudflare)
2. Let's Encrypt for origin SSL (Cloudflare → your server)

This gives you end-to-end encryption + Cloudflare's protection.

---

## 6. Server Setup

### Initial Droplet Setup

**Create Droplet:**
- Image: Ubuntu 24.04 LTS
- Plan: Basic, $24/month (2 vCPU, 4GB RAM)
- Region: Bangalore (BLR1)
- Auth: SSH key (NOT password)
- Hostname: `studytab-prod`

### First Login Security

```bash
# SSH into server
ssh root@<DROPLET_IP>

# Update system
apt update && apt upgrade -y

# Create non-root user
adduser deploy
usermod -aG sudo deploy

# Setup SSH for new user
mkdir -p /home/deploy/.ssh
cp ~/.ssh/authorized_keys /home/deploy/.ssh/
chown -R deploy:deploy /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys

# Disable root SSH login
sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl restart sshd

# Setup firewall
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
```

### Install Docker

```bash
# Install Docker
curl -fsSL https://get.docker.com | sh

# Add user to docker group
usermod -aG docker deploy

# Install Docker Compose
apt install docker-compose-plugin

# Verify
docker --version
docker compose version
```

### Directory Structure

```bash
mkdir -p /home/deploy/studytab
mkdir -p /home/deploy/studytab/data/postgres
mkdir -p /home/deploy/studytab/data/redis
mkdir -p /home/deploy/studytab/backups
```

---

## 7. Docker Deployment

### Production docker-compose.yml

```yaml
version: '3.8'

services:
  postgres:
    image: pgvector/pgvector:pg16
    container_name: studytab-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: studytab
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: studytab
    volumes:
      - ./data/postgres:/var/lib/postgresql/data
      - ./docker/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U studytab"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: studytab-redis
    restart: unless-stopped
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - ./data/redis:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build:
      context: .
      dockerfile: apps/api-elysia/Dockerfile
    container_name: studytab-api
    restart: unless-stopped
    environment:
      NODE_ENV: production
      PORT: 3001
      DATABASE_URL: postgresql://studytab:${DB_PASSWORD}@postgres:5432/studytab
      REDIS_URL: redis://redis:6379
      BETTER_AUTH_SECRET: ${AUTH_SECRET}
      BETTER_AUTH_URL: https://api.studytab.in
      FRONTEND_URL: https://studytab.in
      CORS_ORIGINS: https://studytab.in,https://www.studytab.in
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3001/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  web:
    build:
      context: .
      dockerfile: apps/web-vite/Dockerfile
    container_name: studytab-web
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /etc/letsencrypt:/etc/letsencrypt:ro
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - api
```

### Production nginx.conf

```nginx
events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Gzip
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    # Upstream API
    upstream api {
        server api:3001;
    }

    # Redirect HTTP to HTTPS
    server {
        listen 80;
        server_name studytab.in www.studytab.in api.studytab.in;
        return 301 https://$host$request_uri;
    }

    # Main site
    server {
        listen 443 ssl http2;
        server_name studytab.in www.studytab.in;

        ssl_certificate /etc/letsencrypt/live/studytab.in/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/studytab.in/privkey.pem;

        root /usr/share/nginx/html;
        index index.html;

        # SPA routing
        location / {
            try_files $uri $uri/ /index.html;
        }

        # Static assets caching
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }

    # API subdomain
    server {
        listen 443 ssl http2;
        server_name api.studytab.in;

        ssl_certificate /etc/letsencrypt/live/studytab.in/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/studytab.in/privkey.pem;

        location / {
            limit_req zone=api burst=20 nodelay;
            proxy_pass http://api;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_cache_bypass $http_upgrade;
        }
    }
}
```

### Environment Variables (.env.production)

```bash
# Database
DB_PASSWORD=<generate-strong-password-here>

# Auth
AUTH_SECRET=<generate-32-char-secret-here>

# API Keys (add as needed)
ANTHROPIC_API_KEY=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=

# R2 Storage (optional)
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=studytab
```

### Deployment Commands

```bash
# First deployment
cd /home/deploy/studytab
git clone <your-repo> .
cp .env.example .env.production
# Edit .env.production with real values

# Build and start
docker compose -f docker-compose.prod.yml build
docker compose -f docker-compose.prod.yml up -d

# Run migrations
docker compose exec api bunx prisma migrate deploy

# View logs
docker compose logs -f

# Restart
docker compose restart

# Update deployment
git pull
docker compose build
docker compose up -d
```

---

## 8. CI/CD Pipeline

### GitHub Actions Workflow

**.github/workflows/deploy.yml**

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v1
      - run: bun install
      - run: bun run lint
      - run: bun run type-check
      # - run: bun test  # When you have tests

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push API
        uses: docker/build-push-action@v5
        with:
          context: .
          file: apps/api-elysia/Dockerfile
          push: true
          tags: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}-api:latest

      - name: Build and push Web
        uses: docker/build-push-action@v5
        with:
          context: .
          file: apps/web-vite/Dockerfile
          push: true
          tags: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}-web:latest

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to DigitalOcean
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.DO_HOST }}
          username: deploy
          key: ${{ secrets.DO_SSH_KEY }}
          script: |
            cd /home/deploy/studytab
            docker compose pull
            docker compose up -d
            docker compose exec -T api bunx prisma migrate deploy
            docker system prune -f
```

### Required GitHub Secrets

| Secret | Value |
|--------|-------|
| `DO_HOST` | Your droplet IP |
| `DO_SSH_KEY` | Private SSH key for `deploy` user |

### Manual Deployment (Alternative)

If you prefer simpler deployments without CI/CD:

```bash
# On your local machine
git push origin main

# SSH to server
ssh deploy@studytab.in

# Pull and restart
cd ~/studytab
git pull
docker compose build
docker compose up -d
docker compose exec api bunx prisma migrate deploy
```

---

## 9. Monitoring & Logging

### Free Monitoring Stack

| Tool | Purpose | Cost |
|------|---------|------|
| **UptimeRobot** | Uptime monitoring | Free (50 monitors) |
| **DigitalOcean Metrics** | CPU/RAM/Disk graphs | Free with droplet |
| **Docker logs** | Application logs | Built-in |
| **Sentry** | Error tracking | Free tier (5K events/mo) |

### UptimeRobot Setup

1. Create account at uptimerobot.com
2. Add monitors:
   - `https://studytab.in` (HTTP 200)
   - `https://api.studytab.in/health` (keyword: "ok")
3. Set alert contacts (email, Telegram, Discord)

### Docker Logging

```bash
# View all logs
docker compose logs -f

# View specific service
docker compose logs -f api

# View last 100 lines
docker compose logs --tail=100 api

# Save logs to file
docker compose logs > logs-$(date +%Y%m%d).txt
```

### Log Rotation

Add to docker-compose.yml for each service:

```yaml
logging:
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"
```

### Sentry Integration (Optional)

```bash
# Add to API environment
SENTRY_DSN=https://xxx@sentry.io/xxx
```

---

## 10. Backup Strategy

### What to Backup

| Data | Method | Frequency | Retention |
|------|--------|-----------|-----------|
| PostgreSQL | pg_dump | Daily | 7 days |
| Redis | RDB snapshot | Daily | 3 days |
| Uploaded files | R2 (already redundant) | N/A | N/A |
| Server config | Git repo | Every change | Infinite |
| Full server | DO Snapshots | Weekly | 4 weeks |

### Automated PostgreSQL Backup Script

**/home/deploy/studytab/scripts/backup-db.sh**

```bash
#!/bin/bash
set -e

BACKUP_DIR="/home/deploy/studytab/backups"
DATE=$(date +%Y%m%d_%H%M%S)
KEEP_DAYS=7

# Create backup
docker compose exec -T postgres pg_dump -U studytab studytab | gzip > "$BACKUP_DIR/db_$DATE.sql.gz"

# Delete old backups
find $BACKUP_DIR -name "db_*.sql.gz" -mtime +$KEEP_DAYS -delete

echo "Backup completed: db_$DATE.sql.gz"
```

### Cron Setup

```bash
# Edit crontab
crontab -e

# Add daily backup at 3 AM IST
0 3 * * * /home/deploy/studytab/scripts/backup-db.sh >> /home/deploy/studytab/logs/backup.log 2>&1
```

### DigitalOcean Snapshots

- Enable weekly snapshots in DO dashboard
- Cost: 20% of droplet ($4.80/month for $24 droplet)
- Provides full server recovery option

### Restore Procedure

```bash
# Restore PostgreSQL from backup
gunzip -c backups/db_20241230.sql.gz | docker compose exec -T postgres psql -U studytab studytab

# Restore from DO Snapshot
# 1. Create new droplet from snapshot
# 2. Update DNS to point to new IP
# 3. Verify services running
```

---

## 11. Security Hardening

### Server Security Checklist

- [x] Non-root user for deployments
- [x] SSH key authentication only (no passwords)
- [x] UFW firewall (only 22, 80, 443 open)
- [x] Automatic security updates
- [ ] Fail2ban for brute force protection

### Fail2ban Setup

```bash
sudo apt install fail2ban

# Create config
sudo cat > /etc/fail2ban/jail.local << EOF
[sshd]
enabled = true
port = 22
filter = sshd
logpath = /var/log/auth.log
maxretry = 5
bantime = 3600
EOF

sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

### Application Security

| Area | Implementation |
|------|----------------|
| **CORS** | Restricted to studytab.in origins |
| **Rate Limiting** | 100 req/min in API, nginx burst protection |
| **HTTPS** | Enforced via Cloudflare + Let's Encrypt |
| **SQL Injection** | Prisma ORM (parameterized queries) |
| **XSS** | React auto-escapes, CSP headers |
| **Auth** | Better Auth with secure sessions |
| **Secrets** | Environment variables, not in code |

### nginx Security Headers

Add to nginx.conf server blocks:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';" always;
```

### Secrets Management

**DO NOT commit these to git:**
- `.env` files
- SSL certificates
- SSH keys
- API keys

**Use:**
- Environment variables on server
- GitHub Secrets for CI/CD
- Consider HashiCorp Vault for enterprise (overkill for MVP)

---

## 12. Scaling Roadmap

### Current Architecture Limits

| Metric | Limit on $24 droplet |
|--------|---------------------|
| Concurrent users | ~200-500 |
| Requests/second | ~100-200 |
| Database size | ~30GB comfortable |
| Total users | ~5,000-10,000 |

### When to Scale

| Signal | Action |
|--------|--------|
| CPU consistently >80% | Upgrade droplet |
| RAM consistently >90% | Upgrade droplet |
| Response time >500ms | Add caching, optimize queries |
| >1000 concurrent users | Consider load balancer |
| >50GB database | Consider managed DB |

### Scaling Path

**Phase 1: Vertical Scaling (Easy)**
- Upgrade droplet: $24 → $48 → $96
- DigitalOcean allows live resize
- Minimal downtime

**Phase 2: Horizontal Scaling (When needed)**
```
[Load Balancer $12/mo]
        |
   +---------+
   |         |
[API 1]   [API 2]
   |         |
   +---------+
        |
[Managed PostgreSQL $15/mo]
        |
[Managed Redis $15/mo]
```

**Phase 3: Full Production (Future)**
- Kubernetes (DigitalOcean Kubernetes $12+/mo)
- CDN for static assets (already have via Cloudflare)
- Read replicas for database
- Redis cluster

### Cost at Scale

| Scale | Architecture | Monthly Cost |
|-------|--------------|--------------|
| MVP (now) | Single VPS | $30-35 |
| 10K users | Larger VPS | $50-70 |
| 50K users | 2 VPS + Managed DB | $100-150 |
| 100K+ users | Kubernetes cluster | $200+ |

---

## 13. Step-by-Step Deployment Checklist

### Pre-Deployment (Do Once)

- [ ] Buy domain (studytab.in)
- [ ] Create Cloudflare account
- [ ] Create DigitalOcean account
- [ ] Generate SSH key pair
- [ ] Create GitHub repo (if not exists)

### Day 1: Domain & DNS

- [ ] Purchase studytab.in from registrar
- [ ] Add site to Cloudflare
- [ ] Update nameservers at registrar
- [ ] Wait for DNS propagation (up to 48 hours)

### Day 2: Server Setup

- [ ] Create DigitalOcean droplet (Ubuntu 24.04, BLR1, $24)
- [ ] Add SSH key during creation
- [ ] SSH into server as root
- [ ] Create `deploy` user
- [ ] Configure SSH security
- [ ] Setup UFW firewall
- [ ] Install Docker and Docker Compose

### Day 3: Application Deployment

- [ ] Clone repository to /home/deploy/studytab
- [ ] Create .env.production with real values
- [ ] Build Docker images
- [ ] Start containers
- [ ] Run database migrations
- [ ] Verify health endpoints

### Day 4: SSL & DNS

- [ ] Add DNS records in Cloudflare (A records for @, www, api)
- [ ] Install Certbot
- [ ] Generate SSL certificates
- [ ] Update nginx config with SSL
- [ ] Test HTTPS access

### Day 5: Monitoring & Backups

- [ ] Setup UptimeRobot monitors
- [ ] Create backup script
- [ ] Setup cron for daily backups
- [ ] Enable DO snapshots (weekly)
- [ ] Test backup restore procedure

### Day 6: CI/CD (Optional)

- [ ] Create GitHub Actions workflow
- [ ] Add GitHub secrets (DO_HOST, DO_SSH_KEY)
- [ ] Test automated deployment
- [ ] Setup deployment notifications

### Go Live

- [ ] Final testing on production URL
- [ ] Monitor logs for errors
- [ ] Announce launch!

---

## 14. Troubleshooting

### Common Issues

**Container won't start**
```bash
docker compose logs <service>
docker compose ps
```

**Database connection refused**
```bash
# Check if postgres is healthy
docker compose exec postgres pg_isready -U studytab

# Check network
docker network ls
docker network inspect studytab_default
```

**502 Bad Gateway**
```bash
# API might not be running
docker compose logs api
docker compose restart api
```

**SSL certificate errors**
```bash
# Renew certificate
sudo certbot renew

# Check certificate status
sudo certbot certificates
```

**Out of disk space**
```bash
# Check disk usage
df -h

# Clean Docker
docker system prune -a

# Check large files
du -sh /* | sort -hr | head -20
```

**High memory usage**
```bash
# Check what's using memory
free -h
docker stats

# Restart containers to free memory
docker compose restart
```

### Useful Commands

```bash
# Check all service status
docker compose ps

# View real-time logs
docker compose logs -f

# Restart everything
docker compose down && docker compose up -d

# Enter container shell
docker compose exec api sh
docker compose exec postgres psql -U studytab

# Check nginx config
docker compose exec web nginx -t

# Database shell
docker compose exec postgres psql -U studytab studytab
```

### Emergency Recovery

```bash
# If everything is broken, restore from snapshot:
# 1. Go to DigitalOcean dashboard
# 2. Snapshots → Create Droplet from Snapshot
# 3. Update DNS to new IP
# 4. Verify services

# Or restore just database:
gunzip -c backups/db_latest.sql.gz | docker compose exec -T postgres psql -U studytab studytab
```

---

## Summary

**What You'll Have:**
- Production-ready StudyTab at studytab.in
- API at api.studytab.in
- HTTPS everywhere
- Automated backups
- Uptime monitoring
- Room to grow to 5,000+ users

**Total Monthly Cost: ~$30-35**
- Droplet: $24
- Backups: ~$5
- Domain: ~$1

**Time to Deploy: 1-2 days** (after domain propagates)

---

*Document created: December 30, 2024*
*For: StudyTab MVP Deployment*
