English · [ภาษาไทย](https://github.com/nazhan0-dev/nazhan0-dev/blob/main/README.th.md)

# Hi, I'm Nashan 👋

<a href="mailto:Nashansama1234@gmail.com"><picture>  <source media="(prefers-color-scheme: dark)" srcset="img/intern-dark.svg">  <img src="img/intern-light.svg" alt="Open to internships"></picture></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/typing-role-dark.svg">
  <img src="img/typing-role-light.svg" alt="Full-stack developer and software engineer">
</picture>

I'm a 3rd-year Computer Science student at Songkhla Rajabhat University. I build web apps around problems I see in daily life, such as gold prices, prayer times and guard rosters, and I work across the whole app: the database, the API and the page people use.

Three of my projects are live today. Two others, Beacon and IT Hub, started as a workshop and a course project, and I kept building them into fuller systems. Right now I'm learning backend architecture and cloud, and I'm looking for an internship where I can work on real products with a team.

### What I can do

- **Take an app all the way to production.** GoldWatch runs on Vercel, Render and TiDB Cloud. GitHub Actions lints, tests and builds every change, then starts the whole stack with Docker Compose to check it works.
- **Build secure APIs.** Beacon keeps its JWT in an httpOnly cookie, guards against CSRF, and locks out password guessing after 5 tries. BranchFlow separates 4 roles, and each branch only sees its own data.
- **Keep data correct.** I use transactions with row locks, so two people booking at once can't overfill a shift in Beacon, and a coupon in IT Hub can't be used past its limit.
- **Work with real-time data and maps.** BranchFlow sends the driver's position to the map over Socket.IO and estimates arrival times. Beacon only allows check-in when GPS shows the guard is near the post.
- **Bring in data from many sources.** GoldWatch combines an API with prices scraped from HTML. Prayer Times imports 77 official Excel files and refuses to save if even one value is wrong.
- **Test my work.** I write unit, API and integration tests with JUnit, Testcontainers, Jest, Vitest and Node's test runner. Beacon alone has more than 200 test cases.
- **Design for the people using it.** Prayer Times works on phones and offline, in 4 languages including right-to-left Arabic, and can be used with just a keyboard.
- **Work in a team.** I built Songkhla SOS with four classmates, and AI Game Lab as a pair.

### Tech stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/toolkit-dark.svg">
  <img src="img/toolkit-light.svg" alt="Frontend: React, Next.js, TypeScript, Tailwind. Backend: Node.js, Express, Socket.IO, Java, Spring Boot, Python. Database: MySQL, TiDB Cloud, Spring Data JPA, Flyway. Deploy and DevOps: Vercel, Render, Docker, Git, GitHub Actions. Design and testing: Figma, Jira, Postman. AI tools: ChatGPT, Codex, Claude, Claude Code, Gemini, Grok">
</picture>

### Featured projects

<p><a href="https://github.com/nazhan0-dev/Branch-Flow"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-branchflow-dark.svg"><img src="img/work-branchflow-light.svg" width="100%" align="top" alt="BranchFlow: When a branch runs low, the system drafts a restock request, the warehouse approves it, and everyone can follow the truck. 4 roles: branch, warehouse, driver and executive; Live truck position on a map over Socket.IO; Suggests how to split stock when there is not enough. React, Express, MySQL, Socket.IO, Leaflet"></picture></a><a href="https://github.com/nazhan0-dev/Branch-Flow"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-branchflow-code-dark.svg"><img src="img/work-branchflow-code-light.svg" width="100%" align="top" alt="View code: BranchFlow"></picture></a></p>

<p><a href="https://gold-watch-phi.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-goldwatch-dark.svg"><img src="img/work-goldwatch-light.svg" width="100%" align="top" alt="GoldWatch: Thai and world gold prices are spread over many sites. GoldWatch puts them in one place and keeps the history. Collects prices from an API and by scraping HTML; one source failing does not stop the others; Charts from 1 day to 1 year, grouped in SQL; Still shows the last known price if the API is down. Next.js, TypeScript, Spring Boot, MySQL, Docker"></picture></a><a href="https://gold-watch-phi.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-goldwatch-web-dark.svg"><img src="img/work-goldwatch-web-light.svg" width="50%" align="top" alt="Open website: GoldWatch"></picture></a><a href="https://github.com/nazhan0-dev/Gold-Watch"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-goldwatch-code-dark.svg"><img src="img/work-goldwatch-code-light.svg" width="50%" align="top" alt="View code: GoldWatch"></picture></a></p>

<p><a href="https://prayer-times-th.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-prayer-times-dark.svg"><img src="img/work-prayer-times-light.svg" width="100%" align="top" alt="Prayer Times: Prayer times for all 77 Thai provinces and cities worldwide, in Thai, English, Malay and Arabic. Tests compare every imported time with the official Excel tables; Works offline and installs like an app; Finds your province on the device, so your location stays private in Thailand. Next.js, TypeScript, Tailwind, Vitest"></picture></a><a href="https://prayer-times-th.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-prayer-times-web-dark.svg"><img src="img/work-prayer-times-web-light.svg" width="50%" align="top" alt="Open website: Prayer Times"></picture></a><a href="https://github.com/nazhan0-dev/prayer-times-web"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-prayer-times-code-dark.svg"><img src="img/work-prayer-times-code-light.svg" width="50%" align="top" alt="View code: Prayer Times"></picture></a></p>

<p><a href="https://github.com/nazhan0-dev/Workshop-Map-Beacon"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-beacon-map-dark.svg"><img src="img/work-beacon-map-light.svg" width="100%" align="top" alt="Beacon: Started as a one-page React workshop and grew into a full security guard scheduling system. Drag guards onto a map; pins show full, short or empty posts; GPS check-in that only works within range of the post; 45 REST endpoints, with leave requests and incident reports. React, Express, MySQL, Leaflet"></picture></a><a href="https://github.com/nazhan0-dev/Workshop-Map-Beacon"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-beacon-map-code-dark.svg"><img src="img/work-beacon-map-code-light.svg" width="100%" align="top" alt="View code: Beacon"></picture></a></p>

### More projects

<p><a href="https://github.com/nazhan0-dev/ithub-fullstack-ecommerce"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ithub-dark.svg"><img src="img/work-ithub-light.svg" width="50%" align="top" alt="IT Hub: Online store with Stripe payments. I extended a course project with coupons, notifications, favourites and banner management."></picture></a><a href="https://github.com/sawarindev2005/Songkhla_SOS"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-songkhla-sos-dark.svg"><img src="img/work-songkhla-sos-light.svg" width="50%" align="top" alt="Songkhla SOS: Flood help requests, shelters and rescue team dispatch (team of 5)"></picture></a><a href="https://github.com/nazhan0-dev/ithub-fullstack-ecommerce"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ithub-code-dark.svg"><img src="img/work-ithub-code-light.svg" width="50%" align="top" alt="View code: IT Hub"></picture></a><a href="https://github.com/sawarindev2005/Songkhla_SOS"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-songkhla-sos-code-dark.svg"><img src="img/work-songkhla-sos-code-light.svg" width="50%" align="top" alt="View code: Songkhla SOS"></picture></a><a href="https://aigamelab-th.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ai-game-lab-dark.svg"><img src="img/work-ai-game-lab-light.svg" width="50%" align="top" alt="AI Game Lab: Pixel game site for a kids' AI class, built as a pair"></picture></a><a href="https://github.com/nazhan0-dev/python-algorithm-visualizers"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-algorithms-dark.svg"><img src="img/work-algorithms-light.svg" width="50%" align="top" alt="Python Algorithm Visualizers: EV route planner using Dijkstra's algorithm, plus a sorting and searching visualizer (team project)"></picture></a><a href="https://aigamelab-th.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ai-game-lab-web-dark.svg"><img src="img/work-ai-game-lab-web-light.svg" width="25%" align="top" alt="Open website: AI Game Lab"></picture></a><a href="https://github.com/sawarindev2005/ai-game-lab"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-ai-game-lab-code-dark.svg"><img src="img/work-ai-game-lab-code-light.svg" width="25%" align="top" alt="View code: AI Game Lab"></picture></a><a href="https://github.com/nazhan0-dev/python-algorithm-visualizers"><picture><source media="(prefers-color-scheme: dark)" srcset="img/work-algorithms-code-dark.svg"><img src="img/work-algorithms-code-light.svg" width="50%" align="top" alt="View code: Algorithm Visualizers"></picture></a></p>

<a href="mailto:Nashansama1234@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="img/contact-card-dark.svg"><img src="img/contact-card-light.svg" width="100%" alt="Email Nashan: Nashansama1234@gmail.com"></picture></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nazhan0-dev/nazhan0-dev/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/nazhan0-dev/nazhan0-dev/output/snake-light.svg" width="100%" alt="A snake eating through my GitHub contribution graph">
</picture>

<p align="center"><sub>Kaaba photo in Prayer Times: AishaAbdel, Wikimedia Commons, CC BY-SA 4.0</sub></p>
