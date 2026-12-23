# 🤝 Cómo contribuir / Contributing

---

# 🇪🇸 Español

Gracias por tu interés. **Nexus Battles VI** fue un proyecto académico de la UPB y su desarrollo principal terminó en octubre de 2026. Aun así, son bienvenidas las correcciones, las mejoras de documentación y las preguntas.

## Antes de empezar

- Los issues de los 15 repositorios se llevan en [Management](https://github.com/Dabji/Nexus-Battle-Management/issues). Para un error o una idea, abre uno allí e indica que es de `Nexus-Battle-Infrastructure`.
- Una vulnerabilidad **no** va en un issue: sigue la [política de seguridad](SECURITY.md).
- Al participar aceptas el [código de conducta](CODE_OF_CONDUCT.md).

## Flujo de trabajo

1. Haz un *fork* y crea una rama desde `develop`.
2. Nombra la rama según el cambio: `feat/…`, `fix/…`, `docs/…`, `test/…` o `refactor/…`.
3. Escribe los commits con [Conventional Commits](https://www.conventionalcommits.org/es/): `fix(infrastructure): corregir …`.
4. Abre el Pull Request hacia `develop`, no hacia `main`.

## Comprueba tu cambio

```bash
terraform fmt -check -recursive infra
terraform -chdir=infra/envs/prod init -backend=false
terraform -chdir=infra/envs/prod validate
```

## Reglas de la documentación

**La regla central: lo que se describe como implementado, lo está.**

- Lo pendiente se declara como pendiente, con su motivo y su condición de desbloqueo.
- Una limitación conocida se enuncia, no se omite. Omitirla induce decisiones basadas en un sistema que no existe.
- Un ADR declara siempre su **estado**. Solo pasa a `Accepted` con evidencia de aprobación registrada.
- Las cifras se acompañan de sus supuestos. Una estimación sin supuestos no es revisable.
- Los diagramas de despliegue **separan visualmente demo y objetivo**.
- No se afirma que algo es gratuito de forma permanente.

## Cómo se escribe un ADR

```text
Contexto     -> que problema existe y por que ahora
Decision     -> que se decide, en concreto
Consecuencias-> lo que se gana, lo que cuesta, lo que queda prohibido
Alternativas -> que mas se considero y por que se descarto
Evidencia    -> como se puede comprobar
```

Un ADR sin alternativas consideradas no documenta una decisión: documenta un resultado.

## Diagramas

PlantUML en `docs/diagrams`. Cada diagrama de despliegue indica de forma visible si el elemento **existe** o es **futuro**, para que nadie confunda la demo con la arquitectura objetivo.

## Qué esperamos de un Pull Request

- Un solo tema, con una descripción de **qué** cambia y **por qué**.
- Pruebas que fallarían sin tu cambio.
- Nada presentado como terminado si no lo está.
- Ni contraseñas, ni claves, ni tokens, ni datos personales.

---
---

# 🇺🇸 English

Thanks for your interest. **Nexus Battles VI** was an academic project at UPB and its main development ended in October 2026. Fixes, documentation improvements and questions are still welcome.

1. Issues for all 15 repositories live in [Management](https://github.com/Dabji/Nexus-Battle-Management/issues). Open one there first for bugs and ideas, and say it is about `Nexus-Battle-Infrastructure`. Report vulnerabilities through the [security policy](SECURITY.md) instead.
2. Fork the repository and branch from `develop`: `feat/…`, `fix/…`, `docs/…`.
3. Use [Conventional Commits](https://www.conventionalcommits.org/).
4. Run the checks listed above.
5. Open the pull request against `develop`. One topic per pull request, with tests that would fail without your change.

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Never include passwords, keys, tokens or personal data.
