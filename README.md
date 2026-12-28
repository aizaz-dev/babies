# Photography Studio Website (Next.js)

A portfolio and booking website for a newborn, maternity and family photography studio. It shows the studio's work in rich galleries and gives each photography service its own page, so parents can find the session they want and get in touch.

**Live demo:** [babies-zeta.vercel.app](https://babies-zeta.vercel.app)

## Features

- Portfolio galleries for newborn, maternity, family, cake smash and engagement sessions
- A page for each service: newborn, maternity, 6-month and 1-year milestones, cake smash, family, beach, Christmas, Easter, pet and engagement photography
- Pricing (investment) page and FAQ
- About and contact pages
- Image sliders, carousels, masonry grids and lightbox viewing
- Responsive design tuned for large, image-heavy pages

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 14 (App Router), React |
| Styling | Sass, Tailwind CSS |
| Galleries | Swiper, React Slick, React Image Gallery, React Masonry CSS, React Modal |
| Hosting | Vercel |

## Project structure

```
src/app/
├── home/                  # landing sections
├── portfolio/             # galleries by session type
├── services/              # one route per photography service
├── newborns-portraits/
├── investment/            # pricing
├── about/
├── contact/
└── components/            # sliders, header, footer, FAQ, service sections
```

## Getting started

```bash
git clone https://github.com/aizaz-dev/babies.git
cd babies
npm install
npm run dev
```

Open http://localhost:3000.

## Author

Built by [Azaz Khan](https://github.com/aizaz-dev) at [Athena Sols](https://athenasols.com).
