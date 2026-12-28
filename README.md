<p align="center">
  <img src="assets/banner.png" alt="Raccon" width="100%">
</p>

<h2 align="center">From Holberton to Raccon</h2>
<p align="center">The story of four Holberton students, five stages and one idea, told so you can write your own.</p>

---

## Initial commit · Before week 1

Holberton School by Tuwaiq Academy gave us more than a certificate. It gave us peers who reviewed our code at midnight, mentors who pushed us further, and graduates of earlier cohorts who shared their experiences so we could learn from them.

This repo is our way of giving back.

Our story doesn't start in week 1 of the portfolio project. It starts months earlier, in the middle of our second semester, when four of us decided to become a team. By the time the project semester began, we weren't searching for an idea anymore. We were already building it. That head start was one of our biggest advantages, and it's the first thing we'd tell you: **start early.**

If you are a Holberton student about to begin your portfolio project, read this like a Git history, branch by branch. Each branch is one stage of the project, and each commit inside it is a moment that mattered: what Holberton expects, what we decided and why, and what we learned along the way.

> **Our main lesson in one line:** the team first, then the audience, then the idea. We learned it from our mentor Abdullah's project management session ([what we took from it](#commit-the-session-that-shaped-us)), and it shaped everything that followed.

### The map: 12 weeks, 5 stages

The portfolio project runs for 12 weeks in 5 stages, with a meeting at each checkpoint. Here is what Holberton expects and when, and the branch where we tell how we handled it.

| Stage | Weeks | What's due | Our branch |
|---|---|---|---|
| 1. Team Formation and Idea Development | 1 | Team formed, at least 3 ideas discussed, one idea chosen | [Team first, then the idea](#branch-1--team-first-then-the-idea) |
| 2. Project Charter Development | 2 | Project charter reviewed | [Agreeing before building](#branch-2--agreeing-before-building) |
| 3. Technical Documentation | 3–4 | User stories, mockups, architecture and database design; then sequence diagrams, API specs, SCM/QA plans and reasons for your tech choices | [Writing it down before writing code](#branch-3--writing-it-down-before-writing-code) |
| 4. MVP Development and Execution | 5–10 | Setup and task plan, the app working end-to-end with the home page, the main feature, secondary features and integrations, then QA testing | [Building it together](#branch-4--building-it-together) |
| 5. Project Closure | 11–12 | Poster, presentation and landing page, then a final check-up | [Telling the story](#branch-5--telling-the-story) |

**Tip:** put these dates in your team calendar on day one. Every stage has a deadline, and the weeks go faster than you think.

### Our journey, as a Git history

We're developers, so we told our story the way we'd track any project: in Git. `journey` is our main branch. Each stage is a branch, each dot is a moment that mattered, and each merge is a stage done. Every branch below opens with `git checkout`, is made of commits, and closes with a merge.

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'journey', 'rotateCommitLabel': false}, 'themeVariables': {'git0':'#4333A5','git1':'#695CB7','git2':'#448266','git3':'#C6ECDB','git4':'#695CB7','git5':'#4333A5','gitBranchLabel0':'#FFFFFF','gitBranchLabel1':'#FFFFFF','gitBranchLabel2':'#FFFFFF','gitBranchLabel3':'#1B1442','gitBranchLabel4':'#FFFFFF','gitBranchLabel5':'#FFFFFF','commitLabelFontSize':'14px','commitLabelBackground':'#DCD6EE','commitLabelColor':'#1B1442','tagLabelBackground':'#C6ECDB','tagLabelColor':'#1B1442','tagLabelBorder':'#1B1442'}}}%%
gitGraph TB:
   commit id: "mid 2nd semester"
   branch team
   commit id: "mentor session: how to manage projects"
   commit id: "team formed"
   commit id: "3 ideas to mentors"
   commit id: "all accepted, chose Raccon"
   commit id: "validated at LEAP26"
   commit id: "named by survey"
   checkout journey
   merge team id: "week 1"
   branch charter
   commit id: "roles and scope"
   commit id: "how we work and decide"
   checkout journey
   merge charter id: "week 2"
   branch docs
   commit id: "user stories"
   commit id: "visual feeding to brand"
   commit id: "technical documentation"
   checkout journey
   merge docs id: "weeks 3-4"
   branch mvp
   commit id: "review pairs"
   commit id: "features into Dev"
   commit id: "QA testing"
   checkout journey
   merge mvp id: "weeks 5-10"
   branch closure
   commit id: "presentation and demo"
   commit id: "this handbook"
   checkout journey
   merge closure id: "graduated" tag: "v1.0"
```

Also inside: [our Git strategy](#commit-our-git-strategy) · [our tech stack](#commit-tech-stack-and-where-to-learn-it) · [the toolbox](#the-toolbox-resources-that-helped-us) · [release notes](#release-v10--what-wed-tell-our-day-one-selves)

### What we built

**Raccon Experiences.** A host builds a custom experience, hides smart NFC tags around a place, and players tap them with their phones to find clues, avoid traps and climb a live leaderboard. No app download needed.

- **Open Hunt:** all the tags are hidden at once, and players find them in any order.
- **Sequential:** tags are found in a set order, and each one leads to the next.

---

## Branch 1 · Team first, then the idea

```bash
git checkout -b team
```

> **Stage 1 · Week 1.** Holberton expects: your team formed, at least 3 ideas discussed, and one idea chosen.

### `commit` The session that shaped us

Before we formed our team, in the middle of our HBnB project, we joined a session by our mentor **Abdullah Aljahdali** called *How to manage projects*. He had made it for cohort 4, and it became our main guide for building the team and running the portfolio project. These are the points we took from it, in our own words.

#### A project is a team building an idea for an audience

Think of it as a pyramid. The **team** is the base, the **audience** sits on top of it, and the **idea** comes last. Get the order wrong and everything built on top becomes unstable. This is where our main lesson came from: **team first, then audience, then idea.**

#### Idea, MVP, product: know which one you're building

| Stage | What it means |
|---|---|
| **Idea** | A solution that's actually possible, to a problem that affects a real audience |
| **MVP** (Minimum Viable Product) | A proof of concept that shows your solution works |
| **Product** | A solution people would pay to use |

A project moves from idea to MVP to product over time. Building it is **managing**; once it's out, keeping it running is **maintaining**. Your portfolio project is an MVP, not a finished product.

#### Manage the idea and the team, not just the code

- **Manage the idea** by setting boundaries and defining rules: what it does, and what it doesn't.
- **Manage the team** by delegating and sharing responsibilities, so no one carries everything alone.

#### What project management covers

1. **Goal:** the problem, and your solution to it.
2. **Minimum requirements:** turn features into user stories ("As a user, I want to…").
3. **Clear scope:** decide what's in and what's out with MoSCoW (Must, Should, Could, Won't).
4. **Deliverable plan:** timeline first, then tasks, then who is responsible for each task.
5. **An approach you can follow:**
   - **Waterfall:** one stage at a time (research, design, develop, test, deploy).
   - **Agile:** feature by feature, each going through every stage.
   - **Scrum:** short sprints, each delivering a working piece.
6. **Team building:** list the expertise you need (research, design, development, testing, deployment) and make sure someone covers each.
7. **Using your resources:** time, team and budget.

#### Falling behind? Check these five things

If you're not delivering on time, one of these is usually the reason:

- The timeline isn't realistic.
- The scope is too wide.
- The tasks aren't small enough.
- Responsibilities aren't clear.
- The team is missing a skill it needs.

#### What a healthy team has

Communication, collaboration, clear roles, ownership and transparency.

### `commit` The team

It was the middle of our second semester at Holberton. The portfolio project was still months away, and most students hadn't started thinking about it. We had. Not about the idea yet, but about the people.

How we formed the team:

1. **We worked together on small things first:** Holberton tasks and initiatives in the student club.
2. **We noticed who we worked well with:** shared passion, easy communication, and the drive to keep going when things got hard.
3. **We sat down, all four of us, before committing.** Each of us introduced ourselves and shared our standards and our goals.
4. **Then we agreed, and started right away.** Our portfolio meetings began months before the project semester.

### `commit` The market

We didn't start from features. We started from the market: **which sector has a real audience, institutional support, and people willing to pay?**

The answer was tourism. It has a huge audience, and Vision 2030 puts it at the centre of Saudi Arabia's future. With a background in event management, one of us was already leaning toward events and experiences, and that pointed us in a clear direction.

### `commit` Three ideas

Holberton asks every team to bring at least three ideas to the mentors. The mentors review each one and decide whether it's accepted or rejected, and explain why. We brought three: *Clubs WhiteLabel*, one platform for university clubs; *Jeneral Pass*, press access for freelance journalists; and *Raccon*. All three were accepted. The choice was ours, and we chose Raccon.

### `commit` Why Raccon

It started with a social media post: someone had turned their home into a mini scavenger hunt using NFC chips. NFC, a technology usually limited to payment cards, key cards and digital business cards, could power a whole experience. It served tourism, it fit Vision 2030, and it would test everything Holberton expects from a full app working end-to-end: a main feature, secondary features and third-party integrations. It would also push us to learn a new frontend framework.

### `commit` Validated at LEAP26

We took it to LEAP26. We talked to entrepreneurs, investors and event managers, and ran a survey. Players were excited about NFC. Pricing was the main concern. One suggestion, AI help for writing clues, later became a real feature.

### `commit` The name

There was one thing our project didn't have yet: a name. So we ran a survey. It listed every name our team had suggested, plus an "other" option, so people could pick one of our choices or suggest a name they thought suited the project better, and explain why. **Raccon** received the most votes and became the project name.

By the first week of the project semester, we weren't still searching for an idea. We were already building.

**What we learned**

- **Team first, then audience, then idea.** A good idea with the wrong team dies in week three. A strong team can fix a weak idea, or find a better one.
- **Test the teamwork before you commit.** No student club? Study sessions or a small project outside the bootcamp work just as well.
- **Start from the market, not the app.** Pick a sector with an audience, support and people who pay, then find the idea inside it.
- **Bring ideas you'd be happy to build.** Mentors may accept all of them, and then the decision is yours. If you only half-believe in an idea, don't put it on the list.
- **Validate outside the classroom.** One afternoon at an event taught us more about pricing than a week of guessing.

**Checkpoint:** before choosing an idea, answer three questions: who is on our team and what are they great at, which sector has an audience and people willing to pay, and what do those people want? If you can't answer all three, you're not ready to pick the idea.

```bash
git commit -m "team first, then audience, then idea"
git checkout journey && git merge team   # Week 1 done
```

---

## Branch 2 · Agreeing before building

```bash
git checkout -b charter
```

> **Stage 2 · Week 2.** Holberton expects: your project charter, reviewed in a meeting with staff.

With the idea chosen, it was tempting to open the code editor. We didn't. First we had to agree on what we were building, what we were *not* building, and who owned what. That agreement is the charter.

### `commit` Who did what

Each of us contributed across the whole project, but each had one primary role, so every part had a clear owner:

| Role | Main area | What it meant in practice |
|---|---|---|
| **Tech lead** | DevOps · Full-stack | Architecture, backend and holding the whole system together |
| **Frontend lead** | Frontend · Solution architecture | The pages users touch, like the store, profile and customization |
| **Product lead** | Frontend · Product | User experience, design, brand, pricing and the pitch |
| **QA lead** | Backend | Quality and delivery: stand-ups, the board, GitHub branches and testing |

Roles evolved during the project as each person's strengths became clear.

### `commit` Saying no, on purpose

One of our very first ideas was ready-to-play packs: experiences you could buy and play straight away. We moved it to the post-MVP backlog. For the MVP we focused on custom-made experiences with Open Hunt and Sequential modes, so we could do one thing well.

### `commit` What our charter covered

Use this as a checklist for yours:

1. **Objectives:** ours were a beta platform launch and acquiring our first customers.
2. **Stakeholders and roles:** inside the team and outside it (users, mentors, partners).
3. **Scope:** prioritised with MoSCoW (Must, Should, Could, Won't), plus clear in-scope and out-of-scope lists.
4. **Risks:** product risks and development risks, rated on a likelihood × impact matrix.
5. **Roadmap:** phases, key milestones and a Gantt chart.

### `commit` How we agreed to work

The charter wasn't only about the product. It was also about us: how we would meet, talk and decide.

**Every day started with a team meeting,** in person at Holberton, or in a Discord voice channel when remote. We went through three things in order:

1. **Holberton requirements:** what the current stage asks for, and whether we're on track.
2. **Mentor feedback:** what our mentors said, and how we'll act on it.
3. **What we learned:** each person's research and self-learning since the last meeting, so knowledge didn't stay with one person.

**The meeting ended with a 15-minute stand-up.** Each of us answered:

- **Done:** what did I finish?
- **To do:** what will I work on next?
- **On hold:** what's blocking me, and who can help?

**Big decisions never happened on the spot.** We used a two-day process:

1. **Day 1, discuss:** we raised the decision and talked it through, so everyone understood the question.
2. **Overnight, research:** each of us researched on our own and came back with evidence and an argument.
3. **Day 2, argue:** each person presented their research and argument, and we discussed them openly.
4. **Then vote:** only after every argument was heard did we vote. Once decided, everyone backed the decision, even those who voted the other way.

**Our workflow tools.** These are separate from the [tech stack](#commit-tech-stack-and-where-to-learn-it): they're how we worked as a team, not what we built the product with.

<p align="center"><img src="assets/workflow-tools.png" alt="Our workflow tools: Discord for daily meetings, chat and merge alerts; Trello as one board for who is on what; GitHub for code, pull requests and reviews; Figma for design and the design system; Miro for brainstorming and flowcharts; Tally for surveys and their results; Google Sheets for evaluation matrices" width="100%"></p>

**What we learned**

- **Discuss first, then commit.** Talking through requirements, feedback and research before the stand-up meant everyone's "to do" matched what the project actually needed that day.
- **Sleep on big decisions.** A night of research turns opinions into arguments, and the vote gets much easier.
- **Your "out of scope" list protects your deadline.** Write it as carefully as your "in scope" list.

```bash
git commit -m "agree on how you work, not just what you build"
git checkout journey && git merge charter   # Week 2 done
```

---

## Branch 3 · Writing it down before writing code

```bash
git checkout -b docs
```

> **Stage 3 · Weeks 3–4.** Holberton expects:
> - **Week 3:** user stories, mockups, architecture and database design.
> - **Week 4:** sequence diagrams, API specs, SCM and QA plans, and the reasons behind your tech choices.

Teams often rush this stage. Every hour spent here saved us days during implementation.

### `commit` Starting from the people who use it

We wrote our user stories first, organised by who performs each action, so every screen and feature traced back to a real need:

| Role | What their stories cover |
|---|---|
| **Owner** | Registering, buying and claiming NFC packages, customizing tags, managing experiences |
| **Player** | Scanning tags, discovering content, earning points, hitting traps, the leaderboard |
| **Admin** | Preparing the physical packages: programming and locking each tag |

Each story had a priority and **acceptance criteria**, written as clear scenarios (Given / When / Then), so "done" meant the same thing to everyone.

### `commit` Finding our look

Our brand didn't start in Figma. It started with **visual feeding (تغذية بصرية)**.

We searched Dribbble, Behance and Pinterest using keywords from our idea (adventure, treasure hunt, exploration, games, NFC) and saved everything that caught our eye. Then we went through the saved boards together and noticed what kept coming back: colours, shapes, moods, illustration styles.

From those patterns we built our own identity: our colour palette, the Thmanyah font family for Arabic and English, and our logo. Inspiration was the starting point; copying was never the goal. We turned the brand into a design system, with colours, fonts and buttons as reusable tokens, and designed every core screen for mobile and laptop before writing any code.

### `commit` What our technical documentation included

Use this as a checklist for yours:

1. User stories with acceptance criteria, and Figma mockups for each
2. System architecture diagram
3. High-level class diagram
4. Database diagram (ERD)
5. Sequence diagrams for the main flows (register, scan a tag, customize a tag, choose a trap)
6. API documentation
7. Source control and QA plan (see [our Git strategy](#commit-our-git-strategy))

**What we learned**

- **User stories before screens.** Writing them first stops you designing things nobody needs.
- **Inspiration, then identity.** Collect widely, look for patterns, then make something that's yours.
- **Documentation is a map for the whole team,** not homework for the mentors.

```bash
git commit -m "write it down before you write code"
git checkout journey && git merge docs   # Weeks 3–4 done
```

---

## Branch 4 · Building it together

```bash
git checkout -b mvp
```

> **Stage 4 · Weeks 5–10.** Holberton checks your progress every week:
>
> | Week | Milestone |
> |---|---|
> | 5 | Project setup, timeline and task planning |
> | 6 | The app working end-to-end, home page done |
> | 7 | 50% of your main feature |
> | 8 | 100% of your main feature |
> | 9 | Secondary features and third-party integrations |
> | 10 | QA testing and optional features |

Six weeks, four people, one codebase. The plan was clear. The challenge was working at the same time without breaking each other's work.

### `commit` Our rhythm

**Every day started the same way:** the team meeting and stand-up from [Branch 2](#commit-how-we-agreed-to-work). By the end of it, everyone knew what they were building and who to ask for help.

```mermaid
flowchart TD
    A["<b>1 · Plan the day</b><br/>Team meeting, then stand-up"] --> B["<b>2 · Build</b><br/>New branch from Dev, code, commit"]
    B --> C["<b>3 · Hand over</b><br/>Pull request into Dev,<br/>send the branch name to your partner"]
    C --> D["<b>4 · Review</b><br/>Partner reviews the code<br/>and tests the feature"]
    D -.->|changes needed| B
    D -->|approved| E["<b>5 · Merge</b><br/>Your partner merges it into Dev"]
    E --> F["<b>6 · Sync</b><br/>Discord announces the merge,<br/>everyone pulls Dev"]
    F -.->|next feature| B

    classDef meet fill:#C6ECDB,stroke:#1B1442,color:#1B1442
    classDef work fill:#DCD6EE,stroke:#4333A5,color:#1B1442
    classDef review fill:#695CB7,stroke:#1B1442,color:#FFFFFF
    classDef sync fill:#4333A5,stroke:#1B1442,color:#FFFFFF
    class A meet
    class B,C work
    class D,E review
    class F sync
```

**How our code moved:**

- **One feature, one branch.** Every feature or fix got its own branch.
- **Everything lived in `Dev`.** From the first day of Stage 4 to the last, all our work went into `Dev`. We were in development, not production, so `main` was kept for the version that goes live.
- **Nothing entered `Dev` without a review.**

**How we reviewed:**

| | Frontend pair | Backend pair |
|---|---|---|
| **Who reviews whom** | The two frontend members review each other's pull requests | The two backend members review each other the same way |
| **Who merges into `Dev`** | The partner who reviewed and approved it | The partner who reviewed and approved it |

You never merge your own code. The teammate who reviewed and approved it is the one who merges it, so every change in `Dev` has been checked by a second person, and `Dev` stayed stable.

**Two habits that made teamwork smoother:**

- **Docker for everyone.** The project ran in the same containers on every laptop. Code that worked for one of us worked for all of us, and setup took one command instead of a day.
- **Design first, then build.** Every screen was designed and agreed on in Figma before anyone wrote frontend code, so we all built toward the same picture instead of guessing.

### `commit` Our Git strategy

One of us presented our Git strategy to the team, and we discussed it and agreed on it together before anyone wrote code. We kept it simple so four people could work at the same time without breaking each other's work.

**Branches**

| Branch | What it's for | Rules |
|---|---|---|
| `main` | Production: the version that goes live | Protected, no direct commits. We didn't merge into it during Stage 4, because we were still in development |
| `Dev` | Development: where every feature comes together and gets tested | Our home for all of Stage 4. Changes arrive only through reviewed pull requests |
| Feature and fix branches | One task each, for example `feat/cart`, `feat/profile-page`, `fix/navbar-mobile` | Created from the latest `Dev`, merged back by pull request, then deleted |
| Emergency fix branches | Critical bugs in the stable version | Created from `main`, then synced back to `Dev` so both stay consistent |

```mermaid
%%{init: {'gitGraph': {'rotateCommitLabel': false}, 'themeVariables': {'git0':'#C6ECDB','git1':'#4333A5','git2':'#448266','git3':'#695CB7','gitBranchLabel0':'#1B1442','gitBranchLabel1':'#FFFFFF','gitBranchLabel2':'#FFFFFF','gitBranchLabel3':'#FFFFFF','commitLabelFontSize':'14px','commitLabelBackground':'#DCD6EE','commitLabelColor':'#1B1442'}}}%%
gitGraph TB:
   commit id: "start"
   branch Dev
   checkout Dev
   commit id: "setup"
   branch feat/cart
   checkout feat/cart
   commit id: "feat: cart list"
   commit id: "fix: cart layout"
   checkout Dev
   merge feat/cart
   branch feat/profile
   checkout feat/profile
   commit id: "feat: profile page"
   checkout Dev
   merge feat/profile
   commit id: "Discord: Dev updated"
```

All of Stage 4 happened on `Dev` and its feature branches. `main` waits for production.

**Our daily flow**

1. **Start from the latest `Dev`:** switch to `Dev` and pull, so you build on everyone's newest work.
2. **Create your branch:** one branch per feature, named after what it does.
3. **Commit small and often,** with a clear message (see below).
4. **Watch Discord, then pull.** Every time something is merged into `Dev`, an automatic notification posts in our Discord channel. That's the signal to pull `Dev` into your branch, so you're never working on an old version and conflicts stay small.
5. **Open a pull request into `Dev`.** Automated checks (linting and tests) must pass first.
6. **Tell your review partner.** When you finish a feature, message your teammate with the branch name, so they know it's ready.
7. **Review, test, merge.** Your partner reviews the code and tests the feature on their own machine. Once they approve it, they squash-merge it into `Dev` and delete the branch. You never merge your own code. Discord announces the merge, and the cycle starts again.

```bash
git checkout Dev
git pull origin Dev
git checkout -b feat/cart
# work, then:
git add .
git commit -m "feat(cart): add item quantity selector"
git pull origin Dev          # stay in sync
git push origin feat/cart    # then open a pull request into Dev
```

**Our commit messages**

We followed the [Conventional Commits](https://www.conventionalcommits.org/) style: a type, an optional scope in brackets for the part of the app, then a short description. For example:

| Type | When to use it | Example |
|---|---|---|
| `feat` | A new feature | `feat(cart): add item quantity selector` |
| `fix` | A bug fix | `fix(profile): show the saved photo after refresh` |
| `refactor` | Restructuring code without changing behaviour | `refactor(home): split the page into smaller components` |
| `test` | Adding or updating tests | `test(cart): cover the empty cart state` |
| `style` | Visual changes, no logic | `style(navbar): align icons on mobile` |
| `docs` | Documentation | `docs: add setup steps to the README` |
| `chore` | Setup, dependencies and configuration | `chore: update dependencies` |

The scope tells everyone where the change happened at a glance, like `cart`, `profile`, `home` or `navbar`.

### `commit` Tech stack, and where to learn it

<p align="center"><img src="assets/tech-stack.png" alt="Tech stack options: common tools for each layer of a web application, from frontend frameworks and databases to hosting, payments and email" width="100%"></p>

Each row is one layer of a web application, and the tools in a row are interchangeable. Not every project needs every layer, and team tools like Trello or Figma are covered separately under [workflow tools](#commit-how-we-agreed-to-work). The [tech stack guide](TECH-STACK.md) covers each layer's priority, a comparison of the tools and our recommendation.

**What we learned**

- **Small pull requests get reviewed faster** and break less.
- **Pair your reviewers.** When everyone reviews everything, nobody really owns it. A fixed partner who knows that part of the code reviews faster and catches more.
- **The reviewer merges, never the author.** Every change in `Dev` has been seen by two people.
- **Let a bot tell you when to pull.** An automatic Discord message on every merge into `Dev` meant nobody had to remember, and nobody worked on an old version for long.
- **Hand over with the branch name.** A quick message saying "it's ready, here's the branch" gets your review done the same day.
- **Stay in `Dev` while you're building.** Keep `main` for production, and merge into it only when you're ready to go live.
- **Never commit secrets.** Keys stay in environment files that Git ignores.
- **Test on real phones,** and let someone outside the team try it while you watch where they get stuck.

```bash
git commit -m "one feature, one branch, one review partner"
git checkout journey && git merge mvp   # Weeks 5–10 done
```

---

## Branch 5 · Telling the story

```bash
git checkout -b closure
```

> **Stage 5 · Weeks 11–12.** Holberton expects: a poster, a presentation and a landing page, then a final check-up on the project.

After weeks of building, the last stage asked a different question: can you explain what you built, and why it matters?

### `commit` The presentation

In our final presentation we didn't just list features. We told the story of the journey: the problem, who it's for, what we built, the tools we used and why, and what we learned. We showed the product working live, and kept a recorded demo as a backup, just in case.

### `commit` Sharing it

Then we shared it beyond the classroom: LinkedIn posts, a Raccon sticker pack for our cohort, and this handbook. And we sat down together for a retrospective: what worked, what didn't, and what we'd change.

### `commit` The Mentors folder

One habit made this stage much easier: **our Mentors folder.** From the first week, we kept a `Mentors/` folder in our repo with one report per stage, plus a `Paper/` folder for diagrams, the technical documentation and the source control and QA plan. Mentors always knew where to find our latest work, and when it was time to present, everything was already written down.

**What we learned**

- **Tell the journey, not just the features.** A narrative is easier to follow than a feature list.
- **Always have a backup demo.** Live demos fail at the worst moment.
- **Document as you go.** Screenshots, decisions and lessons are hard to remember in the last week, and your presentation needs them.

```bash
git commit -m "tell the journey, not just the features"
git checkout journey && git merge closure   # Weeks 11–12 done
```

---

## Release v1.0 · What we'd tell our day-one selves

If we could go back to the middle of our second semester, this is what we'd say:

1. **Find your team before you find your idea,** and start earlier than you think you need to.
2. **Start from a market** with a real audience and people willing to pay.
3. **Agree on how you'll work,** not just what you'll build.
4. **Lock your core screens early,** so the frontend isn't rebuilding late in the project.
5. **Document as you go.** It makes stage reports, mentor reviews and the final presentation far easier.

```bash
git tag v1.0 -m "graduated"
```

Raccon started as a question about a sector. It became a product, a brand and a team we're proud of.

### What's next: from project to startup

Graduation isn't the end of Raccon. It's the start of our startup journey. We asked our mentor Abdullah for guidance, and he built us a workshop called *How to startup?*: a practical guide for founders in Saudi Arabia. These are the points we took from it, in our own words:

1. **Agree on ownership before anything else.** Compare what each founder brings (time, responsibility and risk), then write down the percentages, voting rights and what happens if someone leaves.
2. **Earn your shares over time (vesting).** A common setup is four years with a one-year "cliff", so a founder who leaves early doesn't walk away with a big stake.
3. **Understand how early funding works.** A SAFE gives you investor money now in exchange for shares later, at a future priced round.
4. **Expect dilution.** Every new investor or round makes each founder's percentage smaller. Plan for it instead of being surprised.
5. **Save equity for your future team.** Set aside a pool for future hires before raising outside money.
6. **Turn the project into a company step by step:** prove demand with a paid pilot and see if customers come back, sign a founder agreement, then register the company.
7. **Pick the right Saudi legal form and activity.** Choose between a sole proprietorship, a limited liability company and a simplified joint-stock company, and register the activity that matches what customers pay you for. Payment services need a licence from the Saudi Central Bank.
8. **Find investors who match your stage and market,** from angel networks to early-stage venture capital firms.
9. **Make your pitch concrete:** what the product does, the evidence it's working, and what the money will achieve. Your first email to an investor should give them one clear reason to reply.

**Have mentors? Ask them.** Most of the best lessons in this handbook came from ours. If you're planning to turn your project into a startup, ask your mentors for guidance early, like we did.

**Raccon v1.0, released. Your turn:**

```bash
git checkout -b your-story
```

---

## The toolbox: resources that helped us

**From our mentors**
- **How to manage projects,** by mentor Abdullah: our main source for building the team and the project. It's where we learned "team, then audience, then idea". Key points: [The session that shaped us](#commit-the-session-that-shaped-us). He made it for cohort 4; we joined his session in the middle of our HBnB project and used it from then on.
- **How to startup,** by mentor Abdullah: a founder workshop he built for us for life after graduation. Key points: [What's next](#whats-next-from-project-to-startup).
- **3rd Semester guide,** by mentor Rakan: our guide to the portfolio project semester.

Ask your own mentors for their material. Most of the best resources we used were made by them.

**Inspiration (visual feeding)**
- [Dribbble](https://dribbble.com/) · [Behance](https://www.behance.net/) · [Pinterest](https://www.pinterest.com/): search keywords from your idea and save what inspires you

**Planning and product**
- [roadmap.sh](https://roadmap.sh/): learning paths for frontend, backend and DevOps
- [User stories (Atlassian)](https://www.atlassian.com/agile/project-management/user-stories): how to write them, with examples
- [Scrum Guide](https://scrumguides.org/scrum-guide.html): the short official guide to sprints and stand-ups

**Design**
- [Laws of UX](https://lawsofux.com/): quick rules for interfaces people understand
- [Refactoring UI](https://www.refactoringui.com/): practical design tips for developers (paid book, free tips on their site)
- [WCAG quick reference](https://www.w3.org/WAI/WCAG22/quickref/): accessibility checklist

**Learning a new framework**
- [Scrimba](https://scrimba.com/): interactive courses where you code inside the video. It's how we learned the frameworks that were new to us

**Frontend**
- [Thinking in React](https://react.dev/learn/thinking-in-react): how to split a page into components
- [Flexbox guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) and [Grid guide](https://css-tricks.com/snippets/css/complete-guide-grid/)

**Backend and security**
- [OWASP Top 10](https://owasp.org/www-project-top-ten/): the most common web security mistakes

**Git and collaboration**
- [Conventional Commits](https://www.conventionalcommits.org/): clear commit messages the whole team can read
- [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow): branches and pull requests, step by step
- [Learn Git Branching](https://learngitbranching.js.org/): an interactive game to practise branching and merging
- [SAFCSP Git and GitHub](https://github.com/SAFCSP-Team/git-github): our main source for learning Git and GitHub

**Tools and tech:** see the [tech stack guide](TECH-STACK.md).

---

## Thank you

To our mentors, to the Holberton and Tuwaiq Academy team, and to every Holberton student who helped us debug, review or simply cheered us on. This is for you.

## Authors

**Raccon team**

- Osama Alhamdan · [t8pr](https://github.com/t8pr)
- Abdulrahman Alsalhi · [ARAlsalhi](https://github.com/ARAlsalhi)
- Eman Hamdan · [iEmanHamdan](https://github.com/iEmanHamdan)
- Ghaida Alsabti · [Ghaaidda](https://github.com/Ghaaidda)

<p align="center">
  <a href="https://raccon.app"><b>raccon.app</b></a> · info@raccon.app<br>
  <sub>Made in Saudi Arabia · صُنع في السعودية</sub>
</p>
