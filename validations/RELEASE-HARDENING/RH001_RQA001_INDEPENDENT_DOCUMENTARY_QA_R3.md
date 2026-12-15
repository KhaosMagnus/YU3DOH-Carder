# YU3DOH Carder · RH-01 · Revalidación independiente de R3

**RQA-001 → PC-004 | PASS documental · 12/12 | RH-02 BLOCKED**

Encargo `PC-004-RH001-RQA001-DQA-R3` · 15 de diciembre de 2026. Revisor INDEPENDENT_RELEASE_QA / RQA-001. Autor RELEASE_DESIGN / RHD-001. Autoridad `PC-004-RH001-AUTHREQ-001 — GRANTED — BOUNDED`. Retorno único para recepción, custodia y disposición de PROJECT_CONTROL / PC-004.

**Recomiendo a PC-004 aceptar el diseño R3 identificado abajo.** R2-Q01 y R2-Q02 quedan CLOSED en el diseño. Se completa H03. H01, H02 y H04 conservan su cierre documental. Hallazgos residuales abiertos en esta revisión: **0**. Los 31 casos y sus subcasos técnicos siguen **NOT_TESTED**. El estado oficial de entrada es RH-01 REVISE, RH-02 BLOCKED y RH-03 NOT STARTED. La decisión de PC-004 sigue pendiente.

## 1. Identidad y método

Repositorio `KhaosMagnus/YU3DOH-Carder`. Se recuperaron la instrucción íntegra, el recibo y los originales mediante consultas de GitHub por SHA. Se contrastaron las cláusulas con los cuerpos de las funciones, los DTO, los manifiestos y las pruebas existentes como texto. Para cada blob comprobado se recalculó SHA-1 sobre el encabezado Git de blob y los bytes UTF-8, conservando el LF final. Los SHA-256 se calcularon sobre los bytes sin encabezado. Los hashes y el tamaño de este informe se entregan en el recibo externo.

| Alias | Referencia inmutable |
|---|---|
| A · activación R3, meta/project-control | `0c985b32bc981e890d0b4e6492c9428f1e5586d3` |
| J · orden de corrección R3 | `1cd1ad68004e764e749684a5390bf1a3c1d08d03` |
| Activación R2 | `88ef68c1bdf37f3ba1362187da14bc0767d48b0e` |
| F · corrección R2 | `ebabfd6bd50823c5a28fc9f7b10dcdf78f6ecf94` |
| C · activación R1 | `d15bbb62546ffaf50636469f89d85dbc58811f24` |
| G · diseño original | `01fac747ee298fae1568abf303d7751e7c26f343` |
| P · feature/workspace-v0.1 | `e11579950ef7ed20e4b6eeee88f9c3597c1f074b` |
| M · main de referencia | `54cc3aad246c89a29f2a18be63c539db68cae041` |

El candidato es `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R3.md` en A. Blob `c58c218c16efd4a55968c261275c606ac36e47b7`. La ruta y el recibo coinciden en autoría, encargo, concesión y P. El cotejo se refiere a los commits congelados. La consulta preliminar de refs por Git no completó TLS. El conector de GitHub permitió consultar los commits y archivos por SHA. Los nombres de las ramas se comprobaron por el conector, sus puntas actuales quedan sin certificación independiente en este informe. A01 deberá cotejar las refs esperadas para la fase que PC-004 disponga.

| Original en A | Bytes | SHA-256 recalculado |
|---|---:|---|
| Contrato R3 | 79960 | `a617087fcb5b9ab0d8e32d2ce41dc310b89c8d2d40504801d9c6338a52e043fd` |
| Contrato R2 | 71620 | `cefc9e9e30d5acdc0b62a05f1e9dc9ebceec10b96985e7451fbeaeea400ae71f` |
| QA R2 | 19718 | `16976a714568001d14c768778dd3231947ffd807f19e76b2a52739faf91cd6e5` |
| Contrato R1 | 27469 | `45b0ef8adc6b41e80a0c7e0fa7dd701c4d022bf27b0c6cada640461fba31e038` |
| QA R1 | 22906 | `1db3ee2ede5d16c4fb9ae9cde7e26a9d265d31b1cf17f721e4ea8cd85cd20c32` |

§9 arroja **104/104** coincidencias de ruta y blob (10 F, 9 G, 85 P) y **50/50** coincidencias de longitud y SHA-256 declarados. §10 arroja **23/23** coincidencias (9 J, 14 P). Son recuentos por tabla y contienen referencias repetidas. El apéndice identifica las fuentes decisivas y los inventarios íntegros quedan vinculados al blob R3. La matriz de §8 contiene una columna histórica de R1. La adjudicación actual figura en §4 de este informe.

## 2. Cierre de H03 y de los dos hallazgos de R2

### R2-Q01 · HIGH · CLOSED · U14-V · D03/D07

R3, líneas 144–151 y 246. El control de concurrencia usa un HMAC con clave aleatoria por instancia sobre el estado de activos del Workspace. La consulta incorpora todas las preferencias y bindings. El runtime suministra los mismos tokens a Library y a Variant Lifecycle. La escritura de preferencia sustituye el UUID de revisión y el sello temporal de esa fila. El servicio reconstruye el estado y el DTO incorpora el token en cada rol, aunque el activo sea null. Las fuentes directas son `asset-mutation/state.ts` L30–44, `workspace/runtime.ts` L84–86, `variant-lifecycle/service.ts` L53–61, `preferences.ts` L5–8, `library/asset-service.ts` L71, 134–154 y `asset-dto.ts` L221–260, bajo workspace-server/src.

| Momento | Oráculo exigido en R3 | Adjudicación |
|---|---|---|
| GET previo en cada copia | t0 no vacío en raíz, BS/BG/OF y lectura de control 313. Preferencia 321 de 311, revisión canónica 2. | PASS |
| Cancelación | Sin POST de preferencia ni PATCH canónico. Se conservan 321, t0, fila y revisiones en el mismo runtime quieto. | PASS |
| Confirmación | POST con t0 y variante 322. El 200 y el GET posterior tienen t1 distinto de t0 en raíz y cada rol, incluidos EMPTY. Ausencia, token anterior o divergencia invalidan el resultado. | PASS |
| Dominio | Comparación sin duplicados por carta, variante y rol. Solo se excluye del cotejo profundo el token ya verificado. Se conservan identidades, claves, etiquetas, fuentes, readiness, slot_state, activo completo, candidatos ordenados, issues, campos adicionales, archivos, hashes, bindings y procedencia. | PASS |
| Control y reinicio | El token global se propaga a 313 y demás lecturas del mismo Workspace. Se preserva su dominio. Tras reinicio se exige coherencia interna con la clave nueva y persistencia del dominio. | PASS |

El 200 permite cambiar la preferencia 321→322 y la revisión y fecha propias de esa fila. La revisión canónica de 311 permanece en 2. Una comparación que aceptara t1 solo en la raíz y t0 en un BG vacío fallaría ahora de forma explícita. También fallaría una alteración de candidatos con tokens correctos. Si 313 carece de variantes, su raíz sigue siendo comprobable y la cobertura de roles vacíos se obtiene en 311. La interferencia exige STOP y BLOCKED/INCONCLUSIVE. La contradicción demostrada con evidencia completa constituye FAIL crítico.

### R2-Q02 · MEDIUM · CLOSED · U02/U03 · D03/D07

R3, líneas 117–138 y 234–235. Library realiza PREPARE antes de abrir la pestaña. El arranque de Carder usa la intención para solicitar su propio DTO. La sesión adopta identity.write_grant, envía state.grant y adopta el reemplazo tras éxito. El servidor verifica la concesión antes de comprobar la revisión canónica. Si tiene éxito, emite el reemplazo y revoca el valor presentado incluso cuando no hubo cambio de dominio. Ver `open-in-carder.tsx` L85–99, `src/app.tsx` L357–360, `startup.ts` L32–34, `fetch-prepare.ts` L9–48, `prepare-working-card.ts` L127, puente `write-back.ts` L37–69 y Service `prepare-service.ts` L230, `write-grants.ts` L17, 52–127 y `write-back.ts` L112–148 y 302–341.

| Rama | Evidencia que determina el resultado | Adjudicación |
|---|---|---|
| Procedencia | gL corresponde a Library. g0 requiere igualdad de huellas entre respuesta de arranque de Carder, sesión adoptante y POST original de esa pestaña. Iniciador, documento, invocación, runtime, petición/respuesta, UTC y alcance distinguen preparaciones coincidentes. | PASS |
| U02 | En cancelación se registra adopción sin consumo. Al guardar, un 200 reconoce TEXT:EN, pasa 2→3 y deja el bloque DRAFT. La huella de g1 en el recibo coincide con la sesión antes del cierre. Lectura independiente y reinicio comprueban persistencia y control. | PASS |
| U03 conflicto | g0 sellado en revisión 2 sigue vinculado a la pestaña. Library gana con PATCH y GET de revisión 3. Se espera 409 REVISION_CONFLICT, sin rotación, reemplazo ni cambio del estado ganador. La sesión queda obsoleta. | PASS |
| U03 no-op | En copia separada, 200 con revisión 2 estable, g1 distinto y adoptado. El único replay instrumental previsto exige los mismos bytes y g0 consumido, IDs de ambos POST, mismo runtime y vigencia, sin otra preparación, expulsión o reinicio. Solo entonces procede esperar 403 NO_WORKSPACE_CARDER_SESSION y estado intacto. | PASS |

El registro tiene TTL y expulsión FIFO. Un 403 por expiración también sería posible sin demostrar revocación. R3 excluye esa inferencia y la confusión con gL o g1. La falta de atribución detiene la adjudicación como BLOCKED/INCONCLUSIVE. Con evidencia completa, un resultado contrario implica FAIL crítico. UNKNOWN activa la parada ante efecto incierto. Los valores originales quedan bajo custodia privada y los recibos compartidos usan huellas y alias. Estas son deducciones de fuente. Se realizaron cero PREPARE, escrituras de producto o replays.

U14-B mantiene la revisión del bloque persistido separada del flujo PREFERRED. El POST de confirmation-review evalúa el DRAFT ya guardado en revisión 3. Cancelar conserva ese guardado. En otra copia el PATCH de confirmación produce revisión 4 y procedencia MANUAL. Se completa así el cierre documental de H03.

## 3. Diferencias acotadas y ausencia de regresión

La comparación ordenada ubica los cambios de contenido en las líneas R2 117, 125, 130, 132, 134 y 141, las adiciones de los dos recibos de §5 y las filas 226, 227 y 238. Los demás cambios corresponden a identificación, digest de referencia, encabezados y §10. Las secciones 3, 4 y 6 coinciden íntegramente entre R2 y R3. También se comprobó su correspondencia con P.

| Control | Contraste independiente | Resultado |
|---|---|---|
| H01 | index.html L31 conserva el script de analítica. §3 exige aislamiento antes de instalación, política DNS/IPv4/IPv6, control positivo local, denegación previa al despacho en ambos motores y popups, evidencia de frontera, HTML atribuible y funcionalidad. Distingue intento abortado, 503 local y escape crítico. | CLOSED |
| H02 | Orden normalizado y desempate por ID antes de paginar. EN da Q01, Q03, F01…F48 y luego Q04, Q05, Q02. ES da Q02, Q03, F01…F48 y luego Q04, Q05, Q01. Q03 usa EN. Zeta en ES devuelve Q02 y Q01. Preferred (1,1) elimina el aviso de indisponibilidad. (0,1) queda sintético porque OF con BG o BS también habilita STANDARD. | CLOSED |
| H04 | Radios fuera del Drawer, ancho 720, destroyOnClose y descarte explícito. Se conserva la prueba ordinaria por teclado y ratón en los tres anchos. La sonda etiquetada mide continuidad del borrador Level 13. El descarte y reapertura recuperan Level 4. El bloqueo ordinario conserva su estado. | CLOSED |
| Seguridad y aceptación | Persisten límites de escritura, exclusiones, STOP, protección de originales y regla que impide agregar PASS cuando falta una obligación. El ejecutor debe probar la captura de red antes y después de la ventana observada. | PASS |

La extracción de la matriz principal en R1, R2 y R3 produce la misma secuencia de **31 pares únicos de ID y severidad**. Se excluyeron las tablas de subcasos. Las 28 filas distintas de U02/U03/U14 conservan su texto. Cada fila sigue NOT_TESTED.

| Grupo | Severidad crítica C | Severidad alta A | Cobertura preservada |
|---|---|---|---|
| A | A01–A03 | — | Identidad, aislamiento y semillas |
| G | G01–G04, G06–G08 | G05 | Instalaciones, compilaciones, build y suites |
| W | W01–W04 | — | Inicialización, migraciones, restauración y rechazo |
| U | U01–U03, U06, U08, U14–U15 | U04–U05, U07, U09–U13 | Bridge, Library, Batch, temas, accesibilidad, persistencia y recuperación |
| Z | Z01 | — | Cierre, integridad y frontera de red |

## 4. Matriz independiente D01–D12

| ID | Dictamen documental | Fundamento |
|---|---|---|
| D01 | PASS | Original en A, recibo, ruta, hashes e inventarios coinciden con las identidades congeladas. |
| D02 | PASS | La concesión acotada exige admisión separada y reserva cambios de producto, permisos y promoción. |
| D03 | PASS | 31 métodos, severidades y estados conservados. Los recibos de §5 distinguen resultados contradictorios de atribución incompleta. |
| D04 | PASS | Los dos package.json respaldan G01–G08. Compile raíz usa noEmit. Prebuild regenera public/asset-manifest.json con generatedAt. Vite emite dos entradas y mapas. Service emite dist. G06 depende del objeto e07140d5a9555a17b7b2306a45625c14adfafc8e. G08 enumera 21 programas. |
| D05 | PASS | §3 mantiene control de red por capas, copias y canario separados, caché offline, control de secretos y cierre Z01. |
| D06 | PASS | Constantes de schema 8 y formato 1, historial contiguo 001–008, exclusión de 009, checkpoint, idempotencia, restore y WAL cubiertos por G06 y W01–W04. |
| D07 | PASS | Chromium y Firefox, 1440×1000, 900×1000 y 390×844, DPR 1, LIGHT/DARK, teclado, contraste, transacciones y lecturas independientes con oráculos corregidos. |
| D08 | PASS | U10 cubre tres combinaciones naturales. U11 limita la cuarta a presentación sintética sin crédito E2E. |
| D09 | PASS | Identidad por intento, trazas, originales privados, huellas, derivación saneada y acceso verificable del revisor. |
| D10 | PASS | STOP, lectura y revisión manual ante incertidumbre, pérdida de procedencia o fallo crítico. El replay deliberado exige éxito previo inequívoco. |
| D11 | PASS | RHD diseña, RQA revisa, RHE ejecutaría y PC-004 dispone. RH-03 requiere evidencia congelada y revisor distinto del ejecutor. |
| D12 | PASS | v22, v3 y cierre RUN 026 sustentan P. DQA-006 evaluó evidencia de DEV-008 recuperada por DEPLOY-006. El recuento 1.088/0/0 se conserva como histórico. |

## 5. Recomendación de admisión

**RH-02 debe permanecer BLOCKED.** Corresponde a PC-004 verificar el original, disponer formalmente RH-01 y, si lo acepta, acreditar por separado al ejecutor RHE-001 y al banco desechable. Siguen pendientes la identidad de refs al momento de admisión, el aislamiento efectivo, las cachés y el binding SQLite para la ABI elegida, la capacidad real de ambos drivers para atribuir solicitudes y observar la sesión, y la custodia privada con acceso para RH-03. Una sesión interna no observable deja incompleta la cadena de g0/g1. RH-03 requiere los resultados técnicos congelados. La promoción a main conserva su decisión independiente del Owner.

## Apéndice de fuentes

Cada ruta se resuelve en el repositorio indicado con el SHA del alias. Las filas A cubren la publicación y los originales previos. Las filas J y P reproducen las 23 referencias focalizadas verificadas. Se añaden los dos archivos de conexión entre runtime y rutas HTTP. El resto de fuentes de continuidad figura en §9 del original R3 verificado.

| Commit | Ruta | Blob Git |
|---|---|---|
| A | `routing/ROUTE-PC-004-RH001-RQA001-R3.md` | `c57b384e20ca7da6201575d2fe135d4caa833cbf` |
| A | `validations/RELEASE-HARDENING/RH001_RHD001_R3_RECEIPT_AND_REQA_ACTIVATION.md` | `ab392609e84d545dd759772e969d01cc1288403e` |
| A | `control/PC-004_RH001_RHD001_R3_FOCUSED_CORRECTION_ORDER.md` | `65775018580a24e47223566d8fc96bdf72b8665f` |
| A | `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R3.md` | `c58c218c16efd4a55968c261275c606ac36e47b7` |
| A | `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md` | `0f59cc17cda72382b408d2a93f20ee2a57546fd1` |
| A | `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md` | `f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2` |
| A | `validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R2.md` | `c4367a09b7957c2ac1690a509b77524e1720ffe7` |
| A | `validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R1.md` | `dcbd96ef2925a805818b6f41dabde14077cbc157` |
| A | `control/PC-004_RH001_OWNER_AUTHORIZATION.md` | `8e87b154e7e75a0eee2c3c4d85169778da5c01df` |
| A | `runs/PC-004_RH001_RQA001_R2_REVISE_DISPOSITION.md` | `520df1db14f9028b0b7582c9a560618aaaf12c6a` |
| A | `validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md` | `c2724f6531967124e6fcd9a20d1c5fe4478b7421` |
| J | `routing/ROUTE-PC-004-RH001-RHD001-R3.md` | `ef258ea499b2e32753cda93eb3a664548be7a42c` |
| J | `validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R2.md` | `c4367a09b7957c2ac1690a509b77524e1720ffe7` |
| J | `runs/PC-004_RH001_RQA001_R2_REVISE_DISPOSITION.md` | `520df1db14f9028b0b7582c9a560618aaaf12c6a` |
| J | `control/PC-004_RH001_RHD001_R3_FOCUSED_CORRECTION_ORDER.md` | `65775018580a24e47223566d8fc96bdf72b8665f` |
| J | `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md` | `0f59cc17cda72382b408d2a93f20ee2a57546fd1` |
| J | `handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md` | `f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2` |
| J | `control/PC-004_RH001_OWNER_AUTHORIZATION.md` | `8e87b154e7e75a0eee2c3c4d85169778da5c01df` |
| J | `scopes/PC-004_RH001_RELEASE_HARDENING_SCOPE.md` | `78c178737cd3648c7dc49021c512ff5b338575d7` |
| J | `validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md` | `c2724f6531967124e6fcd9a20d1c5fe4478b7421` |
| P | `src/library/open-in-carder.tsx` | `6123580c72e5d273e12be0a34cf590cc8c7d7efa` |
| P | `src/app.tsx` | `35405f325fcaa92b44291772e0e3effabbb717ae` |
| P | `src/service/workspace-bridge/startup.ts` | `56074939f57f59046fc4599e28235a671bb99f0b` |
| P | `src/service/workspace-bridge/fetch-prepare.ts` | `ceeccf043e8eeeefddf1f32d055d1bea33c13abf` |
| P | `src/service/workspace-bridge/prepare-working-card.ts` | `8c87304f6282350aa8366000049497aa331c553e` |
| P | `src/service/workspace-bridge/write-back.ts` | `7a512224e7177ff942f6f04159237970746375d8` |
| P | `workspace-server/src/carder/prepare-service.ts` | `81b493d9f37c93014d1f31d1214f783281d5a5ee` |
| P | `workspace-server/src/carder/write-grants.ts` | `cb356faad9b6af9205a1af499d1fa166b50e7123` |
| P | `workspace-server/src/carder/write-back.ts` | `ded06577eb91bf52186b9d85ae80ad21a64bd885` |
| P | `workspace-server/src/library/asset-service.ts` | `b98c711821b53dcf3cee3f53e7bd5466abc08450` |
| P | `workspace-server/src/library/asset-dto.ts` | `f5604cf10320cd9c3a78bbcb8fb942688c61c647` |
| P | `workspace-server/src/asset-mutation/state.ts` | `549fe4bfd442871316b46f31c8e5e005b16a2619` |
| P | `workspace-server/src/variant-lifecycle/preferences.ts` | `ef43750e3a114e355aeac797458b05729cc4d80e` |
| P | `workspace-server/src/variant-lifecycle/service.ts` | `62a198e706aa13322665212956b6328d0c6d1f73` |
| P | `workspace-server/src/workspace/runtime.ts` | `66ea0f701aae20ce50d4b91a9474c2eb8094b739` |
| P | `workspace-server/src/app.ts` | `3fac7e3c1f78a34fb37aafc1587c06a8771b1a6f` |
