# RQA-001 → PC-004 | QA documental independiente de RH-01 R2

**Resultado global: REVISE. Admisión recomendada de RH-02: BLOCKED.**

Encargo `PC-004-RH001-RQA001-DQA-R2`. Revisor INDEPENDENT_RELEASE_QA / RQA-001. Autor del candidato RELEASE_DESIGN / RHD-001. Autoridad `PC-004-RH001-AUTHREQ-001 — GRANTED — BOUNDED`. Fecha 2026-12-10.

R2 cierra documentalmente H01, H02 y H04. H03 queda **PARTIAL**. El contrato corrige las transacciones y lecturas principales, pero el oráculo de U14-V-confirm exige simultáneamente un token nuevo y objetos de roles idénticos. El Service incluye ese token dentro de cada rol. Además, dos respuestas de preparación distintas pueden satisfacer la definición de g0 en U02/U03. Ambas discrepancias se resuelven en el contrato y en su especificación de evidencia. Las 31 filas técnicas y la aptitud física del banco siguen **NOT_TESTED**.

## Procedencia e integridad

Repositorio `KhaosMagnus/YU3DOH-Carder`. Se recuperó la ruta de activación desde GitHub y se inspeccionaron los objetos Git de gobierno y producto por identidad. La publicación de QA tiene un único padre F. La diferencia entre F y la publicación es la prevista por el recibo.

| Fuente | Identidad |
|---|---|
| Activación R2 · meta/project-control | 88ef68c1bdf37f3ba1362187da14bc0767d48b0e |
| F · orden correctiva | ebabfd6bd50823c5a28fc9f7b10dcdf78f6ecf94 |
| C · congelación R1 y primera QA | d15bbb62546ffaf50636469f89d85dbc58811f24 |
| G · diseño R1 | 01fac747ee298fae1568abf303d7751e7c26f343 |
| P · feature/workspace-v0.1 | e11579950ef7ed20e4b6eeee88f9c3597c1f074b |
| M · main observada | 54cc3aad246c89a29f2a18be63c539db68cae041 |
| Candidato en la activación | handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md |
| Blob, bytes y SHA-256 del candidato | `0f59cc17cda72382b408d2a93f20ee2a57546fd1` · 71.620 · `cefc9e9e30d5acdc0b62a05f1e9dc9ebceec10b96985e7451fbeaeea400ae71f` |

Recalculé sobre los bytes de Git los **104/104 blobs** de §9 (10 F, 9 G, 85 P) y los **50/50 pares de longitud y SHA-256** declarados. Comparé la matriz principal con la del R1 congelado por secuencia de pares (ID, severidad). Coinciden los 31 pares, con 31 IDs distintos. El recuento excluye los sufijos de escenario. §8 conserva D01–D12. El R1 de diseño concuerda con el registro de 27.469 bytes y SHA-256 `45b0ef8adc6b41e80a0c7e0fa7dd701c4d022bf27b0c6cada640461fba31e038`. La QA R1 concuerda con el de 22.906 bytes y SHA-256 `1db3ee2ede5d16c4fb9ae9cde7e26a9d265d31b1cf17f721e4ea8cd85cd20c32`. La disposición de PC-004 aceptó REVISE y ordenó nueva revisión sobre bytes separados.

## Nueva adjudicación D01–D12

| Control | Resultado | Evidencia y razón |
|---|---|---|
| D01 Identidades y custodia | PASS | Orden y recibo en el mismo commit de activación, padre esperado, blobs y digests concordantes. |
| D02 Alcance y autoridad | PASS | Grant, orden y §§1/3 limitan datos, red y escrituras del futuro banco. La decisión de promoción corresponde al Owner. |
| D03 Pasos y oráculos | REVISE | Los 31 casos conservan identidad y severidad. U14-V-confirm requiere corregir la igualdad de roles y U02/U03 fijar el origen del grant. R2-Q01/Q02. |
| D04 Comandos y efectos | PASS | Los ocho comandos de §7 corresponden a los manifiestos de P. El prebuild modifica el asset manifest, compile de raíz usa noEmit, compile Service emite dist y F04-U15 consulta Git histórico. Los requisitos offline incluyen SheetJS y binding nativo. |
| D05 Aislamiento | PASS documental | §3 exige aislamiento antes de producto, atribución previa al despacho y prueba independiente de frontera. Fija reglas para detenerse y para aceptar solo la denegación prevista. |
| D06 Persistencia | PASS | Constantes de P, ocho archivos SQL y W01–W04 distinguen formato 1, schema 8, historial, checkpoint, restauración, idempotencia y rechazo de raíz ocupada. |
| D07 Navegadores y flujos | REVISE | §6 sustenta ambos motores, tres tamaños, accesibilidad y distinción entre sondas y navegación. Las lecturas funcionales de los flujos Carder/Variant conservan la brecha H03. |
| D08 Natural y sintético | PASS | La fórmula del Service y el panel respaldan U10. La entrada controlada (0,1) se adjudica exclusivamente al montaje de U11. |
| D09 Custodia de evidencia | PASS | Por intento se exigen orígenes, originales privados, UTC, motor, digest del build, trazas, manifiesto, digest externo y comprobación de acceso antes de desechar el banco. R2-Q02 afecta la identidad funcional de un dato dentro del recibo. |
| D10 STOP/UNKNOWN | PASS | Pérdida de atribución, escape efectivo, escritura indeterminada y FAIL crítico tienen parada y lectura posterior. El replay predeterminado del no-op parte de un 200 conocido en otra copia. |
| D11 Independencia | PASS | RHD diseña, RQA adjudica, RHE ejecutaría tras admisión, PC-004 dispone. RH-03 exige evidencia congelada y separación del ejecutor. |
| D12 Baseline e histórico | PASS | v22 y v3 distinguen el cierre RUN 025 de CR-0001 y el cierre RUN 026 en P. Se preservan DQA-005 INCONCLUSIVE, recuperación DEPLOY-006 y DQA-006 PASS sobre evidencia DEV-008. Los 1.088 PASS históricos no acreditan G08 actual. |

## Cierre de los cuatro HIGH de R1

| ID | Cierre documental | Prueba del cierre o condición pendiente |
|---|---|---|
| H01 | **CLOSED** | La fuente estática index.html:31 anticipa la carga del script de analítica. A02 exige VM sin NIC externa activa, rutas, política IPv4/IPv6, DNS y control positivo de loopback. Antes de Carder, perfil fresco, aborto de contexto que cubra popups, control local y observación de frontera. Un rechazo previo a filtro requiere evidencia de ruta y de interfaz. G04 preserva HTML/build y U01 exige UI utilizable. Se distinguen aborto sin respuesta, 503 local con respuesta y salida efectiva crítica. La cobertura del driver y la continuidad hasta Z01 deberán medirse en ambos motores. |
| H02 | **CLOSED** | Los 53 IDs, las dos preferencias, el fallback, el desempate, los estados vacíos y las cuatro ramas del aviso ya tienen oráculos independientes. Ver reconstrucción abajo. |
| H03 | **PARTIAL** | U02/U03 fijan campo, revisión, transición a DRAFT, conflicto y no-op. U14 separa cancelación y confirmación de dos operaciones diferentes. El recibo de la preferencia y el de las concesiones de Carder requieren R2-Q01 y R2-Q02. |
| H04 | **CLOSED** | La cabecera/listado contiene los radios y Detail usa Drawer de 720 px con destroyOnClose. §6 prueba hit-test y teclado con Drawer abierto para Chromium y Firefox a 1440×1000, 900×1000 y 390×844, DPR 1. La sonda instrumental exige transición auténtica del control y conserva etiqueta propia. U12 exige foco y teclado genuinos. Cierre/cancelación conserva Level 13 y error. Tras descarte explícito y reapertura se espera Level 4 persistido. La ruta ordinaria bloqueada queda registrada incluso si la sonda pasa. |

### Reconstrucción independiente de H02

P busca en contraseña y nombres localizados. Aplica familia y asociaciones, selecciona nombre por idioma preferido con fallback y ordena por nombre normalizado y por card_id antes de aplicar offset/limit. El control de preferencia reinicia offset. Recalculé la secuencia a partir de las 5 cartas MONSTER y las 48 SPELL, sin ejecutar el producto.

| Condición | Resultado esperado reproducido |
|---|---|
| EN, total 53 | Página 1 Q01, Q03, F01…F48. Página 2 Q04, Q05, Q02. |
| ES, total 53 | Página 1 Q02, Q03, F01…F48. Página 2 Q04, Q05, Q01. Q03 conserva EN. |
| ES y búsqueda | Zeta → Q02, Q01. Middle → Q03. MONSTER + arquetipo → Q03, Q04, Q01. |
| Cero elementos | Con criterio activo se presenta «No matching cards.»; en raíz READY sin cartas ni criterios, «Library is empty.». Error 503 del proxy tiene recibo, mensaje y Retry propios. |
| Preferred seleccionada, EN confirmado y editor limpio | Sin roles: ambos indisponibles. BS: STANDARD disponible. BS+OF: ambos disponibles, aviso de indisponibilidad ausente. El mensaje informativo de selección es independiente. |
| STANDARD=0, OVERFRAME=1 | OVERFRAME real exige OF con BG o BS, condiciones que también habilitan STANDARD. U11 usa entrada sintética, comprueba texto y estado de botones y excluye crédito E2E. |

### Hallazgos residuales y corrección verificable

**R2-Q01 · HIGH · H03 · U14-V-confirm · D03/D07.** En §5, línea 141, el recibo positivo exige variantes y roles idénticos, además de un nuevo token. En P, setPreferred actualiza card_variant_preferences. AssetStateTokens.current incorpora esa tabla en el HMAC del runtime. LibraryAssetService.enrichVariant añade el token actual a cada rol y toRoleSlotDto lo serializa en BS, BG y OF. El GET y la respuesta positiva contienen por ello cambios legítimos dentro de variants, incluso en slots vacíos. La identidad literal del JSON daría un falso FAIL en una prueba crítica. Excluir todos los roles del cotejo admitiría una regresión real.

**Cierre exacto.** En un mismo runtime quieto, exigir t1 distinto de t0 al confirmar, con t1 tanto en la raíz como en cada `variants[*].roles.{BS,BG,OF}.expected_state_token`. Comparar el resto de cada variante/slot por ID y rol, incluidos candidatos, activo, incidencias, slot_state y readiness. Verificar preferencia 321→322, revisión canónica 2 y los archivos, relaciones y controles previstos. En la cancelación debe persistir t0. Aplicar la misma distinción a lecturas de otras cartas en el mismo workspace cuando incluyan el token global. Al reiniciar un runtime la clave HMAC es nueva; los snapshots durables comparan datos de dominio. La prueba existente de lifecycle separa explícitamente la invalidación del token de la igualdad de bindings, archivos y carta.

**R2-Q02 · MEDIA · H03 · U02/U03 · D03/D07.** §5, líneas 117, 125 y 134 identifican g0 por carta, idioma, revisión y runtime. En el flujo normal, Library realiza primero prepare-working-card y después abre la pestaña con la intención. El arranque de Carder vuelve a preparar por esa intención y adopta el grant de su propia respuesta. Cada preparación exitosa emite un grant independiente, aunque coincidan los cuatro atributos. Si se toma el primero por orden temporal, el replay del supuesto g0 en el no-op puede usar una concesión aún válida. El 403 exigido quedaría atribuido al token incorrecto. Es una ambigüedad de medición, con emisión y consumo observables por separado.

**Cierre exacto.** Correlacionar por documento/iniciador y solicitud las dos preparaciones. Vincular g0 a la huella de la respuesta adoptada por Carder y cotejarla con el grant del POST original que recibió 200. Vincular g1 a esa respuesta. Para el único replay instrumental de U03, usar la misma huella g0 y el payload no-op original, en el mismo runtime, dentro de la vigencia y sin reinicio o evicción. La evidencia saneada puede usar alias y huellas. La preparación de Library queda registrada por separado. Para el conflicto, conservar el 409 y el snapshot ganador antes y después. Esta corrección documental no requiere un nuevo intento técnico.

Los demás deltas de H03 concuerdan con P. Un cambio exclusivo de nombre EN confirmado requiere reconocer TEXT:EN, incrementa revisión 2→3, anula la referencia activa de confirmación, preserva el historial y añade el evento CARDER_WRITE_BACK. Un 409 por revisión canónica anterior ocurre antes de mutar o rotar. El no-op exitoso conserva revisión y reemplaza el grant. En U14-B el POST de revisión lee el bloque DRAFT guardado en revisión 3. Cancelar conserva ese guardado. El PATCH posterior en otra copia confirma TEXT:EN, añade procedencia MANUAL y produce revisión 4. En U14-V la revisión de PREFERRED es local en el controlador y confirmar usa el token del GET de esa copia.

## Cobertura completa y límites de ejecución

| IDs principales | Contraste con R1 y P |
|---|---|
| A01, A02, A03 | Se mantienen historia Git, protección del origen y fixtures independientes. El objeto histórico de F04-U15 existe. Los IDs fijos de variantes pertenecen a la semilla sellada. Los caminos normales de alta/escaneo usan randomUUID, por lo que el banco debe acreditar los IDs antes del caso. |
| G01, G02 | Yarn clásico y dos locks congelados. La futura admisión requiere caché completa por plataforma, tarball SheetJS, precompilado nativo o cadena local con headers correctos, y observabilidad de egress desde antes de instalar. |
| G03, G04 | Raíz compila con noEmit. Build regenera public/asset-manifest.json y emite ambas entradas y sourcemaps en copia. El build servido tiene identidad propia. |
| G05, G06 | Prueba de idioma y cuatro etapas enlazadas cliente/bridge/Grid-List/tema. F04-U15 compara contra e07140d5a9555a17b7b2306a45625c14adfafc8e. F04-U16 lee constantes y nombres de migración. |
| G07, G08 | tsc Service emite dist/src/main.js. La lista del manifiesto contiene 21 programas de prueba. El TAP, su cobertura y sus omitidos deberán verificarse en el banco. |
| W01, W02, W03, W04 | Apertura/reapertura, PRAGMA y manifiesto, historial 001–008 sin 009, checkpoint antes de migrar, repetición idempotente, restore con recarga y rechazo de raíz ocupada. Mantener copia consistente y canario B separado. |
| U01, U02, U03 | Apertura real y Carder independiente bajo H01. Guardado, cancelación, carrera Library-first y no-op tienen lecturas propias. Corregir R2-Q02. |
| U04, U05, U06 | A03 permite verificar números, IDs, fallback, orden y página. Grid/List 3/2/1 y LIST de una columna corresponden al CSS. Batch conserva selección y expected_revision, incluidas cartas ocultas. |
| U07, U08, U09 | Fallback y denegaciones de almacenamiento tienen perfiles independientes de la preferencia del SO. U08 exige acreditar la captura de red antes y después de la ventana. U09 contrasta las ocho posiciones de marcador, centro inactivo y lectura posterior. |
| U10, U11, U12, U13 | Tres estados naturales, un montaje sintético etiquetado, accesibilidad con teclado real y mediciones sobre colores compuestos en ambas paletas. |
| U14, U15, Z01 | U14 conserva cuatro subcasos y recibos separados. Corregir R2-Q01. U15 distingue interrupción de Service de 503 y corrupción. Z01 exige custodia, comparación lógica y física, refs, locks y cierre de la frontera de red. |

**Disposición recomendada.** PC-004 puede recibir este original, mantener RH-01 en REVISE y remitir exclusivamente R2-Q01 y R2-Q02 a RHD-001. Tras congelar la corrección corresponde revalidar los dos recibos y su efecto en D03/D07. RH-02 continúa BLOCKED hasta PASS documental independiente, disposición favorable de PC-004, designación de RHE-001 y acreditación del host, aislamiento, cachés, binding SQLite, ambos motores y custodia de evidencias. RH-03 permanece pendiente de evidencia técnica congelada. Se efectuaron únicamente lecturas de fuente, recuentos, comparaciones y hashing documentales.

## Fuentes exactas de adjudicación

Las rutas siguientes se resuelven en KhaosMagnus/YU3DOH-Carder bajo el commit indicado en la tabla inicial. Se enumeran los objetos decisivos para reproducir el dictamen. El inventario completo de 104 comprobaciones se identifica de forma inmutable en §9 del blob R2.

| Commit | Ruta | Blob Git |
|---|---|---|
| Activación R2 | routing/ROUTE-PC-004-RH001-RQA001-R2.md | `d6013cdfc154fa002ab4d1e305e89a668421611a` |
| Activación R2 | validations/RELEASE-HARDENING/RH001_RHD001_R2_RECEIPT_AND_QA_ACTIVATION.md | `4994a8fe6087a2538e31c897a9cf4d0930661bbe` |
| Activación R2 | handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R2.md | `0f59cc17cda72382b408d2a93f20ee2a57546fd1` |
| F | handoffs/PC-004_RH001_RHD001_RELEASE_HARDENING_CONTRACT_R1.md | `f4b1fe09b6d74ce73830cd6d784f2b0f2a68ffd2` |
| F | validations/RELEASE-HARDENING/RH001_RQA001_INDEPENDENT_DOCUMENTARY_QA_R1.md | `dcbd96ef2925a805818b6f41dabde14077cbc157` |
| F | runs/PC-004_RH001_RQA001_R1_REVISE_DISPOSITION.md | `fdf00b4cbf2c9a34077ed8b19837848584ecfda9` |
| F | control/PC-004_RH001_RHD001_R2_FOCUSED_REMEDIATION_ORDER.md | `a7fb26878fab75ad07f2ee0c5b10cb84a8539b8e` |
| F | control/PC-004_RH001_OWNER_AUTHORIZATION.md | `8e87b154e7e75a0eee2c3c4d85169778da5c01df` |
| F | validations/RELEASE-HARDENING/RH001_RH01_ADMISSION_AND_QA_GATE.md | `c2724f6531967124e6fcd9a20d1c5fe4478b7421` |
| G | requests/CR-0001-v22.md | `3412d503fd6c859c1e60b5e76e712818e6c8d465` |
| G | requests/CR-0002-v3.md | `fb9fe65e4045103bf9fae699261d3ed7b875cf06` |
| G | runs/RUN-026_CLOSURE_DISPOSITION.md | `dfec57cd178e39848951fa8918c9cad6ca50c3ba` |
| G | validations/RUN-026/DQA-006_EXTERNAL_QA_REPORT.md | `720b92a4f2d3685fe3f71c4f7d4014d7d64b5d43` |
| P | index.html | `1edf6e61981dd9725d65c0f08116458d25b88cd6` |
| P | vite.config.ts | `cef43bee7f2eefe6d9c9dda47ce1f9397c501027` |
| P | package.json | `011d849ab83b9805373a62171d9be4ab34e58971` |
| P | workspace-server/package.json | `24f58054e45aa21dc6e489c2e5935ee3591696ff` |
| P | src/library/app.tsx | `fb9eb838c865d7ba2566454190203f85124ba634` |
| P | src/library/detail-panel.tsx | `dde7451e2ec25bb3fedf2bac3029712f2afa62eb` |
| P | src/library/editor-form.tsx | `aafcb8bc75a6565dccf40219c8427ad1c87ce64d` |
| P | src/library/editor-state.ts | `d4cb238acfde4e69f6e3d7bd636b8518c5668e69` |
| P | src/library/theme.ts | `4c7e82ee98cf5b8aa14ecd90cf04ce695e8efae2` |
| P | src/library/library.scss | `da07044f09edd674f5bd5c0f7ea7d1935a245a52` |
| P | src/library/open-in-carder.tsx | `6123580c72e5d273e12be0a34cf590cc8c7d7efa` |
| P | src/library/preferred-variant-warning.ts | `70e5eb549fe2f217dbd1921a3f0eac5f2424dfbf` |
| P | src/library/confirmation-state.ts | `463414b2d3e76baf366141adef099ab3548d1e96` |
| P | src/library/variant-lifecycle-state.ts | `850dbcdebde543fa6c8e3d1b04a8377f044ef7cb` |
| P | src/app.tsx | `35405f325fcaa92b44291772e0e3effabbb717ae` |
| P | src/service/workspace-bridge/startup.ts | `56074939f57f59046fc4599e28235a671bb99f0b` |
| P | src/service/workspace-bridge/fetch-prepare.ts | `ceeccf043e8eeeefddf1f32d055d1bea33c13abf` |
| P | src/service/workspace-bridge/prepare-working-card.ts | `8c87304f6282350aa8366000049497aa331c553e` |
| P | src/service/workspace-bridge/write-back.ts | `7a512224e7177ff942f6f04159237970746375d8` |
| P | workspace-server/src/carder/prepare-service.ts | `81b493d9f37c93014d1f31d1214f783281d5a5ee` |
| P | workspace-server/src/carder/write-grants.ts | `cb356faad9b6af9205a1af499d1fa166b50e7123` |
| P | workspace-server/src/carder/write-back.ts | `ded06577eb91bf52186b9d85ae80ad21a64bd885` |
| P | workspace-server/src/library/repository.ts | `2a4f0e441381f3ecace95b891819b295eb4daf01` |
| P | workspace-server/src/assets/repository.ts | `dccc8e817239edb142121a9bcdbbaf2f05179e9d` |
| P | workspace-server/src/library/asset-service.ts | `b98c711821b53dcf3cee3f53e7bd5466abc08450` |
| P | workspace-server/src/library/asset-dto.ts | `f5604cf10320cd9c3a78bbcb8fb942688c61c647` |
| P | workspace-server/src/workspace/runtime.ts | `66ea0f701aae20ce50d4b91a9474c2eb8094b739` |
| P | workspace-server/src/asset-mutation/state.ts | `549fe4bfd442871316b46f31c8e5e005b16a2619` |
| P | workspace-server/src/variant-lifecycle/preferences.ts | `ef43750e3a114e355aeac797458b05729cc4d80e` |
| P | workspace-server/src/variant-lifecycle/service.ts | `62a198e706aa13322665212956b6328d0c6d1f73` |
| P | workspace-server/src/app.ts | `3fac7e3c1f78a34fb37aafc1587c06a8771b1a6f` |
| P | workspace-server/test/variant-lifecycle.test.ts | `29fa44b7ee14f2f409277c9d631bf88fd60c4321` |
| P | workspace-server/test/carder-write-back.test.ts | `08cef5234f420ae854b101f1246db58f956fc986` |
| P | workspace-server/test/confirmation-review.test.ts | `fe65008f3c1a3eccc12d2c3f0fb3fe4cbf341288` |
