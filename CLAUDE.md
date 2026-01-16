# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Binh An Business Advisory Website Project**

This repository will contain the website for Binh An Business Advisory, a modern accounting and tax advisory firm based in South West Sydney. The website aims to establish credible online presence, position the firm as a strategic advisory partner, and increase discovery call bookings.

**Current Status**: Pre-development phase. Requirements documents are in `/reqs/` directory.

## Project Context

**Client**: Steven (Cao Trung) Nguyen – Managing Partner, CPA
**Domain**: binhan.com.au
**Hosting**: Hostinger (already paid)
**Email**: hello@binhan.com.au

## Key Requirements

### Core Services to Present
- Small business accounting & tax
- Strategic tax planning
- Business structuring
- Bookkeeping & payroll
- BAS & ASIC compliance

### Target Audience
Primary users are small and medium-sized business owners (age 25–50) in South West Sydney, across industries including trades, retail, hospitality, beauty & wellness, consultants, and professional services.

### Technical Requirements
- **Mobile-first design** - primary consideration for all development
- **Fast-loading** - performance is critical
- **SEO-friendly** - must rank well for local accounting/tax searches
- **Integrations**: Calendly (booking), Google Analytics, Google Reviews
- **Contact form** with clear CTA
- **Blog/articles section** - easy to manage, with categories, tags, and featured posts
- **Future bilingual capability** - architecture should support English/Vietnamese
- **Hidden pricing section** - monthly subscription pricing (not displayed initially)
- Optional: Xero client login link

### Branding Guidelines
**Brand Values**: Stability, peace of mind, long-term prosperity ("Binh An" means peace/stability)
**Colors**: Navy, teal, light green
**Logo**: Provided in `/reqs/BINHAN_BrandGuideline.pdf`
**Style**: Strategic, modern, trustworthy
**Typography**: Open to recommendations
**Tone**: Professional, clear, warm, partnership-focused

### Design Inspiration
- **BOX Advisory Services** - clean, modern structure
- **Airbnb** - warm, inviting spacing
- **Stripe** - modern, minimal, structured

### Content Architecture

**Key Pages**:
1. **Home** - Hero with "Book a Discovery Call" CTA, services overview, trust signals
2. **About Us** - Mission, vision, values, Steven's bio, why clients choose us
3. **Services** - Detailed service descriptions (accounting, tax, structuring, bookkeeping, compliance)
4. **Blog/Articles** - Tax insights, business tips, educational content for SME owners
5. **Contact** - Form, Calendly integration, office details
6. **Free Resources/Tools** (future) - Tax checklists, downloads, structure guides

**Primary CTA Throughout**: "Book a Free 15-Minute Consultation" or "Book a Discovery Call"

### Key Messaging

**Mission**: "To partner closely with clients on their business and wealth-creation journey — one business and one family at a time — providing strategic, proactive guidance that builds long-term growth, stability, and prosperity."

**Vision**: "To be the trusted advisory partner for small business owners seeking clarity, growth, and lasting wealth through strategic guidance."

**Elevator Pitch**: "Binh An Business Advisory partners with small business owners on their journey to grow, succeed, and build long-term wealth. We deliver strategic, proactive advice through modern accounting solutions and clear communication."

### Content Approach
- Written content will be supplied by client
- Developer may need to assist with stock photography sourcing
- Focus on clarity, simplicity, and strategic positioning
- Emphasize long-term partnership and family-oriented wealth creation
- Use "Steven (Cao Trung) Nguyen" and title "Managing Partner, CPA"

### Enhancements to Include
- Testimonial carousel or embedded Google Reviews
- Light animations for modern, premium feel
- Clear service presentation with visual hierarchy
- Strategic CTA placement throughout user journey
- Clean pricing layout structure (even if content hidden initially)
- Responsive imagery that reflects diversity of SME industries served

## Development Priorities

When building this website, prioritize in this order:

1. **Mobile responsiveness** - Must work flawlessly on all devices
2. **Performance** - Fast loading, optimized assets
3. **Clear CTAs** - Easy path to booking discovery calls
4. **Trust signals** - Professional design, testimonials, credentials
5. **Content management** - Easy for client to add blog posts and resources
6. **SEO foundation** - Meta tags, structured data, semantic HTML
7. **Integration readiness** - Calendly, Google Analytics, Google Reviews

## Future Considerations

- **Bilingual support** (English/Vietnamese) - ensure architecture supports this
- **Content expansion** - free resources, tools, downloadable guides
- **Subscription pricing display** - currently hidden but needs structure in place
- **Maintenance plan** - light monthly/quarterly updates, CMS security, minor content adjustments

## File References

- `/reqs/BINH AN BUSINESS ADVISORY — COMPLETE WEBSITE BRIEF.md` - Complete project requirements and content
- `/reqs/BINHAN_BrandGuideline.pdf` - Brand guidelines, logo files, and visual identity
- `/reqs/Notes.md` -  Extend notes after meeting
