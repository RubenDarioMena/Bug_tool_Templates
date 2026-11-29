# Plan de migración: Bug Tool a servidores de la empresa (Windows)

> Documento de trabajo para preparar la propuesta. Está escrito para funcionar
> aunque todavía no se sepa cuántos recursos aprobará la empresa: el plan se
> divide en **niveles** independientes. Cada nivel entrega valor por sí solo y
> prepara el siguiente, de modo que se puede proponer "empezamos por el Nivel 1
> y escalamos si funciona".

---

## 1. Punto de partida: qué es hoy la herramienta

| Pieza | Hoy | Implicación para un servidor |
| --- | --- | --- |
| `bug_tool_multilanguage.html` (~18 000 líneas) | App completa en un HTML, sin dependencias ni build | Se puede servir como archivo estático casi sin cambios |
| `bug_data.csv`, `bug_fields.csv`, `bug_rules.csv` | Configuración Live leída con `fetch` y F5 | Centralizarlos = una sola fuente de verdad para todo el equipo |
| `BugTool_Server.ps1` | `TcpListener` sobre **loopback** (`127.0.0.1`), un solo hilo, sin autenticación | **No sirve para producción**: atiende una petición a la vez, no tiene HTTPS ni identidad de usuario |
| `POST /api/issues` | Recibe JSON con adjuntos en **Base64**, límite 40 MB de media y 64 MB de cuerpo; guarda en `Issues/` junto al script | Hay que mover el almacenamiento a una ruta controlada y subir límites de IIS |
| Persistencia | `localStorage` con prefijo `bugtool:<PROJECT_ID>:` | Los datos viven **por navegador y por origen**: al cambiar de `127.0.0.1:8765` a `bugtool.empresa.local` los usuarios "pierden" su trabajo si no se migra |

### Hallazgos del código que hay que resolver sí o sí

1. **El cliente bloquea el envío de issues fuera de localhost.**
   `bug_tool_multilanguage.html` (función de envío de issues, cerca de la línea 17631):
   ```js
   if (location.protocol !== "http:" || !["127.0.0.1", "localhost"].includes(location.hostname)) { showError("issue.server"); return; }
   ```
   En un servidor con HTTPS y nombre propio esto siempre fallará. Debe cambiarse
   a una comprobación de "estoy servido por el backend" (p. ej. un `GET /api/health`).
2. **Base64 infla los adjuntos ~33 %.** 40 MB de video se convierten en ~54 MB
   de cuerpo. IIS y Kestrel limitan por defecto a ~28,6 MB (`30000000` bytes):
   hay que subir `maxAllowedContentLength` o, mejor, pasar a `multipart/form-data`.
3. **Origen nuevo = `localStorage` vacío.** Hay que preparar un paso de
   migración: "Guardar sesión" en la versión local → "Cargar sesión" en la del
   servidor (la función ya existe; solo hay que documentarla y comunicarla).
4. **Config Live compartida.** Hoy cada persona edita sus CSV. En servidor, un
   CSV mal editado afecta a todos. La validación previa que ya hace la app
   (encabezados, referencias, fallback al último snapshot válido) es un gran
   argumento de venta, pero hace falta decidir **quién** puede publicar cambios.
5. **El argumento de confidencialidad cambia.** El README vende "nada sale de
   la máquina". En servidor los reportes y adjuntos (posible material de juego
   no anunciado) viven centralizados: hay que presentar controles equivalentes
   (red interna, autenticación, permisos, cifrado en reposo, backups, auditoría).

---

## 2. Los niveles de la propuesta

```text
Nivel 0          Nivel 1                 Nivel 2                       Nivel 3
Carpeta      →   Intranet estática   →   Backend + PostgreSQL      →   Integraciones
compartida       + issues en IIS         + usuarios y auditoría         y alta disponibilidad
(0 servidores)   (1 VM pequeña)          (1–2 VM)                       (según escala)
```

### Nivel 0 — Carpeta compartida (coste ~cero, 1–2 días)

- La carpeta de la herramienta se pone en un recurso compartido (`\\servidor\BugTool`)
  de solo lectura para testers y escritura para 1–2 administradores.
- Cada tester sigue ejecutando `Start Bug Tool.bat` localmente, pero el launcher
  copia o lee los CSV desde el share.
- **Gana:** configuración única versionada. **No gana:** issues centralizados, identidad.
- Útil como "piloto sin pedir nada" mientras se aprueba lo demás.

### Nivel 1 — Intranet con IIS (recomendado como primera propuesta)

```text
Navegador (tester, red interna)
        │ HTTPS + Windows Authentication (Kerberos/NTLM)
        ▼
IIS en Windows Server ── sitio "BugTool"
   ├── archivos estáticos: HTML + 3 CSV
   └── /api/*  → app ASP.NET Core (proceso en el App Pool, identidad gMSA)
                     └── D:\BugToolData\Issues\  (NTFS: solo la cuenta del servicio)
```

- Reemplazar `BugTool_Server.ps1` por una mini API en **ASP.NET Core** que
  replica exactamente `POST /api/issues` y añade `GET /api/health`.
- Autenticación integrada de Windows: el reporte guarda automáticamente
  `DOMINIO\usuario` (el campo "nombre o número de escritorio" pasa a ser opcional/auto).
- HTTPS con certificado de la CA interna de la empresa.
- Persistencia de trabajo en curso: **sigue en el navegador** (sin cambios en la app).
- Cambios en el HTML: los del apartado 1 (comprobación de localhost, límites).
- **Recursos:** 1 VM — 2 vCPU, 4 GB RAM, 60 GB disco sistema + 50–200 GB datos
  (según volumen de adjuntos; ver §5). Windows Server ya licenciado normalmente.

### Nivel 2 — Backend con PostgreSQL

- Base de datos para lo que hoy está disperso:
  - **Issues de la herramienta** (metadatos en BD, binarios en disco).
  - **Configuración versionada**: cada publicación de CSV queda como versión
    con autor, fecha y diff; posibilidad de rollback.
  - **Sesiones/borradores en servidor** (opcional): el trabajo deja de depender
    de un navegador concreto.
  - **Reportes generados** (opcional): historial, búsqueda, métricas por tester/proyecto.
  - **Auditoría**: quién cambió qué y cuándo.
- Roles: `tester`, `lead` (publica config de su proyecto), `admin`.
- Varios proyectos (`PROJECT_ID`) en una misma instancia.
- **Recursos:** la VM del Nivel 1 subida a 4 vCPU / 8 GB, con PostgreSQL en la
  misma máquina; o una segunda VM para la BD si IT lo exige (lo habitual).

### Nivel 3 — Integraciones y escala

- Enviar el reporte directamente a **Jira** (REST API, token de servicio) en vez de copiar/pegar.
- Alta disponibilidad (2 nodos IIS + balanceador, réplica de PostgreSQL) solo si
  la herramienta se vuelve crítica para varios estudios.
- Monitorización centralizada (lo que use IT: SCOM, Zabbix, Grafana, etc.).

---

## 3. Arquitectura objetivo del Nivel 2 (referencia)

```text
                     ┌──────────────────────── Windows Server (app) ───────────────────────┐
 Navegador ──HTTPS──▶│ IIS :443  ── URL Rewrite/ASP.NET Core Module ──▶ BugTool.Api (.NET)  │
 (dominio AD)        │   │                                              │   │                │
                     │   └─ estáticos (HTML, CSV publicados)            │   └─ D:\BugToolData│
                     └──────────────────────────────────────────────────┼────────────────────┘
                                                                        │ TCP 5432 (solo desde la VM app)
                     ┌──────────────── Windows Server (datos) ──────────▼───────┐
                     │ PostgreSQL 17/18  ── backups pg_dump + WAL ──▶ almacenamiento de backup │
                     └───────────────────────────────────────────────────────────┘
```

### Esquema inicial de base de datos (borrador)

```sql
CREATE TABLE app_user (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  ad_account    text UNIQUE NOT NULL,          -- DOMINIO\usuario
  display_name  text,
  role          text NOT NULL DEFAULT 'tester' CHECK (role IN ('tester','lead','admin')),
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE project (
  id    text PRIMARY KEY,                      -- coincide con PROJECT_ID del HTML
  name  text NOT NULL
);

CREATE TABLE config_version (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  project_id   text NOT NULL REFERENCES project(id),
  data_csv     text NOT NULL,
  fields_csv   text NOT NULL,
  rules_csv    text NOT NULL,
  published_by bigint NOT NULL REFERENCES app_user(id),
  published_at timestamptz NOT NULL DEFAULT now(),
  comment      text,
  is_active    boolean NOT NULL DEFAULT false
);
CREATE UNIQUE INDEX one_active_config ON config_version(project_id) WHERE is_active;

CREATE TABLE tool_issue (                      -- la "bandera roja"
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  project_id   text REFERENCES project(id),
  reported_by  bigint NOT NULL REFERENCES app_user(id),
  description  text NOT NULL CHECK (length(description) <= 20000),
  status       text NOT NULL DEFAULT 'new',
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE tool_issue_media (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  issue_id      bigint NOT NULL REFERENCES tool_issue(id) ON DELETE CASCADE,
  original_name text NOT NULL,
  stored_path   text NOT NULL,                 -- ruta relativa en D:\BugToolData
  content_type  text NOT NULL,
  size_bytes    bigint NOT NULL,
  sha256        text NOT NULL
);

CREATE TABLE user_session (                    -- borradores en servidor (opcional)
  user_id     bigint NOT NULL REFERENCES app_user(id),
  project_id  text NOT NULL REFERENCES project(id),
  payload     jsonb NOT NULL,                  -- mismo JSON que "Guardar sesión"
  updated_at  timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, project_id)
);

CREATE TABLE audit_log (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    bigint REFERENCES app_user(id),
  action     text NOT NULL,
  target     text,
  details    jsonb,
  at         timestamptz NOT NULL DEFAULT now()
);
```

Decisión clave: **los binarios (videos, capturas) no van en la BD**, van a disco
NTFS y la BD guarda ruta + hash. Mantiene la BD pequeña y los backups rápidos.

---

## 4. Decisiones de stack (y por qué)

| Decisión | Recomendación | Alternativa | Motivo |
| --- | --- | --- | --- |
| Servidor web | **IIS** | Kestrel como servicio de Windows | IT de una empresa Windows ya sabe operarlo; certificados, logs y Windows Auth integrados |
| Backend | **ASP.NET Core (.NET 10 LTS)** | Node.js detrás de IIS (ARR) | Hosting nativo en IIS, Windows Auth en una línea, soporte LTS de Microsoft; facilita que IT lo acepte |
| Base de datos | **PostgreSQL** | SQL Server | Gratis y excelente en Windows. **Si la empresa ya tiene SQL Server con DBA, usarlo** — el 90 % de lo aprendido en SQL se transfiere |
| Identidad | **Windows Authentication (AD)** | Entra ID (OIDC) si son cloud-first | Cero contraseñas nuevas; el usuario ya está logueado |
| Cuenta del servicio | **gMSA** (Group Managed Service Account) | Cuenta de servicio clásica | Contraseña rotada automáticamente por AD |
| Despliegue | Script PowerShell + carpeta versionada | Web Deploy / pipeline CI | Simple y auditable al principio |

El frontend **no se reescribe**. Sigue siendo el mismo HTML; solo se tocan los
puntos de integración con el servidor. Esto reduce muchísimo el riesgo de la propuesta.

---

## 5. Estimación de recursos (para negociar)

### Almacenamiento de adjuntos

| Supuesto | Valor |
| --- | --- |
| Testers activos | 20 |
| Issues de herramienta por tester/mes | 2 |
| Tamaño medio por issue | 15 MB |
| Retención | 12 meses |
| **Total** | 20 × 2 × 15 MB × 12 ≈ **7,2 GB/año** (+ backups ×2–3) |

Si además se guardan sesiones/reportes en BD: son JSON pequeños (decenas de KB);
incluso 50 000 reportes caben en < 5 GB.

### Cómputo

| Nivel | vCPU | RAM | Disco | Notas |
| --- | --- | --- | --- | --- |
| 1 | 2 | 4 GB | 60 GB SO + 50 GB datos | IIS + API; carga mínima (sirve archivos estáticos) |
| 2 (todo en uno) | 4 | 8 GB | 80 GB SO + 100 GB datos | PostgreSQL con `shared_buffers` ~2 GB |
| 2 (separado) | 2 + 2 | 4 + 8 GB | igual repartido | Lo que suele pedir IT por seguridad |

### Tu tiempo (estimación honesta)

| Fase | Con el curso en paralelo |
| --- | --- |
| Nivel 0 | 1–2 días |
| Nivel 1 (API + IIS + cambios HTML + pruebas) | 3–5 semanas a tiempo parcial |
| Nivel 2 (BD, roles, versiones de config) | 6–10 semanas adicionales |
| Mantenimiento continuo | 2–4 h/semana (updates, soporte, backups verificados) |

---

## 6. Fases de ejecución

### Fase A — Descubrimiento (antes de proponer)
- [ ] Reunión con IT con las preguntas del §7.
- [ ] Inventario: nº de testers, proyectos, volumen esperado de issues.
- [ ] Clasificación de datos: ¿los reportes contienen material confidencial? ¿Qué nivel?
- [ ] Identificar a un "sponsor" (lead de QA / productor) que respalde la propuesta.

### Fase B — Prototipo en tu PC (sin pedir nada a nadie)
- [ ] IIS en Windows 10/11 Pro (o VM con Windows Server evaluación de 180 días).
- [ ] API ASP.NET Core con `GET /api/health` y `POST /api/issues`.
- [ ] Ajustar la comprobación de localhost en el HTML.
- [ ] HTTPS con certificado autofirmado, Windows Auth activado.
- [ ] Prueba con adjuntos de 40 MB. Prueba con 10 envíos simultáneos.
- [ ] Demo grabada de 3 minutos para la propuesta.

### Fase C — Piloto (Nivel 1 en la VM de la empresa)
- [ ] VM aprovisionada por IT, nombre DNS, certificado interno, grupo AD `BugTool-Users`.
- [ ] Runbook de instalación (paso a paso reproducible).
- [ ] 3–5 testers piloto durante 2–4 semanas. Migración de sesiones con Guardar/Cargar sesión.
- [ ] Backup diario de `D:\BugToolData` y **una restauración probada**.

### Fase D — Producción y Nivel 2
- [ ] PostgreSQL, migraciones de esquema versionadas.
- [ ] Panel de publicación de config con versiones y rollback.
- [ ] Roles AD → roles de la app.
- [ ] Documentación de operación y traspaso a IT (quién reinicia, quién actualiza).

---

## 7. Preguntas para IT (llévalas impresas)

**Infraestructura**
1. ¿Hay una VM disponible o hay que solicitarla? ¿Plantilla estándar (versión de Windows Server, Core o Desktop Experience)?
2. ¿Usan IIS habitualmente? ¿Tienen un servidor IIS compartido donde pueda vivir como un sitio más?
3. ¿Política de parches y ventanas de mantenimiento?
4. ¿Qué software de antivirus/EDR corre en servidores? (afecta a carpetas de subida de archivos)

**Red y seguridad**
5. ¿Nombre DNS interno posible (p. ej. `bugtool.empresa.local`)? ¿Quién emite certificados (CA interna)?
6. ¿Debe ser accesible por VPN para gente en remoto?
7. ¿Windows Authentication está permitida para apps internas? ¿O usan Entra ID / SSO?
8. ¿Requisitos para datos confidenciales (cifrado en reposo, BitLocker, retención, auditoría)?
9. ¿Pueden crear una gMSA y un grupo AD para la app?

**Datos**
10. ¿Hay un servidor de bases de datos existente (SQL Server / PostgreSQL) con DBA?
11. ¿Cómo se hacen backups de servidores hoy? ¿Puedo engancharme a esa política?

**Operación**
12. ¿Quién da soporte si el servidor cae fuera de horario? ¿Qué disponibilidad esperan?
13. ¿Puedo tener acceso de administrador a la VM o todo cambio pasa por tickets?
14. ¿Existe un entorno de pruebas/staging?

---

## 8. Riesgos y mitigaciones

| Riesgo | Mitigación |
| --- | --- |
| IT no quiere mantener software interno "de una persona" | Stack estándar Microsoft, runbook, código en Git, sin dependencias exóticas |
| Pérdida de trabajo al cambiar de origen | Guía de migración con Guardar/Cargar sesión; mantener la versión local disponible durante la transición |
| Un CSV roto afecta a todos | Validación existente + publicación solo por `lead`/`admin` + versiones con rollback (Nivel 2) |
| Adjuntos maliciosos | Lista blanca de tipos, nombres reescritos (ya se hace), carpeta sin permisos de ejecución, escaneo del antivirus |
| Te conviertes en punto único de fallo | Documentación, segundo responsable designado, scripts de despliegue reproducibles |
| Expectativa de crecimiento sin recursos | La propuesta por niveles fija qué incluye cada uno y qué requiere el siguiente |

---

## 9. Cómo presentarlo (estructura sugerida de la propuesta)

1. **Problema:** CSV divergentes entre testers, issues de la herramienta en carpetas locales, sin trazabilidad.
2. **Solución por niveles** (diagrama del §2), empezando por algo barato.
3. **Lo que ya existe:** herramienta madura, validación de config, demo AAA, tests con Playwright.
4. **Lo que pido:** recursos del Nivel 1 + X horas/semana de mi tiempo.
5. **Seguridad:** red interna, AD, HTTPS, permisos NTFS, backups.
6. **Métricas de éxito del piloto:** nº de testers, tiempo por reporte, errores de formato en Jira evitados.
7. **Siguiente paso:** piloto de 4 semanas.

Ver [CURSO.md](CURSO.md) para el plan de estudio que acompaña a cada fase.
