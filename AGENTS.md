# AGENTS.md

This is the canonical contributor guide for the g0ld2k.com Jekyll site.

## Project Overview

This is a Jekyll-based GitHub Pages site for g0ld2k.com, serving as a portfolio/showcase for iOS apps. The site features:

- **Contadino**: A Pomodoro-style focus tracking app for macOS, iOS, iPadOS, and watchOS
- **Distance Track**: A fitness tracking app for iOS and iPadOS that integrates with Apple Health
- **Zoneroo**: A time zone coordination app for Mac, iPhone, and iPad

## Architecture

The site uses Jekyll with the Minimal theme + custom styling:

- `index.md` - Main landing page with hero section and app showcase cards
- `Contadino/` - App page with features, App Store link, privacy policy, and terms
- `DistanceTrack/` - App page with features, App Store link, and privacy policy
- `Zoneroo/` - App page with product details, privacy policy, and support. The `Zoner/` redirects preserve links from installed apps.
- `assets/css/style.scss` - Custom SCSS overriding minimal theme with modern design
- `assets/images/` - App icons, hero images, and marketing assets
- `_config.yml` - Jekyll configuration with site metadata
- `_site/` - Generated static site (auto-generated, don't edit)

## Development Commands

### Local Development
```bash
bundle install          # Install Ruby dependencies
bundle exec jekyll serve # Start local development server
```

The development server runs on `http://localhost:4000` and automatically rebuilds when files change.

### Dependency Management
```bash
bundle update           # Update all gems
bundle update github-pages  # Update just GitHub Pages gem
```

## Content Guidelines

- App pages follow consistent structure: hero image, App Store or TestFlight link, feature details, privacy policy link
- Images are stored in `assets/images/` and referenced with absolute paths
- Privacy policies and terms of use are separate markdown files in each app directory
- Contact information uses app-specific email addresses (contadino@g0ld2k.com, distance.track@g0ld2k.com)

## Deployment

The site auto-deploys to GitHub Pages when changes are pushed to the `main` branch. GitHub Actions handles the Jekyll build process using the `github-pages` gem.
