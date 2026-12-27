<div align="center">

# India Post · ESG & BRSR prototypes

**Smart India Hackathon 2024 — National winning team · SIH1754**

Historical research-informed software exploring digital environmental and business-responsibility reporting.

[Project portfolio](https://github.com/sunnykumar-dev-105/sunnykumar-dev-105/blob/main/PROJECTS.md)

</div>

**From the archive to Post4Planet** · [Project website](https://post4planet.pages.dev/) · [Interactive study](https://sunnykumar-dev-105.github.io/#post) · [New implementation](https://github.com/sunnykumar-dev-105/post4planet)

The later research asks what a network should fund if every branch must retain an accessible service. It uses a fictional network to study that constraint.

## Project context

The original team worked on a digital BRSR solution for India Post. This collection preserves historical web and mobile prototypes, supporting materials and screenshots. Sunny Kumar's contribution included problem research, solution design, qualification presentation and application/AI-chatbot work; the complete hackathon solution was a team effort.

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| [BRSR dashboard](brsr_dashboard/) | Next.js · TypeScript · Firebase · Chart.js | Data management, reporting and visualization |
| [ESG Post Office](esg_post_office/) | Flutter · Dart · Firebase | Mobile utility and sustainability information capture |
| [Historical screenshots](esg_app_screenshots/) | Archived images | Historical product reference; not a live demo |

## Running the historical prototypes

For local development only, use an isolated test environment and inspect each project's dependencies and configuration first.

```sh
git clone https://github.com/sunnykumar-dev-105/mobile_computing.git
cd mobile_computing/brsr_dashboard
npm install
npm run dev
```

For the mobile prototype:

```sh
cd mobile_computing/esg_post_office
flutter pub get
```

Follow the [dashboard guide](brsr_dashboard/README.md) and [mobile guide](esg_post_office/README.md). Their original instructions may need adaptation to current runtimes. Never embed a real AI-provider credential in client-side or mobile code; use a protected server-side integration and synthetic data.

## Research and release status

These are historical prototypes, not evidence of a current government deployment or measured environmental benefits. The planned Post4Planet follow-on will have its own implementation, validation and documentation. Keep the award-winning historical work and the follow-on development separate.
