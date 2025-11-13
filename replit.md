# ExecutiveAI Pro

### Overview
ExecutiveAI Pro is a comprehensive SaaS platform for business management, integrating AI capabilities, an Executive Dashboard, WhatsApp Business features, a Notion-style Workspace, and connectivity with over 200 Brazilian banks. The platform aims to streamline business operations with real-time metrics, advanced communication tools, and robust financial integrations.

### User Preferences
No specific user preferences were provided in the original document.

### System Architecture

**UI/UX Decisions:**
- **Frontend Framework:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive design.
- **Routing:** Wouter for efficient client-side navigation.
- **Theming:** Premium dark theme with glassmorphism effects.
- **PWA:** Installable Progressive Web App with push notifications.

**Technical Implementations:**
- **Backend Framework:** Express.js with TypeScript.
- **Database:** PostgreSQL managed with Drizzle ORM.
- **Authentication:** JWT and session-based authentication with WebAuthn biometric support.
- **Multi-tenancy:** Designed to support multiple tenants.
- **WhatsApp Business Integration:** Utilizes Evolution API for messaging, automatic labels, and contact name resolution with Redis caching.
- **Workspace:** Notion-like editor with rich content, databases, and Kanban boards.
- **File Management:** Upload capabilities with OCR via N8N integration.
- **Caching:** Aggressive Redis caching for instant loading of frequently accessed data (e.g., WhatsApp chats/contacts), with automatic fallback to in-memory cache if Redis is unavailable.
- **Development Environment:** Configured for Replit with Vite's `allowedHosts: ['all']` and HMR over WSS.
- **Deployment:** VM-based deployment with `npm run build` and `npm start` commands.

**Feature Specifications:**
- **Executive Dashboard:** Real-time business metrics and analytics.
- **Google Calendar:** Synchronization capabilities.
- **WhatsApp Labels System:** Automatically syncs Supabase forms with colored labels for workflow management (e.g., Approved, Rejected, Incomplete, Initial Contact, Pending Meeting, Meeting Scheduled, Consultant).
- **Pluggy Banking:** Integration with over 200 Brazilian banks for financial transactions and data.

### External Dependencies

- **PostgreSQL:** Primary database for persistent data storage.
- **Drizzle ORM:** Used for database schema synchronization and object-relational mapping with PostgreSQL.
- **Supabase:** Integrated for specific functionalities including Workspace (pages, databases, boards), Forms (forms, submissions), Product (products, suppliers, resellers, categories, print queue), Invoicing (files), and Dashboard data.
- **Redis/Upstash:** Utilized for high-performance caching, particularly for WhatsApp chat and contact data.
- **Evolution API:** Third-party API for WhatsApp Business integration.
- **N8N:** Used for OCR processing during file management workflows.
- **Google Calendar API:** For calendar synchronization features.
- **Pluggy Banking API:** For integration with Brazilian banking institutions.