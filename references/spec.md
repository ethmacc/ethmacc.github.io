# Portfolio Website Specification

## 1. Problem Statement

**What problem are we solving?**
The user needs a production-ready portfolio website that showcases their computational design projects, IoT/Edge AI work, and academic achievements to tech recruiters and the general public. The site should communicate creativity, technical expertise, and problem-solving abilities through a modern, technically-focused design.

**Current State:**
- User has 7 pinned repositories on GitHub containing diverse projects (IoT sensors, edge AI, visualization apps, group prototyping)
- Projects span multiple technologies: Arduino/ESP8266, Python, C++, web technologies
- No centralized portfolio exists to showcase work effectively
- Projects need to be discovered and understood by potential employers

**Desired State:**
- A professional, production-ready portfolio website hosted on GitHub Pages
- Modern, light technical theme with ambient animations
- Responsive design that works across devices
- Self-maintainable structure with clear content organization
- Embedded YouTube demos from project READMEs
- Clear presentation of skills, projects, and contact information

---

## 2. Project Requirements

### 2.1 Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-001 | Homepage displaying all 7 projects with thumbnails and descriptions | High |
| FR-002 | About page with professional bio and skills overview | High |
| FR-003 | Resume/CV page with detailed project breakdown and technical skills | High |
 | FR-004 | Contact page with social media links and email placeholder | High |
| FR-005 | Embedded YouTube videos from project READMEs on project pages | High |
| FR-006 | Responsive navigation that adapts to mobile, tablet, and desktop | High |
| FR-007 | Hover animations on project cards and interactive elements | Medium |
| FR-008 | Clean, modern, light technical theme | High |
| FR-009 | GitHub Pages deployment and hosting | High |
| FR-010 | Self-maintainable content structure | High |

### 2.2 Non-Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| NFR-001 | Site loads within 3 seconds on average connection | High |
| NFR-002 | Mobile-first responsive design | High |
| NFR-003 | Accessible color contrast (WCAG 2.1 AA minimum) | Medium |
| NFR-004 | Cross-browser compatibility (Chrome, Firefox, Safari, Edge) | High |
| NFR-005 | Clean, semantic HTML5 structure | High |
| NFR-006 | CSS organized and documented for easy maintenance | High |

---

## 3. User Stories

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| US-001 | As a recruiter, I want to see a clear overview of all projects so I can quickly assess my candidate's skills | - All 7 projects visible on homepage<br>- Each project has title, brief description, tech stack, and demo link<br>- Clear navigation between pages |
| US-002 | As a visitor, I want to learn about the creator's background and expertise | - About page includes professional bio<br>- Skills section shows technical competencies<br>- Academic background mentioned |
| US-003 | As a recruiter, I want detailed project information to understand the scope and impact | - Each project has full description<br>- Technical approach and challenges explained<br>- YouTube demo embedded from README<br>- Tech stack clearly listed |
| US-004 | As a potential employer, I want to get in touch easily | - Contact page with email placeholder<br>- Social media links (GitHub, LinkedIn, etc.)<br>- Clear call-to-action |
| US-005 | As a mobile user, I want the site to work seamlessly on my phone | - Navigation adapts to mobile view<br>- Content readable on small screens<br>- Touch-friendly interactive elements |
| US-006 | As a visitor, I want the site to feel modern and professional | - Clean, light technical theme<br>- Ambient hover animations<br>- High-quality typography and spacing |

---

## 4. Architecture Specification

### 4.1 Technology Stack Recommendation

**Recommended Stack for Windows Machine:**

| Component | Technology | Reason |
|-----------|------------|--------|
| **Framework** | Hugo (static site generator) | - Fast builds<br>- Excellent GitHub Pages integration<br>- Windows-friendly<br>- Great for portfolios<br>- No build step required for deployment |
| **Theme** | Custom theme based on AtmosLab aesthetic | - Light, technical theme<br>- Modern design<br>- Responsive layout<br>- Clean typography |
| **CSS** | Sass/SCSS with PostCSS | - Maintainable stylesheets<br>- Mixins for responsive design<br>- Animation utilities<br>- Minification for production |
| **JavaScript** | Vanilla JS or minimal Alpine.js | - Lightweight<br>- No framework overhead<br>- Simple interactive elements<br>- Hover animations |
| **Hosting** | GitHub Pages | - Free<br>- Automatic HTTPS<br>- Integrated with repo<br>- No server management |

**Alternative (Simpler):** Pure HTML/CSS/JS with no build tools
- Easier to maintain for beginners
- Still works great with GitHub Pages
- More control over every aspect

### 4.2 Site Structure

```
portfolio/
├── content/
│   ├── about.md
│   ├── resume.md
│   ├── contact.md
│   ├── projects/
│   │   ├── safebike.md
│   │   ├── hotstone.md
│   │   ├── sunchaser.md
│   │   ├── london-blooms.md
│   │   ├── smart-scribble.md
│   │   └── smart-clay-timer.md
│   └── projects.yaml (metadata)
├── layouts/
│   ├── _default/
│   │   └── base.html
│   ├── index.html
│   ├── about.html
│   ├── resume.html
│   ├── contact.html
│   └── project.html
├── static/
│   ├── css/
│   │   ├── main.scss
│   │   ├── animations.scss
│   │   └── responsive.scss
│   ├── js/
│   │   └── main.js
│   ├── images/
│   │   ├── logo.svg
│   │   ├── project-thumbnails/
│   │   └── favicon.ico
│   └── fonts/
├── data/
│   ├── skills.yaml
│   ├── social.yaml
│   └── projects.yaml
├── hugo.toml (configuration)
├── config.toml
└── README.md
```

### 4.3 Component Architecture

```
┌─────────────────────────────────────────┐
│              Navigation Bar              │
│  [Logo] [Projects] [About] [Resume] [Contact] │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│              Hero Section                │
│  "Ethan Low - Computational Designer"    │
│  "IoT & Edge AI Specialist"              │
│  [View Projects] [Download CV]           │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│        Projects Grid (Homepage)          │
│  ┌─────────────┐ ┌─────────────┐        │
│  │ Project 1   │ │ Project 2   │        │
│  │ [Hover]     │ │ [Hover]     │        │
│  └─────────────┘ └─────────────┘        │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│            About Section                 │
│  Bio + Skills Overview                  │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│            Resume/CV Section             │
│  Detailed Project Breakdown             │
│  Technical Skills                       │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│            Contact Section               │
│  [Email] [GitHub] [LinkedIn]            │
└─────────────────────────────────────────┘
```

---

## 5. Technical Specifications

### 5.1 Design System

**Color Palette (Light Technical Theme):**

```css
:root {
  --color-primary: #2563eb;       /* Modern blue */
  --color-secondary: #0f172a;     /* Dark slate */
  --color-accent: #06b6d4;        /* Cyan */
  --color-bg-primary: #ffffff;    /* Pure white */
  --color-bg-secondary: #f8fafc;  /* Very light gray */
  --color-text-primary: #1e293b;  /* Dark gray */
  --color-text-secondary: #64748b;/* Medium gray */
  --color-border: #e2e8f0;        /* Light border */
}
```

**Typography:**

```css
:root {
  --font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', 'Consolas', monospace;
  
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 1.875rem;
  --text-4xl: 2.25rem;
  
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
}
```

**Spacing System (4px base):**

```css
:root {
  --space-1: 0.25rem;   /* 4px */
  --space-2: 0.5rem;    /* 8px */
  --space-3: 0.75rem;   /* 12px */
  --space-4: 1rem;      /* 16px */
  --space-5: 1.25rem;   /* 20px */
  --space-6: 1.5rem;    /* 24px */
  --space-8: 2rem;      /* 32px */
  --space-10: 2.5rem;   /* 40px */
  --space-12: 3rem;     /* 48px */
  --space-16: 4rem;     /* 64px */
  --space-20: 5rem;     /* 80px */
  --space-24: 6rem;     /* 96px */
}
```

### 5.2 Animation Specifications

**Hover Animations (Ambient/Quiet):**

```css
/* Project Card Hover */
.project-card {
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1),
              box-shadow 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
.project-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px -8px rgba(0, 0, 0, 0.15);
}

/* Navigation Links */
.nav-link {
  position: relative;
}
.nav-link::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--color-primary);
  transition: width 0.3s ease;
}
.nav-link:hover::after {
  width: 100%;
}

/* Button Hover */
.btn {
  transition: all 0.3s ease;
}
.btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(37, 99, 235, 0.2);
}
```

### 5.3 Responsive Breakpoints

```css
/* Mobile First Approach */
/* Default: 375px (mobile) */

/* Tablet */
@media (min-width: 640px) {
  /* 640px - 768px */
}

/* Desktop */
@media (min-width: 768px) {
  /* 768px - 1024px */
}

/* Large Desktop */
@media (min-width: 1024px) {
  /* 1024px - 1280px */
}

/* Extra Large */
@media (min-width: 1280px) {
  /* 1280px+ */
}
```

### 5.4 Project Card Schema

Each project page should include:

```yaml
# projects.yaml
- id: safebike
  title: SafeBike
  description: "Bicycle theft in London visualized over time"
  shortDescription: "A CASA0017 assessment visualizing bicycle theft patterns in London"
  techStack: ["Python", "Streamlit", "Mapbox", "Pandas"]
  repoUrl: "https://github.com/ethmacc/casa0017-web-assessment-SafeBike"
  demoUrl: "https://www.youtube.com/embed/[VIDEO_ID]"
  thumbnail: "/images/projects/safebike-thumb.jpg"
  featured: true
  tags: ["Data Visualization", "Geospatial", "Web App"]
  
- id: hotstone
  title: HotStone
  description: "CASA0021 Group Prototyping Pitch"
  shortDescription: "HotStone - a group prototype project"
  techStack: ["C++", "Game Development", "Unity"]
  repoUrl: "https://github.com/ethmacc/casa0021_groupprototypingpitch"
  demoUrl: "https://www.youtube.com/embed/[VIDEO_ID]"
  thumbnail: "/images/projects/hotstone-thumb.jpg"
  featured: true
  tags: ["Game Dev", "C++", "Group Project"]
  
- id: sunchaser
  title: Sunchaser
  description: "An app that helps you find sunny parks"
  shortDescription: "Cross-platform app for finding the best sunny parks"
  techStack: ["Android", "iOS", "Web", "Firebase"]
  repoUrl: "https://github.com/ethmacc/casa0015-sunchaser"
  demoUrl: "https://www.youtube.com/embed/[VIDEO_ID]"
  thumbnail: "/images/projects/sunchaser-thumb.jpg"
  featured: true
  tags: ["Mobile App", "Cross-Platform", "Firebase"]
  
- id: london-blooms
  title: London Blooms
  description: "Predicting cherry blossoms in London"
  shortDescription: "Local web app estimating cherry blossom viewing windows"
  techStack: ["HTML", "CSS", "JavaScript", "Node.js"]
  repoUrl: "https://github.com/ethmacc/london_blooms"
  demoUrl: "https://www.youtube.com/embed/[VIDEO_ID]"
  thumbnail: "/images/projects/london-blooms-thumb.jpg"
  featured: false
  tags: ["Web App", "Machine Learning", "Local App"]
  
- id: smart-scribble
  title: SmartScribble AI Pen Prototype
  description: "AI-powered digital pen with edge AI"
  shortDescription: "CASA0018 individual project with neural networks"
  techStack: ["C++", "Deep Learning", "Edge AI", "Neural Networks"]
  repoUrl: "https://github.com/ethmacc/CASA0018_SmartScribble_AI_pen_prototype"
  demoUrl: "https://www.youtube.com/embed/[VIDEO_ID]"
  thumbnail: "/images/projects/smart-scribble-thumb.jpg"
  featured: true
  tags: ["Edge AI", "Deep Learning", "IoT", "C++"]
  
- id: smart-clay-timer
  title: PotteryProgress (Smart Clay Timer)
  description: "Non-invasive temperature sensing for pottery"
  shortDescription: "Smart sensor measuring clay drying progress with thermal camera"
  techStack: ["Arduino", "ESP8266", "Infrared Sensors", "IoT"]
  repoUrl: "https://github.com/ethmacc/CASA0016_smart_clay_timer"
  demoUrl: "https://www.youtube.com/embed/[VIDEO_ID]"
  thumbnail: "/images/projects/smart-clay-timer-thumb.jpg"
  featured: true
  tags: ["IoT", "Embedded Systems", "Thermal Imaging"]
```

### 5.5 Content Requirements

**Homepage (index.md):**
- Hero section with name, title, and tagline
- Featured projects (4-6 cards)
- "View All Projects" link
- Brief about section
- Social links

**About Page:**
- Professional bio (200-300 words)
- Skills overview (categorized)
- Academic background
- Personal statement

**Resume/CV Page:**
- Full project descriptions
- Technical skills breakdown
- Education and certifications
- Experience timeline
- Downloadable CV (PDF)

**Contact Page:**
- Email placeholder
- Social media links
- GitHub profile link
- Optional: Contact form placeholder

**Project Pages:**
- Project title and description
- Short description (1-2 sentences)
- Full description (200-300 words)
- Tech stack badges
- YouTube video embed
- Repository link
- Tags/categories
- Key challenges and solutions

---

## 6. Acceptance Criteria

### 6.1 Functional Acceptance Criteria

| ID | Criteria | Pass/Fail |
|----|----------|-----------|
| AC-001 | All 7 project pages are accessible and functional | |
| AC-002 | YouTube videos embed correctly on project pages | |
| AC-003 | Navigation works across all pages | |
| AC-004 | About, Resume, and Contact pages are complete | |
| AC-005 | Hover animations function smoothly on all interactive elements | |
| AC-006 | Site is responsive on mobile, tablet, and desktop | |
| AC-007 | Site deploys successfully to GitHub Pages | |
| AC-008 | All links (social, repo, video) are functional | |

### 6.2 Technical Acceptance Criteria

| ID | Criteria | Pass/Fail |
|----|----------|-----------|
| AC-009 | HTML5 semantic structure | |
| AC-010 | CSS is well-organized and documented | |
| AC-011 | No console errors in browser DevTools | |
| AC-012 | Page load time under 3 seconds | |
| AC-013 | Cross-browser compatible (Chrome, Firefox, Safari, Edge) | |
| AC-014 | GitHub Pages deployment is automatic on push | |

### 6.3 Design Acceptance Criteria

| ID | Criteria | Pass/Fail |
|----|----------|-----------|
| AC-015 | Modern, light technical theme matches AtmosLab aesthetic | |
| AC-016 | Typography is clean and professional | |
| AC-017 | Color palette is consistent throughout | |
| AC-018 | Ambient animations enhance UX without being distracting | |
| AC-019 | Whitespace and spacing are well-balanced | |
| AC-020 | Images and thumbnails are optimized for web | |

---

## 7. Edge Cases and Constraints

### 7.1 Edge Cases

| ID | Edge Case | Handling |
|----|-----------|----------|
| EC-001 | No YouTube video exists for a project | Show placeholder message with link to GitHub repo |
| EC-002 | YouTube embed fails to load | Show error message with manual video link |
| EC-003 | Thumbnail image not available | Use placeholder graphic with project title |
| EC-004 | Social media links change | Update from data/social.yaml file |
| EC-005 | User adds new project | Create new content file and update projects.yaml |
| EC-006 | Long project descriptions | Implement truncate with "Read More" on mobile |
| EC-007 | Very long page titles | CSS truncation with ellipsis |

### 7.2 Constraints

| ID | Constraint | Reason |
|----|------------|--------|
| CC-001 | No external analytics | User requested no analytics for now |
| CC-002 | No live demos | Static portfolio only |
| CC-003 | No backend/database | Pure static site for simplicity |
| CC-004 | No complex JavaScript | Keep it lightweight and fast |
| CC-005 | No framework dependencies | Minimize build complexity |
| CC-006 | Windows-only development environment | User specified Windows machine |

---

## 8. Implementation Plan

### Phase 1: Setup (1-2 hours)
1. Initialize Hugo project structure
2. Set up development environment
3. Create base theme files
4. Configure GitHub Pages

### Phase 2: Core Pages (3-4 hours)
1. Create layouts for all page types
2. Build homepage with project grid
3. Create About page
4. Create Resume/CV page
5. Create Contact page

### Phase 3: Project Pages (3-4 hours)
1. Create project page template
2. Populate project data in YAML
3. Add YouTube video embeds
4. Add thumbnail images
5. Add hover animations

### Phase 4: Styling & Polish (2-3 hours)
1. Implement color palette
2. Add responsive design
3. Create ambient animations
4. Optimize images
5. Test across browsers

### Phase 5: Testing & Deployment (1-2 hours)
1. Test all functionality
2. Fix any bugs
3. Deploy to GitHub Pages
4. Verify deployment

### Total Estimated Time: 10-15 hours

---

## 9. Resources

### 9.1 Project Repositories
- **SafeBike**: https://github.com/ethmacc/casa0017-web-assessment-SafeBike
- **HotStone**: https://github.com/ethmacc/casa0021_groupprototypingpitch
- **Sunchaser**: https://github.com/ethmacc/casa0015-sunchaser
- **London Blooms**: https://github.com/ethmacc/london_blooms
- **SmartScribble**: https://github.com/ethmacc/CASA0018_SmartScribble_AI_pen_prototype
- **PotteryProgress**: https://github.com/ethmacc/CASA0016_smart_clay_timer

### 9.2 Design References
- **AtmosLab**: https://atmoslab.io/ (Design aesthetic reference)
- **IBM Spec-Driven Development**: https://www.ibm.com/think/topics/spec-driven-development

### 9.3 Technology Documentation
- **Hugo Documentation**: https://gohugo.io/documentation/
- **GitHub Pages**: https://pages.github.com/
- **YouTube Embed API**: https://developers.google.com/youtube/player_api

---

## 10. Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Page Load Time | < 3 seconds | GTmetrix/Google PageSpeed |
| Mobile Responsiveness | 100% | Browser DevTools |
| Cross-Browser Compatibility | All major browsers | Manual testing |
| GitHub Pages Deployment | Automatic | CI/CD workflow |
| User Experience | Positive feedback | User testing |

---

## 11. Notes

- **Design Inspiration**: The AtmosLab website features a clean, professional aesthetic with large hero images, minimal text, and elegant typography. The color scheme is neutral with subtle accents.
- **Technology Choice**: Hugo was selected because it's ideal for static portfolio sites, offers excellent performance, and integrates seamlessly with GitHub Pages.
- **Maintenance**: The site should be easily maintainable with content organized in YAML files and a clear folder structure.
- **Future Enhancements**: Consider adding a blog section, contact form with backend service, or analytics as the project evolves.

---

**Document Version**: 1.0  
**Last Updated**: 11/12/2026  
**Status**: Ready for Implementation
