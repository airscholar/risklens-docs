# Deployment Guide

This guide covers deploying the Risklens documentation to various platforms.

## Option 1: Mintlify (Recommended)

Mintlify provides the best experience with automatic builds, custom domains, and built-in analytics.

### Setup

1. **Sign up at Mintlify**
   - Go to [mintlify.com](https://mintlify.com)
   - Sign up with GitHub

2. **Connect Repository**
   - Click "New Project"
   - Connect this GitHub repository
   - Select the `main` branch

3. **Configure Domain (Optional)**
   - Go to Project Settings → Domains
   - Add custom domain: `docs.risklens.com`
   - Add DNS records as shown

4. **Auto-Deploy**
   - Every push to `main` automatically deploys
   - Preview deployments for pull requests

### Custom Domain Setup

Add these DNS records:

```
Type: CNAME
Name: docs
Value: custom.mintlify.com
```

## Option 2: Vercel

Deploy as a static site to Vercel.

### Prerequisites

```bash
npm install
```

### Deploy

1. **Install Vercel CLI**

```bash
npm install -g vercel
```

2. **Deploy**

```bash
vercel
```

3. **Production Deploy**

```bash
vercel --prod
```

### Environment Variables

No environment variables needed for basic deployment.

### Custom Domain

1. Go to Vercel Dashboard → Settings → Domains
2. Add `docs.risklens.com`
3. Configure DNS as instructed

## Option 3: GitHub Pages

Deploy documentation as a static site on GitHub Pages.

### Setup

1. **Build static site**

```bash
npm run build
```

2. **Configure GitHub Pages**
   - Go to repository Settings → Pages
   - Select source: Deploy from a branch
   - Select branch: `gh-pages`

3. **Auto-deploy with GitHub Actions**

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy Docs

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./out
```

## Option 4: Self-Hosted

Deploy on your own infrastructure.

### Using Docker

1. **Create Dockerfile**

```dockerfile
FROM node:18-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000
CMD ["npx", "mintlify", "dev", "--port", "3000"]
```

2. **Build and Run**

```bash
docker build -t risklens-docs .
docker run -p 3000:3000 risklens-docs
```

### Using Nginx

1. **Build static site** (if applicable)
2. **Configure Nginx**

```nginx
server {
    listen 80;
    server_name docs.risklens.com;

    root /var/www/risklens-docs;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## CI/CD Pipeline

### GitHub Actions Example

```yaml
name: Deploy Documentation

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npx mintlify broken-links

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Mintlify
        # Mintlify auto-deploys on push to main
        run: echo "Deployed via Mintlify webhook"
```

## Post-Deployment

### 1. Verify Deployment

- Check all pages load correctly
- Test search functionality
- Verify API examples work
- Check mobile responsiveness

### 2. Configure Analytics

**Mintlify Analytics:**
- Built-in, no configuration needed

**Google Analytics:**
Add to `mint.json`:

```json
{
  "analytics": {
    "ga4": {
      "measurementId": "G-XXXXXXXXXX"
    }
  }
}
```

### 3. Set up Monitoring

- Configure uptime monitoring (e.g., UptimeRobot)
- Set up broken link checker
- Monitor build failures

## Troubleshooting

### Build Fails

```bash
# Check for broken links
npx mintlify broken-links

# Validate OpenAPI spec
npx mintlify openapi-check openapi.json
```

### Images Not Loading

- Ensure images are in `/images` directory
- Use relative paths: `/images/logo.png`
- Check file sizes (optimize large images)

### Custom Domain Not Working

- Verify DNS propagation: `dig docs.risklens.com`
- Check SSL certificate status
- Clear browser cache

## Best Practices

1. **Use preview deployments** for PRs before merging
2. **Test locally first** with `mintlify dev`
3. **Keep dependencies updated** regularly
4. **Monitor build times** and optimize if needed
5. **Set up alerts** for deployment failures

## Support

- Mintlify: [support@mintlify.com](mailto:support@mintlify.com)
- Risklens: [dev@risklens.com](mailto:dev@risklens.com)
