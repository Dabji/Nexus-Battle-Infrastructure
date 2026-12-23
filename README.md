<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# ☁️ Nexus Battles VI — Infrastructure

**Cómo vive el juego en AWS: Terraform, 25 decisiones escritas y una factura vigilada.**

<img src="https://img.shields.io/badge/Terraform-IaC-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform IaC" />
<img src="https://img.shields.io/badge/AWS-EC2%20%C2%B7%20Cognito%20%C2%B7%20SQS-232F3E?style=for-the-badge" alt="AWS EC2 · Cognito · SQS" />
<img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" />
<img src="https://img.shields.io/badge/Caddy-TLS-1F88C0?style=for-the-badge&logo=caddy&logoColor=white" alt="Caddy TLS" />
<img src="https://img.shields.io/badge/ADR-25-6E40C9?style=for-the-badge" alt="ADR 25" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/contenedores.webp" alt="Diagrama C4 de contenedores de Nexus Battles VI" width="800" />

[🎯 Qué hay aquí](#-qué-hay-aquí) · [🧱 Arquitectura](#-arquitectura) · [💵 Costo](#-lo-que-cuesta) · [📐 Decisiones](#-las-decisiones) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hay aquí

Este repositorio no tiene código del juego. Tiene lo que lo sostiene: **la nube descrita como código, los contratos entre servicios y el porqué de cada decisión**.

| | |
|---|---|
| 🏗️ [`infra/`](infra/) | La cuenta de AWS en Terraform: red, servidores, identidad, colas, permisos y presupuestos |
| 🐳 [`compose/`](compose/) | Cómo se levantan los servicios en cada nodo, y una versión para tu equipo |
| 📐 [`docs/adr/`](docs/adr/) | 25 decisiones de arquitectura, con sus alternativas |
| 🤝 [`docs/contracts/`](docs/contracts/) | Los acuerdos entre servicios: OpenAPI, AsyncAPI y reglas |
| 📊 [`docs/diagrams/`](docs/diagrams/) | 78 diagramas en PlantUML y los de la presentación final |
| 🧾 [`docs/evidence/`](docs/evidence/) | Pruebas de que cada historia funcionó de verdad |
| 📕 [`docs/runbooks/`](docs/runbooks/) | Guías para desplegar y operar |

## 🧱 Arquitectura

```mermaid
flowchart LR
  j["🎮 Jugador"] -->|"HTTPS"| caddy
  subgraph aws["☁️ AWS · una zona"]
    direction LR
    subgraph app["Nodo app · t4g.medium"]
      caddy["Caddy"] --> serv["Web y<br/>12 servicios"]
    end
    subgraph data["Nodo data · t4g.small"]
      bases[("PostgreSQL 17<br/>MongoDB 8")]
    end
    serv -->|"red privada"| bases
  end
  serv --> gest["Cognito · SQS<br/>SES · S3"]
  gh["GitHub Actions"] -->|"imágenes"| ghcr["GHCR"] --> serv
```

- **Un solo punto de entrada.** Caddy recibe todo por HTTPS; las bases de datos no son accesibles desde internet.
- **Sin claves SSH.** Los servidores se operan con AWS Session Manager, que además deja registro.
- **Cada servicio con su base y su usuario.** Comparten el motor por costo; los datos, nunca.
- **Procesadores ARM (Graviton)**, más baratos para la misma carga.

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/aws.webp" alt="Diagrama de infraestructura en AWS" /><br /><sub>Infraestructura en AWS</sub></td>
<td align="center" width="50%"><img src="docs/media/despliegue.webp" alt="Diagrama UML de despliegue" /><br /><sub>Despliegue</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="docs/media/componentes.webp" alt="Diagrama de componentes" /><br /><sub>Componentes</sub></td>
<td align="center" width="50%"><img src="docs/media/dominio.webp" alt="Modelo de dominio del juego" /><br /><sub>Dominio del juego</sub></td>
</tr>
</table>

<sub>El archivo editable, en StarUML, está en [`docs/diagrams/presentacion`](docs/diagrams/presentacion/).</sub>

## 💵 Lo que cuesta

El techo era de **100 USD al mes**, y las alertas se crearon **antes** que el primer servidor. El juego completo costaba unos **55 USD al mes** en diciembre de 2026.

Por eso no hay Kubernetes, balanceador, NAT Gateway ni bases de datos administradas: cada exclusión tiene su motivo en [ADR-007](docs/adr/ADR-007-aws-cost-optimized-platform.md).

> [!NOTE]
> A cambio, **no hay alta disponibilidad**: una sola zona y un nodo por función. Para una demostración académica era el equilibrio correcto; para un producto comercial, no.

## 📐 Las decisiones

Cada ADR cuenta el contexto, las alternativas y las consecuencias. Para empezar:

| Decisión | Por qué |
|---|---|
| [Terraform en vez de CDK](docs/adr/ADR-008-iac.md) | Obliga a nombrar cada recurso: nada caro aparece en silencio |
| [Dos nodos](docs/adr/ADR-011-deployment-topology.md) | Separa los datos de las aplicaciones sin pagar un servidor por servicio |
| [Evento junto al dato](docs/adr/ADR-015-catalog-atomicity-audit-outbox.md) | Un aviso nunca se pierde ni se adelanta al cambio |
| [El azar de Combat](docs/adr/ADR-021-combat-randomness-and-effect-table.md) | Una batalla se puede repetir y comprobar |
| [Chatbot sin LLM](docs/adr/ADR-022-sprint-3-bounded-contexts.md) | Un modelo propio que se puede entrenar y medir |

El estado de cada una está escrito en su documento. Algunas siguen como «Proposed»: se aplicaron, pero nunca se ratificaron formalmente.

## 🔧 Cómo se hizo

El primer recurso de la cuenta fue un presupuesto. Después llegaron la red, los nodos, la identidad y las colas.

**Lo que se complicó**

- **La revisión de salud que mataba a la base.** MongoDB se reinició 19 veces en ocho días. La causa era su propio control de salud: abría un cliente pesado cada diez segundos dentro del mismo límite de memoria. Se cambió por una consulta mínima.
- **La configuración que no se movía.** Los nodos escribían sus archivos solo al nacer. El repositorio avanzaba y el servidor seguía con la versión del primer día; así dejó de funcionar el chat.
- **Recargar sin recargar.** Se cambiaba el archivo de rutas del proxy, la recarga decía que todo iba bien y seguía sirviendo el anterior. Ahora se comparan las huellas del archivo dentro y fuera del contenedor.
- **«Healthy» no es «funciona».** Varias veces un contenedor sano escondía una base sin migrar. Terminamos comprobando el producto, no el contenedor.

## 🚀 Pruébalo en tu equipo

**Validar la infraestructura** no necesita cuenta de AWS ni crea nada:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Infrastructure.git
cd Nexus-Battle-Infrastructure/infra/envs/prod
terraform init -backend=false
terraform validate
```

**Levantar los servicios** en tu máquina: sigue [`compose/README.md`](compose/README.md). Si solo quieres ver uno, cada repositorio arranca por su cuenta.

> [!CAUTION]
> `terraform apply` crea recursos que **se cobran**. Lee antes [`infra/README.md`](infra/README.md).

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md) · [Arquitectura del sistema](docs/architecture/SAD.md) · [Microservicios](docs/architecture/microservices.md) · [Seguridad](docs/architecture/security.md)
- [Integración entre contextos](docs/architecture/integration.md) · [Dueño de cada dato](docs/architecture/data-ownership.md) · [Pruebas](docs/architecture/testing.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Política de seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

| | Repositorio | Qué hace | Datos / tecnología |
|---|---|---|---|
| 🎮 | [Web](https://github.com/Dabji/Nexus-Battle-Web) | La aplicación: todo lo que ve el jugador | React |
| 🔐 | [Account](https://github.com/Dabji/Nexus-Battle-Account) | Registro, sesión, roles y sanciones | PostgreSQL |
| 🎒 | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario | MongoDB |
| 📚 | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog) | Productos, habilidades y su administración | MongoDB |
| 🛒 | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce) | Carrito, pedidos y pago simulado | PostgreSQL |
| ⚔️ | [Combat](https://github.com/Dabji/Nexus-Battle-Combat) | Batallas por turnos, chat e IA de combate | MongoDB |
| 🗺️ | [Missions](https://github.com/Dabji/Nexus-Battle-Missions) | Misiones, dificultades y recompensas | PostgreSQL |
| 🏆 | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament) | Torneos de doble eliminación | PostgreSQL |
| 🔨 | [Auction](https://github.com/Dabji/Nexus-Battle-Auction) | Subastas, pujas y puja automática | PostgreSQL |
| 💰 | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet) | Créditos, reservas y apuestas | PostgreSQL |
| 💬 | [Community](https://github.com/Dabji/Nexus-Battle-Community) | Comentarios, reseñas y moderación | PostgreSQL |
| 🔔 | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications) | Avisos en la campana y correos | MongoDB |
| 🤖 | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot) | Asistente propio en Python, sin LLM | PostgreSQL |
| ☁️ | **Infrastructure** ← estás aquí | AWS con Terraform, ADR y despliegue | Terraform |
| 📋 | [Management](https://github.com/Dabji/Nexus-Battle-Management) | Backlog, historias de usuario y Scrum | GitHub Projects |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/StonksUp"><img src="https://github.com/StonksUp.png?size=120" width="64" alt="StonksUp" /><br /><sub><b>StonksUp</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/Santiagovi2006"><img src="https://github.com/Santiagovi2006.png?size=120" width="64" alt="Santiagovi2006" /><br /><sub><b>Santiagovi2006</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/MEDINAX-JUAN"><img src="https://github.com/MEDINAX-JUAN.png?size=120" width="64" alt="MEDINAX-JUAN" /><br /><sub><b>MEDINAX-JUAN</b></sub></a><br /><sub>Team Beta</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/Richard117297"><img src="https://github.com/Richard117297.png?size=120" width="64" alt="Richard117297" /><br /><sub><b>Richard117297</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/juanpa-arenas-upb"><img src="https://github.com/juanpa-arenas-upb.png?size=120" width="64" alt="juanpa-arenas-upb" /><br /><sub><b>juanpa-arenas-upb</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/oscarsantoya"><img src="https://github.com/oscarsantoya.png?size=120" width="64" alt="oscarsantoya" /><br /><sub><b>oscarsantoya</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/xocamacho"><img src="https://github.com/xocamacho.png?size=120" width="64" alt="xocamacho" /><br /><sub><b>xocamacho</b></sub></a><br /><sub>Team Gama</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB).

---

<div align="center">

## 🇺🇸 English

</div>

**Infrastructure** holds everything that keeps Nexus Battles VI running, except game code: AWS as Terraform, contracts between services and 25 architecture decision records.

- **Two ARM nodes**, one for apps and one for data, behind Caddy with TLS. No SSH: servers are operated through AWS Session Manager.
- **Budget first:** cost alerts existed before the first server. The whole game ran for about 55 USD a month.
- **Honest trade-off:** no high availability, a single zone and one node per role.
- **Decisions in writing:** each ADR records its context, options and consequences.

**Try it:** `terraform init -backend=false && terraform validate` in `infra/envs/prod`. It needs no AWS account and creates nothing.

<details>
<summary><b>All 15 repositories</b></summary>

| | Repository | What it does | Data / tech |
|---|---|---|---|
| 🎮 | [Web](https://github.com/Dabji/Nexus-Battle-Web) | The app: everything the player sees | React |
| 🔐 | [Account](https://github.com/Dabji/Nexus-Battle-Account) | Sign-up, sessions, roles and sanctions | PostgreSQL |
| 🎒 | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory | MongoDB |
| 📚 | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog) | Products, skills and their back office | MongoDB |
| 🛒 | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce) | Cart, orders and simulated checkout | PostgreSQL |
| ⚔️ | [Combat](https://github.com/Dabji/Nexus-Battle-Combat) | Turn-based battles, chat and combat AI | MongoDB |
| 🗺️ | [Missions](https://github.com/Dabji/Nexus-Battle-Missions) | Missions, difficulties and rewards | PostgreSQL |
| 🏆 | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament) | Double-elimination tournaments | PostgreSQL |
| 🔨 | [Auction](https://github.com/Dabji/Nexus-Battle-Auction) | Auctions, bids and auto-bid | PostgreSQL |
| 💰 | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet) | Credits, holds and stakes | PostgreSQL |
| 💬 | [Community](https://github.com/Dabji/Nexus-Battle-Community) | Comments, reviews and moderation | PostgreSQL |
| 🔔 | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications) | In-app alerts and emails | MongoDB |
| 🤖 | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot) | In-house Python assistant, no LLM | PostgreSQL |
| ☁️ | **Infrastructure** ← you are here | AWS with Terraform, ADRs and deployment | Terraform |
| 📋 | [Management](https://github.com/Dabji/Nexus-Battle-Management) | Backlog, user stories and Scrum | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
