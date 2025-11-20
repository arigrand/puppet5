# SmartFrame Scraper

## Overview
Professional image metadata extraction tool for SmartFrame search results. This application allows users to scrape image metadata from SmartFrame.com search URLs, extract detailed information, and export results in JSON or CSV format.

## Project Structure
- **Frontend**: React + Vite + Tailwind CSS + Radix UI components
- **Backend**: Express.js server with TypeScript
- **Database**: PostgreSQL (production/Replit) with SQLite fallback (local development)
- **Scraper**: Puppeteer-based web scraper with configurable options

## Key Features
- Bulk URL scraping support (up to 50 URLs per request)
- Rate limiting to prevent abuse
- Real-time progress tracking via WebSocket
- Configurable scraping options (max images, auto-scroll, concurrency)
- Canvas extraction for high-quality images
- Metadata normalization (title, subject, tags, comments, authors, date taken, copyright)
- Export to JSON or CSV formats
- **Advanced VPN IP Rotation System**:
  - Support for NordVPN and Windscribe CLI
  - Multiple rotation strategies (manual, time-based, count-based, adaptive)
  - Automatic IP tracking and verification
  - Secure command execution (prevents command injection)
  - User-friendly configuration UI

## Technology Stack
- **Frontend**: 
  - React 18
  - Vite (dev server on port 5000)
  - TailwindCSS v4
  - Wouter (routing)
  - TanStack Query (data fetching)
  - Radix UI (components)
  
- **Backend**:
  - Express.js
  - TypeScript
  - Drizzle ORM
  - Puppeteer (web scraping)
  - WebSocket (real-time updates)
  
- **Database**:
  - PostgreSQL (via @neondatabase/serverless for Replit)
  - SQLite (better-sqlite3 for local development)

## Development Setup
The application is configured to run on port 5000 with the following workflow:
- Command: `npm run dev`
- Output: Webview (accessible via Replit preview)
- Frontend + Backend served together from the same port

## Database Configuration
- Uses PostgreSQL when `DATABASE_URL` is set (Replit environment)
- Falls back to SQLite (`./data/local.db`) for local development
- Schema migrations via Drizzle Kit: `npm run db:push`

## Known Issues
- **Neon Serverless Driver Bug**: The @neondatabase/serverless v0.10.4 has a known bug when processing empty result sets. This is handled with try-catch wrappers in the storage layer that gracefully return empty arrays.
- **PostCSS Warning**: A harmless warning about PostCSS `from` option appears during builds but doesn't affect functionality.

## API Endpoints
- `POST /api/scrape/start` - Start a single scrape job
- `POST /api/scrape/bulk` - Start multiple scrape jobs
- `GET /api/scrape/jobs` - Get all scrape jobs
- `GET /api/scrape/job/:jobId` - Get a specific job with results
- `GET /api/export/:jobId?format=json|csv` - Export job results

## Configuration Files
- `scraper.config.json` - Scraper settings (VPN, wait times, concurrency, metadata timeouts)
- `vite.config.ts` - Frontend dev server configuration (port 5000, host 0.0.0.0)
- `drizzle.config.ts` - Database migrations configuration
- `tsconfig.json` - TypeScript configuration

## Performance Optimizations (November 20, 2025)
### Bundle Size Reduction
- **Removed 72 unused npm packages** including:
  - Multiple @radix-ui components (radio-group, sidebar, checkbox, menubar, etc.)
  - Heavy libraries (framer-motion, recharts, react-resizable-panels)
  - Development tools and unused dependencies
- **CSS bundle reduced by 23%**: 52.21 kB → 40.23 kB (9.00 kB → 7.29 kB gzipped)
- **File count reduced by 30 files** (27 unused UI components + 3 root files)

### Code Splitting & Lazy Loading
- Implemented React.lazy() for route-based code splitting
- Added Suspense boundaries for smooth loading experience
- Lazy-loaded NotFound page reduces initial bundle size
- Manual chunk splitting strategy:
  - `react-vendor`: React core libraries (243.78 kB / 78.76 kB gzipped)
  - `ui-vendor`: Radix UI components
  - `form`: Form handling libraries (62.18 kB / 14.88 kB gzipped)
  - `router`: Wouter routing (3.18 kB / 1.65 kB gzipped)
  - `icons`: Lucide React icons
  - `vendor`: Other dependencies (86.16 kB / 27.54 kB gzipped)

### React Performance
- Added useMemo for filtered images to prevent unnecessary recalculations
- Added useCallback for event handlers to prevent unnecessary re-renders
- Optimized component re-rendering with proper memoization

### Build Optimizations
- Terser minification with aggressive compression
- Production console.log removal
- CSS code splitting enabled
- Dynamic chunk strategy to avoid referencing removed packages
- Source maps disabled for smaller production builds

### UX Improvements
- Centralized export functionality through ExportModal
- Custom radio button implementation to avoid reinstalling dependencies
- Cleaner component structure with reduced duplication

### Results
- **Final bundle**: 11 optimized chunks for better caching
- **Faster initial load**: Lazy-loaded routes reduce startup time
- **Better caching**: Vendor code separated from app code
- **Smaller downloads**: Users only download what they need

## VPN IP Rotation System (November 20, 2025)

### Overview
The scraper includes a comprehensive VPN IP rotation system to avoid rate limiting and detection. Supports multiple VPN providers and rotation strategies.

### Supported VPN Providers
1. **NordVPN CLI** - Fully automated with `nordvpn` command
2. **Windscribe CLI** - Fully automated with `windscribe` command
3. **Manual Mode** - For any VPN (prompts user to change manually)

### Rotation Strategies
- **Manual**: IP changes only when requested
- **Count-based**: Rotate after X successful scrapes
- **Time-based**: Rotate every X minutes
- **Adaptive**: Combines failures, count, and time (Recommended)

### Configuration Example (scraper.config.json)
```json
{
  "vpn": {
    "enabled": true,
    "clientType": "nordvpn",
    "rotationStrategy": "adaptive",
    "rotationCount": 500,
    "rotationIntervalMs": 3600000,
    "changeAfterFailures": 5,
    "serverList": ["United_States", "Canada", "uk2435"]
  }
}
```

### Security Features
- **Command Injection Prevention**: Uses `spawn()` for secure execution
- **Three-Stage Verification**: Process success → Network connectivity → IP change
- **IP Tracking**: Monitors and logs IP changes
- **Audit Trail**: All rotation events logged

### UI Component
- Configuration panel: `client/src/components/scraper/vpn-config-panel.tsx`
- User-friendly interface with tooltips and validation
- Real-time feedback and status indicators

## Recent Changes (November 20, 2025)
1. **GitHub Import to Replit Setup Complete**:
   - Installed all npm dependencies (536 packages)
   - Created .gitignore for proper version control
   - Configured workflow to run on port 5000 with webview output
   - Verified PostgreSQL database connection (DATABASE_URL configured)
   - Application running successfully with frontend + backend on port 5000
   - Deployment configured for VM target with build and run commands
2. Added PostgreSQL database support with proper schema migration
3. Fixed Neon serverless driver bug with error handling wrappers
4. Configured deployment for production (VM deployment target)
5. Implemented comprehensive performance optimizations (see above)
6. **Implemented Advanced VPN IP Rotation System**:
   - Secure command execution using `spawn()` (prevents command injection)
   - Support for NordVPN and Windscribe CLI
   - Multiple rotation strategies (manual, time-based, count-based, adaptive)
   - Three-stage connection verification
   - IP tracking and audit logging
   - User-friendly configuration UI component

## Deployment
- Type: VM (stateful, maintains server state)
- Build: `npm run build`
- Run: `npm start`
- Port: 5000 (automatically configured)

## User Preferences
- None documented yet

## Notes
- The application is designed to scrape SmartFrame.com search results only
- Duplicate URLs are automatically filtered in bulk requests
- Rate limiting: configurable per client IP
- All scraped data is stored with normalized metadata for easy CSV export
