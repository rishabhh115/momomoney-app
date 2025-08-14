# MomoMoney Project Documentation

## Project Overview
**Project Name:** MomoMoney  
**Repository:** https://github.com/rishabhh115/momomoney-app  
**Created:** August 14, 2025
**Type:** Web Application (Astro-based)
**Tagline:** "Managing money was never this simple."

## Project Description
MomoMoney is a comprehensive business financial management platform that provides clean P&L views, team management, role-based permissions, and financial oversight. The application supports multiple business entities with sophisticated access controls and approval workflows.

### Key Features
- **Dual Entry Paths:** Team Head management vs Business Member access
- **Financial Overview:** Clean P&L summaries with trend analysis
- **Holdings Management:** Multi-currency accounts and asset tracking
- **Team Management:** Role-based permissions with overrides
- **Approval Workflows:** Pending actions and request management
- **Alert System:** Configurable expense limits and P&L monitoring
- **Multi-Business Support:** Users can belong to multiple businesses

## Technology Stack

### Primary Stack (Based on User Preferences)
- **Web Application:** Astro
- **Desktop Application:** Tauri v2 + SvelteKit
- **Language:** TypeScript (preferred over interfaces)
- **Version Control:** Git + GitHub

### Related Projects
- **warp-internal:** Client side application (~/Repos/warp-internal)
- **warp-server:** Server application (~/Repos/warp-server) 
- **warp-proto-apis:** Shared API schemas (~/Repos/warp-proto-apis)

## Development Guidelines

### Code Standards
- Use `type` over `interface` when writing TypeScript types
- Ensure JSDoc comments are concise (follow Hemingway Test guidelines)
- Run `check` package script for type checking
- Run `format` package script for code formatting

### Security Guidelines
- Never expose environment variables or secrets in code output
- Store secrets as environment variables, not inline in commands
- Use {{secret_name}} placeholder format when referencing secrets in documentation

### Git Workflow
- When updating schema types in warp-proto-apis:
  1. Push changes to git
  2. Update installed types in server and client using commit hash

## Project Structure
```
momomoney/
├── .git/
├── .gitignore          # Node.js template
├── README.md
├── PROJECT.md          # This file
└── [Additional structure to be defined]
```

## Architecture Overview

### Application Structure
- **Landing Page:** Brand header, hero section, dual entry paths
- **Authentication:** Separate flows for Team Heads vs Business Members
- **Business Selection:** Multi-business dashboard for Team Heads
- **Main Application:** Role-gated navigation with responsive design

### User Personas
1. **Team Head:** Owns/manages businesses, full access
2. **Business Member:** Logs into specific business with role-based access

### Navigation Structure
**Desktop Sidebar:**
- Home, Financials, Income, Expenses, Calendar
- Approvals, Holdings, Team, Analytics, Settings
- Alerts (new - configurable expense/P&L limits)

**Mobile:** Bottom nav + More menu with + Add button

### Role-Based Access
**Role Presets:**
- **Owner:** Full access
- **Top Manager:** Manage most features
- **Manager:** Approve/view permissions
- **Accountant:** Manage postings
- **Staff:** Self-only access
- **Viewer:** Read-only access

**Per-Module Overrides:** Hidden/View/Manage for each module

## API Integration
[If using shared schemas from warp-proto-apis, document here]

## Page Structure & Components

### Page A: Login/Signup (Auth Entry)
**Routes:** `/auth/login`, `/auth/signup`, `/b/{code}`, `/b`

**Components:**
- Brand header with tagline
- Hero section with dual entry paths
- Team Head cards (Login/Signup)
- Business Portal (code input + email login)
- Support modal, Verify email card

**Edge Cases - Login & Signup:**

**Authentication Failures:**
- Invalid email format → inline validation error
- Weak password → strength requirements display
- Wrong credentials → generic "Invalid credentials" message
- Account locked → "Account temporarily locked" with unlock time
- Too many failed attempts → reCAPTCHA trigger

**Business Code Issues:**
- Invalid/non-existent code → "Business not found" with back link
- Expired business code → "Business access expired" message
- Deactivated business → "Business currently unavailable"
- User not member of business → "Access denied" with request access option

**Email & Verification:**
- Unverified email login attempt → redirect to verification screen
- Expired verification token → "Link expired, request new one"
- Already verified email → redirect to login
- Email delivery failure → show alternative contact methods

**Session & Security:**
- Session timeout → redirect to login with timeout message
- Concurrent session limit → "Maximum sessions reached" warning
- Suspicious login location → additional verification required
- Revoked access mid-session → immediate logout with message

**Network & Technical:**
- Network connectivity issues → "Connection error, please retry"
- Server errors → "Service temporarily unavailable"
- Slow loading → skeleton screens and loading indicators
- Form submission timeout → preserve form data, retry option

**User Experience:**
- Empty form submission → highlight required fields
- Browser back button → preserve form state where appropriate
- Password visibility toggle → secure implementation
- "Remember me" selection → secure cookie handling
- Auto-complete conflicts → proper form field naming

**Mobile Specific:**
- Keyboard covering inputs → scroll adjustment
- Touch target sizing → adequate button/link sizes
- Orientation changes → layout adaptation
- App switching → secure form data handling

### Page B.1: Terms & Agreements Gate
**Purpose:** First login consent capture
**Components:** Modal with policy sections, consent controls, role confirmation
**Records:** User consent with IP, timestamp, terms version

### Page C.1: Financial Overview
**Components:**
- Header with date filters (Today, Week, Month, Quarter, Year, Custom)
- KPI row (Income, Expenses, Net)
- Trend chart with toggle options
- Asset donut chart (read-only)
- Insights badges

### Page C.1a: Financial Details (Deep Dive)
**Components:**
- Grand total with asset breakdown
- Income vs Expenses trends
- Top customers/sectors breakdown
- Export functionality (CSV/PDF)

### Page C.2: Holdings (Accounts & Assets)
**Components:**
- List view with filters and bulk actions
- Create/Edit forms (type-specific fields)
- Support for Bank, Crypto, Cash holdings

### Page C.3: Team Management
**Components:**
- Member list with role management
- Bulk invite functionality
- Detail drawer with audit logs

### Page C.3a: Roles & Permissions
**Components:**
- Role preset selection
- Per-module permission overrides
- Visibility rules (hide modules if no access)

### Page E: Settings → Alerts
**Components:**
- Expense limit configuration (daily/monthly)
- P&L threshold settings
- Notification preferences
- Form validation for positive numbers

## Development Milestones

> **Strategy:** Build incrementally with isolated, testable components. Each milestone should be fully functional before moving to the next.

### Milestone 1: Project Setup & Foundation
**Goal:** Establish development environment and basic structure
**Duration:** 1-2 days

**Tasks:**
- [x] Initialize Astro project
- [x] Set up TypeScript configuration
- [x] Configure package.json with check/format scripts
- [x] Set up basic folder structure
- [x] Add ESLint, Prettier, and basic dependencies
- [x] Create component library foundation
- [x] Set up responsive design system (CSS/Tailwind)

**Deliverables:**
- Working Astro dev environment
- Component storybook/preview system
- Basic design tokens and utilities

### Milestone 2: Static Landing & Auth Pages (UI Only)
**Goal:** Build all authentication pages with static content and mock interactions
**Duration:** 3-4 days

**Tasks:**
- [ ] Page A: Landing page with dual entry paths
- [ ] Team Head Login/Signup forms (static)
- [ ] Business Portal pages (static)
- [ ] Forgot/Reset password pages (static)
- [ ] Email verification screens (static)
- [ ] Support modal component
- [ ] Responsive design implementation
- [ ] Form validation (client-side only)

**Deliverables:**
- Complete auth flow UI with dummy navigation
- All edge case screens (error states, loading states)
- Mobile-responsive design
- Component documentation

### Milestone 3: Mock Data Layer & State Management
**Goal:** Add mock data and basic state management without backend
**Duration:** 2-3 days

**Tasks:**
- [ ] Create TypeScript types for all data models
- [ ] Build mock data generators
- [ ] Implement client-side state management (Zustand/Context)
- [ ] Add localStorage for session persistence
- [ ] Create mock API layer with realistic delays
- [ ] Implement basic routing and navigation guards

**Deliverables:**
- Fully functional auth flow with mock data
- Persistent login states
- Type-safe data models
- Mock API with realistic responses

### Milestone 4: Core Dashboard Structure
**Goal:** Build main application shell with navigation
**Duration:** 2-3 days

**Tasks:**
- [ ] Main application layout component
- [ ] Responsive sidebar navigation
- [ ] Mobile bottom navigation + more menu
- [ ] Business selection flow (for team heads)
- [ ] Role-based navigation visibility
- [ ] Breadcrumb system
- [ ] Loading states and skeleton screens

**Deliverables:**
- Complete navigation system
- Business switching functionality
- Role-based UI hiding/showing
- Responsive layout on all screen sizes

### Milestone 5: Financial Overview Pages
**Goal:** Build financial dashboard with charts and summaries
**Duration:** 3-4 days

**Tasks:**
- [ ] Page C.1: Financial Overview with KPIs
- [ ] Date filter components
- [ ] Chart components (trend, donut)
- [ ] Page C.1a: Financial Details/Deep Dive
- [ ] Export functionality (mock)
- [ ] Responsive data tables
- [ ] Loading and error states

**Deliverables:**
- Interactive financial dashboard
- Chart visualizations with mock data
- Export features (CSV/PDF simulation)
- Responsive tables and charts

### Milestone 6: Holdings Management
**Goal:** Complete CRUD for holdings/accounts
**Duration:** 2-3 days

**Tasks:**
- [ ] Holdings list view with filters
- [ ] Create/Edit holding forms
- [ ] Type-specific form fields (Bank, Crypto, Cash)
- [ ] Bulk operations UI
- [ ] Search and filtering
- [ ] Form validation and error handling

**Deliverables:**
- Full holdings management interface
- Dynamic forms based on holding type
- Search and filter functionality
- Bulk action capabilities

### Milestone 7: Team Management & Permissions
**Goal:** Build user management with role-based permissions
**Duration:** 3-4 days

**Tasks:**
- [ ] Team member list with role management
- [ ] Roles & permissions configuration page
- [ ] Role preset selection
- [ ] Per-module permission overrides
- [ ] Bulk invite functionality
- [ ] User detail drawer with audit logs
- [ ] Permission-based UI rendering

**Deliverables:**
- Complete team management interface
- Dynamic permission system
- Audit logging UI
- Invite user workflows

### Milestone 8: Settings & Alerts System
**Goal:** Build configuration pages and alert management
**Duration:** 2-3 days

**Tasks:**
- [ ] Settings navigation and layout
- [ ] Alerts configuration forms
- [ ] Expense limit settings (daily/monthly)
- [ ] P&L threshold configuration
- [ ] Notification preferences
- [ ] Form validation for positive numbers
- [ ] Success/error feedback

**Deliverables:**
- Complete settings interface
- Alert configuration system
- Validation and feedback mechanisms

### Milestone 9: Advanced Features & Polish
**Goal:** Add remaining features and improve UX
**Duration:** 2-3 days

**Tasks:**
- [ ] Approval workflows UI
- [ ] Calendar integration (mock)
- [ ] Analytics dashboard basic version
- [ ] Search functionality across modules
- [ ] Keyboard shortcuts
- [ ] Accessibility improvements
- [ ] Performance optimization

**Deliverables:**
- Complete feature set with mock data
- Polished user experience
- Accessibility compliance
- Performance benchmarks

### Milestone 10: Backend Integration Preparation
**Goal:** Prepare for real API integration
**Duration:** 1-2 days

**Tasks:**
- [ ] API client abstraction layer
- [ ] Error handling standardization
- [ ] Loading state management
- [ ] Offline capability planning
- [ ] Security considerations documentation
- [ ] Environment configuration

**Deliverables:**
- API integration architecture
- Comprehensive error handling
- Environment setup documentation
- Security implementation plan

---

### Development Rules for Each Milestone:

1. **Complete Before Moving:** Each milestone must be 100% complete and tested before proceeding
2. **Mock Everything:** Use realistic mock data and API responses
3. **Document Components:** Every component should have clear documentation
4. **Test Edge Cases:** Handle all error states and edge cases within the milestone
5. **Responsive First:** Every UI component must work on mobile and desktop
6. **Type Safety:** All data must be properly typed in TypeScript
7. **Git Discipline:** Commit at logical breakpoints, use descriptive messages

### Current Status: Milestone 1 ✅ Complete
**Next:** Milestone 2 - Static Landing & Auth Pages

## Dependencies
[To be documented as packages are added]

## Scripts
[Package.json scripts to be documented]

## Deployment
[Deployment strategy to be defined]

## Notes
- Project created using GitHub CLI
- SSH keys configured for GitHub access
- Repository is public
- Initial setup includes Node.js .gitignore template

---
*This document should be updated as the project evolves to maintain accurate context for development decisions.*
