<div align="center">
  <a href="https://smolak.vercel.app/">
    <img src="./assets/hero.svg" width="100%" alt="Júlio Smolak — Software, satélites e hardware físico" />
  </a>

  <br />
  <br />

  <p>
    <a href="https://smolak.vercel.app/"><img src="https://img.shields.io/badge/PORTF%C3%93LIO-SMOLAK.VERCEL.APP-D4FF00?style=for-the-badge&labelColor=0E1116" alt="Portfólio smolak.vercel.app" /></a>
    <a href="https://www.linkedin.com/in/smolak/"><img src="https://img.shields.io/badge/LINKEDIN-0E1116?style=for-the-badge&logo=linkedin&logoColor=00E5FF" alt="LinkedIn" /></a>
    <a href="https://gitlab.com/smolakjc"><img src="https://img.shields.io/badge/GITLAB-0E1116?style=for-the-badge&logo=gitlab&logoColor=FC6D26" alt="GitLab" /></a>
    <a href="mailto:jcsmolakr@gmail.com"><img src="https://img.shields.io/badge/E--MAIL-0E1116?style=for-the-badge&logo=gmail&logoColor=F3F5F8" alt="E-mail" /></a>
  </p>

  <img src="./assets/ticker.svg" width="100%" alt="Next.js, TypeScript, ESP8266 C++ OTA, InSAR Radar, Firebase RTDB, Neon Postgres, tRPC, Drizzle, Cheerio, Discord.js, Gemini AI, Python ev3dev2" />
</div>

<br />

<div align="center">
  <img src="./assets/manifesto.svg" width="100%" alt="Não separo software de hardware. Se o problema pede um monorepo TypeScript com dados da NASA, um firmware C++ rodando em ESP8266 ou engenharia reversa de um protocolo legado, eu construo a ponte inteira." />
</div>

<br />

Sou **Júlio Cesar Smolak Ribeiro**, estudante no Instituto Federal de Rondônia (IFRO), em Vilhena, RO. Construo sistemas completos de ponta a ponta, indo de aplicações web em Next.js e APIs TypeScript até firmware C++ em microcontroladores e pesquisa aplicada.

Uso o GitHub para publicar estudos, experimentos e projetos abertos. O GitLab concentra parte do meu fluxo profissional. O catálogo completo com arquitetura detalhada e demonstrações está em [smolak.vercel.app](https://smolak.vercel.app/).

---

### `01` Projetos em destaque

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><code>01</code> PHASE-ZERO</h4>
      <sub>TerraSentinel · NASA Space Apps · Geofísica &amp; Monorepo Full-Stack</sub>
      <br /><br />
      Cancelador de ruído ambiental para radar interferométrico (InSAR). Isola deformações estruturais reais em barragens cruzando dados de satélite da NASA (POWER, CMR/HDF5, SWOT) com séries climáticas, viewport 3D em HTML5 Canvas e testes estatísticos de Mann-Kendall e Sen's Slope.
      <br /><br />
      <code>TypeScript</code> <code>Next.js</code> <code>Fastify</code> <code>Canvas 3D</code> <code>HDF5 / Python</code> <code>Vitest</code>
      <br /><br />
      <a href="https://github.com/Smolakjc/phase-zero-app"><strong>Código ↗</strong></a> &nbsp;·&nbsp;
      <a href="https://github.com/RuanLopes1350/terrasentinel_nasa_hackaton">Repo Hackathon ↗</a>
    </td>
    <td width="50%" valign="top">
      <h4><code>02</code> ArgosNullum</h4>
      <sub>Smart AC · ESP8266 OTA + tRPC v2 · IoT Industrial &amp; Firmware C++</sub>
      <br /><br />
      Automação de ar-condicionado para salas e laboratórios: nó IoT em ESP8266 (WeMos D1 Mini) com sensor PIR, emissor IR, gravação sem fio via ArduinoOTA, logs por TelnetSpy e persistência binária em LittleFS. Sincronizado ao Firebase RTDB (v1) e evoluído para tRPC, Drizzle e Neon Postgres (v2).
      <br /><br />
      <code>C++ / PlatformIO</code> <code>ESP8266</code> <code>ArduinoOTA</code> <code>Firebase RTDB</code> <code>tRPC</code> <code>Neon Postgres</code>
      <br /><br />
      <a href="https://web-smolak2.vercel.app"><strong>Painel v1 (Firebase) ↗</strong></a> &nbsp;·&nbsp;
      <a href="https://ar-condicionado-remote-v2.vercel.app">Painel v2 (Neon) ↗</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><code>03</code> SmodPack</h4>
      <sub>CurseForge Manifest Engine + Gemini AI · Full-Stack &amp; IA Generativa</sub>
      <br /><br />
      Aplicação em Next.js 16 e React 19 que combina curadoria via Google Gemini com validação de <code>projectID</code> e <code>fileID</code> na API do CurseForge para Forge, Fabric e NeoForge. Gera e baixa o <code>.zip</code> oficial com <code>manifest.json</code> direto em memória via JSZip.
      <br /><br />
      <code>Next.js 16</code> <code>React 19</code> <code>TypeScript</code> <code>Gemini AI</code> <code>CurseForge API</code> <code>JSZip</code>
      <br /><br />
      <a href="https://smodpack.vercel.app"><strong>Abrir aplicação ↗</strong></a>
    </td>
    <td width="50%" valign="top">
      <h4><code>04</code> BiblioVHA</h4>
      <sub>Engenharia Reversa · Gnuteca 3 / IFRO · Web Scraping &amp; Proxy Serverless</sub>
      <br /><br />
      Interface rápida para o acervo do IFRO Campus Vilhena construída por engenharia reversa do protocolo legado Gnuteca 3 (CPAINT 2.1). Negocia <code>PHPSESSID</code>, faz parsing em tempo real com Cheerio, mantém cache em memória (TTL de 10 min) e proxy próprio de capas em <code>gru1</code>.
      <br /><br />
      <code>Next.js</code> <code>React</code> <code>Cheerio</code> <code>CPAINT / Gnuteca 3</code> <code>Vercel gru1</code>
      <br /><br />
      <a href="https://biblio-smolak2.vercel.app"><strong>Abrir BiblioVHA ↗</strong></a>
    </td>
  </tr>
</table>

<details>
  <summary><strong>Mais projetos, hardware e pesquisa aplicada (8 itens)</strong></summary>
  <br />

| Projeto | Área | Resumo | Link |
| :--- | :--- | :--- | :--- |
| **OpenVault** | Bot Discord · GitOps | Catálogo Open Source sem banco de dados: carrega `apps.json` do GitHub na RAM, busca fuzzy com Fuse.js e faz commit + hot-reload via Slash Commands. | [Repo ↗](https://github.com/Smolakjc/openvault-data) |
| **Bengala Inteligente** | Pesquisa · CONNEPI / IFRO | Tecnologia assistiva com ultrassom HC-SR04 para detectar obstáculos frontais e aéreos com retorno tátil e sonoro em tempo real. | [Detalhes ↗](https://smolak.vercel.app/) |
| **LumiGate** | Eletrônica · Eficiência | Gate lógico com LDR e potenciômetro que bloqueia ou libera fisicamente o interruptor quando a luz natural já é suficiente. | [Repo ↗](https://github.com/Smolakjc/LumiGate) |
| **EV3 Color Sorter** | Mecatrônica · IFROBOT | Classificador de peças por cor em Python (`ev3dev2`) com controle em malha fechada, leitura RGB e telemetria no LCD. | [Repo ↗](https://github.com/Smolakjc/IFROBOT) |
| **Atuador Ultrassônico** | Arduino C++ | Medição acústica HC-SR04 com filtragem de leituras espúrias, acionamento PWM de servo e alertas polifônicos em buzzer piezo. | [Repo ↗](https://github.com/Smolakjc/Lixeira-automatica) |
| **fCC Autopilot v5.2** | Automação de Browser | UserScript com ponte para a runtime do Monaco Editor e árvore React via `unsafeWindow`, cache offline e fallback de modelos Gemini. | [Detalhes ↗](https://smolak.vercel.app/) |
| **DevLog API** | Backend REST | API em camadas com Node.js, Express 5, autenticação JWT e logging HTTP com Morgan. | [Detalhes ↗](https://smolak.vercel.app/) |
| **PetLink** | Fábrica de Software · IFRO | Plataforma de adoção responsável e painel administrativo de moderação de ONGs em Next.js e React. | [Detalhes ↗](https://smolak.vercel.app/) |

</details>

---

### `02` Stack & Especialidades

Tecnologias usadas em produção nos projetos acima, sem lista inflada.

| # | Pilar | Tecnologias & Ferramentas |
| :--- | :--- | :--- |
| `01` | **Front-End & Motion** | `JavaScript ES6+` · `TypeScript` · `Next.js (App Router)` · `React 18/19` · `CSS Modules` · `GSAP + Lenis` · `Canvas 3D / SVG` |
| `02` | **Back-End, Dados & Bots** | `Node.js` · `Fastify` · `Express 5` · `tRPC` · `Zod` · `Drizzle ORM` · `PostgreSQL (Neon)` · `Firebase RTDB` · `Cheerio` · `Discord.js` · `Vitest` |
| `03` | **Hardware, IoT & Embarcados** | `C / C++` · `PlatformIO` · `Arduino` · `ESP8266` · `LittleFS` · `ArduinoOTA` · `TelnetSpy` · `IRremoteESP8266` · `Python ev3dev2` |
| `04` | **Dados Científicos & IA** | `Radar InSAR (NISAR / Sentinel-1)` · `NASA POWER & Earthdata HDF5` · `Mann-Kendall & Sen's Slope` · `Google Gemini SDK` · `Engenharia Reversa` |

<div align="center">
  <br />
  <img src="https://skillicons.dev/icons?i=ts,js,nextjs,react,nodejs,express,postgres,firebase,cpp,python,arduino,discord,git,github,gitlab,vercel&perline=8&theme=dark" alt="Stack principal de Júlio Smolak" />
</div>

---

<div align="center">
  <a href="mailto:jcsmolakr@gmail.com">
    <img src="./assets/footer.svg" width="100%" alt="Vamos construir algo sério — jcsmolakr@gmail.com" />
  </a>
</div>
