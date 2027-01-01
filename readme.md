# Prozync Innovations | Company website

A Next.js corporate website for presenting Prozync Innovations, its product direction and software engineering services. This repository delivers the company's public-facing experience and structured enquiry flows; it is separate from the SmartERP application.

<img src="web/public/prozync-logo.png.png" alt="Prozync Innovations brand logo" width="160">

## Overview

- Product, service, industry, pricing, portfolio, blog and career pages.
- SmartERP product overview and demo-request flow. Other product entries are marked coming soon or planned in the content configuration.
- Interactive 3D scenes built with Three.js and React Three Fiber; reusable motion, layout and design primitives.
- Contact, demo, talent-network and newsletter forms with server-side input validation and email delivery through Resend.
- Page metadata, Open Graph configuration, structured-data helpers, responsive navigation and motion-preference hooks.

The product and service catalogue describes the company's offerings and roadmap; it is not an implementation of every listed ERP module, AI service or future product. The separate SmartERP repositories contain the business application:
[SmartERP frontend](https://github.com/PreethamGowda-B/SmartERP-FrontEnd) and [SmartERP backend](https://github.com/PreethamGowda-B/SmartERP-BackendEnd).

## Architecture

```mermaid
flowchart LR
    Visitor["Website visitor"] --> App["Next.js App Router"]
    App --> Pages["Company pages and product content"]
    Pages --> UI["Shared UI, motion and 3D scenes"]
    App --> Forms["Contact, demo, newsletter and careers"]
    Forms --> Routes["Next.js API route handlers"]
    Routes --> Validate["Zod schema validation"]
    Validate --> Mail["Resend email delivery"]
```

| Area | Technology |
| --- | --- |
| Application | Next.js 16, React 19, TypeScript |
| Design system | Tailwind CSS 4, reusable components, CSS design tokens |
| Motion | Framer Motion, GSAP, Lenis |
| 3D | Three.js, React Three Fiber, Drei, postprocessing |
| Forms | React Hook Form, Zod, Next.js route handlers |
| Email | Resend |

## Repository structure

```text
docs/
└── design-brief.md     Original design requirements and roadmap
web/
├── public/             Brand and media assets
├── src/
│   ├── app/            App Router pages and API routes
│   ├── components/     Navigation, layout, home sections, UI, 3D
│   ├── constants/      Products, services, careers, FAQs and content
│   ├── hooks/          Interaction and accessibility helpers
│   ├── lib/            Validation, metadata, schema and email helpers
│   ├── providers/      Theme, scrolling and UI feedback
│   └── styles/         CSS tokens and visual utilities
├── next.config.ts      Next.js and response headers
└── package.json        Build and lint scripts
```

The [original design brief](docs/design-brief.md) is preserved verbatim as a requirements document, not as evidence of implementation. The source and current README describe actual features.

## Local development

Use Node.js 20.9+ compatible with Next.js 16 (a supported Node 22 release is recommended), npm and network access for dependency and font fetching.

```bash
git clone https://github.com/PreethamGowda-B/ProzyncInnovations.git
cd ProzyncInnovations/web
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Configure form delivery

Create `web/.env.local` on your machine; never commit these values. The three server-side variables below are read by [web/src/lib/email.ts](web/src/lib/email.ts).

| Variable | Purpose |
| --- | --- |
| `RESEND_API_KEY` | Private Resend API credential |
| `RESEND_TO_EMAIL` | Mailbox authorized to receive test enquiries |
| `EMAIL_FROM` | Sender address accepted by Resend |

Example structure:

```dotenv
RESEND_API_KEY=your-test-key
RESEND_TO_EMAIL=your-authorized-test-mailbox
EMAIL_FROM=your-verified-sender
```

The site can render without configured email delivery; form submission requires a valid key and an authorized recipient/sender. Test with an approved mailbox and synthetic form data, not real enquiries. There is no application database or queue in this repository's current form-handling path.

## Form endpoints

Each route accepts POST JSON, validates it with a dedicated [Zod schema](web/src/lib/validations.ts), and attempts server-side email delivery.

| Endpoint | Purpose |
| --- | --- |
| `POST /api/contact` | Contact enquiry |
| `POST /api/demo` | Product demonstration request |
| `POST /api/newsletter` | Newsletter subscription enquiry |
| `POST /api/careers` | Talent-network application |

See [web/src/app/api](web/src/app/api) for request handling. Email acceptance is not a guarantee of inbox delivery; confirm the provider result and authorized destination.

## Validation

From `web/`:

```bash
npm run lint
npm run build
npm run start
```

The current package manifest contains lint and build scripts, not a dedicated automated test command. Validate keyboard navigation, reduced-motion preferences, responsive layouts and all form success/failure states using safe test data before publishing.

## Deployment

The application is designed for a Next.js-compatible hosting environment such as Vercel. Set the project root to `web/`, install from the lockfile, configure server-side Resend variables and deploy the Next.js build. Review domain/canonical metadata, mail sender verification and content accuracy before promotion.

The [public Prozync Innovations website](https://prozyncinnovations.vercel.app) returned HTTP 200 during documentation review. This company site is separate from the SmartERP application at [prozync.in](https://prozync.in). The deployed commit and external enquiry/email delivery were not verified.

## Engineering boundaries

- Response security headers and input schemas are implemented. Review anti-abuse controls on public forms, logging, output escaping, and privacy handling before exposing the enquiry endpoints broadly.
- The content constants contain product plans, pricing and marketing material. Confirm claims and launch status before publication; sample content is not customer evidence.
- The 3D scenes and motion system are visual features, not evidence of performance or accessibility compliance. Test real devices, keyboard-only use and reduced-motion behaviour.

## Author

[Preetham Gowda B](https://github.com/PreethamGowda-B)
