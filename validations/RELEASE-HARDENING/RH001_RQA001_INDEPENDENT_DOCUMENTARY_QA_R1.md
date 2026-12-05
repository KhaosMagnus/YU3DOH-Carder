# RQA-001 → PC-004 | RH-01 | REVISE

**Encargo** PC-004-RH001-RQA001-DQA-001 · **Autor del dictamen** INDEPENDENT_RELEASE_QA / RQA-001 · **Fecha** 2026-12-05 · **Candidato** RHD-001 R1 · **Autoridad** PC-004-RH001-AUTHREQ-001, GRANTED — BOUNDED.

**Recomendación de admisión RH-02: BLOCKED.** El original recibido es íntegro. Se acreditan la arquitectura general del banco y los controles de custodia como diseño. Cuatro correcciones de diseño afectan a la admisión, la reproducibilidad y la interpretación de resultados. El código de Carder contiene una solicitud externa previsible y varios casos de UI admiten resultados incompatibles bajo la misma fila. PC-004 conserva la disposición formal. Host, dependencias instaladas, compilaciones, navegadores, base en ejecución y resultados de las 31 pruebas: **NOT_TESTED**. Las observaciones siguientes son de fuente estática.

## Cadena de custodia

Repositorio KhaosMagnus/YU3DOH-Carder. Referencias observadas mediante lectura de GitHub y comparación de refs exactas. La publicación de activación tiene como único padre el commit G del autor.

| Identidad | SHA exacto |
|---|---|
| Activación C, meta/project-control | d15bbb62546ffaf50636469f89d85dbc58811f24 |
| Gobierno de diseño G, padre de C | 01fac747ee298fae1568abf303d7751e7c26f343 |
| Producto P, feature/workspace-v0.1 | e11579950ef7ed20e4b6eeee88f9c3597c1f074b |
| main M | 54cc3aad246c89a29f2a18be63c539db68cae041 |
| C · routing/ROUTE-PC-004-RH001-RQA001.md | 5cb7a6ed607c143caa3a5790aa62b411f6425a83 |
| C · validations/RELEASE-HARDENING/RH001_RHD001_RECEIPT_AND_QA_ACTIVATION.md | e301c16eff8eac8b39d96d41c6bacffc06754f51 |
| C · control/PC-004_RH001_OWNER_AUTHORIZATION.md | 8e87b154e7e75a0eee2c3c4d85169778da5c01df |
| C · validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md | c2724f6531967124e6fcd9a20d1c5fe4478b7421 |
| C · handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md | f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2 |

Medición independiente sobre los bytes del objeto Git, con LF final: **27.469 bytes**, SHA-256 **45b0ef8adc6b41e80a0c7e0fa7dd701c4d022bf27b0c6cada640461fba31e038**. Se cotejaron las rutas del inventario contra GitHub en G y P. Coincidencias **9/9 G y 44/44 P**. En P hay **40 rutas distintas**: persistence, recovery, initialization y carder-write-back se citan también como miembros de la suite. Los 21 argumentos de archivo del script Service corresponden al inventario. El recuento independiente de filas dio **31 IDs técnicos únicos y 12 controles únicos**. La identidad y los blobs habilitan el análisis semántico.

## Matriz de adjudicación

| Criterio | Dictamen RH-01 | Base de decisión |
|---|---|---|
| D01 Identidad y custodia | PASS | C, padre G, ruta del encargo, original Git, tamaño, hash y recibo coinciden. |
| D02 Autoridad y alcance | PASS | La concesión y la ruta habilitan esta revisión. La secuencia exige disposición PC-004, admisión física separada y nueva decisión para main. |
| D03 Casos y oráculos | REVISE | 31 IDs con severidad y estados. U02/U04/U08/U10/U14 no fijan todos los efectos esperados o el método de observación. H02–H04. |
| D04 Scripts y efectos | PASS | Ocho comandos corresponden a P. Prebuild modifica un archivo rastreado, Service compile emite archivos y G06 necesita historia Git. Viabilidad física de G01/G02 pendiente. |
| D05 Aislamiento y viabilidad | REVISE | La arquitectura de aislamiento es viable en principio. Falta resolver antes de la primera apertura el recurso externo ya identificable en el entrypoint Carder y su tratamiento. H01. |
| D06 Persistencia y migraciones | PASS | Constantes, árbol SQL y prueba de checkpoint respaldan W01–W03/G06. W04 cubre rechazo de inicialización y preservación. |
| D07 Navegadores, accesibilidad y flujos | REVISE | Motores, tamaños, paletas y mediciones están definidos. Faltan oráculos de navegación, cambios de dominio y método reproducible con Drawer abierto. H02–H04. |
| D08 Estados naturales frente a sintéticos | PASS | La función de readiness confirma tres estados alcanzables y excluye (0,1). U11 declara origen y alcance sintéticos. U10 requiere precisar el resultado visual bajo D03/D07. |
| D09 Evidencia y custodia | PASS | Originales privados por intento, copias saneadas, manifiesto por miembro, recibo externo, cronología y acceso efectivo del revisor. La producción física sigue pendiente. |
| D10 STOP y resultados inciertos | PASS | Fallo crítico o efecto desconocido de escritura detiene la secuencia. Se conserva el último ID seguro y se prevé lectura independiente sin replay automático. |
| D11 Independencia | PASS | RHD diseña, RQA evalúa, RHE ejecutaría tras admisión, PC dispone y Owner decide promoción/desviaciones. |
| D12 Baseline y cierre histórico | PASS | v22 cierra F01–F06, retira F07, conserva F08 histórico y F09 implementado. v3 y cierre RUN 026 fijan P. DQA-005 inconcluso fue sucedido por DQA-006 sobre evidencia de DEV-008 recuperada por DEPLOY-006. 1088/0/0 es referencia histórica. |

## Hallazgos y criterio de cierre

**H01 · Alta · D05 · A02/G04/U01/U02/U03/U08/Z01.** En P, index.html:31 incluye un script asíncrono de scripts.simpleanalyticscdn.com. Vite incluye ese HTML como entrada Carder. Abrir Carder, incluso con un fixture de activos locales y el Service sin fuentes externas, expone al navegador a esa solicitud. El candidato prevé revisar intentos denegados, pero deja para ejecución la identificación y adjudicación de un intento ya previsible. La salida efectiva sigue prohibida. No se observó tráfico. **Cierre:** inventariar ese recurso junto al origen que lo inicia, definir dónde se intercepta o deniega sin contacto, qué registran navegador y control de red, y bajo qué evidencia puede continuar el caso después de revisión. Comprobar que el HTML servido conserva la identidad del build y que la interfaz requerida funciona con el recurso bloqueado. Una salida efectiva, una traza sin atribución o una dependencia funcional que exija red impiden aceptación. Mantener separado el 503 deliberado de U04.

**H02 · Alta · D03/D07 · A03/U04/U10/U11.** El idioma preferido cambia la elección de display_name y el orden. staticFilterSql filtra por familia y clasificación, y matchesSearch examina nombres localizados y contraseña. Una carta sin traducción al idioma preferido puede seguir en resultados. En OpenInCarderPanel el aviso requiere variante seleccionada igual a Preferred. El formateador devuelve null para (1,1). La frase «El aviso distingue» puede penalizar su ausencia correcta o aceptar un aviso espurio. **Cierre:** fijar entradas y resultados independientes para una carta sin traducción y dos nombres cuyo orden cambie por idioma, indicando total, IDs, desempate por card_id y página. Fijar Preferred, selección y oráculo por fila:

| STANDARD, OVERFRAME | Fixture y evidencia exigible |
|---|---|
| 0,0 | Variante preferida sin roles listos. Aviso de ambas composiciones indisponibles. |
| 1,0 | BS presente, OF ausente. Aviso de OVERFRAME indisponible y STANDARD disponible. |
| 1,1 | BS y OF presentes. Ausencia de aviso de indisponibilidad aunque la indicación informativa de Preferred puede seguir visible. |
| 0,1 | Entrada aislada al formateador y presentación. Aviso de STANDARD indisponible y OVERFRAME disponible. Conservar origen sintético. |

**H03 · Alta · D03/D07 · U02/U03/U14.** «Cambiar un campo permitido» no fija los efectos permitidos sobre bloques confirmados. El caso RUN017 muestra cambio de texto EN con reconocimiento explícito de paso a Draft; el no-op rota el grant y conserva revisión. Además, Variant Lifecycle y ConfirmationModal tienen operaciones, condiciones y efectos diferentes. En Detail, Review/Confirm de bloque exige DRAFT, ausencia de edición activa y condiciones de mutación. Cancelar revisión no deshace un guardado anterior. **Cierre:** declarar campo, estado inicial del bloque, revisión, reconocimiento requerido, delta permitido en confirmación/procedencia y punto exacto del snapshot. En U14 distinguir subcasos independientes: p.ej., PREFERRED en variante identificada con readiness intacta, y revisión de bloque DRAFT válido ya guardado, cancelación y posterior confirmación en otra copia. Fijar llamadas esperadas, identidad y valores antes/después de cada una, incluyendo el control intacto. Impedir que éxito en un modal cubra el otro.

**H04 · Alta · D03/D07 · U05/U07/U08/U12.** El selector de tema está en la cabecera de Library y los radios de vista en el listado. Detail monta un Drawer de ancho 720 con destroyOnClose. Con edición sucia, cerrar abre una confirmación de descarte. R1 no identifica cómo accionar los controles de fondo en ese estado y medir el mismo borrador, especialmente a 390 px. Una acción DOM forzada podría acreditar conservación interna mientras se presenta como interacción accesible. Es una incertidumbre de método, no un defecto de UI observado. U07 también cruza una paleta indicada con perfiles cuyo primer render es DARK por contrato. **Cierre:** fijar un manifiesto de combinaciones con motor, viewport, tema de entrada/salida y escenario. Para U07 identificar almacenamiento inicial y preferencia del SO por separado. En U05/U08 distinguir interacción ordinaria alcanzable de estimulación instrumental etiquetada; conservar el Drawer y los mismos IDs/revisión/errores durante la ventana, probar que el cambio de tema sí ocurrió y que las trazas recibían eventos antes/después. U12 exige interacción real de teclado. Si la ruta exigida es inalcanzable, registrar el estado correspondiente, sin contar inyección como acceso del usuario.

## Revisión de las 31 propuestas

Los estados de esta sección califican el procedimiento propuesto. Todas las ejecuciones permanecen NOT_TESTED.

| IDs | Comprobación independiente |
|---|---|
| A01 | Referencias, fuente protegida y locks pertinentes. El objeto histórico e07140d5a9555a17b7b2306a45625c14adfafc8e existe. La comparación de árboles hasta P carece de cambios en las rutas vetadas por F04-U15. El banco requiere conservar ese objeto y su árbol. |
| A02 | Denegación IPv4/IPv6 y DNS, loopback, ausencia de sockets/secretos y control B inaccesible al mutador. Completar H01 y acreditar permisos efectivos antes de producto. |
| A03 | Sellar fixture por combinación. Distinguir la carta de control en A del workspace B inaccesible, la raíz vacía de W01 de A poblado, y la biblioteca vacía de U04 de una consulta sin coincidencias. |
| G01/G02 | Instalaciones con locks congelados. SheetJS está fijado por URL; el lock Service declara better-sqlite3 12.11.1 y prebuild-install 7.1.3. Los locks no incluyen por sí solos un binario nativo compatible. Requiere caché completa para plataforma, precompilado recuperable localmente o compilador, Python, node-gyp y headers locales compatibles. Registrar origen, ruta y hash de la opción elegida, ABI, SO/arquitectura y carga funcional del binding en RH-02. La opción frozen no fuerza modo offline: la denegación de red es externa al comando. |
| G03/G04 | tsc --noEmit en raíz. Prebuild regenera public/asset-manifest.json con generatedAt. Vite produce Carder y Library, sourcemaps y dist en copia. Cotejar assets estables y registrar hash de esa ejecución, sin exigir igualdad histórica del timestamp. loadEnv lee entorno de producción y Sentry depende de modo/token. |
| G05/G06 | test:sc aborta ante aserción fallida y emite un resumen al completar. Para atribuir comprobaciones usar script congelado + log + exit. G06 encadena cliente, bridge, Grid/List y tema. U17/U18 remiten a etapas previas. F04-U15 inspecciona diff contra working tree; conservar atribución de la regeneración previa de G04. F04-U16 inspecciona constantes y nombres SQL. |
| G07/G08 | tsc Service con rootDir punto y outDir dist incluye src y test, además del entry dist/src/main.js. G08 declara 21 archivos. Conservar TAP íntegro con resultado de cada subtest y totales, política para omitidos y cancelados y comparación histórica. El log agregado no sustituye las mediciones particulares W. |
| W01/W02 | Reabrir misma identidad y formato 1, observar PRAGMA user_version=8 e integrity_check=ok en copia consistente. La tabla _workspace_migrations conserva versión y nombre; los hashes del SQL se obtienen aparte en P. Verificadas 001–008 contiguas, sin 009. AC37/39/40 en recovery comprueba checkpoint con schema 0 antes de migrar, aplicación 1..8 y segundo intento sin checkpoint. |
| W03/W04 | AC22/23/28/30..32/47 da base al restore y recarga; AC34..36 cubre rollback indeterminado. Conservar estado S después del reinicio y separar ese fallo inducido del camino exitoso. Initialization cubre archivo ajeno y rechazo con bytes preservados. |
| U01/U02/U03 | Fijar idioma confirmado, variante lista y apertura de pestaña efectiva. Vincular lectura durable, conflicto Library-first y grant rotado al mismo caso y revisión. Véanse H01/H03. |
| U04/U05/U06 | Corregir idioma y casos vacío/sin coincidencias. CSS respalda LIST=1 y GRID=3/2/1 en los tamaños prescritos; registrar ancho real. Separar confirmación/cancelación Batch, IDs ocultos y revisiones originales. Véanse H02/H04. |
| U07/U08 | Inicialización lee/aplica tema antes de ReactDOM.render. Confirmar ausencia de escrituras de arranque y aislar fallos de lectura/escritura a la clave y escenario pertinentes. Snapshot de dominio, DOM, traza de almacenamiento y red por documento acreditan propiedades distintas. Véase H04. |
| U09 | Selector implementa ocho botones aria-pressed y centro decorativo aria-hidden. Contrastar foco, round-trip y traducción TOP_LEFT/TOP/RIGHT/BOTTOM → 1/2/6/8. |
| U10/U11 | La fórmula de readiness de activos prueba la frontera natural. El oráculo específico incluye el caso sin aviso y la selección Preferred. Véase H02. |
| U12/U13 | Probar foco, retorno y teclado por control en ambos motores. Medir fondos compuestos, estados y portales con contraste 4,5:1 / 3:1 según R1. Captura aislada insuficiente. |
| U14/U15 | Separar las transacciones de variante y bloque según H03. U15 interrumpe disponibilidad local y verifica recuperación de lectura; conservar correlación por PID, tiempo y revisión. |
| Z01 | Cierre de escritores y comparación independiente de origen, locks, canario B y estado lógico de A. Incluir derivados y evidencia privada; el hash de una DB abierta no basta para atribuir mutación. |

## Disposición solicitada a PC-004

Recibir y verificar este original. Se recomienda disponer R1 como **REVISE** y remitir H01–H04 a RHD-001 para R2 focalizada. Conservar el original R1, congelar el candidato corregido y devolverlo a QA independiente. Tras un eventual PASS de diseño seguirá siendo necesaria la admisión física por PC-004 con RHE-001 distinto, locks y dependencias efectivamente disponibles, política y observabilidad de red, perfiles de ambos motores y custodia verificable. La revisión se limitó a lecturas de GitHub y objetos Git, comparaciones, inventarios y hashing. La disposición del Owner sobre main queda reservada.

## Registro de fuentes reproducibles

Los alias C/G/P de la tabla inicial identifican el commit de cada ruta. Para reproducir la consulta construir el permalink GitHub bajo /KhaosMagnus/YU3DOH-Carder/blob/<commit>/<ruta>. La tabla siguiente identifica los blobs por comparación independiente; el inventario P conserva las filas repetidas del original.

| Commit | Ruta | Blob |
|---|---|---|
| G | routing/ROUTE-PC-004-RH001-RHD001.md | `fca5e11cdd1f6fdb2874a0a46ecc532a6763fd40` |
| G | control/PC-004_RH001_OWNER_AUTHORIZATION.md | `8e87b154e7e75a0eee2c3c4d85169778da5c01df` |
| G | scopes/PC-004_RH001_RELEASE_HARDENING_SCOPE.md | `78c178737cd3648c7dc49021c512ff5b338575d7` |
| G | validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md | `c2724f6531967124e6fcd9a20d1c5fe4478b7421` |
| G | control/OWNER_DIRECTION_POST_P6_SEQUENCE.md | `2880cac35091b4b48fe8e087c39bf047035ff47b` |
| G | runs/RUN-026_CLOSURE_DISPOSITION.md | `dfec57cd178e39848951fa8918c9cad6ca50c3ba` |
| G | validations/RUN-026/DQA-006_EXTERNAL_QA_REPORT.md | `720b92a4f2d3685fe3f71c4f7d4014d7d64b5d43` |
| G | requests/CR-0001-v22.md | `3412d503fd6c859c1e60b5e76e712818e6c8d465` |
| G | requests/CR-0002-v3.md | `fb9fe65e4045103bf9fae699261d3ed7b875cf06` |
| P | package.json | `011d849ab83b9805373a62171d9be4ab34e58971` |
| P | workspace-server/package.json | `24f58054e45aa21dc6e489c2e5935ee3591696ff` |
| P | vite.config.ts | `cef43bee7f2eefe6d9c9dda47ce1f9397c501027` |
| P | scripts/build-asset-manifest.ts | `4799267d6e91ed374f73121081eb6cadb15940f9` |
| P | scripts/test-simplified-chinese.ts | `a6604fba73257b202d7935a38cdee4fde9ffa0ce` |
| P | scripts/test-library-client.ts | `bb629313643e8e9b8639e42998e4b9cde0c87e85` |
| P | scripts/test-workspace-bridge.ts | `6a5321369501de813b59b653d243d082487441b0` |
| P | scripts/test-library-grid-list.ts | `acb0047f8a26240a6521d43424c70e23c14f4958` |
| P | scripts/test-library-theme.ts | `6c1e1c83d4486bf11340f203d25bf0612a59bdc5` |
| P | workspace-server/tsconfig.json | `0660a1b7589e03e14a3d07a544ebe5aab2727374` |
| P | workspace-server/src/main.ts | `88247e4f46511ca64dae162cab5cf914366f4a98` |
| P | workspace-server/test/recovery.test.ts | `2baf4f50faf11a52e62eab6582407efa3a6e3016` |
| P | workspace-server/test/carder-write-back.test.ts | `08cef5234f420ae854b101f1246db58f956fc986` |
| P | workspace-server/test/persistence.test.ts | `7fde2df37e405a37a43fe3e99d7d6f7ed13e02db` |
| P | src/library/theme.ts | `4c7e82ee98cf5b8aa14ecd90cf04ce695e8efae2` |
| P | workspace-server/src/config.ts | `1d420c2cad51d23a099cbea18b58624b65e3cb88` |
| P | workspace-server/src/persistence/constants.ts | `db7f2f7a7622c9a84643ef4fcd47a4e181fe69f0` |
| P | src/library/index.tsx | `fa78c3cdff0af99c4c6c89f3e718709b14bbb40c` |
| P | tsconfig.json | `db18b200dfb5c5e9c913a0712f9d54c45e0711a2` |
| P | yarn.lock | `a5003d51b712a08b0997f252e6a1db264be54cc3` |
| P | workspace-server/yarn.lock | `d5bb84eb4f32267e3854838385fdcbb83591f9e0` |
| P | workspace-server/src/workspace/types.ts | `e4b72e0729726f2765e0899a52ec6be90afafb86` |
| P | workspace-server/test/initialization.test.ts | `8d0e7bb920a4bef395c53802ec78e259bf69c107` |
| P | workspace-server/test/workspace-service.test.ts | `1de5744dc80614ce9575d5103301aa8efc50255a` |
| P | workspace-server/test/persistence.test.ts | `7fde2df37e405a37a43fe3e99d7d6f7ed13e02db` |
| P | workspace-server/test/canonical-domain.test.ts | `3c0e3d5981f288de6796ab60985fa5592768c960` |
| P | workspace-server/test/asset-indexer.test.ts | `85f2f5f6dc83ab9af278403022d7a546cc816929` |
| P | workspace-server/test/managed-assets.test.ts | `ef9d204b1ce309681c7ed230dc4ccbe543e1f167` |
| P | workspace-server/test/library.test.ts | `c393e1eeae825e8c8065dfd41f8aeaa3d874016a` |
| P | workspace-server/test/library-editor.test.ts | `9d1c1b7bd720b97712d9ec898ddd752b0eeb3c01` |
| P | workspace-server/test/library-assets.test.ts | `971d5b8d9af37eae9e164eafecb0d2d6521e22bf` |
| P | workspace-server/test/carder-prepare.test.ts | `4193836297f3713672fe099b554a436731aff708` |
| P | workspace-server/test/recovery.test.ts | `2baf4f50faf11a52e62eab6582407efa3a6e3016` |
| P | workspace-server/test/asset-mutation.test.ts | `fcf7a67b686da0624d131340f593b66f0d3d043f` |
| P | workspace-server/test/variant-lifecycle.test.ts | `29fa44b7ee14f2f409277c9d631bf88fd60c4321` |
| P | workspace-server/test/confirmation-review.test.ts | `fe65008f3c1a3eccc12d2c3f0fb3fe4cbf341288` |
| P | workspace-server/test/initialization.test.ts | `8d0e7bb920a4bef395c53802ec78e259bf69c107` |
| P | workspace-server/test/carder-write-back.test.ts | `08cef5234f420ae854b101f1246db58f956fc986` |
| P | workspace-server/test/library-batch-classification.test.ts | `bf190555345ec257c6a7fcfe7a320918b2ff19ee` |
| P | workspace-server/test/external-sources.test.ts | `faa593fdf44e6f9037b2c1fd026662f5ac54542b` |
| P | workspace-server/test/external-acceptance.test.ts | `6daabb87f217211898173f71f3fec7951c44437e` |
| P | workspace-server/test/structure-v2.test.ts | `7b27fc5e7cd088acc354832d0b095447bd47b643` |
| P | workspace-server/test/structure-acceptance.test.ts | `9a6e9dd392c9e8e5ed152d62eec322920e87f844` |
| P | workspace-server/test/rc-canonical-null-zero.test.ts | `2c9aaa50b7af8df69d9900d760e772a856df65e3` |
| P (contraste) | index.html | `1edf6e61981dd9725d65c0f08116458d25b88cd6` |
| P (contraste) | library/index.html | `f46421ce20f64201051bebb2a46711dadb616781` |
| P (contraste) | src/library/app.tsx | `fb9eb838c865d7ba2566454190203f85124ba634` |
| P (contraste) | src/library/detail-panel.tsx | `dde7451e2ec25bb3fedf2bac3029712f2afa62eb` |
| P (contraste) | src/library/library.scss | `da07044f09edd674f5bd5c0f7ea7d1935a245a52` |
| P (contraste) | src/library/open-in-carder.tsx | `6123580c72e5d273e12be0a34cf590cc8c7d7efa` |
| P (contraste) | src/library/preferred-variant-warning.ts | `70e5eb549fe2f217dbd1921a3f0eac5f2424dfbf` |
| P (contraste) | src/library/link-marker-selector.tsx | `a3a0db15bccfef28c898d8f2ad2e9d2697e090f6` |
| P (contraste) | src/library/confirmation-modal.tsx | `786ed208a6cc0a7f7d379fb9a3c7c39b949c3d81` |
| P (contraste) | src/library/variant-lifecycle-modal.tsx | `48de2de7f8a1500badd5df12296626b29c2fb77d` |
| P (contraste) | src/library/variant-lifecycle-state.ts | `850dbcdebde543fa6c8e3d1b04a8377f044ef7cb` |
| P (contraste) | src/service/workspace-bridge/mapping-matrix.ts | `395ba2c5d2ffa402ee304afdaa041ba9a16ff9b4` |
| P (contraste) | workspace-server/src/assets/repository.ts | `dccc8e817239edb142121a9bcdbbaf2f05179e9d` |
| P (contraste) | workspace-server/src/library/repository.ts | `2a4f0e441381f3ecace95b891819b295eb4daf01` |
| P (contraste) | workspace-server/src/persistence/migrations.ts | `66c17a72903555f033a2582724a3d737b8245f3a` |
| P (contraste) | workspace-server/migrations/001_repository_foundation.sql | `146b395716c51b0a8a8861876e4df2d47a05fd4d` |
| P (contraste) | workspace-server/migrations/002_canonical_domain.sql | `253fe76054ce3f40d50d09ecd3e90bb1b322deea` |
| P (contraste) | workspace-server/migrations/003_art_variants_asset_index.sql | `7f1aa54649a4b4b73871a50177de492047fe4f83` |
| P (contraste) | workspace-server/migrations/004_managed_asset_ingest.sql | `2f2f58239d597d34d5608fcf022b9d2f4007da91` |
| P (contraste) | workspace-server/migrations/005_asset_resolution_overrides.sql | `e5a07f5c79822c546b026ed6912d6ff28b453e7a` |
| P (contraste) | workspace-server/migrations/006_variant_lifecycle.sql | `ecaa50f4447e3be58359313fa4dbb079d367c35b` |
| P (contraste) | workspace-server/migrations/007_external_source_ingestion.sql | `5007234d57314222ceb5f0e164eb0f36001651c9` |
| P (contraste) | workspace-server/migrations/008_standard_structural_registry_baseline.sql | `4b21e73fe56f1eaf5d333389a586bd93e25a15bc` |
