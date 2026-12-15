# YU3DOH Carder · Contrato de Release Hardening R3

**Retorno de RELEASE_DESIGN / RHD-001 a PROJECT_CONTROL / PC-004**  
Encargo `PC-004-RH001-RHD001-DES-R3` · Autoridad `PC-004-RH001-AUTHREQ-001 — GRANTED — BOUNDED` · Modo `STRICT READ-ONLY / TARGETED DOCUMENTARY CORRECTION / REPORT ONLY`.

**Disposición del autor** · **READY FOR INDEPENDENT R3 QA**. RH-01 conserva la disposición oficial **REVISE**. RH-02 sigue **BLOCKED** y RH-03 **NOT STARTED**. Las 31 filas y sus subcasos están **NOT_TESTED**. Los procedimientos de este contrato describen una ejecución posterior condicionada a la admisión de PC-004.

## 1. Custodia, autoridad y admisión

| Referencia | Identidad congelada |
|---|---|
| Repositorio | `KhaosMagnus/YU3DOH-Carder` |
| F · gobierno de la corrección, `meta/project-control` | `ebabfd6bd50823c5a28fc9f7b10dcdf78f6ecf94`, árbol `f51655f90b340bc8177cc6855769401f3cd277e3` |
| C · activación de la QA R1 y único padre de F | `d15bbb62546ffaf50636469f89d85dbc58811f24` |
| G · gobierno de diseño del R1 | `01fac747ee298fae1568abf303d7751e7c26f343` |
| P · producto, `feature/workspace-v0.1` | `e11579950ef7ed20e4b6eeee88f9c3597c1f074b` |
| M · referencia histórica de `main` | `54cc3aad246c89a29f2a18be63c539db68cae041` |

F ordena corregir H01–H04 bajo D03, D05 y D07. El candidato R1 y el dictamen de RQA-001 se recuperaron por F y se contrastaron por bytes, SHA-256 y blob Git contra la ruta de transferencia, el recibo y la disposición. El inventario histórico coincide con los árboles exactos de G y P. Las referencias congeladas gobiernan la revisión. Al admitir una fase posterior, PC-004 identificará el commit de gobierno sucesor autorizado y las referencias esperadas. Toda discrepancia de identidad se registra con el valor observado y el esperado y causa **STOP** y revisión manual.

El Owner estableció la secuencia Roadmap → Hardening → decisión separada sobre `main`. CR-0001 v22 registra F-01 a F-06 integrados, F-07 retirado, F-08 histórico y F-09 implementado. CR-0002 v3 y el cierre de RUN 026 fijan P. DQA-005 concluyó INCONCLUSIVE y DQA-006 emitió PASS al revisar evidencia original de DEV-008 recuperada por DEPLOY-006. El resultado histórico Service 1.088/0/0 y las capturas de ese run conservan su carácter histórico.

PC-004 deberá verificar este original y congelarlo por separado en `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R3.md`. RQA-001 revisará el candidato congelado con la ruta que emita PC-004. RH-02 requiere PASS independiente sobre esos bytes, disposición RH-01 PASS de PC-004, nombramiento de un RHE-001 distinto del revisor y admisión del banco por PC-004. RH-03 requiere congelar la evidencia de RH-02 y revisión por una persona o instancia distinta del ejecutor. Cualquier cambio de producto, permisos, ramas, contacto con proveedores, despliegue o promoción a `main` requiere autoridad separada. Se excluyen los experimentos de PP-002 y los datos reales.

### Banco y evidencia común

En el diseño de este contrato, usar una VM efímera con origen de P protegido, copia Git desechable sin remotos utilizables para escribir e historia suficiente para F04-U15. Verificar árbol, HEAD, limpieza y ambos lockfiles. Separar copia de construcción, fixtures A por prueba y combinación, canario de Workspace B inaccesible al proceso mutador, perfiles de navegador, temporales y evidencia privada. La carta de control dentro de A y el canario B tienen identidades y comparaciones propias. Mantener HOME, TMP y cachés dentro del banco, sin secretos, agentes SSH, montajes personales, NAS, sockets del host ni tokens de publicación. Inventariar con versión y hash la imagen, SO/arquitectura, Node compatible con Service (≥22.12.0), Yarn clásico 1.22.22, Git, ambos navegadores y controladores, cachés y SQLite/better-sqlite3 12.11.1 con ABI compatible. Acreditar el tarball de SheetJS y el precompilado nativo local o compilador, Python, node-gyp y headers locales. El bloqueo de red es anterior a la instalación y persiste hasta Z01. Una descarga necesaria deja el caso BLOCKED.

Servir el `dist` atribuible a G04 desde loopback bajo `/ygocarder/` y Library en `/ygocarder/library/`, con proxy de `/api/v1` al Service local. Registrar ejecutable, hash y configuración de servidor y proxy. Service usa `yarn --cwd workspace-server start` sobre `dist/src/main.js`, con `YU3DOH_WORKSPACE_ROOT` en el fixture del caso, `YU3DOH_WORKSPACE_HOST=127.0.0.1`, `YU3DOH_WORKSPACE_PORT=4312` y `YU3DOH_ENABLED_EXTERNAL_SOURCES` vacía. Prohibidos los listeners abiertos, los túneles y el dev server con `host:true`. Los scripts `deploy`, `predeploy`, `gh-pages`, `build:sentry`, `sentry:sourcemaps`, `publish` y `lint` con `--fix` quedan fuera de la ejecución.

Para toda fila UI, ejecutar Chromium y Firefox reales a 1440×1000, 900×1000 y 390×844 CSS px, DPR 1 y ambas paletas, con la matriz específica de U05/U07/U08/U12 en §6. Repetir las mutaciones con copias independientes. Registrar por ID efectivo operador, J/F/G/P/M, digest R3, intento, reloj UTC de inicio/fin, fixture y perfil, versión y hash de ejecutables, comando, PID, URL, salida esperada/observada y estado. Conservar stdout/stderr completos y códigos de salida. En UI añadir build servido, capturas, DOM/ARIA, consola, fallos de página, red y estados antes/después. Sellar por miembro el tamaño y SHA-256, más recibo externo del manifiesto y del contenedor.

**Severidad y decisión por fila.** C = crítica, A = alta, B = baja solo para observaciones accesorias justificadas. PASS exige el oráculo completo y evidencia atribuible. FAIL exige contradicción observada. BLOCKED identifica el requisito o la ruta que impide completar. UNKNOWN identifica efecto indeterminado. Un FAIL C, escape de red, datos reales, pérdida de atribución, mutación inesperada o efecto incierto de escritura exige **STOP → READBACK → MANUAL REVIEW**, con último ID seguro y originales preservados. Ante FAIL A, REVISE y bloqueo de aceptación. Un caso obligatorio incompleto impide el PASS agregado. Una ruta ordinaria de UI bloqueada conserva su estado aunque exista un resultado instrumental. No hay reintento automático, rollback improvisado ni cambio de base.

Comparar snapshots de dominio ordenados por clave, con revisiones y relaciones. Comprobar origen, locks y B por separado. Para bytes SQLite, detener el escritor o usar respaldo consistente con tratamiento documentado de WAL/SHM. Mantener originales privados por intento y copias saneadas con derivación documentada. Proteger los grants también cuando sean sintéticos. PC-004 verifica extracción, hashes, recuentos y acceso efectivo de QA antes de declarar recibido. Conservar intentos parciales y sellar antes de descartar el banco.

## 2. Matriz de cierre y diferencias frente a R1

| Hallazgo | Tratamiento R1 | Corrección y condición documental de cierre R2 | IDs y criterios |
|---|---|---|---|
| H01 · HIGH | Denegación general y adjudicación posterior de intentos. El script disparado por Carder quedaba sin tratamiento específico. | §3 fija un gate previo a la primera apertura, doble control, evento esperado por navegación, correlación con la frontera, identidad del dist y oráculo funcional. Define STOP/BLOCKED y distingue el 503 local. | A02, G04, U01, U02, U03, U08, Z01 y cualquier fila que abra Carder · D05 |
| H02 · HIGH | Fixtures genéricos de orden/idioma y frase ambigua sobre el aviso Preferred. | §4 fija 53 IDs, orden y páginas exactas, fallback observable, filtro y 503 independientes, selección Preferred y tabla de cuatro respuestas y DOM con procedencia de cada caso. | A03, U04, U10, U11 · D03/D07. U10/U11 conservan la distinción D08. |
| H03 · HIGH | Campo libre, efectos de confirmación abiertos y Variant/Review en una sola secuencia. | §5 fija el nombre EN, revisión, cambios de bloque, grants y procedencia. Divide U14 en dos transacciones con cancelaciones y confirmaciones independientes y lecturas posteriores. | U02, U03, U14 · D03/D07 |
| H04 · HIGH | Alternancia de vista y tema con Detail abierto sin demostrar acceso al control de fondo ni fijar la ventana de observación. | §6 define combinaciones, trayectorias ordinarias, sondas instrumentales identificadas, un contraste claro para descarte y pruebas de foco por teclado genuino. Exige cambio real de radio/atributo y comparación de estado. | U05, U07, U08, U12 · D03/D07 |

El mapeo R1 → R2 conserva cada ID principal, severidad y propósito. Las filas de §7 apuntan a sus oráculos operativos y a la corrección que les afecta. Los sufijos de escenario y combinación son observaciones subordinadas a sus filas principales.

## 3. H01 · Aislamiento previo y Carder

**Evidencia estática en P.** `index.html:31` declara un script asíncrono en `https://scripts.simpleanalyticscdn.com/latest.js`. `vite.config.ts` incluye el HTML de Carder como entrada. La referencia permite anticipar un intento al analizar el HTML cargado. Su presencia en la fuente es la única observación sobre ese recurso en RH-01.

### A02 · Gate previo

1. **Frontera desde la instalación.** Usar una VM efímera con adaptadores de red externos ausentes o desconectados en el hipervisor, loopback del invitado activo y reglas de entrada/salida denegadas por defecto para IPv4 e IPv6. Dentro del banco solo se permite tráfico IPv4 en `lo` con extremos `127.0.0.1` para listeners locales inventariados, proxies y conexiones de suite cuando correspondan. Excluir cualquier DNS en loopback. Para IPv6 aplicar denegación explícita, incluso `::1` en este diseño. Sin NIC virtual activa, bridges, NAT, gateway, rutas por defecto o no locales, reenvío, resolutores accesibles, proxies/PAC/WPAD, túneles o canal de reenvío por sockets compartidos. Fijar perfiles sin DNS seguro/DoH, proxy automático, extensiones ni servicios en segundo plano que eludan la observación. Denegar DNS UDP/TCP 53 y DNS sobre TLS 853, junto con toda ruta de salida no local, que también excluye DoH/QUIC externos.
2. **Prueba de admisión del control.** Registrar configuración del hipervisor, interfaces, rutas y reglas efectivas de ambas familias, listeners, resolver, namespace, contadores y registros de descarte. Antes de producto, correlacionar un listener de control en `127.0.0.1` con una conexión local exitosa. Con el invitado ya desconectado, comprobar denegación o ausencia de ruta para `192.0.2.1` y `2001:db8::1`, y para una resolución de un nombre fijo bajo `.invalid` sin caché ni entrada local. Son vectores reservados para control local de la política. Guardar retorno local, reglas y contadores y ausencia de trama fuera de la VM. Si el kernel rechaza antes del filtro, guardar el rechazo de ruta con la atestación de interfaz y la evidencia de frontera. No sondear ningún destino de producción ni resolver el dominio del CDN. La ausencia de tráfico sin atestación y sin control positivo de loopback es insuficiente.
3. **Control en navegador antes de navegar.** En ambos motores, desde un perfil fresco, instalar en el contexto completo una regla de cancelación previa a despacho para la URL exacta del script, también en ventanas nuevas. Mantener los service workers sin capacidad de interceptar esta prueba, precarga externa deshabilitada y captura de petición y fallo activa antes de abrir Carder. Validar primero el registro del driver en un documento local de control, cuyo recurso ficticio termine bajo `.invalid`, con el invitado ya aislado. Registrar intento, decisión de aborto, ausencia de respuesta y éxito de la carga local. Si el driver del motor carece de alcance al contexto y a popups, o no permite atribuir el bloqueo previo a despacho, **STOP/BLOCKED** para las aperturas de ese motor. El filtro del navegador es adicional a la frontera comprobada. Una URL externa inesperada se bloquea por la frontera y obliga a parar y adjudicar antes de continuar.

### G04 y aperturas · Atribución, decisión y cierre

- G04 inventaría la etiqueta en P, la presencia de la misma URL en el HTML generado y el digest del `dist` servido. Comparar el cuerpo HTML servido por loopback y los recursos locales requeridos contra sus archivos de salida. El servidor entrega el build sin reescritura de HTML, inyección de CSP ni reemplazo, caché o simulación del CDN. Registrar hash final del manifiesto con `generatedAt`, sin usar ese reloj como oráculo de igualdad histórica.
- Antes de cada apertura/reapertura de Carder, incluyendo U01/U02/U03/U08 y U09 si hace el round-trip a Carder, correlacionar ID efectivo, motor, PID, pestaña, URL top-level, iniciador o asociación de frame con el script encontrado en HTML, y hora UTC. El oráculo es intento del recurso como script cancelado antes de DNS/conexión, motivo de bloqueo del motor, ausencia de código HTTP, cuerpo y bytes externos, y evidencia de frontera sin egreso durante la ventana. Una ruta solo Library conserva sus propias trazas y el gate vigente. Los intentos reproducibles del script se atribuyen una vez por navegación donde se solicita. Una ausencia de evento en la navegación fresca exige diagnóstico de las trazas y deja el control sin acreditar.
- RHE-001 revisa el paquete de cada combinación antes de su siguiente acción. U01 exige documento y recursos locales cargados, canvas y controles utilizables, identidad e idioma correctos en el bridge, y Carder independiente utilizable en su perfil de control. U02/U03 exigen el guardado o rechazo previsto y sus lecturas. U08 exige el oráculo de Carder del mismo origen junto al de Library. La cancelación esperada permite continuar con estos pasos únicamente con la frontera y la funcionalidad acreditadas. Aplicar **STOP/BLOCKED** si falla la UI bajo aislamiento, falta atribución del bloqueo o queda incompleta la garantía de no-egreso. Una salida efectiva confirmada es **FAIL C/STOP**.
- El 503 deliberado de U04 es una respuesta HTTP de proxy loopback, con marcador del banco, cuerpo y cabeceras registrables. El bloqueo del script tiene cero respuesta HTTP y cero bytes externos. Distinguir ambos también del corte local de U15.
- Z01 reúne evidencia pre/post de interfaces, rutas, política, controles, logs y cronología con la lista de aperturas y denegaciones asignadas. Coteja la continuidad del control hasta el cierre de navegadores y Service. La evidencia de ausencia de egreso corresponde al banco y a su frontera, no al tráfico de otros procesos del host.

## 4. H02 · Oráculos de búsqueda, idioma y Preferred

### A03 / U04 · Fixture y páginas exactas

Usar un fixture exclusivo de browse poblado con exactamente 53 cartas, sin importar cartas de otros casos. Sembrar UUID fijos en el repositorio sintético antes del caso por la inserción canónica de P que admite ID explícito (`insertCanonicalCard`), completando los demás datos con operaciones canónicas válidas. La fórmula es `00000000-0000-4000-8000-` + entero decimal con 12 dígitos. Para Q01…Q05 usar los enteros 1…5. Para F01…F48 usar 101…148 respectivamente. Guardar valores y hashes de la semilla, respuestas base y estado lógico inicial. La tabla y sus secuencias esperan esos UUID completos, abreviados aquí por los alias indicados.

| ID | Familia | Arquetipo | localized name EN | localized name ES |
|---|---|---|---|---|
| Q01 | MONSTER | RH02_R2_LOCAL | R2 Amber | R2 Zeta |
| Q02 | MONSTER | ninguno | R2 Zeta | R2 Amber |
| Q03 | MONSTER | RH02_R2_LOCAL | R2 Middle | sin localización ES |
| Q04 | MONSTER | RH02_R2_LOCAL | R2 Twin | R2 Twin |
| Q05 | MONSTER | ninguno | R2 Twin | R2 Twin |
| F01…F48 | SPELL | ninguno | R2 Row 01…R2 Row 48 | mismo valor de EN |

Sin JP. Usar contraseñas sintéticas únicas que no contengan los textos buscados. Q03 tiene `available_languages=[EN]` y `display_name=R2 Middle`, `display_language=EN` en las dos preferencias. El resto muestra el nombre de la columna de la preferencia y su `display_language`. El orden de P compara el nombre de presentación normalizado (NFKC, recorte, minúscula en en-US) y desempata por `card_id` ascendente, antes de aplicar `offset/limit`. Q04 precede a Q05 con ambos nombres iguales. La búsqueda consulta cualquier nombre localizado y la contraseña. El idioma elegido determina nombre/orden y conserva la pertenencia.

| Paso real U04 | Parámetros efectivos y resultado esperado |
|---|---|
| Abrir con EN, sin criterios | `limit=50, offset=0, total=53`, Q01, Q03, F01…F48 en ese orden. Paginación indica página 1. |
| Pulsar página 2 con EN | `offset=50, total=53`, Q04, Q05, Q02. |
| Cambiar de EN a ES desde página 2 | La acción vuelve a `offset=0, total=53`. Pág. 1 muestra Q02, Q03, F01…F48. Q03 permanece en el mismo lugar con fallback EN. |
| Pulsar página 2 con ES | `offset=50, total=53`, Q04, Q05, Q01. La unión de ambas páginas de cada idioma contiene los 53 IDs una vez. |
| Buscar `Zeta` con ES | `offset=0, total=2`, Q02, Q01. Q02 se encuentra por EN aunque muestra R2 Amber en ES. |
| Buscar `Middle` con ES | `offset=0, total=1`, exclusivamente Q03 con R2 Middle y `display_language=EN`. |
| Limpiar búsqueda y aplicar MONSTER + RH02_R2_LOCAL con ES | `offset=0, total=3`, Q03, Q04, Q01. Al limpiar familia/arquetipo se restablece la página 1 ES de 53. |
| Introducir `SinCoincidenciasR2` y luego limpiar | Respuesta natural 200, `total=0, items=[]`, sin paginación y texto `No matching cards.` Limpiar restaura página 1 ES y total 53. |
| Abrir el Workspace de browse vacío, READY, sin criterios | Otro fixture inicializado sin cartas, con 200, `total=0, items=[]`, sin paginación y texto `Library is empty.` W01 y el canario B tienen sus propias raíces. |
| Inyectar fallo local en un intento del poblado ES | En proxy loopback, sostener el GET de browse hasta observar `Loading Library…` con el control local y luego devolver HTTP 503 con cabecera `X-RH02-Fixture: U04-503` y cuerpo JSON `{"code":"RH02_U04_LOCAL_503","message":"Synthetic loopback browse failure"}`. Mantener status/facets disponibles. UI muestra `Library request failed` y `Retry`, sin estados vacío/sin coincidencias. Retirar la regla y pulsar Retry. Mismo query, 200 y la página 1 ES prevista. |

Capturar la petición GET `/api/v1/library/cards` con todos sus parámetros y el JSON observado `total/limit/offset/items`, junto a los IDs DOM `data-card-id`, nombres, orden, controles y mensajes. Si hay cancelaciones por cambios rápidos, adjudicar la petición final correlacionada con el DOM estabilizado. El oráculo proviene de la semilla sellada y esta tabla. Las lecturas del producto constituyen el resultado observado.

### U10 / U11 · Estado seleccionado y aviso visible

Para U10 usar una carta por combinación natural, con `TEXT:EN=CONFIRMED`, selección EN y editor limpio. Usar UUID sintéticos del mismo prefijo de A03 con enteros 201/202/203 y variantes 211/212/213 respectivamente. Fijar preferencia explícita a esa variante en la semilla y guardar activos locales resolubles e inventariados para BS/OF según la tabla; dejar BG ausente. Abrir Detail → Variants / Assets y verificar que el selector Art Variant muestra precisamente la Preferred. Capturar `GET /api/v1/library/cards/{id}/variants`, incluida `preferred_variant_id`, la variante y las composiciones con sus fuentes. Comparar contra el DOM del panel `Open in Carder` y los botones; comprobar que visualizar o seleccionar no altera preferencia, readiness o revisión.

| ID efectivo | Roles y respuesta esperada | Aviso de indisponibilidad y controles |
|---|---|---|
| U10-00 | Sin BS/BG/OF resolubles. STANDARD y OVERFRAME INCOMPLETE, fuentes vacías. | Advertencia `Preferred Variant: STANDARD and OVERFRAME unavailable. It remains selected; choose another variant manually if needed.` Ambos botones inhabilitados. |
| U10-10 | BS resoluble. STANDARD READY con [BS]; OVERFRAME INCOMPLETE con fuentes vacías. | Advertencia `Preferred Variant: OVERFRAME unavailable; STANDARD remains available. It remains selected; choose another variant manually if needed.` Standard habilitado, Overframe inhabilitado. |
| U10-11 | BS y OF resolubles. STANDARD READY con [BS]; OVERFRAME READY con [BS, OF]. | Cero advertencias de indisponibilidad en el panel. El aviso informativo `Preferred Variant selected: {display_label}` sigue siendo válido y distinto. Ambos botones habilitados. |
| U11-01 | **SYNTHETIC / formatter y presentación**. Inyectar en montaje aislado (STANDARD INCOMPLETE, OVERFRAME READY) para una variante identificada y seleccionada como Preferred, con EN confirmado y editor limpio. | Formateador y DOM deben devolver `Preferred Variant: STANDARD unavailable; OVERFRAME remains available. It remains selected; choose another variant manually if needed.` Standard inhabilitado, Overframe habilitado en la presentación. No accionar lanzamiento. |

Para U10, verificar clase/rol y texto exacto del aviso y comparar la existencia de la indicación informativa por separado. U11 adjunta el input exacto y el resultado del formateador o componente, manifiesto y hash del arnés aislado y DOM capturado. Su fuente es la entrada sintética y carece de recibo del Service. El código de readiness de P hace que OVERFRAME READY implique STANDARD READY. U11 acredita presentación y contraste en su arnés y tiene cero crédito E2E Service, guardado o persistencia.

## 5. H03 · Guardados, revisión y lecturas independientes

### Semillas y comprobación común

Los enteros de esta sección usan la fórmula de UUID de §4. Usar un Workspace A nuevo por subcaso, con la misma semilla dentro de cada par cancelación/confirmación. Crear el registro canónico con revisión 1 y sembrar el estado válido mediante una sola mutación para llegar a revisión `"2"`. Precondición READY de lectura/escritura, sin mantenimiento, editor y Batch inactivos, ningún otro escritor y variantes locales resueltas. El oráculo inicial se congela antes de operar. Si revisión, bloque o concesión iniciales difieren, detener el caso y corregir la preparación con autorización del ejecutor, sin ajustar el oráculo al resultado observado.

En U02/U03, carta 301, control 302 y variante 303 de la 301. Usar `MONSTER` con `summonKind=MAIN_DECK`, Level 4, `rank=null`, LIGHT/DRAGON registrados, ATK/DEF 1000/1000, `abilities=[EFFECT]`, sin péndulo ni Link Markers, y contraseña sintética válida. Nombre EN inicial `R2 Origin`, card_text `R2 English text`, pendulum_text null. Nombre ES `R2 Origen` y card_text `R2 Texto`. STRUCTURE, TEXT:EN y TEXT:ES confirmados mediante procedencia MANUAL de semilla. Variante 303 resuelve BS y se abre con STANDARD y EN. Carta 302 con nombre EN `R2 Control` y revisión `"2"`. Guardar su snapshot completo y el de B por separado. Aplicar el recibo de procedencia siguiente en cada copia.

**Recibo obligatorio U02/U03 · R2-Q02.** Vincular cada PREPARE a su iniciador (Library o arranque Carder), ID de solicitud y respuesta, pestaña/documento, invocación, runtime, intento y hora UTC. Registrar carta 301, idioma EN, revisión 2 y contexto 303/STANDARD. Identificar como gL el `identity.write_grant` de la preparación previa de Library, si existe. Registrar aparte todas las preparaciones de Carder. Solo se atribuye g0 al valor de la respuesta del arranque efectivamente adoptado en `session.write.grant` y enviado como `write_grant` del POST original de esa pestaña. Demostrar por huellas iguales la cadena respuesta → sesión → POST y distinguir gL de g0 aun con idéntico alcance. En cancelación se registra la adopción y ausencia de POST, sin imputar consumo. Guardar valores y cuerpos crudos solo bajo custodia privada. En recibos compartidos usar alias y SHA-256 de los valores exactos, con IDs de correlación y huella del cuerpo. La mera cronología es insuficiente.

Si falta un enlace o se mezclan pestañas, grants o copias, marcar BLOCKED/INCONCLUSIVE por atribución y detener el subcaso. Un código HTTP aislado no demuestra el oráculo. Con la cadena probada, una respuesta o mutación contraria al oráculo constituye FAIL crítico. Ante efecto incierto rige STOP/UNKNOWN.

La evidencia durable exige cerrar la superficie que escribió, abrir Detail nuevo desde Library y hacer una lectura GET de detalle desde un cliente independiente de la respuesta de escritura, junto a una lectura de variantes y un snapshot lógico cuando el oráculo afecte activos o preferencias. Para U02 confirmar persistencia tras reinicio limpio del Service en la misma raíz y sin usar el grant del runtime anterior. En los demás subcasos hacer la lectura inmediatamente en el runtime del caso y antes de cualquier reinicio necesario para control de archivos. En cada lectura comparar todos los valores y revisiones esperados, demás idiomas/bloques, procedencias, preferencias, activos, la carta de control y el canario B.

### U02 · Save to Workspace con TEXT:EN inicialmente confirmado

1. Abrir la sesión desde el Detail por EN y STANDARD con §3. Cambiar solamente `name` del idioma activo a `R2 Carder Win`. El texto base, la estructura, la selección de variante y los valores de otros idiomas son los iniciales.
2. Pulsar `Save to Workspace`. Debe aparecer el diálogo `Confirm Workspace save` identificando únicamente `TEXT:EN` como bloque que pasará a DRAFT. En la rama de cancelación independiente, cancelar y comprobar cero POST de escritura, revisión 2, bloque CONFIRMED, nombre inicial y procedencias intactas. En la rama positiva, accionar `Acknowledge and Save to Workspace` una vez.
3. Capturar el único `POST /api/v1/carder/write-back` positivo de la carta 301 en EN, con revisión 2, g0, proyección con el único delta de nombre y `acknowledge_move_to_draft=["TEXT:EN"]`. Esperar HTTP 200, `changed=true`, `previous_revision="2"`, `revision="3"`, `changed_blocks=["TEXT:EN"]`, `moved_to_draft=["TEXT:EN"]` y grant g1 distinto de g0, ligado a revisión 3. Cotejar por huella el write_grant de esa respuesta 200 con el nuevo state.grant adoptado por esa sesión antes de cerrarla. Ambos deben ser g1. El grant g0 queda revocado. Cotejar la revocación en el runtime con lectura de registro privado o con el caso de rotación/revocación de G08 separado, sin repetir el guardado. El indicador Carder muestra guardado, revisión 3 y los bloques. La comparación de proyección usa valores normalizados de la sesión y el mismo origen.
4. El estado durable esperado es nombre EN `R2 Carder Win`, TEXT:EN DRAFT y referencia de procedencia de confirmación de ese estado en null. Preservar historial anterior y añadir exactamente un evento `BLOCK / TEXT:EN / CARDER_WRITE_BACK`, sin nueva procedencia para otros bloques. STRUCTURE y TEXT:ES siguen CONFIRMED con sus referencias. Conservan valor los campos EN restantes, ES, JP ausente, clasificación, relaciones, estructura, preferencia, variante, activos y control. Tras reinicio, Library Detail y GET independiente muestran esos valores. En Open in Carder solo los idiomas confirmados son elegibles. EN queda fuera de esa selección y el nombre EN nuevo se verifica en Detail y GET. Reabrir Carder por ES/303/STANDARD para comprobar el idioma de control y la revisión 3, aplicando §3 sin reconfirmar EN.

### U03 · Library-first y no-op en copias separadas

**U03-conflicto.** Preparar Carder en revisión 2 con g0, y dejar por guardar, solo en Carder, el nombre EN `R2 Stale Carder`. En Library, desde su Detail de la revisión 2, editar el nombre EN a `R2 Library Win` y elegir `Move to Draft and Save` para TEXT:EN. Capturar un PATCH `/api/v1/library/cards/{id}` con `expected_revision="2"`, localizaciones y transición TEXT:EN a DRAFT. El recibo 200 y el GET intermedio independiente deben mostrar revisión 3, nombre EN `R2 Library Win`, TEXT:EN DRAFT y referencia de confirmación nula. La transición DRAFT conserva el historial y carece de un evento de reconfirmación. Congelar ese estado ganado antes de intentar el guardado de Carder. Sellar el g0 adoptado antes de la carrera. Atribuir por separado cualquier preparación de Library y su PATCH ganador. Mantener la misma pestaña de Carder hasta el POST, sin nueva preparación ni sustitución de g0.

Desde la pestaña Carder aún en revisión 2, accionar guardado y reconocer únicamente TEXT:EN según su sesión. El POST cuya huella de grant coincide con el g0 de esa pestaña en revisión 2 devuelve 409 `REVISION_CONFLICT`. No se entrega g1 ni se rota el grant en ese rechazo. La UI marca obsoleta la sesión, inhabilita su guardado e indica reapertura explícita. El estado después del rechazo coincide íntegramente con el estado ganado por Library, sin procedencia `CARDER_WRITE_BACK`, revisión 4 ni escritura adicional. Registrar una lectura de Detail nuevo, GET independiente y control 302. No repetir la escritura ni reabrir automáticamente al perder certeza.

**U03-no-op y replay.** Partir de la semilla revisión 2 en otra copia, abrir por EN/303/STANDARD con un g0 propio y usar `Save to Workspace` con la proyección inicial íntegra, sin reconocimiento. Esperar 200, `changed=false`, `previous_revision="2"`, `revision="2"`, listas de bloques vacías y g1 distinto en la misma revisión. El estado persistido entero coincide con el previo. La UI indica `Unchanged` y adopta g1. Exigir huella del grant de la respuesta 200 igual a la de la sesión actualizada y distinta de g0. Sellar la huella del cuerpo original y el ID del 200 que consumió g0. Comprobar la revocación con la cobertura Service de G08/RUN017 y un recibo de replay controlado del propio subcaso en el banco, antes de reiniciar y con el mismo payload no-op original y g0. Para este único replay API instrumental exigir mismo runtime, antes del vencimiento original, sin PREPARE adicional, reinicio ni expulsión del registro. Correlacionar los dos IDs de POST y exigir identidad byte a byte del cuerpo y del g0 consumido, excluyendo gL y g1. Si se usó gL, que puede seguir vigente, o hay otra causa posible de invalidación, clasificar BLOCKED/INCONCLUSIVE por atribución. Solo con esta evidencia esperar un único 403 `NO_WORKSPACE_CARDER_SESSION`, sin cambio ni grant de reemplazo. Etiquetar ese POST como comprobación API instrumental deliberada, separada del clic normal, con recibo y lectura posterior propios. El replay previsto usa un grant revocado en una copia aislada y no sirve para recuperar una operación incierta.

### U14 · Dos operaciones con recibos y estados independientes

| Subcaso | Estado inicial y acción | Resultado y lectura posterior |
|---|---|---|
| U14-V-cancel | Carta 311 rev. 2, control 313 rev. 2, variantes 321 y 322 de 311, ambas con BS listo y OF ausente. Preferencia inicial 321 y fila de preferencia inventariada. Detail limpio. En 322 accionar `Set Preferred`. Guardar GET de variantes con token t0 y usar `Review lifecycle`; la revisión de PREFERRED es local en el controlador y conduce a CONFIRMING. Cancelar antes de confirmar. | Ningún POST `preferred-variant` ni PATCH canónico. GET nuevo de variantes y detalle, reabrir Detail y comparar la fila de preferencia con el snapshot inicial. Preferencia 321, t0 estable con banco quieto, readiness, rev. 2, confirmaciones y activos intactos. |
| U14-V-confirm | Otra copia exacta del estado U14-V. Repetir selección de 322, lectura y revisión local. Accionar `Confirm preferred` una vez. | Un POST `/api/v1/library/cards/{id}/preferred-variant` con `preferred_variant_id=322` (UUID completo) y el `expected_state_token` de su propio GET. HTTP 200 con `operation=PREFERRED`, `changed=true`, preferencia 322, token t1 distinto de t0 y comparación obligatoria por ID y rol descrita bajo la tabla. Puede cambiar únicamente la fila de preferencia de la 311 y su revisión/sello propios. La revisión canónica sigue en 2 y se conserva procedencia. GET nuevo de variantes y detalle y reapertura muestran 322, incluida su presencia como Preferred en el selector/tarjeta de variante. Control 313 con dominio intacto y token global actualizado. |
| U14-B-cancel | Carta 312 rev. 2 con TEXT:EN DRAFT, estructura y localización EN válidas, control 313. Guardar antes del caso un cambio convencional de nombre EN de `R2 Review Initial` a `R2 Reviewed Text` por Library. El PATCH de preparación termina en 200, revisión 3 y bloque DRAFT. Sellar ese snapshot validado. En una copia del estado posterior, con editor cerrado y sin cambios activos, pulsar `Review / Confirm TEXT:EN`. El montaje emite POST a confirmation-review con `block=TEXT:EN`, `expected_revision="3"`. Esperar 200, misma carta/bloque/revisión, `state=DRAFT`, `confirmable=true`, `validation.status=PASS`. Cancelar tras recibir la revisión y antes de confirmar. | Una revisión de solo lectura, cero PATCH de confirmación. GET nuevo y Detail reabierto muestran el nombre **ya guardado** `R2 Reviewed Text`, rev. 3 y DRAFT. Procedencia, control y demás estado iguales al snapshot posterior al guardado. |
| U14-B-confirm | Otra copia independiente del snapshot U14-B rev. 3. Abrir la revisión del mismo bloque con el mismo preflight. Tras 200 PASS, fijar source kind `MANUAL`, source ref `RH02-U14` y note `R2 review`, y accionar `Confirm block` una vez. | Un PATCH `/api/v1/library/cards/{id}` con `expected_revision="3"` y solo una confirmación TEXT:EN → CONFIRMED con aquella procedencia. HTTP 200, rev. 4, nombre guardado intacto y un nuevo evento `BLOCK / TEXT:EN / MANUAL` asociado por `provenance_id` a la confirmación. GET nuevo de detalle y variantes, Detail reabierto y control sin cambios ajenos a la confirmación autorizada. |

**Comparación U14-V · R2-Q01.** En cada copia sintética, mantener un único runtime QUIET sin operaciones concurrentes. Conservar con UTC, ID de petición y huella los GET previos de 311 y 313, el POST cuando proceda y los GET posteriores independientes. Sellar t0 no vacío de la raíz del GET previo de 311. Exigirlo también en cada rol y en la lectura de control. En cancelación exigir 321, t0 en raíz y todos los roles, fila de preferencia y revisiones intactas. En confirmación el POST lleva t0. La respuesta 200 entrega t1 nuevo y no vacío. Tanto esa respuesta como el GET posterior de 311 deben mostrar 322 y t1 en `expected_state_token` de raíz y de cada `variants[*].roles.{BS,BG,OF}.expected_state_token`, incluso en slots EMPTY. Rechazar todo t0 residual, ausencia o divergencia. La fila de preferencia existente de 311 recibe un UUID de revisión distinto y registra updated_at de la operación. La carta conserva revisión 2.

Comparar conjuntos exactos de variantes sin duplicados por (card_id, variant_id) y roles por (card_id, variant_id, rol), exigiendo BS, BG y OF por variante. Conservar variant_key, display_label, standard y overframe con state y sources. En cada rol, tras verificar el token, excluir exclusivamente ese campo del cotejo profundo. Exigir igualdad de slot_state, asset completo o null, candidates con presencia, orden y contenido, issues con code y message y todo campo adicional. Cotejar también bindings, identidades, rutas, hashes de archivos y activos, procedencia y revisiones. Para 313 y cualquier otra carta del mismo Workspace, la preferencia y el dominio se conservan y los campos de token global presentes en la lectura de variantes siguen el mismo t0→t1, o t0 en cancelación. Tras reiniciar cambia la clave HMAC. Comparar el dominio durable y la coherencia interna de la nueva lectura, sin exigir igualdad opaca entre runtimes. Con evidencia completa, token incorrecto o delta ajeno implica FAIL crítico y STOP. Interferencia o trazabilidad insuficiente impide adjudicar el caso y exige STOP con BLOCKED/INCONCLUSIVE.

El POST de Review devuelve una evaluación de los datos persistidos y el PATCH de confirmación modifica la tarjeta. Los recibos se conservan por separado junto al PATCH previo de U14-B y al POST de U14-V. Registrar ausencia de llamadas mutadoras en las dos cancelaciones. Exigir todos los subcasos para adjudicar U14. Si una llamada queda incierta, aplicar STOP y comparar por lectura antes de considerar otro intento.

## 6. H04 · Detail Drawer, tema, vista y accesibilidad

### Manifiesto de combinaciones

El ID efectivo registra fila, motor real y versión, viewport, tema inicial y final, escenario, método y perfil. Registrar ancho/alto CSS, DPR, escala, zoom, preferencia OS emulada o efectiva, clave de almacenamiento antes/después y condición de la instrumentación. Cada combinación de la tabla se expande sobre los seis pares motor × viewport indicados en §1. Una flecha describe el estado observado exigido al lado del estado de entrada. En escenarios sin transición, registrar igualdad explícita.

| ID | Tema inicial → final | Vista y almacenamiento | Escenarios por cada par motor × viewport |
|---|---|---|---|
| U05 | LIGHT → LIGHT y DARK → DARK | Perfil fresco con valor válido; LIST por defecto. En copias independientes LIST → GRID y GRID → LIST, estableciendo GRID por UI antes de la segunda. | `cerrado`, `abierto-usuario`, `abierto-instrumental` cuando la acción ordinaria resulte inaccesible, y `cerrar-reabrir`. |
| U07 | Según tabla de perfiles de abajo | Nuevo perfil por fila y preferencia OS Light y Dark por separado. | `arranque`, `alternar-recargar` donde aplique, `fallo-escritura`. |
| U08 | LIGHT → DARK y DARK → LIGHT | Valor válido inicial de la paleta indicada. Cambiar el tema sin variar la vista. | `abierto-usuario`, `abierto-instrumental` cuando corresponda, `cerrar-reabrir` con descarte y `carder-mismo-origen`. |
| U12 | LIGHT → LIGHT y DARK → DARK en recorrido base. LIGHT → DARK y DARK → LIGHT al operar el selector. | Valor válido inicial. Incluir LIST y GRID en pasos de navegación y probar también con Drawer/Modal activos. | Recorrido real de teclado en ambas paletas, con activación de vista y tema, apertura/cierre/retorno y foco; sin método instrumental para adjudicarlo. |

**Estado reproducible de U05/U08.** Usar una copia de A03 con Q04 MONSTER de Level 4 y `summonKind=MAIN_DECK` y estructura válida. Con preferencia ES y búsqueda `R2`, seleccionar Q02 en página 1 por su checkbox. Pasar a página 2, que muestra Q04, Q05 y Q01, y seleccionar Q04. El estado inicial es `Batch={Q02,Q04}`, revisiones de Batch iguales a las revisiones selladas de ambas cartas, `Hidden from current view: 1` (Q02), página 2, ES y query `R2`. Abrir Q04 por su propio botón de Detail sin alterar la selección.

En U08, entrar a Edit y usar teclado para poner Level 13 manteniendo el Detail abierto. Registrar borrador sucio, campo 13, `aria-invalid=true`, error de rango del editor y revisión del estado persistido (Level 4). Identificar el borrador de UI por Q04, su revisión y continuidad de la instancia del editor. El borrador local no tiene ID de dominio distinto.

### Accionamiento ordinario y sondas

Los controles de tema están en la cabecera y los radios View en el listado. Detail monta un Drawer de 720 CSS px con `destroyOnClose`. Su cobertura y alcance reales se determinan por motor y ancho, también a 390. Para cada control y cada par motor/viewport, adquirir el oráculo de entrada con el Drawer en el estado exigido y sin modal adicional. Con ratón, registrar si el área visible del control recibe hit-test y clic sin atravesar la máscara. Con teclado, partir de foco real dentro del Drawer y recorrer Tab y Shift+Tab hasta retorno al primer control de la secuencia o hasta el límite de elementos tabulables observados. Si el control recibe foco ordinario, usar Space, Enter o flechas según su semántica. Guardar foco antes/después, rectángulos, hit-test y eventos del dispositivo o del driver mediante entradas genuinas. Registrar por separado si el Drawer se cerró como efecto de la interacción. La transición con Drawer abierto solo se adjudica si éste permanece abierto y conserva la misma carta y editor en toda la ventana.

Si el fondo no es accionable, registrar la causa observada y **BLOCKED** para la interacción ordinaria con Drawer abierto. En una copia nueva reproducir el estado y accionar el radio DOM habilitado mediante activación DOM programática del arnés, manteniendo el build, Drawer y estado montados. Etiquetar **INTERNAL/INSTRUMENTAL** y conservar selector, llamada y eventos observados; se exige el mismo camino de control de la app y el cambio verdadero de selección. No simular el resultado escribiendo el atributo de tema, el almacenamiento, el DOM final, el estado React o las respuestas Service. Si el radio no produce la transición con el Drawer montado, la sonda queda BLOCKED y preserva la evidencia del intento. Este resultado califica conservación interna. La adjudicación de accesibilidad U12 usa solo interacciones ordinarias.

El camino real `cerrar-reabrir` usa controles efectivos de la UI. Cerrar con editor limpio, cambiar vista o tema y volver a abrir por el botón de Q04. En U08 sucio, accionar el cierre y verificar `Discard unsaved changes?`. Cancelar primero, con el Drawer abierto y mismo borrador/valor/error. Volver a intentar cierre y confirmar `Discard` explícitamente. En el listado cambiar tema y reabrir Q04. Debe reconstruirse el editor desde la revisión persistida, Level 4 y sin el error local de Level 13. El estado de filtros, página y Batch se conserva mientras se cierra, alterna y reabre. Documentar las lecturas de reapertura por separado del cambio de tema/vista y verificar cero mutaciones canónicas. Este camino acredita navegación ordinaria y descarte consentido.

### U05 y U08 · Estado y ventana

Abrir captura antes de iniciar el recorrido y comprobar que registra cargas locales de browse/detail y eventos de navegador. Para cada alternancia, fijar baseline después de que terminen browse, Detail y variantes; armar una ventana delimitada por la acción de alternar y la estabilización observable del render, documentando los tiempos y drenaje de la cola. Mantener observación activa durante la ventana y confirmar después que captura de nuevo una lectura local atribuible en el mismo contexto. Las comprobaciones de lectura y las aperturas posteriores quedan fuera de la ventana. No tomar una ventana sin evidencia de funcionamiento del capturador como prueba de cero peticiones.

- **U05.** Comprobar que cambia el radio seleccionado y la disposición renderizada: LIST una columna y GRID 3/2/1 a 1440/900/390. Medir ancho del documento y columnas, con `scrollWidth <= clientWidth` del documento. Con Drawer abierto, conservar el mismo Detail. En la alternancia conservar IDs/orden, filtros, total, página, revisión, selección y contadores Batch. Registrar el contexto si el Drawer oscurece la salida. Lecturas y snapshots de dominio no muestran ninguna escritura.
- **U08.** Observar transición del radio seleccionado y del atributo raíz `data-yu3doh-library-theme`, y exactamente la escritura esperada del valor de la clave del tema en el escenario estable con almacenamiento válido. Para alternancia con Drawer montado, comparar ID de carta/borrador, instancia, revisión, Level 13, estado sucio, texto de error y ARIA, IDs/orden/total, filtros/página, Batch con los mismos IDs/revisiones/ocultos y readiness persistido. En la ventana exclusiva de alternancia debe haber cero peticiones a `/api/v1` y cero mutaciones de dominio. Las lecturas que verifican igualdad se hacen después de cerrar la ventana. Comprobar el estado Batch por UI con capturas y un recibo/snapshot de selección de solo lectura que identifique `expected_revision` en el arnés; distinguirlo de la instrumentación usada para activar el control.
- **U08-Carder.** En el mismo perfil/origen y con la clave de Library presente, abrir un documento Carder independiente con §3, sin presentar la apertura como parte del cambio de tema. Registrar el documento y vigilar desde inicio acceso a la clave objetivo. Carder renderiza utilizable, raíz sin `data-yu3doh-library-theme`, cero lecturas/escrituras de la clave de Library y sin estilo de tema Library aplicado. Acreditar aislamiento de estilos con rutas de CSS y selectores efectivos. Leer luego el estado canónico y el control. Los defaults propios de Carder se comparan dentro de su documento.

### U07 · Perfiles de arranque y escritura

Cada perfil corre con preferencia OS Light y Dark por separado. Instrumentar la clave `yu3doh.library.theme.v1` desde antes de ejecutar scripts de producto. Sembrar antes de armar el contador y documentar el valor subyacente por una lectura del arnés registrada aparte. El atributo raíz debe estar aplicado antes del primer contenido React de Library. Capturar el orden observable del atributo y del primer contenido, primer estado del radio y cero intentos de escritura de producto en el arranque.

| Perfil | Almacenamiento inicial | Primer atributo/radio | Acción y resultado |
|---|---|---|---|
| U07-ausente | Clave ausente | DARK | Verificar clave ausente y cero escrituras en arranque. Seleccionar Light; radio y atributo LIGHT, una escritura LIGHT; recarga LIGHT sin nueva escritura de arranque. |
| U07-inválido | Literal `BOGUS` | DARK | Verificar que el arranque deja BOGUS. Seleccionar Light; atributo/radio y clave LIGHT. Recarga LIGHT sin escritura de arranque. |
| U07-lectura | Lectura de la clave arroja con LIGHT sembrado | DARK | Verificar el catch y cero escrituras. Retirar el fallo, iniciar nuevo documento y observar LIGHT. Añadir una entrada con acceso a `window.localStorage` denegado en arranque, con el mismo DARK y cero escrituras. |
| U07-válido-D | DARK válido | DARK | Seleccionar Light; atributo/radio LIGHT y una escritura LIGHT. Recarga LIGHT sin escritura adicional de arranque. |
| U07-válido-L | LIGHT válido | LIGHT | Seleccionar Dark; atributo/radio DARK y una escritura DARK. Recarga DARK sin escritura adicional de arranque. |
| U07-escritura-D | DARK válido; falla setItem solo para la clave | DARK | Seleccionar Light; atributo/radio LIGHT temporal, un intento fallido, clave sigue DARK. Mostrar `Theme preference could not be saved; this selection is temporary.` en el status con aria-live polite. Recarga vuelve a DARK. |
| U07-escritura-L | LIGHT válido; mismo fallo | LIGHT | Seleccionar Dark; atributo/radio DARK temporal, un intento fallido, clave sigue LIGHT y mismo aviso. Recarga vuelve a LIGHT. |

Comprobar ausencia de opción Auto/System y que variar OS entre perfiles con el mismo almacenamiento deja igual el resultado esperado. En los fallos, el arnés induce y registra exactamente el punto de fallo. El cambio normal de radio es ordinario. Conservar estado de raíz, selección, traza de almacenamiento y DOM/ARIA tras cada paso. El caso Carder del mismo origen pertenece a U08.

### U12 · Recorrido real por teclado

1. Desde Library sin Drawer, recorrer Tab/Shift+Tab y operar búsqueda, filtros Select y View, checkbox Batch y tema con la tecla pertinente. Verificar etiquetas, radios checked, orden de tabulación, foco visible y transición de valor. Abrir un Select con teclado, elegir opción y cerrar/restaurar foco con Escape o cierre previsto. Operar el control de detalle de Q04 y registrar transferencia de foco al Drawer, su nombre/rol y acceso al control de cierre en cada viewport.
2. Con Drawer activo, recorrer controles visibles, Select, Link Markers en el fixture LINK y el acceso a Variant Lifecycle y Review/Confirm en sus propias semillas. Para avisos Preferred registrar texto y rol disponible en árbol de accesibilidad; un aviso informativo puede carecer de foco propio. Para un modal activo, comprobar foco dentro de la superficie, recorrido y cierre accesible, incluido si Escape cancela o el botón de cancelación es necesario. Si el formulario está sucio, comprobar el modal de descarte, cancelar y verificar que se recupera foco en el contexto apropiado. Después cerrar en forma explícita y verificar retorno a un control lógico del Drawer o listado, según qué superficie siga abierta.
3. Con Drawer abierto registrar la alcanzabilidad real de View/Theme por teclado según §6. Con máscara o comportamiento modal que impida acceso al fondo, registrar el bloqueo de esa subruta y ejecutar con teclado el camino de cierre/reapertura cuando sea posible. Si una ruta ordinaria exigida carece de acceso o cierre a 390, documentar exactamente la superficie, foco y razón, y adjudicar BLOCKED para la subruta requerida, o FAIL ante una contradicción demostrada del oráculo de accesibilidad. No hay crédito de acceso por `element.click()`, click forzado, `focus()` de arnés ni inyección de teclado sobre un elemento sin foco real.

Guardar paso/tecla, `activeElement` previo y posterior, geometría, screenshots, roles, nombres, estados y orden efectivos. Mantener el recorrido en lectura/cancelación. La prueba de escritura correspondiente se adjudica en su ID propio. El flujo requiere salida accesible y ausencia de trampa fuera de una superficie modal.

## 7. Matriz de las 31 pruebas RH-02

Todos los IDs de R1 se mapean por identidad al mismo ID en R3. Cada fila tiene estado inicial **NOT_TESTED**. Los procedimientos y evidencia comunes están en §1 y se aplican también a filas sin cambios de diseño.

| ID R1 → R3 | Sev. | Método futuro | Oráculo y evidencia particular |
|---|---|---|---|
| A01 | C | PC-004 coteja refs por lectura independiente. RHE compara HEAD, árbol y locks con P. Verificar localmente el objeto e07140d5a9555a17b7b2306a45625c14adfafc8e para F04-U15. | Identidades, fuente limpia, objeto/árbol histórico y locks exactos. Manifiesto y respuesta de lectura. |
| A02 | C | Inspección de montajes, permisos, red, cachés, binarios, procesos, config y pruebas previas descritas en §3. Revisar entradas y dependencias transitivas de ambas instalaciones. | Origen protegido, B inaccesible al escritor, sin secretos, loopback válido, DNS/IPv4/IPv6 externos bloqueados y aborto del navegador probado en ambos motores. Inventario y atestación. |
| A03 | C | Sellar fixture por caso y combinación. IDs, revisiones, activos, fixtures READY/empty/de control, LINK y variantes. Aplicar §4 y las semillas específicas de §§5–6. | En particular U04 tiene las 53 cartas de la tabla, el vacío propio y resultados fijados por semilla. W01, carta control y B tienen identidad separada. Oráculos previos a observar resultados. |
| G01 | C | En raíz, `yarn install --frozen-lockfile --non-interactive`. | Exit 0, dependencias y caché locales, lock raíz idéntico por bytes, logs de lifecycle/red. |
| G02 | C | `yarn --cwd workspace-server install --frozen-lockfile --non-interactive`. | Exit 0 y binding SQLite funcional para ABI fijada, ambos locks idénticos, cero salida externa. |
| G03 | C | `yarn compile` en raíz. | tsc --noEmit, exit 0 y log sin error de tipos. |
| G04 | C | `yarn build` en copia, con entorno de producción saneado. Aplicar §3 al HTML. | prebuild genera public/asset-manifest.json con generatedAt, luego Vite emite dist, mapas y ambas entradas. Sentry inactivo sin token. Hashes, inventario y exit 0. Mantener la referencia del script y la identidad del dist servido. |
| G05 | A | `yarn test:sc` en raíz. | tsx sobre scripts/test-simplified-chinese.ts, exit 0 y registro de aserciones/fallos por idioma o formato. |
| G06 | C | `yarn test:library` y observar sus cuatro etapas sucesivas. | Cliente, bridge, Grid/List y tema terminan exit 0. F04-U01–16 más U17–18 atribuidas a etapas previas y DT-U01–12. Conservar la historia de F04-U15 y atribuir el diff de salida G04. Una etapa omitida bloquea. |
| G07 | C | `yarn --cwd workspace-server compile`. | tsc -p tsconfig.json, exit 0 e inventario de workspace-server/dist con dist/src/main.js. |
| G08 | C | `yarn --cwd workspace-server test` con TMP local; verificar los 21 archivos del script. | TAP íntegro, resultados, fallos, omitidos, cancelados y exit. Contrastar 1088/0/0 histórico e investigar discordancia antes de PASS. Dobles locales para fuentes externas. |
| W01 | C | Inicializar raíz A vacía por Service, cerrar, inspeccionar copia SQLite consistente y manifiesto, reabrir. | READY, mismo workspace_id, formato 1, schema 8, integrity_check ok. Guardar consultas y respuesta API. |
| W02 | C | Inventariar hashes SQL y cotejar historial aplicado. Usar fixture anterior soportado de persistence/recovery, luego repetir con versión actual. | 001–008, sin 009, checkpoint previo, historial coherente. Segunda aplicación sin nueva migración ni checkpoint. |
| W03 | C | Crear punto de recuperación de S en A, alterar un campo, restaurar por flujo soportado, reiniciar y leer. Adjudicar fallo/rollback de recovery.test.ts por separado. | S recuperado, recarga y DB coherente. En rollback no acreditado, evidencia de ACTIVE→RECOVERY_REQUIRED. Copia física consistente con tratamiento de WAL. |
| W04 | C | Inicialización sobre fixture ocupado y archivo ajeno conforme a initialization.test.ts. | Rechazo atribuible, bytes ajenos y B preservados, sin éxito parcial adjudicado. |
| U01 | C | Desde Library abrir Detail, preparar carta A con idioma confirmado y abrir Carder en pestaña real. Abrir también Carder independiente. Aplicar §3. | Identidad, idioma, composición, frame, marcadores y activos coinciden con fixture; app local funcional tras el bloqueo; preparación/apertura sin mutación canónica. |
| U02 | C | Guardado EN confirmado y rama de cancelación en §5, con aperturas bajo §3. | Único delta autorizado en TEXT:EN, transición DRAFT, revisión y cadena g0→g1 acreditada, procedencia nueva precisa y lectura durable independiente. |
| U03 | C | Carrera Library-first y no-op/replay del g0 consumido por el no-op, en copias separadas según §5 y gate de §3. | 409 conserva el ganador Library. No-op conserva dominio y rota grant. Replay instrumental atribuible a ese g0 devuelve 403. Lecturas por subcaso y control. |
| U04 | A | Búsqueda/familia/arquetipo/idioma y páginas por tabla de §4. Inducir 503 loopback por separado y retirar. | Total, pertenencia, nombre, fallback, orden y página exactos en API y DOM. Carga, vacío, cero coincidencias y fallo local distinguibles. |
| U05 | A | Alternar View con filtros y página activos, con Drawer cerrado, abierto o por cierre/reapertura según §6. | LIST inicial, GRID 3/2/1, sin overflow de documento. Conservar selección, revisión y filtros en su ventana; documentar acceso real y sonda por separado. |
| U06 | C | Seleccionar dos cartas, ocultar una por filtro, cambiar vista/tema, volver y leer Batch. Confirmar clasificación explícita y cancelar en copia separada. | Checkbox independiente de Detail. Contador oculto correcto, IDs/expected_revision originales; cada cambio confirmado afecta solo IDs previstos. Evidencia por copia. |
| U07 | A | Arranque, alternancia y recarga con los perfiles Storage/OS de §6. | Atributo antes del contenido, DARK por fallback, valor válido respetado, cero escrituras de arranque y aviso de selección temporal al fallar escritura. |
| U08 | C | Alternar solo paleta con Drawer sucio, medir la ventana y comprobar Carder en el mismo origen con §3/§6. | Transición radio/atributo, conservación del estado en su ventana, cero peticiones API durante alternancia, cero mutación y Carder aislado del tema. |
| U09 | A | En LINK, recorrer selector 3×3 por teclado, accionar ocho direcciones, comprobar centro y reabrir en Detail/Carder. | Ocho botones, centro decorativo, nombres, pressed y foco. Round-trip de TOP_LEFT/TOP/RIGHT/BOTTOM → 1/2/6/8, CENTER/5 inválidos. §3 aplica si abre Carder. |
| U10 | A | Preparar las tres variantes naturales y seleccionar Preferred por §4. | Respuesta Service, selección, controles y DOM exactos por estado, incluido (1,1) sin aviso de indisponibilidad. |
| U11 | A | Montar (0,1) con entrada de presentación aislada etiquetada SYNTHETIC según §4. | Aviso STANDARD indisponible y control OVERFRAME disponible en el DOM sintético. Conservar procedencia sin crédito E2E. |
| U12 | A | Ejecutar teclado genuino, menús/Drawer/modales, vista, tema y retorno real según §6. | Evidencia de foco, cierre, orden, roles, estados, alcance con Drawer abierto y accesibilidad en los tres anchos; ninguna sonda acredita acceso. |
| U13 | A | Medir colores efectivos y fondos compuestos en ambas paletas, incluidos foco, avisos, portales y marcadores. | Texto y placeholder ≥4,5:1, límites significativos/foco ≥3:1. Registrar color, fondo, ratio, selector y captura. |
| U14 | C | PREFERRED y Review/Confirm de bloque por separado, con cancelación y confirmación de cada uno, §5. | Llamadas independientes y lecturas. PREFERRED cambia solo preferencia, rota token global en raíz y roles según §5 y conserva readiness/revisión canónica. Confirmar TEXT:EN modifica estado, revisión y procedencia prevista. Cancelar preserva el guardado previo. |
| U15 | C | Interrumpir Service local, intentar lectura, restablecer y reabrir, correlacionar con W03. | Indisponibilidad y lectura posterior consistentes, sin declarar guardado ni duplicar mutaciones. Distinguir corte local de corrupción y 503 intencional de U04. |
| Z01 | C | Cerrar Service y navegadores, sellar evidencias y comparar origen, locks, B, refs, destinos y continuidad de §3. | F/sucesor autorizado y P/M según referencias esperadas. Solo derivados, temporales y efectos permitidos de A. Registrar toda denegación y conservar evidencia sin egreso. |

## 8. D01–D12 · Adjudicación independiente

La segunda columna preserva el mínimo de la puerta independiente. La tercera registra exclusivamente el dictamen oficial sobre R1. RQA-001 adjudica cada criterio de R3 contra el original congelado.

| Criterio | Evidencia para R3 | R1 oficial |
|---|---|---|
| D01 · Identidad y custodia | §1, recibo de bytes, SHA-256 y publicación de PC-004. §9 fija fuentes y blobs. | PASS |
| D02 · Alcance y autoridad | §1, Owner, orden, roles, límites de escritura/ejecución y admisión separada. | PASS |
| D03 · Casos y oráculos | §7, 31 IDs únicos, severidades y resultados esperados. §§4–6 fijan precondiciones, casos y evidencia reproducible. | REVISE |
| D04 · Scripts y efectos | G01–G08, dos package.json, locks, objetos históricos y derivados del build, exclusión de auto-fix/despliegue. | PASS |
| D05 · Aislamiento | A02/G04/filas de Carder/Z01, frontera y atribución en §3 y fixtures sintéticos en §4. | REVISE |
| D06 · Persistencia y migraciones | W01–W04/G06. SQLite schema 8, Workspace formato 1, 001–008 y ausencia de 009. | PASS |
| D07 · Navegadores, accesibilidad y flujos | U01–U15, métodos, DOM/ARIA, respuesta Service y oráculos de §§4–6 por motor, ancho y paleta. | REVISE |
| D08 · Natural y sintético | U10/U11. Alcance natural del Service y evidencia aislada de presentación. | PASS |
| D09 · Evidencia y custodia | §1, evidencia original, hashes, versiones, tiempos, manifiesto y verificación de acceso por QA. | PASS |
| D10 · STOP e incertidumbre | §1, estado desconocido, revisión manual y parada, con subtipo de bloqueo en §3. | PASS |
| D11 · Independencia | RHD-001 diseña, RQA-001 revisa, RHE-001 ejecutaría tras admisión, PC-004 dispone y Owner decide cambios de alcance/promoción. | PASS |
| D12 · Baseline y cierre histórico | §1/§9. P, CR-0001 v22, CR-0002 v3, RUN 026 y evidencia DQA-006. | PASS |

## 9. Fuentes verificadas y recibo

Las rutas de F, G y P se resuelven en GitHub con el commit exacto de §1. La verificación de los archivos leídos por bytes reconstruyó el blob Git con su prefijo y calculó SHA-256 sobre los bytes originales. Las filas históricas adicionales se contrastaron por pertenencia a árboles completos en GitHub. Las identidades F/C, C/G, P, M y el objeto auxiliar de A01 fueron verificadas por SHA. RQA-001 puede cotejar esta relación con la congelación de PC-004.

**Integridad de R3.** El recibo de retorno consigna el tamaño exacto en bytes y SHA-256 de este archivo íntegro, con LF final, para cotejo antes de publicar aditivamente. PC-004 registra su commit y blob de congelación al admitir la nueva QA. El dictamen y cualquier evidencia posterior se registran por separado.

### Originales de gobierno leídos por bytes

| Commit | Ruta | Bytes | Blob Git | SHA-256 |
|---|---|---:|---|---|
| F | `control/PC-004_RH001_OWNER_AUTHORIZATION.md` | 1935 | `8e87b154e7e75a0eee2c3c4d85169778da5c01df` | `a8c8a0aa3e7276420f1dec749e0e37d7f7e56a6e4e3a4064c1838074eb31fd95` |
| F | `control/PC-004_RH001_RHD001_R2_FOCUSED_REMEDIATION_ORDER.md` | 4694 | `a7fb26878fab75ad07f2ee0c5b10cb84a8539b8e` | `dc8ebe457c5bd71026c4cfb4a5c6124d28c54ca45db45d84d501d153eb731207` |
| F | `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md` | 27469 | `f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2` | `45b0ef8adc6b41e80a0c7e0fa7dd701c4d022bf27b0c6cada640461fba31e038` |
| F | `routing/ROUTE-PC-004-RH001-RHD001-R2.md` | 1882 | `f3ad33b47474850b07609999f6a3436dd71917f2` | `d1d428d57c4384144a189621f3b953468dee7e7aef386c589b41e3e4305680c3` |
| F | `routing/ROUTE-PC-004-RH001-RQA001.md` | 3659 | `5cb7a6ed607c143caa3a5790aa62b411f6425a83` | `44447a883ebab0b54a13a3b097de84cde1d71e08c33d352e88267102036d770a` |
| F | `runs/PC-004_RH001_RQA001_R1_REVISE_DISPOSITION.md` | 2793 | `fdf00b4cbf2c9a34077ed8b19837848584ecfda9` | `548f386a07594e41c5efb9331cc88e3ce02ef61862c7dd3243af79ddb5813b32` |
| F | `scopes/PC-004_RH001_RELEASE_HARDENING_SCOPE.md` | 3324 | `78c178737cd3648c7dc49021c512ff5b338575d7` | `4204659993249cac82df92444778622f8e4471c96647cdf58e840f738b2236a6` |
| F | `validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md` | 1893 | `c2724f6531967124e6fcd9a20d1c5fe4478b7421` | `eb8736938e8e0511e25390f71ce7e66e418040f2b8ea5ac21692110419c6ff1f` |
| F | `validations/RELEASE-HARDENING/RH001_RHD001_RECEIPT_AND_QA_ACTIVATION.md` | 3209 | `e301c16eff8eac8b39d96d41c6bacffc06754f51` | `f0da275df40cf9492fbdb7cd889b91fadcfdcbdf6de586b486afe7c4e34a2e20` |
| F | `validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R1.md` | 22906 | `dcbd96ef2925a805818b6f41dabde14077cbc157` | `1db3ee2ede5d16c4fb9ae9cde7e26a9d265d31b1cf17f721e4ea8cd85cd20c32` |

El R1 coincide con el recibo original de PC-004 y con la medición independiente de RQA-001. El informe independiente coincide con la disposición de PC-004. Verificación histórica del inventario R1 por árbol exacto: 9/9 referencias de G y 44/44 de P (40 rutas P distintas). También coinciden las 23 referencias adicionales de contraste de RQA-001.

### Código de P leído para la corrección

Árbol P `43f467da61c71cd0a4c05d74cfad3514cd30802c`. Las filas siguientes detallan lectura de bytes. El objeto histórico de F04-U15 `e07140d5a9555a17b7b2306a45625c14adfafc8e` resuelve al árbol `0e6303729e9ffe2ae2c0c18caed544a6db23df1e`.

| Commit | Ruta | Bytes | Blob Git | SHA-256 |
|---|---|---:|---|---|
| P | `index.html` | 2198 | `1edf6e61981dd9725d65c0f08116458d25b88cd6` | `e29d089d8b233f509319b7cdef2fd888bbcd9163b833aaefdd5597f509ab97ab` |
| P | `library/index.html` | 453 | `f46421ce20f64201051bebb2a46711dadb616781` | `50b684b8fde26a4667e2041071714d6b3b167b89940483e52fbb62945e512921` |
| P | `src/component/workspace-bridge-status.tsx` | 7598 | `38bd1a430ab43e01b94776c517c00f586d655cb1` | `42ed3cfaebf0462670af44ad2b37737280dd41eca6c7da74649f72343c2d066f` |
| P | `src/library/api.ts` | 13320 | `87413ec4e41a333288f2d0d40e2c0d76583b18d8` | `ccf800bda5f90dc6d6199493c3a30ab0fb9b7c8fa369e8e25285ed96644ff9e0` |
| P | `src/library/app.tsx` | 30308 | `fb9eb838c865d7ba2566454190203f85124ba634` | `61388ee2be31fe0b467698c1e3d7267af55c878811e4f5251f6b6a9c51b1bc77` |
| P | `src/library/confirmation-modal.tsx` | 4937 | `786ed208a6cc0a7f7d379fb9a3c7c39b949c3d81` | `01dac763400a9645f92c21c38b618c9c128ab5122bfeada1b9641e8c4f8f8b8b` |
| P | `src/library/confirmation-state.ts` | 5042 | `463414b2d3e76baf366141adef099ab3548d1e96` | `62a685fe6355ecf3115404bd3dcd706333af5f4a0a2b360903476c800d05959d` |
| P | `src/library/detail-panel.tsx` | 24401 | `dde7451e2ec25bb3fedf2bac3029712f2afa62eb` | `280a4c0de2ec4a28f108ffaef2495904ec4e37f559ed4c20a611002de2c52407` |
| P | `src/library/editor-form.tsx` | 34670 | `aafcb8bc75a6565dccf40219c8427ad1c87ce64d` | `50070020b574a13f0d40bec999af9af72fa0ba018fb6d35978da480206bfb9d5` |
| P | `src/library/editor-state.ts` | 9754 | `d4cb238acfde4e69f6e3d7bd636b8518c5668e69` | `a0f7a1d19e7726915314f8cee4a4f4b26fbc17655322e8a04fd0a21904a1c39e` |
| P | `src/library/index.tsx` | 518 | `fa78c3cdff0af99c4c6c89f3e718709b14bbb40c` | `bceb360f1856920f32c51e623a5c6a61ada626f262a1b5599a6b66b65ce7bfc6` |
| P | `src/library/library-result-card.tsx` | 2664 | `d1196450358c1e8d45db83d30f295e4d8f976b9a` | `1e30be019193fa6d6427343f991799b6c575296c5c4a63f58cef3f7a51846328` |
| P | `src/library/library.scss` | 25629 | `da07044f09edd674f5bd5c0f7ea7d1935a245a52` | `daa1d7acff8840b11d97abc0e5238cb50fb0b40971d5102a90b56b5a870aa8bd` |
| P | `src/library/model.ts` | 12631 | `bda01c386697218fa01079f6e369c080e5b9ffae` | `b4012938ce0f6eed89ff19c955557049d5577c7df4a165abb84cd2083f28f070` |
| P | `src/library/open-in-carder.tsx` | 8483 | `6123580c72e5d273e12be0a34cf590cc8c7d7efa` | `b224eb0014b8b3328f94933b0b4fd8b742c35dbb8840d80bf310787f0cd8bf07` |
| P | `src/library/preferred-variant-warning.ts` | 613 | `70e5eb549fe2f217dbd1921a3f0eac5f2424dfbf` | `7cfd24c55b435434751c605a69330cfd5bf424ade383a83ba018aebe74a55f8f` |
| P | `src/library/theme.ts` | 1332 | `4c7e82ee98cf5b8aa14ecd90cf04ce695e8efae2` | `dfe67579d64cf6b014064d9e52c1cfa8b24f2b31db551d13854732697bc53366` |
| P | `src/library/variant-lifecycle-modal.tsx` | 5684 | `48de2de7f8a1500badd5df12296626b29c2fb77d` | `dc3bbfda9b568370a34551706b4bc3b97df615071cd0a5165fb4636e409c51cd` |
| P | `src/library/variant-lifecycle-state.ts` | 7287 | `850dbcdebde543fa6c8e3d1b04a8377f044ef7cb` | `15f2099e199353304f0cbd6e9738b77489ddde1973e33e23756f09f2160c3c94` |
| P | `src/library/variants-panel.tsx` | 7853 | `5202208dc0a9ae0045429c425182c8c1e19fa4e0` | `3598758cfd9274586a2ffa17c2551911a7cce06b5102ab17341e57c1f4301680` |
| P | `src/service/workspace-bridge/session.ts` | 1835 | `cd4060fcaf4d3a3312e5516beab26b4b356683b2` | `e48528f8d222bb859f56ad7c9b5f118175da4302bb91231089dbd0fc0cedc697` |
| P | `src/service/workspace-bridge/write-back.ts` | 2705 | `7a512224e7177ff942f6f04159237970746375d8` | `203edd9a620ce8a5a10adf8ea38398a0c0a85bc28792d0c1477c56190eabffad` |
| P | `src/service/workspace-bridge/write-projection.ts` | 4025 | `35ed3068a7ab6ecff9ef441c709dd275effd2f57` | `855d99701c0de081f383b6327d3c0c1441bb6a2e5592416965fc419ebb873178` |
| P | `vite.config.ts` | 2619 | `cef43bee7f2eefe6d9c9dda47ce1f9397c501027` | `7a71cf1b82ec749b0fcb22f2cda7125b77a7b16a9029df72ee4aa83cb318f74d` |
| P | `workspace-server/package.json` | 1213 | `24f58054e45aa21dc6e489c2e5935ee3591696ff` | `e52e8717fa714b1c7b499d599a1d733d9f55fa7f8a3387f9f05ac50140dcd490` |
| P | `workspace-server/src/assets/repository.ts` | 24196 | `dccc8e817239edb142121a9bcdbbaf2f05179e9d` | `464adaf6d6ddb2ca9250f57f4c07e366fc3ce7043550e9405a49d008f18a457e` |
| P | `workspace-server/src/canonical/repository.ts` | 20050 | `7fa778fc694c10d6444dc9542acc4b9a7dc6be48` | `7f34aa32b6e82b2079b9fb5f6d89f26309c8fdfcedb8c0722e4dcb94576ca151` |
| P | `workspace-server/src/canonical/service.ts` | 10627 | `96749ed4d3e8ebf4feb397ce50574fe5b65cd2e9` | `7f2df245b9901cf508e26d2bd377e1a57136e75b890bbb3a20394909a01cabfc` |
| P | `workspace-server/src/canonical/types.ts` | 4613 | `b031bcaa15b6e5e58fae7dde64745ef0b9db8e42` | `71c52e50a36b8ab469573f3cf056a7fee3a1cf2127c0af550251423735a0fb56` |
| P | `workspace-server/src/carder/prepare-service.ts` | 8814 | `81b493d9f37c93014d1f31d1214f783281d5a5ee` | `972079605edf1781afb967b6644d4a83dba5ac693f78e89cd811d54c236ba9ef` |
| P | `workspace-server/src/carder/write-back.ts` | 12842 | `ded06577eb91bf52186b9d85ae80ad21a64bd885` | `ff7aad9058c0947e6df3dff541dd943692d1321d80ea806b87aae8ffd1f2923e` |
| P | `workspace-server/src/library/repository.ts` | 6903 | `2a4f0e441381f3ecace95b891819b295eb4daf01` | `18437e73952364c79510fd731f2919377ed3cac6cb868db7778aa995cdeaa992` |
| P | `workspace-server/src/variant-lifecycle/preferences.ts` | 849 | `ef43750e3a114e355aeac797458b05729cc4d80e` | `688301a30639038b0a1f489fe20a0760749c884adc501e06d5d89346b31b0c37` |
| P | `workspace-server/src/variant-lifecycle/service.ts` | 17330 | `62a198e706aa13322665212956b6328d0c6d1f73` | `8117f0ac404e895180fdca38b50a98887980c793be3dfc1409f69a9c304e20a1` |
| P | `workspace-server/test/carder-write-back.test.ts` | 45620 | `08cef5234f420ae854b101f1246db58f956fc986` | `71c7f25d8f7ffa323f1c10382644119249d94316275b3f99cd719891f7545b89` |
| P | `workspace-server/test/confirmation-review.test.ts` | 19005 | `fe65008f3c1a3eccc12d2c3f0fb3fe4cbf341288` | `2892f7247f4077ac864cad865ab639649934bb16ed4009f6de0175719ffd1790` |
| P | `workspace-server/test/library-editor.test.ts` | 29849 | `9d1c1b7bd720b97712d9ec898ddd752b0eeb3c01` | `5d1165a1253ee3f0c8e34543abad730ec623b7e61a89b442c09f76d5a72236ff` |
| P | `workspace-server/test/library.test.ts` | 20933 | `c393e1eeae825e8c8065dfd41f8aeaa3d874016a` | `19c1ac2c0064b742a87b71bdafc79b7b9556ae87ad46ab6c06c4308bc3a45c0f` |
| P | `workspace-server/test/variant-lifecycle-fixture.ts` | 1397 | `2f5ec43057229b56038cc8021f631473e37dd903` | `50c597027a17b02cb0824d79e9a5f80d4dc6fd951af190169cb8040b063cec33` |
| P | `workspace-server/test/variant-lifecycle.test.ts` | 30029 | `29fa44b7ee14f2f409277c9d631bf88fd60c4321` | `e8610e392b6ccea66a8951cdb7d821aae60212c09aa5a2a615182d5d540e6496` |

### Inventario de continuidad por árbol y referencias adicionales

El inventario de G es el de R1. El bloque P completa el inventario de R1, los contrastes de RQA-001 y las consultas adicionales de R2 que se identificaron por blob. Las entradas P ya incluidas en la tabla anterior se citan allí. Un cotejo por árbol acredita identidad de ruta/blob.

| Commit | Ruta | Blob Git |
|---|---|---|
| G | `routing/ROUTE-PC-004-RH001-RHD001.md` | `fca5e11cdd1f6fdb2874a0a46ecc532a6763fd40` |
| G | `control/PC-004_RH001_OWNER_AUTHORIZATION.md` | `8e87b154e7e75a0eee2c3c4d85169778da5c01df` |
| G | `scopes/PC-004_RH001_RELEASE_HARDENING_SCOPE.md` | `78c178737cd3648c7dc49021c512ff5b338575d7` |
| G | `validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md` | `c2724f6531967124e6fcd9a20d1c5fe4478b7421` |
| G | `control/OWNER_DIRECTION_POST_P6_SEQUENCE.md` | `2880cac35091b4b48fe8e087c39bf047035ff47b` |
| G | `runs/RUN-026_CLOSURE_DISPOSITION.md` | `dfec57cd178e39848951fa8918c9cad6ca50c3ba` |
| G | `validations/RUN-026/DQA-006_EXTERNAL_QA_REPORT.md` | `720b92a4f2d3685fe3f71c4f7d4014d7d64b5d43` |
| G | `requests/CR-0001-v22.md` | `3412d503fd6c859c1e60b5e76e712818e6c8d465` |
| G | `requests/CR-0002-v3.md` | `fb9fe65e4045103bf9fae699261d3ed7b875cf06` |
| P | `package.json` | `011d849ab83b9805373a62171d9be4ab34e58971` |
| P | `scripts/build-asset-manifest.ts` | `4799267d6e91ed374f73121081eb6cadb15940f9` |
| P | `scripts/test-library-client.ts` | `bb629313643e8e9b8639e42998e4b9cde0c87e85` |
| P | `scripts/test-library-grid-list.ts` | `acb0047f8a26240a6521d43424c70e23c14f4958` |
| P | `scripts/test-library-theme.ts` | `6c1e1c83d4486bf11340f203d25bf0612a59bdc5` |
| P | `scripts/test-simplified-chinese.ts` | `a6604fba73257b202d7935a38cdee4fde9ffa0ce` |
| P | `scripts/test-workspace-bridge.ts` | `6a5321369501de813b59b653d243d082487441b0` |
| P | `src/index.jsx` | `2c2ab8fe165aa56a7c40f97be3cd75fc655acb67` |
| P | `src/library/link-marker-selector.tsx` | `a3a0db15bccfef28c898d8f2ad2e9d2697e090f6` |
| P | `src/service/workspace-bridge/mapping-matrix.ts` | `395ba2c5d2ffa402ee304afdaa041ba9a16ff9b4` |
| P | `tsconfig.json` | `db18b200dfb5c5e9c913a0712f9d54c45e0711a2` |
| P | `workspace-server/migrations/001_repository_foundation.sql` | `146b395716c51b0a8a8861876e4df2d47a05fd4d` |
| P | `workspace-server/migrations/002_canonical_domain.sql` | `253fe76054ce3f40d50d09ecd3e90bb1b322deea` |
| P | `workspace-server/migrations/003_art_variants_asset_index.sql` | `7f1aa54649a4b4b73871a50177de492047fe4f83` |
| P | `workspace-server/migrations/004_managed_asset_ingest.sql` | `2f2f58239d597d34d5608fcf022b9d2f4007da91` |
| P | `workspace-server/migrations/005_asset_resolution_overrides.sql` | `e5a07f5c79822c546b026ed6912d6ff28b453e7a` |
| P | `workspace-server/migrations/006_variant_lifecycle.sql` | `ecaa50f4447e3be58359313fa4dbb079d367c35b` |
| P | `workspace-server/migrations/007_external_source_ingestion.sql` | `5007234d57314222ceb5f0e164eb0f36001651c9` |
| P | `workspace-server/migrations/008_standard_structural_registry_baseline.sql` | `4b21e73fe56f1eaf5d333389a586bd93e25a15bc` |
| P | `workspace-server/src/asset-mutation/state.ts` | `549fe4bfd442871316b46f31c8e5e005b16a2619` |
| P | `workspace-server/src/config.ts` | `1d420c2cad51d23a099cbea18b58624b65e3cb88` |
| P | `workspace-server/src/library/types.ts` | `4c0d271d566dd66adccbfd14d0f3d47072e6df1b` |
| P | `workspace-server/src/main.ts` | `88247e4f46511ca64dae162cab5cf914366f4a98` |
| P | `workspace-server/src/persistence/constants.ts` | `db7f2f7a7622c9a84643ef4fcd47a4e181fe69f0` |
| P | `workspace-server/src/persistence/migrations.ts` | `66c17a72903555f033a2582724a3d737b8245f3a` |
| P | `workspace-server/src/workspace/types.ts` | `e4b72e0729726f2765e0899a52ec6be90afafb86` |
| P | `workspace-server/test/asset-indexer.test.ts` | `85f2f5f6dc83ab9af278403022d7a546cc816929` |
| P | `workspace-server/test/asset-mutation.test.ts` | `fcf7a67b686da0624d131340f593b66f0d3d043f` |
| P | `workspace-server/test/canonical-domain.test.ts` | `3c0e3d5981f288de6796ab60985fa5592768c960` |
| P | `workspace-server/test/carder-prepare.test.ts` | `4193836297f3713672fe099b554a436731aff708` |
| P | `workspace-server/test/external-acceptance.test.ts` | `6daabb87f217211898173f71f3fec7951c44437e` |
| P | `workspace-server/test/external-sources.test.ts` | `faa593fdf44e6f9037b2c1fd026662f5ac54542b` |
| P | `workspace-server/test/initialization.test.ts` | `8d0e7bb920a4bef395c53802ec78e259bf69c107` |
| P | `workspace-server/test/library-assets.test.ts` | `971d5b8d9af37eae9e164eafecb0d2d6521e22bf` |
| P | `workspace-server/test/library-batch-classification.test.ts` | `bf190555345ec257c6a7fcfe7a320918b2ff19ee` |
| P | `workspace-server/test/managed-assets.test.ts` | `ef9d204b1ce309681c7ed230dc4ccbe543e1f167` |
| P | `workspace-server/test/persistence.test.ts` | `7fde2df37e405a37a43fe3e99d7d6f7ed13e02db` |
| P | `workspace-server/test/rc-canonical-null-zero.test.ts` | `2c9aaa50b7af8df69d9900d760e772a856df65e3` |
| P | `workspace-server/test/recovery.test.ts` | `2baf4f50faf11a52e62eab6582407efa3a6e3016` |
| P | `workspace-server/test/structure-acceptance.test.ts` | `9a6e9dd392c9e8e5ed152d62eec322920e87f844` |
| P | `workspace-server/test/structure-v2.test.ts` | `7b27fc5e7cd088acc354832d0b095447bd47b643` |
| P | `workspace-server/test/workspace-service.test.ts` | `1de5744dc80614ce9575d5103301aa8efc50255a` |
| P | `workspace-server/tsconfig.json` | `0660a1b7589e03e14a3d07a544ebe5aab2727374` |
| P | `workspace-server/yarn.lock` | `d5bb84eb4f32267e3854838385fdcbb83591f9e0` |
| P | `yarn.lock` | `a5003d51b712a08b0997f252e6a1db264be54cc3` |

**G08 · Los 21 archivos del comando de P, en orden.**  
`workspace-service.test.ts`, `persistence.test.ts`, `canonical-domain.test.ts`, `asset-indexer.test.ts`, `managed-assets.test.ts`, `library.test.ts`, `library-editor.test.ts`, `library-assets.test.ts`, `carder-prepare.test.ts`, `recovery.test.ts`, `asset-mutation.test.ts`, `variant-lifecycle.test.ts`, `confirmation-review.test.ts`, `initialization.test.ts`, `carder-write-back.test.ts`, `library-batch-classification.test.ts`, `external-sources.test.ts`, `external-acceptance.test.ts`, `structure-v2.test.ts`, `structure-acceptance.test.ts`, `rc-canonical-null-zero.test.ts`. Los blobs constan en las tablas P bajo `workspace-server/test/`.

## 10. Control de R3 y matriz de cierre propuesta

J · `meta/project-control` @ `1cd1ad68004e764e749684a5390bf1a3c1d08d03`, predecesor `88ef68c1bdf37f3ba1362187da14bc0767d48b0e`. J rige esta corrección. F conserva el contexto histórico de R2. PC-004 aceptó REVISE para D03/D07 y el cierre documental de H01, H02 y H04. Los otros diez criterios recibieron PASS en R2. La columna de §8 documenta R1. RQA-001 debe reexaminar D03/D07 y comprobar ausencia de regresiones sobre R3 congelado.

| Residual | R2 → R3 y líneas originales afectadas | Evidencia para nueva QA |
|---|---|---|
| R2-Q01 · HIGH · D03/D07 | §5 L141 y adición tras L143, §7 L238. La igualdad indiscriminada de roles pasa a comparación estricta con verificación separada del token global. | Estado, servicio, DTO y preferencias de P. Cotejar cancelación, 200, GET, control y reinicio. |
| R2-Q02 · MEDIUM · D03/D07 | §5 L117, 125, 130, 132, 134 y §7 L226–227. El grant de preparación pasa a identificarse por adopción y envío, con gL separado. | Arranque, puente y registro de P. Cotejar éxito, conflicto y replay instrumental mediante cadena de huellas. |

Cambios de identificación y recibo sobre líneas R2 1, 4, 6, 23, 31, 206, 208, 244, 246, 265 y 395. La última incorpora esta matriz y el retorno. Los nombres de datos sintéticos R2 se conservan. El recibo externo aporta tamaño y SHA-256 del original R3 completo.

| Fuente en J | Blob Git |
|---|---|
| routing/ROUTE-PC-004-RH001-RHD001-R3.md | `ef258ea499b2e32753cda93eb3a664548be7a42c` |
| validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R2.md | `c4367a09b7957c2ac1690a509b77524e1720ffe7` |
| runs/PC-004_RH001_RQA001_R2_REVISE_DISPOSITION.md | `520df1db14f9028b0b7582c9a560618aaaf12c6a` |
| control/PC-004_RH001_RHD001_R3_FOCUSED_CORRECTION_ORDER.md | `65775018580a24e47223566d8fc96bdf72b8665f` |
| handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md | `0f59cc17cda72382b408d2a93f20ee2a57546fd1` |
| handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md | `f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2` |
| control/PC-004_RH001_OWNER_AUTHORIZATION.md | `8e87b154e7e75a0eee2c3c4d85169778da5c01df` |
| scopes/PC-004_RH001_RELEASE_HARDENING_SCOPE.md | `78c178737cd3648c7dc49021c512ff5b338575d7` |
| validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md | `c2724f6531967124e6fcd9a20d1c5fe4478b7421` |

R2 congelado · 71.620 bytes · SHA-256 `cefc9e9e30d5acdc0b62a05f1e9dc9ebceec10b96985e7451fbeaeea400ae71f`. Informe RQA-001 R2 · 19.718 bytes · SHA-256 `16976a714568001d14c768778dd3231947ffd807f19e76b2a52739faf91cd6e5`.

| Código cotejado en P para R3 | Blob Git |
|---|---|
| src/library/open-in-carder.tsx | `6123580c72e5d273e12be0a34cf590cc8c7d7efa` |
| src/app.tsx | `35405f325fcaa92b44291772e0e3effabbb717ae` |
| src/service/workspace-bridge/startup.ts | `56074939f57f59046fc4599e28235a671bb99f0b` |
| src/service/workspace-bridge/fetch-prepare.ts | `ceeccf043e8eeeefddf1f32d055d1bea33c13abf` |
| src/service/workspace-bridge/prepare-working-card.ts | `8c87304f6282350aa8366000049497aa331c553e` |
| src/service/workspace-bridge/write-back.ts | `7a512224e7177ff942f6f04159237970746375d8` |
| workspace-server/src/carder/prepare-service.ts | `81b493d9f37c93014d1f31d1214f783281d5a5ee` |
| workspace-server/src/carder/write-grants.ts | `cb356faad9b6af9205a1af499d1fa166b50e7123` |
| workspace-server/src/carder/write-back.ts | `ded06577eb91bf52186b9d85ae80ad21a64bd885` |
| workspace-server/src/library/asset-service.ts | `b98c711821b53dcf3cee3f53e7bd5466abc08450` |
| workspace-server/src/library/asset-dto.ts | `f5604cf10320cd9c3a78bbcb8fb942688c61c647` |
| workspace-server/src/asset-mutation/state.ts | `549fe4bfd442871316b46f31c8e5e005b16a2619` |
| workspace-server/src/variant-lifecycle/preferences.ts | `ef43750e3a114e355aeac797458b05729cc4d80e` |
| workspace-server/src/variant-lifecycle/service.ts | `62a198e706aa13322665212956b6328d0c6d1f73` |

**Retorno a PC-004** · Congelación y adjudicación independiente de R3 pendientes. **READY FOR INDEPENDENT R3 QA**.
