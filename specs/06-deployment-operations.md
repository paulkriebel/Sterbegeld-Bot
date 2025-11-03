# Deployment & Operations Specification

## Purpose

Define deployment strategy, hosting infrastructure, CI/CD pipeline, monitoring, and operational procedures for the Zeit-Timer application.

---

## Hosting & Infrastructure

### Primary Hosting Platform: Vercel

**Rationale:**
- Zero-config deployment for Vite projects
- Automatic HTTPS and global CDN
- Excellent performance (edge network)
- Free tier sufficient for MVP
- Built-in preview deployments for PRs
- Seamless Git integration

**Vercel Configuration File** (`vercel.json`):

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "cleanUrls": true,
  "trailingSlash": false,
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        }
      ]
    },
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

**Key Features:**
- **Edge Network:** Content served from 100+ edge locations globally
- **Automatic SSL:** HTTPS enabled by default
- **Deployment URL:** `zeit-timer.vercel.app` (or custom domain)

---

### Alternative Hosting Options

#### Option 2: Netlify
- Similar feature set to Vercel
- Drag-and-drop deployment
- Free tier includes 100GB bandwidth/month
- Configuration: `netlify.toml`

#### Option 3: CloudFlare Pages
- Excellent CDN performance
- Free tier includes unlimited bandwidth
- Built-in DDoS protection
- Configuration: `wrangler.toml`

#### Option 4: GitHub Pages
- Free static hosting from GitHub
- Simple setup with GitHub Actions
- Custom domain support
- Limitation: No server-side features (not needed for this app)

**Recommendation:** **Vercel** for optimal DX and performance

---

## Version Control & Repository Structure

### Git Repository

**Platform:** GitHub (or GitLab/Bitbucket)

**Branch Strategy:**

```
main (production)
  ↑
  └── develop (staging)
       ↑
       └── feature/* (feature branches)
       └── fix/* (bug fix branches)
```

**Branch Protection Rules (main):**
- Require pull request reviews (1 approver)
- Require status checks to pass (CI pipeline)
- No direct commits to main
- Enforce linear history (squash/rebase)

**Commit Convention:** [Conventional Commits](https://www.conventionalcommits.org/)

Examples:
- `feat: add keyboard shortcuts for timer control`
- `fix: resolve timer drift on background tabs`
- `docs: update README with installation instructions`
- `chore: upgrade dependencies to latest versions`

---

## CI/CD Pipeline

### GitHub Actions Workflow

**File:** `.github/workflows/ci.yml`

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run ESLint
        run: npm run lint
      
      - name: Type check
        run: npm run type-check
      
      - name: Run unit tests
        run: npm run test
      
      - name: Build application
        run: npm run build
      
      - name: Run E2E tests
        run: npm run test:e2e
  
  deploy-preview:
    runs-on: ubuntu-latest
    needs: lint-and-test
    if: github.event_name == 'pull_request'
    
    steps:
      - name: Deploy to Vercel (Preview)
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
  
  deploy-production:
    runs-on: ubuntu-latest
    needs: lint-and-test
    if: github.ref == 'refs/heads/main'
    
    steps:
      - name: Deploy to Vercel (Production)
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

**Pipeline Stages:**

1. **Lint & Type Check:** ESLint + TypeScript compiler
2. **Unit Tests:** Vitest test suite
3. **Build:** Vite production build
4. **E2E Tests:** Playwright end-to-end tests
5. **Deploy:** Automatic deployment to Vercel

**Pull Request Flow:**
1. Developer creates feature branch
2. Opens PR to `develop`
3. CI pipeline runs automatically
4. Preview deployment created (unique URL)
5. Reviewer approves → merge to `develop`
6. Staging deployment updates automatically

**Production Release Flow:**
1. Merge `develop` → `main`
2. CI pipeline runs on `main`
3. Production deployment updates automatically
4. Git tag created (e.g., `v1.0.0`)

---

## Environment Management

### Environments

| Environment | Branch    | URL                              | Purpose                  |
|-------------|-----------|----------------------------------|--------------------------|
| Development | `feature/*` | Local (`http://localhost:5173`) | Local development        |
| Preview     | PR branches | `zeit-timer-pr-123.vercel.app`  | Code review              |
| Staging     | `develop` | `zeit-timer-staging.vercel.app`  | Pre-production testing   |
| Production  | `main`    | `zeit-timer.vercel.app`          | Live application         |

### Environment Variables

**No sensitive environment variables needed** (client-only app, no backend)

If needed in future (e.g., analytics):

**.env.example:**
```bash
# Analytics (optional)
VITE_ANALYTICS_ID=

# Feature Flags (optional)
VITE_ENABLE_CONFETTI=false
```

**Vercel Environment Variables:**
- Set via Vercel dashboard
- Automatically injected at build time
- Prefix with `VITE_` to expose to client code

---

## Build & Deployment

### NPM Scripts

**`package.json` scripts:**

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext .ts,.tsx",
    "lint:fix": "eslint . --ext .ts,.tsx --fix",
    "type-check": "tsc --noEmit",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "format": "prettier --write \"src/**/*.{ts,tsx,css,md}\""
  }
}
```

### Build Output

**Vite Build Output:**
```
dist/
├── assets/
│   ├── index-[hash].js       # Main bundle (minified)
│   ├── index-[hash].css      # Compiled styles
│   └── sounds/
│       └── cheering-fans-[hash].mp3
├── index.html                # Entry point
└── favicon.ico
```

**Build Optimization:**
- Tree-shaking (unused code eliminated)
- Code splitting (vendor chunks separated)
- Asset hashing (cache busting)
- Minification (Terser for JS, cssnano for CSS)

**Target Bundle Size:** < 200KB (gzipped)

---

## Performance Monitoring

### Lighthouse CI

**Automated Performance Testing:**

Add to CI pipeline:

```yaml
- name: Run Lighthouse CI
  uses: treosh/lighthouse-ci-action@v10
  with:
    urls: |
      https://zeit-timer-staging.vercel.app
    budgetPath: ./budget.json
    uploadArtifacts: true
```

**Performance Budget** (`budget.json`):

```json
{
  "budgets": [
    {
      "path": "/*",
      "timings": [
        {
          "metric": "first-contentful-paint",
          "budget": 2000
        },
        {
          "metric": "largest-contentful-paint",
          "budget": 2500
        },
        {
          "metric": "interactive",
          "budget": 3000
        }
      ],
      "resourceSizes": [
        {
          "resourceType": "script",
          "budget": 200
        },
        {
          "resourceType": "total",
          "budget": 400
        }
      ]
    }
  ]
}
```

**Targets:**
- **First Contentful Paint:** < 2s
- **Largest Contentful Paint:** < 2.5s
- **Time to Interactive:** < 3s
- **Total Bundle Size:** < 400KB
- **Lighthouse Score:** 90+ (all categories)

---

### Real User Monitoring (Optional for V2)

**Web Vitals Tracking:**

Install `web-vitals` package:

```typescript
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

function sendToAnalytics(metric: Metric) {
  // Send to analytics service (e.g., Google Analytics, Vercel Analytics)
  console.log(metric);
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getFCP(sendToAnalytics);
getLCP(sendToAnalytics);
getTTFB(sendToAnalytics);
```

**Decision:** **Not included in V1** (privacy-first, no tracking)

---

## Error Tracking

### Error Monitoring (Optional for V2)

**Sentry Integration:**

```typescript
import * as Sentry from "@sentry/react";

Sentry.init({
  dsn: "YOUR_SENTRY_DSN",
  environment: import.meta.env.MODE,
  tracesSampleRate: 0.1,
});
```

**Error Boundary:**

```typescript
import { ErrorBoundary } from 'react-error-boundary';

function ErrorFallback({ error }: { error: Error }) {
  return (
    <div>
      <h2>Something went wrong</h2>
      <pre>{error.message}</pre>
    </div>
  );
}

<ErrorBoundary FallbackComponent={ErrorFallback}>
  <App />
</ErrorBoundary>
```

**Decision:** **Not included in V1** (keep it simple, add if needed)

---

## Security

### Security Headers

Configured via `vercel.json`:

- **X-Content-Type-Options:** `nosniff` (prevent MIME sniffing)
- **X-Frame-Options:** `DENY` (prevent clickjacking)
- **X-XSS-Protection:** `1; mode=block` (enable XSS filter)
- **Referrer-Policy:** `strict-origin-when-cross-origin`

### Content Security Policy (CSP)

**Future Enhancement:**

```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               script-src 'self'; 
               style-src 'self' 'unsafe-inline'; 
               media-src 'self';">
```

**Current Decision:** Not added in V1 (may conflict with Vite HMR in dev)

### HTTPS

- **Enforced automatically by Vercel**
- All HTTP requests redirect to HTTPS
- TLS 1.2+ required

### Dependency Security

**Automated Scanning:**

```yaml
# .github/workflows/security.yml
name: Security Scan

on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly on Sunday
  pull_request:

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run npm audit
        run: npm audit --audit-level=high
```

**Manual Checks:**
- `npm audit` (weekly)
- Dependabot alerts enabled on GitHub

---

## Backup & Recovery

### No Backend = No Data Loss Risk

Since the application is **client-only** with no backend or database:
- No user data stored server-side
- No backup strategy needed for user data
- Application state resets on page refresh (by design)

### Code Backup

- **Primary:** Git repository on GitHub
- **Secondary:** Vercel retains deployment history (90 days)
- **Rollback:** Revert to previous deployment via Vercel dashboard (instant)

---

## Disaster Recovery

### Incident Response Plan

**Scenario 1: Application Down**
- **Detection:** Uptime monitoring (optional: UptimeRobot, Pingdom)
- **Resolution:** 
  1. Check Vercel status page
  2. Rollback to previous deployment if needed
  3. Investigate root cause
- **RTO (Recovery Time Objective):** < 5 minutes

**Scenario 2: Build Failure**
- **Detection:** CI pipeline fails
- **Resolution:**
  1. Review build logs
  2. Fix error in code
  3. Re-trigger deployment
- **RTO:** < 30 minutes

**Scenario 3: Critical Bug in Production**
- **Detection:** User reports or monitoring
- **Resolution:**
  1. Create hotfix branch from `main`
  2. Fix bug, test locally
  3. Fast-track PR review
  4. Deploy to production
- **RTO:** < 2 hours

---

## Maintenance & Updates

### Dependency Updates

**Strategy:** Monthly dependency updates

**Process:**
1. Run `npm outdated` to check for updates
2. Update dependencies in `package.json`
3. Run `npm install`
4. Test application thoroughly
5. Create PR with changes
6. Deploy to staging for testing
7. Merge to production

**Automated Updates:**
- Enable Dependabot on GitHub
- Auto-merge patch updates (e.g., 1.2.3 → 1.2.4)
- Manual review for minor/major updates

### Breaking Changes

**Major Version Upgrades:**
- React, TypeScript, Vite, Tailwind
- Test in isolated branch
- Review migration guides
- Plan downtime if needed (unlikely for static site)

---

## Monitoring & Alerting

### Uptime Monitoring (Optional)

**Service:** UptimeRobot (free tier)

**Configuration:**
- Monitor: `https://zeit-timer.vercel.app`
- Check Interval: 5 minutes
- Alert Method: Email
- Expected Response: HTTP 200

### Synthetic Monitoring (Optional)

**Playwright-based Monitoring:**
- Run E2E tests against production hourly
- Alert if critical user flow fails
- Example: "Start 5-minute timer and complete"

**Decision:** **Not included in V1** (overkill for simple app)

---

## Rollback Procedures

### Vercel Rollback

**Method 1: Instant Rollback via Dashboard**
1. Open Vercel dashboard
2. Navigate to "Deployments"
3. Find previous successful deployment
4. Click "Promote to Production"
5. Deployment reverted in < 1 minute

**Method 2: Git Revert**
1. Revert commit on `main` branch
2. Push to GitHub
3. CI/CD triggers automatic redeployment

**Method 3: Redeploy Specific Commit**
1. `git checkout <commit-hash>`
2. `vercel --prod`

---

## Post-Launch Checklist

### Pre-Launch
- [ ] All tests passing (unit, E2E)
- [ ] Lighthouse score 90+ (all categories)
- [ ] Cross-browser testing (Chrome, Firefox, Safari, Edge)
- [ ] Mobile testing (iOS Safari, Android Chrome)
- [ ] Accessibility audit (WCAG AA compliance)
- [ ] Performance budget met (bundle size < 200KB)
- [ ] Security headers configured
- [ ] Custom domain configured (if applicable)
- [ ] Favicon and meta tags set
- [ ] README and documentation complete

### Post-Launch
- [ ] Monitor error logs (first 48 hours)
- [ ] Check Lighthouse CI reports
- [ ] Gather initial user feedback
- [ ] Verify analytics (if enabled)
- [ ] Document any issues or improvements

---

## Scaling Considerations

### Current Architecture (V1)

**Traffic Capacity:**
- Vercel free tier: Unlimited requests (fair use)
- CDN edge network: Auto-scaling
- No backend bottleneck (static assets only)

**Expected Load:**
- Concurrent users: 100-10,000 (no impact on performance)
- Bandwidth: Negligible (200KB per page load)

**Scaling Strategy:**
- No action needed for V1 (static site scales infinitely)
- If traffic exceeds Vercel fair use: Upgrade to Pro plan ($20/month)

### Future Backend (V2+)

If adding backend features (user accounts, timer history):
- **Option 1:** Serverless functions (Vercel Edge Functions)
- **Option 2:** Separate backend (Node.js + PostgreSQL on Railway/Render)
- **Option 3:** Supabase (BaaS - Backend as a Service)

---

## Documentation

### Required Documentation

1. **README.md:** Project overview, installation, development setup
2. **CONTRIBUTING.md:** Contribution guidelines, code standards
3. **CHANGELOG.md:** Version history and release notes
4. **Architecture Diagram:** Visual overview of component structure
5. **API Documentation:** (Not needed for V1, no backend)

### Inline Code Documentation

- JSDoc comments for complex functions
- Component prop types documented
- README in each major directory (e.g., `src/components/README.md`)

---

## Future Enhancements

### Custom Domain
- Register domain (e.g., `zeit-timer.com`)
- Configure DNS records in Vercel
- Automatic SSL certificate

### Analytics
- Privacy-friendly analytics (Plausible, Fathom)
- Track: page views, timer completions, preset usage

### Internationalization (i18n)
- Multi-language support (German, English, Spanish)
- Use `react-i18next` or similar library

### Progressive Web App (PWA)
- Service worker for offline functionality
- "Add to Home Screen" prompt
- Push notifications for timer completion (if tab closed)

### A/B Testing
- Test different preset values (5/10/25 vs 10/15/30)
- Test different completion sounds
- Use Vercel Edge Middleware for A/B routing

---

## Cost Estimate

### Current (V1) - **FREE**

| Service        | Plan         | Cost      |
|----------------|--------------|-----------|
| Vercel Hosting | Free Tier    | $0/month  |
| GitHub         | Public Repo  | $0/month  |
| Domain (optional) | .com TLD | $12/year  |

**Total:** $0/month (or $1/month with custom domain)

### Future (V2) - Backend Added

| Service        | Plan               | Cost      |
|----------------|--------------------|-----------|
| Vercel Hosting | Pro Plan           | $20/month |
| Database       | Supabase Free      | $0/month  |
| Domain         | .com               | $12/year  |

**Total:** ~$21/month
