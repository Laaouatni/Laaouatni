# Anas Laaouatni

### Computer Engineering Student · Software Developer · Mechatronics Technician

**Bergamo, Italy**

[![GitHub](https://img.shields.io/badge/GitHub-Laaouatni-181717?style=for-the-badge&logo=github)](https://github.com/Laaouatni)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/laaouatni/)
[![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-Profile-F58025?style=for-the-badge&logo=stackoverflow)](https://stackoverflow.com/users/16385213/laaouatni-anas)
[![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-Profile-0A0A23?style=for-the-badge&logo=freecodecamp)](https://www.freecodecamp.org/laaouatni)

I build software that connects web applications, embedded devices and practical engineering problems. My background combines CNC machining and mechanical design with mechatronics, electronics and computer engineering.

I enjoy understanding how a system works beneath its abstractions, testing alternatives and building solutions that are readable, modular and useful in the real world.

## Background

### Education

| Program | Details |
| --- | --- |
| **Computer Engineering**, University of Bergamo | Bachelor's degree in progress; 2025–2028 is the period reported on LinkedIn. |
| **Mechatronics**, IPIA Cesare Pesenti | Diploma, 86/100; 2022–2025. |
| **CNC Machine Operator**, AFP Patronato San Vincenzo | Professional qualification, 85/100; training in machine tools, measurement, Siemens SINUMERIK, G-code and CAD. |

Scholarships reported in my documents include the Marcello and Raoul Venier scholarships (2023–2025) and the Fondazione Dalmine Roberto Rocca scholarship (2024).

### Experience

- **Amazon — Warehouse Associate**, part-time alongside university studies, since October 2026. Work includes outbound logistics, safe material handling, team coordination and time-sensitive operations.
- **PRSE S.r.l. Società Benefit — 3D CAD Designer**, curricular internship in 2024. Reconstructed a circumferential welding machine in SolidWorks, producing dimensioned drawings, components and assemblies.
- **MB Meccanica S.r.l. — CNC Operator**, curricular internships in 2021 and 2023. Worked with CNC lathes and mills, dimensional inspection, deburring and related workshop processes; reported result: 90/100.
- **La Tormec S.r.l. — Mechanical Internship**, 2021. Experience with conventional and CNC turning, workshop tasks and dimensional inspection; reported result: 80/100.

## Featured work

### ⭐ w11CSS — my most-starred project (134 stars)

**[w11CSS](https://github.com/Laaouatni/w11CSS)** is a Windows 11-inspired desktop interface in the browser: taskbar, Start menu, application grid, search/widget/notification panels and simulated windows, built with HTML, CSS and vanilla JavaScript (no framework or build step). It is a visual UI recreation, not an operating system. The original code is intentionally left as it is, as learning material for beginners rather than a model of modern architecture. [Live demo](https://w11-clone.vercel.app)

### Automated Parking System

A 2025 group mechatronics project: a prototype with nine parking spaces (3×3 grid), two servo-operated barriers and NeoPixel status lights. The physical build was collaborative; I was primarily responsible for software development and system integration.

The system combines a smartphone camera and browser-based pixel analysis, a Node.js/TypeScript WebSocket middleware, ESP32 firmware in C++, and a browser remote control. I proposed camera detection after photocells proved unreliable with the dark bases of the model cars, then implemented RGB-based detection with configurable tolerances and manual lighting calibration.

Key engineering work included moving from frequent HTTP requests to WebSockets after ESP32 responsiveness issues, investigating fragmented messages, debugging mobile camera performance, and replacing blocking servo delays with Ticker callbacks. The project is a school prototype with no client authentication, not a production access-control system.

```text
 Camera (browser)  ──┐
                     ├──►  WebSocket middleware (Node.js)  ──►  ESP32 (NeoPixel + servos)
 Remote (browser)  ──┘
```

| Component | Role | Repository |
| --- | --- | --- |
| System overview | Container repository linking the four parts as submodules | [pesentiSmartParkingSystem](https://github.com/Laaouatni/pesentiSmartParkingSystem) |
| Camera and pixel analysis | Estimates occupancy of nine spaces with Canvas 2D and sends only changes | [pesentiCameraParcheggioApp](https://github.com/Laaouatni/pesentiCameraParcheggioApp) |
| ESP32 firmware | Maps space states to NeoPixels and drives the two barrier servos | [pesentiEsp32ClientParcheggio](https://github.com/Laaouatni/pesentiEsp32ClientParcheggio) |
| WebSocket middleware | Forwards each message to all other connected clients | [pesentiNodeJsWsMiddleware](https://github.com/Laaouatni/pesentiNodeJsWsMiddleware) |
| Browser remote control | Opens/closes entrance and exit, reacts to camera alerts | [pesentiTelecomandoParcheggio](https://github.com/Laaouatni/pesentiTelecomandoParcheggio) |

[Project documentation](https://tinyurl.com/progettoParcheggio)

### Other selected projects

- **[salary-Amazon-SpeedContract](https://github.com/Laaouatni/salary-Amazon-SpeedContract)** — Svelte and TypeScript application for personal salary estimates based on configurable assumptions (hours, night shifts, holidays, surcharges). It is not an official payslip or tax calculator. [Demo](https://salary-amazon-speed-contract.vercel.app)
- **[ciclo-lavorazione-helper-calculator](https://github.com/Laaouatni/ciclo-lavorazione-helper-calculator)** — SvelteKit/TypeScript helper for turning-cycle parameters (diameters, cutting speed, spindle speed, feed, passes, estimated time), with a component-based interface and PWA support.
- **[ESAMEjsonToMermaid](https://github.com/Laaouatni/ESAMEjsonToMermaid)** — Svelte 5, SvelteKit 2 and TypeScript study tool that generates Mermaid diagrams from typed subject, topic and relationship data. No backend or persistence.
- **[laaCAD](https://github.com/Laaouatni/laaCAD)** — unfinished Svelte/TypeScript experiment in SVG geometry, coordinate transforms and CAD-style interactions (lines, circles, handles); not engineering or drafting software.
- **[laaWebComponentLibrary](https://github.com/Laaouatni/laaWebComponentLibrary)** — framework-free experiment with Web Components, Shadow DOM, templates and Proxy-based reactive state. The [`dev` branch](https://github.com/Laaouatni/laaWebComponentLibrary/tree/dev) contains the continued work.
- **[MathViewSvelte](https://github.com/Laaouatni/MathViewSvelte)** — Svelte components that parse arithmetic expressions into a tree and render their structure (including vertical fractions) without `eval`; it visualizes expressions rather than evaluating them.
- **[FreeCodeCamp-Data-Visualization-Projects](https://github.com/Laaouatni/FreeCodeCamp-Data-Visualization-Projects)** — D3.js learning projects including a bar chart, heat map, choropleth map, scatterplot and treemap. Work in progress, not fully completed.
- **[CppUnibgLearningForExam](https://github.com/Laaouatni/CppUnibgLearningForExam)** — C++ university-exam practice, especially linked lists, aggregation, selection rules and refactoring.
- **[stackoverflow-my-answers](https://github.com/Laaouatni/stackoverflow-my-answers)** — archive of code examples prepared alongside my Stack Overflow contributions.

### Mechanical and CNC software

My mechanical background also informs projects such as **[meccanicAPP](https://github.com/Laaouatni/meccanicAPP)**, a collection of web-based tools for ISO shaft tolerances, fits, cutting speed, spindle speed, feeds and G-code for facing. This repository is archived and represents an older version; calculations should be independently checked before any technical use.

**[gcode.js](https://github.com/Laaouatni/gcode.js)** is an archived JavaScript G-code library and simulator experiment. **[Gcnc.svelte](https://github.com/Laaouatni/Gcnc.svelte)** is an archived, incomplete concept for a more visual way to describe CNC G-code (the prototype lives on its `development` branch). Neither should be used to generate or run production CNC programs.

### Embedded and hardware experiments

- **[WebUiToAdafruitMatrixLedDisplay](https://github.com/Laaouatni/WebUiToAdafruitMatrixLedDisplay)** — technical experiment: renders an HTML/CSS element in the browser with `html2canvas`, scales it to 32×8 pixels and sends the data over HTTP to an ESP32 driving an Adafruit NeoMatrix. Placeholder Wi-Fi/IP settings must be replaced before use.
- **[arduino-semaforo-Cpp](https://github.com/Laaouatni/arduino-semaforo-Cpp)** — Arduino traffic-light sketch with six LEDs, a buzzer and a vibration motor, with a Tinkercad simulation.
- **[arduino-2024-2025-prove](https://github.com/Laaouatni/arduino-2024-2025-prove)** — archived collection of Arduino/ESP8266/ESP32 experiments (serial, string parsing, Wi-Fi, WebSocket, HTTP, web interfaces). Not a single coherent project; file and commit names do not prove the code works today.

### UI recreations and front-end experiments

Learning exercises that recreate familiar interfaces to practice layout, animation and events. None of them is an official product or a working service.

- **[mac-OS-nav](https://github.com/Laaouatni/mac-OS-nav)** — macOS-style dock with progressive icon magnification (HTML, CSS, JavaScript). [Demo](https://laaouatni.github.io/mac-OS-nav/)
- **[yt-clone](https://github.com/Laaouatni/yt-clone)** — incomplete YouTube desktop mockup with dynamically created video cards and event delegation. [Demo](https://laaouatni.github.io/yt-clone/)
- **[Whatsapp-Navbar-CSS](https://github.com/Laaouatni/Whatsapp-Navbar-CSS)** — WhatsApp-style tab navigation driven by CSS custom properties, with `prefers-color-scheme` support.
- **[afpCSS](https://github.com/Laaouatni/afpCSS)** — personal recreation of the AFP Patronato San Vincenzo school website; not the official site. [Demo](https://laaouatni.github.io/afpCSS)
- **[Google-UI](https://github.com/Laaouatni/Google-UI)** — visual clone of the Google search homepage in HTML and CSS.
- **[NavBar_ClashRoyale_CSS](https://github.com/Laaouatni/NavBar_ClashRoyale_CSS)** — animated bottom navigation inspired by Clash Royale.
- **[color-navbar-js-library](https://github.com/Laaouatni/color-navbar-js-library)** — small vanilla JavaScript helper that builds a navbar from an array of objects via `createNav()`.
- **[mathCards](https://github.com/Laaouatni/mathCards)** — random arithmetic card generator (JavaScript modules and Tailwind).
- **[YouTubeCSS](https://github.com/Laaouatni/YouTubeCSS)** — fork of a YouTube visual clone in HTML and CSS.

### Learning archives and coursework

- **freeCodeCamp:** [FreeCodeCamp-Responsive-Web-Design](https://github.com/Laaouatni/FreeCodeCamp-Responsive-Web-Design) (hundreds of HTML/CSS exercises and final projects), [FreeCodeCamp-Front-End-Development-Libraries-Projects](https://github.com/Laaouatni/FreeCodeCamp-Front-End-Development-Libraries-Projects) (25+5 Clock, Drum Machine, Calculator, Markdown Previewer, Random Quote Machine in Svelte/Tailwind) and the five standalone Responsive Web Design projects: [fcc0](https://github.com/Laaouatni/fcc0) (tribute page), [fcc1](https://github.com/Laaouatni/fcc1) (survey form), [fcc2](https://github.com/Laaouatni/fcc2) (product landing page), [fcc3](https://github.com/Laaouatni/fcc3) (technical documentation page), [fcc4](https://github.com/Laaouatni/fcc4) (portfolio).
- **C++ and tooling:** [ncurses](https://github.com/Laaouatni/ncurses) (my first Git repository, a terminal animation) and [CppFormatClangConfig](https://github.com/Laaouatni/CppFormatClangConfig) (my `.clang-format` configuration for VS Code).
- **Early code:** [myCode](https://github.com/Laaouatni/myCode) — a broad archive of exercises and projects from my first months of learning; not a single maintained codebase.
- **Research:** [ricerca-storia-MermaidJS](https://github.com/Laaouatni/ricerca-storia-MermaidJS) — school history research on Stalinism written in Markdown with Mermaid diagrams.

## Technical interests

| Area | Technologies and topics |
| --- | --- |
| **Programming** | JavaScript, TypeScript, C++, C, Java, Assembly |
| **Web** | HTML, CSS, Svelte, SvelteKit, Tailwind CSS, Vite, Vitest, D3.js, Mermaid, Web Components |
| **Backend and communication** | Node.js, Express.js, REST APIs, WebSockets |
| **Embedded systems** | Arduino, ESP32, ESP8266, PlatformIO, sensors, servos, NeoPixels, LED matrices |
| **Mechanical engineering** | CNC turning and milling, G-code, Siemens SINUMERIK, SinuTrain, tolerances |
| **CAD and electronics** | SolidWorks, AutoCAD, Inventor, Fusion 360, NI Multisim, Tinkercad |
| **Tools** | Git, GitHub, VS Code, Eclipse, Obsidian, Vercel, Heroku |

My experience is not identical across these areas: Java, C and Assembly are mainly part of my academic studies, while JavaScript, TypeScript, C++/embedded projects, CNC and CAD also come from independent or practical work.

## How I approach development

- **Understand the mechanism:** I like to know what happens beneath a framework or API, not only how to call it.
- **Debug progressively:** I reproduce a problem, isolate variables and test whether the cause is application logic, an API, a device, the network or physical setup.
- **Write readable code:** I prefer descriptive English names, clear responsibilities, modular files and useful IDE autocomplete.
- **Use abstractions deliberately:** I enjoy experimenting with libraries and frameworks, but I will leave an interesting abstraction out if the project does not need it.
- **Think about the whole system:** I consider hardware limits, memory, wiring, latency, mobile behavior, configuration and usability alongside code.
- **Learn across languages:** Familiar concepts such as callbacks, event-driven behavior and state help me understand new languages and systems.

## Certifications and community

**freeCodeCamp**

- Responsive Web Design — November 2021.
- JavaScript Algorithms and Data Structures — February 2023.
- Front End Development Libraries — February 2023.

**Stack Overflow** — my CV reported 4,000+ reputation, 198 answers, 79 accepted answers and 200,000+ people reached. These are historical figures and may have changed.

## Languages

- Italian — native/bilingual.
- Arabic — native/bilingual.
- English — elementary, self-reported in the LinkedIn profile.

## Repository notes

My public repositories include applications alongside coursework, UI recreations, experiments and learning archives. Some projects are explicitly archived or incomplete; repository visibility does not mean that a project is maintained or production-ready. Projects touching CNC, salary estimates or hardware actuators contain calculations or configurations that need independent validation before real-world use. I try to document each project's scope and limitations in its own README.

---

*Always building, experimenting and learning how things work.*
