---
name: web-template-library
description: Generate premium, market-ready website templates for 30 business sectors. Use when creating professional demo templates for consulting firms, accounting firms, law firms, digital agencies, marketing agencies, IT services (ESN/SSII), SaaS companies, tech startups, banks, fintech, insurance, real estate, hotels, travel agencies, clinics, hospitals, pharmacies, universities, training centers, NGOs, public institutions, development projects, manufacturing, construction, architecture firms, e-commerce, media outlets, logistics, agriculture/AgriTech, and energy/water utilities. Each template is a realistic, sellable, customizable React website with public pages, optional user space, and optional admin dashboard.
---

# Web Template Library - 30 Sector Premium Collection

Build production-ready, sector-specific website templates that match international digital agency standards.

## Philosophy

Templates are **sellable demo products**, not complete business platforms. The goal is to create the most convincing, inspiring, and customizable template possible for each sector.

### What We Want
- Realistic, credible demo websites
- Professional, modern, elegant design
- Easy to understand, customize, and sell
- Covers 70-80% of typical market needs
- Most requested features and content
- Effective conversion elements

### What We Avoid
- Overly complex platforms
- Rarely used features
- Cluttered interfaces
- Complicated user journeys
- Ultra-specific business logic
- Giant dashboards or bloated backends

## Deliverable Structure Per Sector

Each sector template includes:

1. **Sector Analysis** - Market understanding and user needs
2. **Template Objectives** - What the template must achieve
3. **Recommended Pages** - Public-facing page tree
4. **Priority Features** - Must-have functionality
5. **Optional Features** - Nice-to-have additions
6. **User Profiles** - Relevant user types for the sector
7. **User Space** - Client/customer portal (if valuable)
8. **Admin Space** - Content management backend (if relevant)
9. **Reusable Components** - Shared UI components
10. **UX/UI Inspirations** - Design references
11. **Template Structure** - Complete architecture reference

## Workflow

### Phase 1: Research & Planning
1. Load the sector reference file from `references/sector-XX.md`
2. Understand the business context and user personas
3. Identify the most common visitor needs and business goals
4. Define page structure and user flows

### Phase 2: Design System
5. Create sector-appropriate color palette and typography
6. Define spacing, layout grid, and responsive breakpoints
7. Design reusable component library

### Phase 3: Content & Assets
8. Generate realistic demo content (text, data, images)
9. Create visual assets (property photos, product images, team portraits)
10. Ensure all content feels authentic and sector-specific

### Phase 4: Development
11. Build responsive React template with Next.js + Tailwind CSS
12. Implement all pages with smooth animations
13. Add user space and admin space if applicable

### Phase 5: Polish & Deploy
14. Optimize SEO metadata and schema markup
15. Ensure accessibility (WCAG AA)
16. Deploy and validate

## Universal Design Principles

### Visual Language
- **Light templates**: White (#FFFFFF) bg, #0A0A0A text, #F5F5F5 surfaces
- **Dark templates**: #0A0A0A bg, #FFFFFF text, #1A1A1A surfaces
- **Accent**: Sector-specific single accent color
- **Typography**: Geist Sans (headings, weights 400-700), Geist Mono (labels/data)
- **Spacing**: Generous whitespace, 80-120px section padding
- **Cards**: Consistent border-radius (12-16px), subtle shadows

### Animation Patterns
- Page entrance: fade-up 0.6s ease-out, 20px translateY
- Scroll reveals: IntersectionObserver at 0.1 threshold
- Hover states: 0.3s transition on all interactive elements
- Loading: Skeleton screens for dynamic content

### Responsive Breakpoints
- Desktop: 1280px+ (full layout)
- Tablet: 768px-1279px (reduced columns and padding)
- Mobile: <768px (single column, hamburger nav, stacked cards)

### SEO & Conversion
- Semantic HTML5, unique meta titles/descriptions per page
- Open Graph tags, Schema.org markup
- Primary CTA above the fold on every page
- Sticky header with CTA on scroll
- Social proof (testimonials, counters, client logos)
- Form optimization (max 4 fields, clear labels)

## 30 Sector References

All sector files are in `references/` directory:

**Professional Services (1-5)**
- `references/sector-01-conseil-strategie.md` - Consulting & Strategy Firm
- `references/sector-02-comptabilite-fiscal.md` - Accounting & Tax Firm
- `references/sector-03-avocats.md` - Law Firm
- `references/sector-04-agence-web.md` - Digital Agency
- `references/sector-05-agence-marketing.md` - Marketing & Communications Agency

**Technology (6-8)**
- `references/sector-06-esn-ssii.md` - IT Services (ESN/SSII)
- `references/sector-07-saas.md` - SaaS / Cloud Software
- `references/sector-08-startup-tech.md` - Tech Startup

**Financial Services (9-11)**
- `references/sector-09-banque.md` - Banking & Financial Services
- `references/sector-10-fintech.md` - Microfinance & Fintech
- `references/sector-11-assurance.md` - Insurance

**Real Estate & Tourism (12-14)**
- `references/sector-12-immobilier.md` - Real Estate & Property Development
- `references/sector-13-hotel.md` - Hotel & Tourist Complex
- `references/sector-14-voyage-tourisme.md` - Travel Agency & Tourism

**Healthcare (15-17)**
- `references/sector-15-clinique.md` - Clinic & Medical Center
- `references/sector-16-hopital.md` - Hospital & Hospital Group
- `references/sector-17-pharmacie.md` - Pharmacy & Parapharmacy

**Education (18-19)**
- `references/sector-18-universite.md` - University & Grande Ecole
- `references/sector-19-formation.md` - Professional Training Center

**Institutions & NGOs (20-22)**
- `references/sector-20-ong.md` - NGO & International Organization
- `references/sector-21-institution-publique.md` - Public Institution & Government
- `references/sector-22-projet-developpement.md` - Development Project & International Program

**Industry & Construction (23-25)**
- `references/sector-23-industrie.md` - Industry & Manufacturing
- `references/sector-24-btp.md` - Construction & BTP
- `references/sector-25-architecture.md` - Architecture Firm & Engineering Office

**Commerce & Media (26-27)**
- `references/sector-26-ecommerce.md` - Multi-product E-commerce
- `references/sector-27-media.md` - Media, Press & Digital Newspaper

**Infrastructure & Utilities (28-30)**
- `references/sector-28-logistique.md` - Logistics, Transport & Transit
- `references/sector-29-agriculture.md` - Agriculture, AgriTech & Cooperatives
- `references/sector-30-energie.md` - Energy, Water & Public Services

## Common Page Patterns

### Public Pages (Required)
- **Homepage** - Hero + value proposition + featured content + trust signals + CTA
- **About** - Story/mission + team + values + achievements
- **Services/Products** - Offerings with detailed descriptions
- **Portfolio/References** - Case studies, client work, or product showcase
- **Resources/News** - Blog, guides, downloads
- **FAQ** - Common questions organized by topic
- **Contact** - Form + map + info

### Optional User Space
- Dashboard (simplified)
- History/orders
- Documents/downloads
- Appointments/bookings
- Favorites/saved items
- Support/messaging

### Optional Admin Space
- Content management overview
- User management
- Key data administration
- Simple, modern, credible

## Component Library

### Navigation
- Logo left, links center/right, CTA button far right
- Dropdown menus for nested sections
- Mobile: hamburger with slide-in panel
- Sticky on scroll with backdrop blur

### Cards
- Service cards: icon, title, description, link
- Team cards: photo, name, role, social links
- Testimonial cards: quote, avatar, name, role, company
- Stat cards: number, label, icon
- Pricing cards: tier, price, features, CTA

### Forms
- Floating labels or clear top labels
- Inline validation with color feedback
- Submit button with loading state
- Success/error message states
- Max 4 fields for lead capture forms

### Footers
- 4-column layout: brand + navigation + services + contact
- Newsletter signup
- Social media icons
- Copyright + legal links
