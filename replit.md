# Order Management System

## Overview

This is a modern Progressive Web Application (PWA) for managing orders in a stationery, MDF, and sublimation business. The system provides comprehensive order tracking with status management, customer information, and financial reporting capabilities. Built as a full-stack TypeScript application with offline support and mobile-first design.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development practices
- **UI Library**: Radix UI components with shadcn/ui styling system for consistent, accessible interfaces
- **Styling**: Tailwind CSS with custom design tokens and CSS variables for theming
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query for server state management with caching and synchronization
- **Forms**: React Hook Form with Zod validation for robust form handling
- **PWA Features**: Service Worker registration, offline caching, and installable app manifest

### Backend Architecture
- **Runtime**: Node.js with Express.js for the REST API server
- **Language**: TypeScript with ES modules for modern JavaScript features
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Schema Validation**: Zod schemas shared between client and server for consistent data validation
- **Storage Strategy**: In-memory storage with database persistence, designed for easy migration to full database implementation

### Data Architecture
- **Orders System**: Main entity with customer information, financial tracking, and status flags
- **Order Items**: Linked items with product details, categories, quantities, and pricing
- **Status Tracking**: Boolean flags for production stages (in production, ready, delivered, paid)
- **Categories**: Support for three business lines - papelaria (stationery), mdf, sublimacao (sublimation)
- **Customer Origins**: Track order sources (WhatsApp, Messenger, Instagram)

### Offline Capabilities
- **IndexedDB Integration**: Local database for offline order storage and synchronization
- **Service Worker**: Caches static assets and provides offline functionality
- **Progressive Enhancement**: Graceful degradation when server is unavailable
- **Data Sync**: Automatic synchronization with server when connection is restored

### Mobile-First Design
- **Responsive Layout**: Adaptive interface that works on all screen sizes
- **Mobile Navigation**: Bottom tab bar for mobile devices, sidebar for desktop
- **Touch-Friendly**: Optimized for touch interactions and mobile workflows
- **PWA Installation**: Can be installed as a native app on mobile devices

## External Dependencies

### Database & Storage
- **PostgreSQL**: Primary database with Neon Database serverless hosting
- **Drizzle ORM**: Type-safe database operations with automatic schema generation
- **IndexedDB**: Browser-based storage for offline functionality

### UI & Styling
- **Radix UI**: Headless component library for accessibility and customization
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **Font Awesome**: Icon library for consistent iconography
- **Google Fonts**: Inter font family for modern typography

### Development & Build
- **Vite**: Fast build tool with HMR and TypeScript support
- **ESBuild**: Fast bundling for production builds
- **PostCSS**: CSS processing with Autoprefixer

### Utilities & Libraries
- **TanStack Query**: Server state management with caching
- **React Hook Form**: Form management with validation
- **Zod**: Schema validation for type safety
- **Date-fns**: Date manipulation and formatting
- **Wouter**: Lightweight routing solution
- **Class Variance Authority**: Component variant management

## Production Deployment

### Netlify Configuration
- **Deployment Platform**: Netlify with serverless functions
- **Build Command**: `npm run build`
- **Functions Directory**: `netlify/functions`
- **API Routes**: Serverless functions handle all backend operations
- **Storage**: In-memory storage with IndexedDB fallback for offline functionality
- **Performance**: Auto-refresh every 30 seconds, PWA caching, CORS configured

### Deploy Files
- `netlify.toml`: Build configuration and redirects
- `netlify/functions/api.ts`: Main serverless API handler
- `DEPLOY_NETLIFY.md`: Complete deployment instructions
- `OTIMIZACAO_DEPLOY.md`: Production optimization guide
- `_headers`: Security and CORS headers

### Production Features
- ✅ PWA installable on mobile devices
- ✅ Offline functionality with IndexedDB storage
- ✅ Auto-refresh for real-time data updates
- ✅ Serverless backend with Netlify Functions
- ✅ Security headers and CORS properly configured
- ✅ Performance optimized build process