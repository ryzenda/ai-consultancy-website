# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an AI consultancy website project designed to help small to medium-sized businesses integrate AI into their operations. The project is currently in the planning phase with a comprehensive website plan documented in `website_plan.md`.

## Planned Architecture

Based on the website plan, this will be a Next.js application with the following structure:

### Technology Stack
- **Framework**: Next.js (for SSR and SEO optimization)
- **Styling**: Tailwind CSS with custom theme
- **Animations**: Framer Motion for subtle interactions
- **Deployment**: Vercel
- **Forms**: Formspree or similar for contact forms
- **Analytics**: Google Analytics

### Planned Site Structure
- Home Page with hero section and audit form
- Services Page with detailed breakdowns
- About Page with company background
- Blog for educational content
- Contact Page with inquiry forms
- Additional pages: Pricing, FAQ, Privacy Policy

### Design System
- **Primary Color**: #0A2540 (Deep Cosmic Blue)
- **Accent Color**: #7C3AED (Vivid Amethyst) 
- **Secondary Color**: #06B6D4 (Electric Turquoise)
- **Neutral Color**: #F1F5F9 (Soft Cloud Gray)
- **Success Color**: #22C55E (Fresh Green)
- **Typography**: Orbitron/Exo for headings, Inter for body text

## Development Commands

Since this is a planning phase project, no build commands exist yet. When the Next.js project is initialized, common commands will be:

```bash
# Initialize project (as planned)
npx create-next-app@latest ai-consultancy-site

# Development server
npm run dev

# Build for production  
npm run build

# Start production server
npm start

# Linting
npm run lint
```

## Key Implementation Notes

- Focus on custom, non-generic design to stand out from AI competitors
- Implement accessibility features (WCAG compliant)
- Ensure mobile responsiveness
- The audit form on home page should simulate submission with success message
- Avoid generic AI imagery - use custom illustrations and asymmetric layouts
- Target Lighthouse performance score >90

## Content Strategy

- Professional, approachable, innovative tone
- Emphasize custom solutions over generic AI tools
- Target SMB-focused AI integration keywords
- Include strong CTAs on every page