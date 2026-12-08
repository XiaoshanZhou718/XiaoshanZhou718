# Hi, I'm Xiaoshan Zhou 👋

**Software Engineering undergraduate** @ University of Europe for Applied Sciences, Potsdam 🇩🇪

I build things end to end — from signal-processing pipelines that turn raw sensor matrices into traceable tracks, to full-stack sites that go from a Figma mockup to a domain with HTTPS.

---

## 🔭 Featured work

### [Sonar Target Tracking & Visualization](https://github.com/XiaoshanZhou718/sonar-target-tracking)

Turns passive-sonar azimuth–time–intensity data into a situation map, traceable tracks, and AI training samples.

The core problem: echoes from strong and weak targets differ by tens of dB. Stretching the color scale to the global maximum buries weak targets in the background — invisible on screen, missed by the detector. Instead of absolute intensity, I switched the criterion to **σ-significance**: how many standard deviations a pixel deviates from its local background. The same threshold now holds across sea states, and weak targets surface on their own.

- Eight-step pipeline: background suppression → significance enhancement → peak detection → inter-frame association → artifact rejection → track shaping → adaptive rendering
- Adaptive rendering for crowded scenes: crowd density estimated from the p10 of pairwise minimum circular distances per frame, switching between three drawing strategies
- Five audit sheets auto-generated per batch (count check, batch overview, target detail, anomaly list, data health), covering 10 anomaly classes
- 10 Python modules, four-layer architecture, zero framework dependency — copy the folder and run

`Python` · `NumPy` · `SciPy` · `U-Net` · `Tkinter`

### [Personal Website](https://github.com/XiaoshanZhou718/personal-website) — [xiaoshanzhou.cn](https://xiaoshanzhou718.github.io/personal-website/)

My own site: home, travel, moments, music, projects, contact.

- Design in Figma → built on WordPress (Astra + Elementor) → deployed on a Tencent Cloud VPS via 宝塔 panel → domain registration, DNS, SSL
- Hardened the box: only 80/443 exposed, SSH and panel moved off default ports with a source-IP allowlist, database bound to localhost only
- The repo is a full static export — every page, style, script and media asset, runnable without PHP or a database

`WordPress` · `Elementor` · `Nginx` · `Linux` · `SSL`

---

## 🧩 Other projects

| Project | What it is | Stack |
| --- | --- | --- |
| **CampusCart** | Campus e-commerce site, 5-person team, I was Scrum Master. Split requirements into verifiable tasks, defined acceptance criteria before development, tracked everything in Jira + Confluence. Owned auth and session persistence, plus checkout access control. | React · Vite · Vitest · Jira |
| **Reddit Sentiment Analysis** | Scraped Netflix-related posts via Reddit API → HDFS → MapReduce cleaning → PostgreSQL → TextBlob scoring with a ±0.1 neutral band → Tableau dashboards. | Python · Hadoop · PostgreSQL · Tableau |
| **Enterprise Network & Access Control** | Layered enterprise network in Packet Tracer: VLAN subnetting, DMZ for public servers, firewall-hosted DHCP, per-direction ACLs, ICMP test cases. | Cisco Packet Tracer · Linux |

---

## 🛠 Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Also:** NumPy / SciPy · Hadoop / MapReduce · Tableau · Nginx · 宝塔 · Figma · Cisco Packet Tracer

---

## 📫 Reach me

- Email: [zhouxiaoshan0718@163.com](mailto:zhouxiaoshan0718@163.com)
- Website: [xiaoshanzhou718.github.io/personal-website](https://xiaoshanzhou718.github.io/personal-website/)

<sub>德语 C1 · 英语 B2 · 中文母语</sub>
