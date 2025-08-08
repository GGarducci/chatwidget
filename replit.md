# Overview

This project is a chat widget demonstration application built as a full-stack web application. The main purpose is to showcase an embeddable chat widget that can be integrated into any website. The application consists of a React frontend that demonstrates the widget functionality and provides integration instructions, while the backend serves the widget script and handles chat message API endpoints.

The chat widget is designed to be a self-contained, customizable component with a floating bubble interface that provides a modern chat experience with smooth animations and responsive design.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development and optimized production builds
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent UI components
- **State Management**: TanStack Query (React Query) for server state management
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: Comprehensive shadcn/ui component system with Radix UI primitives

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful endpoints with JSON responses
- **Static File Serving**: Express static middleware for serving the chat widget script
- **Development**: Custom Vite integration for hot module replacement and development server

## Data Storage
- **Database**: PostgreSQL configured through Drizzle ORM
- **ORM**: Drizzle with type-safe query building and schema management
- **Connection**: Neon Database serverless PostgreSQL adapter
- **Schema Management**: Drizzle Kit for migrations and schema synchronization
- **Fallback Storage**: In-memory storage implementation for development/testing

## Widget Integration System
- **Deployment**: Self-contained JavaScript file (`chat-widget.js`) served as static asset
- **Integration**: Simple script tag inclusion with optional configuration
- **Customization**: Configuration object for colors, positioning, and messaging
- **Compatibility**: Vanilla JavaScript implementation for maximum compatibility

## Development Tools
- **TypeScript Configuration**: Strict type checking with path mapping for clean imports
- **Code Quality**: ESLint and Prettier integration through Vite
- **Development Server**: Vite dev server with Express backend integration
- **Build Process**: Separate build steps for frontend (Vite) and backend (esbuild)

## Authentication & Session Management
- **Session Storage**: PostgreSQL-based session storage using connect-pg-simple
- **User Management**: Basic user schema with username/password authentication
- **Security**: Session-based authentication with secure cookie handling

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Environment Configuration**: DATABASE_URL environment variable for connection string

## UI Component Libraries
- **Radix UI**: Accessible, unstyled UI primitives for complex components
- **shadcn/ui**: Pre-built component library built on Radix UI and Tailwind CSS
- **Tailwind CSS**: Utility-first CSS framework with custom design tokens

## Development & Build Tools
- **Vite**: Frontend build tool with React plugin and custom Replit integration
- **esbuild**: Fast JavaScript bundler for backend build process
- **TypeScript**: Type checking and compilation across frontend, backend, and shared code

## External Fonts & Assets
- **Google Fonts**: Inter font family for consistent typography
- **Lucide React**: Icon library for UI elements

## Utility Libraries
- **TanStack Query**: Server state management and caching
- **React Hook Form**: Form handling with validation
- **date-fns**: Date manipulation and formatting
- **clsx & tailwind-merge**: Dynamic class name generation and optimization

The architecture follows a monorepo structure with shared TypeScript types and utilities, enabling type safety across the entire application while maintaining clear separation between frontend, backend, and shared concerns.