<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/banner-phone-dark.webp">
  <source media="(max-width: 600px)" srcset="images/banner-phone-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.webp">
  <img src="images/banner-light.webp" width="100%" alt="Ilias Pisanos, Software Engineer &amp; Technical Lead. Below the name are screens from the Client Portal, EMPOWERSDGs, Digital Wellbeing and NutriVenture.">
</picture>
</p>

I am a software engineer, full stack developer and game developer. I write code, design software architecture and lead development teams.

- **Web:** 28+ websites, online shops and digital solutions, delivered through Weberry, the business I founded in 2022
- **Games:** 9 game projects, seven of them educational games for European projects
- **Teams:** four frontend engineers at Xrysos Odigos (Yellow Pages), eight developers and artists at Falcon Feather Game Studio

Larissa, Greece · Greek and English · [LinkedIn](https://www.linkedin.com/in/ilias-pisanos/)

## Web application

<a href="https://github.com/IliasPis/client-portal"><img src="images/client-portal.webp" width="100%" alt="The overview of the Client Portal, with open requests, open tasks and key figures"></a>

**[Client Portal](https://github.com/IliasPis/client-portal)** connects a web agency with its clients: requests, tasks, services, renewals, invoices and documents. The repository contains the complete source code, which runs locally after one setup command.

- **Access rights:** each person sees only what their role allows. The server applies the same rule to lists, single pages, downloads and figures.
- **Automated checks:** 144 tests, on SQLite and on PostgreSQL, with type checks and code style in every build.
- **Documentation:** [architecture](https://github.com/IliasPis/client-portal/blob/main/docs/architecture.md), [security](https://github.com/IliasPis/client-portal/blob/main/docs/security.md) and [the main decisions with their cost](https://github.com/IliasPis/client-portal/blob/main/docs/decisions.md).

Laravel, PHP, Inertia, Vue.js, TypeScript, Tailwind CSS, PostgreSQL, Docker

## Games

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/IliasPis/praise-online-quiz"><img src="images/praise.webp" width="100%" alt="The start screen of PRAISE in Greek, with a choice of five languages"></a>
<p><b><a href="https://github.com/IliasPis/praise-online-quiz">PRAISE</a></b><br>
A two-player online quiz for schools. Turns, score and timer stay synchronised between two browsers.</p>
<p>Unity, C#, Photon PUN, Supabase, WebGL</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/IliasPis/digital-wellbeing-android"><img src="images/digital-wellbeing.webp" width="100%" alt="A conversation with a colleague in Digital Wellbeing"></a>
<p><b><a href="https://github.com/IliasPis/digital-wellbeing-android">Digital Wellbeing</a></b><br>
A first-person Android game with conversations built as behaviour trees. 1,000+ downloads on Google Play.</p>
<p>Unreal Engine 5, Blueprints, Android</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/IliasPis/empowersdgs-board-game"><img src="images/empowersdgs.webp" width="100%" alt="The board of EMPOWERSDGs with its 24 squares, the pawn and the die"></a>
<p><b><a href="https://github.com/IliasPis/empowersdgs-board-game">EMPOWERSDGs</a></b><br>
A 3D board game with a physics-based die and a camera for each side of the board.</p>
<p>Unity, C#, WebGL</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/IliasPis/revive-5-0-quiz"><img src="images/revive-5-0.webp" width="100%" alt="A question of Revive 5.0 with four answers and the remaining time"></a>
<p><b><a href="https://github.com/IliasPis/revive-5-0-quiz">Revive 5.0</a></b><br>
An online quiz on people skills, in which each player has their own language.</p>
<p>Unity, C#, Photon PUN, WebGL</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/IliasPis/nutriventure-3d-adventure"><img src="images/nutriventure.webp" width="100%" alt="The village of NutriVenture with the windmill, the greenhouse and the laboratory"></a>
<p><b><a href="https://github.com/IliasPis/nutriventure-3d-adventure">NutriVenture</a></b><br>
A 3D adventure about food, energy and climate, with a daily plan that reacts to every choice.</p>
<p>Unity, C#, Windows</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/IliasPis/com-sorting-game"><img src="images/com.webp" width="100%" alt="The sorting exercise in the park in COM, with ten objects and three bins"></a>
<p><b><a href="https://github.com/IliasPis/com-sorting-game">COM</a></b><br>
A browser game about organic waste, with a report that pupils save without an account.</p>
<p>Unity, C#, JavaScript, WebGL</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/IliasPis/yes-si-story-game"><img src="images/yes-si.webp" width="100%" alt="The marketing agency in YES-SI"></a>
<p><b><a href="https://github.com/IliasPis/yes-si-story-game">YES-SI</a></b><br>
A story game about crowdfunding for a social business, with repeatable exercises and a personal report.</p>
<p>Unity, C#, WebGL</p>
</td>
<td width="50%" valign="top">
<img src="images/final-clearance.webp" width="100%" alt="The logo of Final Clearance">
<p><b>Final Clearance</b>, in development<br>
A psychological horror game of Falcon Feather Game Studio. I created the concept and the game design, and develop the game with Blueprints.</p>
<p>Unreal Engine 5, Blueprints</p>
</td>
</tr>
</table>

The seven educational games were developed for Innovation Hive and The Hive, within projects co-funded by the European Union. Each case study describes the architecture, my contribution, the partners and the funding. The complete source code is not public, because the games were developed for these organisations and contain commercial packs that may not be passed on.

### Code samples in C#

The repositories of the six Unity games also contain a small C# library about a technical question of the game. The libraries were written for these repositories and are separate from the code of the games. They have 160 automated tests, and each one has a demo and a page about its decisions.

| Topic | Sample |
| --- | --- |
| One match on two computers, over a network that loses, repeats and swaps packets | [PRAISE](https://github.com/IliasPis/praise-online-quiz/tree/main/code-sample) |
| One quiz with a language for each player, kept in agreement through snapshots of its state | [Revive 5.0](https://github.com/IliasPis/revive-5-0-quiz/tree/main/code-sample) |
| A die that is read from its rotation, and a turn whose steps wait for each other | [EMPOWERSDGs](https://github.com/IliasPis/empowersdgs-board-game/tree/main/code-sample) |
| Missions without circular dependencies, and a puzzle solved with dynamic programming | [NutriVenture](https://github.com/IliasPis/nutriventure-3d-adventure/tree/main/code-sample) |
| One generic exercise in three forms, and a picture that is saved from the browser | [COM](https://github.com/IliasPis/com-sorting-game/tree/main/code-sample) |
| A story that is checked for dead ends, saved games and a fair shuffle | [YES-SI](https://github.com/IliasPis/yes-si-story-game/tree/main/code-sample) |

## Experience

| Period | Role |
| --- | --- |
| Since 2024 | **Founder & Lead Developer, Falcon Feather Game Studio**<br>Gameplay systems and real-time applications, with a team of eight developers and artists |
| 2024 to 2026 | **Frontend Team Leader, Xrysos Odigos (Yellow Pages)**<br>Web applications with Vue.js, Nuxt, Node.js and Nitro, with a team of four frontend engineers |
| 2023 to 2024 | **Game Developer & Full Stack Developer, Innovation Hive**<br>Serious games and learning platforms in international teams |
| 2023 to 2025 | **Indie Game Designer/Developer, Freelance**<br>Games with Unity, C# and Unreal Engine 5, including PRAISE, Revive 5.0 and EMPOWERSDGs |
| 2022 to 2026 | **Founder & Full Stack Developer, Weberry**<br>Websites, online shops and custom solutions, from the first meeting to hosting and maintenance |

## Technologies

| Area | Technologies and practices |
| --- | --- |
| **Programming languages** | TypeScript, JavaScript, PHP, C#, C++, Python, SQL |
| **Web applications** | Vue.js, Nuxt, Pinia, React, Node.js, Nitro |
| **Websites and online shops** | WordPress, WooCommerce, custom plugins, technical SEO |
| **Games** | Unreal Engine 5, Blueprints, Unity, Photon PUN, WebGL |
| **Data and operations** | MySQL, Supabase, Docker, Linux |
| **Quality** | Automated tests, code reviews, performance measurements, WCAG 2.1 AA accessibility practices |
| **Additional skill** | Orchestration of AI agents on complex projects, with human approval of every important step |
