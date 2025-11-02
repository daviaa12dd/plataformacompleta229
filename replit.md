## Overview

ExecutiveAI Pro is a full-stack SaaS platform providing comprehensive business management with AI-powered tools. It features an executive dashboard, Google Calendar integration, a Notion-style workspace, billing capabilities, and biometric authentication. Optimized for Replit deployment, the platform aims to deliver a robust, production-ready solution for businesses, focusing on a premium user experience and efficient operations.

## User Preferences

- I prefer simple language
- I like functional programming
- I want iterative development
- Ask before making major changes
- I prefer detailed explanations

## System Architecture

The application uses a modern tech stack: React 18, TypeScript, Vite, Tailwind CSS, Radix UI, React Query, and Wouter for a PWA-supported frontend. The backend is an Express.js and TypeScript API, integrated with PostgreSQL (Drizzle ORM), JWT authentication, multi-tenancy, background job queues, and security middleware. A unified multi-channel notification service (Push, Email, WhatsApp) intelligently selects communication channels. UI/UX emphasizes a premium dark theme with glassmorphism and golden accents, and a customizable color scheme selector. The project has a modular structure, separating frontend, backend, and shared code.

**Core Features:**
- Executive Dashboard for real-time business metrics.
- Client Management (CRM).
- Google Calendar synchronization with Google Meet integration.
- Notion-style Workspace with pages and databases.
- Billing with Open Banking integration.
- JWT and optional biometric authentication.
- PWA with offline capabilities and Web Push notifications.
- Forms Platform with a page-based builder and real-time preview.
- Comprehensive WhatsApp Business integration for lead management and communication.

**Technical Implementations:**
- Background job queues for asynchronous processing (emails, analytics, notifications, data-processing).
- API rate limiting.
- Multi-tenant architecture.
- Automatic monitoring and limit tracking.
- Redis caching with in-memory fallback.
- Standardized desktop page headers.
- Customizable color scheme selector with diverse variations.

**UI/UX Design:**
- Premium theme with glassmorphism and golden accents.
- Customizable color scheme selector.
- Consistent desktop page headers across platforms.
- Canva-like split-screen editor for forms with real-time preview on desktop, and tabbed view for mobile.

**System Design Choices:**
- Supports multiple concurrent platforms: Executive Dashboard, Forms Platform, Billing System.
- Modular component organization for scalability and maintainability.
- Centralized router patterns for managing views and state.

## External Dependencies

- **Pluggy.ai:** Open Banking integration for billing.
- **Supabase:** Workspace storage (with localStorage fallback).
- **Google Calendar API:** Calendar integration.
- **Evolution API:** WhatsApp Business integration.
- **N8N:** Automation workflows.
- **Sentry:** Error monitoring (disabled by default).
- **Resend:** Email service (disabled by default).
- **PostgreSQL:** Primary relational database (Drizzle ORM).
- **Redis:** Caching (with in-memory fallback).