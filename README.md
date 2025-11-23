# Xtreach AI Website

A modern, clean website for Xtreach AI built with Next.js, TypeScript, and Tailwind CSS. The design is inspired by modern design agency websites with a focus on clean aesthetics, thoughtful typography, and excellent user experience.

## Features

- **Homepage**: Hero section, services preview, team showcase, testimonials, pricing, FAQ, and awards
- **Services Page**: Detailed service grid, case studies, pricing teaser, and FAQ
- **Contact Page**: Contact form with validation, contact information, and lead magnets
- **Work Page**: Portfolio showcase
- **Pricing Page**: Pricing plans

## Tech Stack

- **Next.js 16** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS 4** - Utility-first CSS framework
- **Google Fonts** - Inter (sans-serif) and Playfair Display (serif/italic)

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build

```bash
npm run build
```

### Production

```bash
npm start
```

## Project Structure

```
├── app/
│   ├── contact/          # Contact page
│   ├── pricing/          # Pricing page
│   ├── services/         # Services page
│   ├── work/             # Work/Portfolio page
│   ├── globals.css       # Global styles
│   ├── layout.tsx        # Root layout
│   └── page.tsx          # Homepage
├── components/
│   ├── Button.tsx        # Reusable button component
│   ├── FAQ.tsx           # FAQ accordion component
│   ├── Footer.tsx        # Footer component
│   └── Header.tsx        # Header/Navigation component
└── public/               # Static assets
```

## Design Features

- Clean, modern design with ample white space
- Soft pastel gradient backgrounds
- Rounded pill-shaped CTA buttons
- Responsive design (mobile-first approach)
- Accessible form validation
- Smooth animations and transitions

## Pages

1. **Homepage** (`/`) - Main landing page with all key sections
2. **Services** (`/services`) - Detailed service offerings
3. **Contact** (`/contact`) - Contact form and information
4. **Work** (`/work`) - Portfolio and case studies
5. **Pricing** (`/pricing`) - Pricing plans

## Customization

- Update colors in `app/globals.css` and component files
- Modify content in respective page files
- Add/remove services in `app/services/page.tsx`
- Update contact information in `app/contact/page.tsx` and `components/Footer.tsx`

## License

This project is private and proprietary.
