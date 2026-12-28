# Tech stack guide
 
<p align="center"><img src="assets/tech-stack.png" alt="Tech stack options: common tools for each layer of a web application" width="100%"></p>
 
Each row in the picture is one layer of a typical web application. Tools in the same row solve the same problem, so you normally pick one per layer. Each section below gives the layer's role, its priority, a short comparison and our recommendation.
 
[Back to the handbook](README.md)
 
---
 
## Choosing your stack
 
| Priority | Layers |
|---|---|
| **Core** | [Frontend framework](#1-frontend-framework) · [Language](#2-language) · [Styling](#3-styling) · [Backend framework](#5-backend-framework) · [Database](#6-database) · [Authentication](#10-authentication) · [Version control](#15-version-control) · [Hosting](#9-hosting) |
| **Recommended** | [Build tool](#4-build-tool) · [Testing](#12-testing) · [CI/CD](#14-cicd) · [Design](#16-design) · [Teamwork](#17-teamwork) |
| **As needed** | [ORM](#7-orm) · [API testing](#8-api-testing) · [Cache and queues](#11-cache-and-queues) · [Containers](#13-containers) · [Payments](#19-payments) · [Email](#20-email) · [Smart tags](#18-smart-tags) |
 
Prefer tools your team already knows, or tools with mature documentation and an active community. Shipping with a familiar tool beats stalling on a "better" one.
 
---
 
## 1. Frontend framework
 
Renders the UI and manages client-side state and routing. **Priority: Core.**
 
| Tool | Notes | Docs |
|---|---|---|
| React | Largest ecosystem and job market; component model with hooks | [react.dev](https://react.dev/learn) |
| Vue | Gentle learning curve; single-file components | [vuejs.org](https://vuejs.org/guide/introduction.html) |
| Svelte | Compiles to plain JavaScript; minimal runtime and boilerplate | [svelte.dev](https://svelte.dev/tutorial) |
| Angular | Batteries-included framework (routing, forms, DI); common in enterprise | [angular.dev](https://angular.dev/) |
 
**Recommendation:** React or Vue for a first project; documentation and community support are easiest to find.
 
## 2. Language
 
**Priority: Core.**
 
| Tool | Notes | Docs |
|---|---|---|
| JavaScript | Runs natively in every browser; also server-side with Node.js | [MDN JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) |
| TypeScript | Typed superset of JavaScript; catches type errors at compile time | [typescriptlang.org](https://www.typescriptlang.org/docs/) |
| Python | Readable and widely used for backends, data and ML | [python.org](https://docs.python.org/3/tutorial/) |
 
**Recommendation:** JavaScript or TypeScript on the frontend. On the backend, use whatever your team is strongest in.
 
## 3. Styling
 
**Priority: Core** (at minimum, plain CSS).
 
| Tool | Notes | Docs |
|---|---|---|
| CSS | The baseline; Flexbox and Grid cover most layouts | [MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) |
| Tailwind | Utility-first classes applied directly in markup | [tailwindcss.com](https://tailwindcss.com/docs) |
| Sass | CSS preprocessor: variables, nesting, mixins | [sass-lang.com](https://sass-lang.com/guide/) |
 
**Recommendation:** learn plain CSS properly first. Adopt Tailwind or Sass only if it speeds the team up.
 
## 4. Build tool
 
Provides the dev server with hot reload, and bundles and minifies the app for production. **Priority: Recommended.** Modern project templates include one by default.
 
| Tool | Notes | Docs |
|---|---|---|
| Vite | Fast dev server and production builds; the default for new projects | [vite.dev](https://vite.dev/guide/) |
| Webpack | Mature and highly configurable; heavier setup | [webpack.js.org](https://webpack.js.org/concepts/) |
| esbuild | Extremely fast bundler written in Go; used inside other tools | [esbuild.github.io](https://esbuild.github.io/) |
 
**Recommendation:** Vite for any new project. Not to be confused with Vitest (see [Testing](#12-testing)).
 
## 5. Backend framework
 
Serves the API, handles business logic and talks to the database. **Priority: Core.**
 
| Tool | Notes | Docs |
|---|---|---|
| Django (Python) | Full-featured: ORM, admin panel and auth built in | [djangoproject.com](https://docs.djangoproject.com/en/stable/intro/) |
| FastAPI (Python) | Async, type-hint driven, generates OpenAPI docs automatically | [fastapi.tiangolo.com](https://fastapi.tiangolo.com/tutorial/) |
| Flask (Python) | Minimal micro-framework; add only what you need | [flask.palletsprojects.com](https://flask.palletsprojects.com/) |
| Express (Node.js) | Minimal and unopinionated; the standard for Node backends | [expressjs.com](https://expressjs.com/) |
 
**Recommendation:** match the language your team knows best. Python teams: FastAPI or Django. JavaScript teams: Express.
 
## 6. Database
 
Persists application data. **Priority: Core.**
 
| Tool | Notes | Docs |
|---|---|---|
| PostgreSQL | Relational, standards-compliant, strong feature set | [postgresql.org](https://www.postgresql.org/docs/current/tutorial.html) |
| MySQL | Relational and widely deployed, especially for web apps | [dev.mysql.com](https://dev.mysql.com/doc/) |
| SQLite | Serverless, single-file database; ideal for development and small apps | [sqlite.org](https://www.sqlite.org/docs.html) |
| MongoDB | Document store (JSON-like); flexible schema | [mongodb.com](https://www.mongodb.com/docs/) |
 
**Recommendation:** default to a relational database. PostgreSQL fits almost any project; SQLite is fine for prototypes.
 
## 7. ORM
 
Maps database tables to objects in code. **Priority: As needed.** Saves time and reduces the risk of SQL injection.
 
| Tool | Notes | Docs |
|---|---|---|
| SQLAlchemy | The standard ORM and SQL toolkit for Python | [sqlalchemy.org](https://docs.sqlalchemy.org/) |
| Prisma | Schema-first, type-safe ORM for TypeScript and JavaScript | [prisma.io](https://www.prisma.io/docs) |
| Sequelize | Mature promise-based ORM for Node.js | [sequelize.org](https://sequelize.org/) |
 
**Recommendation:** pick the ORM for your backend language. Learn the SQL it generates, too.
 
## 8. API testing
 
Send requests to the backend and inspect responses without a frontend. **Priority: As needed.** Very useful when frontend and backend are developed in parallel.
 
| Tool | Notes | Docs |
|---|---|---|
| Postman | Shareable request collections, environments and test scripts | [learning.postman.com](https://learning.postman.com/) |
| Insomnia | Lightweight REST and GraphQL client | [docs.insomnia.rest](https://docs.insomnia.rest/) |
| Swagger | Interactive OpenAPI documentation you can call from the browser | [swagger.io](https://swagger.io/docs/) |
 
**Recommendation:** if your framework generates OpenAPI docs, start with Swagger UI. Use Postman for shared collections.
 
## 9. Hosting
 
Runs the app on the internet. **Priority: Core**, unless the demo only runs locally.
 
| Tool | Notes | Docs |
|---|---|---|
| Vercel | Git-based deploys and preview URLs; optimised for frontends | [vercel.com/docs](https://vercel.com/docs) |
| Netlify | Static sites and frontends with Git-based deploys | [docs.netlify.com](https://docs.netlify.com/) |
| Cloudflare | Global edge network; static hosting plus security and caching | [developers.cloudflare.com](https://developers.cloudflare.com/pages/) |
| Render | Managed hosting for backends, workers and databases | [render.com/docs](https://render.com/docs) |
 
**Recommendation:** compare free tiers first. Frontends fit Vercel, Netlify or Cloudflare; a backend with a database needs a platform like Render.
 
## 10. Authentication
 
Sign-up, login, sessions or tokens, and password reset. **Priority: Core**, for any app with user accounts.
 
At Holberton you build authentication yourself, as part of graduating as a full-stack developer. These are the standards and libraries you build it with. Always hash passwords (for example with bcrypt or Argon2); never store them in plain text.
 
| Tool | Notes | Docs |
|---|---|---|
| JWT | Signed, stateless tokens that carry the user's identity | [jwt.io](https://jwt.io/introduction) |
| OAuth | Authorization standard behind "Sign in with Google" and similar | [oauth.net](https://oauth.net/2/) |
| OpenID | Identity layer on top of OAuth 2.0 | [openid.net](https://openid.net/developers/how-connect-works/) |
| Passport | Authentication middleware for Express | [passportjs.org](https://www.passportjs.org/docs/) |
 
**In industry:** many teams use managed providers such as Clerk, Auth0, Supabase or Firebase. Building it yourself first is how you understand what they abstract away.
 
## 11. Cache and queues
 
Fast in-memory reads, real-time updates and background jobs. **Priority: As needed.** Most early projects don't need this layer.
 
| Tool | Notes | Docs |
|---|---|---|
| Redis | In-memory data store: caching, sessions, pub/sub | [redis.io](https://redis.io/docs/latest/) |
| RabbitMQ | Message broker for task queues and background workers | [rabbitmq.com](https://www.rabbitmq.com/tutorials) |
| Kafka | Distributed event streaming at very high throughput | [kafka.apache.org](https://kafka.apache.org/documentation/) |
 
**Recommendation:** if you need one, start with Redis; it covers caching and simple real-time needs.
 
## 12. Testing
 
Automated checks that catch regressions before they reach users. **Priority: Recommended.**
 
| Tool | Notes | Docs |
|---|---|---|
| Jest | Established JavaScript test runner | [jestjs.io](https://jestjs.io/docs/getting-started) |
| Vitest | Jest-compatible API, native to Vite projects, very fast | [vitest.dev](https://vitest.dev/guide/) |
| Pytest | The standard Python test framework; fixtures and plugins | [docs.pytest.org](https://docs.pytest.org/) |
| Cypress | End-to-end tests in a real browser | [docs.cypress.io](https://docs.cypress.io/) |
 
**Recommendation:** match your stack: Vitest for Vite projects, Pytest for Python backends, Cypress for end-to-end flows.
 
## 13. Containers
 
Package the app with its dependencies so it runs identically on every machine. **Priority: As needed.** Very useful when teammates use different operating systems.
 
| Tool | Notes | Docs |
|---|---|---|
| Docker | The industry standard; Compose runs multi-service setups | [docs.docker.com](https://docs.docker.com/get-started/) |
| Podman | Daemonless, rootless, Docker-compatible CLI | [podman.io](https://podman.io/docs) |
 
**Recommendation:** Docker, for the size of its documentation and community.
 
## 14. CI/CD
 
Runs tests on every push (CI) and deploys automatically (CD). **Priority: Recommended** once more than one person pushes code.
 
| Tool | Notes | Docs |
|---|---|---|
| GitHub Actions | Built into GitHub; YAML workflows | [docs.github.com](https://docs.github.com/en/actions) |
| Jenkins | Self-hosted and highly extensible | [jenkins.io](https://www.jenkins.io/doc/) |
| CircleCI | Hosted CI with fast parallel builds | [circleci.com/docs](https://circleci.com/docs/) |
| Travis CI | One of the original hosted CI services | [docs.travis-ci.com](https://docs.travis-ci.com/) |
 
**Recommendation:** if your code is on GitHub, use GitHub Actions; there is nothing extra to set up.
 
## 15. Version control
 
Tracks every change and lets the team work on the same codebase. **Priority: Core.**
 
| Tool | Notes | Docs |
|---|---|---|
| Git | The version control system itself | [git-scm.com/book](https://git-scm.com/book/en/v2) |
| GitHub | The most widely used Git host; pull requests, Actions, Projects | [docs.github.com](https://docs.github.com/en/get-started) |
| GitLab | Git host with built-in CI/CD | [docs.gitlab.com](https://docs.gitlab.com/) |
| Bitbucket | Atlassian's Git host; integrates with Jira | [support.atlassian.com](https://support.atlassian.com/bitbucket-cloud/) |
 
**Recommendation:** Git with GitHub. See [our Git strategy](README.md#commit-our-git-strategy).
 
## 16. Design
 
Design and prototype screens before implementing them. **Priority: Recommended.** Designing first saves rework.
 
| Tool | Notes | Docs |
|---|---|---|
| Figma | Industry standard for UI design, prototyping and handoff | [help.figma.com](https://help.figma.com/) |
| Penpot | Open-source alternative to Figma | [help.penpot.app](https://help.penpot.app/) |
| Miro | Whiteboard for brainstorming, user flows and planning | [help.miro.com](https://help.miro.com/) |
 
**Recommendation:** Figma for screens, Miro for flows and brainstorming.
 
## 17. Teamwork
 
Task tracking and team communication. **Priority: Recommended.** Without one shared board, work gets lost.
 
| Tool | Notes | Docs |
|---|---|---|
| Trello | Kanban boards; quick to set up | [trello.com/guide](https://trello.com/guide) |
| Jira | Sprints, backlogs and issue tracking for software teams | [atlassian.com](https://www.atlassian.com/software/jira/guides) |
| Notion | Docs, wikis and task databases in one workspace | [notion.com/help](https://www.notion.com/help) |
| Discord | Chat, voice channels and bot integrations | [support.discord.com](https://support.discord.com/) |
 
**Recommendation:** small teams: Trello for tasks and Discord for communication. Larger teams running sprints: Jira.
 
## 18. Smart tags
 
Connect physical objects or locations to the app. **Priority: As needed**, only for products that use physical tags.
 
| Tool | Notes | Docs |
|---|---|---|
| NFC | Short-range tap (a few centimetres) to open a URL or trigger an action | [NFC on Android](https://developer.android.com/develop/connectivity/nfc) · [Web NFC (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_NFC_API) |
| Bluetooth | Proximity detection from a few metres away via beacons | [Web Bluetooth (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API) |
 
**Recommendation:** NFC when the user taps intentionally; Bluetooth when the app should detect proximity on its own.
 
## 19. Payments
 
Accept payments securely. **Priority: As needed**, once you start charging.
 
In Saudi Arabia, use a SAMA-licensed local gateway that supports **mada**, the national debit network most Saudi customers pay with. Local options include Moyasar, Tap, HyperPay and PayTabs.
 
| Tool | Notes | Docs |
|---|---|---|
| Stripe | Developer-first API and docs; check availability in your country | [docs.stripe.com](https://docs.stripe.com/) |
| PayPal | Globally recognised checkout | [developer.paypal.com](https://developer.paypal.com/docs/) |
| Adyen | Enterprise payment platform | [docs.adyen.com](https://docs.adyen.com/) |
 
## 20. Email
 
Transactional email: sign-up confirmation, password reset, receipts. **Priority: As needed**, once you have user accounts or payments.
 
| Tool | Notes | Docs |
|---|---|---|
| Resend | Modern developer-focused API | [resend.com/docs](https://resend.com/docs) |
| SendGrid | Established and built for high volume | [sendgrid.com/docs](https://www.twilio.com/docs/sendgrid) |
| Mailgun | Developer API with strong delivery analytics | [documentation.mailgun.com](https://documentation.mailgun.com/) |
| Amazon SES | Lowest cost at scale; more setup required | [aws.amazon.com/ses](https://docs.aws.amazon.com/ses/) |
 
**Recommendation:** Resend for the quickest start; Amazon SES once volume and cost matter.
 
---
 
**Never commit secrets.** API keys for authentication, payments, email and hosting belong in environment variables or a `.env` file that Git ignores, never in the codebase.
 
[Back to the handbook](README.md) · [raccon.app](https://raccon.app)
 