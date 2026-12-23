# 🔒 Política de seguridad / Security Policy

---

# 🇪🇸 Español

## Versiones

| Versión | Estado |
|---|---|
| `main` | Recibe correcciones, según disponibilidad |
| Versiones anteriores | Sin soporte |

**Infrastructure** es parte de un proyecto académico terminado. No hay un tiempo de respuesta garantizado.

## Reportar una vulnerabilidad

**No abras un issue público.** Usa el [reporte privado de GitHub](https://github.com/Dabji/Nexus-Battle-Infrastructure/security/advisories/new) e incluye:

- Qué parte está afectada y en qué commit.
- Los pasos para reproducirlo.
- El impacto que tendría.

No adjuntes contraseñas, tokens ni datos de otras personas.

## Particularidades de este repositorio

- **La documentación no debe contener secretos**, ni siquiera credenciales de ejemplo que parezcan reales. CI lo comprueba.
- Las credenciales de la composición local son **de ejemplo**: cámbialas si vas a exponerla.
- Nunca se versionan `terraform.tfstate`, `terraform.tfvars` ni los planes guardados: pueden llevar contraseñas dentro.
- Los servidores no aceptan SSH y las bases de datos no son accesibles desde internet.

## Identidad y secretos

- La configuración sensible llega por variables de entorno. `.env` está ignorado por Git y los archivos de ejemplo no contienen valores reales.
- Ninguna evidencia, registro o captura debe incluir contraseñas ni tokens.

---
---

# 🇺🇸 English

Only `main` receives fixes, on a best-effort basis: this is a finished academic project.

**Please do not open a public issue for a vulnerability.** Use GitHub's [private report](https://github.com/Dabji/Nexus-Battle-Infrastructure/security/advisories/new) with the affected component and commit, the steps to reproduce it and its impact. Do not attach passwords, tokens or other people's data.
