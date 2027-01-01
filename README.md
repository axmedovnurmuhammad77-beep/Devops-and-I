<p align="center">
  <img src="./assets/banner.png" alt="Nurmuhammad Axmedov - DevOps Banner" width="100%" />
</p>

<div align="center">
  <h1>Hi, I'm Nurmuhammad Axmedov 👋</h1>
  <a href="https://github.com/axmedovnurmuhammad77-beep">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1100&color=58A6FF&center=true&vCenter=true&width=620&lines=15-year-old+student+from+Uzbekistan;Learning+Linux%2C+Python%2C+and+DevOps;Building+my+first+DevOps+projects;One+step+closer+to+reliable+deployments" alt="Typing animation introducing Nurmuhammad and his learning journey">
  </a>

  <p align="center">
    <a href="#my-devops-learning-loop"><img src="https://img.shields.io/badge/Focus-DevOps%20%26%20CI%2FCD-238636?style=for-the-badge&logo=github&logoColor=white" alt="Focus: DevOps and CI/CD"></a>
    <a href="https://www.kernel.org/"><img src="https://img.shields.io/badge/Environment-Linux-58a6ff?style=for-the-badge&logo=linux&logoColor=white" alt="Environment: Linux"></a>
    <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Currently%20learning-Python-3572A5?style=for-the-badge&logo=python&logoColor=white" alt="Currently learning Python"></a>
  </p>
</div>

## About me

I'm a 15-year-old student from Uzbekistan, learning how software is built, tested, and deployed. I like understanding the ideas behind the commands—not just copying them—and I learn best by combining theory with hands-on practice.

Right now, **[`Devops-and-I`](https://github.com/axmedovnurmuhammad77-beep/Devops-and-I)** is my learning space for DevOps and CI/CD. I'm working toward dependable, well-tested deployments, one small project at a time.

## What I'm learning

| Area | Progress |
| --- | --- |
| 🐧 Linux & Bash | Completed Bash coursework; comfortable working in a Linux terminal (not Windows CMD). |
| 🐍 Python | In progress — 8 lessons completed, with a strong focus on theory, oral concepts, and coding practice. |
| 🇬🇧 English | Pre-Intermediate; currently around Unit 33. |
| 🛠️ DevOps & infrastructure | Exploring Git and GitHub, Docker, PostgreSQL, CI/CD pipelines, automated testing, and zero-error deployments. |

### Tools on my learning path

<p align="center">
  <a href="https://www.kernel.org/"><img src="https://img.shields.io/badge/Linux-0D1117?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux"></a>
  <a href="https://www.gnu.org/software/bash/"><img src="https://img.shields.io/badge/Bash-0D1117?style=flat-square&logo=gnubash&logoColor=4EAA25" alt="Bash"></a>
  <a href="https://git-scm.com/"><img src="https://img.shields.io/badge/Git-0D1117?style=flat-square&logo=git&logoColor=F05032" alt="Git"></a>
  <a href="https://github.com/"><img src="https://img.shields.io/badge/GitHub-0D1117?style=flat-square&logo=github&logoColor=FFFFFF" alt="GitHub"></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=3776AB" alt="Python"></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker"></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL"></a>
  <a href="https://github.com/features/actions"><img src="https://img.shields.io/badge/CI%2FCD-0D1117?style=flat-square&logo=githubactions&logoColor=2088FF" alt="CI/CD"></a>
</p>

## My DevOps learning loop

```mermaid
flowchart LR
    A[Write code] --> B[Track changes with Git]
    B --> C[Push to GitHub]
    C --> D[Run automated tests]
    D --> E{Tests pass?}
    E -- Yes --> F[Build and deploy]
    E -- Not yet --> A
    F --> G[Review and improve]
    G --> A
```

<details>
  <summary>CI/CD &amp; Docker deployment flow</summary>

```mermaid
flowchart LR
    Code[Write code] --> Push[Git push]
    Push --> Actions[GitHub Actions]
    Actions --> Tests[Automated tests]
    Tests --> Build[Docker build]
    Build --> Deploy[Deploy]
    Deploy --> Monitor[Monitor]
    Tests -. Fix failures .-> Code
```

</details>

<details>
  <summary>My daily learning roadmap</summary>

```mermaid
flowchart LR
    Linux["Linux and Bash<br/>Done"] --> Git["Git and GitHub"]
    Git --> Python["Python<br/>In Progress"]
    Python --> Containers["Docker and PostgreSQL"]
    Containers --> CICD["Full CI/CD"]
    classDef done fill:#238636,stroke:#3fb950,color:#ffffff
    classDef active fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    classDef next fill:#161b22,stroke:#30363d,color:#c9d1d9
    class Linux done
    class Python active
    class Git,Containers,CICD next
```

</details>

<details>
  <summary>Simple Git branching workflow</summary>

```mermaid
flowchart LR
    MainStart["main: stable code"] --> Merge["Merge after approval"]
    FeatureStart["feature: create branch"] --> FeatureWork["Implement and push changes"]
    FeatureWork --> PR["Open pull request"]
    PR --> Review{"Review approved?"}
    Review -->|Yes| Merge
    Review -->|Changes requested| FeatureWork
    Merge --> MainEnd["main: updated"]
```

</details>

## A little terminal time

<div align="center">
  <img src="./assets/terminal.svg" alt="Animated terminal preview showing a Git workflow on Linux" width="620">
</div>

```bash
# A small, repeatable Git workflow on Linux
git status
git add README.md
git commit -m "docs: update project notes"
git push
```

## GitHub activity

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=axmedovnurmuhammad77-beep&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&icon_color=238636&rank_icon=github" height="165" alt="GitHub profile statistics">
  <img src="https://streak-stats.demolab.com?user=axmedovnurmuhammad77-beep&hide_border=true&background=0d1117&ring=238636&fire=58a6ff&currStreakLabel=58a6ff&sideLabels=c9d1d9&dates=8b949e" height="165" alt="GitHub contribution streak">
</div>

<p align="center"><sub>If a stats, streak, badge, or typing image does not load, the service may be unavailable or blocked. The profile and project information above remains readable without external images.</sub></p>

## Beyond the terminal

When I'm taking a break from studying, I enjoy **Minecraft Java Edition** (v1.21.11, Russian interface; I play using TLauncher).

<details>
  <summary>What I'm aiming for</summary>

  - Get more confident with Linux, Bash, and Python fundamentals.
  - Practice Git and GitHub with small, understandable projects.
  - Learn how Docker, PostgreSQL, testing, and CI/CD fit together.
  - Build a careful workflow where changes are tested before deployment.
</details>

<details>
  <summary>VS Code: push this README to GitHub</summary>

  Open the repository folder in VS Code, then open **Terminal → New Terminal** and select a **Linux** terminal (for example, WSL or a Linux environment). First confirm that Git is using the expected account and that `origin` points to the right repository:

  ```bash
  # Option A: GitHub CLI authentication (if gh is installed)
  gh auth status

  # Option B: SSH authentication
  ssh -T git@github.com

  # Check the repository remote before pushing
  git remote -v
  ```

  You can also sign in to GitHub from the **Accounts** menu in VS Code and install/enable the GitHub Pull Requests and Issues extension. VS Code sign-in is useful for editor features; the terminal still needs working Git credentials or SSH authentication to push.

  If `origin` is missing, add the repository remote (use the actual owner/repository if yours differs):

  ```bash
  git remote add origin git@github.com:axmedovnurmuhammad77-beep/Devops-and-I.git
  ```

  Review `git status` first so you know what `git add .` will stage. Then run the requested workflow:

  ```bash
  git status
  git add .
  git commit -m "feat: upgrade README with animations, profile, and visuals"
  git branch -M main
  git push -u origin main
  ```

  If Git says there is nothing to commit, check `git status` and confirm these files were saved. If the remote already has commits that are not in your local branch, stop and inspect the history before deciding how to reconcile it; do not force-push.

  **Repository name note:** the screenshot text `my-first-devops#` appears to be an older or decorative label. This project is being pushed to `Devops-and-I` (without a trailing `#`); confirm the repository URL before adding `origin`.
</details>

---

<p align="center"><sub>Learning in public from Uzbekistan 🇺🇿 · Built with curiosity, practice, and patience.</sub></p>
