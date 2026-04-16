# Ncryde

**Make sensitive data useless outside the authorized runtime.**

## English

### What is ncryde?

ncryde is a library-first project with an optional CLI for sealing sensitive data and binding it to an authorized runtime context.

Instead of relying only on hiding data from external systems, ncryde is designed to make exposed, intercepted, logged, or AI-processed sensitive data remain cryptographically useless outside the environment that is allowed to reveal it.

ncryde is intended for cases where sensitive values should only be recoverable under specific runtime conditions, such as:

- the same machine
- the same VPS or host
- the same installation
- the same runtime instance
- or, in stricter ephemeral modes, the same process/session

This makes it possible to support multiple security levels depending on the tradeoff required: host-bound protection, stricter process-bound protection for ephemeral flows, and optional recovery-oriented modes when controlled rebind or migration is needed.

### What ncryde is not

ncryde is not:

- a cryptocurrency project
- a cloud KMS replacement
- a generic secret manager
- a password manager
- a guarantee that decrypted data remains safe once an attacker fully controls the authorized runtime

It is a tool for making sensitive data significantly less useful outside the intended execution boundary.

### Commands

- [version](./cmd/version.go): Print the version of ncryde.

### License

Copyright (c) 2026 Miguel Ángel A. Navarro

This project is licensed under the Mozilla Public License 2.0 (MPL-2.0).

See the [LICENSE](./LICENSE) file for details.

### Trademark notice

The name **ncryde**, its logo, and its project branding are **not** licensed under MPL-2.0.

Forks, modified versions, and derived distributions must use a different name, logo, and visual identity.

You may refer to the original project by name for nominative purposes only, such as describing compatibility, ancestry, or reference to the upstream project.

See [TRADEMARK.md](./TRADEMARK.md) for full details.

### Contributing

All pull requests must be linked to an existing issue.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the contribution workflow and rules.

## Español

### ¿Qué es ncryde?

ncryde es un proyecto orientado primero a librería, con un CLI opcional, para sellar datos sensibles y ligarlos a un contexto de ejecución autorizado.

En lugar de depender solo de ocultar los datos a sistemas externos, ncryde busca que los datos sensibles expuestos, interceptados, registrados o procesados por una AI sigan siendo criptográficamente inútiles fuera del entorno autorizado para revelarlos.

ncryde está pensado para casos en los que los valores sensibles solo deberían poder recuperarse bajo condiciones específicas del runtime, como por ejemplo:

- la misma máquina
- el mismo VPS o host
- la misma instalación
- la misma instancia de ejecución
- o, en modos efímeros más estrictos, el mismo proceso/sesión

Esto permite soportar varios niveles de seguridad según el tradeoff necesario: protección ligada al host, protección más estricta ligada al proceso para flujos efímeros, y modos opcionales orientados a recuperación cuando hace falta rebind o migración controlada.

### Lo que ncryde no es

ncryde no es:

- un proyecto de criptomonedas
- un reemplazo de un cloud KMS
- un secret manager genérico
- un password manager
- una garantía de seguridad una vez que un atacante controla completamente el runtime autorizado

Es una herramienta para volver los datos sensibles mucho menos útiles fuera del límite de ejecución previsto.

### Comandos

- [version](./cmd/version.go): imprime la versión de ncryde.

### Licencia

Copyright (c) 2026 Miguel Ángel A. Navarro

Este proyecto está licenciado bajo la Mozilla Public License 2.0 (MPL-2.0).

Consultá el archivo [LICENSE](./LICENSE) para más detalles.

### Aviso de marca

El nombre **ncryde**, su logo y la identidad visual del proyecto **no** están licenciados bajo MPL-2.0.

Los forks, versiones modificadas y distribuciones derivadas deben usar otro nombre, otro logo y otra identidad visual.

Se permite referirse al proyecto original de manera nominativa, por ejemplo para indicar compatibilidad, procedencia o referencia al proyecto upstream.

Leé [TRADEMARK.md](./TRADEMARK.md) para la política completa.

### Contribuciones

Todo pull request debe estar vinculado a un issue existente.

Leé [CONTRIBUTING.md](./CONTRIBUTING.md) para el flujo y las reglas de contribución.

## Author

[Miguel Ángel A. Navarro][danxor_url]

[danxor_url]: https://github.com/danxorzum
