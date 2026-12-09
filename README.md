```text
everardo@torres:~$ ./hack --target github-profile
[ok] loading field manual · vol. 05 / 2026 …

 _____                          _         _____
| ____|_   _____ _ __ __ _ _ __| | ___   |_   _|__  _ __ _ __ ___  ___
|  _| \ \ / / _ \ '__/ _` | '__| |/ _ \    | |/ _ \| '__| '__/ _ \/ __|
| |___ \ V /  __/ | | (_| | |  | | (_) |   | | (_) | |  | | |  __/\__ \
|_____| \_/ \___|_|  \__,_|_|  |_|\___/    |_|\___/|_|  |_|  \___||___/

[ok] identity ... devops engineer · first devops hire · zapopan, mx
[ok] uptime .... 3+ years in production · full stack → devops
[!!] warning ... message brokers ❤
```

<div align="center">

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=20&pause=1200&color=00FF41&center=true&vCenter=true&width=620&height=44&lines=%24+whoami+%E2%86%92+DevOps+engineer%2C+ex+full-stack;terraform+plan+%E2%86%92+PR+%E2%86%92+apply;message+brokers+%E2%9D%A4+%C2%B7+deep+queues;son+carreras%2C+no+carreritas." alt="typing" />

<img src="https://img.shields.io/badge/STATUS-SHIPPING-00ff41?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/COFFEE-STRONG-ff2b2b?style=flat-square&labelColor=0d1117" />
<img src="https://img.shields.io/badge/MODE-BUILD--IN--PUBLIC-c9d1d9?style=flat-square&labelColor=0d1117" />

**DATE** 2026.12 · **BASE** Zapopan, MX 🇲🇽 · **WEATHER** cloudy · strong coffee ☕

<kbd><a href="https://everardotorres.com">main_site ↗</a></kbd> · <kbd><a href="https://eversuelo.github.io">lab ↗</a></kbd> · <kbd><a href="https://eversuelo.github.io/build/everardo_torres_cv_en.pdf">cv_en</a></kbd> · <kbd><a href="https://eversuelo.github.io/build/everardo_torres_cv_es.pdf">cv_es</a></kbd> · <kbd><a href="https://linkedin.com/in/everardotorres">linkedin</a></kbd>

</div>

```text
✕ AZURE·AKS ✕ TERRAFORM plan→PR→apply ✕ DATADOG ✕ CLOUDFLARE ✕ IBM MQ ✕ RABBITMQ ✕ message brokers ❤ ✕ TYPESCRIPT ✕ FEATHERSJS ✕ MONGO·POSTGRES·REDIS ✕ ADRs ✕
```

> [!WARNING]
> This profile contains excessive queues, maintenance windows and strong opinions about rollbacks. Proceed at your own risk.

<br>

### `§1 :: $ cat about.md`

<!-- profile-data:start:idcard -->
```text
✦ ID CARD ──────────────────────────────────────────
 name    José Everardo Torres Orozco
 role    DevOps Engineer (first DevOps hire)
 path    Full Stack → DevOps · 3+ yrs in production
 now     Customs City Platform + AtmosphereCraft + thesis
 study   B.Sc. in Computer Engineering · UMSNH
 langs   ES native · EN B2
 fuel    strong coffee, obviously
────────────────────────────────────────────────────
```
<!-- profile-data:end:idcard -->

I run the infrastructure of a **production B2B SaaS** that files with U.S. customs: **Azure / AKS**, **Terraform**, **Cloudflare**, and the message brokers in between (**IBM MQ, RabbitMQ**). I got there the long way — two years as a **full stack developer** on the same platform (**Node.js / TypeScript**, MongoDB, PostgreSQL, Redis) before becoming the company's **first DevOps engineer**.

That background is the point: I've written the services I now operate. I've shipped pipelines that move **CSV / XLSX / EDI** between systems, debugged message-flow failures end to end, and rehearsed risky changes in a lab before touching production. On the side I'm finishing my undergraduate thesis, a **model-agnostic agentic harness** (memory, ADRs, MCP), following **Design Science Research**.

```text
$ cat ~/.ops/principles
01  infra changes are pull requests     terraform plan → review → apply
02  decisions get an ADR                the why outlives the code
03  rehearse before prod                lab first, maintenance window second
04  migrations are ledgers              inventory → backup → update → verify → rollback
05  E2E before touching shared code     no test, no touch
```

<br>

### `§2 :: $ less stack.txt`

**// CLOUD & INFRASTRUCTURE**

![Azure · AKS · ACR](https://img.shields.io/badge/Azure_%C2%B7_AKS_%C2%B7_ACR-0d1117?style=flat-square)
![Kubernetes](https://img.shields.io/badge/Kubernetes-0d1117?style=flat-square&logo=kubernetes&logoColor=00ff41)
![Terraform](https://img.shields.io/badge/Terraform-0d1117?style=flat-square&logo=terraform&logoColor=00ff41)
![Docker · Swarm](https://img.shields.io/badge/Docker_%C2%B7_Swarm-0d1117?style=flat-square&logo=docker&logoColor=00ff41)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0d1117?style=flat-square&logo=githubactions&logoColor=00ff41)
![Cloudflare DNS · WAF](https://img.shields.io/badge/Cloudflare_DNS_%C2%B7_WAF-0d1117?style=flat-square&logo=cloudflare&logoColor=00ff41)
![Traefik](https://img.shields.io/badge/Traefik-0d1117?style=flat-square&logo=traefikproxy&logoColor=00ff41)
![Dokploy](https://img.shields.io/badge/Dokploy-0d1117?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-0d1117?style=flat-square&logo=linux&logoColor=00ff41)

**// OBSERVABILITY**

![Datadog APM · Logs · NDM](https://img.shields.io/badge/Datadog_APM_%C2%B7_Logs_%C2%B7_NDM-0d1117?style=flat-square&logo=datadog&logoColor=00ff41)
![Prometheus](https://img.shields.io/badge/Prometheus-0d1117?style=flat-square&logo=prometheus&logoColor=00ff41)
![Grafana](https://img.shields.io/badge/Grafana-0d1117?style=flat-square&logo=grafana&logoColor=00ff41)
![Structured logging](https://img.shields.io/badge/Structured_logging-0d1117?style=flat-square)

**// DATA & MESSAGING**

![MongoDB Atlas](https://img.shields.io/badge/MongoDB_Atlas-0d1117?style=flat-square&logo=mongodb&logoColor=00ff41)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0d1117?style=flat-square&logo=postgresql&logoColor=00ff41)
![Redis](https://img.shields.io/badge/Redis-0d1117?style=flat-square&logo=redis&logoColor=00ff41)
![BullMQ](https://img.shields.io/badge/BullMQ-0d1117?style=flat-square&logo=redis&logoColor=00ff41)
![IBM MQ](https://img.shields.io/badge/IBM_MQ-0d1117?style=flat-square)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-0d1117?style=flat-square&logo=rabbitmq&logoColor=00ff41)
![MQTT · EMQX](https://img.shields.io/badge/MQTT_%C2%B7_EMQX-0d1117?style=flat-square&logo=mqtt&logoColor=00ff41)
![n8n](https://img.shields.io/badge/n8n-0d1117?style=flat-square&logo=n8n&logoColor=00ff41)

**// APPLICATION** <sub>— where I came from, and still write</sub>

![TypeScript](https://img.shields.io/badge/TypeScript-0d1117?style=flat-square&logo=typescript&logoColor=00ff41)
![Node.js](https://img.shields.io/badge/Node.js-0d1117?style=flat-square&logo=nodedotjs&logoColor=00ff41)
![FeathersJS](https://img.shields.io/badge/FeathersJS-0d1117?style=flat-square)
![NestJS](https://img.shields.io/badge/NestJS-0d1117?style=flat-square&logo=nestjs&logoColor=00ff41)
![Next.js](https://img.shields.io/badge/Next.js-0d1117?style=flat-square&logo=nextdotjs&logoColor=00ff41)
![React](https://img.shields.io/badge/React-0d1117?style=flat-square&logo=react&logoColor=00ff41)
![Vue.js](https://img.shields.io/badge/Vue.js-0d1117?style=flat-square&logo=vuedotjs&logoColor=00ff41)
![Laravel](https://img.shields.io/badge/Laravel-0d1117?style=flat-square&logo=laravel&logoColor=00ff41)
![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=00ff41)
![Bash](https://img.shields.io/badge/Bash-0d1117?style=flat-square&logo=gnubash&logoColor=00ff41)

**// PRACTICES**

![ADRs](https://img.shields.io/badge/ADRs-0d1117?style=flat-square)
![Clean Arch · DDD · TDD](https://img.shields.io/badge/Clean_Arch_%C2%B7_DDD_%C2%B7_TDD-0d1117?style=flat-square)
![Reversible migrations](https://img.shields.io/badge/Reversible_migrations-0d1117?style=flat-square)
![Compliance evidence · SCF](https://img.shields.io/badge/Compliance_evidence_%C2%B7_SCF-0d1117?style=flat-square)
![MFA · Auth0](https://img.shields.io/badge/MFA_%C2%B7_Auth0-0d1117?style=flat-square&logo=auth0&logoColor=00ff41)
![Endpoint patching](https://img.shields.io/badge/Endpoint_patching-0d1117?style=flat-square)

```text
$ cat learning.txt   # never enough time
C# / .NET                 enterprise backend          → eversuelo/learning-c-sharp
cloud-native networking   labs: netns · tc netem · IOS → eversuelo/devops-docs
mobile                    React Native · Flutter
game engines              architecture · Unity/Unreal
```

<br>

### `§3 :: $ tail -f experience.log`

<!-- profile-data:start:experience -->
```text
[2024-04 → now    ]  Customs City Platform · Remote contractor · company based in Toronto, Canada
                     Full Stack Developer → DevOps Engineer (first DevOps hire)
                     Multi-tenant customs brokerage SaaS on Azure/AKS filing with U.S. CBP…
                     > Operate the platform infrastructure: Azure (VMs, AKS, ACR, Storage),…
                     > Technical owner of the company's Datadog evaluation (Infrastructure,…
                     > Executed Azure Storage access-key rotation and public-access…

[2022-01 → now    ]  AtmosphereCraft · Own brand · multiple clients, Mexico, remote
                     Freelance Full Stack Developer
                     My own freelance brand.
                     > Schoolar / IECP — my own multi-tenant school-management SaaS, in…
                     > GoalTime — GPS/IoT telemetry platform for agricultural operations:…
                     > LexAI — system architecture and stakeholder documentation for an AI…

[2023-02 → 2024-02]  Best Reference · Morelia, Mexico
                     Full Stack Developer
                     Internal quotation and project-management system for the sales and…
                     > REST endpoints with Laravel (Resources, Form Requests, Eloquent,…
                     > Schema changes, refactors, code reviews and automated tests within a…
```
<!-- profile-data:end:experience -->

<br>

### `§4 :: $ ls -la ~/repos`

<!-- profile-data:start:repos -->
```text
total 5 — // canonical list · profile-data
drwxr-xr-x  aitl-js/              TypeScript + MongoDB + BullMQ             [ACTIVE]
drwx------  scholar-iecp/         NestJS + PostgreSQL + Drizzle ORM         [LIVE → iecp.mx]
drwx------  be-question/          NestJS + MongoDB + Mongoose               [ACTIVE]
drwxr-xr-x  devops-docs/          Linux netns + Docker Compose + Cisco IOS  [ACTIVE]
drwx------  live-chat/            Java + Netty + WebSocket                  [DONE]
```
<!-- profile-data:end:repos -->

> [!IMPORTANT]
> **REMEMBER** — *son carreras, no carreritas.* <sub>(play the long game.)</sub>

<br>

### `§5 :: $ htop -u eversuelo`

<div align="center">

<img height="165em" src="https://github-readme-stats.vercel.app/api?username=eversuelo&show_icons=true&hide_border=true&bg_color=0d1117&title_color=00ff41&icon_color=ff2b2b&text_color=c9d1d9&count_private=true" />
<img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=eversuelo&layout=compact&hide_border=true&bg_color=0d1117&title_color=00ff41&text_color=c9d1d9" />

<img src="https://streak-stats.demolab.com/?user=eversuelo&hide_border=true&background=0d1117&ring=00ff41&fire=ff2b2b&currStreakLabel=00ff41&sideLabels=00ff41&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=8b949e" />

<!--
🐍 uncomment this line once the snake.yml workflow is set up (instructions in snake.yml):
<img src="https://raw.githubusercontent.com/eversuelo/eversuelo/output/github-snake-dark.svg" alt="snake" />
-->

</div>

<br>

### `§6 :: $ ./contact.sh`

<div align="center">

<a href="https://everardotorres.com"><img src="https://img.shields.io/badge/everardotorres.com-0d1117?style=flat-square&logo=googlechrome&logoColor=ff2b2b" /></a>
<a href="https://eversuelo.github.io"><img src="https://img.shields.io/badge/lab_·_eversuelo.github.io-0d1117?style=flat-square&logo=github&logoColor=ff2b2b" /></a>
<a href="mailto:everardo.03.04.99@gmail.com"><img src="https://img.shields.io/badge/email-0d1117?style=flat-square&logo=gmail&logoColor=ff2b2b" /></a>
<a href="https://linkedin.com/in/everardotorres"><img src="https://img.shields.io/badge/linkedin-0d1117?style=flat-square&logo=linkedin&logoColor=ff2b2b" /></a>
<a href="https://x.com/JETOrozco"><img src="https://img.shields.io/badge/@JETOrozco-0d1117?style=flat-square&logo=x&logoColor=ff2b2b" /></a>
<a href="https://eversuelo.github.io/build/everardo_torres_cv_en.pdf"><img src="https://img.shields.io/badge/CV_EN-ff2b2b?style=flat-square&labelColor=0d1117" /></a>
<a href="https://eversuelo.github.io/build/everardo_torres_cv_es.pdf"><img src="https://img.shields.io/badge/CV_ES-ff2b2b?style=flat-square&labelColor=0d1117" /></a>

<br><br>

<img src="https://komarev.com/ghpvc/?username=eversuelo&style=flat-square&color=00ff41&label=intruders+detected" />

<sub>↑ first-time visitors get confetti — over at the <a href="https://everardotorres.com">main site</a>. here you just get respect.</sub>

<br><br>

```text
░▒▓█ hecho a mano · FIELD MANUAL · BUILD 2026.12 █▓▒░
© 2026 EVERARDO TORRES — no databases were dropped in the making of this README
everardo@torres:~$ exit
```

</div>
