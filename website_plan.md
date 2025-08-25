# AI Consultancy Website Plan

## Overview
This document outlines a complete plan for building a professional, non-generic website for an AI consultancy focused on helping small to medium-sized businesses (SMBs) integrate AI into their operations. Services include assistance with video and image prompts, building low- to mid-level applications (marketed as junior-level software development without referencing "Vibe coding" explicitly), and other AI integration services.

The goal is to create a world-class site that stands out from competitors using AI-generated designs by emphasizing unique, human-centered innovation, custom visuals, and a futuristic yet approachable aesthetic.

## Website Structure
The website will be structured to guide visitors from awareness to conversion, with clear navigation and engaging content.

- **Home Page**: Hero section with a compelling headline (e.g., "Unlock AI-Powered Growth for Your Business"), services teaser, client testimonials, and a call-to-action (CTA) form for a free AI business audit. The form includes fields for: First Name, Last Name, Company Name, What the Company Does, Email Address, Phone Number. Submit button: "AUDIT MY BUSINESS" (all caps, styled as a shiny green button).
- **Services Page**: Detailed breakdowns of offerings:
  - AI Prompt Engineering (video and image prompts).
  - Custom App Development (low- to mid-level apps for business automation).
  - Full AI Integration Consulting.
  - Subpages or sections for each service with case studies.
- **About Page**: Company background, mission, team bios, and unique value proposition (e.g., "We go beyond generic AI tools to tailor solutions that fit your business like a glove").
- **Blog**: Educational content on AI trends, tips for SMBs, and success stories to build authority.
- **Contact Page**: Form for inquiries, contact details, and an interactive map.
- **Additional Pages**: Pricing (if applicable), FAQ, Privacy Policy.

Navigation: Simple top bar with logo, menu items, and CTA button. Footer with links, socials, and copyright.

## Technologies and Tools
To ensure the site is modern, performant, and easy to maintain:

- **Framework**: Next.js (for server-side rendering, SEO optimization, and fast loading).
- **Styling**: Tailwind CSS for rapid development, customized with unique themes to avoid generic looks.
- **Content Management**: Integrate a headless CMS like Contentful or Sanity for easy updates to blog and services (optional but recommended for scalability).
- **Animations and Interactivity**: Framer Motion for subtle, non-intrusive animations (e.g., hover effects on service cards).
- **Deployment**: Vercel for seamless hosting and CI/CD.
- **Other**: Google Analytics for tracking, Formspree or similar for contact forms, and custom AI demo widgets if feasible (e.g., a simple prompt generator tool).

Focus on accessibility (WCAG compliant) and mobile-responsiveness.

## Design Principles and Color Palette
To make the site world-class and non-generic, we'll avoid cookie-cutter templates by incorporating custom illustrations, asymmetric layouts, and AI-inspired visuals (e.g., neural network patterns as subtle backgrounds).

- **Design Theme**: Futuristic innovation meets practical business solutions – think sleek, high-tech elements softened with warm accents to appeal to SMB owners.
- **Typography**: 
  - Headings: A bold, modern display font like "Orbitron" or "Exo" for a tech feel.
  - Body: Clean sans-serif like "Inter" for readability.
- **Unique Elements**:
  - Custom icons and illustrations (e.g., abstract AI flows instead of stock robot images).
  - Gradient backgrounds and particle effects for dynamism.
  - Asymmetric grids for service sections to break monotony.
  - Form Styling: For the audit form, use a clean layout with labeled inputs; submit button in success green (#22C55E) with shine effect (e.g., subtle gradient or hover animation).
- **Color Palette** (Inspired by digital innovation: deep blues for trust, vibrant accents for energy, neutrals for clarity):
  - Primary: #0A2540 (Deep Cosmic Blue) – Used for headers, backgrounds.
  - Accent: #7C3AED (Vivid Amethyst) – For CTAs, highlights.
  - Secondary: #06B6D4 (Electric Turquoise) – For links, icons.
  - Neutral: #F1F5F9 (Soft Cloud Gray) – For backgrounds.
  - Success/Error: #22C55E (Fresh Green) and #EF4444 (Alert Red).
  - Gradients: Linear from #0A2540 to #1E3A8A (Night Sky) for hero sections.

This palette is non-generic by blending cool tech tones with unexpected vibrant pops, ensuring it doesn't look like standard AI sites (which often use neon greens or plain blues).

## Build Plan
A step-by-step guide to building the website efficiently.

1. **Setup (1-2 days)**:
   - Initialize Next.js project: `npx create-next-app@latest ai-consultancy-site`.
   - Install dependencies: Tailwind CSS, Framer Motion, etc.
   - Set up repository on GitHub for version control.

2. **Design Phase (3-5 days)**:
   - Create wireframes in Figma: Sketch layouts for each page, focusing on non-generic asymmetry.
   - Develop style guide: Define colors, fonts, and components (e.g., custom buttons, cards).
   - Source or create custom assets (illustrations, icons).

3. **Implementation (5-7 days)**:
   - Build core components (header, footer, cards).
   - Develop pages: Start with Home, then Services, etc.
   - Add interactivity and animations.
   - Integrate forms and analytics. For the audit form on the home page, create a mockup version that simulates submission (e.g., shows a success message) without backend functionality.

4. **Content Creation (Parallel to Implementation)**:
   - Write copy: Focus on benefits, differentiation (e.g., "Custom AI solutions that evolve with your business, not off-the-shelf generics").
   - Add images/videos: Use high-quality, original content.

5. **Testing and Optimization (2-3 days)**:
   - Test responsiveness, accessibility, and performance (aim for Lighthouse score >90).
   - SEO: Add meta tags, sitemap.
   - Cross-browser testing.

6. **Deployment and Launch (1 day)**:
   - Deploy to Vercel.
   - Set up domain and SSL.
   - Monitor post-launch with analytics.

Total Timeline: 2-3 weeks assuming solo development.

## Content Strategy
- **Tone**: Professional, approachable, innovative – Use "we" language to build connection.
- **Differentiation**: Highlight hands-on expertise, custom solutions, and results-driven approach to stand out from AI competitors.
- **SEO**: Target keywords like "AI integration for small businesses," "custom AI app development."
- **Calls to Action**: Strong CTAs on every page, e.g., "Schedule a Free AI Audit."

This plan ensures a unique, effective website that positions the consultancy as a leader in AI for SMBs.
