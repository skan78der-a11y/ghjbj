# Artisan Plomberie - Professional Plumbing Services Website

## Overview
This is a professional static website for a French plumbing service (Artisan Plomberie) based in Lyon and Sèvres. The website provides information about plumbing services, customer testimonials, and contact information.

## Project Structure
- `index.html` - Main landing page with professional plumbing theme
- `index-DagRjCYG.css` - Tailwind CSS styles
- `*.png` - Images and assets for the website
- `server.py` - Simple Python HTTP server for local development

## Technology Stack
- Static HTML/CSS website
- Tailwind CSS for styling with custom color variables
- No JavaScript dependencies (clean, accessible HTML)
- Python HTTP server for development

## Theme & Branding
- **Industry**: Professional Plumbing Services
- **Location**: Lyon & Sèvres, France
- **Color Scheme**: Navy Blue (#1e3a5f), Sky Blue (#0ea5e9), and Orange (#f97316)
- **Services**: Leak detection, drain clearing, water heater installation, plumbing repairs, faucet installation, emergency services 24/7

## Features
- Clean, professional design optimized for service businesses
- No modals or popups - direct tel: and mailto: links for better UX
- Fully responsive layout for mobile, tablet, and desktop
- Professional service cards with icons, descriptions, and bullet points
- Customer testimonials section with 5-star reviews
- Comprehensive footer with service links and contact information
- Accessible navigation with anchor links
- High-contrast, readable text on all cards

## Development
The website runs on a simple Python HTTP server configured to:
- Serve on port 5000
- Bind to 0.0.0.0 for Replit compatibility
- Disable caching for development

## Deployment
Configured for static deployment on Replit, serving files from the root directory.

## Recent Changes
- 2025-11-20: Enhanced reviews and modal functionality
  - Added horizontal scrollable reviews section with 27+ customer testimonials
  - Reviews from diverse French cities: Paris, Lyon, Marseille, Toulouse, Nice, Nantes, Strasbourg, Bordeaux, Lille, Montpellier, and more
  - All reviews rated 4 or 5 stars with varied plumbing service feedback
  - Implemented phone and quote request pop-up modals
  - All CTA buttons (phone and "Demander un devis") now trigger modals
  - Modal can be closed by clicking outside, close button, or ESC key
  - Added logo.png reference with fallback to existing logo
  - Professional testimonials section with horizontal scroll (mobile-optimized)
- 2025-11-20: Professional plumbing services redesign
  - Transformed site from renovation to plumbing services business
  - Updated branding, colors, and all content to plumbing theme
  - Changed color scheme to professional navy blue, sky blue, and orange
  - Updated all service names to plumbing-specific offerings:
    * Recherche de fuite (Leak detection)
    * Dégorgement (Drain clearing)
    * Chauffe-eau électrique (Electric water heater)
    * Réparation fuite d'eau (Water leak repair)
    * Robinetterie (Faucet installation)
    * Interventions d'urgence (Emergency services)
  - Redesigned service cards with icons, descriptions, and bullet points
  - Removed all phone modal popups for better UX
  - Added direct tel: and mailto: links throughout
  - Created professional testimonials section with 3 customer reviews
  - Improved text readability with high contrast and proper spacing
  - Updated footer to comprehensive 4-column layout
  - Added proper semantic HTML and accessibility improvements
  - Optimized for mobile responsiveness
- 2025-11-20: Initial Replit environment setup
  - Added Python HTTP server for development
  - Configured workflow to run on port 5000
  - Set up static deployment configuration
  - Added .gitignore for Python files
