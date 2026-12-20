# North Business

> **Project created:** 2024-11-12 (original repository creation date)

North Business is a responsive business landing-page template. It presents a modern product or agency brand through a hero section, social proof, partner logos, feature explanations, product/dashboard visuals, and conversion-focused calls to action.

## Purpose

The project is a reusable marketing-site foundation rather than a backend service. Its purpose is to communicate a business value proposition quickly, establish trust with recognizable brand imagery, explain product capabilities, and guide a visitor toward a next action.

## Visitor flow

```text
Landing page
  -> hero: understand the promise
  -> partner logos and social proof: build trust
  -> feature sections: understand capabilities
  -> product/dashboard imagery: see the experience
  -> CTA: continue to the business conversion path
```

## Page and asset structure

- `index.html`: page content and layout
- `css/index.css`: custom styles
- `css/tailwind-runtime.css`: development-oriented Tailwind output
- `css/tailwind-build.css`: production-oriented generated output
- `assets/images/home/`: hero and product imagery
- `assets/images/brand-logos/`: partner/social-proof logos
- `assets/images/people/`: testimonial or audience imagery
- `assets/logo/`: brand assets
- `tailwind.config.js`: Tailwind configuration
- `index.js`: project JavaScript entry point

## Styling workflow

The template prefixes Tailwind utility classes with `tw-` to reduce collisions with existing CSS.

Development:

```bash
npm install
npm run start:tailwind
```

Production CSS build:

```bash
npm run build:tailwind
```

Open `index.html` directly for a static preview, or use the project’s configured development server.

## Design principles

- Make the primary value proposition visible without scrolling.
- Use visual hierarchy to separate promise, proof, features, and conversion.
- Reuse assets consistently across desktop and mobile layouts.
- Keep generated CSS separate from runtime/development CSS.
- Replace placeholder brand, customer, and product content before production use.

## Deployment

A deployed preview is available at:

https://north-buisiness-oyn7mkdx8-akmalinnns-projects.vercel.app/

For production, generate the Tailwind build, serve the static files from a CDN or static host, and verify image paths and responsive breakpoints.

## Customization checklist

- Replace the placeholder business name and copy.
- Replace partner and testimonial imagery with licensed assets.
- Add real links to navigation and CTA buttons.
- Add analytics with a documented privacy policy.
- Test keyboard navigation, contrast, mobile layout, and image loading.
- Optimize large images before deployment.

## License

No license is currently declared. Add one before distributing the template.
