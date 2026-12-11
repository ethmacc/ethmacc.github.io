# Content Templates

## Overview

This file contains all the content templates and data structures you'll need to fill in. Replace placeholder text with your actual information.

---

## 1. Site Configuration

### config.toml
```toml
baseURL = 'https://yourusername.github.io/portfolio/'
languageCode = 'en-us'
title = 'Ethan Low - Portfolio'
theme = ['your-theme-name']

# Author
[author]
  name = "Ethan Low"
  bio = "Computational Designer specializing in IoT, Edge AI, and data visualization"
  
# Social Media
[social]
  github = "https://github.com/ethmacc"
  linkedin = "https://linkedin.com/in/yourprofile"
  twitter = "https://twitter.com/yourprofile"
  
# SEO
[params]
  keywords = "computational design, IoT, Edge AI, data visualization, embedded systems"
  description = "Portfolio of Ethan Low - Computational Designer specializing in IoT, Edge AI, and data visualization"
```

---

## 2. Projects Data (projects.yaml)

```yaml
# Fill in your actual project details below
projects:
  - id: safebike
    title: "SafeBike"
    shortDescription: "A CASA0017 assessment visualizing bicycle theft patterns in London"
    fullDescription: |
      SafeBike is a web-based data visualization project that maps and analyzes
      bicycle theft incidents across London over time. The project demonstrates
      proficiency in geospatial data analysis, interactive mapping, and
      real-time data processing.
      
      Built as part of the CASA0017 web assessment, this project showcases the
      ability to work with complex datasets and create intuitive visual interfaces
      that help users understand spatial patterns and trends in urban cycling
      safety.
      
      The application uses Streamlit for the interactive interface, Mapbox for
      geospatial rendering, and Pandas for data processing. It ingests historical
      theft data and provides users with filters for date ranges, boroughs, and
      theft categories.
    techStack:
      - Python
      - Streamlit
      - Mapbox
      - Pandas
    repoUrl: "https://github.com/ethmacc/casa0017-web-assessment-SafeBike"
    demoUrl: "https://www.youtube.com/embed/YOUR_VIDEO_ID_HERE"
    thumbnail: "/images/projects/safebike-thumb.jpg"
    featured: true
    tags:
      - "Data Visualization"
      - "Geospatial"
      - "Web App"
      - "Python"
    startDate: "2023-01"
    endDate: "2023-03"

  - id: hotstone
    title: "HotStone"
    shortDescription: "A group prototyping project - HotStone game"
    fullDescription: |
      HotStone is a prototype game developed as part of the CASA0021 Group
      Prototyping Pitch. The project demonstrates collaborative game development
      using C++ and showcases problem-solving in a competitive programming
      environment.
      
      As part of a team, I contributed to the core game mechanics and logic,
      implementing systems for player interaction, scoring, and game state
      management. The project highlights experience with C++ for performance-critical
      applications and teamwork in agile development environments.
    techStack:
      - C++
      - Game Development
      - Team Collaboration
    repoUrl: "https://github.com/ethmacc/casa0021_groupprototypingpitch"
    demoUrl: "https://www.youtube.com/embed/YOUR_VIDEO_ID_HERE"
    thumbnail: "/images/projects/hotstone-thumb.jpg"
    featured: true
    tags:
      - "Game Development"
      - "C++"
      - "Group Project"
    startDate: "2022-10"
    endDate: "2022-11"

  - id: sunchaser
    title: "Sunchaser"
    shortDescription: "A cross-platform app that helps you find sunny parks"
    fullDescription: |
      Sunchaser is a cross-platform mobile application designed to help users
      discover and navigate to sunny parks in their area. The app combines
      weather data, sun position calculations, and user reviews to identify
      optimal locations for outdoor activities.
      
      This project demonstrates experience with mobile app development,
      cross-platform frameworks, and backend integration. It shows the ability
      to create user-friendly interfaces and work with APIs to provide real-time
      information to users.
      
      The app features include:
      - Real-time weather and sun position data
      - User reviews and ratings
      - Interactive maps with route planning
      - Park information and amenities
    techStack:
      - Android
      - iOS
      - Web
      - Firebase
      - Flutter
    repoUrl: "https://github.com/ethmacc/casa0015-sunchaser"
    demoUrl: "https://www.youtube.com/embed/YOUR_VIDEO_ID_HERE"
    thumbnail: "/images/projects/sunchaser-thumb.jpg"
    featured: true
    tags:
      - "Mobile App"
      - "Cross-Platform"
      - "Firebase"
      - "User Experience"
    startDate: "2023-02"
    endDate: "2023-04"

  - id: london-blooms
    title: "London Blooms"
    shortDescription: "A local web app estimating cherry blossom viewing windows"
    fullDescription: |
      London Blooms is a web application that predicts cherry blossom viewing
      windows in London. Using historical data and machine learning models,
      the app estimates when cherry trees will bloom at various locations,
      helping visitors plan their spring outings.
      
      This project demonstrates experience with machine learning applications,
      web development, and local app deployment. It showcases the ability to
      work with predictive models and create practical, user-facing applications.
    techStack:
      - HTML
      - CSS
      - JavaScript
      - Node.js
      - Machine Learning
    repoUrl: "https://github.com/ethmacc/london_blooms"
    demoUrl: "https://www.youtube.com/embed/YOUR_VIDEO_ID_HERE"
    thumbnail: "/images/projects/london-blooms-thumb.jpg"
    featured: false
    tags:
      - "Web App"
      - "Machine Learning"
      - "Local App"
    startDate: "2023-03"
    endDate: "2023-04"

  - id: smart-scribble
    title: "SmartScribble AI Pen Prototype"
    shortDescription: "CASA0018 individual project with neural networks"
    fullDescription: |
      The SmartScribble AI Pen Prototype is an innovative digital pen that
      integrates edge AI capabilities directly into the writing instrument.
      This project demonstrates advanced knowledge of neural networks, C++,
      and embedded systems.
      
      As part of the CASA0018 individual assessment, I developed a prototype
      that recognizes handwriting patterns and converts them to digital text
      in real-time. The project showcases experience with deep learning models
      running on resource-constrained hardware, as well as the challenge of
      optimizing AI algorithms for edge devices.
      
      Key technical achievements:
      - Implemented custom neural network architecture
      - Optimized model for edge device deployment
      - Developed real-time inference pipeline
      - Created user-friendly interface for the pen
    techStack:
      - C++
      - Deep Learning
      - Edge AI
      - Neural Networks
      - Embedded Systems
    repoUrl: "https://github.com/ethmacc/CASA0018_SmartScribble_AI_pen_prototype"
    demoUrl: "https://www.youtube.com/embed/YOUR_VIDEO_ID_HERE"
    thumbnail: "/images/projects/smart-scribble-thumb.jpg"
    featured: true
    tags:
      - "Edge AI"
      - "Deep Learning"
      - "IoT"
      - "C++"
      - "Individual Project"
    startDate: "2023-04"
    endDate: "2023-06"

  - id: smart-clay-timer
    title: "PotteryProgress (Smart Clay Timer)"
    shortDescription: "Non-invasive temperature sensing for pottery with ESP8266"
    fullDescription: |
      PotteryProgress is a smart sensor device that measures clay drying
      progress using thermal imaging and infrared sensors. This project
      addresses a common challenge in pottery - determining when clay is
      fully dry without invasive measurement methods.
      
      Built using an ESP8266 microcontroller, the device captures thermal
      images of clay pieces and analyzes temperature distribution to provide
      accurate drying progress measurements. The project demonstrates
      proficiency in IoT development, sensor integration, and data processing.
      
      Technical highlights:
      - ESP8266-based embedded system
      - Infrared thermal imaging
      - Wireless data transmission
      - Temperature analysis algorithms
      - Mobile app integration
    techStack:
      - Arduino
      - ESP8266
      - Infrared Sensors
      - IoT
      - Thermal Imaging
    repoUrl: "https://github.com/ethmacc/CASA0016_smart_clay_timer"
    demoUrl: "https://www.youtube.com/embed/YOUR_VIDEO_ID_HERE"
    thumbnail: "/images/projects/smart-clay-timer-thumb.jpg"
    featured: true
    tags:
      - "IoT"
      - "Embedded Systems"
      - "Thermal Imaging"
      - "Arduino"
    startDate: "2023-01"
    endDate: "2023-02"
```

---

## 3. About Page Content

### about.md
```markdown
---
title: "About"
layout: "about"
---

# About Me

## Introduction

Hi, I'm **Ethan**, a Computational Designer and IoT specialist with a passion for
creating innovative solutions at the intersection of hardware and software.

I specialize in Edge AI, embedded systems, and data visualization, with projects
spanning from academic research to practical applications. My work focuses on
bringing creativity and technical excellence to complex problems.

## My Journey

Currently pursuing my MSc in Connected Environments at UCL CASA-CE, where I
specialize in IoT and TinyML/Edge AI. My academic background has provided me
with a strong foundation in computational design principles and advanced
technologies.

Before my master's studies, I worked on various projects in embedded systems,
game development, and mobile applications. Each project has deepened my
understanding of how technology can solve real-world problems.

## What Drives Me

I'm driven by the challenge of making complex systems intuitive and accessible.
Whether it's an AI pen that recognizes handwriting or a sensor that monitors
clay drying, my goal is always to create solutions that are both technically
sophisticated and user-centered.

## Skills Overview

### Edge AI & IoT
- Arduino/ESP8266 development
- Infrared and thermal sensors
- Neural networks and deep learning
- Edge AI deployment

### Development
- C++ (embedded and game development)
- Python (data science and automation)
- JavaScript (web development)
- Flutter (mobile apps)

### Data & Visualization
- Streamlit (interactive dashboards)
- Mapbox (geospatial mapping)
- Pandas (data analysis)
- Google Maps API

## Education

**MSc Connected Environments**  
UCL CASA-CE | 2023-Present  
Specialization: IoT, TinyML, Edge AI

**[Previous Degree]**  
[University Name] | [Year]  
[Relevant details]

## Let's Connect

I'm always open to discussing new projects, collaborations, and interesting ideas.
Feel free to reach out through the contact page or connect with me on social
media.

---

*Built with ❤️ and lots of coffee*
```

---

## 4. Resume Page Content

### resume.md
```markdown
---
title: "Resume"
layout: "resume"
---

# Resume & Experience

## Projects

### 1. SmartScribble AI Pen Prototype
**CASA0018 Individual Project | April - June 2023**

**Project Overview:**
AI-powered digital pen prototype with edge AI capabilities.

**My Contribution:**
- Led development of neural network architecture for handwriting recognition
- Optimized model for deployment on edge devices
- Implemented real-time inference pipeline
- Developed user interface and testing protocols

**Technologies:** C++, Deep Learning, Edge AI, Neural Networks

**[View on GitHub] | [Watch Demo]**

---

### 2. Sunchaser
**CASA0015 Group Project | February - April 2023**

**Project Overview:**
Cross-platform mobile app for finding sunny parks.

**My Contribution:**
- Designed and implemented core app features
- Integrated Firebase backend
- Created user interface and experience
- Conducted user testing and iterations

**Technologies:** Android, iOS, Web, Firebase, Flutter

**[View on GitHub] | [Watch Demo]**

---

### 3. PotteryProgress (Smart Clay Timer)
**CASA0016 Individual Project | January - February 2023**

**Project Overview:**
Non-invasive temperature sensing for pottery using thermal imaging.

**My Contribution:**
- Designed ESP8266-based sensor system
- Implemented thermal image analysis
- Developed wireless data transmission
- Created mobile app integration

**Technologies:** Arduino, ESP8266, Infrared Sensors, IoT

**[View on GitHub] | [Watch Demo]**

---

### 4. SafeBike
**CASA0017 Web Assessment | January - March 2023**

**Project Overview:**
Bicycle theft visualization in London over time.

**My Contribution:**
- Developed interactive data visualization
- Implemented geospatial mapping
- Created filtering and search functionality
- Optimized performance for large datasets

**Technologies:** Python, Streamlit, Mapbox, Pandas

**[View on GitHub] | [Watch Demo]**

---

### 5. HotStone
**CASA0021 Group Prototyping Pitch | October - November 2022**

**Project Overview:**
Competitive game prototype demonstrating team collaboration.

**My Contribution:**
- Implemented core game mechanics and logic
- Developed scoring systems
- Collaborated on game design and iteration

**Technologies:** C++, Game Development

**[View on GitHub] | [Watch Demo]**

---

### 6. London Blooms
**Independent Project | March - April 2023**

**Project Overview:**
Local web app predicting cherry blossom viewing windows.

**My Contribution:**
- Developed machine learning prediction model
- Built web interface for user interaction
- Integrated with local weather data

**Technologies:** HTML, CSS, JavaScript, Node.js, Machine Learning

**[View on GitHub] | [Watch Demo]**

---

## Technical Skills

### Programming Languages
- **C++**: Advanced - Embedded systems, game development
- **Python**: Advanced - Data science, automation
- **JavaScript**: Intermediate - Web development
- **C#**: Basic - Unity (game development)

### Frameworks & Libraries
- **Embedded**: Arduino, ESP8266
- **AI/ML**: TensorFlow Lite, PyTorch
- **Web**: Streamlit, Node.js
- **Mobile**: Flutter

### Tools & Platforms
- **Version Control**: Git, GitHub
- **IDE**: VS Code, Arduino IDE
- **Deployment**: GitHub Pages, Firebase
- **Testing**: Unit testing frameworks

### Soft Skills
- Problem-solving
- Team collaboration
- Project management
- User-centered design
```

---

## 5. Contact Page Content

### contact.md
```markdown
---
title: "Contact"
layout: "contact"
---

# Get in Touch

## Email

<a href="mailto:your.email@example.com">your.email@example.com</a>

I'm always happy to discuss new projects, collaborations, or interesting ideas.

## Connect with Me

### Professional Networks

- **[GitHub](https://github.com/ethmacc)** - View my code and projects
- **[LinkedIn](https://linkedin.com/in/yourprofile)** - Professional profile
- **[Twitter](https://twitter.com/yourprofile)** - Updates and thoughts

### Academic

- **[UCL CASA-CE](https://casa.ce.ucl.ac.uk/)** - MSc in Connected Environments

---

## Working Together

I'm currently open to:
- Full-time opportunities in IoT, Edge AI, or computational design
- Collaborative research projects
- Speaking engagements and workshops
- Consulting for startups and organizations

Feel free to reach out if you'd like to discuss any of these!

---

*Built with ❤️ and lots of coffee*
```

---

## 6. Image Paths Reference

Create these image files in `static/images/projects/`:

```
static/images/projects/
├── safebike-thumb.jpg      (320x180px)
├── hotstone-thumb.jpg      (320x180px)
├── sunchaser-thumb.jpg     (320x180px)
├── london-blooms-thumb.jpg (320x180px)
├── smart-scribble-thumb.jpg (320x180px)
├── smart-clay-timer-thumb.jpg (320x180px)
└── favicon.ico              (16x16, 32x32, 48x48)
```

---

## 7. Social Media Links

Update these in your `config.toml` with your actual URLs:

```toml
[social]
  github = "https://github.com/ethmacc"
  linkedin = "https://linkedin.com/in/yourprofile"
  twitter = "https://twitter.com/yourprofile"
  [Optional] instagram = "https://instagram.com/yourprofile"
  [Optional] website = "https://yourpersonalwebsite.com"
```

---

## 8. Favicon Instructions

1. Create a simple favicon (16x16 or 32x32 PNG/SVG)
2. Place it in `static/images/favicon.ico`
3. Hugo will automatically reference it

**Tip**: Use an online favicon generator like https://favicon.io/favicon-generator/

---

## 9. YouTube Video Extraction

To extract YouTube video IDs from URLs:

- `https://www.youtube.com/watch?v=dQw4w9WgXcQ` → `dQw4w9WgXcQ`
- `https://youtu.be/dQw4w9WgXcQ` → `dQw4w9WgXcQ`

Use this ID in your embed:
```html
<iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID_HERE" ...>
```

---

**Last Updated**: 11/12/2026  
**Status**: Ready for Content Entry
