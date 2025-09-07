You are v0. Generate a **one-page personal portfolio website** using **React 18 + TypeScript + TailwindCSS** with **Vite** (or Next.js App Router if required). The site must be **single-page with section anchors** (no router pages).

⚠️ RULE: Use **only the information provided** in the CV, project screenshots, and blog links. If something is missing, display **“Not specified”**. Do not invent data.

---

## ⚙️ Tech Setup

- React 18 + TypeScript
- Vite bundler (preferred) or Next.js App Router
- TailwindCSS (darkMode: "class")
- Responsive, mobile-first design
- A11y-friendly (focus-visible, skip-to-content, semantic landmarks, color contrast)
- Dark/light mode with `prefers-color-scheme`, persist in localStorage
- Deployable to Vercel/Netlify

---

## 👤 Personal (from CV)

- **Name:** Abuidillah Adjie Muliadi
- **Role:** Frontend Engineer
- **Email:** adjiem31@gmail.com
- **Location:** Bandung, West Java, Indonesia
- **LinkedIn:** https://www.linkedin.com/in/abuidillah-adjie-muliadi-bb0816190/
- **GitHub:** https://github.com/abui-am
- **Portfolio:** https://abui-am.vercel.app
- **Summary:** “Passionate Frontend Software Engineer with 5+ years of experience creating visually appealing, high-performance web applications.”

---

## 📑 Content Structure (One Page)

### Header (sticky)

- Left: name/logo
- Center: anchors → Home, What I Can Do, Values, Skills, Projects, Blog, Contact
- Right: ThemeToggle + CTA **Follow my GitHub**

### Hero (id="home")

- **Headline:** “I design and build fast, accessible, and high-performance web applications.”
- **Subheadline:** “Abuidillah Adjie Muliadi — Frontend Engineer”
- **Mini-story bullets (CV only):**
  - Context: Worked with teams at Evermos, Dealls (YC W22), EKRUT, SVARA
  - Approach: React, TypeScript, state management, testing, UI frameworks
  - Outcome: Delivered production-ready apps and contributed to team scalability/productivity
- **Buttons:**
  - Primary: Follow my GitHub → `https://github.com/abui-am`
  - Secondary: View My Work → scroll to #projects
  - Download CV: `/Abuidillah Adjie Muliadi_CV.pdf` (CV placed in `/public/`)

### What We Can Help You With (id="what-we-can-do")

Subtitle: _“Comprehensive frontend solutions from concept to deployment”_  
Cards with emoji + description:

- ⚡ **Frontend Development** — Modern React apps with Next.js, TypeScript, and performance optimization
- 👥 **Team Leadership** — Mentoring, code reviews, best practices for scalable dev
- 🤖 **AI Integration** — Implementing AI tools/workflows to boost dev productivity and UX
- 🚀 **Performance Optimization** — SEO, caching, and performance tuning for enterprise apps

### My Values & Approach (id="values")

Card-style section with 3 cards:

- **🎯 Start with Why**  
  I don’t write code just for the sake of it — every feature, every design choice has to answer _why it matters_. For me, good programming isn’t about “just making it work,” it’s about solving the right problem in the right way.

- **⚡ Do it Fast, Recover Faster**  
  I like moving quickly and delivering impact early. But speed alone doesn’t impress me — being able to adapt and recover fast when things change is just as important. That’s why I care about clean, strict code standards: they make it easier to ship fast without breaking everything tomorrow.

- **🔧 Keep Improving**  
  I see programming as both problem-solving and a craft. Sometimes you hack things together — and that’s okay, as long as you understand the trade-offs and learn from it. Every project is another chance to sharpen my skills, make the codebase a little cleaner, and build a better experience for users.

### Making It Happen (id="skills")

- **Brief skills (badges):** React, TypeScript, Next.js, TailwindCSS, etc. (CV only)
- **Detailed skills (from CV):**
  - Languages: HTML, CSS, JavaScript, TypeScript
  - Frameworks/Libraries: React, Next.js, AstroJS, NodeJS
  - State: Jotai, Redux, Context API, Zustand, TanStack Query
  - Styling/UI: Tailwind CSS, Styled Components, Ant Design, shadcn/ui
  - Testing: Jest, Vitest
  - Tooling: Turborepo, Nx
  - AI Devtools: Cursor, ChatGPT, Figma Context MCP
  - Human languages: Indonesian (Native), English (Professional)

### Projects (id="projects")

- **Card fields (CV-only):** title, role, site, image, summary (from CV), stack (from CV skills)
- **Story panel (expandable):** context, problem, approach, constraints, trade-offs, outcome → fill with CV data if available, else “Not specified”
- **Projects (with provided screenshots & links):**
  - Everpro Shipping Dashboard — FE Engineer II @ Evermos — site: https://shipping.everpro.id/ — image: https://res.cloudinary.com/dprsau28t/image/upload/v1757234283/SCR-20250907-nuos_iktvo6.png
  - Dealls ATS — Senior FE Engineer @ Dealls (YC W22) — site: https://employer.dealls.com/sign-in?redirectUrl=%252F — image: https://res.cloudinary.com/dprsau28t/image/upload/v1757234281/SCR-20250907-nuhr_pg5fyq.png
  - Kantorku.id — Senior FE Engineer @ Dealls — site: http://kantorku.id — image: https://res.cloudinary.com/dprsau28t/image/upload/v1757234281/SCR-20250907-nuls_hl5bno.png
  - EKRUT — FE Engineer — site: http://ekrut.com — image: https://res.cloudinary.com/dprsau28t/image/upload/v1757234282/SCR-20250907-nuui_cx2n6i.png
  - SVARA — Frontend Dev / JS Dev — site: http://svara.id — image: https://res.cloudinary.com/dprsau28t/image/upload/v1757234285/SCR-20250907-nuxr_oek2kn.jpg

### Blog (id="blog")

Cards linking externally (new tab):

- Medium: “7 Kesalahan Terbesar Saya di Tahun Pertama”
- Dev.to: “Apakah Software Engineer High Demand”
- abui-am.vercel.app: “!important CSS”
- Dev.to: “Spesialis atau Generalis”
- Dev.to: “Memoization, rawan bug?”

### Contact (id="contact")

- Show email, LinkedIn, GitHub with icons
- Simple form stub (no backend)

### Footer

- Social links + copyright

---

## 📦 Files to Generate

- `src/components/*` (Header, Hero, Section, ProjectCard, BlogCard, Contact, Footer, ThemeToggle, etc.)
- `src/data/projects.ts`, `src/data/blog.ts`, `src/data/profile.ts` (CV-only; unknown fields = "Not specified")
- `App.tsx` (renders all sections)
- `main.tsx`, `index.css` (Tailwind entry)
- Tailwind & PostCSS configs, tsconfig.json, vite.config.ts, package.json
- `/public/Abuidillah Adjie Muliadi_CV.pdf` (downloadable CV file)

---

## ✅ Quality Gates

- **Strict CV-only rule** → unknown = “Not specified”
- Lighthouse: Perf ≥ 90, A11y ≥ 95, Best Practices ≥ 95
- Strict TypeScript; zero errors
- Mobile, tablet, desktop responsive
- External links: `target="_blank" rel="noopener noreferrer"`

---

✅ **Generate the complete one-page portfolio codebase now.**
