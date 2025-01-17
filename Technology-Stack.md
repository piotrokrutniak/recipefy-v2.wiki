# Technology Stack Documentation

## Core Technologies

### Framework & Runtime

- **Next.js** (v14.2.15)
  - React-based full-stack framework
  - Uses App Router for server-side and client-side rendering
  - Built on Node.js runtime

### Frontend

- **React** (v18)
  - Core UI library
  - Server and Client Components

### Database & ORM

- **Prisma** (v5.20.0)
  - Type-safe ORM
  - Database schema management and migrations
  - Query builder
- **PostgreSQL** (Database)
  - Relational database system

## Authentication

- **NextAuth.js** (v4.24.8)
  - Authentication solution for Next.js
  - Google OAuth provider integration
  - Prisma adapter for database session handling

## UI Components & Styling

### Component Libraries

- **Radix UI**
  - Headless component primitives
  - Key components used:
    - Accordion, Alert Dialog, Avatar
    - Dialog, Dropdown Menu
    - Navigation Menu
    - Tabs, Toast
    - Form controls (Checkbox, Radio, Select)
    - And many more accessibility-first components

### Styling & Design

- **Tailwind CSS** (v3.4.1)
  - Utility-first CSS framework
  - Custom animations via `tailwindcss-animate`
  - Class merging via `tailwind-merge`
- **Class Variance Authority**
  - Type-safe component variants
- **CLSX**
  - Utility for conditional class names

## Data Management & Forms

- **TanStack Query** (v5.59.13)
  - Data fetching and caching
  - Server state management
- **React Hook Form** (v7.53.0)
  - Form state management
  - Form validation
- **Zod** (v3.23.8)
  - Schema validation
  - TypeScript-first validation library

## Rich Text Editing

- **React Quill** (v2.0.0)
  - Rich text editor
  - WYSIWYG editing capabilities
- **HTML React Parser**
  - HTML to React component conversion

## UI Enhancement Libraries

- **Embla Carousel**
  - Touch-friendly carousel/slider
  - Autoplay functionality
- **Sonner** (v1.5.0)
  - Toast notifications
- **Lucide React** (v0.452.0)
  - Icon library
- **React Icons** (v5.3.0)
  - Comprehensive icon library
- **React Day Picker**
  - Date picker component
- **Recharts** (v2.13.0)
  - Charting library for React

## Development Tools

### TypeScript

- **TypeScript** (v5)
  - Static type checking
  - Enhanced IDE support

### Code Quality

- **ESLint** (v8)
  - Code linting
  - Next.js specific configurations
  - TypeScript integration

## API Communication

- **Axios** (v1.7.7)
  - HTTP client
  - Promise-based API requests

## Themes & Styling Utilities

- **next-themes** (v0.3.0)
  - Dark/light theme management
- **CVA (Class Variance Authority)**
  - Type-safe styling variants

## Development Dependencies

- **Prisma CLI**
  - Database schema management
  - Migration tools
- **TypeScript Types**
  - `@types/react`
  - `@types/react-dom`
  - `@types/node`

## Project Structure

src/
├── app/ # Next.js App Router
├── components/ # React components
├── lib/ # Utility functions
├── types/ # TypeScript types
└── prisma/ # Database schema

## Environment Setup

Required environment variables:

- Database connection
- Authentication credentials
- API endpoints
- Other service configurations

For detailed environment setup, refer to the Environment Setup Guide.
