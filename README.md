# Hiledetr

A React application with Vercel Web Analytics integration.

## Features

- React 18
- React Router
- Vercel Web Analytics

## Getting Started

### Prerequisites

- Node.js 16.x or later
- npm, pnpm, yarn, or bun

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

### Build

```bash
npm run build
```

### Preview

```bash
npm run preview
```

## Vercel Web Analytics

This project includes Vercel Web Analytics for tracking page views and user interactions.

The analytics are configured in two ways:

1. **Script Tag Method** (index.html): The analytics script is included in the HTML file for immediate tracking.

2. **Vercel Configuration** (vercel.json): Analytics are enabled in the Vercel deployment configuration.

To view analytics:
1. Deploy to Vercel
2. Navigate to Analytics in your Vercel dashboard
3. Data will appear after users visit your site

## Deployment

Deploy to Vercel:

```bash
vercel deploy
```

Or connect your repository to Vercel for automatic deployments.

## License

MIT
