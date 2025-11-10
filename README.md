# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

[Milan: A Privacy-First Collaboration Platform for Verified Clients and Talents]

## Objective
Build a secure, trusted digital platform connecting verified clients (brands, agencies, casting directors, filmmakers) with verified talents (influencers, creators, editors, actors, dancers, singers, etc.) for real-world and digital collaborations. Features include end-to-end privacy, secure payments, and in-app communication (chat, audio, video) without exposing personal contact details.

## Problem Statement
- Existing marketplaces are brand-centric and lack creator protection.
- Personal contact details are exchanged insecurely.
- Trust issues due to lack of identity/KYC verification.
- Collaboration and payment are fragmented across channels.

## Solution Overview
Milan provides:
- Verified profile creation with KYC for clients and talents.
- Role-based discovery (clients search talents, talents search clients).
- Privacy-first, in-app E2EE communication (chat, audio, video).
- Collab creation, proposal submission, timeline tracking.
- Escrow-based payment and dispute resolution.
- Admin dashboard for moderation, analytics, and control.

## Core Features
**Common**
- Role-based signup with email and phone verification (OTPless + email OTP)
- Profile verification and badge system
- Notifications (email, push, in-app)
- In-app chat, audio/video calling

**Client**
- Post project/collab with structured details
- Search and filter verified talents
- Chat and send offers
- Review proposals, fund via escrow
- Track deliverables and timeline
- Rate and review talent

**Talent**
- Create profile with categories, portfolio, availability
- Receive invites or search for projects
- Submit proposals, schedule meetings
- Receive payments post completion
- View ratings and earnings dashboard

**Admin**
- KYC document review and user approval
- Project/collab monitoring
- Chat and media moderation
- Payment controls (release/hold escrow)
- Analytics and platform settings

## Tech Stack
- Frontend: Next.js, Tailwind CSS, React Native (mobile)
- Backend: Django, Django REST Framework, Celery, Redis
- Database: PostgreSQL
- Payments: Razorpay Smart Collect + RazorpayX
- Verification: OTPless (WhatsApp), Amazon SES (email)
