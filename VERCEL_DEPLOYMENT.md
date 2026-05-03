# 🚀 Vercel Deployment Guide with Speed Insights

This guide covers deploying the Messenger Flutter web application to Vercel with Speed Insights enabled.

## Prerequisites

- Vercel account (free at [vercel.com](https://vercel.com))
- Git repository connected to Vercel
- Flutter project with web support enabled ✅ (Already configured)

## Vercel Speed Insights Setup

### What is Speed Insights?

Vercel Speed Insights provides real-time performance monitoring for your web application, tracking metrics like:
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- Cumulative Layout Shift (CLS)
- First Input Delay (FID)
- Time to First Byte (TTFB)

### Already Configured ✅

The Speed Insights script has been added to `frontend/web/index.html`:

```html
<!-- Vercel Speed Insights -->
<script>
  window.si = window.si || function () { (window.siq = window.siq || []).push(arguments); };
</script>
<script defer src="/_vercel/speed-insights/script.js"></script>
```

This script will automatically start collecting performance data once you:
1. Deploy to Vercel
2. Enable Speed Insights in your Vercel dashboard

## Deployment Steps

### Option 1: Deploy via Vercel Dashboard (Recommended)

1. **Sign up/Login to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign up with GitHub, GitLab, or Bitbucket

2. **Import Your Repository**
   - Click "Add New..." → "Project"
   - Select your `mail` repository
   - Vercel will auto-detect the Flutter project

3. **Configure Build Settings**
   - **Framework Preset**: Other
   - **Root Directory**: `frontend`
   - **Build Command**: 
     ```bash
     if [ ! -d "/tmp/flutter" ]; then git clone https://github.com/flutter/flutter.git --depth 1 --branch stable /tmp/flutter; fi && export PATH="/tmp/flutter/bin:$PATH" && flutter pub get && flutter build web --release
     ```
   - **Output Directory**: `build/web`
   - **Install Command**: Leave empty or use:
     ```bash
     echo "Flutter will be installed in build command"
     ```

4. **Deploy**
   - Click "Deploy"
   - Wait for the build to complete (first build takes ~5-10 minutes due to Flutter installation)
   - Your app will be live at `https://your-project.vercel.app`

5. **Enable Speed Insights**
   - Go to your project dashboard
   - Click "Speed Insights" in the sidebar
   - Click "Enable Speed Insights"
   - The `/_vercel/speed-insights/script.js` endpoint will be automatically available
   - Start seeing data after user visits (usually within a few minutes)

### Option 2: Deploy via Vercel CLI

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   # or
   yarn global add vercel
   # or
   pnpm add -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy from Project Root**
   ```bash
   cd /path/to/mail
   vercel
   ```

4. **Follow the prompts**
   - Set up and deploy: `Y`
   - Scope: Select your account
   - Link to existing project: `N` (first time)
   - Project name: `messenger` (or your choice)
   - Directory with code: `./frontend`
   - Override settings: `Y`
   - Build Command: `flutter build web --release` (after Flutter is available)
   - Output Directory: `build/web`
   - Development Command: Leave default

5. **Enable Speed Insights** (same as Option 1, step 5)

## Flutter Web Build Configuration

### What Was Added

1. **Web Platform Support**
   - Generated `frontend/web/` directory with:
     - `index.html` - Main HTML file with Speed Insights script
     - `manifest.json` - Web app manifest
     - `icons/` - App icons for PWA
     - `favicon.png` - Browser favicon

2. **Vercel Configuration Files**
   - `vercel.json` - Root-level configuration
   - `frontend/vercel.json` - Frontend-specific configuration

3. **Speed Insights Integration**
   - Script tag added to `index.html`
   - Automatic performance data collection
   - No additional code changes needed in Flutter

### Build Locally (Testing)

To test the web build locally:

```bash
# Make sure Flutter is installed
cd frontend

# Build for web
flutter build web --release

# Serve locally
cd build/web
python3 -m http.server 8000
# or
npx serve .
```

Visit `http://localhost:8000` to test the web app.

## Viewing Speed Insights Data

Once deployed and Speed Insights is enabled:

1. Go to your Vercel project dashboard
2. Click "Speed Insights" in the sidebar
3. View real-time performance metrics:
   - **Performance Score**: Overall score (0-100)
   - **Core Web Vitals**: LCP, FID, CLS
   - **Device Breakdown**: Mobile vs Desktop
   - **Page-by-Page Analysis**: Performance per route
   - **Historical Trends**: Performance over time

### Understanding the Metrics

- **Good**: Green scores, optimal performance
- **Needs Improvement**: Yellow scores, some optimization needed
- **Poor**: Red scores, requires attention

## Optimization Tips

### Improve Flutter Web Performance

1. **Code Splitting**
   ```bash
   flutter build web --release --split-debug-info=build/debug_info
   ```

2. **Optimize Images**
   - Use WebP format
   - Compress images before adding to assets
   - Use `cached_network_image` for remote images

3. **Lazy Loading**
   - Load routes lazily
   - Defer non-critical assets

4. **Tree Shaking**
   - Remove unused dependencies
   - Use `--tree-shake-icons` flag

5. **Caching**
   - Enable service worker for offline support
   - Configure cache headers in Vercel

### Vercel-Specific Optimizations

1. **Enable Edge Network**
   - Automatically enabled on all Vercel deployments
   - Serves content from nearest edge location

2. **Compression**
   - Brotli compression enabled by default
   - Reduces JavaScript bundle sizes

3. **Image Optimization** (if using Vercel Image Optimization)
   - Add `@vercel/image` for optimized images
   - Automatic format conversion and resizing

## Troubleshooting

### Build Fails on Vercel

**Issue**: Flutter not found
- **Solution**: Ensure the build command includes Flutter installation

**Issue**: Out of memory
- **Solution**: Upgrade to Vercel Pro for more resources

**Issue**: Build timeout
- **Solution**: Optimize dependencies, increase timeout in Vercel settings

### Speed Insights Not Showing Data

**Issue**: No data after deployment
- **Solution**: 
  1. Verify Speed Insights is enabled in dashboard
  2. Check that script is loaded (inspect page source)
  3. Visit the site to generate initial data
  4. Wait 5-10 minutes for data processing

**Issue**: Script returns 404
- **Solution**: Ensure you've enabled Speed Insights in the Vercel dashboard

### Performance Issues

**Issue**: Low performance scores
- **Solution**: 
  1. Check Flutter web build mode (use `--release`)
  2. Optimize images and assets
  3. Review Speed Insights recommendations
  4. Consider code splitting for large apps

## Continuous Deployment

### Automatic Deployments

Vercel automatically deploys when you push to your repository:
- **Production**: Deploys from `main` branch
- **Preview**: Deploys from feature branches
- **Speed Insights**: Available on all deployments

### Environment Variables

If you need environment variables:
1. Go to Project Settings → Environment Variables
2. Add variables like:
   - `API_URL`: Backend API endpoint
   - `FLUTTER_WEB_RENDERER`: `canvaskit` or `html`

### Deploy Hooks

Set up deploy hooks for custom workflows:
1. Project Settings → Git → Deploy Hooks
2. Create hook URL
3. Trigger deployments via webhook

## Backend Considerations

### Current Setup

- **Backend**: Go server (separate deployment)
- **Frontend**: Flutter web on Vercel

### Connecting Frontend to Backend

Update API endpoint in Flutter code:

```dart
// lib/services/api_service.dart
static const String baseUrl = 'https://your-backend.herokuapp.com';
// or use environment variables
```

### CORS Configuration

Ensure your Go backend allows Vercel domain:

```go
// backend/main.go
config := cors.DefaultConfig()
config.AllowOrigins = []string{
    "https://your-project.vercel.app",
    "https://*.vercel.app", // For preview deployments
}
```

## Additional Resources

- [Vercel Documentation](https://vercel.com/docs)
- [Speed Insights Docs](https://vercel.com/docs/speed-insights)
- [Flutter Web Deployment](https://docs.flutter.dev/deployment/web)
- [Flutter Web Performance](https://docs.flutter.dev/perf/web-performance)

## Support

For issues:
1. Check Vercel deployment logs
2. Review Flutter build output
3. Inspect Speed Insights dashboard
4. Contact Vercel support (Pro plan) or community

---

**Speed Insights is now configured! 🎉**

Deploy to Vercel and enable Speed Insights in your dashboard to start monitoring performance.
