<div align="center">

# Hi, I'm Anas Laaouatni 👋

### Computer Engineering student · Software developer · Mechatronics background

**Bergamo, Italy**

[LinkedIn](https://www.linkedin.com/in/laaouatni/) ·
[Stack Overflow](https://stackoverflow.com/users/16385213/laaouatni-anas) ·
[freeCodeCamp](https://www.freecodecamp.org/laaouatni)

</div>

---

I study Computer Engineering at the **University of Bergamo** and have a
technical background in CNC machining, mechanical manufacturing and
mechatronics. I started by learning how machines and components work, then
moved through electronics, automation and microcontrollers into software
development.

That mix shapes the projects I choose: practical tools for manufacturing,
browser interfaces connected to hardware, and small experiments that help me
understand how a technology works. The repositories below are a selection,
not a list of everything on my account. I label archived and unfinished work
honestly; a prototype is not necessarily a finished or production-ready
application.

## Projects

### Manufacturing and CNC tools

- **[Machining-cycle helper](https://github.com/Laaouatni/ciclo-lavorazione-helper-calculator)** —
  a SvelteKit and TypeScript tool for exploring turning-cycle calculations,
  including exercises relevant to mechatronics studies. Its parameters are
  linked: changing one value recalculates dependent values, and related inputs
  can update one another. The project also explores a multi-file app structure,
  Tailwind light/dark themes and an installable PWA.
  [Try the app](https://laa-ciclo-lavorazione.vercel.app/).
- **[meccanicAPP](https://github.com/Laaouatni/meccanicAPP)** *(archived)* —
  an earlier collection of browser-based mechanical and CNC utilities,
  including ISO fits and tolerances, machining calculations and simple G-code
  generation.
- **[gcode.js](https://github.com/Laaouatni/gcode.js)** *(archived prototype)* —
  an early plain-JavaScript experiment with G0/G1 command objects and a
  browser-based toolpath visualizer. It is not safe or suitable for generating
  programs for real CNC machines.

### Mechatronics and connected systems

- **[Pesenti Smart Parking System](https://github.com/Laaouatni/pesentiSmartParkingSystem)** —
  a group prototype for my 2025 mechatronics final examination. It connects a
  browser camera interface that estimates parking-space occupancy from image
  pixels, a TypeScript/Node.js WebSocket relay and ESP32 firmware that controls
  servo barriers and NeoPixel indicators. The component repositories are
  [camera app](https://github.com/Laaouatni/pesentiCameraParcheggioApp),
  [WebSocket middleware](https://github.com/Laaouatni/pesentiNodeJsWsMiddleware),
  [ESP32 client](https://github.com/Laaouatni/pesentiEsp32ClientParcheggio)
  and [browser remote](https://github.com/Laaouatni/pesentiTelecomandoParcheggio).
  It is a school prototype, not a secure real-world parking or access-control
  system.
- **[Web UI to Adafruit Matrix LED Display](https://github.com/Laaouatni/WebUiToAdafruitMatrixLedDisplay)** —
  an embedded-web-interface experiment connecting a browser UI with an
  Adafruit LED matrix.

### Svelte, TypeScript and rendering experiments

- **[ESAMEjsonToMermaid](https://github.com/Laaouatni/ESAMEjsonToMermaid)** —
  a Svelte 5 and TypeScript study tool that filters school subjects, topics and
  cross-cutting themes, then renders their relationships as an interactive
  Mermaid diagram. The current data is defined in TypeScript; despite the
  repository name, it does not import a JSON file.
- **[MathViewSvelte](https://github.com/Laaouatni/MathViewSvelte)** —
  parses basic arithmetic expressions into a tree and recursively renders
  operations as rows and divisions as stacked fractions. It displays
  expression structure rather than calculating an answer.
- **[laaCAD](https://github.com/Laaouatni/laaCAD/tree/development)** —
  an unfinished SvelteKit/TypeScript drawing experiment, not a usable CAD
  program. Its most useful work is the typed geometry model, SVG rendering and
  conversion of pointer positions into SVG coordinates.
- **[laaWebComponentLibrary](https://github.com/Laaouatni/laaWebComponentLibrary)** —
  a learning experiment with browser-native Custom Elements, Shadow DOM,
  templates and reactive state, built without npm or a bundler. It is not a
  production-ready framework.
- **[Gcnc.svelte](https://github.com/Laaouatni/Gcnc.svelte/tree/development)**
  *(archived and incomplete)* — an abandoned interface idea for describing
  CNC work with a web-style syntax. The code is more useful as a record of
  experiments with Svelte transitions, animated pagination and preserving
  state between pages; it is not a working G-code engine.

### Browser interfaces and JavaScript

- **[w11CSS](https://github.com/Laaouatni/w11CSS)** — a browser-based,
  Windows 11-inspired interface built with HTML, CSS and vanilla JavaScript.
- **[afpCSS](https://github.com/Laaouatni/afpCSS)** — a personal recreation of
  my former school's website, with responsive navigation and course sections.
  It is not the school's official website.
- **[yt-clone](https://github.com/Laaouatni/yt-clone)** — an unfinished
  YouTube-inspired interface. Its most useful implementation lesson is event
  delegation: one parent click handler handles cards added to the page
  dynamically. This work connects to my
  [Stack Overflow question about listeners on generated elements](https://stackoverflow.com/questions/70454829/how-to-put-a-eventlistener-for-all-divs-generated-by-javascript).
- **Small UI studies:** [Google homepage](https://github.com/Laaouatni/Google-UI),
  [animated navigation inspired by WhatsApp](https://github.com/Laaouatni/Whatsapp-Navbar-CSS),
  [game-inspired navbar animation](https://github.com/Laaouatni/NavBar_ClashRoyale_CSS)
  and [Dock-style icon magnification](https://github.com/Laaouatni/mac-OS-nav).
  These are interface and animation exercises, not implementations of the
  products they reference.

### Developer tools and community notes

- **[CppFormatClangConfig](https://github.com/Laaouatni/CppFormatClangConfig)** —
  my standalone `.clang-format` configuration, shared alongside an answer to
  [a question about formatting C++ in VS Code](https://stackoverflow.com/questions/77942906/how-to-prettify-c-in-vs-code).
- I have also shared practical solutions on Stack Overflow, including an
  explanation of [turning a SvelteKit web app into a PWA](https://stackoverflow.com/questions/77647463/sveltekit-webapp-to-pwa-progressive-web-app-how-to-do-it-in-the-most-simple-w/77647464#77647464).

## Technologies I use

My repositories show hands-on work with **JavaScript, TypeScript, Svelte and
SvelteKit, HTML/CSS, Node.js, WebSockets, C++ and Arduino/ESP32**. Depending on
the project, I also use Tailwind CSS, Mermaid, browser APIs, PlatformIO and
GitHub Pages or Vercel. My experience is practical and project-based; not every
technology listed here represents professional or production-scale use.

I have completed freeCodeCamp certifications in Responsive Web Design,
JavaScript Algorithms and Data Structures, and Front End Development
Libraries.

## How I approach projects

- Start with a concrete task or question, then build only what is needed to
  explore it.
- Learn by tracing the mechanism—from browser events and reactive state to
  WebSocket messages and hardware behavior.
- Keep prototypes, archived work and finished tools clearly distinguished.
- Share useful discoveries when they may help someone else, including through
  Stack Overflow answers.
