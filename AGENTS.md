# Gestor de Siniestros (API) — instrucciones del proyecto

API REST para gestionar siniestros de seguros. Proyecto de portfolio, con la web en `gestor-siniestros-frontend`. Java 17, Spring Boot 3.3, Spring Security con JWT, PostgreSQL, Liquibase, MapStruct y Maven. Documentación y commits, en español.

- `src/main/java/com/portfolio/siniestros/`: `controller/`, `service/`, `repository/`, `entity/`, `dto/`, `mapper/`, `security/` y `exception/`.
- `src/main/resources/db/changelog/`: cambios de Liquibase.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga con la skill `tarea`. No escribe código, ni usa subagentes de Claude salvo que el usuario los pida.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR.

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude. Delicado, a revisar entero: seguridad, permisos o changelogs.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

Las de la tabla son comunes a varios proyectos: enlaces a la copia del servidor donde se trabaja (`/home/dev/skills-comunes`), y se cambian allí. Fuera de él no están: sigue `CONTRIBUTING.md`.

| Tema | Skill |
|---|---|
| Encargar una tarea de principio a fin (solo Claude) | `tarea` |
| Investigar un fallo (solo Claude) | `fallo` |
| Apuntar una idea como issue (solo Claude) | `idea` |
| Pruebas manuales pendientes (solo Claude) | `probar` |
| Documentación (y al cerrar cualquier cambio) | `docs-proyecto` |
| Rama, commit y PR | `git-pr` |
| Release, versión, tag, subir a `master` | `release` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `docs/SIGUIENTES_PASOS.md`: estado, prioridades y decisiones abiertas. `docs/planificacion/ERRORES.md` y `DEUDA_TECNICA.md`: problemas conocidos. `TAREAS.md`: lo que hay que hacer o probar a mano.
- `docs/CHANGELOG.md`: qué ha cambiado. `CONTRIBUTING.md`: ramas, PR y releases.
- `README.md`: arquitectura, endpoints, roles, formato de error, variables y despliegue.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- Los controladores no llaman a repositorios: pasan por un servicio. Hacia fuera salen DTO, nunca entidades.
- Cambio de esquema = changelog nuevo de Liquibase; nunca se edita uno aplicado.
- Los errores salen con el formato común de `exception/`.
- Si cambia un endpoint, actualiza el `README.md` y mira qué usa la web.

## Comprobar

`mvn test`. **En este servidor no hay Java**: lo comprueba el CI de la PR. No lo des por pasado hasta verlo en verde.

El check del CI se llama `Build & Test`.

## Si algo falla

Los registros de Railway (los ve el usuario) y el código de error que devuelve la API.

## Release

La versión está en `pom.xml`. La rama principal es `master`, y subir ahí puede desplegar en Railway.

## Antes de dar un cambio por terminado

- ¿Quién puede llamar a esto y con qué rol?
- ¿Se rompe algo en la web?
- ¿Qué pasa con los datos que ya hay?
- Un test del caso que puede romperlo y el CI en verde.
- El cambio, en `docs/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- Las credenciales de demostración del `README.md` son públicas: no uses otras reales.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `master` ni a `developer`. Subir a `master` puede desplegar en Railway: solo si se pide.
