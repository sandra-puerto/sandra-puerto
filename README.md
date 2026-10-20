<div align="center">
  <a href="#-español">🇪🇸 Español</a> | <a href="#-english">🇬🇧 English</a>
</div>

---

<h1 id="-español">Sobre mí</h1>

Desarrolladora de software con enfoque en sistemas backend, arquitectura de contenedores e infraestructura. Mi trabajo se centra en diseñar soluciones técnicas que equilibren seguridad estricta, rendimiento y viabilidad económica.

Cuento con experiencia operando entornos reales de servidores (**Linux, Proxmox VE**) y desarrollando servicios backend en **PHP (Laravel)** bajo estándares **Clean Code** y **PSR**. Esta perspectiva dual me permite construir software considerando no solo la lógica de la aplicación, sino también su costo operativo total (**TCO**), la huella de memoria, el desgaste de almacenamiento y la mitigación de vectores de riesgo en red.

Diseñé la arquitectura **Stratum**, un patrón de aislamiento por islas topológicas para desplegar múltiples organizaciones independientes en un solo servidor mediante túneles **Zero-Trust** y proxies de frontera de Capa 4 y Capa 7, sin publicar puertos locales a internet.

- 🛠️ **Desarrollo Backend:** PHP 8, Laravel, Clean Code, PSR, Python (automatización y herramientas CLI) y Bash.
- 🏗️ **Infraestructura & Contenedores:** Docker, Docker Compose, Proxmox VE, Linux (Debian/Ubuntu) y Nginx.
- 🔐 **Seguridad & Redes:** Arquitecturas Zero-Trust, Cloudflare Tunnels, Tailscale y segmentación de redes internas.
- 📊 **Gestión de TI & Continuidad:** ITAM, evaluación de TCO (CAPEX/OPEX), licenciamiento y planificación de respaldos.

### Contacto
[![Website](https://img.shields.io/badge/Web-sandrapuerto.com-f59e0b?style=flat-square&logo=googlechrome&logoColor=white)](https://sandrapuerto.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sandra%20Puerto-0077b5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/sandra-puerto)
[![Email](https://img.shields.io/badge/Email-contacto@sandrapuerto.com-d14836?style=flat-square&logo=gmail&logoColor=white)](mailto:contacto@sandrapuerto.com)

---

## Ecosistema Stratum
Proyecto de infraestructura de código abierto diseñado para ejecutar servicios multi-inquilino de forma aislada, segura y eficiente sobre hardware accesible:

* **[stratum-core](https://github.com/sandra-puerto/stratum-core):** Plataforma base. Red DMZ compartida, terminación de túneles Cloudflare y persistencia multi-motor (PostgreSQL, MongoDB, Redis) protegida tras un proxy TCP de Capa 4 en red aislada (`internal: true`).
* **[stratum-org](https://github.com/sandra-puerto/stratum-org):** Tier de frontera organizacional. Aprovisiona la red interna soberana de cada inquilino y un proxy de Capa 7 para demultiplexar tráfico de forma segura.
* **[stratum-cli](https://github.com/sandra-puerto/stratum-cli):** Orquestador de línea de comandos en Python sin dependencias externas para aprovisionamiento determinista de bases de datos, generación criptográfica de secretos y respaldos aislados.
* **[overleaf-stratum](https://github.com/sandra-puerto/overleaf-stratum):** Despliegue de producción de Overleaf Community Edition adaptado a la arquitectura Stratum, con TeX Live completo (`scheme-full`), compilación volátil en RAM (`tmpfs`) y mitigación del desfase de repositorios CTAN.

---

## Tecnologías

* **Backend & Scripting:** PHP 8, Laravel, Python, Bash.
* **Sistemas & Contenedores:** Docker, Docker Compose, Proxmox VE, Ubuntu, Debian, Nginx.
* **Bases de Datos:** PostgreSQL, MongoDB, Redis.
* **Redes & Seguridad:** Cloudflare Tunnels, Tailscale, Zero-Trust Architecture.

---

<br><br>

<h1 id="-english">About Me</h1>

Software developer focused on backend systems, container architecture, and infrastructure engineering. My work centers on designing technical solutions that balance strict security, performance, and financial sustainability.

My experience spans bare-metal environments (**Linux, Proxmox VE**) and backend engineering in **PHP (Laravel)** under **Clean Code** and **PSR** standards. This dual background enables me to build software with a direct awareness of Total Cost of Ownership (**TCO**), memory allocation, storage I/O, and lateral movement risk mitigation.

I architected **Stratum**, a topological island isolation pattern that allows running multiple sovereign client organizations on a single host via **Zero-Trust** tunnels and Layer 4 / Layer 7 boundary proxies, publishing zero application ports to the public internet.

- 🛠️ **Backend Engineering:** PHP 8, Laravel, Clean Code, PSR, Python (automation and CLI tooling), and Bash.
- 🏗️ **Infrastructure & Containers:** Docker, Docker Compose, Proxmox VE, Linux (Debian/Ubuntu), and Nginx.
- 🔐 **Networking & Security:** Zero-Trust architectures, Cloudflare Tunnels, Tailscale, and network segmentation.
- 📊 **IT Governance & Operations:** ITAM, TCO analysis (CAPEX/OPEX), software licensing, and backup runbooks.

### Contact
[![Website](https://img.shields.io/badge/Web-sandrapuerto.com-f59e0b?style=flat-square&logo=googlechrome&logoColor=white)](https://sandrapuerto.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sandra%20Puerto-0077b5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/sandra-puerto)
[![Email](https://img.shields.io/badge/Email-contacto@sandrapuerto.com-d14836?style=flat-square&logo=gmail&logoColor=white)](mailto:contacto@sandrapuerto.com)

---

## Stratum Ecosystem
An open-source infrastructure architecture designed to run multi-tenant workloads in an isolated, secure, and cost-effective manner on single-host environments:

* **[stratum-core](https://github.com/sandra-puerto/stratum-core):** Foundation platform. Shared DMZ network, Cloudflare Zero-Trust ingress, and air-gapped persistence engines (PostgreSQL, MongoDB, Redis) behind a Layer 4 TCP boundary proxy.
* **[stratum-org](https://github.com/sandra-puerto/stratum-org):** Organization boundary tier. Provisions sovereign tenant internal networks and a Layer 7 proxy for safe ingress demultiplexing.
* **[stratum-cli](https://github.com/sandra-puerto/stratum-cli):** A zero-dependency Python CLI orchestrator for deterministic database provisioning, CSPRNG secret generation, and isolated tenant backups.
* **[overleaf-stratum](https://github.com/sandra-puerto/overleaf-stratum):** Production-grade Overleaf Community Edition consumer workload with full TeX Live (`scheme-full`), RAM volatile compilation (`tmpfs`), and CTAN repository fixes.

---

## Tech Stack

* **Backend & Scripting:** PHP 8, Laravel, Python, Bash.
* **Infrastructure & Systems:** Docker, Docker Compose, Proxmox VE, Ubuntu, Debian, Nginx.
* **Databases:** PostgreSQL, MongoDB, Redis.
* **Networking & Security:** Cloudflare Tunnels, Tailscale, Zero-Trust Architecture.

---

<div align="center">

# 📊 GitHub Stats
![](https://github-readme-stats.shion.dev/api?username=sandra-puerto&theme=dark&hide_border=false&include_all_commits=false&count_private=false)<br/>
![](https://streak-stats.demolab.com/?user=sandra-puerto&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=sandra-puerto&theme=dark&hide_border=false&include_all_commits=false&count_private=false&layout=compact)

<br>

[![](https://komarev.com/ghpvc/?username=sandra-puerto&color=blue&style=flat-square)](https://visitcount.itsvg.in)
</div>
