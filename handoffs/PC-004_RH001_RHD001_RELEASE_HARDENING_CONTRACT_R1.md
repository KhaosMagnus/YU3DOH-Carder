# YU3DOH Carder · Contrato de Release Hardening R1

**RETURN documental de RELEASE_DESIGN / RHD-001 a PROJECT_CONTROL / PC-004**  
Encargo `PC-004-RH001-RHD001-DES-001` · autoridad `PC-004-RH001-AUTHREQ-001 — GRANTED — BOUNDED` · 5 de diciembre de 2026.  
**READY FOR INDEPENDENT RH-01 QA.** R1 es el candidato original. Todas las filas técnicas son propuestas, pendientes de ejecución. El acuse del destinatario, la congelación y el dictamen independiente quedan pendientes.

## Identidad y precedencia

Repositorio `KhaosMagnus/YU3DOH-Carder`. Lectura directa de las tres ramas en GitHub durante RH-01:

| Alias usado en este contrato | Rama | Commit observado y esperado |
|---|---|---|
| G | meta/project-control | `01fac747ee298fae1568abf303d7751e7c26f343` |
| P | feature/workspace-v0.1 | `e11579950ef7ed20e4b6eeee88f9c3597c1f074b` |
| M | main | `54cc3aad246c89a29f2a18be63c539db68cae041` |

La orden de PC-004 en G y la activación del Owner en este encargo identifican a RHD-001. El estado publicado anterior a la recepción decía «ready for distinct role activation». El predecesor documental es `d43c8095f7889e4c620795dd160ef20ccc9e64d1`. El expediente local previo a la concesión tiene 9.396 bytes según su ficha y SHA-256 `059c2e243c767d99fc454b19e241f69b42811f975fa9713b09ad5f960f272410` según el recibo en G. Se consultaron el expediente y el sobre de activación. Los cuatro blobs del sobre coinciden con GitHub.

El Owner dispuso Roadmap → Hardening → decisión separada sobre main. La mención de F-03/04/06 como pendientes en aquella orden corresponde a v15. CR-0001 v22 cierra F-01 a F-06 integrados, F-07 retirado, F-08 histórico y F-09 implementado. CR-0002 v3 y el cierre de RUN 026 fijan P. DQA-005 quedó inconcluso. DQA-006 aprobó evidencia original de DEV-008 recuperada por DEPLOY-006. Sus 1.088 pruebas Service y sus capturas son referencias históricas. RH-02 deberá producir sus propias observaciones.

## Admisión del banco y límites de escritura

PC-004 custodia G/P/M y, después de la congelación aditiva de R1, identifica expresamente el commit de gobierno sucesor autorizado para cada verificación. Conservar las referencias históricas originales. Ante diferencia respecto de la identidad esperada para esa operación, registrar esperado/observado, STOP y revisión manual. Nunca cambiar de base para hacer coincidir resultados.

Para admitir RH-02 se requieren el PASS de RQA-001 sobre los bytes congelados, disposición RH-01 PASS de PC-004, nombramiento distinto de RHE-001 y admisión documentada del banco por PC-004. El diseño es factible condicionadamente. Esta sesión no acredita host, cachés, compatibilidad nativa, navegadores, control de red o almacenamiento privado de evidencia. La atestación de infraestructura precede al primer proceso de producto.

Preparar una VM o contenedor efímero con aislamiento de red y montajes demostrable. Origen P e historia necesaria de Git en soporte de lectura, copia desechable independiente con Git local, sin remotos utilizables para escribir. Comparar árbol/HEAD/estado inicial y ambos lockfiles con P. Separar copia de construcción, fixture A, fixture B de control, perfil por navegador, temporales y evidencia privada. Sin acceso a NAS, datos reales, directorios personales del operador, sockets del host, agentes SSH, credenciales, variables de publicación o instaladores con credenciales. HOME, TMP y cachés del proceso dentro del banco. Inventariar imagen, SO/arquitectura, versiones y hashes de Node, Yarn clásico 1.22.22, Git, Chromium, Firefox, driver, caché, bibliotecas SQLite y ABI de better-sqlite3 12.11.1. Service declara Node >=22.12.0. Fijar versión exacta compatible con el árbol instalado.

Permitir solo loopback dentro del banco; bloquear DNS y salida IPv4/IPv6 por política del host antes de instalar. Adjuntar política, montajes, sockets, contadores y denegaciones con marcas UTC. Comprobar controles mediante inspección local del aislamiento. No sondear servicios externos. Caché precargada verificable para ambos locks, incluido el tarball de SheetJS y binario o toolchain local compatible. Si Yarn o un lifecycle necesita descarga, detener, conservar el log y devolver BLOCKED. No ampliar red, instalar globalmente ni suprimir scripts para fabricar un PASS. Un intento de salida detectado se atribuye al proceso y se revisa antes de continuar. Una conexión externa efectiva es crítica.

En RH-02, probar build y Suite en la copia desechable. Para UI servir el dist atribuido a ese build en loopback bajo /ygocarder/, con Library en /ygocarder/library/ y proxy local /api/v1 al Service. Arranque revisado: `yarn --cwd workspace-server start` usa Node sobre dist/src/main.js. Configurar YU3DOH_WORKSPACE_ROOT en A, YU3DOH_WORKSPACE_HOST=127.0.0.1, YU3DOH_WORKSPACE_PORT=4312 y lista YU3DOH_ENABLED_EXTERNAL_SOURCES vacía. Registrar el comando exacto, hash y configuración del servidor estático/proxy del banco antes de admitirlo. El dev server de Vite configura host:true. No usar valores abiertos por defecto ni túneles. Para cada navegador conservar ruta/versión/hash de su ejecutable, comando y perfil, URL, user agent, hash de HTML/JS servido y PID del servicio. Una captura sin atribución no acredita el motor ni el build.

## Matriz de RH-02

Las filas llevan un ID base único. Para UI el ID efectivo añade motor, tamaño, tema y caso cuando corresponda. Ejecutar UI en Chromium y Firefox reales; usar 1440×1000, 900×1000 y 390×844, DPR 1, LIGHT y DARK para todas las filas visuales. Para arranque/fallback usar también los perfiles indicados en U07. Repetir mutaciones con fixtures independientes por combinación. Comparar contra oráculos fijados antes de la prueba, nunca contra datos generados por la misma observación que se pretende verificar.

**Severidad:** C crítica (integridad, autoridad, seguridad, custodia o flujo esencial); A alta (funcionalidad o accesibilidad exigida); B baja solo para observaciones accesorias con impacto justificado. C FAIL → STOP inmediato. A FAIL → REVISE y bloqueo de aceptación. Por ID: PASS exige todos los oráculos y evidencia íntegra; FAIL requiere contradicción observada; BLOCKED identifica la condición que impidió iniciar/completar; UNKNOWN identifica un efecto o resultado que no puede determinarse. Ninguna fila obligatoria incompleta se agrega como PASS.

**Evidencia común a cada fila:** ID efectivo, operador, G/P/M, digest del contrato, fechas UTC de inicio/fin, prerequisitos, comandos o pasos concretos, entrada, salida esperada y observada, severidad, estado y rutas de evidencia con tamaño/SHA-256. Conservar stdout/stderr completos, código de salida y versión del entorno; para UI añadir screenshot, DOM/ARIA, consola, fallos de página, red y snapshots antes/después. Las columnas siguientes especifican la evidencia particular adicional.

| ID | Sev. | Procedimiento futuro | Oráculo y evidencia particular |
|---|---|---|---|
| A01 | C | PC-004 coteja refs por lectura independiente; RHE compara HEAD y árbol fuente limpio con P y verifica localmente el objeto Git e07140d5a9555a17b7b2306a45625c14adfafc8e que consulta F04-U15. | Tres identidades esperadas, árbol, historia disponible y locks idénticos. Guardar respuestas y manifiesto inicial. Un ZIP de archivos por sí solo no satisface F04-U15. |
| A02 | C | Revisar montajes, permisos efectivos, red, cachés, versiones, procesos, valores de configuración permitidos y ausencia de secretos sin imprimir sus valores. Inventariar endpoints, scripts/lifecycles y dependencias de ambas instalaciones. | Banco reproducible con origen protegido, salida cerrada y B inaccesible al proceso mutador. Inventario y atestación. Si hay indicio de secreto, parar y aislar evidencia privada. |
| A03 | C | Sellar fixtures con IDs, semillas, revisiones y activos locales conocidos; incluir suficientes cartas para 2 páginas, coincidencias parciales y cero resultados, múltiples idiomas, LINK y estados reales de variantes. Registrar estado lógico inicial y archivos de B. | A/B inequívocos; sin activos remotos. Oráculo externo de IDs, orden, revisiones, marcadores y campos modificables. |
| G01 | C | En raíz ejecutar `yarn install --frozen-lockfile --non-interactive`. | Exit 0, node_modules/caché locales, lock raíz idéntico por bytes; log de lifecycle y red. |
| G02 | C | Ejecutar `yarn --cwd workspace-server install --frozen-lockfile --non-interactive`. | Exit 0, módulo SQLite nativo disponible para la ABI fijada; ambos locks idénticos y cero salida externa. |
| G03 | C | `yarn compile` desde raíz. | tsc --noEmit, exit 0; log completo sin error de tipos. |
| G04 | C | `yarn build` en copia. Registrar env permitido y descartar archivos .env con secretos antes de construir. | prebuild → build:manifest → scripts/build-asset-manifest.ts escribe public/asset-manifest.json con generatedAt; vite build produce dist, mapas y dos entradas. Manifest, inventario de dist, hashes y exit 0; plugin Sentry desactivado sin SENTRY_AUTH_TOKEN. |
| G05 | A | `yarn test:sc` desde raíz. | tsx scripts/test-simplified-chinese.ts termina 0; conservar aserciones y fallos de idioma/formato individuales. |
| G06 | C | `yarn test:library` y conservar las cuatro etapas enlazadas por &&. | Cliente, bridge, Grid/List y tema completan exit 0. F04-U01–16 visibles; U17–18 remiten a etapas previas. DT-U01–12. Una etapa omitida bloquea el conjunto. |
| G07 | C | `yarn --cwd workspace-server compile`. | tsc -p tsconfig.json emite en workspace-server/dist en la copia. Exit 0; inventario de salida incluido main.js. |
| G08 | C | `yarn --cwd workspace-server test` con TMP aislado. | tsx --test ejecuta los 21 archivos declarados al pie. Guardar TAP íntegro, totales, fallos, omitidos, cancelados y exit; cotejar cobertura con referencia 1088/0/0 e investigar discrepancia antes de PASS. Suites de fuentes externas con dobles locales. |
| W01 | C | Inicializar A vacío por flujo del Service. Cerrar limpiamente, inspeccionar DB en copia consistente de solo lectura y manifiesto Workspace. Reabrir. | READY, mismo workspace_id, formato 1, schema 8 e integridad SQLite «ok». Guardar identidad, consulta de versión, resultado de integrity_check y API. |
| W02 | C | Enumerar .sql en workspace-server/migrations, guardar hashes y contrastar historial aplicado con archivos. Usar los casos de migración de persistence/recovery y su fixture anterior soportada; repetir en versión actual. | Secuencia exacta 001–008, sin 009; checkpoint previo al cambio, historia coherente, repetición sin nueva migración/checkpoint; conservar antes/después. |
| W03 | C | En A crear punto de recuperación con estado S, cambiar un campo en la copia y restaurar con flujo soportado. Reiniciar y leer la carta. Revisar separadamente los casos de fallo/rollback de recovery.test.ts. | S restaurado, runtime recargado, DB coherente; evidencia del caso ACTIVE→RECOVERY_REQUIRED cuando no se prueba rollback. Sin copia en caliente de un archivo SQLite aislado de su WAL. |
| W04 | C | Probar inicialización rechazada con fixture ocupada y caso de archivo ajeno de initialization.test.ts. | Rechazo atribuible, bytes ajenos y B intactos; ninguna inicialización parcial declarada exitosa. |
| U01 | C | Desde Library abrir Detail de carta A y preparar en Carder; leer idioma, identidad, frame, marcadores y activo esperado. Abrir Carder solo en perfil de control. | Identidad y valores coinciden con fixture; carga de origen local. Preparación y apertura sin mutación de contenido canónico. Carder independiente permanece utilizable. |
| U02 | C | Cambiar un campo permitido en Carder, guardar explícitamente, cerrar, reabrir desde Library y leer por Service, incluyendo otra localización y carta B de control. | Un cambio aceptado en la carta y revisión esperadas; lectura durable del valor nuevo, campos y otras cartas preservados. Red, estado lógico y recibo sin exponer grants reutilizables. |
| U03 | C | Preparar A en Carder, editar A primero en Library y guardar; intentar el guardado obsoleto desde Carder. Revisar caso no-op y replay del suite G08. | Conflicto sin sobrescribir cambio vigente; no-op conserva revisión canónica y el grant anterior queda rechazado tras rotación. Respuestas y comparación de valores/revisiones. |
| U04 | A | Buscar, combinar filtros de familia/idioma/clasificación, paginar y limpiar; observar carga, vacío, sin coincidencias y un error local inyectado por separado. | IDs/orden/total/página corresponden al oráculo; estados distinguibles; recuperar consulta tras retirar fallo. 503 inyectado etiquetado y aislado del tráfico natural. |
| U05 | A | Alternar LIST/GRID con consulta y página activas. Abrir detalle mediante su propio control y alternar la vista. | LIST inicial; mismas cartas, orden, filtros, página, detalle y revisión. List una columna; Grid 3/2/1 para 1440/900/390; sin overflow horizontal del documento. Guardar anchos renderizados. |
| U06 | C | Seleccionar dos cartas en Batch, ocultar una por filtro, cambiar vista y tema, regresar; inspeccionar IDs y expected_revision. En copia separada confirmar clasificación explícita y probar cancelación. | Checkbox independiente de Detail; contador oculto correcto, selección/revisiones originales conservadas. Solo confirmación aplica el cambio previsto a los IDs previstos. Snapshots y deltas. |
| U07 | A | Primer render con clave ausente, inválida, lectura denegada, LIGHT o DARK válidos; alternar, recargar, negar escritura y variar preferencia del SO. | Perfil sin valor válido arranca DARK, valor válido conservado, atributo data-yu3doh-library-theme aplicado antes del primer contenido; cero escrituras de arranque. Selector solo LIGHT/DARK escribe yu3doh.library.theme.v1; fallo al escribir conserva selección temporal con aviso. Traza previa al render y almacenamiento antes/después. |
| U08 | C | Con Detail y editor sucio, errores de validación, paginación, filtros y Batch poblados, cambiar solo tema. Comparar snapshots y ventana de red estrictamente delimitada. Abrir Carder en mismo origen. | Igualdad de IDs, orden, expected_revision, selección, ocultos, editor, validación y readiness; cero peticiones API por el cambio y cero mutación de dominio. Carder sin atributo, lectura de clave ni CSS de tema Library. |
| U09 | A | En carta LINK recorrer con teclado el selector 3×3. Activar/desactivar las ocho direcciones por separado, probar centro, guardar combinación válida y reabrir en Detail/Carder. | Ocho direcciones únicas, centro inactivo, nombre accesible y estado pressed correctos, foco visible. Ida/vuelta conserva el conjunto. Ejemplo del bridge TOP_LEFT/TOP/RIGHT/BOTTOM → 1/2/6/8; CENTER y 5 inválidos. |
| U10 | A | En Service real preparar los estados de readiness (STANDARD,OVERFRAME) (0,0), (1,0), (1,1); provocar la situación de Preferred prevista y documentar texto, variante e indicadores en Detail. | El aviso distingue la disponibilidad real de cada modo conforme al oráculo del componente, sin promover readiness o cambiar preferencia por mostrarlo. Guardar respuestas del Service, DOM y contraste. |
| U11 | A | Para (0,1) invocar solo el formateador/componente con entrada controlada y renderizar presentación aislada etiquetada SYNTHETIC. | Texto distingue OVERFRAME listo y STANDARD incompleto; evidencia de texto, origen del render y contraste. OVERFRAME READY implica STANDARD READY en el Service. Esta fila nunca aporta cobertura E2E de Service, guardado o persistencia. |
| U12 | A | Recorrer con Tab/Shift+Tab, activar por teclado, abrir/cerrar Select, Drawer, Modal y confirmación, recorrer Grid/List, Batch, marcadores, avisos y selector de tema. | Foco visible, orden y retorno lógico, nombres/roles/estados accesibles, escape o cierre accesible, sin trampa fuera de modal. Capturas enfocadas y árbol de accesibilidad por superficie. |
| U13 | A | Medir color efectivo sobre fondo compuesto de texto, placeholders, controles, selección y foco en ambas paletas, incluidos portales, aviso Preferred y Link Marker. | Texto normal/placeholder ≥4,5:1 y límites significativos/foco ≥3:1; registrar colores, fondo, razón, selector y screenshot. Una comparación de tokens sin render es insuficiente. |
| U14 | C | En flujo de Variant y Review/Confirm, abrir con estados conocidos, modificar un borrador, cancelar revisión y después confirmar en fixture independiente. | Cancelación preserva revisión y valores; confirmación explícita afecta solo bloques/carta previstos. Evidenciar estados, payload saneado, respuesta y lectura posterior. |
| U15 | C | Interrumpir disponibilidad del Service únicamente dentro del banco, intentar lectura, restablecer y reabrir. Correlacionar UI y logs con W03 y distinguir fallo de red de corrupción. | Estado indisponible visible y recuperable, sin declarar guardado ni duplicar mutaciones; lectura posterior consistente. Ante efecto de escritura incierto aplicar STOP. |
| Z01 | C | Cerrar Service y navegadores, sellar evidencia, comparar fuente original, locks, B, refs y destinos escritos con inventario inicial. Clasificar cambios por operación y proceso. | G esperado en esa fase, P y M intactos. Solo derivados de build/instalación, temporales, perfil, evidencia y deltas autorizados de A en el banco. Cualquier diferencia sin explicación impide aceptación. |

Usar snapshots lógicos ordenados por clave, con revisiones y relaciones, para comparar antes/después de cambios visuales. Para bytes físicos, detener escritor o usar respaldo SQLite consistente y registrar manejo de WAL/SHM. Verificar por separado archivos de la fuente protegida, locks, canario B y estado lógico de A: el hash del archivo DB abierto por sí solo no prueba ni descarta una mutación de dominio.

## Riesgo, custodia y decisión

El fallo de mayor impacto es escribir fuera del banco o exponer datos mediante compilación, instalación o navegador. No se habilitan deploy, predeploy, gh-pages, build:sentry, sentry:sourcemaps, publish ni lint (--fix). Revisar scripts y configuración estáticamente. Toda ejecución o edición para reparar resultados queda fuera del encargo. El segundo riesgo es adjudicar una prueba al SHA, fixture o motor equivocado. Manifestar fuente, binarios, build servido y propietario de la evidencia en cada resultado. El tercero es aceptar un falso éxito por omisión: el exit 0 de un proceso y una captura aislada no sustituyen el oráculo funcional.

RHE-001 sella un directorio privado por intento con inventario de entorno/aislamiento, entrada y semilla, salida cruda, TAP, comandos, cronología, capturas originales, trazas y estado previo/posterior. Guardar nombres relativos inequívocos, bytes y SHA-256 de cada miembro en manifiesto ordenado; registrar SHA-256 y tamaño del manifiesto y del contenedor en recibo externo. Separar originales de copias saneadas, documentar la derivación y quién puede leer cada una. Proteger grants sintéticos y cabeceras sensibles; si aparece dato real, STOP y custodia privada. PC-004 valida disponibilidad, extracción, número de miembros, hashes y acceso efectivo de RQA-001 antes de declarar recibido. Sellar evidencia antes de descartar banco. Preservar resultados parciales e intentos originales; nunca completar un hueco por memoria.

Ante pérdida de atribución, datos reales, refs divergentes, aislamiento fallido, escape de red, mutación inesperada, FAIL crítico o efecto de escritura UNKNOWN: detener la secuencia, anotar último ID seguro y efecto incierto, preservar evidencia y hacer solo lectura de estado para PC-004. Ningún retry automático, rollback improvisado o rebase. Si falta capacidad antes de empezar, BLOCKED. Ante resultado indeterminable, UNKNOWN e INCONCLUSIVE en la disposición correspondiente. Un defecto acotado requiere permiso de implementación separado y nuevo candidato/QA; una decisión de dominio o alcance vuelve a Roadmap. Los límites PP-002, ONLINE-1C y soporte permanecen independientes.

## Dictamen independiente y retorno

| Control de RQA-001 | Evidencia a cotejar para admitir el diseño |
|---|---|
| D01 | Autor, destinatario, ruta, commit y blob de congelación, bytes y SHA-256 iguales al recibo original. |
| D02 | Concesión acotada, secuencia y exclusiones de ramas, permisos, publicación, proveedores y datos reales. |
| D03 | IDs únicos, pasos, oráculos reproducibles, severidad y estado por combinación. |
| D04 | G01–G08 frente a ambos package.json, scripts transitivos, outputs y restricciones de red. |
| D05 | A02/A03, pruebas de aislamiento, fixtures, salida cerrada y factibilidad separada. |
| D06 | W01–W03 y G06: schema 8, formato 1, historial 001–008 y ausencia de 009. |
| D07 | U01–U15 por motor, tema y tamaños, accesibilidad con DOM, mediciones y persistencia. |
| D08 | U10 natural frente a U11 de presentación sintética, con procedencia inequívoca. |
| D09 | Raw, cronología, versiones, manifiesto, hashes y entrega reproducible al revisor. |
| D10 | Severidad, lectura tras UNKNOWN, parada y tratamiento de evidencia faltante. |
| D11 | RHD-001 autor, RHE-001 ejecutor, RQA-001 revisor independiente, PC-004 decisor, Owner reservado para cambios de alcance/release. |
| D12 | Reconciliar P, cierre RUN 026 y ledgers v22/v3 con fuentes exactas; distinguir evidencia previa de datos futuros. |

PC-004 verifica el digest transportado fuera del archivo, congela aditivamente el original bajo la ruta handoffs indicada y documenta su commit/blob y autoría antes del encargo independiente. RQA-001 emite RH-01 PASS, REVISE o INCONCLUSIVE con fundamento por D01–D12; PC-004 registra su disposición. La admisión posterior del host es una decisión verificable separada. En RH-03, solo tras congelar RH-02, RQA-001 coteja todos los IDs y archivos crudos, reconstruye las comparaciones y emite PASS, REVISE o BLOCKED/INCONCLUSIVE. PC-004 dispone el resultado; toda fila obligatoria requiere PASS, toda observación baja exige aceptación explícita. Promoción a main requeriría nueva decisión del Owner. Pendientes actuales: congelación/acuse, QA independiente, disposición de PC-004, nombramiento del ejecutor y admisión técnica del banco.

## Inventario de fuentes

Cada ruta se resuelve en el repositorio indicado con su alias de commit y blob. Los lockfiles se identificaron por blob. El inventario de scripts describe código inspeccionado, no resultados de ejecución.

### Gobierno G

| Ruta | Blob Git |
|---|---|
| `routing/ROUTE-PC-004-RH001-RHD001.md` | `fca5e11cdd1f6fdb2874a0a46ecc532a6763fd40` |
| `control/PC-004_RH001_OWNER_AUTHORIZATION.md` | `8e87b154e7e75a0eee2c3c4d85169778da5c01df` |
| `scopes/PC-004_RH001_RELEASE_HARDENING_SCOPE.md` | `78c178737cd3648c7dc49021c512ff5b338575d7` |
| `validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md` | `c2724f6531967124e6fcd9a20d1c5fe4478b7421` |
| `control/OWNER_DIRECTION_POST_P6_SEQUENCE.md` | `2880cac35091b4b48fe8e087c39bf047035ff47b` |
| `runs/RUN-026_CLOSURE_DISPOSITION.md` | `dfec57cd178e39848951fa8918c9cad6ca50c3ba` |
| `validations/RUN-026/DQA-006_EXTERNAL_QA_REPORT.md` | `720b92a4f2d3685fe3f71c4f7d4014d7d64b5d43` |
| `requests/CR-0001-v22.md` | `3412d503fd6c859c1e60b5e76e712818e6c8d465` |
| `requests/CR-0002-v3.md` | `fb9fe65e4045103bf9fae699261d3ed7b875cf06` |

### Producto P

| Ruta | Blob Git |
|---|---|
| `package.json` | `011d849ab83b9805373a62171d9be4ab34e58971` |
| `workspace-server/package.json` | `24f58054e45aa21dc6e489c2e5935ee3591696ff` |
| `vite.config.ts` | `cef43bee7f2eefe6d9c9dda47ce1f9397c501027` |
| `scripts/build-asset-manifest.ts` | `4799267d6e91ed374f73121081eb6cadb15940f9` |
| `scripts/test-simplified-chinese.ts` | `a6604fba73257b202d7935a38cdee4fde9ffa0ce` |
| `scripts/test-library-client.ts` | `bb629313643e8e9b8639e42998e4b9cde0c87e85` |
| `scripts/test-workspace-bridge.ts` | `6a5321369501de813b59b653d243d082487441b0` |
| `scripts/test-library-grid-list.ts` | `acb0047f8a26240a6521d43424c70e23c14f4958` |
| `scripts/test-library-theme.ts` | `6c1e1c83d4486bf11340f203d25bf0612a59bdc5` |
| `workspace-server/tsconfig.json` | `0660a1b7589e03e14a3d07a544ebe5aab2727374` |
| `workspace-server/src/main.ts` | `88247e4f46511ca64dae162cab5cf914366f4a98` |
| `workspace-server/test/recovery.test.ts` | `2baf4f50faf11a52e62eab6582407efa3a6e3016` |
| `workspace-server/test/carder-write-back.test.ts` | `08cef5234f420ae854b101f1246db58f956fc986` |
| `workspace-server/test/persistence.test.ts` | `7fde2df37e405a37a43fe3e99d7d6f7ed13e02db` |
| `src/library/theme.ts` | `4c7e82ee98cf5b8aa14ecd90cf04ce695e8efae2` |
| `workspace-server/src/config.ts` | `1d420c2cad51d23a099cbea18b58624b65e3cb88` |
| `workspace-server/src/persistence/constants.ts` | `db7f2f7a7622c9a84643ef4fcd47a4e181fe69f0` |
| `src/library/index.tsx` | `fa78c3cdff0af99c4c6c89f3e718709b14bbb40c` |
| `tsconfig.json` | `db18b200dfb5c5e9c913a0712f9d54c45e0711a2` |
| `yarn.lock` | `a5003d51b712a08b0997f252e6a1db264be54cc3` |
| `workspace-server/yarn.lock` | `d5bb84eb4f32267e3854838385fdcbb83591f9e0` |
| `workspace-server/src/workspace/types.ts` | `e4b72e0729726f2765e0899a52ec6be90afafb86` |
| `workspace-server/test/initialization.test.ts` | `8d0e7bb920a4bef395c53802ec78e259bf69c107` |

### Suite Service que invoca G08 en P

| Programa | Blob Git |
|---|---|
| `workspace-server/test/workspace-service.test.ts` | `1de5744dc80614ce9575d5103301aa8efc50255a` |
| `workspace-server/test/persistence.test.ts` | `7fde2df37e405a37a43fe3e99d7d6f7ed13e02db` |
| `workspace-server/test/canonical-domain.test.ts` | `3c0e3d5981f288de6796ab60985fa5592768c960` |
| `workspace-server/test/asset-indexer.test.ts` | `85f2f5f6dc83ab9af278403022d7a546cc816929` |
| `workspace-server/test/managed-assets.test.ts` | `ef9d204b1ce309681c7ed230dc4ccbe543e1f167` |
| `workspace-server/test/library.test.ts` | `c393e1eeae825e8c8065dfd41f8aeaa3d874016a` |
| `workspace-server/test/library-editor.test.ts` | `9d1c1b7bd720b97712d9ec898ddd752b0eeb3c01` |
| `workspace-server/test/library-assets.test.ts` | `971d5b8d9af37eae9e164eafecb0d2d6521e22bf` |
| `workspace-server/test/carder-prepare.test.ts` | `4193836297f3713672fe099b554a436731aff708` |
| `workspace-server/test/recovery.test.ts` | `2baf4f50faf11a52e62eab6582407efa3a6e3016` |
| `workspace-server/test/asset-mutation.test.ts` | `fcf7a67b686da0624d131340f593b66f0d3d043f` |
| `workspace-server/test/variant-lifecycle.test.ts` | `29fa44b7ee14f2f409277c9d631bf88fd60c4321` |
| `workspace-server/test/confirmation-review.test.ts` | `fe65008f3c1a3eccc12d2c3f0fb3fe4cbf341288` |
| `workspace-server/test/initialization.test.ts` | `8d0e7bb920a4bef395c53802ec78e259bf69c107` |
| `workspace-server/test/carder-write-back.test.ts` | `08cef5234f420ae854b101f1246db58f956fc986` |
| `workspace-server/test/library-batch-classification.test.ts` | `bf190555345ec257c6a7fcfe7a320918b2ff19ee` |
| `workspace-server/test/external-sources.test.ts` | `faa593fdf44e6f9037b2c1fd026662f5ac54542b` |
| `workspace-server/test/external-acceptance.test.ts` | `6daabb87f217211898173f71f3fec7951c44437e` |
| `workspace-server/test/structure-v2.test.ts` | `7b27fc5e7cd088acc354832d0b095447bd47b643` |
| `workspace-server/test/structure-acceptance.test.ts` | `9a6e9dd392c9e8e5ed152d62eec322920e87f844` |
| `workspace-server/test/rc-canonical-null-zero.test.ts` | `2c9aaa50b7af8df69d9900d760e772a856df65e3` |

**Disposición de autor: READY FOR INDEPENDENT RH-01 QA.**
