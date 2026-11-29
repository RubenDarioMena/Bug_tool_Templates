# Curso enfocado: llevar Bug Tool a un servidor Windows

> Un curso **solo con lo necesario** para ejecutar el [PLAN.md](PLAN.md).
> Cada módulo dice qué aprender, qué **no** aprender todavía, un laboratorio
> aplicado a la propia Bug Tool y un criterio de "listo". Todo se puede practicar
> en tu propio PC antes de tocar un servidor de la empresa.

**Dedicación supuesta:** 6–8 h/semana · **Duración:** ~16 semanas
**Punto de partida asumido:** sabes JavaScript/HTML y PowerShell básico (la herramienta lo demuestra).

---

## Roadmap

```text
Semana  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16
M1 Redes/HTTP   ███
M2 Windows Server     ████
M3 Identidad AD          ███
M4 IIS                      ████
M5 C#/ASP.NET Core             ██████████
M6 SQL                               ██████
M7 PostgreSQL                              ██████
M8 Seguridad          ·  ·  ·  ·  ·  ·  ·  ██      (transversal + bloque final)
M9 Operación                                  █████
M10 Propuesta y traspaso                          ███
        └─ Fase B: prototipo ─┘ └── Fase C: piloto ──┘ └ Fase D ┘
```

**Hitos que coinciden con el plan:**

| Al terminar | Puedes hacer |
| --- | --- |
| Semana 4 | Explicar a IT qué necesitas con su vocabulario (puertos, DNS, certificados, servicios) |
| Semana 8 | Tener la Bug Tool servida por IIS con HTTPS y Windows Auth en tu PC |
| Semana 10 | API propia que reemplaza `BugTool_Server.ps1` → **demo para la propuesta** |
| Semana 14 | Issues y versiones de config guardados en PostgreSQL |
| Semana 16 | Runbook, backups probados y propuesta lista |

### Entorno de laboratorio (montar en la semana 1)

- **Opción A (ligera):** Windows 10/11 Pro → "Activar o desactivar características" → IIS + Hyper-V.
- **Opción B (realista):** VM en Hyper-V con **Windows Server evaluación (180 días, gratis)** desde el Evaluation Center de Microsoft. Ideal: dos VMs, una "app" y una "datos", y una tercera como controlador de dominio para el M3.
- PostgreSQL con el instalador oficial de Windows (EDB) + **pgAdmin** o **DBeaver**.
- .NET SDK (versión LTS actual) + VS Code con la extensión C# Dev Kit (o Visual Studio Community).
- Git, y tu repo clonado.

---

## M1 — Redes y HTTP para quien va a montar un servidor (semanas 1–2)

**Por qué:** hoy la herramienta escucha en `127.0.0.1:8765`. Pasar a
`https://bugtool.empresa.local` implica DNS, puertos, firewall y TLS. Es lo
primero que IT te preguntará.

**Aprender**
- [ ] IP, máscara, red privada vs pública; qué es `127.0.0.1` y por qué el servidor actual no es accesible desde otra máquina.
- [ ] TCP y puertos; `0.0.0.0` vs loopback; puerto 80/443.
- [ ] DNS: registros A y CNAME; DNS interno de AD; `nslookup`, `Resolve-DnsName`.
- [ ] HTTP: métodos, códigos (201, 400, 404, 405, 413, 500 — todos los usa tu servidor), cabeceras, `Content-Length`, `Content-Type`.
- [ ] Subida de archivos: JSON+Base64 (lo que haces hoy) vs `multipart/form-data`; por qué Base64 pesa un 33 % más.
- [ ] HTTPS/TLS: certificado, CA, cadena de confianza, CA interna de empresa; por qué el navegador avisa con un autofirmado.
- [ ] Mismo origen (origin = esquema + host + puerto) y su efecto en `localStorage`.
- [ ] Proxy inverso: qué es y por qué IIS se pone delante de una app.

**No estudiar todavía:** subnetting avanzado, BGP, VLANs, IPv6 en profundidad.

**Laboratorio**
1. Con DevTools (pestaña Network) envía un issue con la herramienta actual y anota método, tamaño del cuerpo, cabeceras y código de respuesta.
2. Ejecuta `Test-NetConnection 127.0.0.1 -Port 8765` y luego desde otra máquina/VM: entiende por qué falla.
3. Calcula el tamaño real del cuerpo para 40 MB de adjuntos y compáralo con el límite de 64 MB del script.

**Recursos:** MDN "HTTP" (developer.mozilla.org/es/docs/Web/HTTP) · Microsoft Learn: "Networking fundamentals" · *Cloudflare Learning Center* (artículos de DNS y TLS).

**Listo cuando:** puedes dibujar en una hoja el camino completo de una petición desde el navegador del tester hasta un archivo en `D:\BugToolData`, nombrando cada pieza.

---

## M2 — Windows Server: lo esencial para operar una app (semanas 3–5)

**Por qué:** vas a vivir en esa máquina (o pedir cosas a quien vive en ella). Necesitas saber dónde mirar cuando algo falla y cuáles son los límites reales.

**Aprender**
- [ ] Ediciones y licencias (Standard vs Datacenter, CALs: pregunta cómo las gestiona la empresa); Server Core vs Desktop Experience.
- [ ] Server Manager, roles y características; instalar con `Install-WindowsFeature`.
- [ ] **Servicios de Windows**: tipos de inicio, cuenta con la que corren, recuperación ante fallos; `Get-Service`, `sc.exe`.
- [ ] **Visor de eventos** (Event Viewer) y `Get-WinEvent`: Application, System, Security.
- [ ] **Permisos NTFS**: herencia, ACL, `icacls`; principio de mínimo privilegio para la carpeta de issues.
- [ ] Windows Firewall con `New-NetFirewallRule`.
- [ ] **PowerShell remoto**: `Enter-PSSession`, `Invoke-Command`, WinRM. (Muchas empresas no dan RDP.)
- [ ] Programador de tareas (para backups y limpiezas).
- [ ] **Límites y rendimiento**: Administrador de tareas, Monitor de recursos, **Performance Monitor** (contadores de CPU, memoria, disco, cola de peticiones de IIS); qué pasa cuando se llena el disco.
- [ ] Windows Update / ventanas de mantenimiento; reinicios y cómo arranca tu app tras un reinicio.
- [ ] BitLocker (cifrado en reposo) a nivel conceptual.

**No estudiar todavía:** Hyper-V clusters, Storage Spaces Direct, DHCP, GPO avanzadas.

**Laboratorio**
1. En tu VM: crea `D:\BugToolData\Issues`, quita la herencia y deja acceso solo a Administradores y a una cuenta `svc-bugtool`.
2. Convierte `BugTool_Server.ps1` en una tarea programada que arranca al iniciar el sistema, reinicia la VM y verifica que vuelve sola. (Es un parche, no la solución final, pero enseña el ciclo de vida.)
3. Llena el disco de datos con un archivo grande (`fsutil file createnew`) y observa qué error da la subida de un issue. Anota el mensaje: así sabrás reconocerlo en producción.
4. Crea un Data Collector Set en Performance Monitor que registre CPU, RAM y disco durante 10 envíos de issues.

**Recursos:** Microsoft Learn: ruta "Windows Server Administration" (módulos de introducción, AZ-800 primeros módulos) · `Get-Help` de PowerShell · Documentación de `icacls`.

**Listo cuando:** puedes, por PowerShell remoto, ver si el servicio de la app está corriendo, leer sus últimos errores del Event Viewer y comprobar espacio en disco, sin abrir el escritorio.

---

## M3 — Identidad: Active Directory y autenticación Windows (semanas 5–6)

**Por qué:** en vez de un campo de texto "nombre o escritorio", el servidor sabrá quién es cada tester sin pedir contraseñas. Además, IT controlará acceso por grupos.

**Aprender**
- [ ] Dominio, controlador de dominio, usuarios, grupos de seguridad, OUs.
- [ ] Kerberos vs NTLM a nivel funcional; qué es un SPN y por qué falla Kerberos cuando el nombre DNS no coincide.
- [ ] **Windows Authentication en navegadores** (zona Intranet, Edge/Chrome con SSO automático).
- [ ] Cuentas de servicio: clásica vs **gMSA**; por qué no usar tu cuenta personal.
- [ ] Autorización por grupos AD (`BugTool-Users`, `BugTool-Leads`, `BugTool-Admins`).
- [ ] Entra ID (Azure AD) y OIDC: solo saber que existe y cuándo lo pedirían.

**No estudiar todavía:** diseño de bosques, federación ADFS, PKI completa.

**Laboratorio**
1. Promociona una VM a controlador de dominio de laboratorio (`lab.local`), une la VM app al dominio.
2. Crea los tres grupos y dos usuarios de prueba; crea una gMSA para la app.
3. (Tras M4) activa Windows Auth en IIS y muestra en la página el usuario autenticado.

**Recursos:** Microsoft Learn: "Introduction to AD DS" · documentación "Group Managed Service Accounts overview".

**Listo cuando:** un usuario del dominio abre la herramienta, no se le pide contraseña y el issue que envía queda firmado con `LAB\usuario`.

---

## M4 — IIS: servir la herramienta en la intranet (semanas 6–8)

**Por qué:** IIS será la puerta de entrada. Muchos problemas de la migración (límites de tamaño, certificados, permisos) se resuelven aquí.

**Aprender**
- [ ] Sitios, **bindings** (host, puerto, certificado), aplicaciones y directorios virtuales.
- [ ] **Application Pools**: identidad, reciclado, qué pasa con la memoria; `ApplicationPoolIdentity` vs gMSA.
- [ ] Archivos estáticos y **tipos MIME** (`.csv` debe servirse como `text/csv; charset=utf-8`).
- [ ] `web.config`: estructura básica.
- [ ] **Límites de petición**: `requestFiltering/requestLimits/@maxAllowedContentLength` (por defecto ~28,6 MB → tu herramienta necesita ≥ 64 MB o cambiar a multipart).
- [ ] Certificados en IIS: importar `.pfx`, binding HTTPS, redirección HTTP→HTTPS.
- [ ] Autenticación en IIS: deshabilitar Anonymous, habilitar Windows.
- [ ] Cabeceras de caché: el HTML usa `cache: "no-store"` para los CSV; configura IIS para que no cachee los CSV pero sí pueda cachear lo demás.
- [ ] Logs de IIS (`C:\inetpub\logs\LogFiles`) y cómo leerlos; códigos `sc-status` y `sc-substatus` (ej. 413, 404.13).
- [ ] **ASP.NET Core Module (ANCM)** / Hosting Bundle: cómo IIS ejecuta una app .NET.
- [ ] Gestión por PowerShell: módulo `IISAdministration` / `WebAdministration`.

**No estudiar todavía:** ARR con granjas de servidores, WebDAV, FTP, Classic ASP.

**Laboratorio**
1. Crea el sitio `BugTool` que sirva el HTML y los 3 CSV. Comprueba que la carga Live funciona (F5).
2. Binding HTTPS con certificado autofirmado y luego con uno emitido por una CA de laboratorio (si montas AD CS) — opcional.
3. Sube un issue de 40 MB: debe fallar con 413/404.13 → arregla el `web.config` → vuelve a probar.
4. Escribe un script `Deploy-BugTool.ps1` que crea el App Pool, el sitio, los bindings y los permisos desde cero. **Este script es parte del entregable del plan.**

**Recursos:** Microsoft Learn: "IIS documentation" (iis.net y learn.microsoft.com/iis) · "Host ASP.NET Core on Windows with IIS".

**Listo cuando:** borras el sitio, ejecutas tu script y todo vuelve a funcionar idéntico en < 2 minutos.

---

## M5 — C# y ASP.NET Core para reemplazar el servidor PowerShell (semanas 7–11)

**Por qué:** `BugTool_Server.ps1` es de un solo hilo y no está pensado para muchos usuarios. Una mini API en ASP.NET Core es estándar, concurrente y soportada por Microsoft. Tu código PowerShell ya tiene la lógica: solo hay que traducirla.

**Aprender (orden sugerido)**
- [ ] **C# para alguien que sabe JS**: tipos, `var`, clases/records, `List<T>`, `Dictionary`, LINQ (≈ `map/filter`), `async/await` (igual que en JS), `null` y nullable reference types, excepciones.
- [ ] Proyecto: `dotnet new web`, `Program.cs`, `dotnet run`, `dotnet publish`.
- [ ] **Minimal APIs**: `app.MapGet`, `app.MapPost`, devolver `Results.Created`, `Results.BadRequest`.
- [ ] Archivos estáticos (`UseStaticFiles`) y archivo por defecto.
- [ ] Binding de JSON a un `record IssueReport(string Name, string Description, List<IssueMedia> Media)`.
- [ ] Validación de entrada (longitudes, tipos) — replicar las reglas del PS1: nombre ≤ 200, descripción ≤ 20 000, nombre de archivo ≤ 240, total ≤ 40 MB.
- [ ] Subida de archivos con `IFormFile` / multipart y límites (`FormOptions`, `RequestSizeLimit`).
- [ ] Manejo seguro de rutas: `Path.GetFileName`, nunca concatenar nombres del usuario.
- [ ] Configuración: `appsettings.json`, `appsettings.Production.json`, variables de entorno (ruta de datos, cadena de conexión).
- [ ] Logging con `ILogger` → Event Log de Windows o archivo.
- [ ] **Autenticación Windows** (`Microsoft.AspNetCore.Authentication.Negotiate` o la integrada de IIS) y `HttpContext.User.Identity.Name`; autorización por rol/grupo.
- [ ] Inyección de dependencias (lo básico: registrar un servicio y recibirlo).
- [ ] Tests: xUnit para la validación; y reutilizar tus tests de Playwright (`tests/issue-report.cjs`) apuntando al nuevo servidor.

**No estudiar todavía:** Blazor, MVC con Razor, SignalR, microservicios, Entity Framework avanzado.

**Laboratorio (el más importante del curso)**
1. **API v1**: `GET /api/health` y `POST /api/issues` con el mismo contrato JSON que hoy, guardando `report.txt`, `report.json` y adjuntos en la misma estructura de carpetas `mm-dd-yy_HH-mm-ss_01`.
2. Cambia en el HTML la comprobación `location.hostname` por una llamada a `/api/health`.
3. Añade el usuario de Windows al `report.json`.
4. Publica en IIS (M4) y ejecuta `tests/issue-report.cjs` contra `https://localhost`.
5. Prueba de concurrencia: 10 envíos simultáneos (un pequeño script con `Promise.all` o `Start-Job`). El PS1 los atiende uno por uno; la API, en paralelo.
6. **API v2 (opcional):** pasar a `multipart/form-data` y eliminar Base64.

**Recursos:** Microsoft Learn: "Get started with C#", "Tutorial: Create a minimal API with ASP.NET Core", "Upload files in ASP.NET Core", "Configure Windows Authentication in ASP.NET Core".

**Listo cuando:** la herramienta funciona en IIS con tu API, los tests de Playwright pasan y puedes grabar la demo de 3 minutos.

---

## M6 — SQL desde cero, aplicado al modelo de la Bug Tool (semanas 10–12)

**Por qué:** antes de PostgreSQL como producto, necesitas el lenguaje y saber modelar. El esquema del PLAN (§3) es tu ejercicio guía.

**Aprender**
- [ ] Modelo relacional: tabla, fila, columna, clave primaria, clave foránea.
- [ ] `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`; `JOIN` (inner/left); `GROUP BY` + `COUNT/SUM`; subconsultas.
- [ ] `INSERT`, `UPDATE`, `DELETE` — y siempre con `WHERE`.
- [ ] DDL: `CREATE TABLE`, tipos (`text`, `bigint`, `boolean`, `timestamptz`), `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`.
- [ ] Normalización hasta 3FN (práctico, no teórico): por qué `media` va en su propia tabla.
- [ ] **Transacciones** (`BEGIN/COMMIT/ROLLBACK`): publicar una versión de config = desactivar la anterior y activar la nueva en una sola transacción.
- [ ] **Índices**: qué son, cuándo ayudan, índice parcial (`one_active_config` del plan).
- [ ] Consultas parametrizadas y **SQL injection** (enlazar con M8).

**No estudiar todavía:** procedimientos almacenados complejos, triggers avanzados, window functions avanzadas (más adelante te serán útiles para métricas).

**Laboratorio**
1. Crea el esquema del PLAN en una BD local.
2. Importa los CSV de la herramienta a tablas temporales (`COPY` / `\copy`) y escribe consultas: ¿cuántos campos tiene cada formulario? ¿qué listas no se usan?
3. Escribe la consulta "issues por usuario por mes" y "versión activa de la config de un proyecto".
4. Simula la publicación de config en una transacción y provoca un error a mitad: comprueba que no queda nada a medias.

**Recursos:** SQLBolt (sqlbolt.com) para la primera semana · PostgreSQL Exercises (pgexercises.com) · "Use The Index, Luke" (use-the-index-luke.com) para índices.

**Listo cuando:** puedes explicar por qué cada tabla, columna y restricción del esquema del plan está ahí, y escribir las 5 consultas que más usará la app sin mirar.

---

## M7 — PostgreSQL en Windows: instalarlo, conectarlo y operarlo (semanas 12–14)

**Por qué:** la BD guardará issues, versiones de config y auditoría. Lo que más se rompe en producción no es el SQL sino la operación: conexiones, permisos, backups, espacio.

**Aprender**
- [ ] Instalación en Windows: servicio `postgresql-x64-NN`, directorio de datos, `psql`, pgAdmin.
- [ ] Archivos clave: **`postgresql.conf`** (`listen_addresses`, `port`, `max_connections`, `shared_buffers`, `work_mem`, `log_*`) y **`pg_hba.conf`** (quién puede conectarse desde dónde y cómo).
- [ ] Roles y permisos: un rol **propietario** del esquema (migraciones) y un rol **de aplicación** con solo `SELECT/INSERT/UPDATE` necesarios. Nunca la app como `postgres`.
- [ ] Tipos útiles: `jsonb` (para sesiones/payloads de la herramienta), `timestamptz`, `GENERATED ALWAYS AS IDENTITY`.
- [ ] Conectar desde .NET: **Npgsql**; acceso a datos con **Dapper** (SQL explícito, más cercano a lo que aprendiste) o EF Core (más mágico). Recomendación: Dapper.
- [ ] Migraciones versionadas de esquema (scripts numerados `001_init.sql`, `002_...`, o una herramienta como DbUp/EF migrations).
- [ ] **Backups**: `pg_dump`/`pg_restore` (lógico, suficiente para empezar); concepto de WAL y PITR (para cuando la BD crezca); **probar restauraciones**.
- [ ] Mantenimiento: `VACUUM`/autovacuum, `ANALYZE`, tamaño de tablas (`pg_total_relation_size`), `pg_stat_activity` para ver conexiones y consultas lentas.
- [ ] **Límites reales**: `max_connections` (100 por defecto), pooling de conexiones (Npgsql ya hace pooling), memoria por conexión, crecimiento de disco, `log_min_duration_statement` para consultas lentas.
- [ ] Firewall: abrir 5432 **solo** desde la IP del servidor app.
- [ ] (Comparativa) qué cambiaría si IT impone SQL Server: SSMS, T-SQL, autenticación integrada.

**No estudiar todavía:** replicación en streaming, Patroni/HA, particionado, extensiones (PostGIS, etc.).

**Laboratorio**
1. Instala PostgreSQL en la VM "datos"; configura `pg_hba.conf` para aceptar solo la VM "app" con `scram-sha-256`.
2. Crea roles `bugtool_owner` y `bugtool_app`; aplica el esquema con `001_init.sql`.
3. Modifica tu API: `POST /api/issues` guarda metadatos en `tool_issue` / `tool_issue_media` (binarios en disco + `sha256`).
4. Endpoint `POST /api/config/{project}` (solo rol lead) que guarda una versión, y `GET /api/config/{project}/{file}.csv` que sirve la activa → el HTML sigue leyendo "CSV" igual que hoy.
5. Tarea programada de `pg_dump` diaria con retención de 14 días. **Borra la BD y restáurala.** Cronométralo.

**Recursos:** Documentación oficial: "Tutorial", "Server Administration" → capítulos de autenticación de clientes (`pg_hba.conf`), roles, backup y restore (postgresql.org/docs/current) · Documentación de Npgsql y Dapper · Libro opcional: *The Art of PostgreSQL* (Dimitri Fontaine).

**Listo cuando:** puedes restaurar la BD completa desde el backup de ayer en tu laboratorio, siguiendo tu propio runbook, sin improvisar.

---

## M8 — Seguridad aplicada (transversal; bloque final semanas 14–15)

**Por qué:** los reportes de un estudio AAA pueden contener material confidencial. Es probablemente la objeción nº 1 que recibirás, y la herramienta hoy se vende justamente por su confidencialidad.

**Aprender**
- [ ] **OWASP Top 10**: sobre todo control de acceso roto, inyección, configuración insegura, componentes vulnerables, fallos de identificación.
- [ ] Subida de archivos segura: lista blanca de extensiones y tipos, tamaño máximo, nombre reescrito (ya lo haces), carpeta fuera del webroot y sin permiso de ejecución.
- [ ] XSS: el HTML pinta texto de los CSV y de los usuarios; revisar que todo se escapa al pasar a un contexto multiusuario.
- [ ] CSRF y por qué importa cuando hay autenticación automática de Windows (añadir token anti-forgery o exigir cabecera personalizada en `POST`).
- [ ] Gestión de secretos: nada de contraseñas en Git; cadena de conexión en variables de entorno o con autenticación integrada.
- [ ] Cabeceras de seguridad: `Content-Security-Policy`, `X-Content-Type-Options`, HSTS.
- [ ] Mínimo privilegio en todas las capas: NTFS, App Pool, rol de BD, grupos AD.
- [ ] Auditoría y retención: qué se registra, cuánto tiempo, quién lo consulta.
- [ ] Actualizaciones: parches de Windows, .NET y PostgreSQL; cómo te enteras de una vulnerabilidad.

**Laboratorio**
1. Intenta subir un archivo llamado `..\..\web.config` y un `.exe` renombrado a `.png`. Documenta qué pasa.
2. Pon en un CSV un valor `<img src=x onerror=alert(1)>` y comprueba si se ejecuta en alguna vista.
3. Rellena una checklist de seguridad (tabla de 15 filas) para adjuntar a la propuesta.

**Recursos:** OWASP Top 10 (owasp.org/Top10) · OWASP "File Upload Cheat Sheet" · Microsoft Learn: "ASP.NET Core security".

**Listo cuando:** puedes responder en 2 minutos a "¿y si alguien sube un virus?", "¿quién puede ver los reportes?" y "¿qué pasa si roban el servidor?".

---

## M9 — Operación: despliegue, monitorización, backups y capacidad (semanas 14–16)

**Por qué:** que funcione el día 1 es fácil. Lo que la empresa evaluará es si funciona el día 200 sin que estés tú.

**Aprender**
- [ ] Despliegue reproducible: `dotnet publish` → carpeta versionada `D:\Apps\BugTool\releases\2026-12-01` → cambio atómico + `app_offline.htm` de ANCM → rollback rápido.
- [ ] Entornos: desarrollo (tu PC) → staging → producción; configuración por entorno.
- [ ] Health checks (`/api/health` comprobando disco y BD) para que IT lo monitorice.
- [ ] Logs estructurados y rotación; dónde mira IT.
- [ ] **Backups 3-2-1** y pruebas de restauración periódicas (archivos + BD).
- [ ] Planificación de capacidad: medir crecimiento de disco mensual, proyectar 12 meses (§5 del plan); alertas al 80 %.
- [ ] Limpieza: política de retención de issues antiguos (tarea programada).
- [ ] CI básico: GitHub Actions ejecutando tus tests de Playwright y `dotnet test` en cada push (no despliega a la empresa; solo verifica).
- [ ] Documentación operativa: **runbook** (instalar, actualizar, reiniciar, restaurar, rotar certificado) y RACI (quién hace qué).
- [ ] Nociones de SLA/RTO/RPO: "si cae, en cuánto se recupera y cuántos datos se pueden perder".

**Laboratorio**
1. Escribe `Update-BugTool.ps1`: publica nueva versión, la activa y permite volver a la anterior con un parámetro.
2. Simula un desastre: elimina la VM app, recrea desde cero con `Deploy-BugTool.ps1` + restauración de datos. Mide el tiempo → ese es tu RTO real.
3. Redacta el runbook completo (≤ 10 páginas).

**Recursos:** Microsoft Learn: "Health checks in ASP.NET Core", "ASP.NET Core Module: app_offline.htm" · Documentación de GitHub Actions.

**Listo cuando:** otra persona puede actualizar y restaurar la herramienta usando solo tu runbook.

---

## M10 — Propuesta, negociación y traspaso (semanas 15–16)

**Aprender / producir**
- [ ] Traducir lo técnico a coste/beneficio: horas ahorradas por reporte, errores de formato evitados, configuración única.
- [ ] Presentación de 10 minutos siguiendo §9 del plan, con la demo grabada.
- [ ] Documento de alcance por nivel: qué incluye, qué no, qué requiere el siguiente. Protege tu tiempo.
- [ ] Acuerdo de soporte: horas semanales asignadas, segundo responsable, qué hace IT y qué haces tú.
- [ ] Métricas del piloto y criterio de éxito/fracaso.

**Listo cuando:** tienes la presentación, la demo, el plan, la checklist de seguridad, la estimación de recursos y el runbook en una carpeta lista para enviar.

---

## Si tienes poco tiempo: ruta mínima (6 semanas)

Si la propuesta se adelanta, estudia solo esto, en este orden, y propón **solo el Nivel 1**:

1. M1 completo (1 semana).
2. M2: servicios, Event Viewer, NTFS, firewall (1 semana).
3. M4 completo (1 semana).
4. M5: C# básico + minimal API + subida de archivos + Windows Auth (2 semanas).
5. M8: subida segura de archivos + checklist (½ semana).
6. M9: despliegue por script + backup de la carpeta + runbook corto (½ semana).

PostgreSQL (M6–M7) se deja para el Nivel 2, una vez aprobado el piloto.

---

## Autoevaluación final

Responde sin mirar apuntes. Si fallas alguna, repasa el módulo indicado.

1. ¿Por qué el `BugTool_Server.ps1` actual no es accesible desde otro PC? (M1)
2. ¿Qué código HTTP y qué subestado de IIS verás si un adjunto supera el límite, y dónde se cambia? (M4)
3. ¿Por qué un tester "pierde" su trabajo al abrir la versión del servidor, y cómo se migra? (M1)
4. ¿Qué cuenta ejecuta la app y qué permisos tiene sobre `D:\BugToolData`? (M2, M3)
5. ¿Qué dos archivos de PostgreSQL controlan desde dónde y cómo se conecta la app? (M7)
6. ¿Por qué los videos no se guardan dentro de la base de datos? (PLAN §3, M7)
7. ¿Cuánto tardas en restaurar todo desde cero y cuántos datos perderías? (M9)
8. ¿Cómo impides que un CSV mal editado rompa la herramienta a todo el equipo? (PLAN §8, M7)
9. ¿Qué haces si llega una vulnerabilidad crítica de .NET un viernes? (M8, M9)
10. ¿Qué pides exactamente a IT para el Nivel 1? (PLAN §2, §7)
