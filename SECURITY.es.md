# Política de seguridad

Jano es un gestor de contraseñas zero-knowledge. Todo su valor depende
de que el diseño de seguridad se sostenga, así que los reportes de
vulnerabilidades son bienvenidos y se toman en serio.

*English version: [`SECURITY.md`](SECURITY.md).*

## Versiones soportadas

Jano está en desarrollo activo y todavía no tiene versiones publicadas.
No hay un servicio público desplegado: la API solo se ejecuta en local
o en entornos de prueba. Las correcciones de seguridad se aplican
únicamente a la rama `main`.

| Versión             | Soportada |
|---------------------|-----------|
| `main` (última)     | Sí        |
| Cualquier otra rama | No       |

## Cómo reportar una vulnerabilidad

**No abras un issue, pull request ni discusión pública para un problema
de seguridad.** Repórtalo de forma privada por uno de estos canales:

1. **Reporte privado de vulnerabilidades de GitHub (preferido):** abre
   un reporte en
   [Security > Report a vulnerability](https://github.com/ArkonysDevJ/jano/security/advisories/new).
2. **Correo:** [arkonys.sac@gmail.com](mailto:arkonys.sac@gmail.com),
   con un asunto que empiece por `[SECURITY] Jano`.

En la medida de lo posible, incluye:

- El componente afectado (`apps/api`, `apps/desktop`, el motor de
  cifrado, el shell de Tauri, el esquema de base de datos, la
  documentación) y el hash del commit contra el que probaste.
- Una descripción del problema y su impacto: qué puede leer, modificar
  o saltarse un atacante, y desde qué posición (red, operador del
  servidor, proceso local con permisos de usuario, etc.).
- Pasos para reproducirlo o una prueba de concepto.
- Una propuesta de corrección o mitigación, si la tienes.

No incluyas credenciales reales ni datos personales de nadie en el
reporte.

## Qué esperar

- **Acuse de recibo:** en un máximo de 5 días hábiles desde que se
  recibe el reporte.
- **Evaluación inicial:** en un máximo de 10 días hábiles, indicando si
  se acepta como vulnerabilidad y su severidad estimada.
- **Seguimiento:** al menos cada 14 días mientras el problema siga
  abierto.
- **Corrección y divulgación:** cuando la corrección esté en `main`, se
  publica un GitHub Security Advisory. Se reconoce a quien reportó en
  el advisory, salvo que pida permanecer anónimo.

Te pedimos un plazo razonable para corregir el problema antes de
cualquier divulgación pública. El plazo de divulgación coordinada por
defecto es de 90 días desde el reporte, ajustable de mutuo acuerdo.

No hay programa de recompensas (bug bounty).

## Alcance

Dentro del alcance: cualquier forma de romper las garantías descritas en
[`docs/ARCHITECTURE-01.md`](docs/ARCHITECTURE-01.md), en particular:

- Que el servidor, o alguien que lo comprometa por completo, pueda
  recuperar el texto plano del vault, la contraseña maestra, el kit de
  recuperación o una KEK/DEK.
- Debilidades en la autenticación (registro/login OPAQUE, JWTs de
  sesión y refresh) o en el flujo de rotación de clave offline
  (`pending_opaque_rotation`).
- Uso incorrecto de primitivas criptográficas: parámetros de Argon2id,
  manejo de nonces de AES-256-GCM, aleatoriedad, envoltura de claves.
- Problemas del motor de sync que permitan pérdida de datos, rollback o
  manipulación no detectada (gate de reconciliación, conflict-fork).
- Formas de saltarse el rate limiting de los endpoints de OPAQUE y de
  rotación.
- Fugas de claves o credenciales descifradas fuera de su límite
  previsto: a disco, a logs, fuera del Web Worker o al portapapeles más
  allá del borrado automático documentado.
- Problemas de configuración del shell de Tauri (CSP, capabilities) que
  expongan el motor a código inyectado.
- Dependencias vulnerables que sean realmente alcanzables desde el
  código de Jano.

## Límites conocidos y documentados

Los siguientes puntos son límites declarados del diseño actual,
documentados en `docs/ARCHITECTURE-01.md` y `docs/TESTING-01.md`. Por sí
solos no se tratan como vulnerabilidades nuevas. Sí está dentro del
alcance un reporte que demuestre que alguno es peor de lo documentado o
que una mitigación declarada no funciona.

- **Volcados de memoria por malware con permisos de usuario.** El Web
  Worker aísla el motor frente a inyección de scripts en el hilo
  principal, pero comparte el proceso del sistema operativo con la UI y
  no protege frente a un volcado completo de RAM (sección 9 de la
  arquitectura).
- **Strings inmutables en JavaScript.** Las claves se manejan como
  `Uint8Array` y se ponen a cero tras su uso como mitigación de buena
  fe, no como borrado seguro certificado. Una credencial revelada en la
  UI o copiada al portapapeles pasa necesariamente a ser un string que
  el motor no puede borrar (secciones 9 y 10).
- **Portapapeles tras un cierre forzado.** El portapapeles se limpia
  por timeout y al cerrar la ventana de forma normal. Un cierre forzado
  del proceso, un crash o un corte de energía no pueden ejecutar esa
  limpieza.
- **Factor 2 de rotación provisional.** El Factor 2 del flujo de
  rotación usa hoy un secreto HMAC compartido. Está documentado como
  provisional y se sustituirá por una firma asimétrica (Ed25519/P-256)
  en la fase de hardening.
- **Pérdida de ambos secretos.** Si un usuario pierde la contraseña
  maestra y el kit de recuperación, el vault no se puede recuperar. Es
  intencional (sección 3).
- **Autofill del navegador o del sistema operativo**, fuera del alcance
  por diseño (sección 1).

## Fuera del alcance

- Ataques que requieren acceso de administrador o root en la máquina
  del usuario, o acceso físico a una sesión desbloqueada.
- Ingeniería social, phishing o ataques a las cuentas de los
  mantenedores.
- Denegación de servicio por volumen de tráfico.
- Reportes generados solo por escáneres automáticos sin impacto
  demostrado sobre Jano.
- Configuraciones erróneas de un despliegue propio que ignoren el setup
  de `docs/TESTING-01.md` (por ejemplo, reutilizar el `JWT_SECRET` de
  ejemplo).

## Investigación de buena fe

La investigación hecha de buena fe y dentro de esta política es
bienvenida. Prueba solo contra tu propia instancia local, nunca contra
datos o cuentas que no sean tuyos, y detente y reporta en cuanto
confirmes un problema. Los mantenedores no emprenderán acciones contra
investigadores que sigan estas reglas.
