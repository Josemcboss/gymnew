# GymPro - Gym Management System

## Overview

GymPro is a comprehensive gym management web application built with a modern React frontend and Express.js backend. The system handles client management, membership tracking, payment processing, and check-in/check-out functionality for gym operations. It features a clean, professional interface with dashboard analytics and comprehensive client management capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: Shadcn/ui component library built on Radix UI primitives for accessible, customizable components
- **Styling**: Tailwind CSS with custom CSS variables for theming and responsive design
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Forms**: React Hook Form with Zod validation for type-safe form handling
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework for RESTful API endpoints
- **Language**: TypeScript for type safety across the full stack
- **Database ORM**: Drizzle ORM for type-safe database operations and schema management
- **Validation**: Zod schemas shared between frontend and backend for consistent data validation
- **Session Management**: Express sessions with PostgreSQL storage using connect-pg-simple
- **Storage Pattern**: Repository pattern with in-memory fallback storage for development

### Database Design
- **Primary Database**: PostgreSQL with connection pooling via Neon serverless
- **Schema Management**: Drizzle Kit for migrations and schema evolution
- **Core Entities**:
  - Clients: Customer information, contact details, health notes
  - Memberships: Subscription types, pricing, duration, active status
  - Payments: Transaction records, payment methods, status tracking
  - Check-ins: Entry/exit logging with timestamps

### API Structure
- **RESTful Design**: Standard HTTP methods and status codes
- **Route Organization**: Modular route handlers with consistent error handling
- **Data Flow**: Request validation → business logic → database operations → response formatting
- **Error Handling**: Centralized middleware for consistent error responses

### Development Tools
- **Monorepo Structure**: Shared types and schemas between client and server
- **Hot Reload**: Vite HMR for frontend, tsx for backend development
- **Type Checking**: Comprehensive TypeScript configuration with strict mode
- **Code Organization**: Path aliases for clean imports and modular architecture

## External Dependencies

### Database Services
- **Neon Database**: Serverless PostgreSQL hosting with automatic scaling
- **Connection Pooling**: @neondatabase/serverless for optimized database connections

### UI/UX Libraries
- **Radix UI**: Comprehensive set of accessible, unstyled UI primitives
- **Lucide React**: Modern icon library with consistent styling
- **TailwindCSS**: Utility-first CSS framework with custom design tokens
- **Class Variance Authority**: Type-safe component variant management

### Development Dependencies
- **Vite Plugins**: Runtime error overlay and development cartographer for Replit integration
- **PostCSS**: CSS processing with Tailwind and Autoprefixer
- **Date-fns**: Lightweight date manipulation and formatting library

### Validation & Forms
- **Zod**: Schema validation with TypeScript inference
- **React Hook Form**: Performant form library with minimal re-renders
- **Drizzle-Zod**: Integration between Drizzle schemas and Zod validation