<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:171717,55:3F3F46,100:F97316&height=190&section=header&text=Omsai%20Portfolio&fontSize=42&fontColor=FFFFFF&fontAlignY=38&desc=Engineering%20%7C%20Projects%20%7C%20Creative%20Technology&descAlignY=62&descSize=15" width="100%" alt="Omsai Portfolio banner" />

<p>
  <a href="https://codewithomsai77.github.io/Omsai-Portfolio/"><img src="https://img.shields.io/badge/Live%20Portfolio-GitHub%20Pages-F97316?style=for-the-badge&logo=githubpages&logoColor=white" alt="Visit live portfolio" /></a>
  <img src="https://img.shields.io/badge/React-UI-61DAFB?style=for-the-badge&logo=react&logoColor=111827" alt="React" />
  <img src="https://img.shields.io/badge/Vite-Build%20Tool-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/GSAP-Animations-88CE02?style=for-the-badge&logo=greensock&logoColor=111827" alt="GSAP" />
</p>

**A personal portfolio showcasing my engineering interests, selected projects, skills, and work in progress.**

[Live Website](https://codewithomsai77.github.io/Omsai-Portfolio/) · [GitHub](https://github.com/CodeWithOmsai77) · [LinkedIn](https://www.linkedin.com/in/omsai-dasari-b18b55381/)

</div>

---

## ✦ About

This portfolio is my personal space on the web—a place to share what I'm learning, the projects I'm building, and the direction I'm taking as an engineer.

The design uses an editorial, creative-studio-inspired visual style, with bold typography, a restrained colour palette, and scroll-based motion.

## ✦ Highlights

- **About & introduction** — a quick overview of my interests and direction
- **Project showcase** — selected RTL-to-GDSII, Verilog, [50 RTL Design Challenges](https://github.com/CodeWithOmsai77/50-RTL-Design-Challenges), and [PCB Vision Inspector](https://github.com/CodeWithOmsai77/PCB-Vision-Inspector) work, with links to their source repositories
- **Skills** — technologies and areas I'm learning and practising
- **Motion details** — scroll-based reveal animations powered by GSAP
- **Contact links** — ways to connect through my professional profiles
- **Responsive layout** — designed to adapt to different screen sizes

The RTL challenge repository includes a [browser-based waveform viewer](https://codewithomsai77.github.io/50-RTL-Design-Challenges/waveform-viewer/). The PCB inspection frontend is [publicly accessible](https://codewithomsai77.github.io/PCB-Vision-Inspector/), but its AI inference requires a running backend.

## ✦ Built With

| Technology | Purpose |
|---|---|
| React | Component-based user interface |
| Vite | Local development and production builds |
| CSS | Layout, styling, and responsive presentation |
| GSAP | Scroll-based animations |
| GitHub Pages | Portfolio hosting and deployment |
| GitHub Actions | Automated build and deployment |
| Git & GitHub | Version control and source hosting |

## ✦ Run It Locally

### Requirements

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)

### Installation

```bash
git clone https://github.com/CodeWithOmsai77/Omsai-Portfolio.git
cd Omsai-Portfolio
npm install
npm run dev
```

Open the local address printed in your terminal.

### Create a Production Build

```bash
npm run build
```

The production-ready files are generated in the `dist/` directory.

## ✦ Deployment

The portfolio is hosted with **GitHub Pages**:

**https://codewithomsai77.github.io/Omsai-Portfolio/**

The repository uses GitHub Actions to build the Vite project and deploy the generated `dist/` directory when changes are pushed to `main`. The workflow can also be started manually from the repository's Actions tab.

The Vite base path is configured for the GitHub Pages project URL in `vite.config.js`.

## ✦ Connect

- **Portfolio:** https://codewithomsai77.github.io/Omsai-Portfolio/
- **GitHub:** https://github.com/CodeWithOmsai77
- **LinkedIn:** https://www.linkedin.com/in/omsai-dasari-b18b55381/

---

<div align="center">

*Designed to document the journey—not just the finished results.*

</div>


## ✦ Quality Checks Before Publishing

Before pushing a portfolio update, run the production build locally:

```bash
npm run build
```

Then review the site at desktop and mobile widths. Check that:

- Navigation links and project links open the intended destinations.
- Images and local assets load without broken paths.
- Text remains readable and sections do not overflow at narrow widths.
- Motion effects do not hide content or make the page difficult to navigate.
- The GitHub Pages project base path remains consistent with `vite.config.js`.
- The deployed page reflects the latest successful GitHub Actions workflow.

If a build fails, resolve the build error before treating the update as ready to deploy. A successful local build does not by itself confirm that the hosted deployment succeeded; check the Actions run and the live site separately.
