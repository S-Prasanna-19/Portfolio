# Prasanna S — Developer & IoT Portfolio

Personal portfolio website built with **Next.js 15**, **React 19**, **TypeScript**, **Tailwind CSS**, **Framer Motion**, and **Lucide React**.

## Features

- Dark obsidian, charcoal, and electric-blue aesthetic with subtle glassmorphism and grid ambience
- Responsive across mobile, tablet, laptop, and desktop viewports
- Sticky glass navigation bar with active-section scroll-spy and scroll progress bar
- Hero section with automatic profile photograph detection (`public/images/profile.*`) and monogram fallback when absent
- Interactive technical skills category filter representing actual skill levels honestly
- Flagship **MotorGuard** project showcase with custom technical illustration and interactive **Key Features / System Flow / Components** tabs
- Dedicated **Certifications**, **Hackathons & Activities** (clearly distinguishing participation/nomination from awards), **Soft Skills**, **Languages**, and **Interests** sections
- Functional contact form supporting [Formspree](https://formspree.io) (`NEXT_PUBLIC_FORMSPREE_ID`) or automatic pre-filled `mailto:` draft fallback
- Custom `PS` SVG favicon, dynamic OpenGraph social preview image, `sitemap.xml`, `robots.txt`, back-to-top button, and custom 404 page

## Adding Your Real Assets

1. **Profile photograph**: Place your uploaded photo at `public/images/profile.jpg` (also supports `.jpeg`, `.png`, `.webp`).
2. **Resume PDF**: Place your exact uploaded resume PDF inside `public/resume/Prasanna_S_Resume.pdf`.
   - The app detects both files automatically on build/render and enables the real profile photo and **Download Resume** buttons.

## Configuring Real Links & Contact Form

Copy `.env.example` to `.env.local` (or set the same keys in Vercel Project Settings → Environment Variables):

```env
NEXT_PUBLIC_SITE_URL=https://your-domain.vercel.app
NEXT_PUBLIC_FORMSPREE_ID=your_formspree_id
NEXT_PUBLIC_LINKEDIN_URL=https://www.linkedin.com/in/your-profile
NEXT_PUBLIC_GITHUB_URL=https://github.com/your-username
NEXT_PUBLIC_MOTORGUARD_REPO_URL=https://github.com/your-username/motorguard
```

You can also edit `src/data/portfolio.ts` directly to update bio text, education, skills, projects, certifications, hackathons, or social links.

## Local Development

```bash
npm install
npm run dev
```

## Production Build & Checks

```bash
npm run typecheck
npm run lint
npm run build
npm start
```

## Deploying to GitHub Pages (Recommended)

This project is pre-configured with Next.js static export (`output: "export"`) and an automatic GitHub Actions workflow at `.github/workflows/deploy-pages.yml`.

1. Create a **public** repository named **`S-Prasanna-19.github.io`** on GitHub (`https://github.com/new`).
   - Your portfolio will be live at `https://s-prasanna-19.github.io/`.
   - (If you choose another repo name like `portfolio`, the workflow automatically configures `basePath` for `https://s-prasanna-19.github.io/portfolio/`.)
2. Push this project:
   ```bash
   git remote add origin https://github.com/S-Prasanna-19/S-Prasanna-19.github.io.git
   git push -u origin main
   ```
3. In the GitHub repository go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. The workflow builds `out/` and deploys automatically on every push to `main`.

## Deploying to Vercel

1. Push this repository to GitHub.
2. Import the repository at [vercel.com/new](https://vercel.com/new).
3. Add any optional environment variables from `.env.example`.
4. Click **Deploy**.
