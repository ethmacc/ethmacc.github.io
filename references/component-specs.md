# Component Specifications

## Navigation Bar

### Overview
Fixed top navigation bar with logo on left, navigation links on right. Responsive hamburger menu on mobile.

### Structure
```html
<nav class="navbar" role="navigation" aria-label="Main navigation">
  <div class="navbar-container">
    <a href="/" class="navbar-brand" aria-label="Portfolio Home">
      <span class="brand-text">ETHAN LOW</span>
    </a>
    <button class="navbar-toggle" aria-label="Toggle navigation menu" aria-expanded="false">
      <span class="hamburger-icon"></span>
    </button>
    <ul class="navbar-menu" role="menubar">
      <li role="none"><a href="/" role="menuitem">Home</a></li>
      <li role="none"><a href="/about/" role="menuitem">About</a></li>
      <li role="none"><a href="/resume/" role="menuitem">Resume</a></li>
      <li role="none"><a href="/contact/" role="menuitem">Contact</a></li>
    </ul>
  </div>
</nav>
```

### Styling (SCSS)
```scss
// Variables
$navbar-height: 72px;
$navbar-bg: #ffffff;
$navbar-border: #e2e8f0;
$navbar-text: #1e293b;
$navbar-hover: #2563eb;
$navbar-font: var(--font-primary);

// Base
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: $navbar-height;
  background: $navbar-bg;
  border-bottom: 1px solid $navbar-border;
  z-index: 1000;
  transition: all 0.3s ease;
  
  &.navbar-scrolled {
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  }
}

.navbar-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
  height: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.navbar-brand {
  font-size: 1.5rem;
  font-weight: 700;
  color: $navbar-text;
  text-decoration: none;
  letter-spacing: -0.02em;
}

.navbar-menu {
  display: flex;
  list-style: none;
  gap: 2.5rem;
  margin: 0;
  padding: 0;
}

.navbar-menu a {
  font-size: var(--text-sm);
  font-weight: 500;
  color: $navbar-text;
  text-decoration: none;
  position: relative;
  padding: 0.5rem 0;
  transition: color 0.2s ease;
}

.navbar-menu a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--color-primary);
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.navbar-menu a:hover::after {
  width: 100%;
}

.navbar-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
}

.hamburger-icon {
  display: block;
  width: 24px;
  height: 2px;
  background: $navbar-text;
  transition: all 0.3s ease;
}

// Mobile
@media (max-width: 768px) {
  .navbar-toggle {
    display: flex;
  }
  
  .navbar-menu {
    position: fixed;
    top: $navbar-height;
    left: 0;
    right: 0;
    bottom: 0;
    background: $navbar-bg;
    flex-direction: column;
    align-items: center;
    padding: 2rem;
    transform: translateX(100%);
    transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  }
  
  .navbar-menu.active {
    transform: translateX(0);
  }
}
```

### JavaScript (Vanilla)
```javascript
// navbar.js
document.addEventListener('DOMContentLoaded', () => {
  const navbar = document.querySelector('.navbar');
  const toggle = document.querySelector('.navbar-toggle');
  const menu = document.querySelector('.navbar-menu');
  const links = document.querySelectorAll('.navbar-menu a');
  
  // Scroll effect
  window.addEventListener('scroll', () => {
    if (window.scrollY > 50) {
      navbar.classList.add('navbar-scrolled');
    } else {
      navbar.classList.remove('navbar-scrolled');
    }
  });
  
  // Mobile menu
  toggle.addEventListener('click', () => {
    menu.classList.toggle('active');
    const isExpanded = menu.classList.contains('active');
    toggle.setAttribute('aria-expanded', isExpanded);
    
    // Animate hamburger
    toggle.classList.toggle('is-open');
  });
  
  // Close menu on link click
  links.forEach(link => {
    link.addEventListener('click', () => {
      menu.classList.remove('active');
      toggle.setAttribute('aria-expanded', 'false');
      toggle.classList.remove('is-open');
    });
  });
  
  // Close on escape
  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && menu.classList.contains('active')) {
      menu.classList.remove('active');
      toggle.setAttribute('aria-expanded', 'false');
      toggle.classList.remove('is-open');
    }
  });
});
```

### Accessibility Notes
- ARIA labels on toggle button
- aria-expanded attribute on mobile
- Semantic nav element
- Keyboard navigation support
- Focus management when menu opens

---

## Hero Section

### Overview
Large hero section with name, title, tagline, and call-to-action buttons. Background gradient or subtle pattern.

### Structure
```html
<section class="hero">
  <div class="hero-container">
    <div class="hero-content">
      <p class="hero-prefix">Hi, I'm</p>
      <h1 class="hero-name">Ethan Low</h1>
      <h2 class="hero-title">Computational Designer</h2>
      <p class="hero-subtitle">IoT & Edge AI Specialist</p>
      <p class="hero-description">
        Creating innovative solutions at the intersection of hardware and software,
        turning complex problems into elegant, human-centered designs.
      </p>
      <div class="hero-actions">
        <a href="/projects/" class="btn btn-primary">View Projects</a>
        <a href="/resume/" class="btn btn-secondary">Download CV</a>
      </div>
    </div>
  </div>
</section>
```

### Styling (SCSS)
```scss
$hero-height: 90vh;
$hero-bg-primary: #f8fafc;
$hero-bg-secondary: #e2e8f0;
$hero-text-primary: #1e293b;
$hero-text-secondary: #64748b;

.hero {
  min-height: $hero-height;
  background: linear-gradient(135deg, $hero-bg-primary 0%, $hero-bg-secondary 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 6rem 2rem 4rem;
  overflow: hidden;
  position: relative;
}

// Ambient background pattern
.hero::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -20%;
  width: 80%;
  height: 200%;
  background: radial-gradient(circle, rgba(37, 99, 235, 0.03) 0%, transparent 70%);
  animation: float 20s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(5deg); }
}

.hero-container {
  max-width: 1200px;
  width: 100%;
  text-align: center;
  position: relative;
  z-index: 1;
}

.hero-content {
  max-width: 800px;
  margin: 0 auto;
}

.hero-prefix {
  font-size: var(--text-lg);
  font-weight: 500;
  color: var(--color-primary);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 1rem;
}

.hero-name {
  font-size: clamp(2.5rem, 8vw, 5rem);
  font-weight: 800;
  line-height: 1.1;
  margin: 0 0 1rem;
  color: $hero-text-primary;
  letter-spacing: -0.03em;
}

.hero-title {
  font-size: clamp(1.25rem, 4vw, 2rem);
  font-weight: 600;
  color: $hero-text-primary;
  margin: 0 0 0.5rem;
}

.hero-subtitle {
  font-size: var(--text-lg);
  color: var(--color-accent);
  font-weight: 500;
  margin: 0 0 1.5rem;
}

.hero-description {
  font-size: var(--text-base);
  line-height: var(--leading-relaxed);
  color: $hero-text-secondary;
  margin: 0 0 2.5rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

// Buttons (see Button component)
```

### Content Template
```yaml
# content/_index.md
hero:
  prefix: "Hi, I'm"
  name: "Ethan Low"
  title: "Computational Designer"
  subtitle: "IoT & Edge AI Specialist"
  description: |
    Creating innovative solutions at the intersection of hardware and software,
    turning complex problems into elegant, human-centered designs.
  actions:
    - label: "View Projects"
      url: "/projects/"
    - label: "Download CV"
      url: "/resume/"
```

---

## Projects Grid

### Overview
Responsive grid displaying project cards with hover effects. Each card shows thumbnail, title, description, and tech stack.

### Structure
```html
<section class="projects-section">
  <div class="section-header">
    <h2>Featured Projects</h2>
    <p>A selection of my work in IoT, Edge AI, and computational design</p>
  </div>
  <div class="projects-grid">
    <article class="project-card" data-project="sunchaser">
      <div class="project-thumbnail">
        <img src="/images/projects/sunchaser-thumb.jpg" alt="Sunchaser app icon">
      </div>
      <div class="project-content">
        <h3 class="project-title">Sunchaser</h3>
        <p class="project-description">An app that helps you find sunny parks</p>
        <div class="project-meta">
          <span class="project-tech">Android • iOS • Web</span>
        </div>
      </div>
    </article>
    <!-- More project cards... -->
  </div>
  <div class="projects-cta">
    <a href="/projects/" class="btn btn-primary">View All Projects</a>
  </div>
</section>
```

### Styling (SCSS)
```scss
$projects-section-padding: 6rem 2rem;
$card-bg: #ffffff;
$card-border: #e2e8f0;
$card-hover-shadow: 0 12px 24px -8px rgba(37, 99, 235, 0.15);

.projects-section {
  padding: $projects-section-padding;
  max-width: 1400px;
  margin: 0 auto;
}

.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.section-header h2 {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 700;
  color: $hero-text-primary;
  margin: 0 0 1rem;
  letter-spacing: -0.02em;
}

.section-header p {
  font-size: var(--text-lg);
  color: $hero-text-secondary;
  max-width: 600px;
  margin: 0 auto;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.project-card {
  background: $card-bg;
  border: 1px solid $card-border;
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  display: flex;
  flex-direction: column;
  height: 100%;
}

.project-card:hover {
  transform: translateY(-8px);
  box-shadow: $card-hover-shadow;
  border-color: var(--color-primary);
}

.project-thumbnail {
  aspect-ratio: 16/9;
  overflow: hidden;
  background: var(--color-bg-secondary);
  position: relative;
}

.project-thumbnail img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.project-card:hover .project-thumbnail img {
  transform: scale(1.05);
}

.project-content {
  padding: 1.5rem;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.project-title {
  font-size: var(--text-lg);
  font-weight: 600;
  color: $hero-text-primary;
  margin: 0 0 0.5rem;
  line-height: 1.3;
}

.project-description {
  font-size: var(--text-sm);
  color: $hero-text-secondary;
  margin: 0 0 1rem;
  line-height: var(--leading-relaxed);
  flex: 1;
}

.project-meta {
  font-size: var(--text-xs);
  color: var(--color-primary);
  font-weight: 500;
  margin: 0;
}

.projects-cta {
  text-align: center;
}
```

### Responsive Grid
```scss
@media (max-width: 1024px) {
  .projects-grid {
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1.5rem;
  }
}

@media (max-width: 768px) {
  .projects-grid {
    grid-template-columns: 1fr;
    max-width: 400px;
    margin-left: auto;
    margin-right: auto;
  }
}
```

---

## Project Card Component

### Overview
Individual project card for detailed pages. Shows thumbnail, title, description, tech stack, YouTube embed, and links.

### Structure
```html
<article class="project-detail-card">
  <div class="card-header">
    <div class="card-thumbnail">
      <img src="/images/projects/sunchaser-detail.jpg" alt="Sunchaser app screenshot">
    </div>
  </div>
  <div class="card-content">
    <h1 class="card-title">Sunchaser</h1>
    <p class="card-description">
      Sunchaser is a cross-platform mobile application that helps users discover
      and navigate to sunny parks in their area. Using weather data, sun position
      calculations, and user reviews, the app identifies the best locations for
      outdoor activities.
    </p>
    <div class="card-meta">
      <span class="tech-badge">Android</span>
      <span class="tech-badge">iOS</span>
      <span class="tech-badge">Web</span>
      <span class="tech-badge">Firebase</span>
    </div>
    <div class="card-demo">
      <p><strong>Demo:</strong> Watch the project in action</p>
      <iframe width="700" height="394" 
        src="https://www.youtube.com/embed/dQw4w9WgXcQ" 
        frameborder="0" 
        allowfullscreen>
      </iframe>
    </div>
    <div class="card-cta">
      <a href="https://github.com/ethmacc/casa0015-sunchaser" class="btn btn-primary">
        View on GitHub
      </a>
    </div>
  </div>
</article>
```

### Styling (SCSS)
```scss
.project-detail-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  overflow: hidden;
  margin-bottom: 4rem;
}

.card-header {
  aspect-ratio: 16/9;
  overflow: hidden;
  background: var(--color-bg-secondary);
}

.card-thumbnail {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.card-content {
  padding: 3rem;
  max-width: 900px;
  margin: 0 auto;
}

.card-title {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 700;
  color: $hero-text-primary;
  margin: 0 0 1.5rem;
  line-height: 1.1;
}

.card-description {
  font-size: var(--text-lg);
  line-height: var(--leading-relaxed);
  color: $hero-text-secondary;
  margin: 0 0 2rem;
}

.card-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 2rem;
}

.tech-badge {
  background: var(--color-bg-secondary);
  color: var(--color-primary);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: var(--text-sm);
  font-weight: 500;
  border: 1px solid #e2e8f0;
}

.card-demo {
  margin-bottom: 2rem;
  text-align: center;
}

.card-demo p {
  font-size: var(--text-base);
  color: $hero-text-secondary;
  margin-bottom: 1rem;
}

.card-demo iframe {
  width: 100%;
  max-width: 700px;
  aspect-ratio: 16/9;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
}

.card-cta {
  text-align: center;
}
```

---

## About Section

### Overview
Professional bio section with skills overview. Clean, text-focused design.

### Structure
```html
<section class="about-section">
  <div class="section-header">
    <h2>About Me</h2>
    <p>Passionate about creating innovative solutions at the intersection of hardware and software</p>
  </div>
  <div class="about-content">
    <div class="about-bio">
      <p class="bio-intro">
        I'm a Computational Designer and IoT specialist with expertise in Edge AI,
        embedded systems, and data visualization. My work spans from academic research
        to practical applications, focusing on bringing creativity and technical excellence
        to complex problems.
      </p>
      <p class="bio-highlight">
        Currently pursuing my MSc in Connected Environments at UCL CASA-CE, where I
        specialize in IoT and TinyML/Edge AI. My projects demonstrate my ability to
        design and implement solutions that are both technically sophisticated and
        user-centered.
      </p>
    </div>
    <div class="about-skills">
      <h3>Technical Skills</h3>
      <div class="skills-grid">
        <div class="skill-category">
          <h4>Edge AI & IoT</h4>
          <ul class="skill-list">
            <li>Arduino/ESP8266</li>
            <li>Infrared Sensors</li>
            <li>Thermal Imaging</li>
            <li>Neural Networks</li>
          </ul>
        </div>
        <div class="skill-category">
          <h4>Development</h4>
          <ul class="skill-list">
            <li>C++</li>
            <li>Python</li>
            <li>JavaScript</li>
            <li>Flutter</li>
          </ul>
        </div>
        <div class="skill-category">
          <h4>Data & Visualization</h4>
          <ul class="skill-list">
            <li>Streamlit</li>
            <li>Mapbox</li>
            <li>Pandas</li>
            <li>Google Maps API</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</section>
```

### Styling (SCSS)
```scss
.about-section {
  padding: 6rem 2rem;
  background: var(--color-bg-primary);
}

.about-content {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr;
  gap: 3rem;
}

.bio-intro, .bio-highlight {
  font-size: var(--text-lg);
  line-height: var(--leading-relaxed);
  color: $hero-text-secondary;
  margin-bottom: 1.5rem;
}

.bio-highlight {
  color: $hero-text-primary;
}

.about-skills {
  margin-top: 2rem;
}

.about-skills h3 {
  font-size: var(--text-xl);
  color: $hero-text-primary;
  margin-bottom: 1.5rem;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.skill-category {
  background: var(--color-bg-secondary);
  padding: 2rem;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
}

.skill-category h4 {
  font-size: var(--text-lg);
  color: $hero-text-primary;
  margin: 0 0 1rem;
}

.skill-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.skill-list li {
  font-size: var(--text-sm);
  color: $hero-text-secondary;
  padding: 0.5rem 0;
  border-bottom: 1px solid #e2e8f0;
}

.skill-list li:last-child {
  border-bottom: none;
}
```

---

## Resume/CV Section

### Overview
Detailed breakdown of projects, skills, and education. Tabbed or accordion-style organization.

### Structure
```html
<section class="resume-section">
  <div class="section-header">
    <h2>Resume & Experience</h2>
    <p>Detailed breakdown of my projects, skills, and academic background</p>
  </div>
  
  <div class="resume-tabs">
    <button class="tab-button active" data-tab="projects">Projects</button>
    <button class="tab-button" data-tab="skills">Skills</button>
    <button class="tab-button" data-tab="education">Education</button>
  </div>
  
  <div class="tab-content">
    <!-- Projects Tab -->
    <div class="tab-pane active" id="tab-projects">
      <div class="projects-list">
        <!-- Full project details for each -->
      </div>
    </div>
    
    <!-- Skills Tab -->
    <div class="tab-pane" id="tab-skills">
      <!-- Skills visualization -->
    </div>
    
    <!-- Education Tab -->
    <div class="tab-pane" id="tab-education">
      <!-- Education timeline -->
    </div>
  </div>
  
  <div class="resume-cta">
    <a href="/path/to/cv.pdf" class="btn btn-primary" download>
      Download Full CV (PDF)
    </a>
  </div>
</section>
```

### JavaScript (Tab Functionality)
```javascript
// resume.js
document.addEventListener('DOMContentLoaded', () => {
  const tabButtons = document.querySelectorAll('.tab-button');
  const tabPanes = document.querySelectorAll('.tab-pane');
  
  tabButtons.forEach(button => {
    button.addEventListener('click', () => {
      const tabId = button.getAttribute('data-tab');
      
      // Update buttons
      tabButtons.forEach(btn => btn.classList.remove('active'));
      button.classList.add('active');
      
      // Update panes
      tabPanes.forEach(pane => {
        pane.classList.remove('active');
        if (pane.id === `tab-${tabId}`) {
          pane.classList.add('active');
        }
      });
    });
  });
});
```

### Styling (SCSS)
```scss
.resume-section {
  padding: 6rem 2rem;
  background: var(--color-bg-secondary);
}

.resume-tabs {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 3rem;
  flex-wrap: wrap;
}

.tab-button {
  background: none;
  border: 2px solid #e2e8f0;
  padding: 1rem 2rem;
  font-size: var(--text-base);
  font-weight: 600;
  color: $hero-text-primary;
  cursor: pointer;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.tab-button:hover {
  border-color: var(--color-primary);
  color: var(--color-primary);
}

.tab-button.active {
  background: var(--color-primary);
  border-color: var(--color-primary);
  color: white;
}

.tab-pane {
  display: none;
  max-width: 1200px;
  margin: 0 auto;
}

.tab-pane.active {
  display: block;
}

.projects-list {
  display: grid;
  gap: 2rem;
}

.resume-cta {
  text-align: center;
  margin-top: 3rem;
}
```

---

## Contact Section

### Overview
Clean contact section with social links and email placeholder. Minimal, focused design.

### Structure
```html
<section class="contact-section">
  <div class="section-header">
    <h2>Get in Touch</h2>
    <p>Interested in working together? Let's connect!</p>
  </div>
  <div class="contact-content">
    <div class="contact-info">
      <p class="contact-email">
        <a href="mailto:email@example.com">email@example.com</a>
      </p>
      <p class="contact-note">
        Always happy to discuss new projects, collaborations, or interesting ideas.
      </p>
    </div>
    <div class="social-links">
      <a href="https://github.com/ethmacc" class="social-link" aria-label="GitHub profile">
        <svg><!-- GitHub icon --></svg>
        <span>GitHub</span>
      </a>
      <a href="https://linkedin.com/in/yourprofile" class="social-link" aria-label="LinkedIn profile">
        <svg><!-- LinkedIn icon --></svg>
        <span>LinkedIn</span>
      </a>
      <a href="https://twitter.com/yourprofile" class="social-link" aria-label="Twitter profile">
        <svg><!-- Twitter icon --></svg>
        <span>Twitter</span>
      </a>
    </div>
  </div>
</section>
```

### Styling (SCSS)
```scss
.contact-section {
  padding: 6rem 2rem;
  background: var(--color-bg-primary);
}

.contact-content {
  max-width: 800px;
  margin: 0 auto;
  text-align: center;
}

.contact-email {
  font-size: var(--text-2xl);
  color: var(--color-primary);
  font-weight: 600;
  margin-bottom: 1rem;
}

.contact-email a {
  color: inherit;
  text-decoration: none;
  border-bottom: 2px solid var(--color-primary);
  transition: border-color 0.2s ease;
}

.contact-email a:hover {
  border-color: var(--color-secondary);
}

.contact-note {
  font-size: var(--text-lg);
  color: $hero-text-secondary;
  margin-bottom: 3rem;
}

.social-links {
  display: flex;
  justify-content: center;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.social-link {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  color: $hero-text-primary;
  text-decoration: none;
  padding: 1rem 1.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  transition: all 0.3s ease;
  min-width: 120px;
}

.social-link:hover {
  border-color: var(--color-primary);
  background: var(--color-bg-secondary);
  transform: translateY(-4px);
}

.social-link svg {
  width: 24px;
  height: 24px;
}

.social-link span {
  font-size: var(--text-sm);
  font-weight: 500;
}
```

---

## Footer

### Overview
Simple footer with copyright and quick links.

### Structure
```html
<footer class="site-footer">
  <div class="footer-content">
    <p>&copy; 2024 Ethan Low. All rights reserved.</p>
    <p>Built with <span class="heart">❤</span> and lots of coffee.</p>
  </div>
</footer>
```

### Styling (SCSS)
```scss
.site-footer {
  background: $hero-text-primary;
  color: #ffffff;
  padding: 3rem 2rem;
  text-align: center;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
}

.footer-content p {
  margin: 0.5rem 0;
  font-size: var(--text-sm);
  color: #94a3b8;
}

.heart {
  color: #ef4444;
}
```

---

## Button Component

### Overview
Reusable button component with primary and secondary variants.

### Structure
```html
<a href="/projects/" class="btn btn-primary">View Projects</a>
<button class="btn btn-secondary">Download CV</button>
```

### Styling (SCSS)
```scss
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 1rem 2rem;
  font-size: var(--text-base);
  font-weight: 600;
  border-radius: 8px;
  text-decoration: none;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border: none;
  text-align: center;
  
  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(37, 99, 235, 0.2);
  }
  
  &:active {
    transform: translateY(0);
  }
}

.btn-primary {
  background: var(--color-primary);
  color: white;
  border: 2px solid var(--color-primary);
}

.btn-primary:hover {
  background: #1d4ed8;
  border-color: #1d4ed8;
}

.btn-secondary {
  background: transparent;
  color: var(--color-primary);
  border: 2px solid var(--color-primary);
}

.btn-secondary:hover {
  background: var(--color-primary);
  color: white;
}

.btn-lg {
  padding: 1.25rem 2.5rem;
  font-size: var(--text-lg);
}

.btn-sm {
  padding: 0.75rem 1.5rem;
  font-size: var(--text-sm);
}
```

---

**Document Version**: 1.0  
**Last Updated**: 11/12/2026  
**Status**: Ready for Implementation
