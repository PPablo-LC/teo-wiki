---
type: Concepto Teológico
title: Auditoría de wikilinks huérfanos
timestamp: 2026-11-21
description: "Registro acumulativo de wikilinks sin artículo propio: secciones por lote de procesamiento (EAC, Giussani, Legionarios, Denzinger, CUDF, etc.)."
---
# Auditoría de wikilinks huérfanos

> **Nota de restauración (2026-12-02, tarde):** este registro recupera el histórico completo (8.338 líneas) que el commit `c981f68c` había recortado a 12 líneas sin documentarlo. Las secciones «Resultados» y «Notas de sesión» son una foto histórica y no reflejan el estado actual; el recuento vigente se anota en la última actualización. La lista de lotes cerrados se conserva íntegra.

> **Corrección de método (2026-12-07): la exclusión de `wiki/auditoría/` ya existía y los «fantasmas» de los lotes 14-15 eran enlaces reales.** Al comprobar por qué el detector seguía contando `ateismo_humanista`, `devocion_a_maria` y `virtud_civica` se verificó, con los datos del propio detector, que **ninguno de los 3.620 huérfanos medidos tiene origen en `wiki/auditoría/`**: `iter_wiki_md_files()` no devuelve ningún archivo de esa carpeta y `is_excluded()` da `True` para el registro. Si el registro se midiera, aportaría **4.059 destinos** que solo existen en sus tablas (enlaces escapados con barra final, rutas de resúmenes y nombres citados al documentar), de modo que la exclusión es lo que evita ese ruido. El error estaba en la comprobación manual: el detector **normaliza los acentos**, así que muestra `ateismo_humanista` cuando el enlace real es `[[ateísmo_humanista]]`, y un `grep` sin tilde no lo encuentra. Los tres nombres **son huérfanos reales**, con enlaces vivos: `ateísmo_humanista` (3: [[moralidad_secular]] y los resúmenes 14 y 17 de *La biblia del ateo*), `devocion_a_maria` (3: dos en [[apariciones_marianas]] y uno piped en el resumen de *Don y Misterio*) y `virtud_civica` (3: dos en [[gobierno_limitado]] y uno en [[edmund_burke]]). **Ninguno se retargetea en esta pasada** (el usuario pidió medir sin tocar enlaces reales); pasan a la lista de candidatos del lote 16. Para el futuro: comprobar cada candidato con `grep -F` sobre la forma **con tilde** antes de declararlo fantasma. **Medición tras el refuerzo del script: 3.620, sin cambio** (no había nada que quitar).
>
> **Consolidación 2026-12-09 (cuatro pares casi duplicados, revisión de calidad de 72 h):** fusionados en el canónico de más enlaces y contenido: `magos` (2) → [[magos_de_oriente]] (6), `estrella_de_belén` (1) → [[estrella_de_belen]] (13), `simplicidad_de_dios` (1) → [[simplicidad_divina]] (39) y `herejia_eutiquiana` (3) → [[monofisismo]] (35). Se integraron las fuentes exclusivas de las fichas retiradas (Redemptoris Mater; Mateo, *Joy to the World* y patrística; Vaticano I y Letrán IV; Rivero) y se añadieron alias. Retargeteados los enlaces de los resúmenes (`[[magos]]` y `[[simplicidad_de_dios]]`) y los del índice, que se regenera. `verificar-citas.py`: 0 sin respaldo en los cuatro (11, 5, 9 y 8 citas). Se retiró el alias «duelo» de [[luto]] (remite a [[duelo]], el combate singular) y se sincronizaron los `timestamp` de [[virtud]], [[fe_y_razón]], [[ley_natural]], [[cuerpo_místico]] y [[magisterio_de_la_iglesia]]. Citas de [[sacramento]]: **55 citas, 0 sin respaldo** (Philipon, D-741, CIS, STA y PLDC corregidas; SmTh q.60 completada). `scripts/verificar-citas.py`: `RawIndex` ya ignora los dotfiles de `raw/` (p. ej. `.tree-snapshot.md`).
>
> **Cierre de citas de «fe y razón» (2026-12-09):** revisadas contra `raw/` las 48 citas sin respaldo. **Corregidas al original 6:** Rm 1,20 (forma del CEC §36), CEC §154 («creer es un acto auténticamente humano»), CEC §159 («jamás puede haber contradicción entre ellas»), CEC §38 («conocidas de todos sin dificultad, con una certeza firme y sin mezcla de error»), FR Introducción (añadido «(Fides et ratio)» para que cuadre con la literal) y FR §43 (cortada antes de la llamada de nota que rompía la coincidencia). **Pasadas a paráfrasis sin comillas 42**, todas de fuentes en inglés o italiano o de texto que no está en `raw/`: EAC-15, EAC-16, EAC-17, AED, ODPC, PLDC, TACDC, STA, PP y WOF. Las dos citas de Tóth (JvC-Rel) ya eran literales. Resultado: 72 citas, 0 sin respaldo. Cierra la deuda que quedaba anotada.
>
> **Auditoría de la fusión «fe y razón» (2026-12-09):** comparado [[fe_y_razón]] con la versión antigua de `razón_y_fe` en git (estado previo a `c2d95d09`; 55 líneas, 3 secciones por fuente, 13 citas, 5 referencias). **No se perdió ninguna fuente.** Recuperado en esta pasada: la sección **Santo Tomás de Aquino** (distinción entre verdades naturales y misterios, *ancilla theologiae*, SmTh I q.1 y *Suma contra los gentiles* I) y las referencias que faltaban del listado (*Fides et ratio*, *Suma contra los gentiles* y SmTh I q.1). Las tres citas que el comparador no encuentra: la de las «dos alas» está en el canónico en la forma literal de FR; «se ayudan mutuamente» se descartó a propósito porque el CEC §156 no dice eso; «La fe no tiene miedo de la razón…» se sustituyó por la cita literal de FR §43 («no teme la razón, sino que la busca y confía en ella»). El resto de las referencias antiguas está cubierto con otra grafía (CEC §36-38 y §154-159; *Dei Filius* D-1785/1789/1806). Queda la deuda conocida de **48 citas sin respaldo** heredadas de las fuentes inglesas.
>
> **Auditoría de la fusión del Cuerpo místico (2026-12-09):** comparada la ficha canónica con las versiones que había en git antes de `8d421374` (`cuerpo_místico_de_cristo`, 15 secciones, 43 citas, 7 referencias; `iglesia_cuerpo_místico`, 14 secciones, 25 citas, 3 referencias). **Ninguna sección ni fuente se perdió.** El único título ausente es el antiguo «Según Juan Pablo II (CEC)», que hoy es «Según el Catecismo (CEC)» con el mismo contenido. Recuperado en esta pasada: la cita literal del CEC §759 («prefigurada ya desde el origen del mundo…»), las cláusulas descriptivas de las cuatro notas de la Iglesia, la referencia a los cc. 142 y 153 de las Constituciones legionarias, la cita italiana de TACDC 01, 45 —comprobada literal en `raw/`— y la división en tres epígrafes de los Capítulos Generales y las Constituciones. Las demás cadenas que el comparador no encuentra son las 35 citas que en la pasada anterior se pasaron a paráfrasis por no tener respaldo literal: el contenido sigue en el artículo, sin comillas. `verificar-citas.py`: 67 citas, 0 sin respaldo.
>
> **Consolidación 2026-12-09 (duplicado: virtud/virtudes):** canónico [[virtud]] (609 archivos lo enlazaban, frente a 23 enlaces reales al plural; 121 líneas y 10 secciones por fuente). Se le añadió lo único que aportaba `virtudes` (76 líneas): la sección **Clasificación de las virtudes** (teologales, cardinales y anejas o partes de las cardinales, con sus enlaces, todos a artículos existentes), la definición del CEC §1804, la sentencia del TPCr sobre crecimiento y pérdida de las virtudes infusas, la perspectiva de *The Epiphany of Love* y los enlaces a [[virtudes_infusas]], [[virtudes_teologales]], [[virtudes_cardinales]], [[virtudes_morales]] y [[organismo_sobrenatural]]. Alias `virtudes`; 23 archivos reapuntados; `virtudes.md` eliminado. `verificar-citas.py`: 18 citas, 0 sin respaldo (se pasó a paráfrasis la única heredada, una frase inglesa de TBRB). `verificar-enlaces.py --nuevos`: nuevos 0.
>
> **Consolidación 2026-12-09 (duplicado: sacramento/sacramentos):** canónico [[sacramento]] (454 archivos lo enlazaban, frente a 153 del plural). Se fusionó en él todo el contenido de `sacramentos` (261 líneas): definición con sus elementos esenciales, Desarrollo doctrinal (número, división y orden, clasificación por efectos, gracia que confieren, carácter sacramental) y las perspectivas de CEC, CIC, ConcVatII, SmTh q.64-q.65, TPCr, PS, Denzinger, Ele_Xto_Stos, CIS, STA, PWL y EPL. Se conservó íntegro lo propio del singular (SmTh q.60-q.61, CIC, PLDC y UPC). 149 archivos reapuntados con alias `sacramentos`, `los sacramentos` y `siete sacramentos`; `sacramentos.md` eliminado. De paso se completaron los enlaces sueltos de la lista de los siete (`unción_de_los_enfermos`). `verificar-citas.py`: 54 citas, 9 sin respaldo heredadas de las dos fichas (SmTh q.60, TPCr/Philipon, D-741, CIS, STA y una frase italiana de PLDC), anotadas para una pasada propia. `verificar-enlaces.py --nuevos`: nuevos 0.
>
> **Citas 2026-12-09 (deuda heredada de [[cuerpo_místico]]):** revisadas contra `raw/` las **35 citas sin respaldo** que dejó la fusión del trío. **Resultado: 65 citas, 0 sin respaldo.** Corregidas al original: 1 Cor 12,27 según CEC §953 («vosotros sois el cuerpo de Cristo, y sus miembros cada uno por su parte»), Col 1,18 según VocTeoBib («el principio, primogénito de entre los muertos»), D-1422 (cita cortada antes de «¿Qué es la Iglesia…?»), RH §7 («de quien todo procede y para quien somos nosotros»), RH §18 (sin comillas anidadas en «hombre nuevo» y cita cortada antes de la llamada de nota) y Gal 2,20 según TPCr («Ya no soy yo quien vivo, sino Cristo en mí»). Pasadas a paráfrasis con su referencia, por ser traducción de original inglés o italiano, o por no estar el texto en `raw/`: las seis de GINU, las seis de PP/LCh/IFT, las de PdB, las de TACDC (01 y 02), la de PLDC, la de Maciel (se conserva el original inglés y se parafrasea la versión española), las de RH §18 no citables y las cinco de los Capítulos Generales (n. 183, «nervio común» ×2, homilía de 1992 y «virus de la desunión»). [[ley_natural]] sigue en 27/27 literales.
>
> **Citas 2026-12-09 (cierre de [[cruz]]):** revisadas contra `raw/` las **56 citas sin respaldo** del artículo. **Resultado: 96 citas, 0 sin respaldo.** Corregidas al original: CEC §616 («lleva a cabo la redención»), Jn 10,18 en la forma del CEC §609 («Nadie me quita... yo la doy voluntariamente»), 1 Cor 1,23 según VocTeoBib («locura para los paganos»), 2 Cor 5,21 («a quien no conoció pecado»), Lc 9,24 sin coma, CEC §2015 partido en dos citas, Lc 24,26 en la forma de Kempis y el tramo literal de Sheen en LCh cap. 26. Se corrigió una comilla mal abierta en la cita de JdN II sobre el abandono (Mc 15,34), que se prolongaba hasta la cita siguiente de Emaús. **Pasadas a paráfrasis con su referencia** (fuentes en inglés o italiano): San Francisco de Asís (Adm. 5-6 y Test. 11, original inglés en `raw/`), EAC-15, EAC-20, AED, CUDF, ANS, LGR22, LGR24 y LCh. **Regla permanente añadida a `AGENTS.md`:** entre `«»` solo texto literal de `raw/`; traducciones y síntesis sin comillas. Backlog restante de citas: 220 en 7 artículos ([[cultura]] 47, [[matrimonio]] 40, [[liturgia]] 37, [[santidad]] 30, [[dignidad_humana]] 26, [[iglesia]] 25 y `breve_catechesi_sul_matrimonio` 15).
>
> **Consolidación 2026-12-09 (duplicado: fe y razón):** canónico [[fe_y_razón]] (192 líneas, 17 secciones por fuente, 189 archivos que lo enlazan) y fusionada `razón_y_fe` (55 líneas, 12 archivos). Se conserva todo el texto del canónico y se le añade lo único que aportaba la ficha pequeña: la sección **Concilio Vaticano I (*Dei Filius*)**, el párrafo del **CEC §156** sobre la credibilidad de la fe y la distinción **fe que busca entender** (San Anselmo), con sus referencias. Se descarta la atribución errónea «fe y razón se ayudan mutuamente (§156)»: ese párrafo dice otra cosa, comprobada en `raw/`. Aliases añadidos al canónico: `razón y fe`, `razón_y_fe`. 12 archivos reapuntados; `razón_y_fe.md` eliminado. Las 5 citas nuevas del canónico son literales; el artículo conserva **48 citas sin respaldo heredadas** de fuentes inglesas (EAC, AED, ODPC, PLDC, TACDC, PP, WOF, TBRB), deuda anotada para una pasada propia. `verificar-enlaces.py --nuevos`: nuevos 0.
>
> **Citas 2026-12-09 (deuda heredada de [[ley_natural]]):** revisadas contra `raw/` las **13 citas sin respaldo** que la fusión de `ley_moral_natural` dejó en el canónico. **Resultado: 27/27 literales, 0 sin respaldo.** Corregidas al original: MI cap. 22 (la cita de Rm 2,15 se separó de la del Sinaí y se completó con «con sus juicios contrapuestos que les acusan»), VS §12 («no es más que la luz de la inteligencia infundida en nosotros por Dios… Dios dio esta luz y esta ley en la creación»), CEC §1955 en lugar de la paráfrasis de *Ele_Xto_Stos* («la luz de la inteligencia puesta en nosotros por Dios…»), SmTh I-II q.94 a.3 («no se debe hacer daño al prójimo»), Kant según Loring («el cielo estrellado, encima de mí, y la ley moral, dentro de mí») y SmTh I-II q.94 a.2 («El bien ha de hacerse y buscarse; el mal ha de evitarse»). Pasadas a paráfrasis con su referencia, por ser traducción del original italiano: las seis citas de *La convenienza umana della fede* (cap. 19 de Mateo, el ideal, la gratuidad y el trabajo) y la de Rm 2,14.
>
> **Lote 33 (5 retargets desde la cola de 2 referencias), 2026-12-09.** Elegidos por valor doctrinal y con el canónico comprobado antes de cada uno: `cuerpo_glorificado` → [[cuerpo_glorioso]] (TOB 120, `espiritualización`); `redencion_de_la_humanidad` → [[redención]] (`voluntad_humana_de_cristo` ×2); `mediación_mariana` → [[mediación_de_maría]] (TPCr 02, `madre_de_dios`); `gran_comisión` → [[mandato_misionero]] (Cristología 28, y el propio canónico se enlazaba a la forma huérfana); `dimensión_esponsal` → [[significado_nupcial_del_cuerpo]] (`soledad_originaria` ×2). Detectados y cerrados con alias: 5. Detector: **3444** (antes 3449). Verificación de citas de los cinco canónicos: se corrigieron 11 citas sin respaldo (CEC 989, 970, 1016 y 1017; Rm 4,25; 2 Cor 8,9; LG 60; Mt 28,19; TOB 40), y quedan **0 sin respaldo** (11/11 + 5/5 + 11/11 + 2/2 + 6/6). `verificar-enlaces.py --nuevos`: nuevos 0.
>
> **Citas 2026-12-09 (cierre de la deuda del lote 32):** revisadas contra `raw/` las 38 citas sin respaldo anotadas en [[pureza_de_corazón]] (27), [[sacerdocio_común_de_los_fieles]] (6) y [[celibato_sacerdotal]] (5). **Resultado: 0 sin respaldo en las tres.** Criterio aplicado: se corrige la cita cuando el original está en `raw/` en español, y se quitan las comillas —pasando a paráfrasis con su referencia— cuando la fuente está en inglés y la ficha traducía. **Corregidas al original:** TOB 23.04.1980 («aquella dimensión de la humanidad, con la que está vinculado directamente el sentido del significado del cuerpo humano»), TOB 52/47 («son sobre todo una llamada»), TOB 03.12.1980 (sin coma ante «a la mujer»; «La pureza es exigencia del amor»), LG 10 («aunque diferentes esencialmente y no sólo en grado»; «Cristo Señor, Pontífice tomado de entre los hombres» y «un reino y sacerdotes para Dios, su Padre»), LG 11 («quedan destinados por el carácter al culto de la religión cristiana»), PO 16 («emblema y estímulo de la caridad pastoral»; «no es exigida ciertamente por la naturaleza misma del sacerdocio»), PDV 29 (cita cortada antes de las comillas anidadas) y Mt 15,19 según el CEC («De dentro del corazón salen las intenciones malas, asesinatos, adulterios…»). **Pasadas a paráfrasis:** las citas de EAC-12 y EAC-23 (original inglés), la de TPCr sobre el carácter bautismal, la de PO 16 sobre la disciplina latina y oriental, y la frase de Munilla (el transcript de `raw/` dice «desposearse»). `verificar-citas.py`: 12/12 literal en `pureza_de_corazón`, 15/15 en `sacerdocio_común_de_los_fieles` y 0 sin respaldo en `celibato_sacerdotal`. Índice regenerado, `verificar-enlaces.py --nuevos`: nuevos 0.
>
> **Consolidación 2026-12-09 (duplicados: ley natural y trío del Cuerpo místico):** dos grupos del informe. **(1) `ley_moral_natural` (36 enlaces) → [[ley_natural]] (219).** Canónico por número de enlaces y por riqueza de fuentes (CEC, CIC, CompDS, SmTh, MI, VS, Pinckaers, Denzinger, Ele_Xto_Stos, SR, EPL, LTL). Se le añadió lo que solo estaba en la otra ficha: Platón y Aristóteles en el desarrollo, las secciones de WoF-5 (Frey: *common law*, amenaza de la democracia corrupta, consenso pagano), CUDF (Giussani sobre Mt 19: la ley como reflejo del ideal) y PWL (Melina: absolutos morales y crítica del nominalismo), y las distinciones de Finnis, del *reluctant witness* y de la ley natural frente al derecho positivo. Se añadieron las secciones que faltaban (`## Distinciones importantes` y `## Relaciones doctrinales`) y se sacó del cuerpo de SmTh un bloque de referencias suelto que estaba en medio del artículo. **Se descartó una referencia errónea de la ficha antigua:** «CIC cc. 1750-1756» no tratan de la ley natural; quedan los cc. 22, 24 §1 y 199, 1°. **(2) Trío `cuerpo_místico` (93) / `cuerpo_místico_de_cristo` (78) / `iglesia_cuerpo_místico` (75) → [[cuerpo_místico]].** Canónico por ser el término teológico estándar y el de más enlaces. Se fusionó todo el texto de los tres en un solo artículo ordenado por jerarquía de fuentes: CEC, VocTeoBib, LG 7-8, SmTh III q.8 (aa. 1, 5, 6 y ad 3), TPCr, Denzinger (*Unigenitus* D-1422–1428 y *Auctorem Fidei* D-1515), RH, PdB, EAC-18, GINU, los Capítulos Generales y Constituciones LC, el *Salterio*, TACDC, PLDC, PP, LCh cap. 62 e IFT. Enlaces reapuntados con pipe: 34 archivos (`ley_moral_natural`), 77 (`cuerpo_místico_de_cristo`) y 72 (`iglesia_cuerpo_místico`). Detector sin cambio: **3.449** (los destinos ya existían); `verificar-enlaces.py --nuevos`: nuevos 0. **Deuda anotada:** `verificar-citas.py` da 13 citas sin respaldo en [[ley_natural]] y 35 en [[cuerpo_místico]], heredadas de las fichas fusionadas (traducciones y citas de documentos legionarios que no están literalmente en `raw/`); no se tocaron en esta pasada.
>
> **Actualización 2026-12-09 (lote 32: 5 retargets de la cola de 2 referencias):** elegidos por valor doctrinal, con el canónico comprobado antes de cada uno. **Retargets con `aliases`:** `actos_intrínsecamente_malos`→[[intrinsece_malum]] (2 enlaces: [[normas_morales_negativas]] y [[conciencia_moral_y_situación]]; la ficha define exactamente los actos intrínsecamente inmorales), `sacerdocio real`→[[sacerdocio_común_de_los_fieles]] (2: el resumen 06 de Tóth y [[sacrificio_de_la_misa]]; la propia ficha dice «también llamado sacerdocio bautismal o sacerdocio real», 1 Pe 2,9), `purificación_del_corazón`→[[pureza_de_corazón]] (2: E&C-23 y [[sufrimiento_cristiano]]; el CEC §2532 trata la purificación del corazón en esa ficha), `cinco_vías`→[[pruebas_de_la_existencia_de_dios]] (2: la lección 2 de TMO y [[principio_de_razon_suficiente]]; las cinco vías son la forma clásica de esas pruebas) y `celibato_clerical`→[[celibato_sacerdotal]] (2 en [[reforma_gregoriana]]; la ficha cubre CIC cc. 277 y 1037). **Detector: 3.454 → 3.449**; `verificar-enlaces.py --nuevos`: nuevos 0, cerrados 186. **Deuda anotada, no tocada:** `verificar-citas.py` da 38 citas sin respaldo en tres de los canónicos (`pureza_de_corazón` 27, `sacerdocio_común_de_los_fieles` 6, `celibato_sacerdotal` 5), anteriores a este lote; los retargets solo añadieron `aliases` y no tocan el cuerpo.
>
> **Consolidación 2026-12-09 (artículos casi duplicados, trío del Magisterio):** se fusionaron `magisterio` (122 enlaces) y `magisterio_eclesiástico` (6) en [[magisterio_de_la_iglesia]] (181 enlaces), que queda como canónico. Criterio: era el más completo y el único con la sección del CIC (cc. 747-754). Se conservó todo el texto de los tres y se añadieron ordenadas por jerarquía las secciones que solo estaban en los otros dos: CEC §85-87, §890 y §2034, CompDS §79-80, LG 25, TPCr (regla próxima de fe), VS §27-29 y §114-116, FR cap. V, RH §19 y UDE. `description` entre comillas, `aliases` con «magisterio» y «magisterio eclesiástico». `verificar-citas.py`: 0 sin respaldo en 30 citas (se corrigieron cinco que venían sin respaldo de la ficha antigua: §87 pasó a §890 con el texto literal, y cuatro fragmentos de FR, RH y PLDC se ajustaron al original). Enlaces reapuntados con pipe para conservar el texto visible (88 + 5 archivos). Detector sin cambio: **3.454** (los destinos ya existían). Índice regenerado sin las dos fichas retiradas. **Siguiente del informe de duplicados:** `ley_natural` (219) / `ley_moral_natural` (36).
>
> **Actualización 2026-12-09 (lote 31: 2 retargets + 1 artículo):** canónicos comprobados antes de tocar nada. **Retarget:** `jesús_histórico_y_cristo_de_la_fe`→[[jesus_historico]] (2 enlaces, los prólogos de *Jesús de Nazaret* I y II; la ficha ya trata la grieta entre el Jesús histórico y el Cristo de la fe, Dei Verbum 19 y la identidad del Resucitado con el Crucificado, de modo que un artículo aparte habría duplicado) y `pecado_y_muerte`→[[pecado_muerte]] (1 enlace en la catequesis 20 de TOB). **Artículo nuevo:** [[pecado_muerte]] (título «Pecado y muerte»: Rom 5,12; 6,10.23; 8,6.13; 1 Cor 15,56; Sant 1,15; Gál 5,21; Ef 5,5; VocTeoBib «Muerte» y «Pecado»; TOB cc. 51-52; CEC §1008, §1855 y §1861). Los 2 enlaces `[[pecado_muerte]]` de las catequesis 51 y 52 resuelven por la existencia del archivo. `verificar-citas.py`: 0 sin respaldo en 23 citas (se corrigió una: «horizonte del pecado-muerte» llevaba comillas que el original pone dentro de otra cita). YAML válido, `description` entre comillas, `## Referencias` última. **Detector: 3.457 → 3.454**; `verificar-enlaces.py --nuevos`: nuevos 0, cerrados 181. **Siguiente:** la cola de huérfanos con 2 referencias, por valor doctrinal.
>
> **Actualización 2026-12-09 (lote 30: 2 retargets + 1 artículo):** canónicos comprobados antes de tocar nada. **Retargets:** `religiosos_predicadores`→[[órdenes_mendicantes]] (D-459, Alejandro IV; alias «religiosos predicadores») y `santo viático`→[[viático]] (2 enlaces: el documento de Tóth y su resumen del cap. 4). **Artículo nuevo:** [[cuerpo_de_pecado]] (Rom 6,6; 7,23-24; 8,3; Col 3,5; VocTeoBib «cuerpo» y «carne»; Casiano, *Colaciones II* XII cap. II y XXIII cap. XVI); los dos enlaces `cuerpo-de-pecado` de los resúmenes de Casiano pasan a `[[cuerpo_de_pecado]]`. `verificar-citas.py`: 0 sin respaldo en 21 citas. YAML válido, `description` entre comillas, `## Referencias` última. **Detector: 3.460 → 3.457**; `verificar-enlaces.py --nuevos`: nuevos 0, cerrados 178. **Siguiente:** `pecado_muerte` y `jesus_historico_y_cristo_de_la_fe` (material ya localizado).
>
> **Actualización 2026-12-09 (lote 29: 4 retargets + 1 artículo):** se comprobó primero si había variante canónica. **Retargets:** `dominicos`→[[orden_de_predicadores]] (2 enlaces: el carisma de la Orden en E& C y la lista de [[nueva_teología]]), `cisma_de_1054`→[[cisma_de_oriente]] (2 enlaces en [[imperio_bizantino]]), `orígenes_de_alejandría`→[[orígenes]] (2 enlaces) y `sacramento_de_la_unción_de_los_enfermos`→[[unción_de_los_enfermos]] (2 enlaces en [[curaciones_de_cristo]]). **Artículo nuevo:** [[cooperación_a_la_gracia]] (CEC §1993 y §2001-2002, más las dos citas de PS «Vida sobrenatural»: la sentencia agustiniana y la imposibilidad de salvarse sin la libre cooperación). `verificar-citas.py`: 0 sin respaldo. YAML válido, `description` entre comillas, `## Referencias` última. **Detector: 3.465 → 3.460**; `verificar-enlaces.py --nuevos`: nuevos 0, cerrados 175. **Defecto del script de retargets corregido de raíz:** al añadir el primer `alias` escribía las comillas escapadas (`[\"x\"]`); se corrigió `/tmp/aplicar_retargets.py` y se desescaparon los tres archivos afectados. **Siguiente lote (30), candidatos con enlace vivo:** `religiosos_predicadores`→[[órdenes_mendicantes]] (D-459), `santo viático`→[[viático]] (2 enlaces), `religiosos_predicadores` ya visto, y artículos que piden ficha propia: `cuerpo-de-pecado` (Casiano), `pecado_muerte`, `jesus_historico_y_cristo_de_la_fe`.
>
> **Actualización 2026-12-08 (campaña de ~75 huérfanos: 11 artículos + 66 retargets):** pedido del usuario: lotes de cinco con commit propio, unos 75 en total. Se comprobó primero cada candidato para separar lo que era variante canónica de lo que pedía artículo. **Detector: 3.541 → 3.465** huérfanos únicos (−76 netos); `verificar-enlaces.py --nuevos`: nuevos 0, cerrados 170 desde la base. **Retargets (66, con `aliases` en el canónico):** grafías de persona y lugar (`amazías`→[[amasías]], `pinocchio`→[[pinocho]], `carlos_magno`→[[carlomagno]], `ignacio_de_loyola`→[[san_ignacio_de_loyola]], `cirilo_y_metodio`→[[san_cirilo_y_san_metodio]]); número (`salmo`, `fiesta`, `cuidado`, `censura`, `límites`, `niños`, `homilías`, `víctimas`, `ídolo`, `árboles`, `cuidado_paliativo`, `milagro_de_jesús`, `tentaciones_de_cristo`, `profesión_perpetua`); orden, preposición o sinónimo (`querella_de_las_investiduras`, `dignidad_personal`, `dignidad`, `providencia_de_dios`, `apelación`, `soledad_original`, `amor_nupcial`, `liturgia_celeste`, `teología_postliberal`, `blasfemia_contra_el_espíritu_santo`, `comunión_bajo_una_especie`, `víctimas_de_abuso`, `dolor_del_pecado`, `amor_por_cristo`); tecnicismos (`eutiquianismo`→[[monofisismo]], `deificación`→[[divinización]], `sacramento_de_la_redención`→[[eucaristía]], `primado_romano`→[[primado_petrino]], `acedismo`→[[acedia]], `contracepción`→[[anticoncepción]], `crucifijo`→[[cruz]], `voluntad_divina`→[[voluntad_de_dios]], `abuso_de_poder`→[[abuso_de_autoridad]], `traición_de_judas`→[[judas_iscariote]], `técnica`→[[tecnología]], `tradición_mística`→[[mística]], `carácter_bautismal`→[[carácter_sacramental]], `plan_salvífico`→[[economía_de_la_salvación]], `espiritismo`→[[ocultismo]], `cosa_juzgada_canónica`→[[cosa_juzgada]], `doxología`→[[gloria_de_dios]], `pietas`→[[piedad_filial]], `política_de_ambientes_seguros`→[[protección_de_menores]], `adversidad`→[[sufrimiento]], `acto_de_caridad`→[[caridad]], `beatitud`→[[bienaventuranza]], `glorificación`→[[gloria]], `corán`→[[islam]], `sacramento_del_cuerpo`→[[sacramentalidad]], `derecho_a_la_defensa`→[[legítima_defensa]], `anacorétismo`→[[vida_eremítica]], `relación_con_dios`→[[vida_de_oración]], `puntualidad`→[[diligencia]], `don_de_dios`→[[gracia]], `amor_incondicional`→[[amor_de_dios]], `presciencia`→[[ciencia_de_dios]]). **Artículos nuevos (11):** [[viudez]], [[deicidio]], [[derecho_a_la_vida]], [[agnoetas]], [[hedonismo]], [[chivo_expiatorio]], [[privilegio_paulino]], [[cáliz]], [[prole]], [[aeterni_patris]] (documento) y [[vademecum_cdf_2020]] (documento). `verificar-citas.py`: 0 sin respaldo en los once (tras ajustar las citas que el original corta con llamadas de nota o con puntuación intercalada). **Revisión posterior de los once contra el raw:** se corrigieron tres citas cortadas a mitad de frase (`prole`, `privilegio_paulino`, `caliz`), se retiraron afirmaciones sin fuente (la atribución a santo Tomás en `deicidio`, la inclusión de D-248 en una lista de errores en `agnoetas`, los detalles del contenido de *Aeterni Patris* que el resumen de E&C no da, la referencia al CEC en `hedonismo`) y se ajustaron dos citas más a la letra del texto (el capítulo de Sheen no es una palabra de la cruz, sino el tratado de la fortaleza; la fecha del *Vademécum* sí consta en el propio documento). Nuevos enlaces: 0. **Sin altas de enlaces**: los cuatro destinos nuevos que introdujo la primera redacción se reescribieron a canónicos existentes antes de cerrar. **`comunión_y_liberación` (14) no se toca.** **Cerrado el 9-dic:** `unión_alma-cuerpo.md` y `unidad_alma_cuerpo.md`, fichas casi duplicadas, quedan consolidadas en [[unidad_alma_cuerpo]] (canónica: nombre con guiones bajos y 53 enlaces entrantes). Se fusionaron las dos aportaciones sin perder citas —CEC §362-368 y §382, CompDS §124-129, GS 14-15 y 24, SmTh Iª q.75-76, TPCr y EAC-19—, se añadieron 9 `aliases` para absorber las grafías de la ficha eliminada y se retargetearon sus 13 enlaces en 11 archivos. `verificar-citas.py`: 0 sin respaldo. Nuevos enlaces: 0.
>
> **Corrección 2026-12-09 (retargets que cambiaban el sentido):** revisados los seis dudosos. **Revertidos a texto plano** `don_de_dios`→[[gracia]] (en Teologia del Cuerpo el «don» es el carisma o la pureza, no la gracia santificante; 3 enlaces), `corán`→[[islam]] (un libro no es una religión; 1 enlace en [[mahoma]]), `técnica`→[[tecnología]] (en Weizenbaum *técnica* es el método, no la tecnología; 2 enlaces) y `adversidad`→[[sufrimiento]] (la adversidad es hostilidad o infortunio; 2 enlaces, uno de ellos en el «Ver también» de [[bart_cummings]], que queda como [[sufrimiento]]). Se retiraron los `aliases` correspondientes de [[gracia]], [[islam]] y [[sufrimiento]]. **Se mantienen** `beatitud`→[[bienaventuranza]] (la bienaventuranza eterna es exactamente lo que Newman llama beatitud) y `tradición_mística`→[[mística]] (la corriente mística de los Padres a los grandes místicos). **Defecto de forma corregido:** el script de retargets escribió los `aliases` con las comillas escapadas (`[\"x\"]`) en 50 archivos, de modo que el valor no coincidía con el alias previsto; se desescaparon todos y se arregló una secuencia YAML rota en [[protección_de_menores]]. `verificar-enlaces.py --nuevos`: nuevos 0.

> **Corrección 2026-12-09 (segunda revisión de retargets):** revisados los restantes de la campaña. **Revertidos a texto plano (36 enlaces, 13 grafías), por cambio de sentido:** `amor_nupcial`→[[carácter_esponsal_del_amor]] (el amor nupcial no es el carácter esponsal), `sacramento_del_cuerpo`→[[sacramentalidad]] (en Teologia del Cuerpo el cuerpo es «sacramento» en sentido analógico, no un sacramento de la Iglesia), `doxología`→[[gloria_de_dios]] (fórmula litúrgica de alabanza ≠ gloria de Dios como fin), `acedismo`→[[acedia]] (en las listas del Denzinger designa a los pneumatómacos, que niegan la divinidad del Espíritu Santo: el enlace a la pereza espiritual era un error de concepto), `derecho_a_la_defensa`→[[legítima_defensa]] (garantía procesal ≠ defensa propia), `traición_de_judas`→[[judas_iscariote]] (el acto no es la persona), `relación_con_dios`→[[vida_de_oración]] (la relación con Dios es más amplia que la oración), `puntualidad`→[[diligencia]] (la puntualidad es una parte, no la virtud entera), `acto_de_caridad`→[[caridad]] (el acto no es el hábito), `glorificación`→[[gloria]] (el acto de glorificar ≠ la gloria), `amor_incondicional`→[[amor_de_dios]] (fórmula de la literatura de ECM, no término doctrinal) y `pietas`→[[piedad_filial]] (la *pietas* latina abarca padres y patria; la ficha trata la piedad hacia Dios como Padre), más un enlace `dignidad`→[[dignidad_humana]] en [[clericalismo]] que decía «dignidad bautismal». Se retiraron los `aliases` correspondientes. **Se mantienen**, tras comprobar el contexto: `dignidad`→[[dignidad_humana]] (5 usos, todos sobre dignidad de la persona), `deificación`→[[divinización]], `eutiquianismo`→[[monofisismo]], `espiritismo`→[[ocultismo]], `plan_salvífico`→[[economía_de_la_salvación]], `sacramento_de_la_redención`→[[eucaristía]], `carácter_bautismal`→[[carácter_sacramental]], `primado_romano`→[[primado_petrino]], `apelación`→[[apelación_canónica]], `profesión_perpetua`→[[profesión_religiosa]], `cosa_juzgada_canónica`→[[cosa_juzgada]], `abuso_de_poder`→[[abuso_de_autoridad]], `presciencia`→[[ciencia_de_dios]], `dolor_del_pecado`→[[dolor_de_los_pecados]], `milagro_de_jesús`→[[milagros_de_jesus]], `teología_postliberal`→[[teología_posliberal]], `liturgia_celeste`→[[liturgia_celestial]], `soledad_original`→[[soledad_originaria]], `querella_de_las_investiduras`→[[disputa_de_las_investiduras]], `providencia_de_dios`→[[providencia_divina]], `dignidad_personal`→[[dignidad_de_la_persona]], `comunión_bajo_una_especie`→[[comunion_bajo_una_sola_especie]], `blasfemia_contra_el_espíritu_santo`→[[pecado_contra_el_espíritu_santo]], `cuidado`→[[cuidados]] (la ficha trata justamente los cuidados y sus angustias), `censura`→[[censuras]], `límites`→[[límite]], `niños`→[[niño]], `homilías`→[[homilía]], `fiesta`→[[fiestas]], `salmo`→[[salmos]], `cuidado_paliativo`→[[cuidados_paliativos]], `amor_por_cristo`→[[amor_a_cristo]], `ídolo`→[[ídolos]] y `árboles`→[[árbol]]. YAML válido; `verificar-enlaces.py --nuevos`: nuevos 0.
>
> **Actualización 2026-12-08 (lote 27: 1 artículo + 2 retargets, 4 enlaces):** comprobado primero si había canónico. **Artículo nuevo:** [[ateísmo_humanista]] (`wiki/conceptos/ateísmo_humanista.md`), concepto real con tres enlaces (resúmenes 14 y 17 de *La biblia del ateo* y [[moralidad_secular]]) que ninguna ficha cubría: no es el [[ateísmo]] como fenómeno ni el [[ateísmo_práctico]], sino la posición que niega a Dios *para afirmar al hombre*, con la moral, la fraternidad y el sentido de la vida fundados en la sola humanidad. Lleva aviso de método y `## Juicio antropológico y moral` en cuatro planos, desde CEC §2125-2126 y §356-357, GS 19-21, CJC («you have humanized God, and thus you have dehumanized man»), Konner caps. XIV y XVII (Hitchens, Goldman, Einstein, Feuerbach, Ingersoll) y JvC-Rel cap. 3; 20 citas, 0 sin respaldo tras ajustar cuatro fragmentos (dos paráfrasis en español que iban entrecomilladas y dos citas del Concilio cortadas por la puntuación del original). **Retargets con `aliases` en el canónico:** `[[espíritu_y_cuerpo]]` → [[unidad_alma_cuerpo|espíritu y cuerpo]] (tres enlaces en TOB, catequesis 33, 69 y 71: el dualismo trascendido y la tensión sanada por la resurrección son la unión sustancial, no una ficha nueva; se comprobó antes que la ficha ya trata la rebeldía de la concupiscencia) y `[[abandono_de_dios]]` → [[abandono|abandono de Dios]] (un enlace en la catequesis de Juan Pablo II sobre las palabras en la cruz; `abandono` ya define el desamparo de Cristo con CEC 603, LCh caps. 27-30 y CJC caps. 25-32, de modo que crear otra ficha habría duplicado). Detector: 3.544 → **3.541** huérfanos únicos; `verificar-enlaces.py --nuevos`: nuevos 0, cerrados 94. **`comunion_y_liberacion` (14) no se toca.** **Hallazgo anotado, no corregido:** `unión_alma-cuerpo.md` y `unidad_alma_cuerpo.md` son fichas casi duplicadas; consolidarlas es una decisión aparte.
>
> **Actualización 2026-12-08 (lote 26: 3 artículos + 2 retargets):** comprobados los candidatos con y sin tilde. **Artículos nuevos:** [[cristo_crucificado]] (`wiki/conceptos/cristo_crucificado.md`): el misterio de Cristo en su condición de Crucificado como contenido central del anuncio (1 Co 2,2), distinto de la [[crucifixión]] (el hecho) y de la [[cruz]] (el instrumento); perspectivas desde CEC §272 (Cristo crucificado «poder de Dios y sabiduría de Dios»), §1137 (el Cordero «inmolado y de pie … Cristo crucificado y resucitado») y §694 (el agua viva que brota del Crucificado), CJC (la sentencia de santo Tomás «I have learned more from the crucifix than from any book», la paradoja «It is God who gives us the Cross. And it is the Cross that gives us God» y la cruz eterna del Cordero degollado desde el principio del mundo) y UVD («La fe en Cristo no suprime el sufrimiento, pero lo ilumina, lo eleva, lo purifica, lo sublima, lo vuelve válido para la eternidad»); 18 citas, 0 sin respaldo tras retirar dos fragmentos que quedaban cortados por las llamadas de nota del Catecismo. [[virtud_cívica]] (`wiki/conceptos/virtud_cívica.md`): tres enlaces vivos (dos en [[gobierno_limitado]] y uno en [[edmund_burke]]) que el registro daba por «fantasma»; el hábito del ciudadano ordenado al [[bien_común]], no como virtud añadida sino como ejercicio de las morales en el orden político, con CEC §1906 y §1913-1917, MI cap. 22 («si un cierto sistema de gobierno no se corrompe es porque en él se practican las virtudes cívicas») y JvC-Rel cap. 3 («Tampoco se pueden educar las virtudes cívicas sin la religión»); 22 citas, 0 sin respaldo. [[autoconciencia]] (`wiki/conceptos/autoconciencia.md`): la presencia del yo a sí mismo como sujeto encarnado, distinta del [[conocimiento_de_sí]]; CEC §356-357 («Es capaz de conocerse, de poseerse y de darse libremente»), SmTh I q.87 a.1 («nuestro entendimiento se conoce a sí mismo no por su esencia, sino por su acto»; «se conoce a sí misma por su sola presencia»), TOB catequesis 5-7 y 10 (la autoconciencia en la soledad originaria y en el cuerpo) y QT4 caps. 02 y 05 («L'uomo è l'autocoscienza di tutto»; «quanto più cresce la coscienza del rapporto con la mia origine, tanto più cresce la coscienza di me stesso»); 16 citas, 0 sin respaldo. **Retargets con `aliases` en el canónico:** `[[iglesia_una]]` → [[unidad_de_la_iglesia|Iglesia una]] (un enlace, en el resumen 08 del CEC sobre el artículo del Credo) y `[[vocaciones]]` → [[vocación|vocaciones]] (tres enlaces: TOB catequesis 78, *El amor es más fuerte* cap. 6 y un resumen de *Evangelization and culture*). Detector: 3.549 → **3.544** huérfanos únicos; `verificar-enlaces.py --nuevos`: nuevos 0, cerrados 91. **`comunion_y_liberacion` (14) no se toca.**
>
> **Actualización 2026-12-07 (lote 16 por frecuencia: 3 artículos + 3 retargets):** comprobados los cinco candidatos con y sin tilde. **Artículos nuevos:** [[tinieblas]] (`wiki/conceptos/tinieblas.md`): concepto bíblico ausente aunque [[noche]] y [[luz]] lo usaban sin definirlo; el símbolo del poder contrario a la luz —caos, pecado, juicio y muerte—, con la advertencia antidualista de Is 45,7, y perspectivas por fuente desde CEC §298, §409, §1034, §1250 y §1268 (creación, combate bautismal y tinieblas exteriores), VocTeoBib «Luz» (el *seol* como tiniebla por excelencia, el día de Yahveh, el enfrentamiento en torno a Cristo y el «era de noche» de Jn 13,30) y SmTh III q.15 y q.42 (las tinieblas como ignorancia y pecado destruidos por Cristo, y las palabras de Cristo «noche para los infieles» según Hilario); 23 citas, 0 sin respaldo. [[orden_de_predicadores]] (`wiki/conceptos/orden_de_predicadores.md`): la orden fundada por santo Domingo, que quince archivos del raw citan como institución y que solo existía como persona del fundador; el lema «Laudare, Benedicere, Praedicare» según Spiazzi (carácter canónico, sacerdotal y apostólico) y la definición operativa de Tomás de Agni, la «mezcla de verdad y libertad» de Congar, la aventura del legado y el misal, y el Capítulo General de 1374, todo desde SCS cap. 10 y la cronología; 16 citas, 0 sin respaldo (las del original inglés se citan en su lengua, como en otras fichas de fuentes anglófonas). [[insaciabilidad]] (`wiki/conceptos/insaciabilidad.md`): la herida que el pecado original deja en la *communio personarum* según TOB nn. 29-31 —Gn 3,16, la unión «amenazada por la insaciabilidad» y el pudor como protección de la comunión—, más el contraste con el *eros* platónico de la catequesis 22; 13 citas, 0 sin respaldo. Se distingue expresamente de [[insatisfacción]] (Giussani), con la que no se confunde. **Retargets con `aliases` en el canónico:** `[[hipocresía_religiosa]]` → [[hipocresía|hipocresía religiosa]] (cuatro enlaces: los resúmenes 03 y 20 de *La biblia del ateo* y [[autenticidad]]; la ficha define la hipocresía como el fingimiento de virtudes «especialmente en materia religiosa y moral», y se cambió también la etiqueta del frontmatter de los dos resúmenes); `[[entrega_total]]` → [[entrega|entrega total]] (tres enlaces: dos en el salterio de Marcial Maciel y uno en [[fidelidad_conyugal]]; el canónico desarrolla la «entrega total de sí» sin reservas, que es exactamente la expresión enlazada); `[[unión_sustancial]]` → [[unidad_alma_cuerpo|unión sustancial]] (tres enlaces, dos en [[hilemorfismo]] —uno de ellos duplicado en su «Ver también», colapsado—; la definición del canónico es ya «una unión substancial —no accidental—»). **No tocados:** `ateismo_humanista`, `devocion_a_maria` y `virtud_civica`, recuperados como huérfanos reales en la corrección de método del 7-dic, siguen pendientes de artículo o retarget. **Medición:** 3.620 → **3.614** huérfanos únicos; `verificar-enlaces.py --nuevos`: nuevos 0, cerrados 21. **`comunion_y_liberacion` (14) no se toca.**
>
> **Actualización 2026-12-07 (lote 15 por frecuencia: 1 artículo + 3 retargets):** comprobados los cinco candidatos con y sin tilde. **Retargets con `aliases` en el canónico:** `[[mandamiento_del_amor_al_projimo]]` → [[mandamiento_del_amor|mandamiento del amor al prójimo]] (tres enlaces: dos en [[instrumentos_de_las_buenas_obras]] y uno en [[corrección_fraterna]]; la ficha desarrolla el doble mandamiento Mc 12,28-31 y su unidad, que es exactamente el sentido de la expresión); `[[espiritualidad_cristiana]]` → [[espiritualidad|espiritualidad cristiana]] (tres enlaces: los resúmenes 02 y 08 de *eucharist_barron* y [[lectio_divina]], cuya definición ya empieza «La espiritualidad cristiana es la vida en el Espíritu Santo»); `[[consumismo]]` → [[consumo|consumismo]] (tres enlaces: el resumen del capítulo séptimo del CompDS, el de *Redemptoris hominis* 16 y [[moral_económica]]; la ficha de `consumo` define el consumismo con CompDS §360 como «orientación persistente hacia el tener en vez del ser»). `[[virtud_civica]]` se declaró fantasma por error (ver la corrección del 7-dic al inicio): tiene tres enlaces vivos —dos en [[gobierno_limitado]] y uno en [[edmund_burke]]— y sigue pendiente de artículo o de retarget. **Artículo nuevo:** [[séptimo_mandamiento]] (`wiki/conceptos/séptimo_mandamiento.md`): el precepto «No robarás» (Ex 20,15), que faltaba entre las fichas de los mandamientos aunque ya existían `primer_mandamiento` a `décimo_mandamiento` salvo el segundo y este. Expone la definición del CEC §2401, el desarrollo doctrinal en torno al destino universal y la justicia conmutativa, y las perspectivas por fuente: CEC §2402-2455 (destino universal y propiedad, respeto de los bienes ajenos, reparación, personas y creación, vida económica y justicia social), CompDS nn. 171-184 (el destino universal como «primer principio de todo el ordenamiento ético-social»), SmTh II-II q.66 aa.2, 3, 4 y 7 (los dos aspectos de los bienes exteriores, la definición del hurto como «sustracción oculta de la cosa ajena» y la necesidad extrema), Denzinger D-1186–1188 (las tres proposiciones laxistas de Alejandro VII) y *Para Salvarte* de Loring (el precepto como defensa del derecho de propiedad). Resuelve sus tres enlaces entrantes ([[regla_de_oro]], el resumen del capítulo 19 de Loring y el de la tercera parte del CEC). **Huérfano sembrado:** `[[rapiña]]`, enlazado desde el artículo nuevo y ya existente en el detector, porque el Catecismo y Santo Tomás la distinguen expresamente del hurto y merece ficha propia; no se retargetea a [[hurto]], que la define pero no la desarrolla como concepto separado. **Verificación:** `verificar-citas.py --archivo wiki/conceptos/séptimo_mandamiento.md` → 0 sin respaldo (39 citas: 37 literales, 1 solo mayúsculas, 1 de título); frontmatter válido, `description` entre comillas y `## Referencias` última. `verificar-enlaces.py --nuevos` → nuevos 0, cerrados 15. **Detector:** 3.624 → **3.620** huérfanos únicos; ninguno de los cinco vuelve a aparecer. **Siguiente lote:** `tinieblas`, `orden_de_predicadores`, `hipocresia_religiosa`, `insaciabilidad` y `espiritualidad_cristiana` ya cerrado → sustituir este último por `entrega_total` o `union_sustancial` (3 referencias cada uno), comprobando antes las variantes `tinieblas_exteriores`, `dominicos`, `hipocresía`, `entrega` y `unión_hipostática`/`unión_alma-cuerpo`. `comunion_y_liberacion` (14) sigue intocable.
>
> **Actualización 2026-12-07 (lote 14 por frecuencia: 1 artículo + 4 retargets):** comprobados los cinco candidatos con y sin tilde. **Retargets con `aliases` en el canónico:** `[[voto_castidad]]` → [[voto_de_castidad|castidad]] (tres enlaces: uno en [[vida_monastica]] y dos en [[profesion_monastica]], que citan los capítulos de la Regla sobre la profesión); `[[voto_pobreza]]` → [[voto_de_pobreza|pobreza]] (los mismos tres enlaces); `[[diezmo]]` → [[diezmos|diezmo]] (tres enlaces: [[primicias]] y dos en [[feudalismo]]; la ficha trata el diezmo del AT, SmTh II-II q.87 y la condena de Wicleff, D-598); `[[sensus_fidelium]]` → [[sensus_fidei|sensus fidelium]] (tres enlaces en [[magisterio_ordinario_y_universal]], donde LG 12 designa con «sensus fidei» el mismo sentido sobrenatural del pueblo creyente); `[[diáspora]]` y su forma sin tilde `[[diaspora]]` → [[dispersión|diáspora]] (tres enlaces: el resumen 03 de *1 Pedro* y [[historia_de_israel]]; se retiró el autollenlace del «Ver también» de `dispersión`, cuya definición ya dice «La dispersión (diáspora)»). **Artículo nuevo:** [[santiago_el_menor]] (`wiki/personas/santiago_el_menor.md`): el apóstol llamado «el Menor» (Mc 15,40) para distinguirlo del hijo de Zebedeo, hijo de Alfeo y de «la otra María» (Mt 27,61; Jn 19,25), «hermano del Señor» (Gal 1,19) y una de las «columnas» (Gal 2,9), cabeza de la comunidad judeocristiana de Jerusalén (Hch 12,17; 15,13; 21,18) y mártir bajo Anán (JdN II cap. 17; LCh cap. 39). **Perspectivas:** CEC §1510-1511 (testigo apostólico de la unción de los enfermos), SmTh III q.28 a.6 y q.83, Denzinger D-96 y D-908, LCh caps. 10 y 39, Pitre (JRM cap. 5, Hegesipo por Eusebio: Santiago el Justo y Simón, hijos de Clopás, primeros obispos de Jerusalén) y JdN I cap. 2 / II cap. 17. Resuelve sus tres enlaces (dos del resumen 10 de JRM y uno de [[hermanos_de_jesús]], que lo recibe además en «Ver también»); al crearlo se retargetearon dos enlaces rotos preexistentes de [[hermanos_de_jesús]]: `concepción_virginal_de_jesús` → [[concepción_virginal]]. `[[ateismo_humanista]]` (3) y `[[devocion_a_maria]]` (3) se declararon fantasmas por error (ver la corrección del 7-dic al inicio): son huérfanos reales con enlaces vivos. Para la devoción el canónico es [[devoción_mariana]] (el enlace piped de *Don y Misterio* ya escribe «devoción mariana»), y sobre el ateísmo cubren en parte [[ateísmo]] y [[humanismo]]. **Verificación:** `verificar-citas.py --archivo wiki/personas/santiago_el_menor.md` → 0 sin respaldo (27 citas: 22 literales, 3 con elisión, 1 solo mayúsculas, 1 de título); frontmatter válido, `description` entre comillas y `## Referencias` última. `verificar-enlaces.py --nuevos` → nuevos 0, cerrados 11. **Detector:** 3.630 → **3.624** huérfanos únicos; ninguno de los cinco vuelve a aparecer y no se siembra ningún huérfano nuevo. **Siguiente lote:** `mandamiento_del_amor_al_projimo`, `espiritualidad_cristiana`, `consumismo`, `virtud_civica` y `septimo_mandamiento` (3 referencias cada uno), comprobando antes las variantes `mandamiento_del_amor`, `espiritualidad`, `consumo` y los mandamientos ya fichados; `comunion_y_liberacion` (14) sigue intocable.
>
> **Actualización 2026-12-07 (lote 13 por frecuencia: 2 artículos + 3 retargets):** comprobados los cinco candidatos con y sin tilde. **Retargets con `aliases` en el canónico:** `[[emmanuel]]` → [[dios_con_nosotros|Emmanuel]] (tres enlaces: [[isaías]], el resumen 30 de *Cristología* de Juan Pablo II y un autollenlace en la propia ficha, retirado; la ficha define «Dios con nosotros» como nombre del Niño de Isaías y añade `emmanuel`/`Emmanuel` a sus `aliases`); `[[angeles_caidos]]` (grafía del detector; en el cuerpo, `[[ángeles_caídos]]`) → [[demonios|ángeles caídos]] (tres enlaces: [[03_el_confiteor|Calvary and the Mass 03]], [[04_perdon_a_los_enemigos|The Cries of Jesus 04]] y un autollenlace en [[demonios]], retirado; la ficha define a los demonios como «ángeles caídos» y recibe ambas grafías en `aliases`); `[[integracion]]` se distribuye según el sentido: integración de los emigrantes → [[migrantes|integración]] (resumen de santa Francisca Javier Cabrini y [[derecho_a_no_emigrar]], cuya ficha trata la integración como condición del derecho a no emigrar) e integración psicológica → [[unidad_de_la_persona|integración]] (resumen 116/72 de la *Teología del Cuerpo*, donde la integración es la armonía sensibilidad-actividad del espíritu). **Artículos nuevos:** [[alfred_loisy]] (`wiki/personas/alfred_loisy.md`): el exegeta del modernismo que usó a Newman contra Newman —el artículo «Firmin» de 1898, *L'Évangile et l'Église* (1903), la separación entre desarrollo y corrupción del depósito, la reducción del dogma a experiencia religiosa cambiante, el Jesús apocalíptico y la condena de san Pío X (*Lamentabili*, *Pascendi*)—, con NDC cap. 5 y la *Historia de la Iglesia* de Rivero cap. 40; resuelve sus tres enlaces ([[william_ewart_gladstone]], [[liberalismo_religioso]] y el resumen de NDC). [[populorum_progressio]] (`wiki/documentos/populorum_progressio.md`): la encíclica de Pablo VI (1967) sobre el desarrollo de los pueblos —desarrollo integral y solidario, «el desarrollo es el nuevo nombre de la paz», el paso a condiciones de vida más humanas, el «humanismo pleno»—, con CompDS §§61, 82 y 98 y *Memoria e identidad* cap. 8; resuelve sus tres enlaces ([[pablo_vi]], [[pablo_iii]] y el resumen citado). **Verificación:** `verificar-citas.py --archivo` sale 0 sin respaldo en ambos (13 y 14 citas únicas); `verificar-enlaces.py --nuevos` → nuevos 0, cerrados 5; frontmatter válido, `description` entre comillas y `## Referencias` última. **Detector:** 3.635 → **3.630** huérfanos únicos; ninguno de los cinco vuelve a aparecer y no se siembra ningún huérfano nuevo (se retiró `[[sollicitudo_rei_socialis]]`, sin artículo, del «Ver también» de la ficha nueva). **Siguiente lote:** `santiago_el_menor`, `diaspora`, `voto_castidad`, `voto_pobreza` y `ateismo_humanista` (3 referencias cada uno; `comunion_y_liberacion`, 14, sigue intocable).
>
> **Actualización 2026-12-07 (lote 12 por frecuencia: 2 artículos + 3 retargets):** comprobados los cinco candidatos con y sin tilde —el detector normaliza y muestra la forma sin acento, pero en el cuerpo estaban escritos `[[conversión_pastoral]]`, `[[libertad_de_expresión]]` y `[[disciplina_monástica]]`—. **Retargets con `aliases` en el canónico:** `[[conversión_pastoral]]` → [[conversión_misionera|conversión pastoral]] (tres enlaces: el resumen del Comunicado Capitular 2020 y dos en [[mundanidad_espiritual]]; la ficha describe la renovación eclesial que «supera una pastoral de mera conservación» y cita EG 24, que es la «conversión pastoral y misionera» de EG 25-27); `[[disciplina_monástica]]` → [[regla_de_san_benito|disciplina monástica]] (tres enlaces: [[lectura_en_la_mesa]], [[trabajo_en_el_campo]] y [[trabajo_en_viaje]], artículos que citan capítulos de la RB; la ficha de la Regla describe precisamente su disciplina y penitencias); `[[responsabilidad_pastoral]]` → [[cuidado_pastoral|responsabilidad pastoral]] (tres enlaces: uno en [[abad]] y dos en [[cualidades_del_abad]]; el cuidado pastoral define los deberes del pastor ordenados al bien espiritual de los fieles, y el matiz de rendición de cuentas queda desarrollado en `abad` § «Responsabilidad pastoral y juicio», RB 2, 6-7 y 30-40). **Artículos nuevos:** [[cristianos_de_oriente]] (`wiki/conceptos/cristianos_de_oriente.md`; no se cubre con [[iglesias_orientales]], que es eclesiología conciliar sobre las Iglesias particulares, ni con [[cisma_de_oriente]]): EAC-21 (Brenden Thompson, «Peripheries: A Vision of Hope in a Fragile Democracy») para las raíces apostólicas (Tomás, Addai y Mari), la caída del 20 % al 4 % en Oriente Medio y de más de un millón a menos de 200.000 en Irak, el refugio de 13.000 familias en la catedral de San José en 2014, la reconstrucción (hospital, escuelas, universidad de Erbil) y la opresión posterior al ISIS, con catorce citas literales; resuelve los tres enlaces entrantes ([[bashar_matta_warda]] y dos en [[imperio_bizantino]]). [[libertad_de_expresión]] (`wiki/conceptos/libertad_de_expresión.md`; distinta de [[libertad_de_prensa]] —oficio informativo—, del [[derecho_a_la_información]] —buscar y recibir información veraz— y de [[libertad_de_conciencia]] —fuero interior—): Sheen, *Life Is Worth Living* cap. «Tolerance» (el límite interno: usar la libertad para destruirla; Holmes y el fuego en el teatro), E&C-10 (Benedicto XVI, «Freedom opposed to truth is not freedom»; Kierkegaard; la autocensura) y E&C-8 (la sátira presupone un fondo de verdad), con trece citas literales; resuelve los tres enlaces entrantes ([[derecho_a_la_información]], [[censura_eclesiástica]] y el resumen 18 de *Life Is Worth Living*). **Verificación:** `verificar-citas.py --archivo` sale 0 sin respaldo en ambos (15 y 16 citas únicas, todas literales o de título); `verificar-enlaces.py --nuevos` → nuevos 0, cerrados 5; frontmatter válido, `description` entre comillas (156 y 145 caracteres) y `## Referencias` última. **Detector:** 3.640 → **3.635** huérfanos únicos; ninguno de los cinco vuelve a aparecer y no se siembra ningún huérfano nuevo. **Siguiente lote:** `alfred_loisy`, `emmanuel`, `angeles_caidos`, `populorum_progressio` e `integracion` (3 referencias cada uno; `comunion_y_liberacion`, 14, sigue intocable).
>
> **Actualización 2026-12-06 (barrido de variantes: corrección del medidor + 19 cierres de bajo riesgo):** antes del lote 12 se agruparon los huérfanos por forma normalizada y similitud de escritura (`scripts/proponer_variantes.py`; informe revisable en [[variantes]]). **Corrección del detector:** los enlaces de tabla con pipe escapado (`[[destino\|texto]]`) se contaban como destinos terminados en barra —294 enlaces, 157 destinos que no existían—; ahora el pipe escapado se trata como separador, de modo que el recuento baja de 3.816 a **3.659** sin tocar contenido. **Cierres aplicados (19 destinos, 30 enlaces, 42 archivos):** por `aliases` declarado en el canónico —`[[misterio_del_mal]]`→[[mysterium_iniquitatis]], `[[san_mateo_apostol]]`→[[san_mateo]], `[[alfonso_maria_de_ligorio]]`→[[san_alfonso_maría_de_ligorio]], `[[catequesis_mistagogica]]`→[[mistagogía]]—; por `title` —`[[napoleon_bonaparte]]`→[[napoleón]], `[[estatutos_del_movimiento_regnum_christi]]`→[[estatutos_regnum_christi]], `[[desarrollo_de_la_doctrina]]`→[[desarrollo_doctrinal]], `[[pascendi_dominici_gregis]]`→[[pascendi]]—; por puntuación —`[[simbolo_niceno_constantinopolitano]]`, `[[visita_apostolica_2009-2010]]`, `[[perfeccion-cristiana]]`, `[[pureza-de-corazon]]`, `[[libertad-cristiana]]`, `[[temor-de-dios]]`, `[[pecado-original]]`, `[[ciencia-espiritual]]`, `[[per_corso]]`, `[[viacrucis]]` y `[[nt_wright]]`—. Cada canónico recibe la grafía antigua en `aliases`. **Excluidos a propósito:** `[[comunion_y_liberacion]]` (14) y los polisémicos `[[pastoral]]` y `[[anamnesis]]`, que quedan en la tabla de revisión. **Pendiente de revisión humana:** 732 destinos con similitud ≥ 0,80 frente a un artículo (la señal mecánica no decide: `sacramento_de_la_redencion` no es `sacramento_de_la_creacion`) y 9 grupos de variantes entre huérfanos (`laudato_si`/`laudato_si'`, `metodo_historico-critico`/`metodo_historico_critico`, `gentil`/`gentiles`, `don_de_curacion`/`don_de_curaciones`, `espiritualidadignaciana`/`espiritualidad_ignaciana`, `disciplina_monastica`/`disciplina-monastica`, `division`/`divisiones`, `lectura`/`lecturas`, `consulta`/`consultas`), con ratio, referencias y archivos en `wiki/auditoría/variantes.md`. **Detector:** 3.659 → **3.640** huérfanos únicos. **Siguiente lote:** `conversion_pastoral`, `cristianos_de_oriente`, `libertad_de_expresion`, `disciplina_monastica` y `responsabilidad_pastoral`.

> **Actualización 2026-12-06 (lote 11 por frecuencia: 3 artículos + 2 retargets):** comprobados los cinco candidatos con y sin tilde —el detector muestra la forma normalizada, y aquí `escatología_bíblica` era en realidad `[[escatología_bíblica]]`, no `[[escatología]]`—. **Artículos nuevos:** [[problema]] (`wiki/conceptos/problema.md`; no había variante: [[duda]] lo distingue pero no lo define, y [[crisis]] lo presupone), desde REG cap. «Risposte cristiane ai problemi dei giovani» —la vida como movimiento, el problema como conocimiento de la reacción ante el ambiente, los cuatro problemas fundamentales y la dinámica del interés— e IRE cap. «Crisi e dialogo» —problema frente a duda, la tradición que debe «entrare in crisi» y la crisis como toma de conciencia—, con diez citas cotejadas literalmente; seis enlaces entrantes resueltos (el resumen de REG 13, [[duda]], [[crisis]] y los resúmenes de IRE). [[significado_virginal]] (`wiki/conceptos/significado_virginal.md`; no se cubre con [[significado_nupcial_del_cuerpo]], que lo menciona en su punto escatológico sin desarrollarlo): TOB nn. 67, 68, 75 y 84 —las palabras de Cristo sobre la resurrección, la espiritualización y divinización del cuerpo, la virginidad como «cumplimiento escatológico del significado «esponsalicio» del cuerpo», la permanencia de la masculinidad y feminidad en el cuerpo glorioso y la continencia «por el reino de los cielos» como signo anticipado—, con doce citas literales; resuelve los tres enlaces entrantes (resumen 111 de TOB, [[espiritualización]] y [[significado_nupcial_del_cuerpo]]). [[separación_de_poderes]] (`wiki/conceptos/separación_de_poderes.md`; distinto de [[gobierno_limitado]] —límites materiales del poder— y de [[gobierno_representativo]] —representación y gobierno mixto—, que lo citaban sin definirlo): EAC-21 (Arnn: los poderes no están separados en Dios y sí deben estarlo entre los hombres; las tres ramas iguales y la representación; Madison y el *Federalista* 51; Barron: el poder supremo no pertenece a ninguna forma de gobierno humano) y CEC §1901, §1904 y §1922, con diecinueve citas literales; resuelve los cuatro enlaces entrantes, incluido el de [[teología_política]], donde además se corrigió un corchete mal cerrado (`[[gobierno_representativo], [separación_de_poderes]]`). **Retargets con `aliases` en el canónico:** `[[escatología_bíblica]]` → [[escatología|escatología bíblica]] (dos enlaces: resumen 111 de TOB y resumen 11 de *E&C* 11; el de [[espiritualización]] se reapuntó igual); `[[teología_sacramental]]` → [[perspectiva_sacramental|teología sacramental]] (dos enlaces en la propia ficha, retirados por ser autoenlaces, y uno en el resumen 06 de *E&C* 13; [[perspectiva_sacramental]] es la ficha que define la disciplina como «teología sacramental general»). **Detector:** 3.821 → **3.816** huérfanos únicos (−3 artículos, −2 destinos). Ninguno de los cinco vuelve a aparecer y no se siembra ningún huérfano nuevo. **Siguiente lote:** `conversion_pastoral`, `cristianos_de_oriente`, `libertad_de_expresion`, `disciplina_monastica` y `responsabilidad_pastoral` (3 referencias cada uno; `comunion_y_liberacion`, 14, sigue intocable).

> **Actualización 2026-12-06 (lote 10 por frecuencia: 4 retargets + 1 artículo):** comprobados los cinco candidatos; cuatro eran variantes cubiertas y uno necesitaba ficha. **Retargets con `aliases` en el canónico:** `[[misión_ad_gentes]]` → [[misiones|misión ad gentes]] (tres enlaces: documento conclusivo de Aparecida, [[mandato_misionero]] y el resumen de *Ecclesia in America* 9; [[misiones]] define justamente la actividad «en pueblos o grupos en los que aún no está enraizada», CIC c. 786); `[[maternidad_espiritual_de_maría]]` → [[maternidad_espiritual|maternidad espiritual de María]] (tres enlaces: dos en [[palabras_de_cristo_en_la_cruz]] y uno en el resumen de *Redemptoris Mater* 3); `[[confesión_judicial]]` → [[pruebas_canónicas|confesión judicial]] (tres enlaces: los dos del resumen del Código, libro VII, y el que era **autoenlace** en el «Ver también» de `pruebas_canónicas.md`, retirado como tal porque ese artículo ya la define con cc. 1535-1536 y la distingue de la extrajudicial); `[[maría_desatanudos]]` → [[devoción_mariana|María Desatanudos]] (tres enlaces: [[comunión_de_los_santos]], [[intercesión_de_los_santos]] y el resumen de *E&C* 23: es una advocación concreta, no un concepto propio, y el raw sólo la menciona en dos listas de imágenes e invocaciones). **Artículo nuevo:** [[colonización]] (`wiki/conceptos/colonización.md`; no había variante: [[patronato_regio]] trata la concesión y [[iglesia_en_america_latina]] la historia general, pero no el hecho y su juicio): se desarrolla desde MI cap. 17 —la colonización como injerto de «algo nuevo» en el tronco precedente, su sombra sobre la epopeya evangelizadora, la «expropiación» de tierras y patrimonio espiritual, el deber de reconocer fallos y reparar, y su lugar en «la historia de Europa y del espíritu europeo»— y desde HI cap. 30 —los veinticinco años de la conquista, la «conquista de seducción», el título misional y el fin de la encomienda en 1718—, con distinciones frente a evangelización y conquista. Sus quince citas se cotejaron literalmente en el raw. **Detector:** 3.826 → **3.821** huérfanos únicos (−4 retargets, −1 artículo); ningún enlace saliente sin resolver. **Siguiente lote:** `problema`, `significado_virginal`, `escatologia_biblica`, `teologia_sacramental` y `separacion_de_poderes`, excluido `[[comunion_y_liberacion]]` (14).

> **Actualización 2026-12-06 (cierre de los cuatro enlaces rotos anotados en el lote 9):** los cuatro que la entrada siguiente dejó registrados sin tocar quedan cerrados por retarget, con `aliases` añadidos al canónico para que la grafía antigua siga encontrándose: `[[desarrollo_psicológico]]` → [[madurez|desarrollo psicológico]] (tres enlaces: `apego.md` y dos en el resumen 19 de *Living the Truth in Love*; no hay artículo propio para las etapas del desarrollo psicológico y su tratamiento está en [[madurez]], que lo estudia como camino hacia «la edad adulta de la libertad moral y espiritual»; queda anotado como candidato a artículo propio bajo el protocolo de conceptos de origen empírico); `[[curación]]` → [[sanación|curación]] (tres enlaces: el «Ver también» de [[sanación_interior]] y los resúmenes 12 del CEC y 45 de *Lenten Gospel Reflections*; [[sanación]] define «la acción divina mediante la cual Dios restaura la salud corporal, psíquica o espiritual»); `[[teofanía_bautismo]]` → [[teofanía|teofanía del bautismo]] (dos enlaces en [[bautismo_de_jesús]]; [[teofanía]] ya distingue la «teofanía trinitaria» del Bautismo y la Transfiguración); `[[renuncia_al_matrimonio]]` → [[celibato_por_el_reino|renuncia al matrimonio]] (resumen 122 de TOB: el artículo define el estado de quienes «renuncian libremente al matrimonio» por el Reino). **Detector:** 3.830 → **3.826** huérfanos únicos (−4 destinos). No se siembra ninguno. **Siguen rotos, ajenos a este cierre:** `[[manifestaciones_de_dios]]` en `teofanía.md`, `[[trauma]]` en el resumen 19 de LTL y los catorce términos sin artículo del resumen 122 de TOB (`[[superioridad]]`, `[[verdad_integral]]`, `[[soledad_por_dios]]`, `[[salida_del_círculo_del_bien]]`…), que son giros del original polaco de Juan Pablo II.

> **Actualización 2026-12-06 (lote 9 por frecuencia: 4 retargets + 1 artículo):** cerrados los cinco candidatos tras comprobar variante canónica en cada caso; cuatro no necesitaban artículo y uno sí. **Retargets (con `aliases` añadidos al canónico para que la grafía antigua siga resolviendo):** `[[satisfaccion_vicaria]]` → [[satisfacción|satisfacción vicaria]] —el artículo ya desarrolla el tema en SmTh III q.48 a.2 («Satisfacción vicaria de Cristo»), q.49 a.3-4 y Suppl. q.12-15, y menciona la expresión en su propia definición; los tres enlaces venían de `redencíon.md` y `sacrificio_expiatorio.md` (dos)—; `[[renuncia]]` → [[renuncia_y_seguimiento|renuncia]] —su definición es precisamente «la renuncia es condición del seguimiento de Cristo», con el desprendimiento de bienes, afectos y la propia vida y los consejos evangélicos; los tres enlaces venían de `seguir.md` y de los resúmenes 34 y 74 de CrSJP y TOB—; `[[herida_emocional]]` → [[sanación_interior|herida emocional]] —ese artículo define su objeto como «curación de heridas emocionales, traumas y memorias profundas», de modo que la herida y su sanación se tratan en la misma ficha; se conserva el texto visible con enlace piped en `apego.md` y `bob_schuchts.md` (tres enlaces, uno de ellos duplicado que se colapsó)—; `[[bautismo_de_cristo]]` → [[bautismo_de_jesús|bautismo de Cristo]] —es la misma teofanía del Jordán, ya tratada como acontecimiento que inaugura la vida pública; tres enlaces en `filiacion_divina_de_cristo.md` y `vida_publica_de_cristo.md`. **Artículo nuevo:** [[patronato_regio]] (`wiki/conceptos/patronato_regio.md`; no se cubría con [[regalismo]], que estudia la doctrina del control regio sobre la Iglesia, ni con [[iglesia_en_america_latina]], que lo resume en un párrafo: HI cap. 30 para la bula *Universalis Ecclesiae* de Julio II y el contenido del patronato —diezmos, diócesis, nombramientos, misiones, templos—, la *Inter Coetera* de 1493 y la *Sublimis Deus* de 1537, el juicio de Van der Essen y el balance de los gastos asumidos por la Corona; SmTh II-II q.100 a.4 para distinguir el *ius patronatus* canónico del patronato regio; *Sílabo* de Pío IX (1864), props. 50 (D-1750) y 53 (D-1753), contra la pretensión estatal de presentar obispos «por sí misma»; HI cap. 40 para los «investiduras y patronatos» entre los errores por los que Juan Pablo II pidió perdón en 2000). **Enlaces entrantes:** los cuatro artículos que ya lo citaban ([[regalismo]] —donde la mención pasó de texto plano a enlace—, [[absolutismo_regalismo]], [[golpe_de_estado]] e [[iglesia_en_america_latina]]) resuelven ahora al artículo nuevo, que no queda isla. **Verificación:** frontmatter YAML válido, `description` entre comillas, `## Referencias` última, y todos los enlaces salientes resuelven a canónicos; se retiró antes de cerrar un `[[conquista_de_américa]]` inexistente. **Enlaces rotos preexistentes detectados al verificar (fuera de este lote, sin tocar):** `[[desarrollo_psicológico]]` en `apego.md`, `[[curación]]` en `sanación_interior.md`, `[[teofanía_bautismo]]` en `bautismo_de_jesús.md` y `[[renuncia_al_matrimonio]]` en el resumen 122 de TOB (por eso el enlace de TOB 119 se reapuntó a [[renuncia_y_seguimiento]] y no a ese nombre). **Revisión posterior (6-dic, contra el raw):** se cotejaron las trece citas del artículo con HI caps. 30 y 40, SmTh II-II q.100 a.4 y el Denzinger; las trece son literales. Se recortaron las afirmaciones no respaldadas: el derecho de patronato canónico como derecho «de fundadores y familias» (el texto sólo dice que se ordena a presentar clérigos y se traspasa con la villa), la fórmula «delegación histórica y revocable», el «balance» final sobre la evangelización continental («con medios que ninguna otra potencia de la época habría aportado», «durante siglos»), las «bulas alejandrinas», el detalle de las «tensiones constantes entre obispos y virreyes» y la atribución a «algunos autores» del golpe de estado eclesiástico, se corrigió el nombre de la colección («*Sílabo*», como lo titula el Denzinger, no *Syllabus*) y se dató (8-XII-1864) con su número de proposición. **Detector:** 3.835 → **3.830 huérfanos únicos** (−4 por los retargets, −1 por el artículo); ninguno de los cinco vuelve a aparecer y no se siembra ningún huérfano nuevo. **Siguiente lote:** los siguientes por frecuencia, excluido `[[comunion_y_liberacion]]` (14), que sigue sin tocar por decisión del lote 12.

> **Actualización 2026-12-06 (lote 8 por frecuencia: 5 artículos + 6 retargets):** cerrados los candidatos de 3 referencias tras comprobar variante canónica en cada caso. **Retargets (no artículo), con `aliases` añadidos al canónico para que la grafía antigua siga resolviendo:** `[[robo]]` → [[hurto|robo]] —el Catecismo usa «robo» como término general (CEC §2408), y de paso se corrigió en `hurto.md` la atribución del bloque CEC, que citaba como §2408/§2409/§2456 textos que no les corresponden—; `[[abrahán]]` → [[abraham|Abrahán]]; `[[calcedonia]]` → [[concilio_de_calcedonia|Calcedonia]]; `[[glotonería]]` → [[gula|glotonería]]; `[[alma_humana]]` → [[alma|alma humana]]; `[[santidad_inicial_(respuesta)]]` → [[santidad_inicial|santidad inicial (respuesta)]]. **Artículos nuevos:** [[temeridad]] (`wiki/conceptos/temeridad.md`; no se cubría con [[audacia]] ni con [[cobardía]], que la mencionaban de pasada: SmTh II-II q.53 a.3 ad 2 —precipitación por desprecio de la regla directiva, raíz de soberbia— y q.127, TPCr n.433 y n.108 —nota de temeridad como censura teológica—, CEC §1806 por contraste, Loring *Para Salvarte* «Confesión»); [[saduceos]] (`wiki/conceptos/saduceos.md`; [[fariseos]] no los trata: CEC §535 y §993, VocTeoBib «ley», «rey», «maná» y «fariseos», SmTh I q.50, *Teología del Cuerpo* catequesis 64 nota 2 y 65, *Jesus de Nazaret I* prólogo, CyF cap. VII con su analogía *sola Scriptura* marcada como polémica del autor); [[hostia]] (`wiki/conceptos/hostia.md`; [[presencia_real]] y [[transubstanciación]] tratan el misterio, no el término litúrgico: CEC §1378, §1566, §1992 y §2031, *Sacrosanctum Concilium* 48, SmTh III q.75 a.2 —latría y disciplina eucarística—, Toth *Eucaristía, misterio de amor* cap. 1, IGMR sobre elevación y distribución); [[dad_al_cesar]] (`wiki/conceptos/dad_al_cesar.md`; no existía: CEC §450 y §2242, VocTeoBib «iglesia», «autoridad», «celo» y «rey», Sheen *Life of Christ* cap. 24 —parafraseado, no citado—, *Teología del Cuerpo* catequesis 64); [[legalismo]] (`wiki/conceptos/legalismo.md`; [[fariseísmo]] trataba el espíritu y no la categoría moral: CEC §578 y §1961, VocTeoBib «ley» y «fariseos», Pinckaers *Las fuentes de la moral cristiana* caps. VI, XI y XII, Castellani CyF cap. VII). **Verificación de citas:** todas las transcripciones se cotejaron en `raw/`; se corrigieron dos atribuciones antes de cerrar —el texto de la latría y de la hostia consagrada está en SmTh III q.75 **a.2**, no a.4, y la «nota de temeridad» de Royo Marín es el n.108, no el 334 (que era el número de línea)—. Los cinco llevan frontmatter válido, `description` entre comillas, las secciones requeridas y `## Referencias` última. **Sin huérfanos nuevos:** todos los enlaces salientes resuelven a canónicos. **Detector:** 3.846 → **3.835 huérfanos únicos** (−5 por los artículos y −6 por los retargets). **Siguiente lote:** `satisfaccion_vicaria`, `renuncia`, `patronato_regio`, `herida_emocional` y `bautismo_de_cristo`.

> **Actualización 2026-12-05 (sexto lote por frecuencia: 5 artículos nuevos):** cerrados los cinco candidatos que habían quedado reservados o descartados por falta de comprobación. Ninguno tenía variante canónica y los cinco se crean sin duplicar. `[[emoción]]` (4): no se cubre con [[emociones_y_fe]] (relación fe-sentimiento) ni con [[afectividad]] (dimensión de la persona); en la Teología del Cuerpo (catequesis 125) designa la reacción ante la persona en su totalidad, distinta de la «excitación» corpórea, y se cruza con CEC §1762-1775 y con Giussani (*Realta e giovinezza*, «Perché il cuore viva»: emoción como «reacción sin motivo adecuado», frente al sentimiento estable). `wiki/conceptos/emoción.md`. `[[diferencia_sexual]]` (4): no se cubre con [[complementariedad]] (mutuo completamiento) ni con [[identidad_sexual]] (aceptación personal); es el dato originario —«ontológica antes que fisiológica»— que la obra *Building a Culture* (BCF) desarrolla como signo creatural y llamada a la comunión, con reciprocidad asimétrica y referencia al «tercero», el hijo, más CEC §369 y §2331-2335. `wiki/conceptos/diferencia_sexual.md`. `[[discernimiento_de_pensamientos]]` (4): término casianense distinto de [[discernimiento_de_espíritus]] (carisma, TPCr n.759); se desarrolla la práctica ascética de manifestar los pensamientos al anciano (Colaciones I, conferencia II del abad Moisés, caps. I-XXVI: humildad, Serapión, Herón, la «senda real»). `wiki/conceptos/discernimiento_de_pensamientos.md`. `[[psicología]]` (4): disciplina de contorno amplio, tratada con **aviso de método** y `## Juicio antropológico y moral` sobre el modelo de [[proyección]]; expone el nivel descriptivo (CEC §1673, §1735), el interpretativo-normativo (psicologismo y sustitución terapéutica: de Lubac, *Paradoxes of Faith*, cap. «Man»; Sheen, *Life Is Worth Living*, cap. 31) y el teológico (CEC §2563; Tóth, *Formación religiosa de jóvenes*, cap. 7). `wiki/conceptos/psicología.md`. `[[epíclesis]]` (3): no tenía artículo; se desarrolla desde CEC §1105-1109 y §1353 (doble objeto: los dones y los fieles), con las instancias sacramentales (§699, §1238, §1300, §1519, §1624), la raíz de Elías (§2583) y los textos de *Ecclesia de Eucharistia* 17 y 23 intercalados en *Eucaristía, misterio de amor*, más la rúbrica de la GLit n.130. `wiki/conceptos/epíclesis.md`. **Cierre adicional por retarget:** `[[semillas_del_verbo]]` (3 enlaces vivos) es variante de [[semina_verbi|Semina Verbi]]; se reapuntan los tres con alias y se añade `semillas_del_verbo` a los `aliases` del artículo canónico, con lo que desaparece el huérfano. `[[comunion_y_liberacion]]` (14) sigue **sin tocar**, como está decidido desde el lote 12. **Detector:** 3.856 → **3.850 huérfanos únicos** (−5 por los artículos, −1 por el retarget); ninguno de los seis vuelve a aparecer y no se siembra ningún huérfano nuevo (todos los enlaces salientes resuelven a canónicos; `anámnesis` se dejó como texto plano porque es alias de [[memorial]]).

> **Actualización 2026-12-05 (quinto lote por frecuencia: 3 artículos nuevos):** cerrados los tres candidatos que quedaban del grupo de protección de menores y formación legionaria. **Artículos nuevos**, ninguno con variante canónica ni con contenido suficiente en los artículos vecinos: `[[obligación_de_denuncia]]` (4) no se cubre con [[notitia_criminis]] —esa trata de la recepción de la noticia, no del deber de informar— y los cuatro enlaces vienen de las tres normas de protección (Motu proprio, Guía y Ley); se crea `wiki/conceptos/obligación_de_denuncia.md` con la cita literal del art. 2 VELM («obbligati a presentare, senza ritardo, denuncia al promotore di giustizia»), de la Guía F.1 y F.3, y de la Ley art. 3 §§1-4 (obligación del público oficial, sanción por omisión, facultad de cualquier otra persona y notificación al Ordinario), más las distinciones frente a la *notitia criminis*, el sigilo sacramental y la denuncia civil. `[[audición_del_menor]]` (4) es un instituto procesal propio —no el [[menor]] ni la [[protección_de_menores]]—: la Ley art. 5 (a-b) y art. 7 (a-c) fijan el acompañamiento por abogado y adulto de confianza, el psicólogo obligatorio para los menores de catorce años y la declaración por videoconferencia o vidrio espejo, y la Guía F.1 reconoce el derecho de la víctima «ad essere accolti, ascoltati e accompagnati»; se crea `wiki/conceptos/audición_del_menor.md`. `[[prácticas_apostólicas]]` (4) es una etapa de la [[formación_cristiana]] distinta del [[apostolado]]: las Constituciones LC 2020 (cap. 10) la dan «finalidad formativa» con acompañamiento garantizado y posible interrupción por el superior mayor, CvV §537 pide «los criterios y principios apostólicos» asimilados y Sapientia Christi la sitúa como «etapa de entrenamiento apostólico»; se crea `wiki/conceptos/prácticas_apostólicas.md`. **Descartado por ahora:** `[[diferencia_sexual]]` (4), pendiente de comprobar [[complementariedad]]; `[[discernimiento_de_pensamientos]]` (4), término casianense distinto de [[discernimiento_de_espíritus]]; y `[[psicología]]` (4), disciplina demasiado amplia para cerrarla con un retarget. `[[comunion_y_liberacion]]` (14) sigue **sin tocar**. **Detector:** 3.859 → **3.856 huérfanos únicos**.

> **Actualización 2026-12-05 (cuarto lote por frecuencia: 4 retargets + 1 artículo):** cerrados los cinco candidatos siguientes, todos con variante canónica menos uno. `[[asentimiento]]` (4) es **variante**: las referencias dicen literalmente «el asentimiento real como transformación de la fe» y «la distinción entre asentimiento real y notional», y el artículo [[asentimiento_real_y_notional]] existe desde el 30-nov; se retargetean las cuatro (dos en `Evangelization and culture - 7` y dos en su gemelo `- 7_capitulos`). `[[providence]]` (4) es la forma inglesa de [[providencia_divina]]: tres de las referencias aparecen como doble enlace «[[providence]] / [[providencia_divina]]» en los retratos de Sicari, de modo que se elimina el duplicado y queda el enlace único; la cuarta, aislada, se reapunta con alias. `[[niñez_espiritual]]` (4) es **variante** de [[infancia_espiritual]] (2026-06-19), que ya trata la simplicidad, el asombro y la receptividad del niño ante Dios; cuatro referencias en E&C-12 y *Jesús de Nazaret II* se reapuntan con alias. `[[clausura_religiosa]]` (4) es **variante** de [[clausura]], que desarrolla las casas religiosas y el c. 667 §1 citado por las Constituciones LC; se reapuntan las cuatro (cap. 4 y normas complementarias). **Artículo nuevo:** `[[banquete_eucarístico]]` (4) no tenía variante —[[eucaristía]] lo trata de pasada y no hay `banquete`— y los cuatro enlaces vienen del libro de Barron, cuyo capítulo primero desarrolla precisamente ese tema; se crea `wiki/conceptos/banquete_eucarístico.md` con CEC §1323, §1329, §§1334-1335, §1340, §1344, §1382, §1390 y §1402, más el capítulo de Barron (comidas del AT, Pascua como recuperación del Edén, Is 25,6, Leví y la multiplicación, Cena, y su crítica al acento unilateral en la mesa tras el Vaticano II). **Descartados por ahora:** `[[obligación_de_denuncia]]` (4), que no se cubre con [[notitia_criminis]] —esa trata de la recepción de la noticia, no del deber de denunciar—; `[[audición_del_menor]]` (4), instituto procesal sin artículo propio; `[[prácticas_apostólicas]]` (4), etapa formativa legionaria que pide artículo propio; `[[diferencia_sexual]]` (4), pendiente de comprobar [[complementariedad]]; `[[discernimiento_de_pensamientos]]` (4), término casianense distinto de [[discernimiento_de_espíritus]]; y `[[psicología]]` (4), disciplina de contorno demasiado amplio para cerrarla con un retarget. `[[comunion_y_liberacion]]` (14) sigue **sin tocar**, como está decidido desde el lote 12. **Detector:** 3.864 → **3.859 huérfanos únicos**; el artículo nuevo no siembra huérfanos.

> **Actualización 2026-12-05 (tercer lote por frecuencia: 2 retargets + 2 fichas + 2 documentos):** cerrados los cinco candidatos tras comprobar variante canónica en cada caso. `[[privatio_boni]]` (6) es **variante canónica** de [[mal]]: ese artículo define el mal en su primera línea como «la privación del bien que debe poseerse (*privatio boni*)» y desarrolla Iª q.48 a.1; se retargetean sus seis referencias con alias —Catalina de Siena, la ficha de Jung y el resumen de la Summa— y en la lista de conceptos de la Summa queda `[[mal]] (*privatio boni*)` para no enlazar dos veces el mismo artículo. `[[proyeccion]]` (5) aparece escrito con tilde en las cinco referencias (`[[proyección]]`): **no tenía variante** —[[sombra]] trata la sombra **bíblica**, no la junguiana— y se crea `wiki/conceptos/proyección.md`, con aviso de método, distinción de los tres niveles (descripción clínica, deducciones culturales, juicio católico) y sección `## Juicio antropológico y moral` desde CEC §2477-2478; separa expresamente proyección de juicio temerario y de calumnia, y advierte contra el uso del término como argumento polémico. `[[percorso]]` (4) no es un concepto sino el nombre de la serie de Giussani: se crea `wiki/documentos/percorso.md` (`type: Documento`) con el itinerario de los tres primeros volúmenes, la tabla de los volúmenes documentados (1, 2, 3, 5 y 6) y la declaración de que el volumen 4 no está estudiado en el vault, sin inventar su título. `[[p_escribano]]` (4) es persona sin ficha: se crea `wiki/personas/p_escribano.md` sobre el patrón de `p_arumí` (LC-2015 cap. 13, §§33-63; homilía ante su tumba en Santiago de Chile, 2-XI-2009; AntDp-2015, homilía del cardenal De Paolis), con la precisión de que las fuentes nombran juntos a Escribano y Arumí como «los dos primeros sacerdotes legionarios». `[[christifideles_laici]]` (4) es la exhortación apostólica postsinodal de Juan Pablo II (30-XII-1988): se crea `wiki/documentos/christifideles_laici.md` con los puntos efectivamente citados en el vault (nn. 16, 20, 24, 29-30, 30/34/59-60 y 51) y la tabla de sus lugares de cita, en lugar de describir capítulos no verificados. **Ninguno siembra huérfanos:** todos los wikilinks de los cuatro artículos resuelven a canónicos existentes. **Detector:** 3.869 → **3.864 huérfanos únicos**. **Corrección previa:** véase la nota siguiente, que deshace la atribución de `pablo_apostol` y `apelacion_al_papa` a las tablas de auditoría.

> **Actualización 2026-12-05 (corrección del lote anterior: `pablo_apostol` y `apelacion_al_papa` no eran fantasmas):** la nota de abajo los daba por huérfanos sin referencias vivas «solo en las tablas de auditoría», y eso era **falso**. Una búsqueda insensible a mayúsculas y a acentos en `wiki/` encuentra cuatro enlaces reales `[[Pablo_apóstol|Pablo]]` en los resúmenes de *The Rites and Wrongs of Liturgy* (principios I, III, VII y IX) y cuatro `[[apelación_al_papa]]` en los resúmenes del Denzinger (san Julio I, D-57a; Concilio de Sárdica, D-59 ss.). El detector **nunca leyó `wiki/auditoría/`**: sus tablas aportan 0 al recuento, de modo que excluir esa carpeta no habría movido la cifra; el error estaba en la comprobación, hecha sobre la grafía normalizada y no sobre las variantes con mayúscula o con tilde. **Cierre por retarget, no por artículo:** `[[Pablo_apóstol|Pablo]]` → [[san_pablo|Pablo]] (ficha de persona existente) y `[[apelación_al_papa]]` → [[apelación_canónica|apelación al papa]] (concepto existente), conservando el texto visible en los ocho enlaces; no se sembró ningún huérfano. **Detector:** además de lo anterior, `detectar_huerfanos.py` excluye ahora `wiki/auditoría/` de forma explícita y en los dos caminos de escaneo (constante `EXCLUDED_DIRS` aplicada también al modo `--fuente`), para que `--fuente wiki` o `--fuente .` tampoco cuenten las tablas del registro. **Medición:** 3.871 → **3.869 huérfanos únicos**.

> **Actualización 2026-12-05 (segundo lote por frecuencia: 2 fichas de persona + 1 concepto + 1 retarget):** cerrados cuatro de los cinco candidatos tras comprobar variante canónica en cada caso. `[[jung]]` (5) **no tenía variante**: se crea la ficha `wiki/personas/carl_gustav_jung.md` (psicología analítica, sombra, individuación, *Respuesta a Job*, diálogo con Victor White) y se retargetean sus cinco referencias a [[carl_gustav_jung|Jung]] en la persona de Catalina, el documento y los resúmenes de SCS y en *Life Is Worth Living*; la ficha distingue expresamente sombra de pecado, individuación de santidad, inconsciente de alma y arquetipo de dogma, y advierte de que Jung no es autor magisterial. `[[samuel]]` (4) tampoco la tenía: se crea `wiki/personas/samuel.md` (1 Sm 1-16 y 25-28, CEC §2578 y §489), con lo que el enlace de [[saúl]] y [[jueces]] resuelve sin retarget. `[[oracion_continua]]` (4) **no se retargetea** a [[oracion_perseverante]]: ese artículo la trata sólo como término vecino y su propia sección de distinciones separa ambas nociones (constancia en los tiempos frente a hábito de unión), de modo que se crea `wiki/conceptos/oración_continua.md` con CEC §2668, §2698 y §2742 y la Conferencia IX de Casiano (abad Isaac), más el testimonio de san Charbel. `[[in_statu_missionis]]` (4) es **variante**: [[iglesia_misionera]] ya cita literalmente «*in statu missionis*» [MI, cap. 19], y se retargetean sus dos referencias con alias. `[[apelacion_al_papa]]` (4) es **huérfano fantasma**, como `pablo_apostol`: no tiene referencias vivas fuera de las tablas de auditoría y su canónico sería [[apelación_canónica]]; queda registrado sin tocar. **Cautelas de enlazado:** `oración_perseverante` se escribe sin tilde en el vault (`oracion_perseverante.md`), y `compuncion`, `nombre_de_jesús` y `monarquía` no tienen artículo, por lo que se dejaron como texto plano para no sembrar huérfanos. **Detector:** `detectar_huerfanos.py --md` → **3.871 huérfanos únicos** (3.875 antes del lote). **Siguiente lote:** `privatio_boni` (6), `proyeccion` (5), `percorso` (4), `p_escribano` (4) y `christifideles_laici` (4).

> **Actualización 2026-12-05 (lote por frecuencia: 5 retargets + 1 artículo):** cerrados los huérfanos con más referencias vivos tras comprobar variante canónica en cada caso. **Retargets (no artículo):** `[[autoconocimiento]]` (7) → [[conocimiento_de_sí]] en el documento y los resúmenes de SCS y en el resumen de Auténtica; `[[icono]]` (4) → [[iconos|icono]] en EAC-10, EAC-4, EAC-20 y TPC; `[[creación_del_alma]]` (4) → [[creacionismo_alma|creación del alma]] en `joseph_vukov`, EAC-19 y `identidad`; `[[celibato_eclesiástico]]` (4) → [[celibato_sacerdotal|celibato eclesiástico]] en los resúmenes del Denzinger (san Siricio, san Félix I, Benedicto III-Nicolás I); y `[[fiat_maría]]` (4) → [[fiat|el sí de María]] en *La vocación explicada*, *Jesús de Nazaret III*, la nota doctrinal sobre las emociones y *Veritatis Splendor*, conservando en todos los casos el texto del alias. **Artículo nuevo:** `[[principio_de_noncontradicción]]` → `wiki/conceptos/principio_de_noncontradicción.md`, con el material de EAC-17 cap. 16 (Kaczor, enunciados autodefensivos; Scruton, Keller, Avicena, Dawkins, Ebert, Hume, Kant, Ayer, Kreeft) y la distinción frente a identidad, tercero excluido y [[principio_de_razon_suficiente]]; no siembra huérfanos (todos sus enlaces resuelven a canónicos). **Descartados:** `[[emocion]]`/`[[emoción]]` (4), que en TOB 125 designa la reacción ante la persona y no se cubre sin residuo con [[emociones_y_fe]] ni con [[afectividad]]: queda para artículo propio; `[[oracion_continua]]` (4) e `[[in_statu_missionis]]` (4), con cobertura en Casiano y en JPII, reservados para el lote siguiente; `[[pablo_apostol]]` (4) es un **huérfano fantasma**: no tiene ninguna referencia viva, solo aparece en este registro (el detector cuenta también sus propias tablas), y su enlace canónico sería [[san_pablo]]. `[[comunion_y_liberacion]]` (14) sigue **sin tocar**, como está decidido desde el lote 12 (es alias registrado de [[comunione_e_liberazione]]). **Detector:** `detectar_huerfanos.py --md` → **3.875 huérfanos únicos** (3.881 antes del lote). **Siguiente lote:** `jung` (5), `samuel` (4), `oracion_continua` (4), `in_statu_missionis` (4) y `apelacion_al_papa` (4).

> **Actualización 2026-12-04 (revisión de `[[cambio_de_paradigma]]`, 1 referencia — no se retargetea):** la única referencia está en el resumen de la catequesis 74 de TOB (`wiki/Resúmenes/Teologia del Cuerpo - Juan Pablo II/119_74_virginidad_o_celibato_por_el_reino_de_los_cielos.md`, lista «Conceptos básicos referenciados»): «el cambio decisivo introducido por Cristo», glosando Mt 19,10-12, donde Juan Pablo II dice que las palabras de Cristo son «una revolución, en cierto sentido, de toda la tradición del Antiguo Testamento». **No significa lo mismo que [[paradigma]]**: ese artículo trata la categoría epistemológica y sistémica (Kuhn, Meadows: el conjunto tácito de supuestos del que nace un sistema) y su propia sección de distinciones separa expresamente «cambio de paradigma» de conversión, además de leer la relación Antiguo→Nuevo Testamento como cumplimiento y elevación, no como sustitución de un marco por otro. El pasaje de TOB designa una **novedad revelada** en la historia de la salvación —el sentido virginal del cuerpo y la continencia «por el reino de los cielos»—, no un reajuste de supuestos culturales; retargetearlo afirmaría una categoría kuhniana sobre un dato revelado y contradiría la distinción del propio artículo. Se deja, por tanto, **sin tocar**. Su enlace natural sería un futuro artículo sobre la novedad evangélica o la «revolución» de la tradición; el candidato más próximo hoy es [[novedad_sin_ruptura]], que formula la novedad como cumplimiento y no como ruptura, y por eso tampoco sirve de sustituto. **Detector:** sigue en 3.882 huérfanos únicos, con `[[cambio_de_paradigma]]` en 1 referencia.

> **Actualización 2026-12-02 (PFP — *Pure Faith: Book of Prayer*, cerrada):** incorporada la fuente PFP (Jason Evert, comp.; 14 archivos, 14/14 resúmenes, índice verificado y documento `wiki/documentos/pure_faith_book_of_prayer.md`). Siembra **un huérfano**: [[jason_evert]] (compilador; sin ficha propia en `wiki/personas/`), que queda como referencia adelantada para una futura ficha de persona. Los demás enlaces del documento resuelven a canónicos existentes ([[oración]], [[vida_de_oración]], [[eucaristía]], [[sacramento_de_la_reconciliación]], [[devoción_mariana]], [[comunión_de_los_santos]], [[divina_misericordia]], [[vocación_a_la_santidad]], [[santidad]]).

> **Actualización 2026-12-02 (lote por frecuencia, 5 artículos + 1 retarget):** cerrados los huérfanos de mayor recuento del detector: [[juicio_doctrinal]] (14; `wiki/conceptos/juicio_doctrinal.md`), [[caifás]] (11; `wiki/personas/caifás.md`), [[timothy_g_lock]] (10; `wiki/personas/timothy_g_lock.md`), [[richard_hurrell_froude]] (6; `wiki/personas/richard_hurrell_froude.md`) y [[esclavitud]] (5; `wiki/conceptos/esclavitud.md`). **Comprobación previa de colisiones:** ninguno tenía ficha propia ni variante canónica — `juicio_doctrinal` no debía confundirse con [[juicio_temerario]] (que juzga personas) ni con [[juicio_privado]] (Newman), ambos ya existentes y enlazados desde el artículo nuevo; `caifás` carecía de ficha en `wiki/personas/` (no hay `caifas`/`caifás`); `timothy_g_lock` y `richard_hurrell_froude` tampoco tenían ficha (los homónimos próximos son `timothy_oconnell` y `timothy_omalley`); y `esclavitud` se distingue expresamente de [[esclavitud_del_pecado]] (esclavitud moral), [[esclavo]] y [[esclava_del_señor]], que tratan sólo el sentido espiritual. **Retarget, no artículo:** `[[noche_oscura_del_alma]]` (6) apuntaba a un concepto ya tratado en [[noche_oscura]]; se repuntaron sus cuatro enlaces de contenido (resúmenes de CAM cap. 6 y WoF lección 9, `abandono` y `cristo_puente`) con alias para conservar el texto. `[[comunion_y_liberacion]]` (9) **no se toca**: es nombre oficial español registrado como `aliases` de [[comunione_e_liberazione]] y la decisión de no retargetear ya consta en el lote 12; el detector lo seguirá contando mientras sólo coteje nombres de archivo. **Verificación de citas:** CEC 85, 2477-2478 y 2414 (más 62 y 2057) verificados en `raw/Bases_doctrinales-raw/Catecismo_Iglesia_Católica/`; CyF prólogo, caps. IV y VIII y apéndices I y IV para `juicio_doctrinal` y `caifás`; LTL cap. 18 y «Contributors» para `timothy_g_lock`; NDC cap. 2 para `richard_hurrell_froude`; Flm 16 dentro de CEC 2414 para `esclavitud`. Los cinco llevan frontmatter válido, `description` entre comillas, siete secciones H2 y `## Referencias` última. **Enlaces entrantes añadidos** para que no queden islas: `juicio_privado` y `juicio_temerario` → [[juicio_doctrinal]]; `sanedrín` → [[caifás]]; `esclavitud_del_pecado` → [[esclavitud]]. **Sin huérfanos nuevos:** dos enlaces iniciales a páginas inexistentes (`movimiento_de_oxford`, `tractarianismo`) se retargetearon a [[anglicanismo]] y [[newman_on_doctrinal_corruption]] antes de cerrar. **Detector:** `detectar_huerfanos.py --md` → **3.824 huérfanos únicos** (3.830 antes del lote); ninguno de los seis vuelve a aparecer. **Siguiente lote:** `joseph_fessler` (5), `jennifer_roback_morse` (5), `abusos_sexuales_en_la_iglesia` (4), `adiccion` (4) y `amor_esponsal` (4).
> **Actualización 2026-12-02 (lote adicional — revisado y consolidado):** los cinco artículos creados en `c981f68c` se auditaron al día siguiente y **tres se retiraron por duplicar conceptos ya existentes** y no aportar contenido verificado: `adiccion` se fusionó en [[adicciones]], `amor_esponsal` en [[carácter_esponsal_del_amor]] y `abusos_sexuales_en_la_iglesia` en [[abuso_sexual_de_menores]]; los enlaces entrantes se repuntaron. Se conservan y corrigieron los dos de persona: [[joseph_fessler]] (datos biográficos verificados: 1813–1872, obispo de Sankt Pölten y secretario general del Vaticano I) y [[jennifer_roback_morse]] (grafía correcta del apellido y biografía tomada de `Living_the_Truth_in_Love/23_contributors.md`). **Lección de método:** la comprobación de colisiones debe hacerse por **concepto**, no solo por nombre de archivo; `adiccion`/`adicciones` y `amor_esponsal`/`carácter_esponsal_del_amor` pasaron el filtro nominal y duplicaron artículos canónicos.

> **Actualización 2026-12-02 (lote HEE cerrado):** los tres huérfanos que sembró HEE quedan cerrados con artículo propio: [[temporalidad]] (`wiki/conceptos/temporalidad.md`), [[sustancia]] (`wiki/conceptos/sustancia.md`) y [[embrión]] (`wiki/conceptos/embrión.md`). **Comprobación previa de colisiones:** ninguno de los cinco artículos indicados tenía ficha propia del concepto —`historicidad` sólo menciona la temporalidad como componente (cap. VII de HEE), `persona` y `hilemorfismo` tratan la sustancia como género próximo de la persona y como composición materia-forma, `unidad_alma_cuerpo` afirma la unidad sustancial sin definir la sustancia, y `dignidad_del_nacer` cita CEC 2270/2274 sobre el embrión sin artículo propio—, de modo que los tres se crean sin duplicar y sin retargetear ninguno. Los tres llevan frontmatter válido, `description` entre comillas, siete secciones H2 y `## Referencias` última; `embrión` añade **aviso de método** y `## Juicio antropológico y moral` por ser término de origen empírico (embriología) con conclusiones normativas en juego: expone el dato científico, la deducción cultural (formas sucesivas, capacidad actual) y el juicio católico a partir de CEC 2270, 2273, 2274 y 2322, verificados en `raw/Bases_doctrinales-raw/Catecismo_Iglesia_Católica/p3_s2_cap02.md`. Citas de HEE verificadas en el raw durante la lectura única del 2-dic (cap. VII «La temporalidad»; cap. IX y glosario para sustancia; cap. XI para el embrión). **Enlaces entrantes añadidos** para que no queden islas: `historicidad` → [[temporalidad]], `persona` → [[sustancia]], `hilemorfismo` → [[sustancia]], `dignidad_del_nacer` → [[embrión]]. **Detector:** `detectar_huerfanos.py --md` → **3.830 huérfanos únicos** (3.833 antes del lote); los tres dejan de aparecer y no se siembran huérfanos nuevos: sus enlaces salientes apuntan a artículos existentes ([[historicidad]], [[esperanza]], [[libertad]], [[cuerpo]], [[muerte]], [[inmortalidad]], [[persona]], [[hilemorfismo]], [[alma]], [[unidad_alma_cuerpo]], [[dualismo]], [[creación]], [[dignidad_del_nacer]], [[derecho_natural]]). **Siguiente lote:** los candidatos ya anotados en la sección de huérfanos por frecuencia.

> **Actualización 2026-12-02 (HEE — *El hombre, espíritu encarnado*, procesada por completo):** incorporada la fuente HEE (Ramón Lucas Lucas) con índice `archivo → temas` verificado (37/37 fichas: 19 canónicos + 18 duplicados), 17/17 resúmenes validados, documento `wiki/documentos/el_hombre_espiritu_encarnado.md` y **catorce canónicos enriquecidos** (`persona`, `conocimiento`, `libertad`, `voluntad`, `afectividad`, `cuerpo`, `historicidad`, `trascendencia`, `materialismo`, `alma`, `muerte`, `inmortalidad`, `evolución`) más un **artículo nuevo**, [[intersubjetividad]] (cap. VIII, concepto tratado como capítulo entero y sin ficha previa). **Huérfanos sembrados por HEE — tres:** [[temporalidad]] (2 referencias), [[sustancia]] (2) y [[embrión]] (1, en el índice y en el resumen del cap. XI). No se crean en esta sesión: `temporalidad` se cubre provisionalmente en [[historicidad]] (cap. VII, «La temporalidad»), `sustancia` en [[hilemorfismo]] y [[persona]] (cap. IX), y `embrión` en [[dignidad_del_nacer]] (cap. XI); los tres quedan como **siguiente lote preparado** junto con los cinco del lote 5 ya cerrado. `detectar_huerfanos.py --md`: **3.833 huérfanos únicos** (3.816 al cerrar el lote 5).

> **Actualización 2026-12-02 (lote 5 de huérfanos, cerrado):** los cinco candidatos del lote preparado quedan cerrados con artículo propio: [[cultura_de_la_autoinvencion]] (`wiki/conceptos/cultura_de_la_autoinvencion.md`), [[nones]] (`wiki/conceptos/nones.md`), [[reglas_para_sentir_con_la_iglesia]] (`wiki/conceptos/reglas_para_sentir_con_la_iglesia.md`), [[enfermedad_mental]] (`wiki/conceptos/enfermedad_mental.md`) y [[ahitofel]] (`wiki/personas/ahitofel.md`, ficha de persona). **Comprobación previa de colisiones:** no existía ficha con esas grafías ni con sus variantes (`cultura de la autoinvención`, `ahitofel`/`achitofel`, `reglas para sentir con la Iglesia`); el material ignaciano estaba cubierto en [[ejercicios_espirituales]], y la enfermedad mental en [[salud_mental]], [[noche_del_sentido]] y [[perito_canónico]], pero ninguno de los tres tenía artículo propio, de modo que los cinco se crean sin duplicar. Los cinco llevan frontmatter válido, siete secciones H2 (Definición, Desarrollo doctrinal, Perspectivas por fuente, Distinciones importantes, Relaciones doctrinales, Ver también, Referencias) y `## Referencias` última, con citas verificadas en `raw/`: LFL prefacio y E&C-22 «Spotlight» (autoinvención), LFL prefacio, CEN cap. IX y *The Search* Ep. 1 (nones), CyF cap. I y TPCr (reglas ignacianas), E&C-19 (Jendro), SMACP caps. 1/3/8/10 y CIC cc. 1095/1579/1680 (enfermedad mental), 2 Sm 15–17, Barron caps. 19–20 y PINO cap. 12 (Ahitofel). **Detector:** `detectar_huerfanos.py --md` → **3.816 huérfanos únicos** (3.821 antes del lote); ninguno de los cinco vuelve a aparecer y **no se siembra ningún huérfano nuevo** (dos enlaces iniciales a páginas inexistentes se retargetearon a [[misericordia]] y [[evangelización]] antes de cerrar). **Siguiente lote:** `abusos_sexuales_en_la_iglesia`, `icono` (→ valorar si es `iconos`), `pablo_apostol` (→ existe `pablo_de_tarso`: retarget, no artículo), `comunion_y_liberacion` (→ existe `comunión_y_liberación`: retarget) y el siguiente por frecuencia.

> **Actualización 2026-12-02 (UPC — fase de artículos cerrada):** añadidas las siete secciones `### Según *Una presenza che cambia* (UPC)` que faltaban —`experiencia`, `razón`, `corazón`, `sacrificio`, `misión`, `virginidad` y `sacramento`—, con citas verificadas en el raw de la fuente (caps. 6, 9, 10, 12, 14, 15, 16, 17, 18, 19 y `24_legenda.md`). Con ellas quedan enriquecidos **21 canónicos** por UPC. **No se siembra ningún huérfano nuevo:** los tres wikilinks introducidos resuelven a artículos existentes ([[carisma]], [[pueblo]] y [[memores_domini]], este último creado el 1-dic). `detectar_huerfanos.py --md`: **3.821 huérfanos únicos** (3.826 al cerrar la fase anterior). Sigue pendiente el lote preparado `cultura_de_la_autoinvencion`, `nones`, `reglas_para_sentir_con_la_iglesia`, `enfermedad_mental`, `ahitofel` (4 referencias cada uno).

> **Actualización 2026-12-01 (lote 4 de huérfanos, continuación del relevo):** cerrados con artículo propio los cinco candidatos del lote: `[[expulsion_de_los_tratantes_del_templo]]` (`wiki/conceptos/expulsion_de_los_tratantes_del_templo.md`), `[[asentimiento_religioso]]` (`wiki/conceptos/asentimiento_religioso.md`), `[[caridad_apostolica]]` (`wiki/conceptos/caridad_apostolica.md`), `[[voluntad_propia]]` (`wiki/conceptos/voluntad_propia.md`) y `[[muerte_a_si_mismo]]` (`wiki/conceptos/muerte_a_si_mismo.md`). Antes de crear, se comprobó que las variantes señaladas no colisionan con artículos existentes: `mortificación` (→ `mortificación`, ascética, 2026-11-01), `celo_apostólico` (→ `celos`, cerrado en el lote 15) y `asentimiento_real_y_notional` (→ `asentimiento_real_y_notional`, Newman, 2026-11-30); las cinco fichas nuevas se crearon con frontmatter válido, estructura de siete secciones H2 (Definición, Desarrollo doctrinal, Perspectivas por fuente, Distinciones importantes, Relaciones doctrinales, Ver también, Referencias) y `## Referencias` última. **Siguiente lote preparado:** `cultura_de_la_autoinvencion`, `nones`, `reglas_para_sentir_con_la_iglesia`, `enfermedad_mental`, `ahitofel` (4 cada uno).

> **Actualización 2026-12-01 (auditoría de lagunas de UPC):** el usuario pidió auditar si los wikilinks que la ficha y los resúmenes de UPC declaran como referenciados —[[pueblo]], [[memoria_del_señor]] y [[comunionalidad]]— necesitan artículo propio. **Resultado:** (1) [[pueblo]]: NO necesita artículo nuevo — ya existe `wiki/conceptos/pueblo.md` (2026-06-28) y el detector ya no lo lista como huérfano. (2) [[memoria_del_señor]]: NO necesita artículo propio — se integra en [[memoria]] (con *Memores Domini*); se retargetea el enlace del resumen 20 (cap. 16, «Dónde está») a [[memoria]]. (3) [[comunionalidad]]: NO necesita artículo propio — se integra en la familia `[[comunión]]` (y en [[caridad]], «comunionalidad de Dios mismo», 1 Jn 4,16); se retargetea el enlace del resumen 15 (cap. 11, «Comunionalità») a [[comunión]]. **Decisión final:** no se crean artículos para los tres en este tramo; los retargets cierran los dos huérfanos sin sembrar ningún enlace nuevo. Continúan abiertos los candidatos del lote preparado: `cultura_de_la_autoinvencion`, `expulsion_de_los_tratantes_del_templo`, `asentimiento_religioso`, `caridad_apostolica`, `voluntad_propia`, `nones`, `reglas_para_sentir_con_la_iglesia`, `muerte_a_si_mismo`, `enfermedad_mental`, `ahitofel` (4 cada uno).

> **Actualización 2026-12-01 (lote de huérfanos más repetidos, 15 artículos):** cerrados los quince conceptos huérfanos con más referencias del detector: [[anglicanismo]] (8), [[abandono]] (11), [[john_acton]] (8), [[juicio_temerario]] (7), [[hora_de_cristo]] (7), [[preferencia]] (6), [[jesus_historico]] (5), [[inocencia_original]] (5), [[mesianismo_politico]] (4), [[rescate]] (4), [[compunción]] (4), [[celos]] (4), [[opresión]] (4), [[buenas_obras]] (4) e [[infidelidad]] (4). Catorce en `wiki/conceptos/` y uno en `wiki/personas/` (`john_acton`, ficha de persona). Todos con frontmatter válido, siete secciones H2 (Definición, Desarrollo, Perspectivas por fuente, Distinciones, Relaciones, Ver también, Referencias) y citas verificadas en CEC, Escritura y las fuentes del vault (NDC, LCh, CJC, UPC, CyF, DV 19). Ninguno de los quince vuelve a aparecer en el detector; no se sembraron huérfanos nuevos: sus enlaces salientes apuntan a canónicos existentes o a huérfanos ya registrados. **Siguiente lote preparado:** `cultura_de_la_autoinvencion`, `expulsion_de_los_tratantes_del_templo`, `asentimiento_religioso`, `caridad_apostolica`, `voluntad_propia`, `nones`, `reglas_para_sentir_con_la_iglesia`, `muerte_a_si_mismo`, `enfermedad_mental`, `ahitofel` (4 cada uno).

> **Actualización 2026-11-30 (TPC cap. 15 — `guillermo_de_occam`, cerrado como variante ortográfica):** el registro daba `[[guillermo_de_occam]]` por huérfano, pero **la ficha ya existía** en `wiki/personas/guillermo_de_ockham.md` desde el 29-jun, con `occam` y `guillermo de occam` entre sus `aliases`: no era un artículo ausente sino una grafía distinta de la canónica, y crearlo habría duplicado la persona. Se aplicó por tanto el criterio de los retargets (`bernard_longergan`→[[bernard_lonergan]], `n.t._wright`→[[n_t_wright]]): el enlace del resumen de TPC cap. 15 (`20_capitulo_15_deontologismo_y_proporcionalismo.md`) apunta ya a [[guillermo_de_ockham]]. Aprovechando el cierre se **enriqueció** la ficha con la sección `### Según *The Priority of Christ* (TPC)` —el vínculo que Barron traza entre nominalismo y deontologismo, el colapso de la metafísica de la participación, la libertad de indiferencia con sus argumentos (suicidas, pecado mortal, bienaventurados forzados por la gracia: «the saints in heaven are less free than the denizens of earth»), la mónada del acto libre y el desenlace kantiano— y se añadieron enlaces entrantes desde [[deontologismo]] (raíz nominalista, Relaciones doctrinales y Ver también). Queda **un pendiente menos** de ese lote.

> **Actualización 2026-11-30 (cierre de los cuatro enlaces rotos de los lotes TBRB/LTL):** `[[stanley_hauerwas]]` se retargeteó a [[hauerwas]] en el documento de TBRB y en sus dos resúmenes (caps. 5 y 11); `[[teleologismo_moral]]` deja de enlazarse en [[proporcionalismo]] y en [[absolutos_morales]] y queda como texto plano, porque no tiene artículo ni lo tendrá a corto plazo; y se crean [[deborah_savage]] (`wiki/personas/`: LTL cap. 7 y apartado de contribuidores) y [[amoris_laetitia]] (`wiki/documentos/`: TBRB cap. 5, PWL caps. 4-5 y Ele_Xto_Stos caps. I y VII). Los tres artículos citados quedan sin enlaces roto salientes.

> **Actualización 2026-11-30 (TPC/TBRB, cierre de cuatro huérfanos con dos fuentes):** creados los artículos de [[deontologismo]] (`wiki/conceptos/`: TPC cap. 15 y TBRB cap. 5), [[jean_luc_marion]] (TPC caps. 3 y 13; TBRB caps. 2 y 3) y [[bruce_marshall]] (TPC cap. 7; TBRB cap. 3), y ampliada [[bernard_lonergan]] con la sección de TPC cap. 10 (antes solo tenía la de TBRB cap. 6). El sembrado de TPC había registrado la variante errónea `[[bernard_longergan]]`, que se retargeteó a [[bernard_lonergan]] en los tres resúmenes de TPC donde aparecía (caps. 6, 10 y bibliografía); el detector la seguía contando porque solo coteja nombres de archivo, no alias ni erratas. Todos los enlaces de los tres artículos nuevos apuntan a canónicos existentes: no se siembra ningún huérfano nuevo.

> **Actualización 2026-11-30 (PINO, cierre de huérfanos):** creados los artículos de los seis wikilinks que PINO había sembrado y seguían sin ficha: [[escalera_de_jacob]], [[pan_de_la_presencia]], [[sacrificio_vivo]], [[vocaciones_sacerdotales]], [[activismo]] y [[fracción_del_pan]] (este último existía y solo se enriqueció). No se sembraron enlaces nuevos: todos sus wikilinks resuelven a artículos existentes. **Medición tras el lote: 3.825 huérfanos únicos** (3.826 antes). Detalle en «Sembrados por PINO».

> **Actualización 2026-11-30 (TBRB) — *The Theology of Robert Barron* (Matthew Levering), fase de artículos:** creados cuatro conceptos —[[dios_no_competitivo]], [[teología_posliberal]], [[theo_drama]] y [[coinherencia]]— y tres fichas de persona —[[alasdair_macintyre]], [[george_lindbeck]] y [[richard_rohr]]—; enriquecidos **quince canónicos** con sección TBRB en el primer pase (`tradición`, `dogma`, `belleza`, `liturgia`, `virtud`, `gracia`, `pecado`, `conversión`, `infierno`, `oración`, `espiritualidad`, `misión`, `no_violencia`, `santidad`, `eclesiología`), a los que el segundo pase sumó doce —`eucaristía`, `encarnación`, `resurrección`, `matrimonio`, `sexualidad`, `maría`, `razón`, `fe_y_razón`, `hermenéutica`, `exégesis`, `esperanza` y `providencia`— más `vida_moral_cristiana`: **veintiocho canónicos en total**. **No se sembraron huérfanos nuevos:** los seis conceptos restantes del relevo (`catolicismo_beige`, `opción_fundamental`, `proporcionalismo`, `virtudes_infusas`, `obras_de_misericordia`, `discernimiento`) ya existían, y los enlaces de la fuente se resolvieron a artículos existentes o con otro nombre canónico (`hauerwas`, `beata_edith_stein`, `santa_teresa_de_lisieux`, `santa_katharine_mary_drexel`, `madre_teresa_de_calcuta`, `benedicto_xvi`, `josef_fuchs`, `raymond_brown`), que no deben duplicarse. **Medición tras el lote: 3.826 huérfanos únicos** (3.833 antes; la bajada corresponde a los siete artículos creados).

> **Actualización 2026-11-28 (DdPF) — *El diario personal del papa Francisco* (Víctor Manuel Fernández / Jorge Mario Bergoglio):** procesada la fuente completa (8/8 archivos, índice `archivo → temas` verificado, 8/8 resúmenes validados, documento descriptivo, 4 fichas de persona nuevas —[[víctor_manuel_fernández]], [[pedro_favre]], [[rené_voillaume]], [[león_xiv]]— y 5 documentos magisteriales —[[fratelli_tutti]], [[dignitas_infinita]], [[dilexit_nos]], [[aparecida]], [[puebla]]— además de 3 conceptos de piedad mariana —[[salus_populi_romani]], [[virgen_de_fátima]], [[virgen_de_luján]]—). Se enriquecieron los canónicos [[papa_francisco]], [[discernimiento_de_espíritus]], [[confianza_en_dios]], [[misericordia_de_dios]], [[dignidad_humana]], [[pena_de_muerte]], [[curiosidad]] y [[mundanidad_espiritual]]. **No se sembraron huérfanos nuevos**: los enlaces de la fuente se resolvieron a artículos existentes o creados en la misma unidad. Medición tras el lote: **3.793 huérfanos únicos** (3.785 antes de DdPF; el aumento corresponde al recuento global del detector, no a enlaces nuevos de esta fuente).

> **Actualización 2026-11-28 (LCh) — *Life of Christ* (Fulton J. Sheen), fase 5 — cierra la fuente:** procesados los archivos `46`-`62` (17 fichas nuevas, 63/63 resúmenes validados, índice verificado), se enriquecen ocho canónicos: `siete_palabras_de_cristo`, `resurrección`, `crucifixión`, `ascensión`, `cuerpo_místico_de_cristo`, `primado_de_pedro`, `sagrado_corazón` y `maría`. Quedan sembrados **quince wikilinks nuevos sin artículo**: `[[barrabás]]`, `[[claudia_procula]]`, `[[centurión]]`, `[[corona_de_espinas]]`, `[[descendimiento]]`, `[[emmaús]]`, `[[flagelación]]`, `[[josé_de_arimatea]]`, `[[longino]]`, `[[mujeres_de_jerusalén]]`, `[[pastoreo]]`, `[[sed_de_cristo]]`, `[[soldado_romano]]`, `[[título_de_la_cruz]]` y `[[velo_del_templo]]`. **Medición tras el lote: 3.785 huérfanos únicos** (3.772 tras la fase 4). Detalle en «Sembrados por LCh — *Life of Christ* (fase 5)».

> **Actualización 2026-11-27 (LCh) — *Life of Christ* (Fulton J. Sheen), fase 4:** procesados los archivos `31`-`45` (15 fichas nuevas, 46/46 resúmenes validados, índice verificado 15/15), se enriquecen nueve canónicos: `eucaristía`, `sacerdocio_de_cristo`, `lavatorio_de_los_pies`, `pasión_de_cristo`, `juicio`, `resurrección_de_lázaro`, `entrada_en_jerusalén`, `espíritu_santo` y `san_pedro`. Quedan sembrados **seis wikilinks nuevos sin artículo**: `[[lázaro]]`, `[[betania]]`, `[[caifás]]`, `[[agonía_de_cristo]]`, `[[traición_de_judas]]` y `[[negación_de_pedro]]`. **Retargets aplicados** en los resúmenes y el índice: `san_agustín_de_hipona`→[[agustín_de_hipona]], `nombre_de_jesús`→[[nombre_de_jesus]], `humillación`→[[humillación_de_cristo]], `pueblo_de_israel`→[[israel]] y `mandamiento_nuevo`→[[mandamiento_del_amor]]. **Medición tras el lote: 3.772 huérfanos únicos** (3.767 tras la fase 3). Detalle en «Sembrados por LCh — *Life of Christ* (fase 4)».
>
> **Actualización 2026-11-27 (LCh) — *Life of Christ* (Fulton J. Sheen), fase 2:** procesada la fase 2 de LCh (archivos `09`-`16`: capítulos 9-16; 8 fichas nuevas, 17/17 resúmenes validados, índice verificado), se enriquecen `bienaventuranzas`, `eucaristía`, `pobreza` y `celibato`. Quedan sembrados **doce wikilinks nuevos sin artículo**: `[[banquete]]`, `[[herodes_antipas]]`, `[[judas_iscariote]]`, `[[san_andrés]]`, `[[san_bartolomé]]`, `[[san_felipe]]`, `[[santiago_el_mayor]]`, `[[santiago_el_menor]]`, `[[simón_el_zelote]]`, `[[tomás_el_apóstol]]`, `[[unción_de_betania]]` y `[[abandono]]` (ya sembrado por CJC, sólo suma referencias). **Retargets aplicados** en el índice y los resúmenes: `maría_magdalena`→[[santa_maría_magdalena]], `judas_tadeo`→[[san_judas_tadeo]], `riqueza`→[[riquezas]], `recompensa`→[[recompensa_celestial]], `deuda`→[[perdón]], `tempestad`→[[tempestad_calmada]], `bartolomé`→[[san_bartolomé]] y `felipe`→[[san_felipe]]. **Medición tras el lote: 3.763 huérfanos únicos** (3.760 tras la fase 1). Detalle en «Sembrados por LCh — *Life of Christ* (fase 2)».
>
> **Actualización 2026-11-27 (LCh) — *Life of Christ* (Fulton J. Sheen), fase 1:** procesada la fase 1 de la fuente LCh (archivos `00`-`08`: preliminares y capítulos 1-8; 9/9 resúmenes, índice verificado, documento `wiki/documentos/life_of_christ.md`), se enriquecen `cruz`, `encarnación`, `maría`, `bautismo`, `tentación`, `cordero_de_dios`, `caná` y `navidad`. Quedan sembrados **quince wikilinks sin artículo**: `[[cansancio]]`, `[[comercio]]`, `[[discípulos]]`, `[[esteban]]`, `[[felipe]]`, `[[hora_de_cristo]]`, `[[magnificat]]`, `[[magos]]`, `[[nombre_de_jesús]]`, `[[presentación_de_jesús]]`, `[[sabiduría_de_la_cruz]]`, `[[salvador]]`, `[[samaritana]]`, `[[santos_joaquín_y_ana]]` y `[[simeón]]`. Los demás nombres que la fuente sugiere (`nicodemo`, `herodes_el_grande`, `matanza_de_los_inocentes`, `nueva_eva`) ya tienen artículo y sólo suman referencias. **Medición tras el lote: 3.760 huérfanos únicos** (3.758 antes de LCh), porque la mayoría de los quince ya estaban sembrados por otras fuentes. Detalle en «Sembrados por LCh — *Life of Christ*».
>
> **Actualización 2026-11-26 (TPC) — *The Priority of Christ* (Robert Barron):** procesada la fuente TPC (28/28 resúmenes, documento descriptivo y 3 artículos enriquecidos), se siembran **21 wikilinks nuevos sin artículo** —`agnosticismo_teológico`, `anarquismo`, `bernard_longergan`, `bonaventura`, `bruce_marshall`, `concilio_de_efeso`, `david_tracy`, `deontologismo`, `edmund_husserl`, `emmanuel_levinas`, `fundacionalismo`, `guillermo_de_occam`, `jean_luc_marion`, `jürgen_habermas`, `pequeño_camino`, `relaciones_subsistentes`, `teología_postliberal`, `univocidad_del_ser`, `verbo_interior`, `william_james` e `índice_analítico`—. Tres retargets aplicados: `no_competitividad_divina`→`trascendencia_no_competitiva`, `anismo`→`anarquismo` e `icono`→`iconos`. Huérfanos únicos medidos con el detector: **3.758**. Detalle en «Sembrados por TPC — *The Priority of Christ*».
>
> **Actualización 2026-11-24 (NDC) — *Newman on Doctrinal Corruption* (Matthew Levering):** procesada la fuente NDC (8/8 resúmenes, documento descriptivo, 4 conceptos nuevos —[[antiguarismo]], [[ultramontanismo]], [[consenso_de_los_fieles]], [[liberalismo_religioso]]—, 2 fichas de persona —[[edward_gibbon]], [[johann_joseph_ignaz_von_döllinger]]— y secciones por fuente en [[desarrollo_doctrinal]], [[infalibilidad_papal]] y [[john_henry_newman]]). Quedan sembrados **18 wikilinks nuevos sin artículo**: `[[alfred_loisy]]`, `[[edward_bouverie_pusey]]`, `[[erastianismo]]`, `[[francis_newman]]`, `[[henry_edward_manning]]`, `[[johannes_franzelin]]`, `[[john_acton]]`, `[[john_keble]]`, `[[joseph_butler]]`, `[[joseph_fessler]]`, `[[juicio_privado]]`, `[[marie_joseph_lagrange]]`, `[[método_histórico]]`, `[[principio_sacramental]]`, `[[reinhard_hütter]]`, `[[richard_frederick_littledale]]`, `[[richard_hurrell_froude]]`, `[[william_ewart_gladstone]]`; los ya registrados `anglicanismo` e `historia` solo suman referencias. Detalle en «Sembrados por NDC — *Newman on Doctrinal Corruption*». **Actualización 2026-11-24: `[[juicio_privado]]` y `[[principio_sacramental]]` resueltos con artículo propio** (`wiki/conceptos/juicio_privado.md` y `wiki/conceptos/principio_sacramental.md`), con las citas verificadas en el raw de NDC (cap. 1: Chillingworth; cap. 3: Butler, Keble y los alejandrinos; cap. 5: Döllinger, Acton, von Scherr y la *Letter to the Duke of Norfolk*; conclusión). Quedan 12 pendientes de ese lote; `[[erastianismo]]` se resolvió el mismo día con artículo propio (`wiki/conceptos/erastianismo.md`: Froude y los *Remarks on State Interference in Matters Spiritual*, la *Via Media*, la crítica de 1850 y el primado como alternativa anti-erastiana en la *Letter to the Duke of Norfolk*, caps. 2 y 5). Huérfanos únicos medidos con el detector tras el lote: **3.598**; tras crear `erastianismo`, **3.597**; tras crear `método_histórico` (`wiki/conceptos/método_histórico.md`: Gibbon y la metanarrativa secular, Niebuhr y el método de la hipótesis, Milman y la falsa neutralidad, Döllinger y el historiador como tribunal, y la relación entre historia y dogma en la *Letter to the Duke of Norfolk*, caps. 1, 2 y 5 y conclusión), **3.596**. **Actualización 2026-11-24: fichas de persona `[[john_keble]]` y `[[joseph_butler]]`** (`wiki/personas/john_keble.md` y `wiki/personas/joseph_butler.md`): el primero, transmisor del principio sacramental y del «ethos», y el sermón «National Apostasy» de 1833; el segundo, la lógica de las probabilidades, la Iglesia visible como «oráculo de la verdad» y la analogía naturaleza-gracia. Citas verificadas en NDC (caps. 1-5 y conclusión), PP, HI y EAC-7; huérfanos únicos tras el lote: **3.594**. **Actualización 2026-11-24: ficha de persona `[[francis_newman]]`** (`wiki/personas/francis_newman.md`): *Phases of Faith* y el itinerario del evangélico que perdió todo dogma, la Trinidad y la caridad herida, la crítica bíblica y el criterio de conciencia, el progreso como ley y la réplica de la *Apología* (principio dogmático y principio sacramental), con las citas verificadas en NDC cap. 3 y conclusión. Huérfanos únicos tras la ficha: **3.593**. **Actualización 2026-11-24: ficha de persona `[[edward_bouverie_pusey]]`** (`wiki/personas/edward_bouverie_pusey.md`): el *Eirenicon* de 1865 y su condición de réplica a Manning, la crítica del sistema devocional mariano, la Inmaculada Concepción de 1854 y la consulta episcopal con sus disidencias, el recurso al magisterio ordinario y a la infalibilidad personal, la Asunción, la Co-Redentrix y el «Complemento de la Trinidad», el ultramontanismo como «profecía perpetua», y la respuesta de Newman en 1866 (doctrina frente a devoción, la Nueva Eva y la plenitud de gracia, la Asunción en Ap 11-12, el *Theotokos* y la condena expresa de los excesos), con las citas verificadas en NDC caps. 3 y 4 y en HI cap. 39. Huérfanos únicos tras la ficha: **3.592**. **Actualización 2026-11-24: ficha de persona `[[henry_edward_manning]]`** (`wiki/personas/henry_edward_manning.md`): el arzobispo de Westminster como voz ultramontana; la infalibilidad como «única verdad» salvadora (1861), el opúsculo de 1864 que provocó el *Eirenicon* de Pusey y negaba las órdenes anglicanas, el *Caesarism and Ultramontanism* de 1873 frente al *Kulturkampf*, la respuesta a Gladstone de 1874-1875, el tradicionalismo tal como Newman lo percibía (con Duffy y la revisión de Washburn) y las «visiones cruzadas» de Pereiro sobre el Manning anglicano y el católico, con las citas verificadas en NDC caps. 4 y 5 y conclusión, y en HI cap. 39. Huérfanos únicos tras la ficha: **3.591**. Quedan **9 pendientes** de ese lote.

> **Actualización 2026-11-23 (CAM) — *Calvary and the Mass* (Fulton J. Sheen):** procesada la fuente CAM (10/10 resúmenes, documento descriptivo, ficha del autor y 8 artículos nuevos en `wiki/conceptos/`), se resolvieron 8 huérfanos que ya habían sido sembrados desde AMSh y otras fuentes: `[[calvario]]`, `[[siete_palabras_de_cristo]]`, `[[buen_ladrón]]`, `[[confiteor]]`, `[[ofertorio]]`, `[[sanctus]]`, `[[ite_missa_est]]` y `[[último_evangelio]]`. Se siembran **11 enlaces nuevos sin artículo** (`abel`, `ángeles_caídos`, `co_redentora`, `deicidio`, `felix_culpa`, `iglesia_triunfante`, `isabel_cheney`, `oveja_perdida`, `talentos`, `veneración`, `vestiduras_litúrgicas`); los ya registrados `noche_oscura_del_alma` y `pobres` solo suman referencias. **Retargets aplicados** en índice raw, resúmenes y artículos: `padre celestial`→[[dios_padre]], `Magdalena`→[[santa_maría_magdalena]], `colecta`→[[pobres]], `consummatum_est`→[[cruz]], `envío_misionero`→[[evangelización]], `sanctus_de_zacarías`→[[veneración]], `veneración_de_maría`→[[madre_de_dios]]. Los 11 nuevos, con sus referencias, se detallan en «Sembrados por CAM — *Calvary and the Mass*». Huérfanos únicos medidos con el detector tras el lote: **3.581**.
>
> **Actualización 2026-11-23 (CyF) — *Cristo y los Fariseos* (Leonardo Castellani):** procesada la fuente CyF (26/26 resúmenes, documento descriptivo, ficha del autor y 22 artículos nuevos en `wiki/conceptos/`), quedan registrados **20 wikilinks nuevos sin artículo** y 5 ya registrados que solo suman referencias (`caifas`, `jesus_historico`, `abominacion_de_la_desolacion`, `idolo`, `sublimacion`). Se retargetearon a los resúmenes numerados reales las referencias sin numerar (`el_dulce_nazareno`→`05_ii_el_dulce_nazareno`, `la_carcel_de_oscar_wilde`→`15_xii_la_cárcel_de_oscar_wilde`, `sobre_la_castidad`→`24_sobre_la_castidad`, etc.) y a canónicos existentes `[[cristo]]`, `[[san_juan_bautista]]`, `[[agustín_de_hipona]]`, `[[dante_alighieri]]`, `[[jacques_maritain]]`, `[[corazón_de_cristo]]`, `[[escatología]]` y `[[formación_sacerdotal]]`. Los 20 nuevos, con sus referencias, se detallan en «Sembrados por CyF — *Cristo y los Fariseos*». Huérfanos únicos medidos con el detector tras este lote: **3.591** (3.561 antes de CyF).
>
> **Actualización 2026-11-23 (nonies) — `[[simbolismo]]` resuelto con artículo propio:** se crea `wiki/conceptos/simbolismo.md`, que expone la estructura simbólica de la realidad y del conocimiento (CEC §§1145-1152; SmTh III q.60 a.2; Guardini vía EAC-16; Granados) y la distingue expresamente del `[[símbolo_de_la_fe]]` (*symbolum*). Se mantiene la nota del lote 0 sobre el enlace mal formado de `marxismo`, que quedó como texto plano. Huérfanos únicos medidos con el detector tras este lote: **3.561** (3.563 antes de crear `culpa` y `simbolismo`).
>
> **Actualización 2026-11-23 (octies) — `[[culpa]]` resuelto con artículo propio:** se crea `wiki/conceptos/culpa.md` con la distinción entre culpa y pena (SmTh I-II q.21 a.2 y q.87 a.1-2, a.4, a.6), la doble consecuencia del pecado y la pena temporal (CEC §§1472-1473), la imputabilidad (CEC §§1735, 1857, 1859-1860) y la distinción culpa subjetiva / desorden objetivo (JvC-Rel). Se mantiene la nota del lote 0 como registro de la decisión previa de no retargetearlo.

> **Actualización 2026-11-23 (septies) — fusión `divinización` / `teosis_divinizacion`:** se conserva `divinización` como canónico, que integra el contenido de `teosis_divinizacion` (CEC §§460/1129/1692/1988 y TPCr); la variante se elimina y cuatro archivos quedan repuntados, incluida la forma rota `[[teosis_divinización]]`. Los enlaces a `[[partícipes_de_la_naturaleza_divina]]` y `[[participación_en_la_naturaleza_divina]]`, sin artículo propio, se retiran del artículo fusionado: huérfanos 3.565 → **3.563**. La fila 114 del listado se conserva como registro histórico.
>
> **Actualización 2026-11-23 (bis) — 6 huérfanos resueltos con artículo propio:** se crean en `wiki/conceptos/` `[[verdad_moral]]`, `[[demostracion_de_la_existencia_de_dios]]`, `[[justo]]`, `[[conversion_y_reparacion]]`, `[[catolicismo]]` y `[[estoicismo]]`, con citas verificadas en CEC (§§ 31-35, 830-838, 1427-1433, 1459-1460, 1472-1473, 1749-1756, 1987-1995), *Veritatis Splendor* nn. 2 y 93, SmTh I q. 2, VocTeoBib («Justicia», «Justificación», «Ira», «Liberación-Libertad»), TPCr y Loring. Medición tras el lote: **3.602 huérfanos únicos** (antes, 3.608).
>
> **Actualización 2026-11-23 (sexies) — `[[lourdes]]` resuelto con artículo propio:** se crea `wiki/conceptos/lourdes.md` con el modelo de `[[fátima]]` (hechos, mensaje y aprobación eclesial, con CEC §67 sobre las revelaciones privadas). Citas verificadas en CEC §67; WoF (*Catholicism*, lecciones 4 y 9); *Para salvarte* («El Santo Rosario», «La Encarnación», «En el hombre y en la mujer», con la cita de Juan Pablo II en Lourdes del 15-VIII-1983); MB, episodio 05 («Nació de una Virgen»); *Una Visita de Dios* («Nuestra Señora de Lourdes, consuelo de los que sufren»); y *El amor es más fuerte* de Álvaro Corcuera (caps. 5 y 11, con Benedicto XVI, *Ángelus*, Lourdes, 14-IX-2008). No se afirma la fecha del decreto canónico de aprobación porque ninguna de las fuentes citadas la consigna: la aprobación se documenta por el examen médico de las curaciones, la fiesta del 11 de febrero y la enseñanza pontificia. Todos los wikilinks apuntan a canónicos existentes. Medición tras el artículo: **3.565 huérfanos únicos** (antes, 3.566).
>
> **Actualización 2026-11-23 (quinquies) — Lote 1: 5 huérfanos resueltos con artículo propio:** se crean en `wiki/conceptos/` `[[protestantismo]]`, `[[modernidad]]`, `[[estados_pontificios]]`, `[[josefismo]]` y `[[dos_espadas]]`. Citas verificadas en CEC §§816-819 y 838; *Unitatis redintegratio* 19; *Gaudium et spes* 4, 10, 36 y 76; *Fides et ratio* 87-91; Denzinger D-468 y D-469 con la nota del editor sobre la interpretación de Bonifacio VIII; HI caps. 16, 24, 30, 32, 34, 37, 39 y 40; *Para salvarte* (nn. 68, 72, 73, 95); la Nota doctrinal sobre las emociones y la fe (n. 12); y *The Strangest Way* (Introduction). Se distinguen de los artículos ya existentes que podrían confundirse: `[[protestantismo]]` frente a `[[reforma_protestante]]` y `[[protestantización_del_cristianismo]]`; `[[modernidad]]` frente a `[[modernismo]]`; `[[dos_espadas]]` frente a `[[potestad_de_orden]]` y `[[potestad_de_régimen]]`. Todos los wikilinks de los artículos nuevos apuntan a canónicos existentes (0 enlaces rotos; no se siembran huérfanos nuevos). Medición tras el lote: **3.566 huérfanos únicos** (antes, 3.571).
>
> **Actualización 2026-11-23 (quater) — Lote 0: retargets a canónicos existentes (28 huérfanos, 80 enlaces):** cada mención se comprobó en su archivo antes de cambiar el destino; en prosa se conservó el texto con alias para no romper la sintaxis. **Personas:** `[[buenaventura]]`→`[[san_buenaventura]]` (6), `[[balthasar]]`→`[[hans_urs_von_balthasar]]` (6), `[[newman]]`→`[[john_henry_newman]]` (4), `[[padre_pio]]`→`[[san_pío_de_pietrelcina]]` (4), `[[edith_stein]]`→`[[beata_edith_stein]]` (2), `[[francisco_de_asís]]`→`[[san_francisco_de_asís]]` (2), `[[juan_xxiii]]`→`[[san_juan_xxiii]]`, `[[gregorio_nacianceno]]`→`[[san_gregorio_nacianceno]]`, `[[teresa_de_lisieux]]`→`[[santa_teresa_de_lisieux]]`, `[[tomás_de_aquino]]`→`[[santo_tomás_de_aquino]]`, `[[pablo]]`→`[[san_pablo]]`. **Conceptos:** `[[theosis]]`→`[[divinización]]` (4), `[[depositum_fidei]]`→`[[depósito_de_la_fe]]` (4), `[[cuerpo_humano]]`→`[[cuerpo]]` (4), `[[dones_infusos]]`→`[[dones_del_espíritu_santo]]` (4), `[[actos_intrinsecamente_malos]]`→`[[intrinsece_malum]]` (2), `[[laico]]`→`[[laicos]]` (4), `[[constituciones]]`→`[[constituciones_legionarios_de_cristo]]` (4), `[[naturaleza_divina_de_cristo]]`→`[[divinidad_de_cristo]]` (4), `[[cultura_cero_abusos]]`→`[[cultura_cero_abuso]]` (3), `[[disparidad_de_cultos]]`→`[[disparidad_de_culto]]` (1). **Variantes de número** (singular canónico, alias para mantener el plural en la frase): `[[hábitos]]`→`[[hábito]]` (4), `[[tiempos]]`→`[[tiempo]]` (3), `[[enemigos]]`→`[[enemigo]]` (3), `[[credos]]`→`[[credo]]` (2), `[[diáconos]]`→`[[diácono]]` (2), `[[neófitos]]`→`[[neófito]]` (2), `[[niños]]`→`[[niño]]` (1). **No retargeteados:** `[[christifideles_laici]]` — no existe artículo ni documento descriptivo: es la exhortación apostólica *Christifideles laici*, que pide artículo de documento propio; `[[comunión_y_liberación]]` y `[[comunion_y_liberacion]]` — nombre oficial español del movimiento, registrado como `aliases` de `[[comunione_e_liberazione]]` (decisión del 2026-11-06, no se reabre); `[[rescate]]` — concepto bíblico propio (λύτρον, Mc 10,45) distinto de `[[redencion_de_cristo]]`, que ya lo enumera entre sus conceptos relacionados; `[[culpa]]` y `[[simbolismo]]` — justificados en la nota anterior. Queda anotada una **duplicación pendiente**: `[[divinización]]` (2026-09-15) y `[[teosis_divinizacion]]` (2026-11-22) cubren el mismo concepto y deberían fusionarse; el retarget se hizo al primero por coherencia con el criterio ya registrado (línea de los resúmenes de Giussani), sin tocar el contenido. Medición tras el lote: **3.571 huérfanos únicos** (antes, 3.597).
>
> **Actualización 2026-11-23 (ter) — revisión de los 7 huérfanos dudosos del lote 0:** antes de retargetear se revisaron las menciones reales en `wiki/`. **Retargets aplicados:** `[[presencia]]` → `[[presencia_de_cristo]]` en `identificación_con_cristo` y en los resúmenes de Giussani (Tischreden 29 y 99), donde «la Presenza» es la presencia de Cristo y no el ejercicio ascético de `[[presencia_de_dios]]`; `[[doctrina]]` → `[[enseñanza_de_cristo]]` («la totalidad de su doctrina», `encuentro_personal_con_cristo`) y → `[[depósito_de_la_fe]]` en el prefacio de Brazos (la doctrina nicena como regla de lectura) y en Grunow (el lenguaje doctrinal de lo que la Iglesia cree); `[[infancia]]` → `[[niño]]` en los cuatro resúmenes de EAC-12 (la infancia como etapa y figura del discípulo, no `[[infancia_espiritual]]`); `[[noviazgo_mistico]]`/`[[noviazgo_místico]]` → `[[cristo_esposo]]` (Pitre y Alexander: Jesús como Esposo divino de Israel); `[[inmutabilidad_de_la_doctrina]]` → `[[desarrollo_doctrinal]]` en los dos capítulos del Denzinger (la fe que no cambia junto al crecimiento orgánico del dogma). El `[[simbolismo]]` del pasaje de `marxismo` era un enlace mal formado y se retiró, quedando texto plano. **Se conservan como forward references, sin retarget:** `[[culpa]]` — concepto propio, distinto de `[[pecado]]` y de `[[pena]]` (reo de culpa / reo de pena; desorden objetivo frente a culpa del sujeto) y sin canónico que lo cubra; y `[[simbolismo]]` — el símbolo como unidad de espíritu y materia (Guardini, liturgia) no es el `[[símbolo]]` de fe (*symbolum*), que es el artículo existente. Ambos quedan como candidatos a artículo propio, no como errores de enlace.
>
> **Actualización 2026-11-23 — 15 huérfanos resueltos con artículo propio (tercer lote):** se crean, en `wiki/conceptos/`, `[[diablo]]`, `[[sepulcro_vacio]]`, `[[nombre_de_jesus]]`, `[[confesion_de_los_pecados]]`, `[[pudor_sexual]]`, `[[transmision_de_la_fe]]`, `[[concepcion_virginal_de_jesus]]`, `[[vida_mistica]]`, `[[aseidad]]`, `[[monacato_occidental]]`, `[[delitos_contra_la_eucaristia]]` y `[[mision_sacerdotal_de_los_padres]]`; y, en `wiki/personas/`, `[[san_gregorio_de_nisa]]`, `[[san_clemente_romano]]` y `[[santa_margarita_maria_alacoque]]`. Citas verificadas en CEC (párrafos concretos), CIC c. 1367, *Dei Verbum* 22, TPCr, Rivero, VocTeoBib, *Jesús de Nazaret* I, *Compendio de la Doctrina Social* y la homilía de León XIV en Gran Canaria. **No se duplican** los huérfanos que ya tenían artículo canónico con otro nombre: `[[juan_duns_scoto]]` → `duns_escoto`, `[[santa_faustina]]` → `santa_faustina_kowalska`, `[[san_jose_cottolengo]]` → `san_giuseppe_benedetto_cottolengo`, `[[san_alfonso_maria_de_ligorio]]` → `san_alfonso_maría_de_ligorio`, `[[ninez_espiritual]]` → `infancia_espiritual`, `[[frutos_del_espiritu]]` → `frutos_del_espíritu_santo`, `[[traduccion_de_la_biblia]]` → `traducciones_bíblicas` y `[[cantar_de_los_cantares]]` (ya existente). Se retargeteó el enlace de `[[san_basilio]]` a `[[san_gregorio_de_nisa]]`. Medición tras el lote: **3.608 huérfanos únicos** (antes, 3.624).
>
> **Actualización 2026-11-22 — 32 huérfanos resueltos con artículo propio (dos lotes):** se crean, en `wiki/conceptos/`, `[[gracia_de_adopcion]]`, `[[redencion_de_cristo]]` (resuelve también la variante sin tilde), `[[perdon_de_pecados]]`, `[[dolor_de_los_pecados]]` (resuelve además `[[dolor_del_pecado]]`), `[[plenitud_de_gracia]]`, `[[merito_sobrenatural]]`, `[[concilios_cristologicos]]`, `[[teosis_divinizacion]]`, `[[sacrificio_de_isaac]]`, `[[natividad_de_cristo]]`, `[[pecados_que_claman_al_cielo]]`, `[[virtudes_adquiridas]]`, `[[moral_sexual]]`, `[[absolutos_morales]]`, `[[libertad_de_conciencia]]`, `[[orden_moral]]`, `[[milagros_de_jesus]]`, `[[reino_de_los_cielos]]`, `[[vida_publica_de_cristo]]`, `[[palabras_de_cristo_en_la_cruz]]`, `[[dios_con_nosotros]]`, `[[evangelio_de_lucas]]`, `[[misterios_de_la_fe]]`, `[[persona_de_cristo]]`, `[[dualidad_cristologica]]`, `[[filiacion_divina_de_cristo]]`, `[[curaciones_de_cristo]]` y `[[mision_profetica_de_cristo]]`; y, en `wiki/personas/`, `[[san_bernardo_de_clairvaux]]` (resuelve también `[[san_bernardo_de_claraval]]` y `[[san_bernardo_de_la_clarvaux]]`), `[[san_basilio]]`, `[[alcuino_de_york]]` y `[[pablo_vi]]`. Todos con citas verificadas en CEC, VocTeoBib, SmTh, TPCr, *Veritatis Splendor* y Rivero. Medición tras los dos lotes: **3.624 huérfanos únicos** (antes, 3.738 registrados). No se han sembrado huérfanos nuevos en este lote: los enlaces de los artículos nuevos se han retargeteado a canónicos existentes cuando la variante ya tenía artículo.
>
> **Actualización 2026-11-21 (LGR21) — +46 huérfanos nuevos sembrados:** procesada *Lenten Gospel Reflections* (Cuaresma 2021, 64 resúmenes y 4 artículos enriquecidos), quedan registrados como forward references 49 enlaces sin artículo, de los que 46 son nuevos; `diablo`, `judas` y `regla_de_oro` ya estaban registrados y solo suman referencias. **Retargets aplicados** en los resúmenes a canónicos existentes: `san_agustín`→[[agustín_de_hipona]], `tolkien`→[[j_r_r_tolkien]], `maría_magdalena`→[[santa_maría_magdalena]], `sepultura`→[[sepultura_de_cristo]], `pilato`→[[poncio_pilato]], `primacía_de_pedro`→[[primacía_petrina]], `falso_yo`/`yo`→[[verdadero_y_falso_yo]], `chesed`→[[hesed]], `dignidad`→[[dignidad_humana]], `mediación`→[[mediación_de_maría]], `infidelidad`→[[alianza_e_infidelidad]], `liderazgo_religioso`→[[liderazgo]] y `rene_girard`→`rené_girard` (corrección de tilde). Ver sección «Sembrados por LGR21 (2026-11-21)».

> **Actualización 2026-11-21 (AMSh) — +2 huérfanos sembrados:** procesada *A Month With Archbishop Fulton Sheen* (36/36 resúmenes, 3 artículos enriquecidos), se siembran `[[buen_ladrón]]` (día 2, Lc 23,43) y `[[regla_de_oro]]` (día 19) como forward references; ambos carecen de artículo y no se ha hallado variante canónico. **Retargets aplicados** en resúmenes e índice de la fuente: `Dios`→[[dios]], `padrenuestro`→[[padre_nuestro]], `mujer_del_pozo`→[[mujer_samaritana]], `buena_noticia`→[[evangelio]], `causa_de_santidad`→[[canonización]], `templo_de_dios`→[[templo_del_espíritu_santo]], `abandono_en_la_voluntad_de_dios`→[[abandono_en_dios]], `perseverancia_en_la_oración`→[[perseverancia]], y corregido el typo `adoraución_eucarística`→[[adoración_eucarística]]. Los ya registrados `decisión`, `diablo`, `dones`, `doxología` e `ídolo` solo suman referencias. Medición global tras el lote: **3.584 huérfanos únicos** (el detector anterior a esta actualización daba 3.584; el registro acumulativo no se ha regenerado para no perder las notas históricas).

> **Actualización 2026-11-22 (IFT) — 4 huérfanos nuevos sembrados:** procesada *In the Fullness of Time* (Fulton J. Sheen, 32/32 resúmenes y 6 artículos enriquecidos), quedan como forward references `[[ciencia_de_la_cruz]]` (caps. XIV y XXVI), `[[cooperación_a_la_gracia]]` (cap. XIII), `[[queja]]` (cap. XX) y `[[teilhard_de_chardin]]` (cap. XVI, persona sin artículo; conviene crearla con el capítulo XVI como base y la cautela de que Sheen expone como simpatizante). **Retargets aplicados** en resúmenes y documento descriptivo a canónicos existentes: `This_Is_My_Body`→[[eucaristía]], `mystici_corporis`→[[iglesia_cuerpo_místico]], `gracia_y_naturaleza`→[[naturaleza_y_gracia]], `contemplación_y_acción`→[[contemplación]], `fe_y_ciencia`→[[ciencia_y_fe]], `necedad_de_la_cruz`→[[necedad]], `sufrimiento_de_cristo`→[[sufrimiento_cristiano]], `desprecio_del_mundo`→[[contemptus_mundi]] y `consuelo`→[[consolación]].

> **Actualización 2026-11-22 (LFL) — sin huérfanos nuevos:** procesada *Light from Light* (Robert Barron, 9/9 resúmenes y 5 artículos enriquecidos), todos los wikilinks del índice raw, del documento descriptivo y de los resúmenes apuntan a canónicos existentes. **Retargets aplicados en el índice raw** para evitar duplicados: `argumento_ontológico`→[[existencia_de_dios]], `atanasio`→[[san_atanasio]], `christus_victor`→[[victoria_de_cristo]], `desarrollo_del_dogma`→[[desarrollo_doctrinal]], `dios_creador` y `dios_uno`→[[dios]], `divinidad_del_espíritu_santo`→[[espíritu_santo]], `esperanza_de_salvación`→[[esperanza_cristiana]], `eternidad_de_dios`→[[eternidad_divina]], `experiencia_religiosa`→[[experiencia]], `inmutabilidad_de_dios`→[[inmutabilidad_divina]], `nombre_de_jesús`→[[jesús]], `sepulcro_vacío`→[[resurrección_de_cristo]], `sepultura_de_jesús`→[[pasión_de_cristo]], `tentación_de_jesús`→[[tentación_de_cristo]] y `trascendencia_de_dios`→[[trascendencia_divina]].

> **Actualización 2026-11-07 (lote 21, JvC) — 2 huérfanos resueltos y 1 sembrado:** se crean los artículos de persona `[[epicteto]]` (resuelve el huérfano homónimo y su variante sin tilde) y `[[séneca]]` (resuelve `[[seneca]]`, que el detector normaliza) desde *El joven de carácter* (JvC); en el mismo lote se crean `[[barlaam]]`, `[[macario]]`, `[[san_columbano]]`, `[[régulo]]`, `[[demóstenes]]`, `[[colón]]` y `[[napoleón]]`, y se enriquecen con JvC `[[santa_catalina_de_siena]]`, `[[tomás_de_kempis]]`, `[[sócrates]]`, `[[moisés]]` y `[[santo_tomás_de_aquino]]`. Queda sembrado `[[estoicismo]]` (ya registrado desde EAC-22). Medición global tras el lote: **3.575 huérfanos únicos**.
> **Actualización 2026-11-07 (lote 20) — `[[tolerancia]]` resuelto (4 refs):** artículo en `wiki/conceptos/tolerancia.md` con la distinción de tres niveles (virtud de la paciencia, principio jurídico de no coacción, ideología de privatización) y sección `## Juicio antropológico y moral` que arranca del CEC §§ 2104-2109. Fuentes: CEC, DH, CIC 748, SmTh II-II q.128 y q.136, Barron (AR cap. 3), de Lubac (PF 13), Loring, *Elegidos en Cristo* IX, HI 37 y EAC-10. Sembrados: ninguno.
> **Actualización 2026-11-07 (lote 19) — `[[cristiandad]]` resuelto (5 refs):** artículo en `wiki/conceptos/cristiandad.md` con HI caps. 18/20/26, EAC cap. 7, *Antología del delegado pontificio*, Pinkaers VIII y Konner XIII. Sembrados desde él y pendientes: `[[monacato_occidental]]`.
> **Actualización 2026-11-07 (lote 18) — `[[isaac]]`, `[[jacob]]` y `[[josé]]` resueltos:** tres artículos nuevos en `wiki/personas/` que completan el ciclo patriarcal sembrado desde `patriarcas.md`. Fuentes: CEC §§ 205/269/312-313/431/2572-2573/2592, *Vocabulario de Teología Bíblica* («Bendición», «Egipto») e IAT cap. 24 § 1. No dejan huérfanos nuevos: todos sus enlaces apuntan a artículos existentes.
> **Actualización 2026-11-07 (lote 17, continuación) — `[[patriarcas]]` resuelto (7 refs):** artículo nuevo en `wiki/conceptos/patriarcas.md`, construido sobre IAT cap. 24 § 1 (relato, problemas históricos, Bright, Thompson/Van Seters y los seis argumentos de Ramsey) y CEC §§ 59/145-147/2570-2572; enlaza a [[historia_de_israel]] y [[abraham]]. Sembrados desde él y pendientes de creación: `[[isaac]]`, `[[jacob]]` y `[[josé]]`. Total detectado tras el lote: **3567**.
> **Actualización 2026-11-07 (lote 17) — 7 huérfanos resueltos con artículo propio y 3 sembrados:** resueltos `[[saúl]]` (10 refs; person. 1 Sm 8-31, IAT cap. 25 y 2SamBr 1), `[[natán]]` (8; 2 Sm 7 y 12, oráculo dinástico y parábola del pobre), `[[betsabé]]` (5; 2 Sm 11-12 y Mt 1,6), `[[marana_tha]]` (5; CEC 1403/2817-2818, VocTeoBib «Señor», IST cap. 1 y *Didaché* X,6), `[[disputa_de_auxiliis]]` (5; Denzinger D-1090/D-1096/D-1097 con las notas de Inocencio XII a Benedicto XIV), `[[memorial]]` (4; CEC 1353-1367/1402-1405, VocTeoBib «Memoria», IST) y `[[siervo_sufriente]]` (4; los cuatro cantos de Is 42-53, VocTeoBib «Siervo de Yahveh» y CEC 440). Sembrados desde esos artículos y pendientes de creación: `[[samuel]]`, `[[jonatán]]` y `[[báñez]]`. Nota: los nombres con tilde (`saúl`, `natán`, `betsabé`) resuelven además las variantes registradas sin tilde, porque el detector normaliza NFD.
> **Actualización 2026-11-06 — tabla regenerada íntegramente:** 3.738 huérfanos registrados (3.739 detectados), tras los lotes 10 y 11 de cobertura de esta sesión. Sustituye los conteos de 2026-08-23.
> **Actualización 2026-11-06 (lote 16) — `[[jueces]]` resuelto y 2 sembrados:** artículo nuevo en `wiki/conceptos/jueces.md`, construido sobre IAT (cap. 13 «Leyendo la Historia», cap. 17 «Historia del movimiento profético I» y «Los orígenes de Israel», con la crítica a la anfictionía de Noth). Sembrados desde él: `[[débora]]` y `[[samuel]]`; `[[saúl]]` ya estaba registrado. El CEC no trata la institución y el VocTeoBib solo tiene la voz «juicio» (concepto distinto), de modo que el artículo se apoya en IAT y en el texto bíblico.
> **Actualización 2026-11-06 (lote 14, BWC) — 2 huérfanos resueltos, 8 artículos enriquecidos y 1 sembrado:** resueltos con artículo propio `[[pesebre]]` (8 refs) y `[[buey_y_asno]]` (7), y enriquecidos con sección «Según The Blessing of Christmas (BWC)» los ya existentes `[[navidad]]`, `[[adviento]]`, `[[encarnación]]`, `[[genealogía_de_cristo]]`, `[[gloria_de_dios]]`, `[[luz]]`, `[[paz]]` y `[[silencio]]`. Artículo descriptivo: [[the_blessing_of_christmas]]. Queda sembrado y pendiente `[[árbol_de_la_vida]]` (BWC 3: el árbol del paraíso redescubierto, la cruz y el altar). **No** se siembran `[[isabel_de_hungría]]` ni `[[estrella_de_belén]]`: la persona canónica es `santa_isabel_de_hungría` y el concepto `estrella_de_belen` (sin tilde), enlazados con su nombre de archivo real.
> **Actualización 2026-11-06 (lote 13) — 4 huérfanos resueltos y 9 sembrados:** resueltos `[[realeza]]` (7 refs), `[[historia_de_israel]]` (5), `[[suicidio]]` (5) y `[[teología_pastoral]]` (5), con artículos en `wiki/conceptos/`. Enlaces nuevos sin artículo, sembrados como forward references desde esos artículos y pendientes de creación: `[[jueces]]`, `[[patriarcas]]`, `[[saúl]]`, `[[natán]]`, `[[jeroboán]]`, `[[diáspora]]`, `[[infidelidad]]`, `[[amor_a_sí_mismo]]`, `[[oración_por_los_difuntos]]`. Los ya existentes como persona bíblica pero con nombre sin tilde (`abraham.md`, `saul` inexistente, `jeroboam.md`) se enlazan por su nombre de archivo canónico cuando se creen.
> **Actualización 2026-11-06 (lote 12, cierre de jornada) — 6 huérfanos resueltos con artículo propio:** `[[molinismo]]` (5 refs; Denzinger D-1090/D-1096/D-1097 y notas con Clemente XII y Benedicto XIV), `[[positivismo_lógico]]` (6; EAC-17 cap. 16 y *Arguing Religion* cap. 2), `[[crisis_de_los_abusos]]` (7; LSC y VJyS), `[[ambiente_cristiano]]` (7; PWL II §5 y EAC), `[[urías]]` (6) y `[[abner]]` (5) (2 Samuel Barron). Además, `[[comunión_y_liberación]]` **no se retargetea**: es nombre oficial en español del movimiento, registrado ahora como `aliases` de [[comunione_e_liberazione]]; el detector lo seguirá contando mientras solo coteje nombres de archivo. Quedan como candidatos inmediatos `[[realeza]]` —distinto de [[realeza_de_cristo]]—, `[[historia_de_israel]]`, `[[suicidio]]`, `[[teología_pastoral]]`, `[[cristiandad]]`, `[[catolicismo]]` y las personas `[[patriarcas]]` y `[[jueces]]`.

> Generado originalmente: 2026-06-19
> **Actualización 2026-10-26 — Lote 9 de cobertura de huérfanos de mayor densidad:** se crean 2 artículos nuevos —[[gracia_eficaz]] (Denzinger D-1090/D-1097, SmTh Iª-IIª q.111-112, TPCr, ciencia media) y [[primacía_de_la_gracia]] (CEC §§2001/2022, EG 112, 2SamBr, Pinckaers, CLC-2020 55, CVV-2020 386, EFRC 22)— y se aplican 5 retargets a canónicos (`cristo_jesus`→[[jesucrito]], `constituciones_de_la_legion_de_cristo`→[[constituciones_legionarios_de_cristo]], `esposa_de_cristo`→[[iglesia_esposa]], `naturaleza_de_cristo`→[[unión_hipostática]], `pecado_contra_la_castidad`→[[lujuria]]); **no se aplica retarget a `amor_de_cristo` (conservado como referencia prospectiva por distinción theologal: "amor de Cristo" = amor que Cristo tiene por nosotros, distinto de "amor a Cristo" = amor que tenemos nosotros hacia Él*); ver sección «Resueltos por cobertura de huérfanos de mayor densidad (lote 9, 2026-10-26)».
> **Actualización 2026-10-26 — 2 Samuel (Barron) [2SamBr]:** se siembran 28 huérfanos (13 conceptos y 15 personas) desde el índice raw, el documento [[segundo_libro_de_samuel_barron]] y el enriquecimiento de [[david]]; se aplican 2 retargets (`[[elección_divina]]`→[[eleccion_divina]], `[[lealtad]]`→[[fidelidad]]) en el índice de la fuente; ver sección «Sembrados por el procesamiento de 2 Samuel (2SamBr) — Robert Barron (2026-10-26)».
> **Actualización 2026-10-20 — Lotes 7-8 de cobertura de huérfanos de mayor densidad:** resueltos 5 (`pranayama`, `josue`, `estudio`, `discapacidad`, `conversion_personal`) con 5 artículos nuevos; sembrados 2 (`río_jordán`, `jericó`); retarget de `[[conversión personal]]` → `[[conversión_personal]]`; ver sección «Resueltos por cobertura de huérfanos de mayor densidad (lote 7, 2026-10-20)».
> **Actualización 2026-10-20 — Análisis cultural de Corazón (COR):** se siembran 9 huérfanos intencionales (`luto`, `estudio`, `desinterés`, `mala_compañía`, `garibaldi`, `cavour`, `mazzini`, `víctor_manuel_ii`; `generosidad` ya estaba registrado) y se documentan los retargets aplicados en el índice de la obra; ver sección «Sembrados por el análisis cultural de Corazón (COR) — Edmondo De Amicis (2026-10-20)».
> **Actualización 2026-10-19 — IAT (Sicre):** 3 artículos nuevos ([[pentateuco]], [[historia_deuteronomista]], [[guerra_santa]]) y 7 huérfanos sembrados (`conquista_de_canaán`, `deuteronomio`, `historia_de_israel`, `josué`, `jueces`, `profetismo`, `salomón`); total detectado por el script: **3.639**. Ver sección «Sembrados por el procesamiento de Introducción al Antiguo Testamento (IAT)».
> Última actualización: **2026-10-16 — Cobertura de huérfanos de mayor densidad: 5 artículos nuevos (`[[encuentro_con_dios]]`, `[[distancia]]`, `[[insatisfacción]]`, `[[sentimentalismo]]`, `[[beatificación]]`) y 7 retargets a canónicos (padre→`[[padres_y_padre]]`/`[[dios_padre]]`, CIC→`[[código_de_derecho_canónico]]`, SST→`[[sacramentorum_sanctitatis_tutela]]`, SST-2010→`[[normae_de_gravioribus_delictis]]`, bien→`[[bondad]]`, pecado_grave→`[[pecado_mortal]]`, ateísmo_práctico→`[[ateísmo]]`); 1 huérfano nuevo sembrado (`[[dicasterio_de_las_causas_de_los_santos]]`); ver sección «Resueltos por cobertura de huérfanos de mayor densidad (2026-10-16)». 2026-10-16 — Cierre de Il rischio educativo (IRE, Giussani): resúmenes 4/4 completados; 2 huérfanos nuevos sembrados (`[[estupor_filosófico]]`, `[[pregunta]]` desde `estupor.md`), `[[problema]]` ya registrado con +1 conteo, retargets `[[Luigi_Giussani]]`→`[[luigi_giussani]]` y retiro de `[[Giussani_CL]]` (lote sin artículo propio; texto plano) en el documento IRE; ver sección «Sembrados por el procesamiento de Il rischio educativo (IRE) — L. Giussani». 2026-10-13 — Incorporación de Pureza y hermosura (PyH, Mons. Tihámer Tóth): procesamiento integral (índice, 1 documento, 2 personas, 1 concepto nuevo `[[enfermedad_venérea]]`, 28 conceptos enriquecidos, 11 resúmenes) que siembra 40 huérfanos nuevos (blanca_de_castilla, san_luis, caída, sífilis, eve_lavalliere, séneca, contagio_moral, candor, encíclica, adaptación, misterio_sagrado, menstruación, primer_amor, fantasía, cornelia, gracos, leonardo_da_vinci, judas, pietro_bandinelli, ciencia_medica_y_castidad, fray_luis_de_leon, susana, santas_ines_lucia_agueda_y_cecilia, santa_fausta, epicteto, alejandro_magno, diogenes, isabel_clara_eugenia, lecturas, espectáculos, teatro, baile, moda, vida_higienica, postrimerías, maria_teresa_de_austria, blanca_de_navarra, schiller, cicerón, goethe); retargets virtud_cristiana→virtudes_cristianas, Santísima_Virgen_María→virgen_maría, seducción_pecaminosa→seducción; ver sección «Sembrados por el procesamiento de Pureza y hermosura (PyH) — Mons. Tihámer Tóth». 2026-10-11 — Procesamiento de Realtà e giovinezza. La sfida (REG, Giussani): siembra ~33 huérfanos nuevos desde el documento, 15 conceptos, 20 enriquecidos y 23 resúmenes (hipotesis_positiva, insatisfacción, educabilidad, distracción, padre, tedio, etc.); retargets incontro→encuentro, fede→fe, ideale→ideal, sogno→sueño, noia→tedio, maturità→madurez, religiosidad→religiosidad_natural; ver sección «Sembrados por el procesamiento de Realtà e giovinezza. La sfida (REG)». 2026-10-10 — Procesamiento de Il miracolo dell'ospitalità (MDO, Giussani): siembra 12 huérfanos nuevos (trascendencia, sacralidad_de_la_vida, discapacidad, fragmentación, imitación_de_dios, don_total_de_sí, ser_padre, agradecimiento, levadura_de_la_gratuidad, refectorio, historia, voto_de_caridad); resuelve `[[nada]]` y `[[destino]]` con artículos nuevos y aplica retargets a canónicos; ver sección «Sembrados por el procesamiento de Il miracolo dell'ospitalità (MDO)». 2026-09-18 — Procesamiento de Dare la vita per l'opera di un Altro (DLV, Giussani): siembra 2 huérfanos nuevos (compasión_de_cristo, cristo_en_cruz; ver sección «Sembrados por el procesamiento de Dare la vita per l'opera di un Altro (DLV) (2026-09-18)»); los 14 artículos nuevos (ontología, estupor, cuerpo_tangible_de_cristo, mentalidad, valor_de_la_persona, panteísmo, letizia, cristo_todo_en_todos, destino_del_hombre, paternidad_de_dios, tischreden, violencia, maestro_y_padre, cristo_resucitado) resuelven los huérfanos correspondientes (estupor y violencia ya registrados). 2026-09-17 — Lote 7 de cobertura de alta densidad: resuelve 20 huérfanos (1 artículo nuevo: meditación_trascendental; 19 retargets a canónicos, incl. el polisémico proceso→proceso_canónico/proceso_de_jesús); retipográfico juvenescit_ecclesia→iuvenescit_ecclesia (huérfano intencional); ver sección «Resueltos por cobertura de alta densidad (lote 7, 2026-09-17)». Lote 6: resuelve 19 huérfanos (7 artículos nuevos: nueva_era, kundalini, reencarnación, genio_femenino, ocultismo, gurúes, mulieris_dignitatem [documento], san_juan_xxiii [persona]; 12 retargets a canónicos); ver sección «Resueltos por cobertura de alta densidad (lote 6, 2026-09-17)». Procesamiento de Perché la Chiesa (PLDC, Giussani): siembra 4 huérfanos nuevos (percorso, céntuplo, cristo_metodo, verifica); [[merito]] se retargeta a mérito y [[esperienza_elementale]] se retargeta a experiencia_elemental (ambos canónicos); ver sección «Sembrados por el procesamiento de Perché la Chiesa (PLDC) (2026-09-17)». 2026-09-14 — Resúmenes de God Is Near Us (GINU, Ratzinger): completan 15/15 y siembran 7 huérfanos nuevos (catolicismo, dios_con_nosotros, iglesia_del_sufrimiento, sinagoga, statio, sustancia, transignificación; ver sección «Sembrados por los resúmenes de God Is Near Us (GINU) (2026-09-14)»); [[reencarnación]] y [[utopía]] se referencian desde GINU 13 sin duplicar el registro. 2026-09-12 — Procesamiento de Il senso religioso (SR, Giussani): siembra 1 huérfano nuevo (estupor, forward reference desde [[atención]]; el artículo [[asombro]] ya cubre el «estupor de la presencia»; [[violencia]], sembrado en totalitarismo e ideología, ya estaba registrado; ver sección «Sembrados por el procesamiento de Il senso religioso (SR)»). 2026-09-11 — Artículos de persona de Evangelization & Culture n.º 23 «Prayer» (EAC-23): siembran 6 huérfanos nuevos (orden_de_los_predicadores, tradición_dominicana, padre_pio, fe_y_duda, literatura_y_fe, purificación_espiritual; ver sección «Sembrados por los artículos de persona de Evangelization & Culture n.º 23 «Prayer»»); retargets testimonio_contemporáneo→testimonio_cristiano y poesía_contemporánea→poesía; añade referencias a temporalidad (ya registrado); el enriquecimiento de los conceptos del número siembra maría_desatanudos (ver sección «Sembrados por el enriquecimiento de conceptos con EAC-23 «Prayer»»). 2026-09-10 — Clúster Legión/Regnum Christi resuelto íntegramente (21 huérfanos: 4 artículos nuevos —legionarios_de_cristo, consagradas_del_regnum_christi, laicos_consagrados_del_regnum_christi, legionarios_ancianos— y 17 retargets a canónicos; ver sección «Resueltos por el procesamiento del clúster Legión/Regnum Christi (2026-09-10)»). Procesamiento de Evangelization & Culture n.º 22 «Courage» (EAC-22): siembra 5 huérfanos nuevos (conversión_de_san_pedro, cultura_de_la_autoinvención, estoicismo, hans_urs_von_balthasar, jose_maria_escriva; ver sección «Sembrados por el procesamiento de Evangelization & Culture n.º 22 «Courage»»); retargets teo-drama→theo-drama y teodramática_de_hans_urs_von_balthasar→theo-drama; añade referencias a diálogo_iglesia_mundo (ya registrado). 2026-09-09 — Procesamiento de Evangelization & Culture n.º 21 «Democracy» (EAC-21): siembra 16 huérfanos nuevos (participación_política, peregrinación_eclesial, ciudad_de_dios_y_ciudad_terrenal, gobierno_limitado, igualdad_humana, legitimidad_política, orden_moral_natural, separación_de_poderes, virtud_cívica, conservadurismo, cristianos_de_oriente, cultura_contemporánea, derechos_naturales, dostoievski, kody_w_cooper, winston_churchill; ver sección «Sembrados por el procesamiento de Evangelization & Culture n.º 21 «Democracy»»); retargets tolstói→león_tolstoy, deificación→divinización, persecución_religiosa→persecución y santa_teresa_de_ávila→santa_teresa_de_jesús; se retira [[iraq]] (nombre de lugar). 2026-09-07 — EAC-19 (procesamiento completo): siembra 22 huérfanos nuevos (anestesia_espiritual, angustia_espiritual, conflicto, conflicto_humano, creación_del_alma, cultura_católica, deseo_rectamente_ordenado, enfermedad_mental, ex_corde_ecclesiae, falsos_profetas, formación_del_carácter, heridas_familiares, jerarquía_de_bienes, mente_humana, pintura, progreso, reduccionismo, responsabilidad_moral, sigmund_freud, trivium, utopía, word_on_fire_institute; subcreación, sembrado por los artículos de persona, queda resuelto el mismo día con la creación de su artículo; ver secciones EAC-19). 2026-09-05 — Procesamiento de Evangelization & Culture n.º 18 «Conversión» (EAC-18): siembra 13 huérfanos nuevos (ver sección «Sembrados por el procesamiento de Evangelization & Culture n.º 18 «Conversión»»); retarget auto-donación → donación_de_sí; se resuelve conversión_continua con la creación de su artículo. 2026-09-05/06 — Resúmenes de cuatro fuentes legionarias: Informe-2020 (29), informe-comisión-abusos-es-1941-2019 (14), Sapientia Christi - Ratio studiorum (22) e Informe abusos Legionarios de Cristo_ Conv (55): 120 huérfanos nuevos sembrados (ver sección «Sembrados por los resúmenes de las fuentes de abusos y de la Sapientia Christi (2026-09-05/06)»). 2026-09-02 — Procesamiento de Evangelization & Culture n.º 17 «Education» (EAC-17): siembra 2 huérfanos nuevos (trascendentales, bien_supremo; ver sección «Sembrados por el procesamiento de Evangelization & Culture n.º 17 «Education»»). — Resúmenes de Evangelization & Culture n.º 16 «Benedict XVI» (EAC-16): los 22 resúmenes se completan y siembran 49 huérfanos nuevos (ver sección «Sembrados por los resúmenes de Evangelization & Culture n.º 16 «Benedict XVI»»); se corrigen 10 variantes (papa_benedicto_xvi→benedicto_xvi; segundo_concilio_vaticano→concilio_vaticano_ii; de_lubac→henri_de_lubac; san_benito_de_nursia→san_benito; teo-drama→teodrama; persona→persona_divina/persona_humana; relación→relaciones_trinitarias; verdad_en_el_amor→verdad_en_la_caridad; cristo_centro→cristocentrismo; iglesia_una_santa_católica_apostólica→notas_de_la_iglesia; dignidad→dignidad_humana; gracia; curiaño_litúrgico→año_litúrgico; adores→belleza). 2026-09-02 — Procesamiento de Evangelization & Culture n.º 15 «Suffering» (EAC-15): siembra 25 huérfanos nuevos (ver sección «Sembrados por el procesamiento de Evangelization & Culture n.º 15 «Suffering»»); se corrigen 6 variantes (cruz_de_cristo→cruz; amor_por_los_enemigos→amor_al_enemigo; sufrimiento_de_cristo→sufrimiento_cristiano; acompañamiento→acompañamiento_pastoral; san_juan_pablo_ii→juan_pablo_ii; incarnación→encarnación). 2026-08-31 — Procesamiento de Evangelization & Culture n.º 14 «Joy» (EAC-14): siembra 2 huérfanos nuevos (condición_humana, univocidad; ver sección «Sembrados por el procesamiento de Evangelization & Culture n.º 14 «Joy»»); se corrigen 2 variantes (cinema_y_fe→cine; persecución_religiosa→persecución). 2026-08-30 — Procesamiento de Evangelization & Culture n.º 13 «The Eucharist» (EAC-13): siembra 10 huérfanos nuevos (ver sección «Sembrados por el procesamiento de Evangelization & Culture n.º 13 «The Eucharist»»); se corrigen 3 variantes (santa_teresita_de_lisieux→santa_teresa_de_lisieux; sufrir→sufrimiento_redentor; santa_misa→misa). 2026-08-29 — Resúmenes de Paradoxes of Faith (PoF): 16/16 completados; siembran 22 huérfanos nuevos (ver sección «Sembrados por los resúmenes de Paradoxes of Faith»). Resúmenes de Para Salvarte (PS): 31/31 completados; siembran 30 huérfanos nuevos (ver sección «Sembrados por los resúmenes de Para Salvarte»). Resúmenes de Normae de delictis gravioribus (NDG): 47/47 completados; siembran 36 huérfanos nuevos (ver sección «Sembrados por los resúmenes de Normae de delictis gravioribus»). 2026-08-23 — Cobertura de huérfanos por lotes (de mayor a menor densidad), 5 lotes completados. L5: [[ocio]], [[recta_razón]], [[significado_nupcial_del_cuerpo]], [[antropología]]; retarget `[[prescripción_acción_penal]]` → [[prescripción_de_la_acción_criminal]]. L4: [[dicha]], [[espiritualización]], [[historia_de_la_iglesia]], [[moralidad_secular]]; retarget `[[cristo_cabeza_de_la_iglesia]]` → [[cabeza_de_la_iglesia]]. L3: [[pertenencia]], [[castigo]], [[problema_del_mal]], [[adulterio_en_el_corazón]], [[comunicación_y_transparencia]] (LC). L2: [[reinterpretación_tipológica]], [[autenticidad]], [[lenguaje]]; retargets noche_oscura_del_alma y pobreza_espiritual. L1: silencio_interior (18), conexión (13), coraje (11), razón_instrumental (11), valía_personal (10). Ver secciones «Resueltos por lote N». Tabla regenerada con el detector (total 1796).**
> Total de wikilinks huérfanos registrados: **3738** (pendientes de artículo; 2026-10-16: neto −11 por cobertura de mayor densidad — resueltos 12 (5 artículos nuevos: encuentro_con_dios, distancia, insatisfacción, sentimentalismo, beatificación; 7 retargets: padre, CIC, SST, SST-2010, bien, pecado_grave, ateísmo_práctico) y +1 sembrado (dicasterio_de_las_causas_de_los_santos); ver sección «Resueltos por cobertura de huérfanos de mayor densidad (2026-10-16)». 2026-10-16: +2 por IRE — `[[estupor_filosófico]]`, `[[pregunta]]`; ver sección «Sembrados por el procesamiento de Il rischio educativo (IRE) — L. Giussani». 2026-09-17: lote 5 de cobertura de alta densidad resuelve 5 — discipulos_de_cristo, santa_misa, santisimo_sacramento, maria_santisima (retargets) y yoga (artículo nuevo); ver sección «Resueltos por cobertura de alta densidad (lote 5, 2026-09-17)». 2026-09-17: lote 4 de cobertura de alta densidad resuelve 5 — santa_maria y dignidad_de_la_persona_humana y vigna (retargets) y noche y hinduismo (artículos nuevos); ver sección «Resueltos por cobertura de alta densidad (lote 4, 2026-09-17)». 2026-09-17: lote 3 de cobertura de alta densidad resuelve 5 por retarget — enfermedad_curacion, iglesia_catolica, san_juan_pablo_ii, congregacion_para_la_doctrina_de_la_fe, puro; ver sección «Resueltos por cobertura de alta densidad (lote 3, 2026-09-17)». 2026-09-17: lote 2 de cobertura de alta densidad resuelve 5 por retarget — satán, imagen, babel_babilonia, bestia_bestias, liberacion_libertad; ver sección «Resueltos por cobertura de alta densidad (lote 2, 2026-09-17)». 2026-09-17: lote 1 de cobertura de alta densidad resuelve 5 — reino, siervo_de_yahveh, dia_domini, prueba_tentacion (retargets) y penitencia_conversion (creación de penitencia_y_conversión); ver sección «Resueltos por cobertura de alta densidad (lote 1, 2026-09-17)». 2026-09-14: los resúmenes de God Is Near Us (GINU) siembran 7 huérfanos nuevos — catolicismo, dios_con_nosotros, iglesia_del_sufrimiento, sinagoga, statio, sustancia, transignificación; ver sección «Sembrados por los resúmenes de God Is Near Us (GINU) (2026-09-14)»; reencarnación y utopía ya estaban registrados. 2026-09-12: SR siembra 1 huérfano nuevo (`[[estupor]]`, ver sección «Sembrados por el procesamiento de Il senso religioso (SR)»); 2026-09-11 EAC-23 siembra 6 huérfanos nuevos — ver sección «Sembrados por los artículos de persona de Evangelization & Culture n.º 23 «Prayer»»; y +1 más como forward reference desde conceptos (`maría_desatanudos`, ver sección «Sembrados por el enriquecimiento de conceptos con EAC-23 «Prayer»»); 2026-09-10 EAC-22 siembra 5 huérfanos nuevos — ver sección «Sembrados por el procesamiento de Evangelization & Culture n.º 22 «Courage»»; detector 2026-08-14, excluido el falso positivo `[[concepto]]`; 2026-09-09 EAC-21 siembra 16 huérfanos nuevos — ver sección «Sembrados por el procesamiento de Evangelization & Culture n.º 21 «Democracy»»; 2026-09-07 EAC-19 completa: +22 nuevos y −1 resuelto (subcreación);EAC-3 introduce 9 huérfanos nuevos: `[[blas_pascal]]`, `[[nietzsche]]`, `[[nones]]`, `[[periferias]]`, `[[micro_moralidad]]`, `[[macro_moralidad]]`, `[[evangelización_digital]]` (ya creado), `[[videojuegos]]` (ya creado), `[[aristóteles]]` (ya creado); 7 artículos nuevos creados: san_isidoro_de_sevilla, fulton_sheen, george_orwell, robert_barron, evangelización_digital, videojuegos, aristóteles; EAC-9 introduce 3 huérfanos nuevos (2026-08-23): `[[conversión_cristiana]]`, `[[dana_gioia]]` (resuelto el mismo día con la creación de `wiki/personas/dana_gioia.md`), `[[milagros_de_jesús]]`; EAC-10 introduce 12 huérfanos nuevos (2026-08-23): ver sección correspondiente; 7 artículos nuevos creados: san_isidoro_de_sevilla, fulton_sheen, george_orwell, robert_barron, evangelización_digital, videojuegos, aristóteles; 2026-08-13: CBL introduce 3 huérfanos nuevos; 2026-08-14: 1 resuelto por renombrado de preexistencia_de_cristo → preexistencia_del_verbo; 2026-08-14: CEC Lote 1 introduce 2 huérfanos nuevos; 2026-08-14: CEC Lote 2 introduce 21 huérfanos nuevos; 2026-08-14: CEC Lote 3 introduce 16 huérfanos nuevos; 2026-08-14: se retira `[[templo_de_jerusalen]]` del registro del Lote 2 por no ser huérfano — existe `wiki/conceptos/templo_de_Jerusalén.md`; 2026-08-24: completado del procesamiento EAC-3 (Issue 3 «The Digital Age») introduce 1 huérfano nuevo intencional: `[[atención]]`, sembrado desde [[redes_sociales]] como forward reference
> Resueltos (acumulado; ver secciones «Resueltos…» y notas finales): +12 por cobertura de huérfanos de mayor densidad (2026-10-16): 5 artículos nuevos ([[encuentro_con_dios]], [[distancia]], [[insatisfacción]], [[sentimentalismo]], [[beatificación]]) y 7 retargets a canónicos (padre→[[padres_y_padre]]/[[dios_padre]], CIC→[[código_de_derecho_canónico]], SST→[[sacramentorum_sanctitatis_tutela]], SST-2010→[[normae_de_gravioribus_delictis]], bien→[[bondad]], pecado_grave→[[pecado_mortal]], ateísmo_práctico→[[ateísmo]]); +5 por lote 5 de cobertura de alta densidad (2026-09-17): discipulos_de_cristo→[[discípulo]], santa_misa (y «Santa Misa»)→[[misa]], santisimo_sacramento→[[eucaristía]], maria_santisima→[[maría]] (retargets) y [[yoga]] (artículo nuevo); +5 por lote 4 de cobertura de alta densidad (2026-09-17): santa_María→[[maría]], dignidad_de_la_persona_humana→[[dignidad_de_la_persona]], vigna→[[viña]] (retargets) y [[noche]] y [[hinduismo]] (artículos nuevos); +5 por lote 3 de cobertura de alta densidad (2026-09-17): enfermedad_curacion→[[enfermedad_y_curación]], iglesia_catolica→[[iglesia]], san_juan_pablo_ii→[[juan_pablo_ii]], congregacion_para_la_doctrina_de_la_fe→[[dicasterio_para_la_doctrina_de_la_fe]], puro→[[pureza]] (retargets a canónicos); +5 por lote 2 de cobertura de alta densidad (2026-09-17): satán→[[satanás]], imagen→[[imagen_de_dios]], babel_babilonia→[[babel]], bestia_bestias→[[bestia]], liberacion_libertad→[[liberación_y_libertad]] (retargets a canónicos); +5 por lote 1 de cobertura de alta densidad (2026-09-17): reino→[[reino_de_dios]], siervo_de_yahveh→[[siervo_de_yahvé]], dia_domini→[[día_del_señor]], prueba_tentacion→[[prueba_y_tentación]] (retargets) y penitencia_conversion→[[penitencia_y_conversión]] (artículo nuevo); 35+29+11+14+19+6+1 (6 en 2026-07-15/16 — ver sección final; 26 por re-auditoría 2026-08-01; 3 por BMV 2026-08-03; 29 por alta densidad 2026-08-03; 11 por alta densidad 2ª tanda 2026-08-03; 14 por alta densidad 3ª tanda 2026-08-03, neto −11; 19 por alta densidad 4ª tanda 2026-08-04; 6 por limpieza de paréntesis 2026-08-04, neto −5 por el re-sembrado de `[[respuesta_divina]]`; 1 por normalización de nombres con paréntesis 2026-08-08; +1 el 2026-08-23: `[[dana_gioia]]` resuelto con la creación de su artículo en `wiki/personas/`; +5 por lote 1 de alta densidad (2026-08-23): silencio_interior, conexión, coraje, razón_instrumental, valía_personal; +5 por lote 2 (2026-08-23): 3 artículos nuevos (reinterpretación_tipológica, autenticidad, lenguaje) y 2 retargets a artículos canónicos (noche_oscura_del_alma → noche_oscura; pobreza_espiritual → pobreza_de_espíritu); +5 por lote 3 (2026-08-23): pertenencia, castigo, problema_del_mal, adulterio_en_el_corazón y comunicación_y_transparencia); +5 por lote 4 (2026-08-23): dicha, espiritualización, historia_de_la_iglesia, moralidad_secular + retarget cristo_cabeza_de_la_iglesia → cabeza_de_la_iglesia); +5 por lote 5 (2026-08-23): ocio, recta_razón, significado_nupcial_del_cuerpo, antropología + retarget prescripción_acción_penal → prescripción_de_la_acción_criminal; +15 por lote 1 de cobertura de huérfanos de mayor densidad (2026-09-03): 6 artículos nuevos (donacion_mutua, juego, espiritualidad_del_cuerpo, evolución, mirada, maría) y 9 retargets a artículos canónicos (escritura_sagrada → sagrada_escritura; felicidad → felicidad_humana; indulgencia → indulgencias; infallibilidad → infalibilidad; potencia_apetitiva_y_cognoscitiva → potencias_del_alma; purgativa → vía_purgativa; ídolo → idolatría; fe_vs_razon → fe_y_razón; imaginación → imaginación)

## Metodología

Detección realizada con `scripts/detectar_huerfanos.py` sobre todo `wiki/`
(todos los subdirectorios, incluidos `wiki/Resúmenes/` recursivo). Se
extraen todos los wikilinks `[[nombre]]` (simples y con pipe `[[a|b]]`,
tomando el nombre base; se descarta `#sección`). Se normalizan acentos
(NFD) y se coteja la existencia del `.md` correspondiente en
`wiki/conceptos/`, `wiki/personas/`, `wiki/documentos/`,
`wiki/Espiritualidad_LC-wiki/`, `wiki/notas/` y `wiki/Resúmenes/` (los
resúmenes cuentan como destinos existentes, no como artículos). La
clasificación en categorías la realiza el script por palabras clave;
trasladada aquí con los conteos recalculados en esta re-auditoría
integral (2026-08-01).

Se consideran **falsos positivos** los wikilinks que no resuelven exactamente
(pero cuyo contenido existe bajo variante de acento/mayúscula/espacio);
la normalización del script los descarta. Las tablas siguientes enumeran
**todos los huérfanos detectados**, en subtablas por categoría y ordenados por
número de referencias dentro de cada una, precedidas de un resumen global:
los de mayor densidad son candidatos prioritarios a artículo propio.


## Resultados: wikilinks verdaderamente huérfanos

Tabla regenerada íntegramente con el detector el 2026-11-06, con todas las
densidades (1 referencia incluida). Se excluye el artefacto de plantilla
`[[concepto]]` (23 referencias, instrucción incrustada en los resúmenes).
Total: **3739 detectados → 3738 registrados**. Los 13 enlaces con ruta interna
del recuento anterior se convirtieron en referencias de ruta el 2026-11-06.

### Resumen por categoría

| Categoría | Huérfanos | Referencias acumuladas |
|-----------|----------:|------------------------:|
| Dogmática | 121 | 132 |
| Biblia | 318 | 426 |
| Personas | 130 | 169 |
| Moral | 65 | 92 |
| Documentos | 14 | 18 |
| Legionarios | 7 | 8 |
| Espiritualidad LC | 1 | 1 |
| Miscelánea | 3082 | 4316 |
| **Total** | **3738** | **5162** |

Cada subtabla está ordenada por número de referencias; los primeros puestos de
cada categoría son los candidatos prioritarios a artículo propio. «Miscelánea»
se coloca al final por ser el cajón de sastre del clasificador.

### Dogmática (118)

| # | Wikilink | Referencias |
|---|----------|-------------|
| 1 | `[[concilios_cristologicos]]` | 2 |
| 2 | `[[dolor_de_los_pecados]]` | 2 |
| 3 | `[[encuentro_personal_con_cristo_en_la_palabra]]` | 2 |
| 4 | `[[gracia_de_adopcion]]` | 2 |
| 5 | `[[natividad_de_cristo]]` | 2 |
| 6 | `[[perdon_de_pecados]]` | 2 |
| 7 | `[[redencion_de_cristo]]` | 2 |
| 8 | `[[temor_de_cristo]]` | 2 |
| 9 | `[[..._seguir_a_cristo_...]]` | 1 |
| 10 | `[[amor_de_cristo]]` | 1 |
| 11 | `[[amor_por_cristo]]` | 1 |
| 12 | `[[anuncio_a_quienes_no_conocen_cristo]]` | 1 |
| 13 | `[[caridad_de_cristo]]` | 1 |
| 14 | `[[catocristo_revelado]]` | 1 |
| 17 | `[[centralidad_de_cristo]]` | 1 |
| 18 | `[[centro_cristo_en_hogar]]` | 1 |
| 19 | `[[compasion_de_cristo]]` | 1 |
| 20 | `[[comunion_con_cristo]]` | 1 |
| 21 | `[[concordancia_entre_gracia_y_libertad]]` | 1 |
| 22 | `[[confesion_de_los_pecados]]` | 1 |
| 23 | `[[configuracion_con_cristo_cabeza_y_pastor]]` | 1 |
| 24 | `[[creencia_en_el_pecado]]` | 1 |
| 25 | `[[cristo_centro_de_la_escritura]]` | 1 |
| 26 | `[[cristo_crucificado]]` | 1 |
| 27 | `[[cristo_en_cruz]]` | 1 |
| 28 | `[[cristo_en_la_historia]]` | 1 |
| 29 | `[[cristo_entre_nosotros]]` | 1 |
| 30 | `[[cristo_luz]]` | 1 |
| 31 | `[[cristo_metodo]]` | 1 |
| 32 | `[[cristo_nino]]` | 1 |
| 33 | `[[cristo_por_nosotros]]` | 1 |
| 34 | `[[cristo_presente]]` | 1 |
| 35 | `[[cristo_primer_evangelizador]]` | 1 |
| 36 | `[[cristo_primicias]]` | 1 |
| 37 | `[[cristo_revela_al_hombre]]` | 1 |
| 38 | `[[cristo_roca]]` | 1 |
| 39 | `[[cristo_sin_la_iglesia]]` | 1 |
| 40 | `[[cristo_viator_y_comprehensor]]` | 1 |
| 41 | `[[cristo_victima]]` | 1 |
| 42 | `[[curaciones_de_cristo]]` | 1 |
| 43 | `[[director_general_de_la_legion_de_cristo]]` | 1 |
| 44 | `[[dolor_del_pecado]]` | 1 |
| 45 | `[[dominio_estado_de_gracia]]` | 1 |
| 46 | `[[dualidad_cristologica]]` | 1 |
| 47 | `[[eleccion_en_cristo]]` | 1 |
| 48 | `[[encuentro_personal_con_jesucristo]]` | 1 |
| 49 | `[[espera_de_cristo]]` | 1 |
| 50 | `[[estructuras_sociales_del_pecado]]` | 1 |
| 51 | `[[filiacion_divina_de_cristo]]` | 1 |
| 52 | `[[formacion_cristocentrica]]` | 1 |
| 53 | `[[gracia_bautismal]]` | 1 |
| 54 | `[[gracia_cristiana]]` | 1 |
| 55 | `[[gracia_cristica]]` | 1 |
| 56 | `[[gracia_de_estado]]` | 1 |
| 57 | `[[gracia_de_la_palabra]]` | 1 |
| 58 | `[[gracia_del_espiritu_santo]]` | 1 |
| 59 | `[[gracia_redentora]]` | 1 |
| 60 | `[[gracia_sanativa]]` | 1 |
| 61 | `[[gracia_y_libre_albedrio]]` | 1 |
| 62 | `[[gracia_y_naturaleza]]` | 1 |
| 63 | `[[hermeneutica_cristologica]]` | 1 |
| 64 | `[[identidad_de_cristo]]` | 1 |
| 65 | `[[iglesia_como_cuerpo_de_cristo]]` | 1 |
| 66 | `[[imilacion_de_cristo]]` | 1 |
| 67 | `[[in_cristo_jesus]]` | 1 |
| 68 | `[[lagrimas_de_sangre]]` | 1 |
| 69 | `[[ley-de-gracia]]` | 1 |
| 70 | `[[luz_de_cristo]]` | 1 |
| 71 | `[[maria_en_el_misterio_de_cristo]]` | 1 |
| 72 | `[[mediadora_de_todas_las_gracias]]` | 1 |
| 73 | `[[merito_sobrenatural]]` | 1 |
| 74 | `[[meritos_de_maria]]` | 1 |
| 75 | `[[mision_profetica_de_cristo]]` | 1 |
| 76 | `[[muerte_del_pecado]]` | 1 |
| 77 | `[[naturaleza_divina_de_cristo]]` | 1 |
| 78 | `[[obras_de_cristo]]` | 1 |
| 79 | `[[olvido-pecados]]` | 1 |
| 80 | `[[operaciones_de_cristo]]` | 1 |
| 81 | `[[oracion_de_accion_de_gracias]]` | 1 |
| 82 | `[[oracion_de_cristo_por_la_unidad]]` | 1 |
| 83 | `[[palabras_de_cristo_en_la_cruz]]` | 1 |
| 84 | `[[participacion_en_cristo]]` | 1 |
| 85 | `[[participacion_en_el_sacerdocio_de_cristo]]` | 1 |
| 86 | `[[paz_de_cristo]]` | 1 |
| 87 | `[[pecado-original]]` | 1 |
| 88 | `[[pecado_contra_el_cuerpo]]` | 1 |
| 89 | `[[pecado_contra_el_primer_mandamiento]]` | 1 |
| 90 | `[[pecado_contra_la_naturaleza]]` | 1 |
| 91 | `[[pecado_de_fragilidad]]` | 1 |
| 92 | `[[pecado_de_lengua]]` | 1 |
| 93 | `[[pecado_de_pensamiento]]` | 1 |
| 94 | `[[pecado_del_cuerpo]]` | 1 |
| 95 | `[[pecado_en_la_iglesia]]` | 1 |
| 96 | `[[pecado_grave]]` | 1 |
| 97 | `[[pecado_y_muerte]]` | 1 |
| 98 | `[[pecados_que_claman_al_cielo]]` | 1 |
| 99 | `[[pequenos_cristos]]` | 1 |
| 100 | `[[perdida_del_sentido_del_pecado]]` | 1 |
| 101 | `[[persona_de_cristo]]` | 1 |
| 102 | `[[plenitud_de_gracia]]` | 1 |
| 103 | `[[presencia_de_cristo_en_el_tabernaculo]]` | 1 |
| 104 | `[[presencia_real_de_cristo_en_la_eucaristia]]` | 1 |
| 105 | `[[profecia_de_cristo]]` | 1 |
| 106 | `[[relacion_de_cristo_con_la_iglesia]]` | 1 |
| 107 | `[[sacrificio_conyugal]]` | 1 |
| 108 | `[[sacrificio_de_isaac]]` | 1 |
| 109 | `[[semejanza_con_cristo]]` | 1 |
| 110 | `[[su_propia_gracia]]` | 1 |
| 111 | `[[sudor_de_sangre]]` | 1 |
| 112 | `[[teologia_de_cristo]]` | 1 |
| 113 | `[[teosis_divinizacion]]` | 1 |
| 114 | `[[testigo_singular_del_misterio_de_cristo]]` | 1 |
| 115 | `[[trascendencia_de_cristo]]` | 1 |
| 116 | `[[union_mistica_con_cristo]]` | 1 |
| 117 | `[[verdad_de_cristo]]` | 1 |
| 118 | `[[victoria_sobre_el_pecado]]` | 1 |
| 119 | `[[vida_publica_de_cristo]]` | 1 |
| 120 | `[[vision_de_cristo]]` | 1 |
### Biblia (318)

| # | Wikilink | Referencias |
|---|----------|-------------|
| 1 | `[[crisis_de_los_abusos]]` | 7 |
| 2 | `[[cantar_de_los_cantares]]` | 5 |
| 3 | `[[evangelio_de_lucas]]` | 5 |
| 4 | `[[abusos_de_autoridad]]` | 4 |
| 5 | `[[abuso_sexual_de_menores]]` | 4 |
| 6 | `[[amoris_laetitia]]` | 4 |
| 7 | `[[centros_vocacionales]]` | 4 |
| 8 | `[[delitos_contra_la_eucaristia]]` | 4 |
| 9 | `[[dios_con_nosotros]]` | 4 |
| 10 | `[[mision_sacerdotal_de_los_padres]]` | 4 |
| 11 | `[[ninez_espiritual]]` | 4 |
| 12 | `[[comision_de_abusos_del_pasado]]` | 3 |
| 13 | `[[cristianos_de_oriente]]` | 3 |
| 14 | `[[derechos_naturales]]` | 3 |
| 15 | `[[dios_de_vivos]]` | 3 |
| 16 | `[[discernimiento_de_los_espiritus]]` | 3 |
| 17 | `[[estados_pontificios]]` | 3 |
| 18 | `[[ex_corde_ecclesiae]]` | 3 |
| 19 | `[[libertad_de_los_hijos_de_dios]]` | 3 |
| 20 | `[[magos_de_oriente]]` | 3 |
| 21 | `[[misterios_de_la_fe]]` | 3 |
| 22 | `[[mujer_educadora_de_paz]]` | 3 |
| 23 | `[[no_tengais_miedo]]` | 3 |
| 24 | `[[prescripcion_de_delitos_canonicos]]` | 3 |
| 25 | `[[reino_de_los_cielos]]` | 3 |
| 26 | `[[actos_intrinsecamente_malos]]` | 2 |
| 27 | `[[amor_a_dios_y_al_projimo]]` | 2 |
| 28 | `[[apocalipsis_12]]` | 2 |
| 29 | `[[comision_casos_abuso]]` | 2 |
| 30 | `[[comision_para_estudiar_los_asuntos_economicos]]` | 2 |
| 31 | `[[comprados_a_precio]]` | 2 |
| 32 | `[[concupiscencia_de_los_ojos]]` | 2 |
| 33 | `[[congregacion_para_los_institutos_de_vida_consagrada_y_las_sociedades_de_vida_apostolica]]` | 2 |
| 34 | `[[consentimiento_escrito_fotos_videos]]` | 2 |
| 35 | `[[convencion_internacional_de_los_laicos_del_regnum_christi_2016]]` | 2 |
| 36 | `[[dios_de_la_promesa]]` | 2 |
| 37 | `[[dios_personal]]` | 2 |
| 38 | `[[dios_que_sale_al_encuentro]]` | 2 |
| 39 | `[[dispensa_de_requisitos_para_jueces]]` | 2 |
| 40 | `[[dos_espadas]]` | 2 |
| 41 | `[[eficacia_de_los_sacramentos]]` | 2 |
| 42 | `[[estadisticas_abusos_lc]]` | 2 |
| 43 | `[[estatutos_del_movimiento_regnum_christi]]` | 2 |
| 44 | `[[estudios_religiosos]]` | 2 |
| 45 | `[[ethos_de_la_imagen]]` | 2 |
| 46 | `[[ethos_evangelico]]` | 2 |
| 47 | `[[falsos_profetas]]` | 2 |
| 48 | `[[frutos_de_la_misa]]` | 2 |
| 49 | `[[hermanos_mayores_en_la_fe]]` | 2 |
| 50 | `[[hijos_de_la_resurreccion]]` | 2 |
| 51 | `[[impedimentos_matrimoniales]]` | 2 |
| 52 | `[[lex_est_quaedam_ratio]]` | 2 |
| 53 | `[[linea_de_tiempo_abusos_lc]]` | 2 |
| 54 | `[[milagros_de_jesus]]` | 2 |
| 55 | `[[ministros_sagrados]]` | 2 |
| 56 | `[[nuevos_movimientos_eclesiales]]` | 2 |
| 57 | `[[orden_de_los_apetitos]]` | 2 |
| 58 | `[[procedimientos_canonicos]]` | 2 |
| 59 | `[[proclamacion_del_evangelio]]` | 2 |
| 60 | `[[recurso_contra_actos_ddf]]` | 2 |
| 61 | `[[religiosos_predicadores]]` | 2 |
| 62 | `[[sanacion_de_actos_procesales]]` | 2 |
| 63 | `[[sanguis_martyrum]]` | 2 |
| 64 | `[[validez_de_los_sacramentos]]` | 2 |
| 65 | `[[velasio_de_paolis_c_s]]` | 2 |
| 66 | `[[vid_y_los_sarmientos]]` | 2 |
| 67 | `[[votos_perpetuos]]` | 2 |
| 68 | `[[01_from_the_desk__bishop_robert_barron]]` | 1 |
| 69 | `[[01_h_ay_palabras_que_nos_encuentran_en_el_momento_preciso_como_si_hubieran_sido_pro\]]` | 1 |
| 70 | `[[01_midnight_oil__tod_worner\]]` | 1 |
| 71 | `[[01_siglo_i\]]` | 1 |
| 72 | `[[02_entrar_en_la_cuaresma_la_cuaresma_nos_conduce_a_un_espacio_interior_despojado_de\]]` | 1 |
| 73 | `[[02_primeros_pasos_y_dificultades_de_la_iglesia\]]` | 1 |
| 74 | `[[02_the_saint_of_the_hopeless__matthew_becklo\]]` | 1 |
| 75 | `[[03_kerouacs_visions_of_gerard__paul_maher_jr\]]` | 1 |
| 76 | `[[03_midnight_oil__tod_worner]]` | 1 |
| 77 | `[[03_siglo_ii\]]` | 1 |
| 78 | `[[04_la_ayuda_de_dios_la_ayuda_de_dios_no_es_un_servicio_de_emergencia_ocasional_sino\]]` | 1 |
| 79 | `[[04_las_persecuciones_de_los_emperadores_romanos_cristianos_a_las_fieras_respuesta_d\]]` | 1 |
| 80 | `[[05_catholicism_101__andrew_petiprin\]]` | 1 |
| 81 | `[[05_death_and_his_brother_sleep__edwin_james_milliken]]` | 1 |
| 82 | `[[06_las_herejias_ayudan_a_la_iglesia_a_profundizar_su_doctrina\]]` | 1 |
| 83 | `[[08_era_constantiniana_luces_y_sombras_los_primeros_concilios_y_padres_de_la_iglesia\]]` | 1 |
| 84 | `[[09_los_angeles_de_dios_los_angeles_no_existen_para_complacernos_sino_para_custodiar\]]` | 1 |
| 85 | `[[10_los_barbaros_nuevas_herejias_respuesta_de_la_iglesia\]]` | 1 |
| 86 | `[[11_science_has_science_disproved_the_power_of_prayer__dr_chris_kaczor]]` | 1 |
| 87 | `[[11_siglo_vi\]]` | 1 |
| 88 | `[[11_the_art_of_the_end__tod_worner]]` | 1 |
| 89 | `[[11_the_secret_catholic_network__william_m_connell\]]` | 1 |
| 90 | `[[12_comunicar_esperanza_la_esperanza_cristiana_no_es_optimismo_ingenuo_sino_la_certe\]]` | 1 |
| 91 | `[[12_letters_to_a_poet_in_winter__sheri_dilley\]]` | 1 |
| 92 | `[[12_what_are_the_four_last_things]]` | 1 |
| 93 | `[[13_introduction_to_the_features_prayer]]` | 1 |
| 94 | `[[13_siglo_vii\]]` | 1 |
| 95 | `[[13_the_eucharist_and_the_beatific_vision__nicholas_healy_jr]]` | 1 |
| 96 | `[[13_to_see_is_to_believe__meghan_duke\]]` | 1 |
| 97 | `[[14_erik_varden_nacio_el_de_mayo_de_1974_en_sarpsborg_noruega_diocesis_de_oslo_reali\]]` | 1 |
| 98 | `[[14_islam_y_respuesta_de_la_iglesia\]]` | 1 |
| 99 | `[[15_cs_lewis_on_the_courtship_of_joy__martin_lajoie\]]` | 1 |
| 100 | `[[17_now_this_is_living__hallie_lord\]]` | 1 |
| 101 | `[[1_corintios]]` | 1 |
| 102 | `[[20_chaos_magick__elizabeth_scalia]]` | 1 |
| 103 | `[[21_siglo_xi\]]` | 1 |
| 104 | `[[21_the_transformative_power_and_beauty_of_classical_catholic_education__andrew_youngblood]]` | 1 |
| 105 | `[[21_where_does_heaven_begin__eric_hollas]]` | 1 |
| 106 | `[[22_god_and_the_sandwich_board__elizabeth_scalia]]` | 1 |
| 107 | `[[23_peripheries_the_babblings_of_the_little_ones__mark_bradford]]` | 1 |
| 108 | `[[23_siglo_xii\]]` | 1 |
| 109 | `[[31_siglo_xvi\]]` | 1 |
| 110 | `[[32_reforma_de_lutero_y_reforma_catolica_trento_jesuitas\]]` | 1 |
| 111 | `[[33_siglo_xvii\]]` | 1 |
| 112 | `[[35_que_sorpresas_nos_deparara_el_proximo_siglo\]]` | 1 |
| 113 | `[[41_bibliografia\]]` | 1 |
| 114 | `[[83_ensenar]]` | 1 |
| 115 | `[[abusos_en_seminarios_menores]]` | 1 |
| 116 | `[[abusos_seminaristas]]` | 1 |
| 117 | `[[actos_administrativos]]` | 1 |
| 118 | `[[adultos_vulnerables]]` | 1 |
| 119 | `[[ambientes_seguros_compromiso]]` | 1 |
| 120 | `[[anuncio_del_evangelio]]` | 1 |
| 121 | `[[apertura_universal_de_la_iglesia]]` | 1 |
| 122 | `[[apocalipsis_cultural]]` | 1 |
| 123 | `[[aquiesis_monofisita]]` | 1 |
| 124 | `[[aquiesis_nestoriana]]` | 1 |
| 125 | `[[areopagos_modernos]]` | 1 |
| 126 | `[[aridez_espiritual]]` | 1 |
| 127 | `[[autonomia_de_los_consagrados]]` | 1 |
| 128 | `[[bautizados_alejados]]` | 1 |
| 129 | `[[caida_de_los_angeles]]` | 1 |
| 130 | `[[campos_de_concentracion]]` | 1 |
| 131 | `[[caos_y_orden]]` | 1 |
| 132 | `[[capitulos_lc_frg]]` | 1 |
| 133 | `[[carlos_martel]]` | 1 |
| 134 | `[[carta_a_diogneto]]` | 1 |
| 135 | `[[carta_a_las_mujeres]]` | 1 |
| 136 | `[[carta_a_los_efesios]]` | 1 |
| 137 | `[[carta_de_los_derechos_de_la_familia]]` | 1 |
| 138 | `[[catequesis_kerygmatica]]` | 1 |
| 139 | `[[catequesis_mistagogica]]` | 1 |
| 140 | `[[catequesis_prematrimonial]]` | 1 |
| 141 | `[[catequesis_tipologica]]` | 1 |
| 142 | `[[centros_educativos_regnum_christi]]` | 1 |
| 143 | `[[codigos_secundarios]]` | 1 |
| 144 | `[[comision_casos_abuso_pasado]]` | 1 |
| 145 | `[[compromisos_anuales]]` | 1 |
| 146 | `[[compromisos_cg_2020]]` | 1 |
| 147 | `[[comunion_de_los_bienes]]` | 1 |
| 148 | `[[conocimiento_demonios_pensamientos]]` | 1 |
| 149 | `[[consagrados_del_regnum_christi]]` | 1 |
| 150 | `[[consumacion_de_los_tiempos]]` | 1 |
| 151 | `[[credo_de_los_apostoles]]` | 1 |
| 152 | `[[crisis_de_la_metafisica]]` | 1 |
| 153 | `[[crisis_de_la_paternidad]]` | 1 |
| 154 | `[[crisis_de_sentido]]` | 1 |
| 155 | `[[custodia_de_datos_sensibles]]` | 1 |
| 156 | `[[custodia_de_los_sentidos]]` | 1 |
| 157 | `[[definicion_ex_cathedra]]` | 1 |
| 158 | `[[delitos_6to_mandamiento]]` | 1 |
| 159 | `[[delitos_conexos]]` | 1 |
| 160 | `[[delitos_reservados_ddf]]` | 1 |
| 161 | `[[derechos_adquiridos]]` | 1 |
| 162 | `[[derechos_deberes_fieles]]` | 1 |
| 163 | `[[derechos_familia]]` | 1 |
| 164 | `[[deseo_de_hijos_como_arma]]` | 1 |
| 165 | `[[designio_de_dios_sobre_el_matrimonio_y_la_familia]]` | 1 |
| 166 | `[[destinos_eternos]]` | 1 |
| 167 | `[[dios_abba]]` | 1 |
| 168 | `[[dios_creador]]` | 1 |
| 169 | `[[dios_es_amor]]` | 1 |
| 170 | `[[dios_es_verdad]]` | 1 |
| 171 | `[[dios_formador]]` | 1 |
| 172 | `[[dios_ha_muerto]]` | 1 |
| 173 | `[[dios_no_es_un_ser]]` | 1 |
| 174 | `[[dios_todo_en_todos]]` | 1 |
| 175 | `[[discernimiento_de_los_dones]]` | 1 |
| 176 | `[[dispersion_de_los_pueblos]]` | 1 |
| 177 | `[[divorciados_casados_de_nuevo]]` | 1 |
| 178 | `[[dos_angeles_custodios]]` | 1 |
| 179 | `[[dos_pulmones]]` | 1 |
| 180 | `[[ecclesiam_suam]]` | 1 |
| 181 | `[[efesios_1_4-6]]` | 1 |
| 182 | `[[ejemplo_de_los_padres]]` | 1 |
| 183 | `[[enunciados_autodefensivos]]` | 1 |
| 184 | `[[epistola_a_los_hebreos]]` | 1 |
| 185 | `[[eremitorios_franciscanos]]` | 1 |
| 186 | `[[eros_comun]]` | 1 |
| 187 | `[[eros_platonico]]` | 1 |
| 188 | `[[escasez_y_abundancia]]` | 1 |
| 189 | `[[escritura_biblia]]` | 1 |
| 190 | `[[espacios_seguros_para_menores]]` | 1 |
| 191 | `[[estudios_biblicos]]` | 1 |
| 192 | `[[estudios_filosoficos]]` | 1 |
| 193 | `[[estudios_teologicos]]` | 1 |
| 194 | `[[ethos_de_la_vision]]` | 1 |
| 195 | `[[ethos_del_cuerpo]]` | 1 |
| 196 | `[[ethos_israelita]]` | 1 |
| 197 | `[[ethos_nuevo]]` | 1 |
| 198 | `[[ethos_pedagogico]]` | 1 |
| 199 | `[[eunucos_por_amor_al_reino]]` | 1 |
| 200 | `[[evangelio_de_la_infancia]]` | 1 |
| 201 | `[[evangelio_de_la_vida]]` | 1 |
| 202 | `[[evangelio_de_la_vocacion]]` | 1 |
| 203 | `[[evangelio_de_los_ninos]]` | 1 |
| 204 | `[[evangelios_sinopticos]]` | 1 |
| 205 | `[[evolucion_historica_1941_2019]]` | 1 |
| 206 | `[[ex_nihilo]]` | 1 |
| 207 | `[[ex_opere_operantis]]` | 1 |
| 208 | `[[exegesis_alegorica]]` | 1 |
| 209 | `[[exegesis_canonica]]` | 1 |
| 210 | `[[exegesis_de_juan]]` | 1 |
| 211 | `[[falsos_dioses]]` | 1 |
| 212 | `[[fieles_asociados_rc]]` | 1 |
| 213 | `[[fin_no_justifica_los_medios]]` | 1 |
| 214 | `[[flp_2,6-11]]` | 1 |
| 215 | `[[formula_bautismal_trinitaria]]` | 1 |
| 216 | `[[fraternidad_de_los_pueblos]]` | 1 |
| 217 | `[[fray_luis_de_leon]]` | 1 |
| 218 | `[[frutos_de_la_eucaristia]]` | 1 |
| 219 | `[[frutos_del_bien]]` | 1 |
| 220 | `[[frutos_del_espiritu]]` | 1 |
| 221 | `[[futuros_contingentes]]` | 1 |
| 222 | `[[grados_de_la_vida_cristiana]]` | 1 |
| 223 | `[[gratia_gratis_data]]` | 1 |
| 224 | `[[hermanos_del_senor]]` | 1 |
| 225 | `[[hijos_de_dios_dispersos]]` | 1 |
| 226 | `[[hijos_de_la_luz]]` | 1 |
| 227 | `[[hijos_de_set]]` | 1 |
| 228 | `[[hipotesis_de_la_revelacion]]` | 1 |
| 229 | `[[hipotesis_documentaria]]` | 1 |
| 230 | `[[imperios_paganos]]` | 1 |
| 231 | `[[instrumentos_de_comunicacion_social]]` | 1 |
| 232 | `[[juan_pablo_ii_carta_artistas]]` | 1 |
| 233 | `[[kenosis_de_la_fe]]` | 1 |
| 234 | `[[lc_22,19]]` | 1 |
| 235 | `[[ley_en_los_miembros]]` | 1 |
| 236 | `[[libros_sagrados]]` | 1 |
| 237 | `[[limbo_de_los_infantes]]` | 1 |
| 238 | `[[limbo_de_los_ninos]]` | 1 |
| 239 | `[[lo_esencial_es_invisible_a_los_ojos]]` | 1 |
| 240 | `[[logos_espermatikos]]` | 1 |
| 241 | `[[los_hermanos_karamazov]]` | 1 |
| 242 | `[[luis_gonzaga]]` | 1 |
| 243 | `[[madre_de_dios_en_el_centro_de_la_iglesia_peregrina]]` | 1 |
| 244 | `[[madre_de_los_macabeos]]` | 1 |
| 245 | `[[maestros_de_la_sospecha]]` | 1 |
| 246 | `[[medicos_y_fe]]` | 1 |
| 247 | `[[memento_de_los_difuntos]]` | 1 |
| 248 | `[[metodos_naturales]]` | 1 |
| 249 | `[[miembros_mas_debiles]]` | 1 |
| 250 | `[[misa_de_los_catecumenos]]` | 1 |
| 251 | `[[misterios_gozosos_del_rosario]]` | 1 |
| 252 | `[[mujer_educadora]]` | 1 |
| 253 | `[[mujer_en_la_iglesia]]` | 1 |
| 254 | `[[mujer_y_cultura]]` | 1 |
| 255 | `[[mujer_y_politica]]` | 1 |
| 256 | `[[mujer_y_trabajo]]` | 1 |
| 257 | `[[ninos_como_futuro_iglesia]]` | 1 |
| 258 | `[[oracion_de_los_humildes]]` | 1 |
| 259 | `[[oracion_de_los_pobres]]` | 1 |
| 260 | `[[oracion_por_los_difuntos]]` | 1 |
| 261 | `[[oracion_por_los_enemigos]]` | 1 |
| 262 | `[[orden_de_los_predicadores]]` | 1 |
| 263 | `[[parabola_de_los_vinadores]]` | 1 |
| 264 | `[[paradoja_evangelio]]` | 1 |
| 265 | `[[peliculas_anos_80]]` | 1 |
| 266 | `[[peritos_judiciales]]` | 1 |
| 267 | `[[pios_x]]` | 1 |
| 268 | `[[pleniludis_gratia]]` | 1 |
| 269 | `[[plenitud_de_los_medios_de_salvacion]]` | 1 |
| 270 | `[[predileccion_divina_por_los_debiles]]` | 1 |
| 271 | `[[preferencia_por_los_pobres]]` | 1 |
| 272 | `[[presencia_publica_de_los_cristianos]]` | 1 |
| 273 | `[[presupuestos_del_conocimiento]]` | 1 |
| 274 | `[[primeros_viernes]]` | 1 |
| 275 | `[[principados_y_potestades]]` | 1 |
| 276 | `[[principios_de_formacion_intelectual]]` | 1 |
| 277 | `[[principios_del_amor_humano]]` | 1 |
| 278 | `[[prohibicion_de_castigos_corporales]]` | 1 |
| 279 | `[[prohibicion_regalos_discriminatorios]]` | 1 |
| 280 | `[[proteccion_de_los_menores]]` | 1 |
| 281 | `[[protocolos_de_actuacion]]` | 1 |
| 282 | `[[prov_8]]` | 1 |
| 283 | `[[redefinicion_de_conceptos_biblicos]]` | 1 |
| 284 | `[[relatos_de_la_infancia]]` | 1 |
| 285 | `[[requisitos_para_jueces_canonicos]]` | 1 |
| 286 | `[[revision_casos_1941_2019]]` | 1 |
| 287 | `[[romanos_3_23]]` | 1 |
| 288 | `[[romanos_pontifices]]` | 1 |
| 289 | `[[sacramentos_de_curacion]]` | 1 |
| 290 | `[[sacramentos_de_iniciacion]]` | 1 |
| 291 | `[[sagrados_oleos]]` | 1 |
| 292 | `[[seminarios_menores_abusos]]` | 1 |
| 293 | `[[seminarios_menores_lc]]` | 1 |
| 294 | `[[servicio_a_los_demas]]` | 1 |
| 295 | `[[servicios_sociales]]` | 1 |
| 296 | `[[siervos_y_amos]]` | 1 |
| 297 | `[[signo_de_los_tiempos]]` | 1 |
| 298 | `[[signos_y_simbolos]]` | 1 |
| 299 | `[[suenos_de_jose]]` | 1 |
| 300 | `[[tejer_redes]]` | 1 |
| 301 | `[[teotokos_de_vladimir]]` | 1 |
| 302 | `[[tiempo_de_los_gentiles]]` | 1 |
| 303 | `[[traduccion_de_la_biblia]]` | 1 |
| 304 | `[[tres_estados_del_alma]]` | 1 |
| 305 | `[[tres_generos_de_vocacion]]` | 1 |
| 306 | `[[unam_sanctam]]` | 1 |
| 307 | `[[unidad_de_los_cristianos]]` | 1 |
| 308 | `[[universalidad_del_evangelio]]` | 1 |
| 309 | `[[validez_del_bautismo]]` | 1 |
| 310 | `[[validez_del_matrimonio]]` | 1 |
| 311 | `[[validez_universal]]` | 1 |
| 312 | `[[vence_al_mal_con_el_bien]]` | 1 |
| 313 | `[[venzaer_el_mal_con_el_bien]]` | 1 |
| 314 | `[[vi_morir_de_trabajos_apostolicos]]` | 1 |
| 315 | `[[vicios_naturales]]` | 1 |
| 316 | `[[victimas_abusos_lc]]` | 1 |
| 317 | `[[vitis_estis_lux_mundi]]` | 1 |
| 318 | `[[votos_privados]]` | 1 |

### Personas (130)

| # | Wikilink | Referencias |
|---|----------|-------------|
| 1 | `[[san_bernardo_de_clairvaux]]` | 5 |
| 2 | `[[gregorio_vii]]` | 4 |
| 3 | `[[santotomasdeaquino]]` | 4 |
| 4 | `[[alcuino_de_york]]` | 3 |
| 5 | `[[confesiones_de_san_agustin]]` | 3 |
| 6 | `[[pablo_vi]]` | 3 |
| 7 | `[[san_basilio]]` | 3 |
| 8 | `[[san_luis]]` | 3 |
| 9 | `[[san_raimundo_de_penafort]]` | 3 |
| 10 | `[[santa_margarita_maria_alacoque]]` | 3 |
| 11 | `[[bautismo_de_san_juan]]` | 2 |
| 12 | `[[blas_pascal]]` | 2 |
| 13 | `[[blasfemia_contra_el_espiritu_santo]]` | 2 |
| 14 | `[[conversion_de_san_pedro]]` | 2 |
| 15 | `[[dicasterio_de_las_causas_de_los_santos]]` | 2 |
| 16 | `[[doctor_de_la_iglesia]]` | 2 |
| 17 | `[[espiritusanto]]` | 2 |
| 18 | `[[evangelio_santo]]` | 2 |
| 19 | `[[liturgia_de_san_juan_crisostomo]]` | 2 |
| 20 | `[[orden_de_san_agustin]]` | 2 |
| 21 | `[[san_camillo_de_lelis]]` | 2 |
| 22 | `[[san_jose_cottolengo]]` | 2 |
| 23 | `[[santa_teresita_de_lisieux]]` | 2 |
| 24 | `[[santo_viatico]]` | 2 |
| 25 | `[[testamento_de_san_francisco]]` | 2 |
| 26 | `[[03_bernardo_el_idealista_san_bernardo_llego_a_cteaux_a_los_aos_con_una_naturaleza_a\]]` | 1 |
| 27 | `[[10_san_bernardo_el_realista_con_el_tiempo_el_idealismo_de_bernardo_se_transformo_en\]]` | 1 |
| 28 | `[[11_sobre_la_consideracion_el_tratado_de_bernardo_al_papa_eugenio_iii_sigue_siendo_d\]]` | 1 |
| 29 | `[[12_san_benito_san_gregorio_magno\]]` | 1 |
| 30 | `[[13_palabras_nales_del_papa_leon_xiv_al_concluir_la_semana_de_ejercicios_el_papa_leo\]]` | 1 |
| 31 | `[[22_cruzadas_cartuja_gregorio_vii_cisma_de_oriente\]]` | 1 |
| 32 | `[[26_inocencio_iii_ordenes_mendicantes_inquisicion_universidades\]]` | 1 |
| 33 | `[[accion_del_espiritu_santo]]` | 1 |
| 34 | `[[alfonso_maria_de_ligorio]]` | 1 |
| 35 | `[[ano_santo]]` | 1 |
| 36 | `[[apuesta_de_pascal]]` | 1 |
| 37 | `[[asi_mueren_los_santos__100_relatos_de_vida_y_resurreccion]]` | 1 |
| 38 | `[[basilica_de_san_pedro]]` | 1 |
| 39 | `[[bautain]]` | 1 |
| 40 | `[[beata_sandra_sabattini_(1961-1984)._—_la_fidanzata_santa]]` | 1 |
| 41 | `[[beato_angelo_paoli_(1642-1720)._—_padre_dei_poveri_e_apostolo_di_roma]]` | 1 |
| 42 | `[[beato_de_liebana]]` | 1 |
| 43 | `[[beato_giovanni_fausti_(1899-1946)._—_non_sono_i_persecutori,_ma_i_martiri_i_veri_protagonisti_della_storia]]` | 1 |
| 44 | `[[beato_paolo_manna_(1872-1952)._—_tutte_le_chiese_per_la_conversione_di_tutto_il_mondo!]]` | 1 |
| 45 | `[[beato_stefan_wyszynski_(1901_–_1981)._—_chiave_di_volta_della_chiesa_polacca]]` | 1 |
| 46 | `[[bossuet]]` | 1 |
| 47 | `[[carlos_v]]` | 1 |
| 48 | `[[carta_de_san_clemente]]` | 1 |
| 49 | `[[cartas_de_san_francisco]]` | 1 |
| 50 | `[[clemente_xii]]` | 1 |
| 51 | `[[comunicado_de_la_santa_sede_1_de_mayo_2010]]` | 1 |
| 52 | `[[conversion_de_san_ignacio]]` | 1 |
| 53 | `[[culto_de_los_santos]]` | 1 |
| 54 | `[[dedicacion_a_san_jose]]` | 1 |
| 55 | `[[devocion_a_los_santos]]` | 1 |
| 56 | `[[es_piritu_santo]]` | 1 |
| 57 | `[[espiritu_santo_en_misas_ninos]]` | 1 |
| 58 | `[[federico_i_barbarroja]]` | 1 |
| 59 | `[[federico_ii]]` | 1 |
| 60 | `[[hermes]]` | 1 |
| 61 | `[[hincmaro_de_reims]]` | 1 |
| 62 | `[[humildad_de_san_jose]]` | 1 |
| 63 | `[[iglesia_santa]]` | 1 |
| 64 | `[[inocencio_iii_ordenes_mendicantes_inquisicion_universidades]]` | 1 |
| 65 | `[[inocencio_iv]]` | 1 |
| 66 | `[[inocencio_xiii]]` | 1 |
| 67 | `[[invocacion_a_los_santos]]` | 1 |
| 68 | `[[invocacion_de_los_santos]]` | 1 |
| 69 | `[[juan_de_la_cruz]]` | 1 |
| 70 | `[[juan_duns_scoto]]` | 1 |
| 71 | `[[juan_san_pablo_i]]` | 1 |
| 72 | `[[justiniano_emperador]]` | 1 |
| 73 | `[[luis_xiv]]` | 1 |
| 74 | `[[magisterio_social_del_papa_juan_pablo_ii]]` | 1 |
| 75 | `[[magisterio_social_del_papa_leon_xiii]]` | 1 |
| 76 | `[[misterio_pascal_y_maternidad]]` | 1 |
| 77 | `[[muerte_de_los_santos]]` | 1 |
| 78 | `[[obras_del_espiritu_santo]]` | 1 |
| 79 | `[[pedro_de_osma]]` | 1 |
| 80 | `[[robert_y_susan_cavera]]` | 1 |
| 81 | `[[san_anton_abad]]` | 1 |
| 82 | `[[san_antonio_de_padua]]` | 1 |
| 83 | `[[san_bernardo_de_claraval]]` | 1 |
| 84 | `[[san_bernardo_de_la_clarvaux]]` | 1 |
| 85 | `[[san_carlo_acutis_(1991-2006)._—_l'eucaristia_ci_configura_in_modo_unico_a_colui_che_e_l'amore]]` | 1 |
| 86 | `[[san_charbel_makhlouf_(1828-1898)._—_non_vendere_l'anima_al_mercato_del_mondo]]` | 1 |
| 87 | `[[san_claude_de_la_colombiere]]` | 1 |
| 88 | `[[san_clemente_romano]]` | 1 |
| 89 | `[[san_efren_el_sirio]]` | 1 |
| 90 | `[[san_escolastica]]` | 1 |
| 91 | `[[san_estanislao]]` | 1 |
| 92 | `[[san_esteban_i]]` | 1 |
| 93 | `[[san_francis_de_asis]]` | 1 |
| 94 | `[[san_francisco_de_borja]]` | 1 |
| 95 | `[[san_giuseppe_cafasso]]` | 1 |
| 96 | `[[san_gregorio_de_nisa]]` | 1 |
| 97 | `[[san_ignacio_de_antioquia]]` | 1 |
| 98 | `[[san_inocencio_i]]` | 1 |
| 99 | `[[san_jacobo]]` | 1 |
| 100 | `[[san_juan_bautista_de_la_salle]]` | 1 |
| 101 | `[[san_juan_eudes]]` | 1 |
| 102 | `[[san_luis_maria_de_montfort]]` | 1 |
| 103 | `[[san_mateo_apostol]]` | 1 |
| 104 | `[[san_nicolas_de_mira]]` | 1 |
| 105 | `[[san_pablo_ermitano]]` | 1 |
| 106 | `[[san_rafael]]` | 1 |
| 107 | `[[san_siricio]]` | 1 |
| 108 | `[[santa_cruz]]` | 1 |
| 109 | `[[santa_fausta]]` | 1 |
| 110 | `[[santa_faustina]]` | 1 |
| 111 | `[[santa_misa]]` | 1 |
| 112 | `[[santa_sofia]]` | 1 |
| 113 | `[[santa_teresa_di_gesu_bambino_(1873-1897)._—_patrona_di_tutte_le_missioni]]` | 1 |
| 114 | `[[santas_ines,_lucia,_agueda_y_cecilia]]` | 1 |
| 115 | `[[santo_abandono]]` | 1 |
| 116 | `[[santo_tomas_de_acuino]]` | 1 |
| 117 | `[[santo_tomas_de_villanueva]]` | 1 |
| 118 | `[[santo_toribio_de_mogrovejo]]` | 1 |
| 119 | `[[santos_de_discapacidad]]` | 1 |
| 120 | `[[santos_patronos]]` | 1 |
| 121 | `[[santos_sociales]]` | 1 |
| 122 | `[[sello_del_espiritu_santo]]` | 1 |
| 123 | `[[servo_di_dio_paolo_takashi_nagai_(1908-1951)._—_il_santo_di_urakami]]` | 1 |
| 124 | `[[simbolos_del_espiritu_santo]]` | 1 |
| 125 | `[[sociedad_de_san_vicente_de_paul]]` | 1 |
| 126 | `[[teologia_de_san_juan]]` | 1 |
| 127 | `[[teresa_de_jesus]]` | 1 |
| 128 | `[[teresa_de_lisieux]]` | 1 |
| 129 | `[[uncion_del_espiritu_santo]]` | 1 |
| 130 | `[[viii_morir_santos]]` | 1 |

### Moral (65)

| # | Wikilink | Referencias |
|---|----------|-------------|
| 1 | `[[libertad_de_conciencia]]` | 4 |
| 2 | `[[autoconciencia]]` | 3 |
| 3 | `[[certeza_moral]]` | 3 |
| 4 | `[[orden_moral]]` | 3 |
| 5 | `[[virtud_civica]]` | 3 |
| 6 | `[[absolutos_morales]]` | 2 |
| 7 | `[[abusos_autoridad_y_conciencia]]` | 2 |
| 8 | `[[ciencia_moral]]` | 2 |
| 9 | `[[contagio_moral]]` | 2 |
| 10 | `[[filosofia_moral]]` | 2 |
| 11 | `[[integridad_moral]]` | 2 |
| 12 | `[[justicia_y_derechos]]` | 2 |
| 13 | `[[moral_fundamental]]` | 2 |
| 14 | `[[moral_sexual]]` | 2 |
| 15 | `[[norma_personalista]]` | 2 |
| 16 | `[[normas_procesales]]` | 2 |
| 17 | `[[normas_sustanciales]]` | 2 |
| 18 | `[[responsabilidad_moral]]` | 2 |
| 19 | `[[verdad_justicia_sanacion]]` | 2 |
| 20 | `[[verdad_moral]]` | 2 |
| 21 | `[[virtudes_adquiridas]]` | 2 |
| 22 | `[[ateismo_moral]]` | 1 |
| 23 | `[[ateismo_y_moral]]` | 1 |
| 24 | `[[autoconciencia_eclesial]]` | 1 |
| 25 | `[[buen_samaritano_y_geografia_moral]]` | 1 |
| 26 | `[[conciencia_de_si]]` | 1 |
| 27 | `[[conciencia_eclesial]]` | 1 |
| 28 | `[[conciencia_mesianica_de_jesus]]` | 1 |
| 29 | `[[consecuencias_de_la_inmoralidad]]` | 1 |
| 30 | `[[corrupcion_moral]]` | 1 |
| 31 | `[[educacion_moral]]` | 1 |
| 32 | `[[examen_conciencia_institucional]]` | 1 |
| 33 | `[[heroicidad_de_virtudes]]` | 1 |
| 34 | `[[imaginacion_moral]]` | 1 |
| 35 | `[[juicio_de_la_conciencia]]` | 1 |
| 36 | `[[justicia_canonica]]` | 1 |
| 37 | `[[justicia_humana]]` | 1 |
| 38 | `[[justicia_penal]]` | 1 |
| 39 | `[[justicia_superior]]` | 1 |
| 40 | `[[justicia_temporal]]` | 1 |
| 41 | `[[las_fuentes_de_la_moral_cristiana]]` | 1 |
| 42 | `[[leyenda_moral]]` | 1 |
| 43 | `[[lucha_moral]]` | 1 |
| 44 | `[[metanormas]]` | 1 |
| 45 | `[[moral_de_las_pasiones]]` | 1 |
| 46 | `[[moralidad_conyugal]]` | 1 |
| 47 | `[[moralidad_preconyugal]]` | 1 |
| 48 | `[[norma_del_don]]` | 1 |
| 49 | `[[normas_morales_absolutas]]` | 1 |
| 50 | `[[normativa_canonica]]` | 1 |
| 51 | `[[normativa_y_indicativa]]` | 1 |
| 52 | `[[nuevas_normas_correspondencia_e_internet]]` | 1 |
| 53 | `[[objecion_conciencia]]` | 1 |
| 54 | `[[orden_moral_natural]]` | 1 |
| 55 | `[[peligro_moral]]` | 1 |
| 56 | `[[pureza_de_conciencia]]` | 1 |
| 57 | `[[rigorismo_moral]]` | 1 |
| 58 | `[[teleologismo_moral]]` | 1 |
| 59 | `[[victoria_moral]]` | 1 |
| 60 | `[[virtud_de_la_castidad]]` | 1 |
| 61 | `[[virtud_de_la_estudia]]` | 1 |
| 62 | `[[virtud_de_la_lentitud]]` | 1 |
| 63 | `[[virtud_heroica_infantil]]` | 1 |
| 64 | `[[virtudes_conyugales]]` | 1 |
| 65 | `[[virtudes_teologicas]]` | 1 |

### Documentos (14)

| # | Wikilink | Referencias |
|---|----------|-------------|
| 1 | `[[dilexit_nos]]` | 3 |
| 2 | `[[laudato_si]]` | 2 |
| 3 | `[[redemptoris_missio]]` | 2 |
| 4 | `[[desiderio_desideravi]]` | 1 |
| 5 | `[[divini_illius_magistri]]` | 1 |
| 6 | `[[dominius_iesus]]` | 1 |
| 7 | `[[exsurge_domine]]` | 1 |
| 8 | `[[haurietis_aquas]]` | 1 |
| 9 | `[[laudato_si']]` | 1 |
| 10 | `[[ne_temere]]` | 1 |
| 11 | `[[pascendi_dominici_gregis]]` | 1 |
| 12 | `[[pastor_bonus]]` | 1 |
| 13 | `[[providentissimus_deus]]` | 1 |
| 14 | `[[quadragesimo_anno]]` | 1 |

### Legionarios (7)

| # | Wikilink | Referencias |
|---|----------|-------------|
| 1 | `[[carisma_del_regnum_christi]]` | 2 |
| 2 | `[[cofundadores_legionarios]]` | 1 |
| 3 | `[[consagradas_regnum_christi]]` | 1 |
| 4 | `[[equipo_regnum_christi]]` | 1 |
| 5 | `[[localidad_regnum_christi]]` | 1 |
| 6 | `[[redes_regnum_christi]]` | 1 |
| 7 | `[[seccion_regnum_christi]]` | 1 |

### Espiritualidad LC (1)

| # | Wikilink | Referencias |
|---|----------|-------------|
| 1 | `[[espiritualidad_ignaciana]]` | 1 |

### Miscelánea (3082)

| # | Wikilink | Referencias |
|---|----------|-------------|
| 1 | `[[timothy_g_lock]]` | 10 |
| 2 | `[[deborah_savage]]` | 9 |
| 3 | `[[comunidad_cristiana]]` | 8 |
| 4 | `[[ambiente_cristiano]]` | 7 |
| 5 | `[[pastor]]` | 7 |
| 6 | `[[realeza]]` | 7 |
| 7 | `[[comunion_y_liberacion]]` | 6 |
| 8 | `[[positivismo_logico]]` | 6 |
| 9 | `[[urias]]` | 6 |
| 10 | `[[abner]]` | 5 |
| 11 | `[[catolicismo]]` | 5 |
| 12 | `[[cristiandad]]` | 5 |
| 13 | `[[hijo_prodigo]]` | 5 |
| 14 | `[[historia_de_israel]]` | 5 |
| 15 | `[[jennifer_roback_morse]]` | 5 |
| 16 | `[[jueces]]` | 5 |
| 17 | `[[lealtad]]` | 5 |
| 18 | `[[marana_tha]]` | 5 |
| 19 | `[[molinismo]]` | 5 |
| 20 | `[[patriarcas]]` | 5 |
| 21 | `[[suicidio]]` | 5 |
| 22 | `[[teologia_pastoral]]` | 5 |
| 23 | `[[adicciones]]` | 4 |
| 24 | `[[ahitofel]]` | 4 |
| 25 | `[[apelacion_al_papa]]` | 4 |
| 26 | `[[aseidad]]` | 4 |
| 27 | `[[asentimiento]]` | 4 |
| 28 | `[[asentimiento_religioso]]` | 4 |
| 29 | `[[audicion_del_menor]]` | 4 |
| 30 | `[[banquete_eucaristico]]` | 4 |
| 31 | `[[bien__mal]]` | 4 |
| 32 | `[[buenas_obras]]` | 4 |
| 33 | `[[caridad_apostolica]]` | 4 |
| 34 | `[[celibato_eclesiastico]]` | 4 |
| 35 | `[[christifideles_laici]]` | 4 |
| 36 | `[[clausura_religiosa]]` | 4 |
| 37 | `[[concepcion_virginal_de_jesus]]` | 4 |
| 38 | `[[constituciones]]` | 4 |
| 39 | `[[conversion_y_reparacion]]` | 4 |
| 40 | `[[creacion_del_alma]]` | 4 |
| 41 | `[[cuerpo_humano]]` | 4 |
| 42 | `[[culpa]]` | 4 |
| 43 | `[[cultura_de_la_autoinvencion]]` | 4 |
| 44 | `[[depositum_fidei]]` | 4 |
| 45 | `[[diablo]]` | 4 |
| 46 | `[[discernimiento_de_pensamientos]]` | 4 |
| 47 | `[[doctrina]]` | 4 |
| 48 | `[[enfermedad_mental]]` | 4 |
| 49 | `[[fiat_maria]]` | 4 |
| 50 | `[[habitos]]` | 4 |
| 51 | `[[in_statu_missionis]]` | 4 |
| 52 | `[[infancia]]` | 4 |
| 53 | `[[inmutabilidad_de_la_doctrina]]` | 4 |
| 54 | `[[inocencia_original]]` | 4 |
| 55 | `[[josefismo]]` | 4 |
| 56 | `[[laico]]` | 4 |
| 57 | `[[lourdes]]` | 4 |
| 58 | `[[memorial]]` | 4 |
| 59 | `[[modernidad]]` | 4 |
| 60 | `[[muerte_a_si_mismo]]` | 4 |
| 61 | `[[newman]]` | 4 |
| 62 | `[[nones]]` | 4 |
| 63 | `[[noviazgo_mistico]]` | 4 |
| 64 | `[[obligacion_de_denuncia]]` | 4 |
| 65 | `[[oracion_continua]]` | 4 |
| 66 | `[[p_escribano]]` | 4 |
| 67 | `[[pablo_apostol]]` | 4 |
| 68 | `[[padre_pio]]` | 4 |
| 69 | `[[penitencia__conversion]]` | 4 |
| 70 | `[[percorso]]` | 4 |
| 71 | `[[practicas_apostolicas]]` | 4 |
| 72 | `[[preferencia]]` | 4 |
| 73 | `[[presencia]]` | 4 |
| 74 | `[[protestantismo]]` | 4 |
| 75 | `[[providence]]` | 4 |
| 76 | `[[prueba__tentacion]]` | 4 |
| 77 | `[[pudor_sexual]]` | 4 |
| 78 | `[[redenccion]]` | 4 |
| 79 | `[[siervo_sufriente]]` | 4 |
| 80 | `[[theosis]]` | 4 |
| 81 | `[[tolerancia]]` | 4 |
| 82 | `[[abrahan]]` | 3 |
| 83 | `[[acedismo]]` | 3 |
| 84 | `[[acto_de_caridad]]` | 3 |
| 85 | `[[adversidad]]` | 3 |
| 86 | `[[aeterni_patris]]` | 3 |
| 87 | `[[agnoetas]]` | 3 |
| 88 | `[[agradar_a_dios]]` | 3 |
| 89 | `[[alma_humana]]` | 3 |
| 90 | `[[amazias]]` | 3 |
| 91 | `[[amor_incondicional]]` | 3 |
| 92 | `[[amor_nupcial]]` | 3 |
| 93 | `[[amor_paterno]]` | 3 |
| 94 | `[[anacoretismo]]` | 3 |
| 95 | `[[anatemas_eclesiasticos]]` | 3 |
| 96 | `[[antonio_orbe]]` | 3 |
| 97 | `[[apatheia]]` | 3 |
| 98 | `[[apelacion]]` | 3 |
| 99 | `[[apostolado_juvenil]]` | 3 |
| 100 | `[[asentimiento_definitivo]]` | 3 |
| 101 | `[[ateismo_humanista]]` | 3 |
| 102 | `[[autonomia]]` | 3 |
| 103 | `[[baruc]]` | 3 |
| 104 | `[[beatitud]]` | 3 |
| 105 | `[[bernardette_soubirous]]` | 3 |
| 106 | `[[blanca_de_castilla]]` | 3 |
| 107 | `[[calcedonia]]` | 3 |
| 108 | `[[caliz]]` | 3 |
| 109 | `[[caracter_bautismal]]` | 3 |
| 110 | `[[castillo_interior]]` | 3 |
| 111 | `[[cesar_fernandez]]` | 3 |
| 112 | `[[coinherencia]]` | 3 |
| 113 | `[[colonizacion]]` | 3 |
| 114 | `[[comunion_bajo_una_especie]]` | 3 |
| 115 | `[[comunion_de_las_personas]]` | 3 |
| 116 | `[[concordato_de_1801]]` | 3 |
| 117 | `[[confesion_judicial]]` | 3 |
| 118 | `[[congregacion_para_la_doctrina_de_la_fe]]` | 3 |
| 119 | `[[conocimiento_biblico]]` | 3 |
| 120 | `[[consumismo]]` | 3 |
| 121 | `[[contracepcion]]` | 3 |
| 122 | `[[conversion_pastoral]]` | 3 |
| 123 | `[[coran]]` | 3 |
| 124 | `[[cosa_juzgada_canonica]]` | 3 |
| 125 | `[[creador]]` | 3 |
| 126 | `[[crucifijo]]` | 3 |
| 127 | `[[cuerpo_y_resurreccion]]` | 3 |
| 128 | `[[cultura_cero_abusos]]` | 3 |
| 129 | `[[cultura_del_cuidado_y_proteccion_del_menor]]` | 3 |
| 130 | `[[deificacion]]` | 3 |
| 131 | `[[demostracion_de_la_existencia_de_dios]]` | 3 |
| 132 | `[[derecho_a_la_defensa]]` | 3 |
| 133 | `[[desarrollo_psicologico]]` | 3 |
| 134 | `[[destitucion_del_director_general]]` | 3 |
| 135 | `[[devocion_a_maria]]` | 3 |
| 136 | `[[dia]]` | 3 |
| 137 | `[[diezmo]]` | 3 |
| 138 | `[[dignidad]]` | 3 |
| 139 | `[[director_territorial]]` | 3 |
| 140 | `[[disciplina_monastica]]` | 3 |
| 141 | `[[discriminacion]]` | 3 |
| 142 | `[[disputa_de_auxiliis]]` | 3 |
| 143 | `[[divina_providencia]]` | 3 |
| 144 | `[[doctrina_sagrada]]` | 3 |
| 145 | `[[don_de_dios]]` | 3 |
| 146 | `[[don_sincero_de_si]]` | 3 |
| 147 | `[[don_total_de_si]]` | 3 |
| 148 | `[[donacion]]` | 3 |
| 149 | `[[dualismo_cuerpo_alma]]` | 3 |
| 150 | `[[ecclesia_de_eucharistia]]` | 3 |
| 151 | `[[emocion]]` | 3 |
| 152 | `[[enemigos]]` | 3 |
| 153 | `[[entrega_total]]` | 3 |
| 154 | `[[epiclesis]]` | 3 |
| 155 | `[[escatologia_biblica]]` | 3 |
| 156 | `[[espiritismo]]` | 3 |
| 157 | `[[espiritu_de_la_congregacion]]` | 3 |
| 158 | `[[espiritu_y_cuerpo]]` | 3 |
| 159 | `[[espiritualidad_cristiana]]` | 3 |
| 160 | `[[estoicismo]]` | 3 |
| 161 | `[[eutiquianismo]]` | 3 |
| 162 | `[[falso_testimonio]]` | 3 |
| 163 | `[[fata]]` | 3 |
| 164 | `[[formacion_prevencion_abusos]]` | 3 |
| 165 | `[[formacion_religiosa]]` | 3 |
| 166 | `[[genesis]]` | 3 |
| 167 | `[[gerardo_groote]]` | 3 |
| 168 | `[[glotoneria]]` | 3 |
| 169 | `[[habito_religioso]]` | 3 |
| 170 | `[[herejia_eutiquiana]]` | 3 |
| 171 | `[[herejia_origenista]]` | 3 |
| 172 | `[[herida_emocional]]` | 3 |
| 173 | `[[hipocresia_religiosa]]` | 3 |
| 174 | `[[hombre_de_deseo]]` | 3 |
| 175 | `[[hombre_historico]]` | 3 |
| 176 | `[[hostia]]` | 3 |
| 177 | `[[icono]]` | 3 |
| 178 | `[[ideal_cristiano]]` | 3 |
| 179 | `[[iglesia_en_estado_de_mision]]` | 3 |
| 180 | `[[individualismo]]` | 3 |
| 181 | `[[infidelidad]]` | 3 |
| 182 | `[[insaciabilidad]]` | 3 |
| 183 | `[[integracion]]` | 3 |
| 184 | `[[ipsum_esse_subsistens]]` | 3 |
| 185 | `[[j_budziszewski]]` | 3 |
| 186 | `[[joseph_prever]]` | 3 |
| 187 | `[[juan]]` | 3 |
| 188 | `[[justo]]` | 3 |
| 189 | `[[legalismo]]` | 3 |
| 190 | `[[ley_del_amor]]` | 3 |
| 191 | `[[libelo_de_repudio]]` | 3 |
| 192 | `[[limites_sanos]]` | 3 |
| 193 | `[[llamada]]` | 3 |
| 194 | `[[luto]]` | 3 |
| 195 | `[[mala_compania]]` | 3 |
| 196 | `[[mandamiento_del_amor_al_projimo]]` | 3 |
| 197 | `[[maria_desatanudos]]` | 3 |
| 198 | `[[martirio_incruento]]` | 3 |
| 199 | `[[matrimonio_cristiano]]` | 3 |
| 200 | `[[medicina]]` | 3 |
| 201 | `[[mefiboset]]` | 3 |
| 202 | `[[memoria_historica]]` | 3 |
| 203 | `[[mision_ad_gentes]]` | 3 |
| 204 | `[[mision_misionera]]` | 3 |
| 205 | `[[misticismo]]` | 3 |
| 206 | `[[monitor_del_director_general]]` | 3 |
| 207 | `[[musica]]` | 3 |
| 208 | `[[napoleon_bonaparte]]` | 3 |
| 209 | `[[narrativa]]` | 3 |
| 210 | `[[no_competitividad_divina]]` | 3 |
| 211 | `[[noche_oscura_del_alma]]` | 3 |
| 212 | `[[nombres_de_dios]]` | 3 |
| 213 | `[[ordinatio_sacerdotalis]]` | 3 |
| 214 | `[[ortodoxia]]` | 3 |
| 215 | `[[patronato_regio]]` | 3 |
| 216 | `[[peligro]]` | 3 |
| 217 | `[[pena_temporal]]` | 3 |
| 218 | `[[perfeccionismo]]` | 3 |
| 219 | `[[pietas]]` | 3 |
| 220 | `[[pinocchio]]` | 3 |
| 221 | `[[plan_salvifico]]` | 3 |
| 222 | `[[pobre]]` | 3 |
| 223 | `[[poder_de_dios]]` | 3 |
| 224 | `[[politica_de_ambientes_seguros]]` | 3 |
| 225 | `[[pornografia_infantil]]` | 3 |
| 226 | `[[pornovision]]` | 3 |
| 227 | `[[presentacion_directa_al_papa]]` | 3 |
| 228 | `[[primado_romano]]` | 3 |
| 229 | `[[privilegio_paulino]]` | 3 |
| 230 | `[[problema]]` | 3 |
| 231 | `[[profesion_perpetua]]` | 3 |
| 232 | `[[prole]]` | 3 |
| 233 | `[[providencia_de_dios]]` | 3 |
| 234 | `[[psicologia]]` | 3 |
| 235 | `[[puntualidad]]` | 3 |
| 236 | `[[rebelion]]` | 3 |
| 237 | `[[reflexion]]` | 3 |
| 238 | `[[regulacion_natural_de_la_natalidad]]` | 3 |
| 239 | `[[relacion_con_dios]]` | 3 |
| 240 | `[[renuncia]]` | 3 |
| 241 | `[[resiliencia]]` | 3 |
| 242 | `[[responsabilidad_pastoral]]` | 3 |
| 243 | `[[revelacion_del_cuerpo]]` | 3 |
| 244 | `[[revolucion_industrial]]` | 3 |
| 245 | `[[robo]]` | 3 |
| 246 | `[[sacramento_de_la_redencion]]` | 3 |
| 247 | `[[sacramento_del_cuerpo]]` | 3 |
| 248 | `[[saduceos]]` | 3 |
| 249 | `[[santiago_el_menor]]` | 3 |
| 250 | `[[santidad_inicial_(respuesta)]]` | 3 |
| 251 | `[[satisfaccion_vicaria]]` | 3 |
| 252 | `[[secreto_sacramental]]` | 3 |
| 253 | `[[semillas_del_verbo]]` | 3 |
| 254 | `[[sensus_fidelium]]` | 3 |
| 255 | `[[sentido_de_eternidad]]` | 3 |
| 256 | `[[sentido_ilativo]]` | 3 |
| 257 | `[[separacion_de_poderes]]` | 3 |
| 258 | `[[sepulcro_vacio]]` | 3 |
| 259 | `[[sequedad_espiritual]]` | 3 |
| 260 | `[[significado_esponsalicio_del_cuerpo]]` | 3 |
| 261 | `[[significado_virginal]]` | 3 |
| 262 | `[[simbolismo]]` | 3 |
| 263 | `[[simbolo_niceno_constantinopolitano]]` | 3 |
| 264 | `[[solemnidad]]` | 3 |
| 265 | `[[superior]]` | 3 |
| 266 | `[[tecnica]]` | 3 |
| 267 | `[[temeridad]]` | 3 |
| 268 | `[[teologia_sacramental]]` | 3 |
| 269 | `[[tiempos]]` | 3 |
| 270 | `[[tinieblas]]` | 3 |
| 271 | `[[tradicion_mistica]]` | 3 |
| 272 | `[[transformacion]]` | 3 |
| 273 | `[[union_sustancial]]` | 3 |
| 274 | `[[vademecum_cdf_2020]]` | 3 |
| 275 | `[[verguena]]` | 3 |
| 276 | `[[verificacion_idoneidad_personal]]` | 3 |
| 277 | `[[vocaciones]]` | 3 |
| 278 | `[[voltaire]]` | 3 |
| 279 | `[[voluntad_divina]]` | 3 |
| 280 | `[[voluntad_propia]]` | 3 |
| 281 | `[[voto_castidad]]` | 3 |
| 282 | `[[voto_pobreza]]` | 3 |
| 283 | `[[abad-abraham]]` | 2 |
| 284 | `[[abad-jose]]` | 2 |
| 285 | `[[abad-queremon]]` | 2 |
| 286 | `[[abad-teonas]]` | 2 |
| 287 | `[[abandono]]` | 2 |
| 288 | `[[abogado_canonico]]` | 2 |
| 289 | `[[absolucion_sacerdotal]]` | 2 |
| 290 | `[[acompanamiento]]` | 2 |
| 291 | `[[acreditacion]]` | 2 |
| 292 | `[[acreditacion_praesidium]]` | 2 |
| 293 | `[[actividad_misional]]` | 2 |
| 294 | `[[actus_personae]]` | 2 |
| 295 | `[[aggiornamento]]` | 2 |
| 296 | `[[agradecimiento]]` | 2 |
| 297 | `[[alba]]` | 2 |
| 298 | `[[alianza_nueva]]` | 2 |
| 299 | `[[alma_forma_del_cuerpo]]` | 2 |
| 300 | `[[alma_inmortal]]` | 2 |
| 301 | `[[amasa]]` | 2 |
| 302 | `[[amazonia]]` | 2 |
| 303 | `[[amor_agape]]` | 2 |
| 304 | `[[amor_del_projimo]]` | 2 |
| 305 | `[[carácter_esponsal_del_amor|amor esponsal]]` | 2 |
| 306 | `[[amor_sacrificial]]` | 2 |
| 307 | `[[amor_sui]]` | 2 |
| 308 | `[[amor_virginal]]` | 2 |
| 309 | `[[analogia_personal]]` | 2 |
| 310 | `[[anamnesis]]` | 2 |
| 311 | `[[angeles_de_la_guarda]]` | 2 |
| 312 | `[[antropocentrismo]]` | 2 |
| 313 | `[[antropologia_de_la_resurreccion]]` | 2 |
| 314 | `[[apokatastasis]]` | 2 |
| 315 | `[[apostol_pablo]]` | 2 |
| 316 | `[[apostolado_intelectual]]` | 2 |
| 317 | `[[arbol_de_la_ciencia_del_bien_y_del_mal]]` | 2 |
| 318 | `[[arbol_de_la_vida]]` | 2 |
| 319 | `[[arboles]]` | 2 |
| 320 | `[[arquetipo]]` | 2 |
| 321 | `[[arquitectura]]` | 2 |
| 322 | `[[arquitectura_religiosa]]` | 2 |
| 323 | `[[ascension_del_senor]]` | 2 |
| 324 | `[[atentada_ordenacion_de_mujer]]` | 2 |
| 325 | `[[atraccion]]` | 2 |
| 326 | `[[attricion]]` | 2 |
| 327 | `[[autismo]]` | 2 |
| 328 | `[[autocompasion]]` | 2 |
| 329 | `[[autoconocimiento]]` | 2 |
| 330 | `[[autoeducacion]]` | 2 |
| 331 | `[[autoridad_del_magisterio]]` | 2 |
| 332 | `[[autosuficiencia]]` | 2 |
| 333 | `[[ave_maria]]` | 2 |
| 334 | `[[avvenimento]]` | 2 |
| 335 | `[[ayuno_cuaresmal]]` | 2 |
| 336 | `[[balaam]]` | 2 |
| 337 | `[[banquete_celestial]]` | 2 |
| 338 | `[[bautismo_de_polonia]]` | 2 |
| 339 | `[[bautismo_en_el_espiritu]]` | 2 |
| 340 | `[[beatitud_beatifica]]` | 2 |
| 341 | `[[belleza_espiritual]]` | 2 |
| 342 | `[[belleza_interior]]` | 2 |
| 343 | `[[betsabe]]` | 2 |
| 344 | `[[biodiversidad]]` | 2 |
| 345 | `[[breviario]]` | 2 |
| 346 | `[[cadena_de_abuso]]` | 2 |
| 347 | `[[cadenas_abuso_p_maciel]]` | 2 |
| 348 | `[[caducidad_de_la_instancia]]` | 2 |
| 349 | `[[caida]]` | 2 |
| 350 | `[[cambio_climatico]]` | 2 |
| 351 | `[[caminito]]` | 2 |
| 352 | `[[canon_de_la_misa]]` | 2 |
| 353 | `[[capax_dei]]` | 2 |
| 354 | `[[capilla_sixtina]]` | 2 |
| 355 | `[[caracter_nupcial_del_cuerpo]]` | 2 |
| 356 | `[[carismatica]]` | 2 |
| 357 | `[[carl_rogers]]` | 2 |
| 358 | `[[casa_de_dios]]` | 2 |
| 359 | `[[catholicidad]]` | 2 |
| 360 | `[[catolicismo_social]]` | 2 |
| 361 | `[[causalidad_segunda]]` | 2 |
| 362 | `[[cec_27]]` | 2 |
| 363 | `[[celibato_clerical]]` | 2 |
| 364 | `[[celula_de_la_sociedad]]` | 2 |
| 365 | `[[cena_del_senor]]` | 2 |
| 366 | `[[censo]]` | 2 |
| 367 | `[[centuplo]]` | 2 |
| 368 | `[[centurion_espiritual]]` | 2 |
| 369 | `[[christus_vita_vestra]]` | 2 |
| 370 | `[[ciencias_sagradas]]` | 2 |
| 371 | `[[cirilo_y_metodio]]` | 2 |
| 372 | `[[ciro]]` | 2 |
| 373 | `[[cisma_de_1054]]` | 2 |
| 374 | `[[clima_favorable_a_la_castidad]]` | 2 |
| 375 | `[[club_ecyd]]` | 2 |
| 376 | `[[colaboracion_externa]]` | 2 |
| 377 | `[[communio_ecclesiarum]]` | 2 |
| 378 | `[[competencia_ddf_sobre_obispos]]` | 2 |
| 379 | `[[complementariedad_y_reciprocidad]]` | 2 |
| 380 | `[[comprension]]` | 2 |
| 381 | `[[compromiso_cristiano]]` | 2 |
| 382 | `[[compromiso_politico]]` | 2 |
| 383 | `[[compuncion]]` | 2 |
| 384 | `[[computador]]` | 2 |
| 385 | `[[comunidad_eclesial]]` | 2 |
| 386 | `[[comunidad_monastica]]` | 2 |
| 387 | `[[comunion_y_liberazione]]` | 2 |
| 388 | `[[concilio_de_jerusalen]]` | 2 |
| 389 | `[[conferencias-padres-desierto]]` | 2 |
| 390 | `[[confesion_anual]]` | 2 |
| 391 | `[[confidencialidad]]` | 2 |
| 392 | `[[conflicto]]` | 2 |
| 393 | `[[consejo_evangelico]]` | 2 |
| 394 | `[[consolamentum]]` | 2 |
| 395 | `[[constitucion_monarquica_de_la_iglesia]]` | 2 |
| 396 | `[[consubstancia]]` | 2 |
| 397 | `[[consuelo]]` | 2 |
| 398 | `[[continencia_conyugal]]` | 2 |
| 399 | `[[contracultura_cristiana]]` | 2 |
| 400 | `[[conversion_eclesial]]` | 2 |
| 401 | `[[conversion_reparacion]]` | 2 |
| 402 | `[[convivencia]]` | 2 |
| 403 | `[[cor_ad_cor_loquitur]]` | 2 |
| 404 | `[[corintios]]` | 2 |
| 405 | `[[coronacion_de_maria]]` | 2 |
| 406 | `[[creacion_a_imagen_de_dios]]` | 2 |
| 407 | `[[crecimiento_espiritual]]` | 2 |
| 408 | `[[credenda]]` | 2 |
| 409 | `[[credos]]` | 2 |
| 410 | `[[cuerpo_glorificado]]` | 2 |
| 411 | `[[culto_de_latria]]` | 2 |
| 412 | `[[culto_mariano]]` | 2 |
| 413 | `[[cultura_catolica]]` | 2 |
| 414 | `[[cumplimiento_profetico]]` | 2 |
| 415 | `[[curacion]]` | 2 |
| 416 | `[[cvv-2020]]` | 2 |
| 417 | `[[czestochowa]]` | 2 |
| 418 | `[[damaso_i]]` | 2 |
| 419 | `[[daniel]]` | 2 |
| 420 | `[[decano]]` | 2 |
| 421 | `[[dedicacion]]` | 2 |
| 422 | `[[demagogia]]` | 2 |
| 423 | `[[demostracion]]` | 2 |
| 424 | `[[derecho_a_la_vida]]` | 2 |
| 425 | `[[desarrollo_de_la_doctrina]]` | 2 |
| 426 | `[[desasimiento]]` | 2 |
| 427 | `[[desasosiego]]` | 2 |
| 428 | `[[descanso_en_el_espiritu]]` | 2 |
| 429 | `[[desconfianza]]` | 2 |
| 430 | `[[destierro]]` | 2 |
| 431 | `[[destierro_de_babilonia]]` | 2 |
| 432 | `[[deus_caritas_est]]` | 2 |
| 433 | `[[diaconos]]` | 2 |
| 434 | `[[dialogo_de_salvacion]]` | 2 |
| 435 | `[[diaspora]]` | 2 |
| 436 | `[[digitus_dei]]` | 2 |
| 437 | `[[dignidad_del_don]]` | 2 |
| 438 | `[[dignidad_personal]]` | 2 |
| 439 | `[[dimension_cosmica]]` | 2 |
| 440 | `[[dimension_esponsal]]` | 2 |
| 441 | `[[distraccion]]` | 2 |
| 442 | `[[domanda_esenziale]]` | 2 |
| 443 | `[[dominicos]]` | 2 |
| 444 | `[[don_de_milagros]]` | 2 |
| 445 | `[[donum_pietatis]]` | 2 |
| 446 | `[[doxologia]]` | 2 |
| 447 | `[[duda_filosofica]]` | 2 |
| 448 | `[[duda_religiosa]]` | 2 |
| 449 | `[[economia_sacramental]]` | 2 |
| 450 | `[[edith_stein]]` | 2 |
| 451 | `[[educacion_superior]]` | 2 |
| 452 | `[[efesios]]` | 2 |
| 453 | `[[el_jardin_secreto]]` | 2 |
| 454 | `[[emigracion]]` | 2 |
| 455 | `[[emmanuel]]` | 2 |
| 456 | `[[encubrimiento_o_negligencia]]` | 2 |
| 457 | `[[encubrimiento_y_negligencia]]` | 2 |
| 458 | `[[encuentro_esponsal]]` | 2 |
| 459 | `[[enfermedad_de_transmision_sexual]]` | 2 |
| 460 | `[[entrega_a_dios]]` | 2 |
| 461 | `[[entrega_total_a_dios]]` | 2 |
| 462 | `[[epektasis]]` | 2 |
| 463 | `[[esclavitud]]` | 2 |
| 464 | `[[esclavitud_espiritual]]` | 2 |
| 465 | `[[escrutinios]]` | 2 |
| 466 | `[[escucha_de_la_palabra]]` | 2 |
| 467 | `[[escuela_antioquena]]` | 2 |
| 468 | `[[esperanza_sobrenatural]]` | 2 |
| 469 | `[[espiritu_de_infancia]]` | 2 |
| 470 | `[[espiritualidad_de_la_comunion]]` | 2 |
| 471 | `[[espiritualidad_misionera]]` | 2 |
| 472 | `[[espiritualizacion_del_cuerpo]]` | 2 |
| 473 | `[[esponsalicio_del_cuerpo]]` | 2 |
| 474 | `[[estado_pecaminoso]]` | 2 |
| 475 | `[[estetica_teologica]]` | 2 |
| 476 | `[[estipendio]]` | 2 |
| 477 | `[[estipendio_de_misa]]` | 2 |
| 478 | `[[estructura_de_la_iglesia]]` | 2 |
| 479 | `[[etapas_de_formacion]]` | 2 |
| 480 | `[[etica_cristiana]]` | 2 |
| 481 | `[[etica_sin_dios]]` | 2 |
| 482 | `[[etsi_deus_non_daretur]]` | 2 |
| 483 | `[[eucaristica]]` | 2 |
| 484 | `[[eve_lavalliere]]` | 2 |
| 485 | `[[exclusion_social]]` | 2 |
| 486 | `[[excomunion_latae_sententiae]]` | 2 |
| 487 | `[[excomunion_monastica]]` | 2 |
| 488 | `[[exorcismo_y_oraciones_de_liberacion]]` | 2 |
| 489 | `[[experiencia_religiosa]]` | 2 |
| 490 | `[[experiencialismo_expresivo]]` | 2 |
| 491 | `[[falsa_conversion]]` | 2 |
| 492 | `[[familia_de_dios]]` | 2 |
| 493 | `[[familia_nascondiglio]]` | 2 |
| 494 | `[[familia_numerosa]]` | 2 |
| 495 | `[[fanatismo_religioso]]` | 2 |
| 496 | `[[fatalismo]]` | 2 |
| 497 | `[[fe_divina_y_catolica]]` | 2 |
| 498 | `[[fe_en_la_oscuridad]]` | 2 |
| 499 | `[[fe_implicita]]` | 2 |
| 500 | `[[fe_nicena]]` | 2 |
| 501 | `[[fe_y_cultura]]` | 2 |
| 502 | `[[fenomenologia]]` | 2 |
| 503 | `[[fideismo]]` | 2 |
| 504 | `[[fin_de_la_congregacion]]` | 2 |
| 505 | `[[fines_del_matrimonio]]` | 2 |
| 506 | `[[fiodor_dostoievski]]` | 2 |
| 507 | `[[flannery_oconnor]]` | 2 |
| 508 | `[[formacion_de_superiores]]` | 2 |
| 509 | `[[fotinianismo]]` | 2 |
| 510 | `[[francisco_de_asis]]` | 2 |
| 511 | `[[fraternidad_sacerdotal]]` | 2 |
| 512 | `[[genero_literario_biblico]]` | 2 |
| 513 | `[[generosidad]]` | 2 |
| 514 | `[[gloria_dei_mundus]]` | 2 |
| 515 | `[[gloria_dei_vivens_homo]]` | 2 |
| 516 | `[[glorificacion]]` | 2 |
| 517 | `[[gnosis]]` | 2 |
| 518 | `[[gobierno_general]]` | 2 |
| 519 | `[[gradualidad_entrega]]` | 2 |
| 520 | `[[gran_comision]]` | 2 |
| 521 | `[[gratuito]]` | 2 |
| 522 | `[[grignon_de_montfort]]` | 2 |
| 523 | `[[hedonismo]]` | 2 |
| 524 | `[[herejia_monofisita]]` | 2 |
| 525 | `[[herencia_pecaminosa]]` | 2 |
| 526 | `[[hipostasis]]` | 2 |
| 527 | `[[historia_de_la_legion]]` | 2 |
| 528 | `[[historia_de_salvacion]]` | 2 |
| 529 | `[[hombre_y_mujer]]` | 2 |
| 530 | `[[hospitalidad_de_dios]]` | 2 |
| 531 | `[[huida_a_egipto]]` | 2 |
| 532 | `[[humildad_intelectual]]` | 2 |
| 533 | `[[humor_religioso]]` | 2 |
| 534 | `[[husai]]` | 2 |
| 535 | `[[identidad_personal]]` | 2 |
| 536 | `[[ideologias_del_mal]]` | 2 |
| 537 | `[[iglesia_institucional]]` | 2 |
| 538 | `[[iglesia_sacramento]]` | 2 |
| 539 | `[[iglesia_sempre_reformanda]]` | 2 |
| 540 | `[[iglesia_vaticana_ii]]` | 2 |
| 541 | `[[igualdad_de_derechos]]` | 2 |
| 542 | `[[igualdad_de_dignidad]]` | 2 |
| 543 | `[[igualdad_de_oportunidades]]` | 2 |
| 544 | `[[igualdad_desarrollo_y_paz]]` | 2 |
| 545 | `[[igualdad_entre_hombre_y_mujer]]` | 2 |
| 546 | `[[igualdad_humana]]` | 2 |
| 547 | `[[imaginacion_creativa]]` | 2 |
| 548 | `[[imperfecciones]]` | 2 |
| 549 | `[[impotencia_divina]]` | 2 |
| 550 | `[[incapacidad_humana]]` | 2 |
| 551 | `[[incarnacion]]` | 2 |
| 552 | `[[infinitud_de_dios]]` | 2 |
| 553 | `[[informe_de_cumplimiento]]` | 2 |
| 554 | `[[inocencia_de_job]]` | 2 |
| 555 | `[[intelecto_agente_y_posible]]` | 2 |
| 556 | `[[inteligencia_ventosa]]` | 2 |
| 557 | `[[intencion_ulterior]]` | 2 |
| 558 | `[[intersubjetividad]]` | 2 |
| 559 | `[[intimidad_conyugal]]` | 2 |
| 560 | `[[investigacion_prioritaria]]` | 2 |
| 561 | `[[irregularidad]]` | 2 |
| 562 | `[[isaias_7_14]]` | 2 |
| 563 | `[[ishbaal]]` | 2 |
| 564 | `[[jacob]]` | 2 |
| 565 | `[[janelle_hallman]]` | 2 |
| 566 | `[[jerico]]` | 2 |
| 567 | `[[jesus_historico]]` | 2 |
| 568 | `[[jonatan]]` | 2 |
| 569 | `[[jornadas_mundiales_de_la_juventud]]` | 2 |
| 570 | `[[jose_maria_escriva]]` | 2 |
| 571 | `[[juicio_a_puerta_cerrada]]` | 2 |
| 572 | `[[juicio_temerario]]` | 2 |
| 573 | `[[justificacion_por_la_fe]]` | 2 |
| 574 | `[[karma]]` | 2 |
| 575 | `[[kierkegaard]]` | 2 |
| 576 | `[[lamento_cristiano]]` | 2 |
| 577 | `[[lenguaje_biblico]]` | 2 |
| 578 | `[[libertad_de_expresion]]` | 2 |
| 579 | `[[literatura_moderna]]` | 2 |
| 580 | `[[literatura_rusa]]` | 2 |
| 581 | `[[liturgia_celeste]]` | 2 |
| 582 | `[[logike_latreia]]` | 2 |
| 583 | `[[macario_de_escete]]` | 2 |
| 584 | `[[malas_companias]]` | 2 |
| 585 | `[[mandamiento]]` | 2 |
| 586 | `[[maravilla]]` | 2 |
| 587 | `[[maria_auxiliadora]]` | 2 |
| 588 | `[[maria_en_el_calvario]]` | 2 |
| 589 | `[[maria_madre_de_la_iglesia]]` | 2 |
| 590 | `[[maria_memoria]]` | 2 |
| 591 | `[[maria_montessori]]` | 2 |
| 592 | `[[masa_de_perdicion]]` | 2 |
| 593 | `[[materia]]` | 2 |
| 594 | `[[maternidad_de_maria]]` | 2 |
| 595 | `[[matrimonio_monogamo]]` | 2 |
| 596 | `[[matrimonio_rato]]` | 2 |
| 597 | `[[matrimonio_sagrado]]` | 2 |
| 598 | `[[matrimonio_sin_hijos]]` | 2 |
| 599 | `[[mayordomia]]` | 2 |
| 600 | `[[mediacion_mariana]]` | 2 |
| 601 | `[[mediaciones]]` | 2 |
| 602 | `[[meister_eckhart]]` | 2 |
| 603 | `[[memoria_de_dios]]` | 2 |
| 604 | `[[mesa_comunitaria]]` | 2 |
| 605 | `[[messianismo]]` | 2 |
| 606 | `[[metodo_historico-critico]]` | 2 |
| 607 | `[[misa_de_requiem]]` | 2 |
| 608 | `[[misas_de_ninos]]` | 2 |
| 609 | `[[misterio_de_la_redencion]]` | 2 |
| 610 | `[[misterio_del_mal]]` | 2 |
| 611 | `[[monogamia]]` | 2 |
| 612 | `[[monte_carmelo]]` | 2 |
| 613 | `[[movimiento_obrero_catolico]]` | 2 |
| 614 | `[[muerte_mistica]]` | 2 |
| 615 | `[[munus_regale]]` | 2 |
| 616 | `[[nacionalismo]]` | 2 |
| 617 | `[[naciones_unidas]]` | 2 |
| 618 | `[[narcotrafico]]` | 2 |
| 619 | `[[natan]]` | 2 |
| 620 | `[[naturaleza_de_la_congregacion]]` | 2 |
| 621 | `[[nazismo_aleman]]` | 2 |
| 622 | `[[neofitos]]` | 2 |
| 623 | `[[ninos]]` | 2 |
| 624 | `[[nirvana]]` | 2 |
| 625 | `[[nobleza_de_alma]]` | 2 |
| 626 | `[[nombramientos]]` | 2 |
| 627 | `[[nombre_de_jesus]]` | 2 |
| 628 | `[[nuevas_realidades_eclesiales]]` | 2 |
| 629 | `[[nuevo_ethos]]` | 2 |
| 630 | `[[nunc_dimittis]]` | 2 |
| 631 | `[[obediencia_al_papa]]` | 2 |
| 632 | `[[obediencia_de_fe]]` | 2 |
| 633 | `[[objetivacion]]` | 2 |
| 634 | `[[ofrecimiento]]` | 2 |
| 635 | `[[opus_dei]]` | 2 |
| 636 | `[[opus_gloriae]]` | 2 |
| 637 | `[[ora_et_labora]]` | 2 |
| 638 | `[[oracion_afectiva]]` | 2 |
| 639 | `[[oracion_comunitaria]]` | 2 |
| 640 | `[[oracion_de_la_iglesia]]` | 2 |
| 641 | `[[oracion_deprecativa]]` | 2 |
| 642 | `[[oracion_privada]]` | 2 |
| 643 | `[[oracion_sacerdotal_de_jesus]]` | 2 |
| 644 | `[[orden_franciscana]]` | 2 |
| 645 | `[[ordenacion]]` | 2 |
| 646 | `[[origenes_de_alejandria]]` | 2 |
| 647 | `[[p_lagoa]]` | 2 |
| 648 | `[[p_tena]]` | 2 |
| 649 | `[[p_yepez]]` | 2 |
| 650 | `[[pacem_in_terris]]` | 2 |
| 651 | `[[padres]]` | 2 |
| 652 | `[[participacion_sacramental]]` | 2 |
| 653 | `[[pastoral]]` | 2 |
| 654 | `[[pastoral_de_acompanamiento]]` | 2 |
| 655 | `[[pastoral_de_la_salud]]` | 2 |
| 656 | `[[pastoral_juvenil]]` | 2 |
| 657 | `[[pastoral_organica]]` | 2 |
| 658 | `[[pastores_gregis]]` | 2 |
| 659 | `[[patria_eterna]]` | 2 |
| 660 | `[[patrimonio_estable]]` | 2 |
| 661 | `[[penitencia_publica]]` | 2 |
| 662 | `[[perfeccion-cristiana]]` | 2 |
| 663 | `[[perfil_intelectual]]` | 2 |
| 664 | `[[peste]]` | 2 |
| 665 | `[[pintura]]` | 2 |
| 666 | `[[placer]]` | 2 |
| 667 | `[[plan_de_seguridad_personal]]` | 2 |
| 668 | `[[pluralismo_religioso]]` | 2 |
| 669 | `[[pobreza_voluntaria]]` | 2 |
| 670 | `[[poligenismo]]` | 2 |
| 671 | `[[politica]]` | 2 |
| 672 | `[[politica_ambientes_seguros]]` | 2 |
| 673 | `[[populorum_progressio]]` | 2 |
| 674 | `[[posmodernidad]]` | 2 |
| 675 | `[[postrimerias]]` | 2 |
| 676 | `[[potencia_acto_y_habito]]` | 2 |
| 677 | `[[potestad_del_papa]]` | 2 |
| 678 | `[[potestad_espiritual]]` | 2 |
| 679 | `[[practicas_de_vida_espiritual]]` | 2 |
| 680 | `[[praxis]]` | 2 |
| 681 | `[[preliminares_por_cdf_directamente]]` | 2 |
| 682 | `[[preparacion_a_la_comunion]]` | 2 |
| 683 | `[[presciencia]]` | 2 |
| 684 | `[[prescripcion]]` | 2 |
| 685 | `[[prevencion_de_abusos]]` | 2 |
| 686 | `[[primer_concilio_de_constantinopla]]` | 2 |
| 687 | `[[principio_de_doble_efecto]]` | 2 |
| 688 | `[[principio_de_noncontradiccion]]` | 2 |
| 689 | `[[privatio_boni]]` | 2 |
| 690 | `[[proceso_penal_extrajudicial]]` | 2 |
| 691 | `[[profecia_de_simeon]]` | 2 |
| 692 | `[[profesion_temporal]]` | 2 |
| 693 | `[[promesa_de_eternidad]]` | 2 |
| 694 | `[[propio_de_la_misa]]` | 2 |
| 695 | `[[proverbios]]` | 2 |
| 696 | `[[pureza-de-corazon]]` | 2 |
| 697 | `[[purificacion_del_corazon]]` | 2 |
| 698 | `[[quaestio_disputata]]` | 2 |
| 699 | `[[querella_de_las_investiduras]]` | 2 |
| 700 | `[[quinque_viae]]` | 2 |
| 701 | `[[racismo]]` | 2 |
| 702 | `[[raices_cristianas_de_europa]]` | 2 |
| 703 | `[[realizacion_de_si]]` | 2 |
| 704 | `[[reato_de_pena_temporal]]` | 2 |
| 705 | `[[redencion_de_la_humanidad]]` | 2 |
| 706 | `[[refectorio]]` | 2 |
| 707 | `[[reforma_agraria]]` | 2 |
| 708 | `[[reforma_catolica]]` | 2 |
| 709 | `[[regsb]]` | 2 |
| 710 | `[[reina_de_la_paz]]` | 2 |
| 711 | `[[religion_y_politica]]` | 2 |
| 712 | `[[rendicion]]` | 2 |
| 713 | `[[rendicion_de_cuentas]]` | 2 |
| 714 | `[[renovacion_de_la_legion]]` | 2 |
| 715 | `[[renovacion_sacerdotal]]` | 2 |
| 716 | `[[rescate]]` | 2 |
| 717 | `[[restitucion_in_integrum]]` | 2 |
| 718 | `[[revelacion_trinitaria]]` | 2 |
| 719 | `[[revolucion_rusa]]` | 2 |
| 720 | `[[riqueza]]` | 2 |
| 721 | `[[rubricas]]` | 2 |
| 722 | `[[sabiduria_de_dios]]` | 2 |
| 723 | `[[sabiduria_de_la_cruz]]` | 2 |
| 724 | `[[sacerdocio_comun_y_ministerial]]` | 2 |
| 725 | `[[sacerdocio_real]]` | 2 |
| 726 | `[[sacerdote]]` | 2 |
| 727 | `[[sacerdote_en_persona_christi]]` | 2 |
| 728 | `[[sacramento_de_la_eucaristia]]` | 2 |
| 729 | `[[sacramento_de_unidad]]` | 2 |
| 730 | `[[saladino]]` | 2 |
| 731 | `[[salmo_22]]` | 2 |
| 732 | `[[salud_publica]]` | 2 |
| 733 | `[[saludo]]` | 2 |
| 734 | `[[salve_regina]]` | 2 |
| 735 | `[[sana_cooperacion]]` | 2 |
| 736 | `[[sanacion_victimas]]` | 2 |
| 737 | `[[santidad_de_maria]]` | 2 |
| 738 | `[[santidad_de_vida]]` | 2 |
| 739 | `[[satanas_y_el_demonio]]` | 2 |
| 740 | `[[saul]]` | 2 |
| 741 | `[[segundo_mandamiento]]` | 2 |
| 742 | `[[sello_de_la_confesion]]` | 2 |
| 743 | `[[semilla]]` | 2 |
| 744 | `[[senal]]` | 2 |
| 745 | `[[seneca]]` | 2 |
| 746 | `[[sensibilidad_personal]]` | 2 |
| 747 | `[[sentido]]` | 2 |
| 748 | `[[sentido_comun]]` | 2 |
| 749 | `[[separacion_conyugal]]` | 2 |
| 750 | `[[separacion_de_mujeres]]` | 2 |
| 751 | `[[septimo_mandamiento]]` | 2 |
| 752 | `[[ser_padre]]` | 2 |
| 753 | `[[seriedad_cristiana]]` | 2 |
| 754 | `[[serpiente]]` | 2 |
| 755 | `[[shekina]]` | 2 |
| 756 | `[[shema]]` | 2 |
| 757 | `[[sifilis]]` | 2 |
| 758 | `[[significado_generador]]` | 2 |
| 759 | `[[signo_de_contradiccion]]` | 2 |
| 760 | `[[silencio_contemplativo]]` | 2 |
| 761 | `[[silencio_de_dios]]` | 2 |
| 762 | `[[sinergismo]]` | 2 |
| 763 | `[[sinodo_de_la_familia]]` | 2 |
| 764 | `[[sistema_de_fuerzas]]` | 2 |
| 765 | `[[socialismo]]` | 2 |
| 766 | `[[sociologia_de_la_religion]]` | 2 |
| 767 | `[[soledad_original]]` | 2 |
| 768 | `[[solidaridad_de_dios]]` | 2 |
| 769 | `[[solidarnosc]]` | 2 |
| 770 | `[[sollicitudo_omnium_ecclesiarum]]` | 2 |
| 771 | `[[statio]]` | 2 |
| 772 | `[[status_naturae_lapsae]]` | 2 |
| 773 | `[[status_naturae_redemptae]]` | 2 |
| 774 | `[[subsistencia_del_alma]]` | 2 |
| 775 | `[[suplicio_mistico]]` | 2 |
| 776 | `[[supresion_de_la_compania_de_jesus]]` | 2 |
| 777 | `[[tamar]]` | 2 |
| 778 | `[[temporalidad]]` | 2 |
| 779 | `[[tentaciones]]` | 2 |
| 780 | `[[tentaciones_de_jesus]]` | 2 |
| 781 | `[[teofania_bautismo]]` | 2 |
| 782 | `[[teologia_de_la_belleza]]` | 2 |
| 783 | `[[teologia_de_la_mujer]]` | 2 |
| 784 | `[[teologia_de_la_nacion]]` | 2 |
| 785 | `[[tercer_mundo]]` | 2 |
| 786 | `[[territorio]]` | 2 |
| 787 | `[[thomismo]]` | 2 |
| 788 | `[[tipo_de_la_iglesia]]` | 2 |
| 789 | `[[tradicion_(teologia)]]` | 2 |
| 790 | `[[transmision_de_la_fe]]` | 2 |
| 791 | `[[transparencia]]` | 2 |
| 792 | `[[transparencia_institucional]]` | 2 |
| 793 | `[[trascendentales_del_ser]]` | 2 |
| 794 | `[[trauma]]` | 2 |
| 795 | `[[tres_capitulos]]` | 2 |
| 796 | `[[tres_trascendentales]]` | 2 |
| 797 | `[[trivium]]` | 2 |
| 798 | `[[ultimo_adan]]` | 2 |
| 799 | `[[universidad_catolica]]` | 2 |
| 800 | `[[v_conferencia_general_del_episcopado_latinoamericano]]` | 2 |
| 801 | `[[vacio_existencial]]` | 2 |
| 802 | `[[varon_de_dolores]]` | 2 |
| 803 | `[[vaticano_ii]]` | 2 |
| 804 | `[[verdad_objetiva]]` | 2 |
| 805 | `[[verdad_sobre_el_hombre]]` | 2 |
| 806 | `[[verdad_subjetiva]]` | 2 |
| 807 | `[[veritatem_facere_in_caritate]]` | 2 |
| 808 | `[[vestimenta_religiosa]]` | 2 |
| 809 | `[[via_mistica]]` | 2 |
| 810 | `[[victimas_de_abuso]]` | 2 |
| 811 | `[[vida_eclesial]]` | 2 |
| 812 | `[[vida_eucaristica]]` | 2 |
| 813 | `[[vida_mistica]]` | 2 |
| 814 | `[[vigilias]]` | 2 |
| 815 | `[[vinculo_de_caridad]]` | 2 |
| 816 | `[[violencia_religiosa]]` | 2 |
| 817 | `[[virgen_de_guadalupe]]` | 2 |
| 818 | `[[vision_integral_del_hombre]]` | 2 |
| 819 | `[[visita_apostolica_2009-2010]]` | 2 |
| 820 | `[[vita_consecrata]]` | 2 |
| 821 | `[[vita_nova]]` | 2 |
| 822 | `[[viudez]]` | 2 |
| 823 | `[[voluntario_y_lo_involuntario]]` | 2 |
| 824 | `[[voluntarismo_teologico]]` | 2 |
| 825 | `[[voto_de_fidelidad_y_caridad]]` | 2 |
| 826 | `[[voto_de_no_critica]]` | 2 |
| 827 | `[[zarza_ardiente]]` | 2 |
| 828 | `[[zimri]]` | 2 |
| 829 | `[[04_amadeus_hope_within_creation__elizabeth_scalia\]]` | 1 |
| 830 | `[[04_the_patron_saint_of_holy_souls__nicholas_healy_jr]]` | 1 |
| 831 | `[[05_llegar_a_ser_libre_bernardo_ofrece_una_comprension_radicalmente_cristiana_de_la\]]` | 1 |
| 832 | `[[05_siglo_iii\]]` | 1 |
| 833 | `[[06_el_esplendor_de_la_verdad_el_obispo_varden_explora_el_concepto_de_perfeccion_cri\]]` | 1 |
| 834 | `[[06_poetry_the_doubters_prayer__anne_bronte]]` | 1 |
| 835 | `[[06_tolstoys_prosaic_wisdom__gary_saul_morson\]]` | 1 |
| 836 | `[[06_walker_percys_love_in_the_ruins__matthew_becklo]]` | 1 |
| 837 | `[[07_la_caida_de_mil_las_caidas_mas_destructivas_no_vienen_solo_de_fuera_sino_de_dent\]]` | 1 |
| 838 | `[[07_learning_to_live_in_the_blighted_place__andrew_petiprin]]` | 1 |
| 839 | `[[07_siglo_iv\]]` | 1 |
| 840 | `[[07_the_falling_fruit_of_humble_pruning__laura_cirivan\]]` | 1 |
| 841 | `[[08_film_gravity__matt_paolelli]]` | 1 |
| 842 | `[[08_michael_stevens_the_pentecost]]` | 1 |
| 843 | `[[08_the_priest_the_princess_and_the_penguin__bishop_robert_barron\]]` | 1 |
| 844 | `[[08_yo_lo_glori_care_incluso_en_el_abandono_del_calvario_juan_reconoce_la_gloria_de\]]` | 1 |
| 845 | `[[09_hegel_and_the_immanentizing_of_eschatology__dc_schindler]]` | 1 |
| 846 | `[[09_return_of_the_magi__fr_john_dillon\]]` | 1 |
| 847 | `[[09_siglo_v\]]` | 1 |
| 848 | `[[10_only_god_suffices__richard_whittington]]` | 1 |
| 849 | `[[10_speak_of_god_in_all_things__alison_puzzo\]]` | 1 |
| 850 | `[[10_we_who_are_many_are_one_body_one_bread]]` | 1 |
| 851 | `[[14_sinead_oconnor_hope_in_the_dark__sara_roncskevitz\]]` | 1 |
| 852 | `[[14_tolkien_on_death_and_the_desire_for_deathlessness__holly_ordway]]` | 1 |
| 853 | `[[15_last_things_first__richard_declue]]` | 1 |
| 854 | `[[15_siglo_viii\]]` | 1 |
| 855 | `[[16_carlomagno_bizancio\]]` | 1 |
| 856 | `[[16_feature_flannery_oconnors_prayer_journal__fr_damian_ference]]` | 1 |
| 857 | `[[16_proclaiming_the_death_of_the_lord__fr_edward_lo\]]` | 1 |
| 858 | `[[16_recentering_christian_eschatology_upon_god__matthew_levering]]` | 1 |
| 859 | `[[17_feature_prayer_into_preaching__fr_paul_murray_op]]` | 1 |
| 860 | `[[17_its_the_end_of_the_world_as_ratzinger_knows_it__roland_millare]]` | 1 |
| 861 | `[[17_siglo_ix\]]` | 1 |
| 862 | `[[18_builders_of_a_cathedral_in_print__wof_bible_vol_ii]]` | 1 |
| 863 | `[[18_siglo_turbulento_cirilo_y_metodio_teocracia_del_poder\]]` | 1 |
| 864 | `[[18_special_feature_prayer_as_an_act_of_hope__jacques_philippe]]` | 1 |
| 865 | `[[18_what_if_i_knew__maeve_young\]]` | 1 |
| 866 | `[[19_siglo_x\]]` | 1 |
| 867 | `[[19_spotlight_the_redemption_community__robbie_ocampo]]` | 1 |
| 868 | `[[19_the_journey_of_dr_ken_may]]` | 1 |
| 869 | `[[20_imperio_germanico_de_occidente_conversiones_de_reyes_cluny\]]` | 1 |
| 870 | `[[24_cruzadas_cister_escolastica\]]` | 1 |
| 871 | `[[25_siglo_xiii\]]` | 1 |
| 872 | `[[27_siglo_xiv\]]` | 1 |
| 873 | `[[28_cisma_de_oriente_avion\]]` | 1 |
| 874 | `[[29_siglo_xv\]]` | 1 |
| 875 | `[[30_renacimiento_descubrimiento_conquista_y_evangelizacion_de_america\]]` | 1 |
| 876 | `[[34_absolutismo_regalismo_galicanismo_galileo_america_cristiana\]]` | 1 |
| 877 | `[[36_siglo_xviii\]]` | 1 |
| 878 | `[[37_revolucion_francesa_ilustracion_febronianismo_josefismo_supresion_de_la_compaia\]]` | 1 |
| 879 | `[[38_siglo_xix\]]` | 1 |
| 880 | `[[39_napoleon_restauracion_europea_revolucion_industrial_liberalismo\]]` | 1 |
| 881 | `[[40_siglo_xx\]]` | 1 |
| 882 | `[[abad-juan]]` | 1 |
| 883 | `[[abad-macario]]` | 1 |
| 884 | `[[abad-nesteros]]` | 1 |
| 885 | `[[abad-piamon]]` | 1 |
| 886 | `[[abad-pinufio]]` | 1 |
| 887 | `[[abandono_de_dios]]` | 1 |
| 888 | `[[abandono_providencial]]` | 1 |
| 889 | `[[abbrev]]` | 1 |
| 890 | `[[abluciones]]` | 1 |
| 891 | `[[abluciones_rituales]]` | 1 |
| 892 | `[[aboli_esclavitud]]` | 1 |
| 893 | `[[abominacion_de_la_desolacion]]` | 1 |
| 894 | `[[aborto_procurado]]` | 1 |
| 895 | `[[abreviaturas_biblicas]]` | 1 |
| 896 | `[[absolutismo]]` | 1 |
| 897 | `[[absolutismo_regalismo_galicanismo_galileo_america_cristiana]]` | 1 |
| 898 | `[[abusadores_fueron_victimas]]` | 1 |
| 899 | `[[abusadores_superiores]]` | 1 |
| 900 | `[[abuso_de_menores]]` | 1 |
| 901 | `[[abuso_de_poder]]` | 1 |
| 902 | `[[abuso_sexual_menor]]` | 1 |
| 903 | `[[accio_catolica]]` | 1 |
| 904 | `[[accion_pastoral]]` | 1 |
| 905 | `[[accountability_social]]` | 1 |
| 906 | `[[aceptacion_del_cuerpo]]` | 1 |
| 907 | `[[acercamiento_activo_a_victimas]]` | 1 |
| 908 | `[[acompanamiento_familias_necesidades_especiales]]` | 1 |
| 909 | `[[acta_de_supremacia]]` | 1 |
| 910 | `[[actitud_homilista]]` | 1 |
| 911 | `[[actitud_misionera]]` | 1 |
| 912 | `[[actividad_humana]]` | 1 |
| 913 | `[[acto_administrativo]]` | 1 |
| 914 | `[[acto_de_dolor]]` | 1 |
| 915 | `[[acto_del_cuerpo]]` | 1 |
| 916 | `[[acto_exterior]]` | 1 |
| 917 | `[[acto_y_potencia]]` | 1 |
| 918 | `[[actualizaciones_estandares_2017]]` | 1 |
| 919 | `[[acusacion_en_apelacion]]` | 1 |
| 920 | `[[acusaciones_sustanciadas]]` | 1 |
| 921 | `[[acusaicion_al_corazon]]` | 1 |
| 922 | `[[adaptacion]]` | 1 |
| 923 | `[[administracion_de_bienes]]` | 1 |
| 924 | `[[admirable_intercambio]]` | 1 |
| 925 | `[[admiracion]]` | 1 |
| 926 | `[[admision_al_noviciado]]` | 1 |
| 927 | `[[adolescencia_catolica]]` | 1 |
| 928 | `[[adolescentes]]` | 1 |
| 929 | `[[adonai]]` | 1 |
| 930 | `[[adoptio_filii]]` | 1 |
| 931 | `[[adoracion_perpetua]]` | 1 |
| 932 | `[[adquisicion]]` | 1 |
| 933 | `[[adultera]]` | 1 |
| 934 | `[[adulterio_de_corazon]]` | 1 |
| 935 | `[[adultez]]` | 1 |
| 936 | `[[adventus_medius]]` | 1 |
| 937 | `[[advocata]]` | 1 |
| 938 | `[[afirmacion]]` | 1 |
| 939 | `[[afirmacion_de_la_persona]]` | 1 |
| 940 | `[[afirmacion_humanistica]]` | 1 |
| 941 | `[[afroamericanos]]` | 1 |
| 942 | `[[agentes_de_la_formacion]]` | 1 |
| 943 | `[[agosto_15]]` | 1 |
| 944 | `[[agua_y_vino]]` | 1 |
| 945 | `[[agustinismo]]` | 1 |
| 946 | `[[aislamiento_social]]` | 1 |
| 947 | `[[ajias]]` | 1 |
| 948 | `[[alas_de_dios]]` | 1 |
| 949 | `[[alegria_espiritual]]` | 1 |
| 950 | `[[alejandria]]` | 1 |
| 951 | `[[alejandro_magno]]` | 1 |
| 952 | `[[aleksandr_men]]` | 1 |
| 953 | `[[alianza_de_amor]]` | 1 |
| 954 | `[[alianza_matrimonial]]` | 1 |
| 955 | `[[alimentarlos]]` | 1 |
| 956 | `[[alipio]]` | 1 |
| 957 | `[[amabilidad]]` | 1 |
| 958 | `[[ambidextros]]` | 1 |
| 959 | `[[americanismo]]` | 1 |
| 960 | `[[amnon]]` | 1 |
| 961 | `[[amor_a_la_iglesia]]` | 1 |
| 962 | `[[amor_a_la_verdad]]` | 1 |
| 963 | `[[amor_como_conocimiento]]` | 1 |
| 964 | `[[amor_esponsalicio]]` | 1 |
| 965 | `[[amor_fraterno]]` | 1 |
| 966 | `[[amor_incondicional_de_dios]]` | 1 |
| 967 | `[[amor_kenotico]]` | 1 |
| 968 | `[[amor_perfecto]]` | 1 |
| 969 | `[[amor_trinitario]]` | 1 |
| 970 | `[[amor_y_responsabilidad]]` | 1 |
| 971 | `[[anacoreta]]` | 1 |
| 972 | `[[ananias_y_safira]]` | 1 |
| 973 | `[[anestesia_espiritual]]` | 1 |
| 974 | `[[angeles_caidos]]` | 1 |
| 975 | `[[angelus]]` | 1 |
| 976 | `[[anglicanismo]]` | 1 |
| 977 | `[[anglicanorum_coetibus]]` | 1 |
| 978 | `[[aniquilacion_espiritual]]` | 1 |
| 979 | `[[aniquilamiento]]` | 1 |
| 980 | `[[ano_jubilar_2000]]` | 1 |
| 981 | `[[anonadamiento]]` | 1 |
| 982 | `[[anonimato]]` | 1 |
| 983 | `[[ansiedad_depresion_infantil_y_fe]]` | 1 |
| 984 | `[[ansiedad_infantil]]` | 1 |
| 985 | `[[anticlericalismo]]` | 1 |
| 986 | `[[anticoncepcion_y_fiv]]` | 1 |
| 987 | `[[antiespeculativismo]]` | 1 |
| 988 | `[[antinomismo]]` | 1 |
| 989 | `[[antitipo]]` | 1 |
| 990 | `[[antologia_del_delegado_pontificio]]` | 1 |
| 991 | `[[antropogenesis]]` | 1 |
| 992 | `[[antropologia_cosmica]]` | 1 |
| 993 | `[[antropologia_del_hombre_historico]]` | 1 |
| 994 | `[[antropologia_paulina]]` | 1 |
| 995 | `[[anuncio_profetico]]` | 1 |
| 996 | `[[apariciones_del_resucitado]]` | 1 |
| 997 | `[[apelacion_al_concilio_universal]]` | 1 |
| 998 | `[[apertura_a_la_fecundidad]]` | 1 |
| 999 | `[[aplicacion_codigo_cic_cceo]]` | 1 |
| 1000 | `[[apocaliptica]]` | 1 |
| 1001 | `[[apophthegmata_patrum]]` | 1 |
| 1002 | `[[apostol_pedro]]` | 1 |
| 1003 | `[[apostolado_de_la_oracion]]` | 1 |
| 1004 | `[[apoyo_iglesia_sociedad]]` | 1 |
| 1005 | `[[appetitus]]` | 1 |
| 1006 | `[[appetitus_concupiscibilis]]` | 1 |
| 1007 | `[[aprobacion_canonica]]` | 1 |
| 1008 | `[[aprobacion_eclesiastica_de_libros]]` | 1 |
| 1009 | `[[arbre_de_la_ciencia]]` | 1 |
| 1010 | `[[argumentacion]]` | 1 |
| 1011 | `[[armas_espirituales]]` | 1 |
| 1012 | `[[armonia]]` | 1 |
| 1013 | `[[arresto]]` | 1 |
| 1014 | `[[arte_clasico]]` | 1 |
| 1015 | `[[arte_cristiano]]` | 1 |
| 1016 | `[[arte_de_distinguir]]` | 1 |
| 1017 | `[[arte_sacra]]` | 1 |
| 1018 | `[[arte_sagrado]]` | 1 |
| 1019 | `[[arte_y_religion]]` | 1 |
| 1020 | `[[artista]]` | 1 |
| 1021 | `[[asael]]` | 1 |
| 1022 | `[[ascetica_franciscana]]` | 1 |
| 1023 | `[[asentimiento_de_la_fe]]` | 1 |
| 1024 | `[[asesinos]]` | 1 |
| 1025 | `[[asociacion_medica_catolica]]` | 1 |
| 1026 | `[[asociaciones_laicales]]` | 1 |
| 1027 | `[[asociacionismo]]` | 1 |
| 1028 | `[[atajia]]` | 1 |
| 1029 | `[[atarassia]]` | 1 |
| 1030 | `[[ateismo_ilustrado]]` | 1 |
| 1031 | `[[ateismo_militante]]` | 1 |
| 1032 | `[[ateismo_piadoso]]` | 1 |
| 1033 | `[[ateismo_y_politica]]` | 1 |
| 1034 | `[[atencion_a_bullying_entre_menores]]` | 1 |
| 1035 | `[[atencion_a_la_afectividad]]` | 1 |
| 1036 | `[[atencion_a_victimas]]` | 1 |
| 1037 | `[[atencion_en_la_oracion]]` | 1 |
| 1038 | `[[atentado_1981]]` | 1 |
| 1039 | `[[atraccion_perenne]]` | 1 |
| 1040 | `[[atraccion_reciproca]]` | 1 |
| 1041 | `[[ausencia]]` | 1 |
| 1042 | `[[autarquia_humanistica]]` | 1 |
| 1043 | `[[autoabnegacion]]` | 1 |
| 1044 | `[[autocritica_eclesial]]` | 1 |
| 1045 | `[[autoestima]]` | 1 |
| 1046 | `[[autoestima_cristiana]]` | 1 |
| 1047 | `[[autolesion]]` | 1 |
| 1048 | `[[autonomia_de_la_sensualidad]]` | 1 |
| 1049 | `[[autonomia_de_las_realidades_temporales]]` | 1 |
| 1050 | `[[autoposesion]]` | 1 |
| 1051 | `[[autor_sicari]]` | 1 |
| 1052 | `[[autoridad_de_la_iglesia]]` | 1 |
| 1053 | `[[autoridad_eclesiastica]]` | 1 |
| 1054 | `[[autoridad_magisterial]]` | 1 |
| 1055 | `[[autoridad_papal]]` | 1 |
| 1056 | `[[autoridad_paterna]]` | 1 |
| 1057 | `[[autoridad_y_amor]]` | 1 |
| 1058 | `[[autorizacion_extrajudicial_por_cdf]]` | 1 |
| 1059 | `[[aviso]]` | 1 |
| 1060 | `[[azarias]]` | 1 |
| 1061 | `[[baile]]` | 1 |
| 1062 | `[[balthasar_hans_urs_von]]` | 1 |
| 1063 | `[[barcelona]]` | 1 |
| 1064 | `[[barrabas]]` | 1 |
| 1065 | `[[batalla_de_poitiers]]` | 1 |
| 1066 | `[[bautismo_con_fuego]]` | 1 |
| 1067 | `[[bautista]]` | 1 |
| 1068 | `[[bayos]]` | 1 |
| 1069 | `[[belleza_creacion]]` | 1 |
| 1070 | `[[belleza_femenina]]` | 1 |
| 1071 | `[[bendicion_de_la_mesa]]` | 1 |
| 1072 | `[[bendicion_sacerdotal]]` | 1 |
| 1073 | `[[bergson]]` | 1 |
| 1074 | `[[betel]]` | 1 |
| 1075 | `[[bhujangasana]]` | 1 |
| 1076 | `[[bi-subjetividad]]` | 1 |
| 1077 | `[[bien_supremo]]` | 1 |
| 1078 | `[[bienes_del_matrimonio]]` | 1 |
| 1079 | `[[bio_psicologia]]` | 1 |
| 1080 | `[[bioetica_catolica]]` | 1 |
| 1081 | `[[biopolitica]]` | 1 |
| 1082 | `[[biotecnologias]]` | 1 |
| 1083 | `[[blanca_de_navarra]]` | 1 |
| 1084 | `[[blas_carlo_acutis]]` | 1 |
| 1085 | `[[boca]]` | 1 |
| 1086 | `[[bodas]]` | 1 |
| 1087 | `[[bondad_de_dios]]` | 1 |
| 1088 | `[[bondad_del_acto]]` | 1 |
| 1089 | `[[bonum_diffusivum_sui]]` | 1 |
| 1090 | `[[buena_nueva]]` | 1 |
| 1091 | `[[buena_nueva_de_la_familia]]` | 1 |
| 1092 | `[[buenafama]]` | 1 |
| 1093 | `[[burguesia]]` | 1 |
| 1094 | `[[busqueda_tesoro_dios]]` | 1 |
| 1095 | `[[cadena_de_abuso_del_p_maciel]]` | 1 |
| 1096 | `[[caida_anterior_eva]]` | 1 |
| 1097 | `[[caida_de_lucifer]]` | 1 |
| 1098 | `[[caida_de_numenor]]` | 1 |
| 1099 | `[[caifas]]` | 1 |
| 1100 | `[[calendario_sacerdotal]]` | 1 |
| 1101 | `[[calma]]` | 1 |
| 1102 | `[[calvario]]` | 1 |
| 1103 | `[[cambio_cultural]]` | 1 |
| 1104 | `[[cambio_de_paradigma]]` | 1 |
| 1105 | `[[camino_privilegiado]]` | 1 |
| 1106 | `[[canales_denuncia]]` | 1 |
| 1107 | `[[canales_independientes_denuncia]]` | 1 |
| 1108 | `[[candelero]]` | 1 |
| 1109 | `[[candidatura]]` | 1 |
| 1110 | `[[candor]]` | 1 |
| 1111 | `[[canon_747]]` | 1 |
| 1112 | `[[canon_romano]]` | 1 |
| 1113 | `[[canteur_de_education]]` | 1 |
| 1114 | `[[cantico_del_hermano_sol]]` | 1 |
| 1115 | `[[canto_liturgico]]` | 1 |
| 1116 | `[[canto_sagrado]]` | 1 |
| 1117 | `[[cantor]]` | 1 |
| 1118 | `[[capacidad]]` | 1 |
| 1119 | `[[capacitacion_ambientes_seguros]]` | 1 |
| 1120 | `[[capacitacion_en_acompanamiento]]` | 1 |
| 1121 | `[[capilla_privada]]` | 1 |
| 1122 | `[[caracter_comunitario_del_sacerdocio]]` | 1 |
| 1123 | `[[caracter_sexual_de_la_verguenza]]` | 1 |
| 1124 | `[[cardenal_secretario_de_estado]]` | 1 |
| 1125 | `[[carencias_historicas_lc]]` | 1 |
| 1126 | `[[caridad_bien_ordenada]]` | 1 |
| 1127 | `[[caridad_conyugal]]` | 1 |
| 1128 | `[[caridad_integral]]` | 1 |
| 1129 | `[[caridad_intelectual]]` | 1 |
| 1130 | `[[caridad_permanente]]` | 1 |
| 1131 | `[[caridad_social]]` | 1 |
| 1132 | `[[carisma_del_instituto]]` | 1 |
| 1133 | `[[carpe_diem]]` | 1 |
| 1134 | `[[carta_dg_2018]]` | 1 |
| 1135 | `[[cartas_joanicas]]` | 1 |
| 1136 | `[[casas_de_formacion]]` | 1 |
| 1137 | `[[case_for_jesus]]` | 1 |
| 1138 | `[[castidad_perfecta]]` | 1 |
| 1139 | `[[castor]]` | 1 |
| 1140 | `[[catalina_de_siena]]` | 1 |
| 1141 | `[[catarismo]]` | 1 |
| 1142 | `[[catolicidad_de_la_iglesia]]` | 1 |
| 1143 | `[[causa_final]]` | 1 |
| 1144 | `[[causalidad]]` | 1 |
| 1145 | `[[causas_estructurales_de_la_migracion]]` | 1 |
| 1146 | `[[ceis]]` | 1 |
| 1147 | `[[celam]]` | 1 |
| 1148 | `[[celebracion_del_matrimonio]]` | 1 |
| 1149 | `[[celebracion_eucaristica]]` | 1 |
| 1150 | `[[celestio]]` | 1 |
| 1151 | `[[celo_espiritual]]` | 1 |
| 1152 | `[[cenaculo]]` | 1 |
| 1153 | `[[censo_de_quirinio]]` | 1 |
| 1154 | `[[censura]]` | 1 |
| 1155 | `[[centralidad_de_la_victima]]` | 1 |
| 1156 | `[[cercania_pastoral]]` | 1 |
| 1157 | `[[ceremonial]]` | 1 |
| 1158 | `[[certificacion_praesidium]]` | 1 |
| 1159 | `[[cesarea_de_filipo]]` | 1 |
| 1160 | `[[chakras]]` | 1 |
| 1161 | `[[chivo_expiatorio]]` | 1 |
| 1162 | `[[cicero]]` | 1 |
| 1163 | `[[ciceron]]` | 1 |
| 1164 | `[[ciencia-espiritual]]` | 1 |
| 1165 | `[[ciencia-practica]]` | 1 |
| 1166 | `[[ciencia-teoretica]]` | 1 |
| 1167 | `[[ciencia_contemporanea]]` | 1 |
| 1168 | `[[ciencia_divina]]` | 1 |
| 1169 | `[[ciencia_don]]` | 1 |
| 1170 | `[[ciencia_medica_y_castidad]]` | 1 |
| 1171 | `[[ciencia_y_religion]]` | 1 |
| 1172 | `[[cientismo]]` | 1 |
| 1173 | `[[cipriano_de_cartago]]` | 1 |
| 1174 | `[[circumincesio]]` | 1 |
| 1175 | `[[circuncision_de_jesus]]` | 1 |
| 1176 | `[[cirilo_de_alexandria]]` | 1 |
| 1177 | `[[ciro_el_grande]]` | 1 |
| 1178 | `[[cisma_de_acacio]]` | 1 |
| 1179 | `[[cisma_de_oriente_avion]]` | 1 |
| 1180 | `[[cisma_de_oriente_y_occidente]]` | 1 |
| 1181 | `[[cisma_laurenciano]]` | 1 |
| 1182 | `[[cistercienses]]` | 1 |
| 1183 | `[[citacion_judicial]]` | 1 |
| 1184 | `[[ciudad]]` | 1 |
| 1185 | `[[ciudades_de_refugio]]` | 1 |
| 1186 | `[[civilizacion_de_la_muerte]]` | 1 |
| 1187 | `[[clara_vita_de_la_comunidad]]` | 1 |
| 1188 | `[[clarisas]]` | 1 |
| 1189 | `[[clc-2020]]` | 1 |
| 1190 | `[[cluny]]` | 1 |
| 1191 | `[[code]]` | 1 |
| 1192 | `[[codes_de_conducta]]` | 1 |
| 1193 | `[[codice_de_derecho_canonico]]` | 1 |
| 1194 | `[[codigo_de_la_alianza]]` | 1 |
| 1195 | `[[codigo_numerico]]` | 1 |
| 1196 | `[[coeducacion]]` | 1 |
| 1197 | `[[coherederos]]` | 1 |
| 1198 | `[[coherencia_cristiana]]` | 1 |
| 1199 | `[[coherencia_de_la_opcion]]` | 1 |
| 1200 | `[[colaboracion_con_autoridades_civiles]]` | 1 |
| 1201 | `[[colaboracion_con_el_creador]]` | 1 |
| 1202 | `[[colcas-i]]` | 1 |
| 1203 | `[[colcas-ii]]` | 1 |
| 1204 | `[[colegialidad]]` | 1 |
| 1205 | `[[colegio_especial_de_juristas]]` | 1 |
| 1206 | `[[coloquio]]` | 1 |
| 1207 | `[[combate]]` | 1 |
| 1208 | `[[comemplementariedad]]` | 1 |
| 1209 | `[[comite_de_ambientes_seguros]]` | 1 |
| 1210 | `[[comite_revision]]` | 1 |
| 1211 | `[[communio_personarum]]` | 1 |
| 1212 | `[[communio_teologia]]` | 1 |
| 1213 | `[[competencia]]` | 1 |
| 1214 | `[[complacencia_noble]]` | 1 |
| 1215 | `[[complementariedad_conyugal]]` | 1 |
| 1216 | `[[comportamiento]]` | 1 |
| 1217 | `[[comportamiento_objeto_de_explicacion]]` | 1 |
| 1218 | `[[composicion_acto_potencia]]` | 1 |
| 1219 | `[[composicion_esencia_existencia]]` | 1 |
| 1220 | `[[compromiso_casuistico]]` | 1 |
| 1221 | `[[compromiso_enmienda]]` | 1 |
| 1222 | `[[compromiso_reparacion_reconciliacion]]` | 1 |
| 1223 | `[[compromiso_temporal_del_cristiano]]` | 1 |
| 1224 | `[[compuncion_del_corazon]]` | 1 |
| 1225 | `[[comunicacion_a_ordinario]]` | 1 |
| 1226 | `[[comunicacion_corporativa]]` | 1 |
| 1227 | `[[comunicacion_in_sacris]]` | 1 |
| 1228 | `[[comunicacion_interpersonal]]` | 1 |
| 1229 | `[[comunicacion_liturgica]]` | 1 |
| 1230 | `[[comunicacion_por_escritura]]` | 1 |
| 1231 | `[[comunicado_capitular_2014]]` | 1 |
| 1232 | `[[comunicatio_idiomatum]]` | 1 |
| 1233 | `[[comunidad_de_amor]]` | 1 |
| 1234 | `[[comunidad_de_naciones]]` | 1 |
| 1235 | `[[comunidad_educativa]]` | 1 |
| 1236 | `[[comunidad_personelli]]` | 1 |
| 1237 | `[[comunidad_terapeutica]]` | 1 |
| 1238 | `[[comunidad_trinitaria]]` | 1 |
| 1239 | `[[comunio_personarum]]` | 1 |
| 1240 | `[[comunion_bien_hecha]]` | 1 |
| 1241 | `[[comunion_con_dios]]` | 1 |
| 1242 | `[[comunion_diaria]]` | 1 |
| 1243 | `[[comunion_escatologica]]` | 1 |
| 1244 | `[[comunion_fraterna]]` | 1 |
| 1245 | `[[comunion_misionera]]` | 1 |
| 1246 | `[[comunion_personarum]]` | 1 |
| 1247 | `[[concepcion_subjetiva_de_la_fe]]` | 1 |
| 1248 | `[[concilio_de_cartago_418]]` | 1 |
| 1249 | `[[concilio_de_cartago_iii]]` | 1 |
| 1250 | `[[concilio_de_constantinopla]]` | 1 |
| 1251 | `[[concilio_de_constantinopla_iv]]` | 1 |
| 1252 | `[[concilio_de_constantza]]` | 1 |
| 1253 | `[[concilio_de_elvira]]` | 1 |
| 1254 | `[[concilio_de_lyon_ii]]` | 1 |
| 1255 | `[[concilio_de_roma_382]]` | 1 |
| 1256 | `[[concilio_romano_382]]` | 1 |
| 1257 | `[[conclusion_mariana]]` | 1 |
| 1258 | `[[concordancia_entre_fe_y_razon]]` | 1 |
| 1259 | `[[concupiscencia_de_la_mirada]]` | 1 |
| 1260 | `[[concurrencia_divina]]` | 1 |
| 1261 | `[[condena_de_543]]` | 1 |
| 1262 | `[[condicion_humana]]` | 1 |
| 1263 | `[[conexion_entre_vicios]]` | 1 |
| 1264 | `[[conferencia_dg_mexico_2019]]` | 1 |
| 1265 | `[[conferencia_episcopal]]` | 1 |
| 1266 | `[[conferencia_episcopal_espanola]]` | 1 |
| 1267 | `[[confesiones]]` | 1 |
| 1268 | `[[confesores]]` | 1 |
| 1269 | `[[confianza_espiritual]]` | 1 |
| 1270 | `[[configuracion_sacramental]]` | 1 |
| 1271 | `[[confiteor]]` | 1 |
| 1272 | `[[conflicto_humano]]` | 1 |
| 1273 | `[[conformismo]]` | 1 |
| 1274 | `[[congregaciones_romanas]]` | 1 |
| 1275 | `[[congreso_eucaristico_de_budapest]]` | 1 |
| 1276 | `[[conocimiento_cientifico]]` | 1 |
| 1277 | `[[conocimiento_concupiscente]]` | 1 |
| 1278 | `[[conocimiento_de_la_escritura]]` | 1 |
| 1279 | `[[conocimiento_del_bien_y_del_mal]]` | 1 |
| 1280 | `[[conocimiento_divino]]` | 1 |
| 1281 | `[[conocimiento_generacion]]` | 1 |
| 1282 | `[[conocimiento_personal]]` | 1 |
| 1283 | `[[conocimiento_sensitivo_y_lenguaje]]` | 1 |
| 1284 | `[[consagracion_a_dios]]` | 1 |
| 1285 | `[[consagracion_de_rusia]]` | 1 |
| 1286 | `[[consagracion_sacrifega]]` | 1 |
| 1287 | `[[consagracion_vida]]` | 1 |
| 1288 | `[[consciencia_de_la_persona]]` | 1 |
| 1289 | `[[consejo_de_casa]]` | 1 |
| 1290 | `[[consentimiento_a_la_cruz]]` | 1 |
| 1291 | `[[consentimiento_escrito_padres]]` | 1 |
| 1292 | `[[conservacion_de_las_criaturas]]` | 1 |
| 1293 | `[[conservacion_informacion]]` | 1 |
| 1294 | `[[conservadurismo]]` | 1 |
| 1295 | `[[consolacion_y_desolacion]]` | 1 |
| 1296 | `[[consolador]]` | 1 |
| 1297 | `[[constitucion_divina_de_la_iglesia]]` | 1 |
| 1298 | `[[constituciones_de_la_sociedad_de_vida_apostolica]]` | 1 |
| 1299 | `[[constriccion_del_cuerpo]]` | 1 |
| 1300 | `[[constro_vin_divino]]` | 1 |
| 1301 | `[[consuelo_espiritual]]` | 1 |
| 1302 | `[[consulta]]` | 1 |
| 1303 | `[[consultas]]` | 1 |
| 1304 | `[[consumacion_del_matrimonio]]` | 1 |
| 1305 | `[[consumidor]]` | 1 |
| 1306 | `[[consummatum]]` | 1 |
| 1307 | `[[contemplacion_y_accion]]` | 1 |
| 1308 | `[[continencia_por_el_reino]]` | 1 |
| 1309 | `[[continuidad_del_significado_esponsalicio]]` | 1 |
| 1310 | `[[contrapracticas_evangelizadoras]]` | 1 |
| 1311 | `[[contrareforma]]` | 1 |
| 1312 | `[[contraste_con_el_principio]]` | 1 |
| 1313 | `[[contrato]]` | 1 |
| 1314 | `[[control]]` | 1 |
| 1315 | `[[conversacion]]` | 1 |
| 1316 | `[[conversacion_prepascual]]` | 1 |
| 1317 | `[[conversion_al_catolicismo]]` | 1 |
| 1318 | `[[conversion_de_mentalidades]]` | 1 |
| 1319 | `[[conversion_institucional_continua]]` | 1 |
| 1320 | `[[conversion_y_viudez]]` | 1 |
| 1321 | `[[conyugalidad]]` | 1 |
| 1322 | `[[cooperacion_del_albedrio]]` | 1 |
| 1323 | `[[cooperacion_internacional]]` | 1 |
| 1324 | `[[coordinacion_prevencion_abusos]]` | 1 |
| 1325 | `[[coordinadores_territoriales]]` | 1 |
| 1326 | `[[corazon_de_maria]]` | 1 |
| 1327 | `[[corazon_inquieto]]` | 1 |
| 1328 | `[[cordero_del_dios]]` | 1 |
| 1329 | `[[cornelia]]` | 1 |
| 1330 | `[[coronamiento]]` | 1 |
| 1331 | `[[corporalidad]]` | 1 |
| 1332 | `[[corredentora]]` | 1 |
| 1333 | `[[corresponsabilidad_eclesial]]` | 1 |
| 1334 | `[[corrupcion]]` | 1 |
| 1335 | `[[cosas_indiferentes]]` | 1 |
| 1336 | `[[cosmologia_cristiana]]` | 1 |
| 1337 | `[[costas_judiciales]]` | 1 |
| 1338 | `[[costas_judiciales_canonicas]]` | 1 |
| 1339 | `[[costumbre_del_museo]]` | 1 |
| 1340 | `[[cotredemptrix]]` | 1 |
| 1341 | `[[coventry_patmore]]` | 1 |
| 1342 | `[[covid19_y_salud_mental]]` | 1 |
| 1343 | `[[creacion_de_la_nada]]` | 1 |
| 1344 | `[[creacionismo]]` | 1 |
| 1345 | `[[credo_johanneum]]` | 1 |
| 1346 | `[[credulidad]]` | 1 |
| 1347 | `[[creo_en_dios]]` | 1 |
| 1348 | `[[criatura]]` | 1 |
| 1349 | `[[cripta_de_la_esperanza]]` | 1 |
| 1350 | `[[criterio_absoluto]]` | 1 |
| 1351 | `[[cronologia_de_la_pasion]]` | 1 |
| 1352 | `[[crucifijo_familiar]]` | 1 |
| 1353 | `[[cruzadas_cister_escolastica]]` | 1 |
| 1354 | `[[cuadragesimo_anno]]` | 1 |
| 1355 | `[[cuaternidad]]` | 1 |
| 1356 | `[[cuatro-sentidos-escritura]]` | 1 |
| 1357 | `[[cuatro_postrimerias]]` | 1 |
| 1358 | `[[cuerpo_animal]]` | 1 |
| 1359 | `[[cuerpo_apostolico]]` | 1 |
| 1360 | `[[cuerpo_en_el_arte]]` | 1 |
| 1361 | `[[cuerpo_espiritual]]` | 1 |
| 1362 | `[[cuestiones_incidentales_en_proceso]]` | 1 |
| 1363 | `[[cuidado]]` | 1 |
| 1364 | `[[cuidado_de_la_creacion]]` | 1 |
| 1365 | `[[cuidado_de_las_personas_con_discapacidad]]` | 1 |
| 1366 | `[[cuidado_del_cuerpo]]` | 1 |
| 1367 | `[[cuidado_paliativo]]` | 1 |
| 1368 | `[[culto_a_las_imagenes]]` | 1 |
| 1369 | `[[culto_cristiano]]` | 1 |
| 1370 | `[[culto_de_dulia]]` | 1 |
| 1371 | `[[culto_de_las_imagenes]]` | 1 |
| 1372 | `[[culto_del_cuerpo]]` | 1 |
| 1373 | `[[culto_divino]]` | 1 |
| 1374 | `[[cultura_autentica]]` | 1 |
| 1375 | `[[cultura_contemporanea]]` | 1 |
| 1376 | `[[cultura_de_la_cancelacion]]` | 1 |
| 1377 | `[[cultura_del_consumo]]` | 1 |
| 1378 | `[[cultura_eucaristica]]` | 1 |
| 1379 | `[[cultura_humana]]` | 1 |
| 1380 | `[[cultura_religiosa]]` | 1 |
| 1381 | `[[culturas]]` | 1 |
| 1382 | `[[cumpliemto_de_la_ley]]` | 1 |
| 1383 | `[[cumplimiento_de_la_ley]]` | 1 |
| 1384 | `[[cumplimiento_escatologico]]` | 1 |
| 1385 | `[[cumplimiento_pascual]]` | 1 |
| 1386 | `[[cumplimiento_y_confirmacion]]` | 1 |
| 1387 | `[[cuna]]` | 1 |
| 1388 | `[[cur_deus_homo]]` | 1 |
| 1389 | `[[curacion_del_hijo_del_funcionario_real]]` | 1 |
| 1390 | `[[curacion_milagrosa]]` | 1 |
| 1391 | `[[custodia]]` | 1 |
| 1392 | `[[custodia_del_don]]` | 1 |
| 1393 | `[[cyberbullying]]` | 1 |
| 1394 | `[[dabar]]` | 1 |
| 1395 | `[[damnacion]]` | 1 |
| 1396 | `[[daniel_c_mattson]]` | 1 |
| 1397 | `[[david_prosen]]` | 1 |
| 1398 | `[[dc-convivium]]` | 1 |
| 1399 | `[[de_chardin]]` | 1 |
| 1400 | `[[de_condicionibus]]` | 1 |
| 1401 | `[[decadencia]]` | 1 |
| 1402 | `[[deconstruccion_de_la_fe]]` | 1 |
| 1403 | `[[decreto_de_promulgacion]]` | 1 |
| 1404 | `[[decreto_de_remocion]]` | 1 |
| 1405 | `[[decreto_extrajudicial]]` | 1 |
| 1406 | `[[decreto_promulgacion]]` | 1 |
| 1407 | `[[decreto_sobre_el_ecumenismo]]` | 1 |
| 1408 | `[[defensa_legitima]]` | 1 |
| 1409 | `[[deficiencia_fisica]]` | 1 |
| 1410 | `[[definiciones_dogmaticas]]` | 1 |
| 1411 | `[[degradacion]]` | 1 |
| 1412 | `[[dei_verbum_12]]` | 1 |
| 1413 | `[[delegacion]]` | 1 |
| 1414 | `[[delitos]]` | 1 |
| 1415 | `[[demografia]]` | 1 |
| 1416 | `[[denuncia_profetica]]` | 1 |
| 1417 | `[[denuncias_nuevas_2020]]` | 1 |
| 1418 | `[[deportes]]` | 1 |
| 1419 | `[[depresion]]` | 1 |
| 1420 | `[[depresion_infantil]]` | 1 |
| 1421 | `[[derecho_al_trabajo]]` | 1 |
| 1422 | `[[derecho_apodictico]]` | 1 |
| 1423 | `[[derecho_casuistico]]` | 1 |
| 1424 | `[[derecho_de_castigar]]` | 1 |
| 1425 | `[[derecho_de_gentes]]` | 1 |
| 1426 | `[[derecho_de_propiedad]]` | 1 |
| 1427 | `[[derecho_internacional_humanitario]]` | 1 |
| 1428 | `[[derecho_nativo]]` | 1 |
| 1429 | `[[derecho_propio_del_instituto]]` | 1 |
| 1430 | `[[derrota_de_satanas]]` | 1 |
| 1431 | `[[desagravio_eucaristico]]` | 1 |
| 1432 | `[[desarraigo]]` | 1 |
| 1433 | `[[desarrollo]]` | 1 |
| 1434 | `[[desarrollo_del_dogma]]` | 1 |
| 1435 | `[[descentralizacion]]` | 1 |
| 1436 | `[[descristianizacion]]` | 1 |
| 1437 | `[[descubrimiento_de_america]]` | 1 |
| 1438 | `[[descubrimiento_personal]]` | 1 |
| 1439 | `[[desear]]` | 1 |
| 1440 | `[[desencarnacion_no]]` | 1 |
| 1441 | `[[desengano]]` | 1 |
| 1442 | `[[deseo_carnal]]` | 1 |
| 1443 | `[[deseo_de_conocer]]` | 1 |
| 1444 | `[[deseo_interior_de_la_gloria]]` | 1 |
| 1445 | `[[deseo_rectamente_ordenado]]` | 1 |
| 1446 | `[[desiertos]]` | 1 |
| 1447 | `[[designio_de_amor]]` | 1 |
| 1448 | `[[designio_del_creador]]` | 1 |
| 1449 | `[[desnudez]]` | 1 |
| 1450 | `[[desolacion]]` | 1 |
| 1451 | `[[desorden_interior]]` | 1 |
| 1452 | `[[despersonalizacion]]` | 1 |
| 1453 | `[[devocion_al_sagrado_corazon]]` | 1 |
| 1454 | `[[devocion_eucaristica]]` | 1 |
| 1455 | `[[devocion_maria]]` | 1 |
| 1456 | `[[diagnostico_historico]]` | 1 |
| 1457 | `[[dialogo_con_la_cultura]]` | 1 |
| 1458 | `[[dialogo_intercultural]]` | 1 |
| 1459 | `[[dialogo_personal_con_el_superior]]` | 1 |
| 1460 | `[[dialogo_vocacional]]` | 1 |
| 1461 | `[[diario_espiritual]]` | 1 |
| 1462 | `[[didaskaleion]]` | 1 |
| 1463 | `[[dies_irae]]` | 1 |
| 1464 | `[[difamacion]]` | 1 |
| 1465 | `[[diferencia]]` | 1 |
| 1466 | `[[dificultades]]` | 1 |
| 1467 | `[[dificultades_biblicas]]` | 1 |
| 1468 | `[[difuntos]]` | 1 |
| 1469 | `[[dignidad_del_matrimonio]]` | 1 |
| 1470 | `[[dignidad_del_templo]]` | 1 |
| 1471 | `[[dignidad_femenina_y_fertilidad]]` | 1 |
| 1472 | `[[dignidad_persona_necesidades_especiales]]` | 1 |
| 1473 | `[[dignidad_trabajo]]` | 1 |
| 1474 | `[[dimension_carismatica]]` | 1 |
| 1475 | `[[dimension_contemplativa]]` | 1 |
| 1476 | `[[dimension_eucaristica]]` | 1 |
| 1477 | `[[dimension_institucional]]` | 1 |
| 1478 | `[[dimision_y_deposicion]]` | 1 |
| 1479 | `[[dinamismo_de_la_redencion]]` | 1 |
| 1480 | `[[diogenes]]` | 1 |
| 1481 | `[[dioscoricos]]` | 1 |
| 1482 | `[[diplomacia_pontificia]]` | 1 |
| 1483 | `[[director_de_seccion]]` | 1 |
| 1484 | `[[discernimiento_pastoral]]` | 1 |
| 1485 | `[[disciplina-monastica]]` | 1 |
| 1486 | `[[disciplina_eclesiastica]]` | 1 |
| 1487 | `[[disciplina_franciscana]]` | 1 |
| 1488 | `[[disciplina_penal]]` | 1 |
| 1489 | `[[discipulado_cristiano]]` | 1 |
| 1490 | `[[discipulado_joven]]` | 1 |
| 1491 | `[[discrecion_de_espiritus]]` | 1 |
| 1492 | `[[discurso_de_cafarnaum]]` | 1 |
| 1493 | `[[discurso_escatologico]]` | 1 |
| 1494 | `[[discurso_misionero_mateo_10]]` | 1 |
| 1495 | `[[disenio_de_dios]]` | 1 |
| 1496 | `[[diseno_originario]]` | 1 |
| 1497 | `[[disparidad_de_cultos]]` | 1 |
| 1498 | `[[dispensacion]]` | 1 |
| 1499 | `[[dispersion_de_la_atencion]]` | 1 |
| 1500 | `[[dispersos]]` | 1 |
| 1501 | `[[distancia_del_sufrimiento]]` | 1 |
| 1502 | `[[ditheismo]]` | 1 |
| 1503 | `[[diversa_e_mas]]` | 1 |
| 1504 | `[[divinidad]]` | 1 |
| 1505 | `[[division_interior_del_hombre]]` | 1 |
| 1506 | `[[divulgacion]]` | 1 |
| 1507 | `[[do_lo_que_quieras]]` | 1 |
| 1508 | `[[doble_mandamiento_del_amor]]` | 1 |
| 1509 | `[[doce_tribus]]` | 1 |
| 1510 | `[[doctor_angelico]]` | 1 |
| 1511 | `[[doctrina_de_la_fe]]` | 1 |
| 1512 | `[[dogmas_marianos]]` | 1 |
| 1513 | `[[dogmatica]]` | 1 |
| 1514 | `[[dom_de_las_pasiones]]` | 1 |
| 1515 | `[[domenico_savio]]` | 1 |
| 1516 | `[[domesticacion_taming]]` | 1 |
| 1517 | `[[dominio]]` | 1 |
| 1518 | `[[dominio_del_otro]]` | 1 |
| 1519 | `[[dominio_sobre_la_tierra]]` | 1 |
| 1520 | `[[dominus_iesus]]` | 1 |
| 1521 | `[[don_de_continencia]]` | 1 |
| 1522 | `[[don_de_curacion]]` | 1 |
| 1523 | `[[don_de_curaciones]]` | 1 |
| 1524 | `[[don_de_la_encarnacion]]` | 1 |
| 1525 | `[[don_de_la_persona]]` | 1 |
| 1526 | `[[don_de_profecia]]` | 1 |
| 1527 | `[[don_de_sanacion]]` | 1 |
| 1528 | `[[don_de_si_mismo]]` | 1 |
| 1529 | `[[don_de_teoria]]` | 1 |
| 1530 | `[[don_reciproco]]` | 1 |
| 1531 | `[[donacion_de_pipino]]` | 1 |
| 1532 | `[[donacion_sincera_de_si]]` | 1 |
| 1533 | `[[dones_infusos]]` | 1 |
| 1534 | `[[dones_preternaturales]]` | 1 |
| 1535 | `[[donum_vitae]]` | 1 |
| 1536 | `[[dostoievski]]` | 1 |
| 1537 | `[[douglas_mainwaring]]` | 1 |
| 1538 | `[[duc_in_altum]]` | 1 |
| 1539 | `[[duplicidad_de_la_humanidad]]` | 1 |
| 1540 | `[[duplicidad_del_hombre]]` | 1 |
| 1541 | `[[ecce_homo]]` | 1 |
| 1542 | `[[eckhart]]` | 1 |
| 1543 | `[[eco_de_la_inocencia]]` | 1 |
| 1544 | `[[economia_de_comunion]]` | 1 |
| 1545 | `[[economia_divina]]` | 1 |
| 1546 | `[[economia_solidaria]]` | 1 |
| 1547 | `[[edicion_critica_de_quaracchi]]` | 1 |
| 1548 | `[[ediciones_criticas]]` | 1 |
| 1549 | `[[edicto_de_milan]]` | 1 |
| 1550 | `[[educacion_afectiva]]` | 1 |
| 1551 | `[[educacion_de_la_afectividad]]` | 1 |
| 1552 | `[[educacion_de_la_fe]]` | 1 |
| 1553 | `[[educacion_de_la_libertad]]` | 1 |
| 1554 | `[[educacion_de_las_ninas]]` | 1 |
| 1555 | `[[educacion_en_la_fe]]` | 1 |
| 1556 | `[[educacion_en_libertad]]` | 1 |
| 1557 | `[[educacion_superior_catolica]]` | 1 |
| 1558 | `[[eficacia_sacramental]]` | 1 |
| 1559 | `[[ego_eimi]]` | 1 |
| 1560 | `[[ejecucion_de_la_sentencia]]` | 1 |
| 1561 | `[[ekklesia]]` | 1 |
| 1562 | `[[el_principito]]` | 1 |
| 1563 | `[[eleccion_de_israel]]` | 1 |
| 1564 | `[[electo]]` | 1 |
| 1565 | `[[elemento_del_don]]` | 1 |
| 1566 | `[[elitismo_narcisista]]` | 1 |
| 1567 | `[[eliza_(programa)]]` | 1 |
| 1568 | `[[emaus]]` | 1 |
| 1569 | `[[embrion_humano]]` | 1 |
| 1570 | `[[emc]]` | 1 |
| 1571 | `[[emocion_profunda]]` | 1 |
| 1572 | `[[empatia]]` | 1 |
| 1573 | `[[empirismo]]` | 1 |
| 1574 | `[[encarnacion_del_alma]]` | 1 |
| 1575 | `[[enciclica]]` | 1 |
| 1576 | `[[encomienda]]` | 1 |
| 1577 | `[[encubrimiento_negligencia]]` | 1 |
| 1578 | `[[encuentro_con_las_victimas]]` | 1 |
| 1579 | `[[endometriosis]]` | 1 |
| 1580 | `[[endurecimiento_del_corazon]]` | 1 |
| 1581 | `[[energia_de_caracter]]` | 1 |
| 1582 | `[[enfermos]]` | 1 |
| 1583 | `[[enoc]]` | 1 |
| 1584 | `[[ens_et_verum_convertuntur]]` | 1 |
| 1585 | `[[ensenanza_de_jesus]]` | 1 |
| 1586 | `[[entorno_cultural]]` | 1 |
| 1587 | `[[entrada_en_la_tierra]]` | 1 |
| 1588 | `[[entrega_a_maria]]` | 1 |
| 1589 | `[[entrevista]]` | 1 |
| 1590 | `[[entrevista_vocacional]]` | 1 |
| 1591 | `[[enviado]]` | 1 |
| 1592 | `[[envio]]` | 1 |
| 1593 | `[[envio_misionero]]` | 1 |
| 1594 | `[[epicteto]]` | 1 |
| 1595 | `[[epistemologia]]` | 1 |
| 1596 | `[[epistemologia_tomista]]` | 1 |
| 1597 | `[[epistolas_de_pablo]]` | 1 |
| 1598 | `[[epistolas_pastorales]]` | 1 |
| 1599 | `[[equilibrio_del_don]]` | 1 |
| 1600 | `[[era_constantiniana]]` | 1 |
| 1601 | `[[erasmo_de_rotterdam]]` | 1 |
| 1602 | `[[eremita]]` | 1 |
| 1603 | `[[erotismo]]` | 1 |
| 1604 | `[[escala_de_jacob]]` | 1 |
| 1605 | `[[escapatoria]]` | 1 |
| 1606 | `[[escatalogia]]` | 1 |
| 1607 | `[[esclarecimiento_encubrimiento]]` | 1 |
| 1608 | `[[esclavitud_mariana]]` | 1 |
| 1609 | `[[escribas]]` | 1 |
| 1610 | `[[escritura_sagrada]]` | 1 |
| 1611 | `[[escrituras]]` | 1 |
| 1612 | `[[escrupulos]]` | 1 |
| 1613 | `[[escuela_de_antioquia]]` | 1 |
| 1614 | `[[escuela_de_maria]]` | 1 |
| 1615 | `[[escuela_exegetica_de_alejandria]]` | 1 |
| 1616 | `[[esdras]]` | 1 |
| 1617 | `[[eselect_sect]]` | 1 |
| 1618 | `[[esencia_misionera]]` | 1 |
| 1619 | `[[esfuerzo_espiritual]]` | 1 |
| 1620 | `[[esigenze_originali]]` | 1 |
| 1621 | `[[eslavos]]` | 1 |
| 1622 | `[[esoterismo]]` | 1 |
| 1623 | `[[especies_de_oracion]]` | 1 |
| 1624 | `[[espectaculos]]` | 1 |
| 1625 | `[[esperanza_teologal]]` | 1 |
| 1626 | `[[espiritu_de_compuncion]]` | 1 |
| 1627 | `[[espiritu_de_comunion]]` | 1 |
| 1628 | `[[espiritu_de_reparacion]]` | 1 |
| 1629 | `[[espiritu_humano]]` | 1 |
| 1630 | `[[espiritu_religioso]]` | 1 |
| 1631 | `[[espiritu_vivificante]]` | 1 |
| 1632 | `[[espiritualidad_benedictina]]` | 1 |
| 1633 | `[[espiritualidad_carismatica]]` | 1 |
| 1634 | `[[espiritualidad_conyugal]]` | 1 |
| 1635 | `[[espiritualidad_del_alma]]` | 1 |
| 1636 | `[[espiritualidad_monastica]]` | 1 |
| 1637 | `[[espiritualidad_trinitaria]]` | 1 |
| 1638 | `[[espiritualidadignaciana]]` | 1 |
| 1639 | `[[esponsalicio_significado]]` | 1 |
| 1640 | `[[esponsalicio_virginal]]` | 1 |
| 1641 | `[[espontaneidad]]` | 1 |
| 1642 | `[[estadisticas_de_abuso_1941-2019]]` | 1 |
| 1643 | `[[estadisticas_globales_2020]]` | 1 |
| 1644 | `[[estado_civil]]` | 1 |
| 1645 | `[[estado_de_sospecha]]` | 1 |
| 1646 | `[[estado_sacerdotes_abusadores]]` | 1 |
| 1647 | `[[estado_y_economia]]` | 1 |
| 1648 | `[[estandares_acreditacion_ambientes_seguros]]` | 1 |
| 1649 | `[[estandares_de_acreditacion]]` | 1 |
| 1650 | `[[este_siglo]]` | 1 |
| 1651 | `[[esteban]]` | 1 |
| 1652 | `[[esterilidad_espiritual]]` | 1 |
| 1653 | `[[estetica_liturgica]]` | 1 |
| 1654 | `[[estigmas]]` | 1 |
| 1655 | `[[estilo_vulgar_en_teologia]]` | 1 |
| 1656 | `[[estola]]` | 1 |
| 1657 | `[[estructura_integradora]]` | 1 |
| 1658 | `[[estudio_principal_vida]]` | 1 |
| 1659 | `[[estupor_filosofico]]` | 1 |
| 1660 | `[[etapas_respuesta_institucional]]` | 1 |
| 1661 | `[[eterno_femenino]]` | 1 |
| 1662 | `[[eterno_retorno]]` | 1 |
| 1663 | `[[etica_de_situacion]]` | 1 |
| 1664 | `[[etica_forma_del_eros]]` | 1 |
| 1665 | `[[etica_historica]]` | 1 |
| 1666 | `[[etica_no_solo_estetica]]` | 1 |
| 1667 | `[[etica_politica]]` | 1 |
| 1668 | `[[etica_sexual]]` | 1 |
| 1669 | `[[eticas_filosoficas]]` | 1 |
| 1670 | `[[eucaristia_en_el_sufrimiento]]` | 1 |
| 1671 | `[[eucaristia_y_sociedad]]` | 1 |
| 1672 | `[[eucaristico]]` | 1 |
| 1673 | `[[eucharisticum_mysterium]]` | 1 |
| 1674 | `[[eudaimonia]]` | 1 |
| 1675 | `[[eunucos]]` | 1 |
| 1676 | `[[evaluacion_academica]]` | 1 |
| 1677 | `[[evangelizacion_a_traves_de_la_belleza]]` | 1 |
| 1678 | `[[evangelizacion_adolescentes]]` | 1 |
| 1679 | `[[evangelizacion_comunitaria]]` | 1 |
| 1680 | `[[evangelizacion_infantil]]` | 1 |
| 1681 | `[[evangelizacion_moderna]]` | 1 |
| 1682 | `[[evangelizacion_y_cultura]]` | 1 |
| 1683 | `[[evelyn_waugh]]` | 1 |
| 1684 | `[[evolucionismo]]` | 1 |
| 1685 | `[[examen]]` | 1 |
| 1686 | `[[examen_antes_de_comulgar]]` | 1 |
| 1687 | `[[excitacion]]` | 1 |
| 1688 | `[[exequias_cristianas]]` | 1 |
| 1689 | `[[exequias_eclesiasticas]]` | 1 |
| 1690 | `[[exorcismos]]` | 1 |
| 1691 | `[[experiencia_estetica]]` | 1 |
| 1692 | `[[experiencia_extracorporal]]` | 1 |
| 1693 | `[[experiencia_humana]]` | 1 |
| 1694 | `[[experiencia_mistica]]` | 1 |
| 1695 | `[[experiencia_originaria]]` | 1 |
| 1696 | `[[experiencias_limite]]` | 1 |
| 1697 | `[[experiencias_primordiales]]` | 1 |
| 1698 | `[[experimento_de_la_fe]]` | 1 |
| 1699 | `[[expiracion_y_redencion]]` | 1 |
| 1700 | `[[exposicion_al_mirar]]` | 1 |
| 1701 | `[[exposicion_del_santisimo]]` | 1 |
| 1702 | `[[expulsion_del_estado_clerical]]` | 1 |
| 1703 | `[[exsultet]]` | 1 |
| 1704 | `[[extranjeros]]` | 1 |
| 1705 | `[[f_j_selman]]` | 1 |
| 1706 | `[[facultades_eclesiasticas]]` | 1 |
| 1707 | `[[falsa_penitencia]]` | 1 |
| 1708 | `[[falso_profeta]]` | 1 |
| 1709 | `[[falta_de_confianza_en_dios]]` | 1 |
| 1710 | `[[familia_como_iglesia_domestica]]` | 1 |
| 1711 | `[[familia_de_nazaret]]` | 1 |
| 1712 | `[[familia_espiritual]]` | 1 |
| 1713 | `[[familia_misionera]]` | 1 |
| 1714 | `[[fantasia]]` | 1 |
| 1715 | `[[faraon]]` | 1 |
| 1716 | `[[fariseismo]]` | 1 |
| 1717 | `[[fase_iluminativa]]` | 1 |
| 1718 | `[[fatiga]]` | 1 |
| 1719 | `[[fe_biblica]]` | 1 |
| 1720 | `[[fe_como_amistad]]` | 1 |
| 1721 | `[[fe_de_pedro]]` | 1 |
| 1722 | `[[fe_en_la_iglesia]]` | 1 |
| 1723 | `[[fe_familiar]]` | 1 |
| 1724 | `[[fe_infantil]]` | 1 |
| 1725 | `[[fe_pura]]` | 1 |
| 1726 | `[[fe_y_duda]]` | 1 |
| 1727 | `[[fe_y_recuperacion]]` | 1 |
| 1728 | `[[fe_y_sufrimiento]]` | 1 |
| 1729 | `[[fecundidad_apostolica]]` | 1 |
| 1730 | `[[fecundidad_conyugal]]` | 1 |
| 1731 | `[[fecundidad_del_espiritu]]` | 1 |
| 1732 | `[[fecundidad_espiritual]]` | 1 |
| 1733 | `[[fecundidad_responsable]]` | 1 |
| 1734 | `[[feedback]]` | 1 |
| 1735 | `[[felicitas_y_perpetua]]` | 1 |
| 1736 | `[[feminismo_y_religion]]` | 1 |
| 1737 | `[[ferendae_sententiae]]` | 1 |
| 1738 | `[[fermento_evangelico]]` | 1 |
| 1739 | `[[ferrando_i]]` | 1 |
| 1740 | `[[fervor_misionero]]` | 1 |
| 1741 | `[[fiat_y_amen]]` | 1 |
| 1742 | `[[fidelidad_al_deposito_de_la_fe]]` | 1 |
| 1743 | `[[fidelidad_al_estado]]` | 1 |
| 1744 | `[[fiel]]` | 1 |
| 1745 | `[[fieles]]` | 1 |
| 1746 | `[[fieles_cristianos]]` | 1 |
| 1747 | `[[fieles_laicado]]` | 1 |
| 1748 | `[[fiesta_de_precepto]]` | 1 |
| 1749 | `[[fiesta_inmaculada_concepcion]]` | 1 |
| 1750 | `[[fiestas_religiosas]]` | 1 |
| 1751 | `[[filiacion]]` | 1 |
| 1752 | `[[filosofia_del_dialogo]]` | 1 |
| 1753 | `[[filosofia_del_ser]]` | 1 |
| 1754 | `[[filosofia_patristica]]` | 1 |
| 1755 | `[[fin_del_mundo]]` | 1 |
| 1756 | `[[fin_proximo]]` | 1 |
| 1757 | `[[fin_ultimo_sobrenatural]]` | 1 |
| 1758 | `[[finalidad_sobrenatural]]` | 1 |
| 1759 | `[[finalidad_ultima]]` | 1 |
| 1760 | `[[florecimiento_humano]]` | 1 |
| 1761 | `[[focolari]]` | 1 |
| 1762 | `[[fondo_diocesano]]` | 1 |
| 1763 | `[[fonrnicacion]]` | 1 |
| 1764 | `[[forma_apostoles]]` | 1 |
| 1765 | `[[formacion_de_formadores]]` | 1 |
| 1766 | `[[formacion_de_un_corazon_sacerdotal]]` | 1 |
| 1767 | `[[formacion_humana_del_sacerdote]]` | 1 |
| 1768 | `[[formacion_internacional]]` | 1 |
| 1769 | `[[formacion_para_el_mundo_digital]]` | 1 |
| 1770 | `[[formacion_y_sensibilizacion]]` | 1 |
| 1771 | `[[formalizacion_por_escrito_denuncia]]` | 1 |
| 1772 | `[[formula_de_oracion]]` | 1 |
| 1773 | `[[foro_interno]]` | 1 |
| 1774 | `[[fortaleza_en_la_fe]]` | 1 |
| 1775 | `[[fractura_interior]]` | 1 |
| 1776 | `[[fragmentacion]]` | 1 |
| 1777 | `[[franciscanismo]]` | 1 |
| 1778 | `[[frc-2019]]` | 1 |
| 1779 | `[[frecuencia_de_la_comunion]]` | 1 |
| 1780 | `[[fuego_eterno]]` | 1 |
| 1781 | `[[fuentes_de_la_teologia]]` | 1 |
| 1782 | `[[fugacidad_infancia]]` | 1 |
| 1783 | `[[funcion_de_ensenar]]` | 1 |
| 1784 | `[[funcion_sacerdotal_profetica_y_real]]` | 1 |
| 1785 | `[[funcion_vicaria]]` | 1 |
| 1786 | `[[fundaciones_pias]]` | 1 |
| 1787 | `[[fundador]]` | 1 |
| 1788 | `[[fundamento]]` | 1 |
| 1789 | `[[fundamento_de_la_iglesia]]` | 1 |
| 1790 | `[[gabriel_arcangel]]` | 1 |
| 1791 | `[[galileo_galilei]]` | 1 |
| 1792 | `[[gebira]]` | 1 |
| 1793 | `[[gehena]]` | 1 |
| 1794 | `[[gemido_de_la_creacion]]` | 1 |
| 1795 | `[[genealogia_de_jesus]]` | 1 |
| 1796 | `[[generacion_z]]` | 1 |
| 1797 | `[[generaciones]]` | 1 |
| 1798 | `[[gentil]]` | 1 |
| 1799 | `[[gentiles]]` | 1 |
| 1800 | `[[george_macdonald]]` | 1 |
| 1801 | `[[geppetto]]` | 1 |
| 1802 | `[[giuseppe_e_gs]]` | 1 |
| 1803 | `[[globalizacion_de_la_indiferencia]]` | 1 |
| 1804 | `[[glosario_religioso]]` | 1 |
| 1805 | `[[gnosticismo_pastoral]]` | 1 |
| 1806 | `[[gobierno_eclesiastico]]` | 1 |
| 1807 | `[[gobierno_local]]` | 1 |
| 1808 | `[[gobierno_territorial]]` | 1 |
| 1809 | `[[goethe]]` | 1 |
| 1810 | `[[grabacion_divulgacion_confesion]]` | 1 |
| 1811 | `[[gracos]]` | 1 |
| 1812 | `[[gradualidad_y_conversion]]` | 1 |
| 1813 | `[[gran_analogia]]` | 1 |
| 1814 | `[[gran_comision_mateo_28]]` | 1 |
| 1815 | `[[grandes_hombres]]` | 1 |
| 1816 | `[[grano_de_trigo]]` | 1 |
| 1817 | `[[gratitud_familiar]]` | 1 |
| 1818 | `[[gravamen]]` | 1 |
| 1819 | `[[grillo_parlante]]` | 1 |
| 1820 | `[[gruta_de_la_natividad]]` | 1 |
| 1821 | `[[guadalupe]]` | 1 |
| 1822 | `[[guarda_del_corazon]]` | 1 |
| 1823 | `[[guerra_entre_demonios]]` | 1 |
| 1824 | `[[guerra_espiritual]]` | 1 |
| 1825 | `[[guerras_de_religion]]` | 1 |
| 1826 | `[[guia_espiritual]]` | 1 |
| 1827 | `[[guia_pastoral]]` | 1 |
| 1828 | `[[habitacion_de_dios]]` | 1 |
| 1829 | `[[habitacion_trinitaria]]` | 1 |
| 1830 | `[[habl_snr-2018]]` | 1 |
| 1831 | `[[hacienda_de_proxy]]` | 1 |
| 1832 | `[[hambre]]` | 1 |
| 1833 | `[[haustafeln]]` | 1 |
| 1834 | `[[hegira]]` | 1 |
| 1835 | `[[helenismo]]` | 1 |
| 1836 | `[[helvidio]]` | 1 |
| 1837 | `[[henotikon]]` | 1 |
| 1838 | `[[heraldo_del_misterio]]` | 1 |
| 1839 | `[[heredero]]` | 1 |
| 1840 | `[[herejia_antropomorfita]]` | 1 |
| 1841 | `[[herencia_del_principio]]` | 1 |
| 1842 | `[[heridas_familiares]]` | 1 |
| 1843 | `[[hermanas_de_la_caridad]]` | 1 |
| 1844 | `[[hermandad]]` | 1 |
| 1845 | `[[hermano_leon]]` | 1 |
| 1846 | `[[hermanos]]` | 1 |
| 1847 | `[[hermeneutica_de_la_continuidad]]` | 1 |
| 1848 | `[[hermeneutica_de_la_reforma]]` | 1 |
| 1849 | `[[hermeneutica_teologica]]` | 1 |
| 1850 | `[[herod]]` | 1 |
| 1851 | `[[heroismo]]` | 1 |
| 1852 | `[[hevel]]` | 1 |
| 1853 | `[[higestetica]]` | 1 |
| 1854 | `[[higiene]]` | 1 |
| 1855 | `[[hija_de_jefte]]` | 1 |
| 1856 | `[[hijo_adoptivo_de_dios]]` | 1 |
| 1857 | `[[hijo_unico]]` | 1 |
| 1858 | `[[hijos]]` | 1 |
| 1859 | `[[hilasterion]]` | 1 |
| 1860 | `[[hiperlexia]]` | 1 |
| 1861 | `[[hispana]]` | 1 |
| 1862 | `[[historia_de_la_redaccion]]` | 1 |
| 1863 | `[[historia_del_ethos]]` | 1 |
| 1864 | `[[historia_del_hombre]]` | 1 |
| 1865 | `[[historia_teologica]]` | 1 |
| 1866 | `[[hogar]]` | 1 |
| 1867 | `[[hombre_camino_de_la_iglesia]]` | 1 |
| 1868 | `[[hombre_carnal]]` | 1 |
| 1869 | `[[hombre_celeste]]` | 1 |
| 1870 | `[[hombre_como_unidad_de_cuerpo_y_espiritu]]` | 1 |
| 1871 | `[[hombre_de_concupiscencia]]` | 1 |
| 1872 | `[[hombre_de_la_concupiscencia]]` | 1 |
| 1873 | `[[hombre_imagen_de_dios]]` | 1 |
| 1874 | `[[hombre_interior]]` | 1 |
| 1875 | `[[hombre_mujer]]` | 1 |
| 1876 | `[[homeschool]]` | 1 |
| 1877 | `[[homilia_para_ninos]]` | 1 |
| 1878 | `[[homilias]]` | 1 |
| 1879 | `[[homo_liturgicus]]` | 1 |
| 1880 | `[[homo_religiosus]]` | 1 |
| 1881 | `[[hora_de_jesus]]` | 1 |
| 1882 | `[[horas_canonicas]]` | 1 |
| 1883 | `[[houra]]` | 1 |
| 1884 | `[[huesped]]` | 1 |
| 1885 | `[[huida]]` | 1 |
| 1886 | `[[humanidad]]` | 1 |
| 1887 | `[[humanidad_del_sacerdote]]` | 1 |
| 1888 | `[[humanidades]]` | 1 |
| 1889 | `[[humanismo_encarnacional]]` | 1 |
| 1890 | `[[humanum_genus]]` | 1 |
| 1891 | `[[humanæ_vitæ]]` | 1 |
| 1892 | `[[humildad_de_dios]]` | 1 |
| 1893 | `[[i_morir_martir]]` | 1 |
| 1894 | `[[idea_creativa]]` | 1 |
| 1895 | `[[idealismo]]` | 1 |
| 1896 | `[[identidad_cristiana_de_america]]` | 1 |
| 1897 | `[[identidad_cristiana_de_europa]]` | 1 |
| 1898 | `[[identidad_cultural]]` | 1 |
| 1899 | `[[identidad_del_hombre]]` | 1 |
| 1900 | `[[identidad_humana]]` | 1 |
| 1901 | `[[identificacion_con_el_reino]]` | 1 |
| 1902 | `[[iglesia_de_alejandria]]` | 1 |
| 1903 | `[[iglesia_de_antioquia]]` | 1 |
| 1904 | `[[iglesia_del_sufrimiento]]` | 1 |
| 1905 | `[[iglesia_en_europa]]` | 1 |
| 1906 | `[[iglesia_latina]]` | 1 |
| 1907 | `[[iglesia_local]]` | 1 |
| 1908 | `[[iglesia_misterio_comunion_y_mision]]` | 1 |
| 1909 | `[[iglesia_misterio_de_comunion]]` | 1 |
| 1910 | `[[iglesia_que_crece_por_atraccion]]` | 1 |
| 1911 | `[[iglesia_samaritana]]` | 1 |
| 1912 | `[[iglesia_una]]` | 1 |
| 1913 | `[[iglesia_valiente]]` | 1 |
| 1914 | `[[iglesia_y_ciencia]]` | 1 |
| 1915 | `[[iglesias_sui_iuris]]` | 1 |
| 1916 | `[[ignacio_de_antioquia]]` | 1 |
| 1917 | `[[ignorancia_religiosa]]` | 1 |
| 1918 | `[[igsia]]` | 1 |
| 1919 | `[[igualdad_bautismal]]` | 1 |
| 1920 | `[[igualdad_divina]]` | 1 |
| 1921 | `[[igualdad_radical]]` | 1 |
| 1922 | `[[ii_morir_de_amor]]` | 1 |
| 1923 | `[[iii_morir_de_pasion_eclesial]]` | 1 |
| 1924 | `[[il_riconoscimento_ecclesiale]]` | 1 |
| 1925 | `[[ilusiones_diabolicas]]` | 1 |
| 1926 | `[[imagen_dei]]` | 1 |
| 1927 | `[[imagen_del_ultimo_adan]]` | 1 |
| 1928 | `[[imagen_sagrada]]` | 1 |
| 1929 | `[[imaginacion_catolica]]` | 1 |
| 1930 | `[[imaginacion_infantil]]` | 1 |
| 1931 | `[[imitacion_de_dios]]` | 1 |
| 1932 | `[[imitacion_siniestra_de_misericordia]]` | 1 |
| 1933 | `[[imiter]]` | 1 |
| 1934 | `[[immanuel_kant]]` | 1 |
| 1935 | `[[impedimento]]` | 1 |
| 1936 | `[[impetracion]]` | 1 |
| 1937 | `[[implementacion_plazo]]` | 1 |
| 1938 | `[[imprenta]]` | 1 |
| 1939 | `[[impulso_sexual]]` | 1 |
| 1940 | `[[incesto]]` | 1 |
| 1941 | `[[inclusion_corporalidad]]` | 1 |
| 1942 | `[[inclusividad]]` | 1 |
| 1943 | `[[inclusividad_liturgica]]` | 1 |
| 1944 | `[[incontro]]` | 1 |
| 1945 | `[[inculturacion_de_la_fe]]` | 1 |
| 1946 | `[[independencia_de_ee_uu]]` | 1 |
| 1947 | `[[indice_alfabetico_ams]]` | 1 |
| 1948 | `[[indiferencia_ignaciana]]` | 1 |
| 1949 | `[[indulgencia_plenaria]]` | 1 |
| 1950 | `[[infalibilidad_del_romano_pontifice]]` | 1 |
| 1951 | `[[infancia_vs_adultez]]` | 1 |
| 1952 | `[[infertilidad]]` | 1 |
| 1953 | `[[infestacion]]` | 1 |
| 1954 | `[[infiel]]` | 1 |
| 1955 | `[[informacion_a_colaboradores]]` | 1 |
| 1956 | `[[informacion_a_padres_tutores]]` | 1 |
| 1957 | `[[ingenuidad]]` | 1 |
| 1958 | `[[iniciativa_de_jesus]]` | 1 |
| 1959 | `[[iniciativa_privada]]` | 1 |
| 1960 | `[[inicio_de_la_fe]]` | 1 |
| 1961 | `[[injertada_en_el_hombre]]` | 1 |
| 1962 | `[[injuria]]` | 1 |
| 1963 | `[[inmanencia]]` | 1 |
| 1964 | `[[inmanencia_y_trascendencia_de_dios]]` | 1 |
| 1965 | `[[inmanentismo]]` | 1 |
| 1966 | `[[inmanentizar_el_escaton]]` | 1 |
| 1967 | `[[inmutabilidad]]` | 1 |
| 1968 | `[[innamoramiento]]` | 1 |
| 1969 | `[[innomberables_aspectos]]` | 1 |
| 1970 | `[[inquietud]]` | 1 |
| 1971 | `[[inquietud_del_corazon_humano]]` | 1 |
| 1972 | `[[instabilidad_monastica]]` | 1 |
| 1973 | `[[instinto]]` | 1 |
| 1974 | `[[instinto_de_imitacion]]` | 1 |
| 1975 | `[[institucionalizacion]]` | 1 |
| 1976 | `[[instituto_martin_de_azpilcueta]]` | 1 |
| 1977 | `[[instructor_de_novicios]]` | 1 |
| 1978 | `[[instrumento_de_dios]]` | 1 |
| 1979 | `[[integracion_fe_vida]]` | 1 |
| 1980 | `[[integridad_corporal]]` | 1 |
| 1981 | `[[integridad_perfecta]]` | 1 |
| 1982 | `[[intelecto]]` | 1 |
| 1983 | `[[intencion_vs_habitos]]` | 1 |
| 1984 | `[[intencionalidad_de_la_existencia]]` | 1 |
| 1985 | `[[intensidad_subjetiva]]` | 1 |
| 1986 | `[[inter_insigniores]]` | 1 |
| 1987 | `[[interaccion_cara_a_cara]]` | 1 |
| 1988 | `[[interaccion_social]]` | 1 |
| 1989 | `[[intercesion_de_la_virgen_maria]]` | 1 |
| 1990 | `[[interpretacion_de_lenguas]]` | 1 |
| 1991 | `[[interpretacion_psicologica]]` | 1 |
| 1992 | `[[interpretacion_teologica]]` | 1 |
| 1993 | `[[interseccion]]` | 1 |
| 1994 | `[[intimidad]]` | 1 |
| 1995 | `[[intimidad_del_cuerpo]]` | 1 |
| 1996 | `[[introduccion__muerte_amor_santidad]]` | 1 |
| 1997 | `[[introduccion_la_santidad_del_cristiano]]` | 1 |
| 1998 | `[[introito]]` | 1 |
| 1999 | `[[intueri_sequitur_esse]]` | 1 |
| 2000 | `[[intuicion]]` | 1 |
| 2001 | `[[intuicion_original]]` | 1 |
| 2002 | `[[invasiones_barbaras]]` | 1 |
| 2003 | `[[investigacion_pontificia]]` | 1 |
| 2004 | `[[invidia_clericalis]]` | 1 |
| 2005 | `[[inviolabilidad]]` | 1 |
| 2006 | `[[ireneo_de_leon]]` | 1 |
| 2007 | `[[irlanda]]` | 1 |
| 2008 | `[[isaac]]` | 1 |
| 2009 | `[[isabel_clara_eugenia]]` | 1 |
| 2010 | `[[isaias_55_12]]` | 1 |
| 2011 | `[[ite_missa_est]]` | 1 |
| 2012 | `[[itinerario_formativo]]` | 1 |
| 2013 | `[[ius_natumm]]` | 1 |
| 2014 | `[[iv_morir_de_caridad_maternal]]` | 1 |
| 2015 | `[[jaculatorias]]` | 1 |
| 2016 | `[[jaime_i_de_aragon]]` | 1 |
| 2017 | `[[james_matthew_barrie]]` | 1 |
| 2018 | `[[jan_steen]]` | 1 |
| 2019 | `[[jardin_del_eden]]` | 1 |
| 2020 | `[[jasna_gora]]` | 1 |
| 2021 | `[[jerarquia_catolica]]` | 1 |
| 2022 | `[[jerarquia_de_bienes]]` | 1 |
| 2023 | `[[jesus_maestro]]` | 1 |
| 2024 | `[[jesus_nino_en_templo]]` | 1 |
| 2025 | `[[jesus_sacramentado]]` | 1 |
| 2026 | `[[jmj]]` | 1 |
| 2027 | `[[joaquin]]` | 1 |
| 2028 | `[[john_conner]]` | 1 |
| 2029 | `[[john_locke]]` | 1 |
| 2030 | `[[joram]]` | 1 |
| 2031 | `[[jordan]]` | 1 |
| 2032 | `[[jorge_lopez]]` | 1 |
| 2033 | `[[jose_hijo_de_jacob]]` | 1 |
| 2034 | `[[jose_moscati]]` | 1 |
| 2035 | `[[jose_rafael_kalinowski]]` | 1 |
| 2036 | `[[josefinismo]]` | 1 |
| 2037 | `[[joseph_ratzinger]]` | 1 |
| 2038 | `[[juan_de_dios]]` | 1 |
| 2039 | `[[juana_beretta_molla]]` | 1 |
| 2040 | `[[juana_de_arco]]` | 1 |
| 2041 | `[[judaismo_rabinico]]` | 1 |
| 2042 | `[[judas]]` | 1 |
| 2043 | `[[jueces_del_tribunal_cdf]]` | 1 |
| 2044 | `[[juego_con_ninos]]` | 1 |
| 2045 | `[[juego_y_aventura]]` | 1 |
| 2046 | `[[juguetes_humildes]]` | 1 |
| 2047 | `[[juicio_arbitral]]` | 1 |
| 2048 | `[[juicio_divino]]` | 1 |
| 2049 | `[[juicio_eclesiastico]]` | 1 |
| 2050 | `[[juicio_evangelico]]` | 1 |
| 2051 | `[[juliana_de_norwich]]` | 1 |
| 2052 | `[[junta_de_revision]]` | 1 |
| 2053 | `[[justo_equilibrio]]` | 1 |
| 2054 | `[[justo_medio]]` | 1 |
| 2055 | `[[juuan_pablo_ii]]` | 1 |
| 2056 | `[[juventud_misionera]]` | 1 |
| 2057 | `[[jvc]]` | 1 |
| 2058 | `[[kinesis]]` | 1 |
| 2059 | `[[kody_w_cooper]]` | 1 |
| 2060 | `[[kyrie]]` | 1 |
| 2061 | `[[kyrie_eleison]]` | 1 |
| 2062 | `[[la_alegria_cristiana]]` | 1 |
| 2063 | `[[la_literatura]]` | 1 |
| 2064 | `[[la_renovacion_en_sus_fuentes]]` | 1 |
| 2065 | `[[labor_manual]]` | 1 |
| 2066 | `[[laboriosidad]]` | 1 |
| 2067 | `[[laicato]]` | 1 |
| 2068 | `[[lamentaciones]]` | 1 |
| 2069 | `[[lampara_del_santisimo]]` | 1 |
| 2070 | `[[lapidacion]]` | 1 |
| 2071 | `[[latae_sententiae]]` | 1 |
| 2072 | `[[lavabo]]` | 1 |
| 2073 | `[[lectura]]` | 1 |
| 2074 | `[[lectura_compartida]]` | 1 |
| 2075 | `[[lecturas]]` | 1 |
| 2076 | `[[lecturas_biblicas]]` | 1 |
| 2077 | `[[legitimidad_politica]]` | 1 |
| 2078 | `[[lengua_vernacula_en_la_liturgia]]` | 1 |
| 2079 | `[[leon_bloy]]` | 1 |
| 2080 | `[[leon_iii]]` | 1 |
| 2081 | `[[leon_xii]]` | 1 |
| 2082 | `[[leonardo_da_vinci]]` | 1 |
| 2083 | `[[letanias_lauretanas]]` | 1 |
| 2084 | `[[levadura_de_la_gratuidad]]` | 1 |
| 2085 | `[[levantamiento_de_prescripcion]]` | 1 |
| 2086 | `[[levirato]]` | 1 |
| 2087 | `[[ley_canonica]]` | 1 |
| 2088 | `[[ley_civil]]` | 1 |
| 2089 | `[[ley_de_santidad]]` | 1 |
| 2090 | `[[ley_del_talion]]` | 1 |
| 2091 | `[[ley_diferente]]` | 1 |
| 2092 | `[[ley_eva_eterna]]` | 1 |
| 2093 | `[[ley_veterotestamentaria]]` | 1 |
| 2094 | `[[ley_y_profetas]]` | 1 |
| 2095 | `[[leyenda_negra]]` | 1 |
| 2096 | `[[liberacion_divina]]` | 1 |
| 2097 | `[[liberio]]` | 1 |
| 2098 | `[[libertad-cristiana]]` | 1 |
| 2099 | `[[libertad_de_culto]]` | 1 |
| 2100 | `[[libertad_de_ensenanza]]` | 1 |
| 2101 | `[[libertad_para_el_amor]]` | 1 |
| 2102 | `[[libertad_y_liberacion]]` | 1 |
| 2103 | `[[libertad_y_verdad]]` | 1 |
| 2104 | `[[libertador]]` | 1 |
| 2105 | `[[libertas_ecclesiae]]` | 1 |
| 2106 | `[[libertinaje]]` | 1 |
| 2107 | `[[libre_albedrio_humano]]` | 1 |
| 2108 | `[[libre_arbitrio]]` | 1 |
| 2109 | `[[libre_interpretacion]]` | 1 |
| 2110 | `[[libre_mercado]]` | 1 |
| 2111 | `[[libro_de_tobia]]` | 1 |
| 2112 | `[[limite_de_las_interpretaciones_maqueas]]` | 1 |
| 2113 | `[[limites]]` | 1 |
| 2114 | `[[limites_eticos]]` | 1 |
| 2115 | `[[limites_y_alcance_del_estudio]]` | 1 |
| 2116 | `[[limpieza_de_corazon]]` | 1 |
| 2117 | `[[lineas_guia_atencion_pastoral_victimas]]` | 1 |
| 2118 | `[[literatura_infantil]]` | 1 |
| 2119 | `[[literatura_infantil_y_fe]]` | 1 |
| 2120 | `[[literatura_y_fe]]` | 1 |
| 2121 | `[[liturgia_encarnacional]]` | 1 |
| 2122 | `[[liturgia_navidad]]` | 1 |
| 2123 | `[[llamada_a_la_gloria]]` | 1 |
| 2124 | `[[llamada_divina]]` | 1 |
| 2125 | `[[llamada_sacramental]]` | 1 |
| 2126 | `[[llaves]]` | 1 |
| 2127 | `[[llaves_de_pedro]]` | 1 |
| 2128 | `[[locas]]` | 1 |
| 2129 | `[[logica]]` | 1 |
| 2130 | `[[logismoi]]` | 1 |
| 2131 | `[[luces_sobrenaturales]]` | 1 |
| 2132 | `[[luces_y_sombras_de_la_familia_en_la_actualidad]]` | 1 |
| 2133 | `[[lucha_contra_la_dispersion]]` | 1 |
| 2134 | `[[lucha_entre_carne_y_espiritu]]` | 1 |
| 2135 | `[[luciferianos]]` | 1 |
| 2136 | `[[luteranismo]]` | 1 |
| 2137 | `[[luterismo]]` | 1 |
| 2138 | `[[luz_interior]]` | 1 |
| 2139 | `[[macabeos]]` | 1 |
| 2140 | `[[macedonianos]]` | 1 |
| 2141 | `[[madre_de_la_misericordia]]` | 1 |
| 2142 | `[[madre_del_buen_consejo]]` | 1 |
| 2143 | `[[maestro_de_ceremonias]]` | 1 |
| 2144 | `[[magi]]` | 1 |
| 2145 | `[[magia_vs_dios]]` | 1 |
| 2146 | `[[magos]]` | 1 |
| 2147 | `[[mandato_eucaristico]]` | 1 |
| 2148 | `[[manera_de_vivir_el_cuerpo]]` | 1 |
| 2149 | `[[manifestacion_de_pensamientos]]` | 1 |
| 2150 | `[[manifestaciones_de_dios]]` | 1 |
| 2151 | `[[manipulacion_del_cuerpo]]` | 1 |
| 2152 | `[[manipulacion_genetica]]` | 1 |
| 2153 | `[[mano]]` | 1 |
| 2154 | `[[mantenimiento]]` | 1 |
| 2155 | `[[mantiqueismo]]` | 1 |
| 2156 | `[[mantras]]` | 1 |
| 2157 | `[[mar_de_la_antiguedad]]` | 1 |
| 2158 | `[[marcas_de_la_iglesia]]` | 1 |
| 2159 | `[[marco_aurelio]]` | 1 |
| 2160 | `[[maria_(madre_de_jesus)]]` | 1 |
| 2161 | `[[maria_de_betania]]` | 1 |
| 2162 | `[[maria_formadora]]` | 1 |
| 2163 | `[[maria_madre_de_dios]]` | 1 |
| 2164 | `[[maria_madre_y_educadora_del_sacerdocio]]` | 1 |
| 2165 | `[[maria_nueva_eva]]` | 1 |
| 2166 | `[[maria_teresa_de_austria]]` | 1 |
| 2167 | `[[maria_y_la_eucaristia]]` | 1 |
| 2168 | `[[marta_y_maria]]` | 1 |
| 2169 | `[[martin_noth]]` | 1 |
| 2170 | `[[martires_de_la_maternidad]]` | 1 |
| 2171 | `[[martires_del_siglo_xx]]` | 1 |
| 2172 | `[[martyria]]` | 1 |
| 2173 | `[[masculinidad]]` | 1 |
| 2174 | `[[mater_ecclesiae]]` | 1 |
| 2175 | `[[mater_et_magistra]]` | 1 |
| 2176 | `[[materia_y_forma]]` | 1 |
| 2177 | `[[maternidad_divina_de_maria]]` | 1 |
| 2178 | `[[maternidad_espiritual_de_maria]]` | 1 |
| 2179 | `[[matrimonio_como_alianza]]` | 1 |
| 2180 | `[[matrimonio_de_hecho]]` | 1 |
| 2181 | `[[matrimonio_de_maria_y_jose]]` | 1 |
| 2182 | `[[matrimonio_de_prueba]]` | 1 |
| 2183 | `[[matrimonio_feliz]]` | 1 |
| 2184 | `[[matrimonio_indisoluble]]` | 1 |
| 2185 | `[[matrimonio_mistico]]` | 1 |
| 2186 | `[[matrimonio_rato_y_no_consumado]]` | 1 |
| 2187 | `[[media_vita_in_morte_sumus]]` | 1 |
| 2188 | `[[mediacion_materna]]` | 1 |
| 2189 | `[[mediador_unico]]` | 1 |
| 2190 | `[[medicacion_ssri]]` | 1 |
| 2191 | `[[medicina_y_fe]]` | 1 |
| 2192 | `[[medidas_cautelares]]` | 1 |
| 2193 | `[[medidas_sanciones]]` | 1 |
| 2194 | `[[medio]]` | 1 |
| 2195 | `[[mediocridad_espiritual]]` | 1 |
| 2196 | `[[meditacion_cristiana]]` | 1 |
| 2197 | `[[memoria_deuteronomica]]` | 1 |
| 2198 | `[[mendicidad]]` | 1 |
| 2199 | `[[menoridad]]` | 1 |
| 2200 | `[[mensaje_mesianico]]` | 1 |
| 2201 | `[[menstruacion]]` | 1 |
| 2202 | `[[mente_humana]]` | 1 |
| 2203 | `[[mentoria_apostolica]]` | 1 |
| 2204 | `[[mesa_del_senor]]` | 1 |
| 2205 | `[[mesa_eucaristica]]` | 1 |
| 2206 | `[[mesa_familiar]]` | 1 |
| 2207 | `[[mesias_hijo_de_david]]` | 1 |
| 2208 | `[[messias]]` | 1 |
| 2209 | `[[mestizaje]]` | 1 |
| 2210 | `[[metafora]]` | 1 |
| 2211 | `[[metafora_de_la_carne]]` | 1 |
| 2212 | `[[metodo_historico_critico]]` | 1 |
| 2213 | `[[metodo_q_a]]` | 1 |
| 2214 | `[[metodo_socratico]]` | 1 |
| 2215 | `[[metodo_teologico]]` | 1 |
| 2216 | `[[metodo_ver_juzgar_actuar]]` | 1 |
| 2217 | `[[metodologia_escolastica]]` | 1 |
| 2218 | `[[mezcla_de_vida]]` | 1 |
| 2219 | `[[mi_vecino_totoro]]` | 1 |
| 2220 | `[[mical]]` | 1 |
| 2221 | `[[micias_5_1]]` | 1 |
| 2222 | `[[miedo_a_dios]]` | 1 |
| 2223 | `[[miel]]` | 1 |
| 2224 | `[[migracion]]` | 1 |
| 2225 | `[[migracion_e_integracion]]` | 1 |
| 2226 | `[[miguel_arcangel]]` | 1 |
| 2227 | `[[milagro_de_bolsena]]` | 1 |
| 2228 | `[[milagro_de_jesus]]` | 1 |
| 2229 | `[[milagro_de_rudder]]` | 1 |
| 2230 | `[[milicia_de_la_inmaculada]]` | 1 |
| 2231 | `[[ministerio_apostolico]]` | 1 |
| 2232 | `[[ministerio_de_jesus]]` | 1 |
| 2233 | `[[ministerio_de_sanacion]]` | 1 |
| 2234 | `[[ministerio_sacerdotal]]` | 1 |
| 2235 | `[[ministerios]]` | 1 |
| 2236 | `[[ministro_general]]` | 1 |
| 2237 | `[[minoridad_evangelica]]` | 1 |
| 2238 | `[[miopia_espiritual_adulta]]` | 1 |
| 2239 | `[[mirada_eucaristica]]` | 1 |
| 2240 | `[[mirar_para_desear]]` | 1 |
| 2241 | `[[misa_tridentina]]` | 1 |
| 2242 | `[[misericordia_corporal_y_espiritual]]` | 1 |
| 2243 | `[[misericordia_divina_vs_ira]]` | 1 |
| 2244 | `[[misericordia_y_encarnacion]]` | 1 |
| 2245 | `[[misiologia]]` | 1 |
| 2246 | `[[mision_apostolica]]` | 1 |
| 2247 | `[[mision_comun]]` | 1 |
| 2248 | `[[mision_de_israel]]` | 1 |
| 2249 | `[[mision_de_la_familia_cristiana]]` | 1 |
| 2250 | `[[misioneras_de_la_caridad]]` | 1 |
| 2251 | `[[misionero_discipulo]]` | 1 |
| 2252 | `[[misionologia]]` | 1 |
| 2253 | `[[mission_de_la_iglesia]]` | 1 |
| 2254 | `[[misterio_de_la_salvacion]]` | 1 |
| 2255 | `[[misterio_del_sufrimiento]]` | 1 |
| 2256 | `[[misterio_personal]]` | 1 |
| 2257 | `[[misterio_sagrado]]` | 1 |
| 2258 | `[[mistica_apostolica]]` | 1 |
| 2259 | `[[mistica_carmelitana]]` | 1 |
| 2260 | `[[mistica_franciscana]]` | 1 |
| 2261 | `[[misticismocristiano]]` | 1 |
| 2262 | `[[mixity]]` | 1 |
| 2263 | `[[moda]]` | 1 |
| 2264 | `[[modalidades_publicacion]]` | 1 |
| 2265 | `[[modelo_de_jesus_con_ninos]]` | 1 |
| 2266 | `[[modelo_del_arte]]` | 1 |
| 2267 | `[[modelo_del_hombre_vivo]]` | 1 |
| 2268 | `[[modernismo_catalan]]` | 1 |
| 2269 | `[[monacato_benedictino]]` | 1 |
| 2270 | `[[monacato_occidental]]` | 1 |
| 2271 | `[[monaguillo]]` | 1 |
| 2272 | `[[monarquia_israelita]]` | 1 |
| 2273 | `[[monismo]]` | 1 |
| 2274 | `[[monogamamia]]` | 1 |
| 2275 | `[[monoteismo]]` | 1 |
| 2276 | `[[morficacion]]` | 1 |
| 2277 | `[[mosaico_biblico]]` | 1 |
| 2278 | `[[motivacion]]` | 1 |
| 2279 | `[[movimiento_ecumenico]]` | 1 |
| 2280 | `[[muerte_como_encuentro]]` | 1 |
| 2281 | `[[muerte_de_dios]]` | 1 |
| 2282 | `[[muerte_eterna]]` | 1 |
| 2283 | `[[muerte_presunta_del_conyuge]]` | 1 |
| 2284 | `[[muerte_y_resurreccion]]` | 1 |
| 2285 | `[[mujeres_constructoras_de_paz]]` | 1 |
| 2286 | `[[mujeres_del_consuelo]]` | 1 |
| 2287 | `[[multitarea]]` | 1 |
| 2288 | `[[mundanidad]]` | 1 |
| 2289 | `[[mundo_futuro]]` | 1 |
| 2290 | `[[mundo_sobrenatural]]` | 1 |
| 2291 | `[[munus_pastoral]]` | 1 |
| 2292 | `[[munus_sanctificandi]]` | 1 |
| 2293 | `[[mutabilidad_del_alma]]` | 1 |
| 2294 | `[[mysterium_vocationis]]` | 1 |
| 2295 | `[[n_c_wyeth]]` | 1 |
| 2296 | `[[nacer_de_nuevo]]` | 1 |
| 2297 | `[[natural]]` | 1 |
| 2298 | `[[naturaleza_del_corazon]]` | 1 |
| 2299 | `[[naturaleza_ritual_del_hombre]]` | 1 |
| 2300 | `[[naturaleza_somatica]]` | 1 |
| 2301 | `[[naturaleza_y_fin_de_la_congregacion]]` | 1 |
| 2302 | `[[necio]]` | 1 |
| 2303 | `[[necromancia]]` | 1 |
| 2304 | `[[negligencia_espiritual]]` | 1 |
| 2305 | `[[neopelagianismo]]` | 1 |
| 2306 | `[[nicea]]` | 1 |
| 2307 | `[[nicolaismo]]` | 1 |
| 2308 | `[[ninas_y_jovenes]]` | 1 |
| 2309 | `[[no_contraposicion]]` | 1 |
| 2310 | `[[no_matar]]` | 1 |
| 2311 | `[[nobleza]]` | 1 |
| 2312 | `[[nobleza_y_belleza]]` | 1 |
| 2313 | `[[noe]]` | 1 |
| 2314 | `[[non_letales]]` | 1 |
| 2315 | `[[notario_canonico]]` | 1 |
| 2316 | `[[novaciano]]` | 1 |
| 2317 | `[[nt_wright]]` | 1 |
| 2318 | `[[nuestra_senora_de_guadalupe]]` | 1 |
| 2319 | `[[nuestra_senora_del_perpetuo_socorro]]` | 1 |
| 2320 | `[[nuestro_padre]]` | 1 |
| 2321 | `[[nueva_criatura]]` | 1 |
| 2322 | `[[nueva_generacion]]` | 1 |
| 2323 | `[[nueva_ideologia_del_cuerpo]]` | 1 |
| 2324 | `[[nuevas_comunidades]]` | 1 |
| 2325 | `[[nuevas_formas_de_vida_consagrada]]` | 1 |
| 2326 | `[[nuevo_israel]]` | 1 |
| 2327 | `[[nulidad_de_la_sagrada_ordenacion]]` | 1 |
| 2328 | `[[nulidad_del_matrimonio]]` | 1 |
| 2329 | `[[nunca_hablar_por_encima]]` | 1 |
| 2330 | `[[obcecacion]]` | 1 |
| 2331 | `[[obedecer]]` | 1 |
| 2332 | `[[obediencia_a_la_iglesia]]` | 1 |
| 2333 | `[[obediencia_a_la_voluntad_de_dios]]` | 1 |
| 2334 | `[[obispo-arquebio]]` | 1 |
| 2335 | `[[obispos-heladio-leonceo]]` | 1 |
| 2336 | `[[objeto_anonimo]]` | 1 |
| 2337 | `[[obligacion]]` | 1 |
| 2338 | `[[obligacion_de_sostener_la_iglesia]]` | 1 |
| 2339 | `[[obligatoriedad_diferida]]` | 1 |
| 2340 | `[[obra_de_dios]]` | 1 |
| 2341 | `[[obras_educadoras]]` | 1 |
| 2342 | `[[obscaena]]` | 1 |
| 2343 | `[[observar_estetico]]` | 1 |
| 2344 | `[[obsesion_demoniaca]]` | 1 |
| 2345 | `[[ocasionalismo]]` | 1 |
| 2346 | `[[odia]]` | 1 |
| 2347 | `[[ofertorio]]` | 1 |
| 2348 | `[[ofrecimiento_de_obras]]` | 1 |
| 2349 | `[[olwak_espiritu]]` | 1 |
| 2350 | `[[omocentro]]` | 1 |
| 2351 | `[[ontologia_maniquea]]` | 1 |
| 2352 | `[[operadores_pastorales]]` | 1 |
| 2353 | `[[opere_operato]]` | 1 |
| 2354 | `[[opresion]]` | 1 |
| 2355 | `[[oracion_celib]]` | 1 |
| 2356 | `[[oracion_con_el_cuerpo]]` | 1 |
| 2357 | `[[oracion_de_alabanza]]` | 1 |
| 2358 | `[[oracion_de_intercesion]]` | 1 |
| 2359 | `[[oracion_de_lectura]]` | 1 |
| 2360 | `[[oracion_de_liberacion]]` | 1 |
| 2361 | `[[oracion_del_corazon]]` | 1 |
| 2362 | `[[oracion_descuidada]]` | 1 |
| 2363 | `[[oracion_en_familia]]` | 1 |
| 2364 | `[[oracion_eucaristica]]` | 1 |
| 2365 | `[[oracion_familiar]]` | 1 |
| 2366 | `[[oracion_habitual]]` | 1 |
| 2367 | `[[oracion_ignea]]` | 1 |
| 2368 | `[[oracion_publica]]` | 1 |
| 2369 | `[[oraciones_de_sanacion]]` | 1 |
| 2370 | `[[oratorio_festivo]]` | 1 |
| 2371 | `[[orden_de_predicadores]]` | 1 |
| 2372 | `[[orden_del_santisimo_salvador]]` | 1 |
| 2373 | `[[orden_dominica]]` | 1 |
| 2374 | `[[orden_social]]` | 1 |
| 2375 | `[[orden_y_rutina]]` | 1 |
| 2376 | `[[ordenacion_femenina]]` | 1 |
| 2377 | `[[ordenes_terceras]]` | 1 |
| 2378 | `[[organizacion_de_las_naciones_unidas]]` | 1 |
| 2379 | `[[organizacion_eclesiastica]]` | 1 |
| 2380 | `[[orgullo_de_la_vida]]` | 1 |
| 2381 | `[[origen_y_objetivo_del_estudio]]` | 1 |
| 2382 | `[[oro_incienso_y_mirra]]` | 1 |
| 2383 | `[[osas]]` | 1 |
| 2384 | `[[osculum_pedum]]` | 1 |
| 2385 | `[[otro_siglo]]` | 1 |
| 2386 | `[[p_mora]]` | 1 |
| 2387 | `[[pablo]]` | 1 |
| 2388 | `[[pablo_abad]]` | 1 |
| 2389 | `[[pablo_picasso]]` | 1 |
| 2390 | `[[pacem_in_terriss]]` | 1 |
| 2391 | `[[paciencia_cristiana]]` | 1 |
| 2392 | `[[padre_marcial_maciel]]` | 1 |
| 2393 | `[[padres_apostolicos]]` | 1 |
| 2394 | `[[padres_capadocios]]` | 1 |
| 2395 | `[[paganismo]]` | 1 |
| 2396 | `[[palabra_de_ciencia]]` | 1 |
| 2397 | `[[palabra_de_sabiduria]]` | 1 |
| 2398 | `[[palabras_de_vida_eterna]]` | 1 |
| 2399 | `[[panpneumatismo]]` | 1 |
| 2400 | `[[panteno]]` | 1 |
| 2401 | `[[parabola_del_fariseo_y_el_publicano]]` | 1 |
| 2402 | `[[parabolas_de_la_misericordia]]` | 1 |
| 2403 | `[[paradoja]]` | 1 |
| 2404 | `[[paralitico_de_cafarnaum]]` | 1 |
| 2405 | `[[parcialidad]]` | 1 |
| 2406 | `[[partes_de_la_misa]]` | 1 |
| 2407 | `[[participacion_en_la_naturaleza_divina]]` | 1 |
| 2408 | `[[participacion_femenina]]` | 1 |
| 2409 | `[[participacion_politica]]` | 1 |
| 2410 | `[[partito_popolare]]` | 1 |
| 2411 | `[[pasion_libidinosa]]` | 1 |
| 2412 | `[[pasion_por_el_mundo]]` | 1 |
| 2413 | `[[pasion_y_muerte]]` | 1 |
| 2414 | `[[pasiones_libidinosas]]` | 1 |
| 2415 | `[[pasquier_quesnel]]` | 1 |
| 2416 | `[[pastoral_biblica]]` | 1 |
| 2417 | `[[pastoral_de_la_alegria]]` | 1 |
| 2418 | `[[pastoral_ordinaria]]` | 1 |
| 2419 | `[[pastores]]` | 1 |
| 2420 | `[[pastores_segun_el_corazon_de_dios]]` | 1 |
| 2421 | `[[patena]]` | 1 |
| 2422 | `[[paternidad_divina]]` | 1 |
| 2423 | `[[paternidad_legal]]` | 1 |
| 2424 | `[[paternidad_y_maternidad_espiritual]]` | 1 |
| 2425 | `[[paternidad_y_misericordia]]` | 1 |
| 2426 | `[[patriarcado_biblico]]` | 1 |
| 2427 | `[[patrimonio_eclesiastico]]` | 1 |
| 2428 | `[[patrocinio_gratuito]]` | 1 |
| 2429 | `[[patronos]]` | 1 |
| 2430 | `[[pax_romana]]` | 1 |
| 2431 | `[[pedagia_del_cuerpo]]` | 1 |
| 2432 | `[[pedagogia_paulina]]` | 1 |
| 2433 | `[[pedido_perdon_institucional]]` | 1 |
| 2434 | `[[pedido_perdon_victimas]]` | 1 |
| 2435 | `[[pedro_canisio]]` | 1 |
| 2436 | `[[pena_canonica]]` | 1 |
| 2437 | `[[pena_eterna]]` | 1 |
| 2438 | `[[pena_medicinal]]` | 1 |
| 2439 | `[[penas]]` | 1 |
| 2440 | `[[pendiente_encubrimiento_negligencia]]` | 1 |
| 2441 | `[[penitencia_y_reparacion]]` | 1 |
| 2442 | `[[pensamientos]]` | 1 |
| 2443 | `[[pentagono]]` | 1 |
| 2444 | `[[pequenez]]` | 1 |
| 2445 | `[[pequeno_rebano]]` | 1 |
| 2446 | `[[perdon_de_dios]]` | 1 |
| 2447 | `[[perdon_personal]]` | 1 |
| 2448 | `[[peregrinacion_eclesial]]` | 1 |
| 2449 | `[[perfeccion]]` | 1 |
| 2450 | `[[perfeccion-evangelica]]` | 1 |
| 2451 | `[[perfeccion_de_la_caridad]]` | 1 |
| 2452 | `[[perfeccion_en_el_mundo]]` | 1 |
| 2453 | `[[perfeccion_espiritual]]` | 1 |
| 2454 | `[[perfeccion_medida_por_la_caridad]]` | 1 |
| 2455 | `[[perfeccion_psicosomatica]]` | 1 |
| 2456 | `[[perfectæ_caritatis]]` | 1 |
| 2457 | `[[periferias]]` | 1 |
| 2458 | `[[periodismo_catolico]]` | 1 |
| 2459 | `[[periodismo_moderno]]` | 1 |
| 2460 | `[[persecuciones_de_dioclesiano]]` | 1 |
| 2461 | `[[persignarse]]` | 1 |
| 2462 | `[[personas_juridicas]]` | 1 |
| 2463 | `[[pesca_milagrosa]]` | 1 |
| 2464 | `[[pesebre]]` | 1 |
| 2465 | `[[pesimismo_esteril]]` | 1 |
| 2466 | `[[peter_herbeck]]` | 1 |
| 2467 | `[[peter_maurin]]` | 1 |
| 2468 | `[[peter_pan]]` | 1 |
| 2469 | `[[pietro_bandinelli]]` | 1 |
| 2470 | `[[pio_vii]]` | 1 |
| 2471 | `[[pio_x]]` | 1 |
| 2472 | `[[placet]]` | 1 |
| 2473 | `[[plan_de_dios]]` | 1 |
| 2474 | `[[plan_de_respuesta_rapida]]` | 1 |
| 2475 | `[[plan_de_salvacion]]` | 1 |
| 2476 | `[[plan_respuesta_rapida]]` | 1 |
| 2477 | `[[platon_vs_aristoteles]]` | 1 |
| 2478 | `[[platonismo]]` | 1 |
| 2479 | `[[pluralismo_teologico]]` | 1 |
| 2480 | `[[pobreza_mental]]` | 1 |
| 2481 | `[[pobreza_y_administracion]]` | 1 |
| 2482 | `[[poder_temporal]]` | 1 |
| 2483 | `[[poesia_catolica_victoriana]]` | 1 |
| 2484 | `[[ponente_o_relator]]` | 1 |
| 2485 | `[[pontifical]]` | 1 |
| 2486 | `[[por_el_reino_solo]]` | 1 |
| 2487 | `[[porfia]]` | 1 |
| 2488 | `[[portero]]` | 1 |
| 2489 | `[[posesion_demoniaca]]` | 1 |
| 2490 | `[[posesion_divina]]` | 1 |
| 2491 | `[[possibilita]]` | 1 |
| 2492 | `[[postracion]]` | 1 |
| 2493 | `[[potencia_obediencial]]` | 1 |
| 2494 | `[[potencialidad_de_la_resurreccion]]` | 1 |
| 2495 | `[[potestad_indirecta]]` | 1 |
| 2496 | `[[potestad_judicial]]` | 1 |
| 2497 | `[[potestad_pontificia]]` | 1 |
| 2498 | `[[preambula_fidei]]` | 1 |
| 2499 | `[[predestinacion_doble]]` | 1 |
| 2500 | `[[predicacion_biblica]]` | 1 |
| 2501 | `[[preexistencia]]` | 1 |
| 2502 | `[[prefacio]]` | 1 |
| 2503 | `[[prefecto_de_estudios]]` | 1 |
| 2504 | `[[prefiguracion]]` | 1 |
| 2505 | `[[pregunta]]` | 1 |
| 2506 | `[[premisa_de_la_fe]]` | 1 |
| 2507 | `[[prenda_de_la_gloria_futura]]` | 1 |
| 2508 | `[[prenda_de_la_resurreccion]]` | 1 |
| 2509 | `[[preocupaciones]]` | 1 |
| 2510 | `[[preparacion_al_mesias]]` | 1 |
| 2511 | `[[preparacion_de_la_visita]]` | 1 |
| 2512 | `[[presagio]]` | 1 |
| 2513 | `[[presentacion_a_cdf_tras_investigacion]]` | 1 |
| 2514 | `[[prestamo]]` | 1 |
| 2515 | `[[presunciones]]` | 1 |
| 2516 | `[[prevencion]]` | 1 |
| 2517 | `[[primacia]]` | 1 |
| 2518 | `[[primado_del_espiritu]]` | 1 |
| 2519 | `[[primado_pontificio]]` | 1 |
| 2520 | `[[primer_adan]]` | 1 |
| 2521 | `[[primer_amor]]` | 1 |
| 2522 | `[[primeras_comuniones]]` | 1 |
| 2523 | `[[primero_adan]]` | 1 |
| 2524 | `[[principio_de_totalidad]]` | 1 |
| 2525 | `[[prior]]` | 1 |
| 2526 | `[[prioridades_evangelicas]]` | 1 |
| 2527 | `[[privacion_de_dios]]` | 1 |
| 2528 | `[[pro-existencia]]` | 1 |
| 2529 | `[[pro_vida]]` | 1 |
| 2530 | `[[probabiliorismo]]` | 1 |
| 2531 | `[[procedimiento_canonico]]` | 1 |
| 2532 | `[[proceso_contencioso]]` | 1 |
| 2533 | `[[proceso_contencioso_oral]]` | 1 |
| 2534 | `[[proceso_contencioso_ordinario]]` | 1 |
| 2535 | `[[proceso_de_canonizacion]]` | 1 |
| 2536 | `[[proceso_de_conocimiento]]` | 1 |
| 2537 | `[[proceso_penal]]` | 1 |
| 2538 | `[[proceso_vocacional]]` | 1 |
| 2539 | `[[procreacion_asistida]]` | 1 |
| 2540 | `[[procreacion_responsable]]` | 1 |
| 2541 | `[[procurador_judicial]]` | 1 |
| 2542 | `[[profanacion]]` | 1 |
| 2543 | `[[profecia_de_caifas]]` | 1 |
| 2544 | `[[profesar]]` | 1 |
| 2545 | `[[profesion]]` | 1 |
| 2546 | `[[profesion_y_santidad]]` | 1 |
| 2547 | `[[profesores]]` | 1 |
| 2548 | `[[profetismo_del_cuerpo]]` | 1 |
| 2549 | `[[progresismo]]` | 1 |
| 2550 | `[[prohibicion]]` | 1 |
| 2551 | `[[prohibicion_pedir_secreto_al_menor]]` | 1 |
| 2552 | `[[prohibicion_publicar_imagenes_menores]]` | 1 |
| 2553 | `[[prohibicion_relacion_preferencial_menor]]` | 1 |
| 2554 | `[[promesa_davidica]]` | 1 |
| 2555 | `[[promesa_pobreza_castidad_obediencia]]` | 1 |
| 2556 | `[[promesas_bautismales]]` | 1 |
| 2557 | `[[promesas_divinas]]` | 1 |
| 2558 | `[[propiedad_publica]]` | 1 |
| 2559 | `[[proselitismo]]` | 1 |
| 2560 | `[[protagonismo_cristiano]]` | 1 |
| 2561 | `[[proteccion_menores]]` | 1 |
| 2562 | `[[protocanonicos]]` | 1 |
| 2563 | `[[providence_divina]]` | 1 |
| 2564 | `[[proyecto]]` | 1 |
| 2565 | `[[proyecto_rachel]]` | 1 |
| 2566 | `[[prudencia_en_comunicacion_digital]]` | 1 |
| 2567 | `[[prudencia_en_relacion_con_menores]]` | 1 |
| 2568 | `[[prueba_de_fe]]` | 1 |
| 2569 | `[[prueba_documental]]` | 1 |
| 2570 | `[[prueba_testifical]]` | 1 |
| 2571 | `[[psychikon]]` | 1 |
| 2572 | `[[purazas»]]` | 1 |
| 2573 | `[[pureza_de_maria]]` | 1 |
| 2574 | `[[pureza_nacional]]` | 1 |
| 2575 | `[[pureza_ritual]]` | 1 |
| 2576 | `[[purgacion_de_la_memoria]]` | 1 |
| 2577 | `[[purificacion_espiritual]]` | 1 |
| 2578 | `[[puriﬁcacion_del_corazon]]` | 1 |
| 2579 | `[[pusilla_anima]]` | 1 |
| 2580 | `[[quaerere_deum]]` | 1 |
| 2581 | `[[rabino_jonathan_blake]]` | 1 |
| 2582 | `[[radicalismo_evangelico]]` | 1 |
| 2583 | `[[rafael_arcangel]]` | 1 |
| 2584 | `[[rapina]]` | 1 |
| 2585 | `[[raquel]]` | 1 |
| 2586 | `[[ratzinger]]` | 1 |
| 2587 | `[[ray_bradbury]]` | 1 |
| 2588 | `[[rc-ecc-2022]]` | 1 |
| 2589 | `[[realeza_de_maria]]` | 1 |
| 2590 | `[[realeza_del_hombre]]` | 1 |
| 2591 | `[[realeza_mesianica]]` | 1 |
| 2592 | `[[realidad_injerada]]` | 1 |
| 2593 | `[[realidad_superior_a_la_idea]]` | 1 |
| 2594 | `[[realismo_cognoscitivo]]` | 1 |
| 2595 | `[[realismo_sobrenatural]]` | 1 |
| 2596 | `[[rebano_de_dios]]` | 1 |
| 2597 | `[[rebatismo]]` | 1 |
| 2598 | `[[rebeldia]]` | 1 |
| 2599 | `[[reboam]]` | 1 |
| 2600 | `[[recompensa]]` | 1 |
| 2601 | `[[reconciliacion_con_las_victimas]]` | 1 |
| 2602 | `[[reconocimiento_honestidad_verguenza]]` | 1 |
| 2603 | `[[rectificacion_de_la_libertad]]` | 1 |
| 2604 | `[[rectitud]]` | 1 |
| 2605 | `[[recuerdo_continuo_de_dios]]` | 1 |
| 2606 | `[[redencion_de_nuestro_cuerpo]]` | 1 |
| 2607 | `[[redencion_y_jardin]]` | 1 |
| 2608 | `[[redentor_hominis]]` | 1 |
| 2609 | `[[reduccion_intencional]]` | 1 |
| 2610 | `[[reducciones_del_paraguay]]` | 1 |
| 2611 | `[[reduccionismo_biologico]]` | 1 |
| 2612 | `[[reencuentro]]` | 1 |
| 2613 | `[[reforma]]` | 1 |
| 2614 | `[[reforma_de_lutero_y_reforma_catolica_trento_jesuitas]]` | 1 |
| 2615 | `[[refran]]` | 1 |
| 2616 | `[[refundacion]]` | 1 |
| 2617 | `[[regla_de_las_clarisas]]` | 1 |
| 2618 | `[[regla_franciscana]]` | 1 |
| 2619 | `[[reglamento_de_administracion]]` | 1 |
| 2620 | `[[regulacion_de_la_natalidad]]` | 1 |
| 2621 | `[[rehabilitacion_de_culpables]]` | 1 |
| 2622 | `[[reina_del_cielo]]` | 1 |
| 2623 | `[[reinado_de_dios]]` | 1 |
| 2624 | `[[relacionalidad]]` | 1 |
| 2625 | `[[relaciones_transpersonales]]` | 1 |
| 2626 | `[[relapsos]]` | 1 |
| 2627 | `[[relativa_incapacidad]]` | 1 |
| 2628 | `[[relatividad_escatologica]]` | 1 |
| 2629 | `[[relativismo_dogmatico]]` | 1 |
| 2630 | `[[relativismo_religioso]]` | 1 |
| 2631 | `[[religion_como_mito]]` | 1 |
| 2632 | `[[religion_judia]]` | 1 |
| 2633 | `[[religion_verdadera]]` | 1 |
| 2634 | `[[religiosos]]` | 1 |
| 2635 | `[[rema_mar_adentro]]` | 1 |
| 2636 | `[[remocion_de_parrocos]]` | 1 |
| 2637 | `[[remocion_del_oficio_eclesiastico]]` | 1 |
| 2638 | `[[renacimiento_descubrimiento_conquista_y_evangelizacion_de_america]]` | 1 |
| 2639 | `[[renovacion_cristiana]]` | 1 |
| 2640 | `[[renovacion_de_corazones]]` | 1 |
| 2641 | `[[renovacion_en_la_continuidad]]` | 1 |
| 2642 | `[[renovacion_espiritual]]` | 1 |
| 2643 | `[[renovacion_postconciliar]]` | 1 |
| 2644 | `[[renuncia_al_matrimonio]]` | 1 |
| 2645 | `[[reparacion_y_reconciliacion]]` | 1 |
| 2646 | `[[reprobacion]]` | 1 |
| 2647 | `[[reproduccion_artistica]]` | 1 |
| 2648 | `[[res_sacra_puer]]` | 1 |
| 2649 | `[[resarcimiento_de_danos]]` | 1 |
| 2650 | `[[reserva_afectiva]]` | 1 |
| 2651 | `[[reserva_de_casos]]` | 1 |
| 2652 | `[[resignacion_cristiana]]` | 1 |
| 2653 | `[[resolidaridad]]` | 1 |
| 2654 | `[[resonancia]]` | 1 |
| 2655 | `[[respecto]]` | 1 |
| 2656 | `[[respeto_a_la_autoridad]]` | 1 |
| 2657 | `[[respeto_al_nino]]` | 1 |
| 2658 | `[[responsabilidad_del_artista]]` | 1 |
| 2659 | `[[responsabilidad_por_el_bien_elegido]]` | 1 |
| 2660 | `[[respuesta_divina]]` | 1 |
| 2661 | `[[respuesta_humana]]` | 1 |
| 2662 | `[[ressentiment]]` | 1 |
| 2663 | `[[restauracion_de_israel]]` | 1 |
| 2664 | `[[restitutio_in_integrum]]` | 1 |
| 2665 | `[[retorno_a_dios]]` | 1 |
| 2666 | `[[retractacion_de_juicios]]` | 1 |
| 2667 | `[[revelacion_del_nombre_divino]]` | 1 |
| 2668 | `[[reverencia_eucaristica]]` | 1 |
| 2669 | `[[revision_y_actualizacion]]` | 1 |
| 2670 | `[[revolucion_cristiana]]` | 1 |
| 2671 | `[[revuelta_contra_la_reforma]]` | 1 |
| 2672 | `[[rey_david]]` | 1 |
| 2673 | `[[ries]]` | 1 |
| 2674 | `[[rio_jordan]]` | 1 |
| 2675 | `[[riquezas_indiferentes]]` | 1 |
| 2676 | `[[rito_de_entrada]]` | 1 |
| 2677 | `[[rito_de_la_paz]]` | 1 |
| 2678 | `[[rito_de_renovacion_bautismal]]` | 1 |
| 2679 | `[[rma_8_28]]` | 1 |
| 2680 | `[[robin_beck]]` | 1 |
| 2681 | `[[romanos]]` | 1 |
| 2682 | `[[rosario_perpetuo]]` | 1 |
| 2683 | `[[rosminianismo]]` | 1 |
| 2684 | `[[ruah]]` | 1 |
| 2685 | `[[saber]]` | 1 |
| 2686 | `[[sabiduria_verdadera]]` | 1 |
| 2687 | `[[sacerdocio_de_la_antigua_alianza]]` | 1 |
| 2688 | `[[sacerdocio_levitico]]` | 1 |
| 2689 | `[[sacerdotes_abusadores_lc]]` | 1 |
| 2690 | `[[sacerdotes_diocesanos]]` | 1 |
| 2691 | `[[sacerdotes_para_funciones_judiciales]]` | 1 |
| 2692 | `[[sacralidad_de_la_vida]]` | 1 |
| 2693 | `[[sacramentalidad_del_matrimonio]]` | 1 |
| 2694 | `[[sacramento_matrimonio]]` | 1 |
| 2695 | `[[sacristan]]` | 1 |
| 2696 | `[[sagrada_escritura_y_tradicion]]` | 1 |
| 2697 | `[[sagrada_eucaristia]]` | 1 |
| 2698 | `[[sagrada_hostia]]` | 1 |
| 2699 | `[[sagradas_imagenes]]` | 1 |
| 2700 | `[[salesianos]]` | 1 |
| 2701 | `[[salida_del_circulo_del_bien]]` | 1 |
| 2702 | `[[salida_misionera]]` | 1 |
| 2703 | `[[salmista]]` | 1 |
| 2704 | `[[salmo]]` | 1 |
| 2705 | `[[salmo_118]]` | 1 |
| 2706 | `[[salmo_8]]` | 1 |
| 2707 | `[[salmo_91]]` | 1 |
| 2708 | `[[salud_mental_juvenil]]` | 1 |
| 2709 | `[[saludable]]` | 1 |
| 2710 | `[[salus_animarum]]` | 1 |
| 2711 | `[[salvacion_de_su_cuerpo]]` | 1 |
| 2712 | `[[salvacion_universal]]` | 1 |
| 2713 | `[[salvador]]` | 1 |
| 2714 | `[[salve]]` | 1 |
| 2715 | `[[sana_afectividad]]` | 1 |
| 2716 | `[[sanacion_de_las_victimas]]` | 1 |
| 2717 | `[[sanacion_en_la_raiz]]` | 1 |
| 2718 | `[[sanacion_y_transformacion]]` | 1 |
| 2719 | `[[sancion_por_violacion_de_secreto]]` | 1 |
| 2720 | `[[sanctus]]` | 1 |
| 2721 | `[[sanjudastadeo]]` | 1 |
| 2722 | `[[sanmateo]]` | 1 |
| 2723 | `[[sanson]]` | 1 |
| 2724 | `[[santiago_5]]` | 1 |
| 2725 | `[[santidad_como_don]]` | 1 |
| 2726 | `[[santidad_como_tarea]]` | 1 |
| 2727 | `[[santidad_en_el_mundo]]` | 1 |
| 2728 | `[[santidad_en_lo_cotidiano]]` | 1 |
| 2729 | `[[santidad_infantil]]` | 1 |
| 2730 | `[[santificacion_del_alma]]` | 1 |
| 2731 | `[[santificacion_del_nombre]]` | 1 |
| 2732 | `[[santificacion_del_trabajo]]` | 1 |
| 2733 | `[[santificacion_en_el_matrimonio]]` | 1 |
| 2734 | `[[sarmiento]]` | 1 |
| 2735 | `[[schiller]]` | 1 |
| 2736 | `[[seccion_rc]]` | 1 |
| 2737 | `[[secretario]]` | 1 |
| 2738 | `[[secreto_de_confesion]]` | 1 |
| 2739 | `[[secta]]` | 1 |
| 2740 | `[[sed_de_dios]]` | 1 |
| 2741 | `[[sede_romana]]` | 1 |
| 2742 | `[[seductora]]` | 1 |
| 2743 | `[[segunda_arca_de_noe]]` | 1 |
| 2744 | `[[segunda_escritura]]` | 1 |
| 2745 | `[[segunda_instancia_cdf]]` | 1 |
| 2746 | `[[seguridad_de_la_salvacion]]` | 1 |
| 2747 | `[[semajias]]` | 1 |
| 2748 | `[[semina_verbi_en_las_religiones]]` | 1 |
| 2749 | `[[seminaristas]]` | 1 |
| 2750 | `[[seminaristas_que_abusaron_2020]]` | 1 |
| 2751 | `[[senectud]]` | 1 |
| 2752 | `[[sensibilidad]]` | 1 |
| 2753 | `[[senso_religioso]]` | 1 |
| 2754 | `[[sensus_spiritualis]]` | 1 |
| 2755 | `[[sentencia_definitiva]]` | 1 |
| 2756 | `[[sentencia_interlocutoria]]` | 1 |
| 2757 | `[[sentencias_cdf_sin_aprobacion_papal]]` | 1 |
| 2758 | `[[seol]]` | 1 |
| 2759 | `[[separacion_de_conyuges]]` | 1 |
| 2760 | `[[separacion_del_presunto_autor]]` | 1 |
| 2761 | `[[sequedades_espirituales]]` | 1 |
| 2762 | `[[ser_humano]]` | 1 |
| 2763 | `[[ser_mismo]]` | 1 |
| 2764 | `[[ser_necesario]]` | 1 |
| 2765 | `[[serenidad]]` | 1 |
| 2766 | `[[sermon_montana]]` | 1 |
| 2767 | `[[servicio_a_la_humanidad]]` | 1 |
| 2768 | `[[servicio_al_projimo]]` | 1 |
| 2769 | `[[servicio_de_autoridad]]` | 1 |
| 2770 | `[[servicio_de_dios]]` | 1 |
| 2771 | `[[servicio_de_la_caridad]]` | 1 |
| 2772 | `[[servidumbre_de_la_corrupcion]]` | 1 |
| 2773 | `[[severidad]]` | 1 |
| 2774 | `[[sexologia]]` | 1 |
| 2775 | `[[sexualidad_humana]]` | 1 |
| 2776 | `[[shekinah]]` | 1 |
| 2777 | `[[shvs]]` | 1 |
| 2778 | `[[siete_naciones]]` | 1 |
| 2779 | `[[siete_palabras]]` | 1 |
| 2780 | `[[siglas_liturgicas]]` | 1 |
| 2781 | `[[significado_conyugal]]` | 1 |
| 2782 | `[[significado_del_cuerpo]]` | 1 |
| 2783 | `[[significado_esponsalicio]]` | 1 |
| 2784 | `[[significado_sacramental]]` | 1 |
| 2785 | `[[signo_carismatico]]` | 1 |
| 2786 | `[[signo_de_jonas]]` | 1 |
| 2787 | `[[signo_escatologico]]` | 1 |
| 2788 | `[[signo_profetico]]` | 1 |
| 2789 | `[[signo_visible]]` | 1 |
| 2790 | `[[silencio_espiritual]]` | 1 |
| 2791 | `[[silencio_y_desaceleracion]]` | 1 |
| 2792 | `[[simbolismo_liturgico]]` | 1 |
| 2793 | `[[simbolo_de_nicea_constantinopla]]` | 1 |
| 2794 | `[[simbolo_teorologico]]` | 1 |
| 2795 | `[[simei]]` | 1 |
| 2796 | `[[simplicidad_de_dios]]` | 1 |
| 2797 | `[[simplicidad_pura]]` | 1 |
| 2798 | `[[sinagoga]]` | 1 |
| 2799 | `[[sindicato]]` | 1 |
| 2800 | `[[sindrome_de_corinto]]` | 1 |
| 2801 | `[[sinificado_de_la_vida]]` | 1 |
| 2802 | `[[sinodo]]` | 1 |
| 2803 | `[[sinodo_patriarcal]]` | 1 |
| 2804 | `[[sistema_escolar_parroquial]]` | 1 |
| 2805 | `[[sistema_esponsalicio]]` | 1 |
| 2806 | `[[situacion_judicial_2020]]` | 1 |
| 2807 | `[[smartphones]]` | 1 |
| 2808 | `[[soberania_de_la_cultura]]` | 1 |
| 2809 | `[[soberania_nacional]]` | 1 |
| 2810 | `[[soberbia_de_la_vida]]` | 1 |
| 2811 | `[[sobreviviente]]` | 1 |
| 2812 | `[[sociabilidad]]` | 1 |
| 2813 | `[[sociedad_de_consumo]]` | 1 |
| 2814 | `[[sociedades_perfectas]]` | 1 |
| 2815 | `[[sociologia]]` | 1 |
| 2816 | `[[sodoma_y_gomorra]]` | 1 |
| 2817 | `[[sodomia_eclesiastica]]` | 1 |
| 2818 | `[[solamente_solo_delante_de_dios]]` | 1 |
| 2819 | `[[soledad_del_sacerdote]]` | 1 |
| 2820 | `[[soledad_espiritual]]` | 1 |
| 2821 | `[[soledad_por_dios]]` | 1 |
| 2822 | `[[soledad_sagrada]]` | 1 |
| 2823 | `[[solicitud]]` | 1 |
| 2824 | `[[solicitud_de_la_iglesia_por_el_hombre]]` | 1 |
| 2825 | `[[solidaridad_intergeneracional]]` | 1 |
| 2826 | `[[solidaridad_y_paz]]` | 1 |
| 2827 | `[[somatica]]` | 1 |
| 2828 | `[[sortilegio]]` | 1 |
| 2829 | `[[sotana]]` | 1 |
| 2830 | `[[status_natur_laps_simul_ac_redempt]]` | 1 |
| 2831 | `[[status_naturæ_lapsæ]]` | 1 |
| 2832 | `[[status_perfectionis]]` | 1 |
| 2833 | `[[subconsciente]]` | 1 |
| 2834 | `[[sublimacion]]` | 1 |
| 2835 | `[[sufrimiento_espiritual]]` | 1 |
| 2836 | `[[sufrimiento_vicario]]` | 1 |
| 2837 | `[[sufrimiento_y_fe]]` | 1 |
| 2838 | `[[sufrimiento_y_gloria]]` | 1 |
| 2839 | `[[sujeto_objeto]]` | 1 |
| 2840 | `[[suma_teologica]]` | 1 |
| 2841 | `[[sumision]]` | 1 |
| 2842 | `[[sumision_reciproca]]` | 1 |
| 2843 | `[[summa_teologiae]]` | 1 |
| 2844 | `[[superior_local]]` | 1 |
| 2845 | `[[superior_religioso]]` | 1 |
| 2846 | `[[superiores_religiosos]]` | 1 |
| 2847 | `[[superioridad]]` | 1 |
| 2848 | `[[suplica]]` | 1 |
| 2849 | `[[sursum_corda]]` | 1 |
| 2850 | `[[susana]]` | 1 |
| 2851 | `[[sustancia]]` | 1 |
| 2852 | `[[søren_kierkegaard]]` | 1 |
| 2853 | `[[tabla_verdad]]` | 1 |
| 2854 | `[[tablas_de_la_ley]]` | 1 |
| 2855 | `[[teatro]]` | 1 |
| 2856 | `[[teatro_de_titeres]]` | 1 |
| 2857 | `[[tecnologia_y_redes_sociales]]` | 1 |
| 2858 | `[[temor-de-dios]]` | 1 |
| 2859 | `[[temor_del_senor]]` | 1 |
| 2860 | `[[temor_salvifico]]` | 1 |
| 2861 | `[[temperantia]]` | 1 |
| 2862 | `[[templo_del_espiritu]]` | 1 |
| 2863 | `[[templo_espiritual]]` | 1 |
| 2864 | `[[temporada_de_cuaresma_y_pascua]]` | 1 |
| 2865 | `[[tension_carne_espiritu]]` | 1 |
| 2866 | `[[tension_entre_polos]]` | 1 |
| 2867 | `[[tentacion_fines]]` | 1 |
| 2868 | `[[teo_drama]]` | 1 |
| 2869 | `[[teocentrismo]]` | 1 |
| 2870 | `[[teocentrismo_y_antropocentrismo]]` | 1 |
| 2871 | `[[teocracia]]` | 1 |
| 2872 | `[[teodicea_narrativa]]` | 1 |
| 2873 | `[[teodramatica]]` | 1 |
| 2874 | `[[teofilo_de_alejandria]]` | 1 |
| 2875 | `[[teologia_devocional]]` | 1 |
| 2876 | `[[teologia_dogmatica]]` | 1 |
| 2877 | `[[teologia_dramatica]]` | 1 |
| 2878 | `[[teologia_espiritual]]` | 1 |
| 2879 | `[[teologia_francesa]]` | 1 |
| 2880 | `[[teologia_joanica]]` | 1 |
| 2881 | `[[teologia_liturgica]]` | 1 |
| 2882 | `[[teologia_marial]]` | 1 |
| 2883 | `[[teologia_patristica]]` | 1 |
| 2884 | `[[teologia_paulina]]` | 1 |
| 2885 | `[[teologia_perfeccion_cristiana]]` | 1 |
| 2886 | `[[teologia_racional]]` | 1 |
| 2887 | `[[teologia_sistematica]]` | 1 |
| 2888 | `[[teologias_de_la_liberacion]]` | 1 |
| 2889 | `[[teonomia_participada]]` | 1 |
| 2890 | `[[teoria_sociologica_de_la_religion]]` | 1 |
| 2891 | `[[teosofia]]` | 1 |
| 2892 | `[[teotocos]]` | 1 |
| 2893 | `[[teotokos]]` | 1 |
| 2894 | `[[terapia_cognitivo_conductual_cbt]]` | 1 |
| 2895 | `[[tercer_milenio]]` | 1 |
| 2896 | `[[tercera_orden]]` | 1 |
| 2897 | `[[terceras_ordenes_y_asociaciones_asimiladas]]` | 1 |
| 2898 | `[[teresita_de_lisieux]]` | 1 |
| 2899 | `[[ternura_de_dios]]` | 1 |
| 2900 | `[[terrorismo]]` | 1 |
| 2901 | `[[testamento_nuevo]]` | 1 |
| 2902 | `[[testimonio_familiar]]` | 1 |
| 2903 | `[[testimonio_publico]]` | 1 |
| 2904 | `[[the_angel_in_the_house]]` | 1 |
| 2905 | `[[the_toys_poema]]` | 1 |
| 2906 | `[[the_tree_of_life]]` | 1 |
| 2907 | `[[theo_drama]]` | 1 |
| 2908 | `[[tibni]]` | 1 |
| 2909 | `[[timothy_p_flanigan]]` | 1 |
| 2910 | `[[tirania_eclesiastica]]` | 1 |
| 2911 | `[[tomas_de_aquino]]` | 1 |
| 2912 | `[[toro_mistico]]` | 1 |
| 2913 | `[[tortura]]` | 1 |
| 2914 | `[[tradicion_dominicana]]` | 1 |
| 2915 | `[[tradicion_sacerdotal]]` | 1 |
| 2916 | `[[tradicion_sapiencial]]` | 1 |
| 2917 | `[[tradicion_veterotestamentaria]]` | 1 |
| 2918 | `[[traduccion_biblica]]` | 1 |
| 2919 | `[[trafico_de_personas]]` | 1 |
| 2920 | `[[transaccion]]` | 1 |
| 2921 | `[[transcripcion]]` | 1 |
| 2922 | `[[transformacion_del_corazon]]` | 1 |
| 2923 | `[[transformacion_gradual]]` | 1 |
| 2924 | `[[transgresion_de_limites]]` | 1 |
| 2925 | `[[transgresion_limites]]` | 1 |
| 2926 | `[[transignificacion]]` | 1 |
| 2927 | `[[transmision_de_actas_a_cdf]]` | 1 |
| 2928 | `[[traslado_de_parrocos]]` | 1 |
| 2929 | `[[trasplante_de_organos]]` | 1 |
| 2930 | `[[trastorno_de_ansiedad_por_separacion]]` | 1 |
| 2931 | `[[trata_de_personas]]` | 1 |
| 2932 | `[[trato_comunitario]]` | 1 |
| 2933 | `[[trauma_complejo]]` | 1 |
| 2934 | `[[tres_fines_de_la_pena]]` | 1 |
| 2935 | `[[tria_munera]]` | 1 |
| 2936 | `[[tribunal_canonico]]` | 1 |
| 2937 | `[[tributo_diocesano]]` | 1 |
| 2938 | `[[tricotomia]]` | 1 |
| 2939 | `[[trigo_y_la_cizana]]` | 1 |
| 2940 | `[[trilema_de_lewis]]` | 1 |
| 2941 | `[[triple_munus]]` | 1 |
| 2942 | `[[triple_oficio]]` | 1 |
| 2943 | `[[triptico_de_palabras]]` | 1 |
| 2944 | `[[tristeza_individualista]]` | 1 |
| 2945 | `[[triteismo]]` | 1 |
| 2946 | `[[triunfo_de_la_cruz]]` | 1 |
| 2947 | `[[tucionismo]]` | 1 |
| 2948 | `[[turati_filippo]]` | 1 |
| 2949 | `[[turbacion]]` | 1 |
| 2950 | `[[turno_de_jueces_cdf]]` | 1 |
| 2951 | `[[tutela_de_la_imagen_privada]]` | 1 |
| 2952 | `[[tutela_del_sigilo_en_procesos]]` | 1 |
| 2953 | `[[tutiorismo]]` | 1 |
| 2954 | `[[una_strana_compagnia]]` | 1 |
| 2955 | `[[unidad_conyugal]]` | 1 |
| 2956 | `[[unidad_del_padre_y_del_hijo]]` | 1 |
| 2957 | `[[unidad_eclesial]]` | 1 |
| 2958 | `[[unidad_en_el_espiritu]]` | 1 |
| 2959 | `[[unidad_en_la_verdad]]` | 1 |
| 2960 | `[[unidad_matrimonial]]` | 1 |
| 2961 | `[[unidad_personal]]` | 1 |
| 2962 | `[[unidad_y_comunion]]` | 1 |
| 2963 | `[[unigenito]]` | 1 |
| 2964 | `[[union_con_el_padre]]` | 1 |
| 2965 | `[[union_mistica]]` | 1 |
| 2966 | `[[universalismo_de_la_salvacion]]` | 1 |
| 2967 | `[[universidad_de_salamanca]]` | 1 |
| 2968 | `[[univocidad]]` | 1 |
| 2969 | `[[uso_imperfecto_de_la_razon]]` | 1 |
| 2970 | `[[v_morir_de_caridad_paternal]]` | 1 |
| 2971 | `[[valencia_universal]]` | 1 |
| 2972 | `[[valle_de_josafat]]` | 1 |
| 2973 | `[[valor_del_matrimonio]]` | 1 |
| 2974 | `[[valor_no_bastante_apreciado]]` | 1 |
| 2975 | `[[valor_particular]]` | 1 |
| 2976 | `[[valor_supremo]]` | 1 |
| 2977 | `[[valoracion]]` | 1 |
| 2978 | `[[valores]]` | 1 |
| 2979 | `[[valores_absolutos]]` | 1 |
| 2980 | `[[van_gogh]]` | 1 |
| 2981 | `[[vanidad_de_la_creacion]]` | 1 |
| 2982 | `[[vanidad_de_vanidades]]` | 1 |
| 2983 | `[[variedad]]` | 1 |
| 2984 | `[[varon]]` | 1 |
| 2985 | `[[vejacion_demoniaca]]` | 1 |
| 2986 | `[[vencedor_de_la_muerte]]` | 1 |
| 2987 | `[[venerabile_francesco_paolo_gravina_(1800-1854)._—_il_principe_degli_ultimi]]` | 1 |
| 2988 | `[[veneracion_de_las_reliquias]]` | 1 |
| 2989 | `[[veni_creator_spiritus]]` | 1 |
| 2990 | `[[venida_del_reino_de_dios]]` | 1 |
| 2991 | `[[verbo_eterno]]` | 1 |
| 2992 | `[[verdad_antropologica]]` | 1 |
| 2993 | `[[verdad_de_la_fe]]` | 1 |
| 2994 | `[[verdad_etica]]` | 1 |
| 2995 | `[[verdad_integral]]` | 1 |
| 2996 | `[[verdad_integral_sobre_el_hombre]]` | 1 |
| 2997 | `[[verdad_plena_del_objeto]]` | 1 |
| 2998 | `[[verdad_religiosa]]` | 1 |
| 2999 | `[[verguena_originaria]]` | 1 |
| 3000 | `[[verguenza_cosmica]]` | 1 |
| 3001 | `[[verguenza_originaria]]` | 1 |
| 3002 | `[[vestiduras_liturgicas]]` | 1 |
| 3003 | `[[via_ascetica]]` | 1 |
| 3004 | `[[via_independiente_eshma]]` | 1 |
| 3005 | `[[via_pulgitudinis]]` | 1 |
| 3006 | `[[viaje]]` | 1 |
| 3007 | `[[viajes_misioneros]]` | 1 |
| 3008 | `[[vicario_de_dios]]` | 1 |
| 3009 | `[[vicios]]` | 1 |
| 3010 | `[[vicis]]` | 1 |
| 3011 | `[[victimas_conocidas]]` | 1 |
| 3012 | `[[victoria_sobre_la_muerte]]` | 1 |
| 3013 | `[[vid]]` | 1 |
| 3014 | `[[vid-monastica]]` | 1 |
| 3015 | `[[vida-cenobitica]]` | 1 |
| 3016 | `[[vida_activa_y_contemplativa]]` | 1 |
| 3017 | `[[vida_after_the_death]]` | 1 |
| 3018 | `[[vida_comunitaria]]` | 1 |
| 3019 | `[[vida_consagrada_en_el_mundo]]` | 1 |
| 3020 | `[[vida_entera]]` | 1 |
| 3021 | `[[vida_futura]]` | 1 |
| 3022 | `[[vida_higienica]]` | 1 |
| 3023 | `[[vida_intelectual]]` | 1 |
| 3024 | `[[vida_liturgica_y_de_oracion]]` | 1 |
| 3025 | `[[vida_mixta]]` | 1 |
| 3026 | `[[vida_naciente]]` | 1 |
| 3027 | `[[vida_privada]]` | 1 |
| 3028 | `[[vida_publica]]` | 1 |
| 3029 | `[[vida_publica_de_jesus]]` | 1 |
| 3030 | `[[vida_que_se_entrega]]` | 1 |
| 3031 | `[[vida_sacramental]]` | 1 |
| 3032 | `[[vida_segun_la_carne]]` | 1 |
| 3033 | `[[vida_trinitaria]]` | 1 |
| 3034 | `[[viejo_adan]]` | 1 |
| 3035 | `[[vii_morir_inocente]]` | 1 |
| 3036 | `[[virgen_del_carmen]]` | 1 |
| 3037 | `[[virgen_maria_dolorosa]]` | 1 |
| 3038 | `[[virgen_necias_y_prudentes]]` | 1 |
| 3039 | `[[virgenes_prudentes]]` | 1 |
| 3040 | `[[virginidad_escatologica]]` | 1 |
| 3041 | `[[virginidad_por_el_reino]]` | 1 |
| 3042 | `[[virginidad_y_matrimonio]]` | 1 |
| 3043 | `[[viscera_misericordiae]]` | 1 |
| 3044 | `[[visibilidad_obligatoria_operadores]]` | 1 |
| 3045 | `[[vision_al_santisimo]]` | 1 |
| 3046 | `[[vision_cara_a_cara]]` | 1 |
| 3047 | `[[vision_espiritual]]` | 1 |
| 3048 | `[[vision_orante]]` | 1 |
| 3049 | `[[vision_sobrenatural]]` | 1 |
| 3050 | `[[visita_de_maria_a_isabel]]` | 1 |
| 3051 | `[[visitas_ad_limina]]` | 1 |
| 3052 | `[[vita]]` | 1 |
| 3053 | `[[vita_consagrada]]` | 1 |
| 3054 | `[[vita_contemplativa]]` | 1 |
| 3055 | `[[viudedad]]` | 1 |
| 3056 | `[[vocacion_al_amor]]` | 1 |
| 3057 | `[[vocacion_bautismal]]` | 1 |
| 3058 | `[[vocacion_del_artista]]` | 1 |
| 3059 | `[[vocacion_del_hombre]]` | 1 |
| 3060 | `[[vocacion_docente]]` | 1 |
| 3061 | `[[vocacion_en_el_sacerdocio]]` | 1 |
| 3062 | `[[vocacion_especifica_a_la_santidad]]` | 1 |
| 3063 | `[[vocacion_excepcional]]` | 1 |
| 3064 | `[[vocacion_padres_maestros]]` | 1 |
| 3065 | `[[vocacion_y_sufrimiento]]` | 1 |
| 3066 | `[[voluntad_de_bien]]` | 1 |
| 3067 | `[[voluntad_intermedia]]` | 1 |
| 3068 | `[[voluntad_libre]]` | 1 |
| 3069 | `[[voluntad_sagrada]]` | 1 |
| 3070 | `[[voluntad_salvifica]]` | 1 |
| 3071 | `[[voto_activo]]` | 1 |
| 3072 | `[[voto_de_caridad]]` | 1 |
| 3073 | `[[voto_de_lo_mas_perfecto]]` | 1 |
| 3074 | `[[voto_religioso]]` | 1 |
| 3075 | `[[votum]]` | 1 |
| 3076 | `[[wadding]]` | 1 |
| 3077 | `[[wittgenstein]]` | 1 |
| 3078 | `[[word_on_fire_institute]]` | 1 |
| 3079 | `[[yave]]` | 1 |
| 3080 | `[[yermo_de_escete]]` | 1 |
| 3081 | `[[youth_and_chastity]]` | 1 |
| 3082 | `[[zenon]]` | 1 |


## Notas de sesión

- **2026-11-04 — Cierre de TAM (Barron):** se siembra 1 huérfano nuevo, `sacra_doctrina` (forward reference desde [[evento_de_jesucristo]] y [[thomas_aquinas_spiritual_master]]; la fuente lo trata como tema propio en el cap. 1 y en S.Th. Iª q.1). Coincide con el candidato ya anotado en `raw/Bases_doctrinales-raw/Thomas Aquinas/índice.md`. Se resuelven por creación de artículo `arquetipo_de_la_humanidad` y `evento_de_jesucristo`; `voluntad_libre` y `mediador` ya existían como huérfanos registrados o artículos. **Corrección (auditoría de la misma sesión):** de los siete conceptos previstos, seis **no** son conceptos nuevos sino variantes de artículos canónicos ya existentes —`simplicidad_de_dios`→[[simplicidad_divina]], `bondad_de_dios`→[[bondad_divina]], `eternidad_de_dios`→[[eternidad_divina]], `non_competitividad`→[[trascendencia_no_competitiva]], `mediación_de_cristo`→[[mediación_de_cristo]] (ya existía con tilde) y `beatitud`→[[bienaventuranza]]/[[visión_beatífica]]—, de modo que **no** se crean artículos para ellas ni se siembran como huérfanas: su material del cap. 2 de TAM se integra como sección «Según Robert Barron» en los canónicos. Solo `sacra_doctrina` se crea como artículo propio (2026-11-04).

- **2026-08-05 (procesamiento de informes de abusos LC):** procesadas las
  fuentes LC-InfAbusos-2020, LC-InfAnual-2020 y LC-InfComisión-ES-2020
  (ver `progreso/LC_progress.md`). **36 artículos nuevos** creados en
  `wiki/Espiritualidad_LC-wiki/` (serie abusos: `cultura_cero_abuso`,
  `encubrimiento`, `estadísticas_globales`, `víctimas_de_abusos`,
  `situación_judicial`, `etapas_de_respuesta`, `sacerdotes_que_abusaron`,
  `cadenas_de_abuso`, `lugares_de_abusos`, `medidas_y_sanciones`,
  `investigación_previa`, `comisión_de_casos`, `comisión_interáreas`,
  `comisión_de_acercamiento`, `marco_del_informe`, `0abusos.org`,
  `interés_superior_del_menor`, `sanación_y_reconciliación`,
  `órganos_de_escucha`, `respuesta_rápida`, `comité_de_revisión`,
  `estándares_de_ambientes_seguros`, `persona_vulnerable`,
  `límites_en_el_trato`, `negligencia_culpable`, `diálogos_restaurativos`,
  `reparación_económica`, `publicación_de_casos`, `compromisos_2020_2026`,
  `prioridades_2021`, `atención_terapéutica`, `praesidium`,
  `denuncias_públicas`, `compromiso_de_enmienda`, `carencias_institucionales`,
  `purificación_eclesial`). Se enriquecieron `abuso_de_autoridad` y
  `ambientes_seguros`. **13 huérfanos nuevos sembrados** (forward
  references intencionales de la serie): `comunicacion_y_transparencia`
  (5), `justicia_y_derechos` (2), `vademecum_cdf_2020` (2),
  `plan_de_seguridad_personal` (2), `proteccion_de_menores` (2),
  `protocolos_de_actuacion` (1), `plan_de_respuesta_rapida` (1),
  `estandares_de_acreditacion` (1), `confidencialidad` (1),
  `expulsion_del_estado_clerical` (1), `comite_de_ambientes_seguros`
  (1), `transgresion_de_limites` (1), `capacitacion_en_acompanamiento`
  (1). Detector actual: **1510 huérfanos únicos** (incl. el falso
  positivo `[[concepto]]`).

- **2026-08-04 (separación penitencia / sacramento de la reconciliación):**
  `wiki/conceptos/penitencia.md` quedó como artículo del **concepto** (virtud
  y acto de reparación con sacrificio; SmTh IIIª q.85/q.90, RSB, CIC remedio
  penal) y todo el contenido sacramental se fusionó en
  `wiki/conceptos/sacramento_de_la_reconciliación.md`. Se reclasificaron
  **81 referencias** a `[[penitencia]]`: las de contexto sacramental pasaron
  a `[[sacramento_de_la_reconciliación]]`; las de concepto (ascética,
  satisfacción, penitencia monástica/canónica) permanecen en `[[penitencia]]`.
  Quedan **77 refs de concepto** a `[[penitencia]]` y **~108 al sacramento**.
  Sin huérfanos nuevos: el conjunto detectado es idéntico (1496 únicos,
  excluido el falso positivo `[[concepto]]` → **1495** en el registro).

- **2026-08-04 (alta densidad, 4ª tanda):** resueltos 19 huérfanos (12
  artículos creados + 4 redirecciones + 3 correcciones). Artículos
  creados: `madurez_espiritual`, `eros_y_ethos`, `ética_de_la_virtud`,
  `unidad_originaria`, `ángelología`, `paz_interior`,
  `perfección_moral_de_cristo`, `donación_de_sí`, `eros`, `inocencia`,
  `justicia_originaria`, `obras_de_la_carne` (de la Teología del Cuerpo
  y conceptos generales). Redirecciones: `reino_de_los_cielos`→`reino_de_dios`,
  `etos`→`ethos`, `sacramento_de_la_penitencia`→`penitencia`,
  `iglesia_sacramento_universal`→`iglesia_como_sacramento_universal_de_salvación`.
  Correcciones: `perfeccion_moral_de_cristo`→`perfección_moral_de_cristo`,
  `union_del_alma_y_del_cuerpo`→`unidad_alma_cuerpo`,
  `inocencia_original`→`inocencia_originaria` (4 enlaces con pipe en
  resúmenes TDC). Los artículos nuevos sembraron wikilinks adicionales
  aún pendientes (p. ej. `donacion_mutua` 4, `espiritualizacion` 5,
  `vida_segun_el_espíritu` 1).
  **Tabla regenerada** desde `detectar_huerfanos.py`: **1501 huérfanos
  únicos** (excluido el falso positivo `[[concepto]]`, instrucción embebida
  en 149 resúmenes). Distribución por categorías: Miscelánea 1252, Biblia
  86, Dogmática 65, Personas 50, Moral 32, Documentos 13, Legionarios 2,
  Espiritualidad LC 1. Ver sección «Resueltos por alta densidad (4ª tanda)».

- **2026-08-01 (re-auditoría integral):** reconstruida la tabla completa
  del registro a partir de `detectar_huerfanos.py --md`: **1418
  wikilinks huérfanos únicos**, todos registrados y clasificados en 8
  categorías (Miscelánea 1176, Biblia 83, Dogmática 62, Personas 47,
  Moral 32, Documentos 14, Legionarios 3, Espiritualidad LC 1). Se
  recalculan los conteos de referencias (57 filas previas cambiadas) y
  las etiquetas de categoría. 26 enlaces antes registrados ya no se
  detectan porque los artículos existen (p. ej. `cuerpo_mistico_de_cristo`,
  `union_con_cristo`, `pedro_lombardo`, `teodosio_i`,
  `evangelii_gaudium`, `agape`—`agapē`, `escolastica`—`escolástica`,
  `manifestacion_de_cristo`—`manifestación_de_cristo`):
  movidos a «Resueltos por re-auditoría». Los nombres con acentos de las
  sesiones recientes (p. ej. `temor_salvífico` → `temor_salvifico`)
  figuran en la tabla con su forma normalizada NFD y siguen pendientes.
  El registro queda como
  tracker vivo del artículo pendiente: máxima prioridad de creación por
  densidad de referencias.

- **2026-08-01 (Resúmenes TDC 06-10):** sembrados 8 huérfanos nuevos
  (694-701) desde los resúmenes de la Teología del Cuerpo, para que al
  crearlos se sepa dónde encontrar el contenido (varios ya tienen
  referencias en otros artículos: `[[principio]]` 8, `[[inocencia_original]]` 6,
  `[[una_sola_carne]]` 3 — buen potencial multi-fuente).
- **2026-08-01 (Resúmenes TDC 11-19):** sembrados 4 huérfanos nuevos
  (702-705) desde los resúmenes de las catequesis 93-101
  (`sacramento_de_la_creación`, `sacramento_de_la_redención`,
  `plan_salvífico`, `ethos_de_la_redención`) — núcleo sacramental de la
  teología del cuerpo de San Juan Pablo II.
- **2026-08-01 (Resúmenes TDC 20-48):** sembrados 11 huérfanos nuevos
  (706-716) desde los resúmenes de las catequesis 102-127. Núcleo de la
  moral conyugal de la teología del cuerpo: `significado_unitivo`,
  `significado_procreador`, `concupiscencia_de_la_carne`,
  `triple_concupiscencia`, `pedagogía_del_cuerpo`, `orden_moral`,
  `unidad_originaria`, `emoción`, `profetismo_del_cuerpo`,
  `temor_salvífico`, `excitación`. Se actualizan además los conteos de
  `acto_conyugal` (1→19) y `fines_del_matrimonio` (1→2). La convención
  es **sembrar intencionalmente** wikilinks de conceptos importantes sin
  artículo, de modo que el registro señale dónde encontrar su contenido
  y qué artículos faltan por crear.
- **2026-08-01 (script):** `detectar_huerfanos.py` ahora escanea también
  `wiki/Resúmenes/` (recursivo) y extrae el nombre base de los enlaces con
  pipe `[[a|b]]`, conforme a la metodología documentada. Los resúmenes se
  cuentan como destinos existentes (no como artículos). Detección
  actual: 926 huérfanos únicos — **re-auditoría integral pendiente** para
  registrar los detectados fuera de esta sesión.
- **2026-08-01 (Resúmenes TDC completados, 137/137):** finalizada la
  serie de resúmenes de la Teología del Cuerpo (archivos 51-137:
  catequesis 9-91, partes II-V y archivos 30-48 ya existentes). Los
  hilos temáticos sembrados se agrupan en: (1) scriptura y antropología
  del «principio» (inocencia, desnudez, significado esponsalicio), (2)
  ethos del sermón de la montaña (concupiscencia, adulterio en el
  corazón, pureza), (3) doctrina paulina de la pureza y la vida según
  el Espíritu (respeto al cuerpo, fruto del Espíritu, enkráteia), (4)
  el cuerpo en la cultura y el arte (ethos de la imagen/visión,
  responsabilidad del artista, pornovisión), (5) la resurrección
  (espiritualización, divinización, antropología paulina, hombre
  celestial), (6) la virginidad/celibato «por el reino» (fecundidad del
  Espíritu, complementariedad, status perfectionis), y (7) el
  sacramento del matrimonio en Efesios 5 (temor de Cristo, sumisión
  recíproca, gran analogía). Detección `detectar_huerfanos.py --md`
  tras la tanda: **1418 huérfanos únicos** (antes 942). Los 48 primeros
  resúmenes TDC ya sembraron ficha propia en sesiones previas (filas
  694-716 de este registro). Re-auditoría integral realizada a
  continuación en esta misma fecha.
- **2026-08-03 (Procesamiento de huérfanos de alta densidad):** resueltos 29
  huérfanos (17 artículos creados + 12 redirecciones), con reducción neta de
  1421 → 1395 (neto −26, pues los artículos nuevos sembraron algunos wikilinks
  adicionales aún sin artículo). Se crearon 17 artículos (12 de la Teología del Cuerpo:
  `acto_conyugal`, `triple_concupiscencia`, `una_sola_carne`, `inocencia_originaria`,
  `concupiscencia_de_la_carne`, `significado_unitivo`, `significado_procreador`,
  `desnudez_originaria`, `dignidad_del_cuerpo`, `ethos_de_la_redención`,
  `libertad_del_don`, `soledad_originaria`; y 5 conceptos generales: `autoridad_religiosa`,
  `monasterio`, `subjetividad`, `ética`, `principio`) y se redirigieron 12 variantes a su
  artículo canónico (incl. `beatitud`→`bienaventuranza`, `soledad_original`→`soledad_originaria`,
  `inocencia_original`→`inocencia_originaria`). Total de huérfanos: 1421 → 1395.
  Tabla del registro regenerada desde `detectar_huerfanos.py`. Ver sección
  «Resueltos por procesamiento de alta densidad».
- **2026-08-03 (script):** `detectar_huerfanos.py` ahora escanea de forma
  **recursiva** `wiki/Espiritualidad_LC-wiki/` en `collect_existing_files`
  (antes usaba `os.listdir`, no recursivo). Ello resolvió 7 falsos positivos:
  documentos legionarios que ya tenían artículo en
  `wiki/Espiritualidad_LC-wiki/documentos/` (`asambleas_generales_regnum_christi_2018`,
  `capitulo_general_extraordinario_2018`, `conversion_reparacion_proteger_y_sanar`,
  `guia_de_liturgia_y_oracion_en_comun`, `ii_informe_anual_verdad_justicia_sanacion`,
  `ritual_de_la_congregacion_de_los_legionarios_de_cristo`,
  `v_capitulo_general_legionarios_de_cristo`). Ver sección
  «Resueltos por corrección del script».
- **2026-08-03 (alta densidad, 2ª tanda):** resueltos 4 huérfanos de máxima
  densidad creando sus artículos: `autodominio`, `biblia`, `santuarios`,
  `urbano_ii` (persona). Los artículos nuevos sembraron 3 wikilinks aún sin
  artículo: `historia_de_la_iglesia` (2), `reforma_gregoriana` (2) y
  `septuaginta` (1). Total de huérfanos: 1395 → 1387 (neto −8).
  Ver sección «Resueltos por alta densidad (2ª tanda)».
- **2026-08-03 (alta densidad, 3ª tanda):** resueltos los 14 huérfanos de
  máxima densidad (5 referencias cada uno). Se crearon 12 artículos
  (`continencia_periódica`, `demonología`, `dormición_de_maría`, `ethos`,
  `fe_viva`, `masculinidad_y_feminidad`, `pedagogía_del_cuerpo`,
  `reconquista`, `respeto`, `sacramento_de_la_creación`, `sexo`,
  `transustanciación`) y se redirigieron 2 variantes a su artículo canónico
  (`sacerdote`→`sacerdocio_ordenado`, `voluntad_divina`→`voluntad_de_dios`).
  Los artículos nuevos sembraron 3 huérfanos únicos nuevos: `coronación_de_maría`,
  `elección_en_cristo` y `sacrificio_de_la_misa`. Total de huérfanos: 1387 → 1376
  (neto −11). Ver sección «Resueltos por alta densidad (3ª tanda)».
- **2026-08-03 (BMV — The Bible and the Virgin Mary):** procesada la fuente
  de Scott Hahn (St. Paul Center). Sembrados 6 huérfanos nuevos (1419-1424)
  desde los artículos BMV: `devocion_a_maria`, `dormicion_de_maria`,
  `guadalupe`, `hermanos_de_jesus`, `lourdes`, `santa_vicente_de_paul`.
  Resueltos 3 al crear sus artículos: `apariciones_marianas` (concepto),
  `ineffabilis_deus` (documento) y `catalina_laboure` (persona, creada como
  `catalina_labouré`). Actualizados conteos de `santuarios` (1→6) y
  `shekina` (1→2) por las referencias de los artículos BMV. Ver sección
  «Resueltos por BMV».

- **2026-08-04 (Aparecida — Documento Conclusivo de Aparecida, CELAM):** sembrados 34
  huérfanos nuevos (1377-1410) desde los 13 resúmenes del documento y el artículo
  descriptivo. Se registran conceptos nucleares de la pastoral latinoamericana
  (`metodo_ver_juzgar_actuar`, `pastoral_organica`, `pastoral_juvenil`, `celam`,
  `catequesis_mistagogica`, `iglesia_samaritana`) y de la doctrina social
  (`ideologia_de_genero`, `cultura_de_la_muerte`, `economia_solidaria`,
  `trata_de_personas`, `reforma_agraria`, `narcotrafico`, `cambio_climatico`).
  Variantes redirigidas a su artículo canónico en los propios resúmenes:
  `colegialidad`→`colegialidad_episcopal`, `conferencia_episcopal`→`conferencias_episcopales`,
  `subsidiaridad`→`subsidiariedad`, `discípulo_misionero`→`discipulado_misionero`,
  `alegría_del_evangelio`→`evangelii_gaudium`. La tabla registra los conteos de
  referencias de los resúmenes; el total general no se ha recalculado frente al
  detector completo (re-auditoría integral pendiente). Total: 1376 → 1410.

- **2026-10-18 (ConcVatII, lotes 13-16):** procesados los últimos decretos del
  Concilio Vaticano II (PC, AA, AG, PO). Resueltos los 34 huérfanos sembrados
  por los resúmenes del Concilio (sección «Sembrados por los resúmenes del
  Concilio Vaticano II»): 29 con artículo propio y 5 retargeteados a su forma
  canónica (`institutos_seculares`→[[instituto_secular]],
  `espiritualidad_laical`→[[espiritualidad_seglar]],
  `religiones_no_cristianas`→[[religiones]],
  `sacramento_universal_de_salvación`→[[iglesia_como_sacramento_universal_de_salvación]],
  `conversión_del_corazón`→[[conversión]]). Creados en el proceso
  [[actividad_misionera]] y [[adaptación_cultural]] (AG); enriquecido
  [[fraternidad_presbiteral]] (PO 8); corregido el índice raw
  `fraternidad_sacerdotal`→[[fraternidad_presbiteral]]. Detector completo
  `detectar_huerfanos.py --md`: 3622 huérfanos únicos (el total general del
  registro sigue pendiente de re-auditoría integral).

## Resueltos en esta sesión (LC-Wik)

| Wikilink | Resolución | Fecha |
|----------|------------|-------|
| [[nuestro_padre]] | Artículo creado en Esp-LC-wiki | 2026-07-15 |
| [[gobierno_congregacional]] | Artículo creado en Esp-LC-wiki | 2026-07-15 |
| [[captación_de_líderes]] | Artículo creado en Esp-LC-wiki | 2026-07-15 |
| [[mística_legionaria]] | Artículo creado en Esp-LC-wiki | 2026-07-15 |
| [[primer_grado_rc]] | Artículo creado en Esp-LC-wiki | 2026-07-15 |
| `[[total_dep}}]]` | Corregido en constituciones_lc.md (removida referencia rota) | 2026-07-15 |


## Resueltos por re-auditoría integral (2026-08-01)

Enlaces que figuraban como huérfanos y que la re-auditoría ya no detecta,
porque el artículo correspondiente existe hoy (creado tras su registro) o
el wikilink fue corregido/redirigido:

| Wikilink | Estado | Nota |
|----------|--------|------|
| `[[agape]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[capgral-2026]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[cisma_de_occidente]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[contrarreforma]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[cuerpo_mistico_de_cristo]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[educacion_sexual]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[escolastica]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[espiritualidad_lc]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[estrella_de_belen]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[evangelii_gaudium]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[humanismo]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[ilustracion]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[lapsi]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[lector]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[manifestacion_de_cristo]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[mundanidad_espiritual]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[oracion_universal]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[pedro_lombardo]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[presentacion_en_el_templo]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[reforma_protestante]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[salmo_responsorial]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[simeon]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[teodosio_i]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[teologia_de_la_liberacion]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[union_con_cristo]]` | — | Resuelto (re-auditoría 2026-08-01) |
| `[[valdenses]]` | — | Resuelto (re-auditoría 2026-08-01) |

**Total resueltos por re-auditoría: 26**

## Resueltos por procesamiento de alta densidad (2026-08-03)

Huérfanos resueltos al procesar los de mayor densidad: artículos creados
(12 de la Teología del Cuerpo + 5 conceptos generales) y redirecciones de
variantes ortográficas a su artículo canónico.

**Artículos creados (17):**

| Wikilink | Artículo | Fecha |
|----------|----------|-------|
| `[[acto_conyugal]]` | `wiki/conceptos/acto_conyugal.md` | 2026-08-03 |
| `[[triple_concupiscencia]]` | `wiki/conceptos/triple_concupiscencia.md` | 2026-08-03 |
| `[[una_sola_carne]]` | `wiki/conceptos/una_sola_carne.md` | 2026-08-03 |
| `[[inocencia_originaria]]` | `wiki/conceptos/inocencia_originaria.md` | 2026-08-03 |
| `[[concupiscencia_de_la_carne]]` | `wiki/conceptos/concupiscencia_de_la_carne.md` | 2026-08-03 |
| `[[significado_unitivo]]` | `wiki/conceptos/significado_unitivo.md` | 2026-08-03 |
| `[[significado_procreador]]` | `wiki/conceptos/significado_procreador.md` | 2026-08-03 |
| `[[desnudez_originaria]]` | `wiki/conceptos/desnudez_originaria.md` | 2026-08-03 |
| `[[dignidad_del_cuerpo]]` | `wiki/conceptos/dignidad_del_cuerpo.md` | 2026-08-03 |
| `[[ethos_de_la_redencion]]` | `wiki/conceptos/ethos_de_la_redención.md` | 2026-08-03 |
| `[[libertad_del_don]]` | `wiki/conceptos/libertad_del_don.md` | 2026-08-03 |
| `[[soledad_originaria]]` | `wiki/conceptos/soledad_originaria.md` | 2026-08-03 |
| `[[autoridad_religiosa]]` | `wiki/conceptos/autoridad_religiosa.md` | 2026-08-03 |
| `[[monasterio]]` | `wiki/conceptos/monasterio.md` | 2026-08-03 |
| `[[subjetividad]]` | `wiki/conceptos/subjetividad.md` | 2026-08-03 |
| `[[etica]]` | `wiki/conceptos/ética.md` | 2026-08-03 |
| `[[principio]]` | `wiki/conceptos/principio.md` | 2026-08-03 |

**Redirecciones (12):**

| Wikilink original | Resuelto a | Fecha |
|-------------------|-----------|-------|
| `[[historia_de_la_iglesia_-_p._antonio_rivero_lc]]` | `[[historia_de_la_iglesia_rivero]]` | 2026-08-03 |
| `[[comunion_de_las_personas]]` | `[[comunión_de_personas]]` | 2026-08-03 |
| `[[significado_esponsalicio_del_cuerpo]]` | `[[significado_esponsal_del_cuerpo]]` | 2026-08-03 |
| `[[antropologia]]` | `[[antropología_cristiana]]` | 2026-08-03 |
| `[[persona]]` | `[[persona_humana]]` | 2026-08-03 |
| `[[estabilidad]]` | `[[estabilidad_religiosa]]` | 2026-08-03 |
| `[[beatitud_vision_de_dios]]` | `[[visión_beatífica]]` | 2026-08-03 |
| `[[ley_moral_natural]]` | `[[ley_natural]]` | 2026-08-03 |
| `[[fruto_del_espiritu]]` (y `fruto_del_Espíritu`) | `[[frutos_del_espíritu_santo]]` | 2026-08-03 |
| `[[beatitud]]` | `[[bienaventuranza]]` | 2026-08-03 |
| `[[soledad_original]]` | `[[soledad_originaria]]` | 2026-08-03 |
| `[[inocencia_original]]` | `[[inocencia_originaria]]` | 2026-08-03 |

**Total resueltos por alta densidad: 29**

## Resueltos por BMV (2026-08-03)

Huérfanos que figuraban en el registro y que se resolvieron al crear sus
artículos durante el procesamiento de la fuente BMV (*The Bible and the
Virgin Mary*, Dr. Scott Hahn):

| Wikilink | Resolución | Fecha |
|----------|------------|-------|
| `[[apariciones_marianas]]` | Artículo creado en `wiki/conceptos/apariciones_marianas.md` | 2026-08-03 |
| `[[ineffabilis_deus]]` | Artículo creado en `wiki/documentos/ineffabilis_deus.md` | 2026-08-03 |
| `[[catalina_laboure]]` | Artículo creado en `wiki/personas/catalina_labouré.md` | 2026-08-03 |

**Total resueltos por BMV: 3**

## Resueltos por corrección del script (2026-08-03)

Falsos positivos: wikilinks cuyo artículo ya existía en
`wiki/Espiritualidad_LC-wiki/documentos/` pero que `collect_existing_files`
de `detectar_huerfanos.py` no detectaba por usar `os.listdir` (no recursivo).
Al hacer el escaneo recursivo, dejan de ser huérfanos:

| Wikilink | Artículo existente | Fecha |
|----------|--------------------|-------|
| `[[asambleas_generales_regnum_christi_2018]]` | `wiki/Espiritualidad_LC-wiki/documentos/asambleas_generales_regnum_christi_2018.md` | 2026-08-03 |
| `[[capitulo_general_extraordinario_2018]]` | `wiki/Espiritualidad_LC-wiki/documentos/capítulo_general_extraordinario_2018.md` | 2026-08-03 |
| `[[conversion_reparacion_proteger_y_sanar]]` | `wiki/Espiritualidad_LC-wiki/documentos/conversión_reparación_proteger_y_sanar.md` | 2026-08-03 |
| `[[guia_de_liturgia_y_oracion_en_comun]]` | `wiki/Espiritualidad_LC-wiki/documentos/guía_de_liturgia_y_oración_en_común.md` | 2026-08-03 |
| `[[ii_informe_anual_verdad_justicia_sanacion]]` | `wiki/Espiritualidad_LC-wiki/documentos/ii_informe_anual_verdad_justicia_sanacion.md` | 2026-08-03 |
| `[[ritual_de_la_congregacion_de_los_legionarios_de_cristo]]` | `wiki/Espiritualidad_LC-wiki/documentos/ritual_de_la_congregación_de_los_legionarios_de_cristo.md` | 2026-08-03 |
| `[[v_capitulo_general_legionarios_de_cristo]]` | `wiki/Espiritualidad_LC-wiki/documentos/v_capítulo_general_legionarios_de_cristo.md` | 2026-08-03 |

**Total resueltos por corrección del script: 7**

## Resueltos por alta densidad (2ª tanda, 2026-08-03)

**Artículos creados (4):**

| Wikilink | Artículo | Fecha |
|----------|----------|-------|
| `[[autodominio]]` | `wiki/conceptos/autodominio.md` | 2026-08-03 |
| `[[biblia]]` | `wiki/conceptos/biblia.md` | 2026-08-03 |
| `[[santuarios]]` | `wiki/conceptos/santuarios.md` | 2026-08-03 |
| `[[urbano_ii]]` | `wiki/personas/urbano_ii.md` | 2026-08-03 |

**Huérfanos sembrados por los artículos nuevos (3, pendientes de artículo):**

| Wikilink | Referencias | Nota |
|----------|-------------|------|
| `[[historia_de_la_iglesia]]` | 2 | Sembrado desde `wiki/personas/urbano_ii.md` |
| `[[reforma_gregoriana]]` | 2 | Sembrado desde `wiki/personas/urbano_ii.md` |
| `[[septuaginta]]` | 1 | Sembrado desde `wiki/conceptos/biblia.md` |

**Total resueltos por alta densidad (2ª tanda): 4** (neto −8 con los 3 sembrados)

## Resueltos por alta densidad (3ª tanda, 2026-08-03)

Los 14 huérfanos de máxima densidad (5 referencias cada uno).

**Artículos creados (12):**

| Wikilink | Artículo | Fecha |
|----------|----------|-------|
| `[[continencia_periódica]]` | `wiki/conceptos/continencia_periódica.md` | 2026-08-03 |
| `[[demonología]]` | `wiki/conceptos/demonología.md` | 2026-08-03 |
| `[[dormición_de_maría]]` | `wiki/conceptos/dormición_de_maría.md` | 2026-08-03 |
| `[[ethos]]` | `wiki/conceptos/ethos.md` | 2026-08-03 |
| `[[fe_viva]]` | `wiki/conceptos/fe_viva.md` | 2026-08-03 |
| `[[masculinidad_y_feminidad]]` | `wiki/conceptos/masculinidad_y_feminidad.md` | 2026-08-03 |
| `[[pedagogía_del_cuerpo]]` | `wiki/conceptos/pedagogía_del_cuerpo.md` | 2026-08-03 |
| `[[reconquista]]` | `wiki/conceptos/reconquista.md` | 2026-08-03 |
| `[[respeto]]` | `wiki/conceptos/respeto.md` | 2026-08-03 |
| `[[sacramento_de_la_creación]]` | `wiki/conceptos/sacramento_de_la_creación.md` | 2026-08-03 |
| `[[sexo]]` | `wiki/conceptos/sexo.md` | 2026-08-03 |
| `[[transustanciación]]` | `wiki/conceptos/transustanciación.md` | 2026-08-03 |

**Redirecciones (2):**

| Wikilink original | Resuelto a | Fecha |
|-------------------|-----------|-------|
| `[[sacerdote]]` (y `[[sacerdote|sacerdotes]]`) | `[[sacerdocio_ordenado]]` | 2026-08-03 |
| `[[voluntad_divina]]` | `[[voluntad_de_dios]]` | 2026-08-03 |

**Huérfanos sembrados por los artículos nuevos (3, pendientes de artículo):**

| Wikilink | Referencias | Nota |
|----------|-------------|------|
| `[[coronación_de_maría]]` | 1 | Sembrado desde `wiki/conceptos/dormición_de_maría.md` |
| `[[elección_en_cristo]]` | 1 | Sembrado desde `wiki/conceptos/sacramento_de_la_creación.md` |
| `[[sacrificio_de_la_misa]]` | 1 | Sembrado desde `wiki/conceptos/transustanciación.md` |

**Total resueltos por alta densidad (3ª tanda): 14** (neto −11 con los 3 sembrados)

## Resueltos por alta densidad (4ª tanda, 2026-08-04)

Huérfanos de mayor densidad (3-6 referencias) resueltos al crear sus
artículos o redirigir variantes. Incluye el trabajo de la sesión previa
(creación de artículos de la Teología del Cuerpo y conceptos generales)
y el de esta tanda (5 artículos más + corrección de enlaces con pipe de
`inocencia_original`).

**Artículos creados (12):**

| Wikilink | Artículo | Fecha |
|----------|----------|-------|
| `[[madurez_espiritual]]` | `wiki/conceptos/madurez_espiritual.md` | 2026-08-04 |
| `[[eros_y_ethos]]` | `wiki/conceptos/eros_y_ethos.md` | 2026-08-04 |
| `[[etica_de_la_virtud]]` | `wiki/conceptos/ética_de_la_virtud.md` | 2026-08-04 |
| `[[unidad_originaria]]` | `wiki/conceptos/unidad_originaria.md` | 2026-08-04 |
| `[[angelologia]]` | `wiki/conceptos/ángelología.md` | 2026-08-04 |
| `[[paz_interior]]` | `wiki/conceptos/paz_interior.md` | 2026-08-04 |
| `[[perfeccion_moral_de_cristo]]` | `wiki/conceptos/perfección_moral_de_cristo.md` | 2026-08-04 |
| `[[donacion_de_si]]` | `wiki/conceptos/donación_de_sí.md` | 2026-08-04 |
| `[[eros]]` | `wiki/conceptos/eros.md` | 2026-08-04 |
| `[[inocencia]]` | `wiki/conceptos/inocencia.md` | 2026-08-04 |
| `[[justicia_originaria]]` | `wiki/conceptos/justicia_originaria.md` | 2026-08-04 |
| `[[obras_de_la_carne]]` | `wiki/conceptos/obras_de_la_carne.md` | 2026-08-04 |

**Redirecciones (4):**

| Wikilink original | Resuelto a | Fecha |
|-------------------|-----------|-------|
| `[[reino_de_los_cielos]]` | `[[reino_de_dios]]` | 2026-08-04 |
| `[[etos]]` | `[[ethos]]` | 2026-08-04 |
| `[[sacramento_de_la_reconciliación]]` | `[[penitencia]]` | 2026-08-04 |
| `[[iglesia_sacramento_universal]]` | `[[iglesia_como_sacramento_universal_de_salvación]]` | 2026-08-04 |

**Correcciones (3):**

| Wikilink original | Resuelto a | Nota |
|-------------------|-----------|------|
| `[[perfeccion_moral_de_cristo]]` (sin acento) | `[[perfección_moral_de_cristo]]` | Corregido el acento en `conocimiento_de_cristo.md` y `voluntad_humana_de_cristo.md` |
| `[[union_del_alma_y_del_cuerpo]]` | `[[unidad_alma_cuerpo]]` | Redirigido en `conocimiento_sensitivo.md` y `espiritualidad_e_inmortalidad_del_alma.md` |
| `[[inocencia_original]]` | `[[inocencia_originaria]]` | Corregidos 4 enlaces con pipe `[[inocencia_original|...]]` en resúmenes TDC (06, 07, 08, 15) |

**Total resueltos por alta densidad (4ª tanda): 19** (12 artículos + 4
redirecciones + 3 correcciones). Siguen pendientes de artículo `[[donacion_mutua]]`
(4 refs), `[[temor_salvifico]]` (1 ref) y `[[vida_segun_el_espíritu]]` (1 ref,
sembrado desde `obras_de_la_carne.md`). La tabla del registro quedó
regenerada desde `detectar_huerfanos.py` (1501 huérfanos únicos, excluido
el falso positivo `[[concepto]]`, instrucción embebida en 149 resúmenes).

## Limpieza de nombres con paréntesis (2026-08-04)

Artículos cuyo nombre de archivo contenía paréntesis (restos de
desambiguación no canónica). Se fusionaron en sus artículos canónicos o se
renombraron, y se redirigieron los enlaces.

**Artículos fusionados en canónicos (2):**

| Artículo original (eliminado) | Contenido fusionado en | Fecha |
|-------------------------------|------------------------|-------|
| `configuración_con_cristo_(respuesta).md` | `wiki/conceptos/configuración_con_cristo.md` (nueva sección Ele_Xto_Stos + distinciones + enlaces restaurados) | 2026-08-04 |
| `fin_último_(análisis_teleológico).md` | `wiki/conceptos/fin_último.md` (sección Ele_Xto_Stos + distinciones teleológico/deontológico) | 2026-08-04 |

**Artículo renombrado (1):**

| Artículo original | Renombrado a | Fecha |
|-------------------|--------------|-------|
| `santidad_inicial_(respuesta).md` | `wiki/conceptos/santidad_inicial.md` (frontmatter y enlaces limpiados) | 2026-08-04 |

**Variantes redirigidas a artículos canónicos (4):**

| Wikilink original | Resuelto a | Nota |
|-------------------|-----------|------|
| `[[justificacion_(respuesta)]]` | `[[justificación]]` | En `santidad_inicial.md` |
| `[[union_con_cristo_(bien_maximo)]]` | `[[unión_con_cristo]]` | En `crecimiento_en_la_santidad.md` |
| `[[religion_(virtud)]]` | `[[religión]]` | En `correspondencia_al_don_divino.md` |
| `[[oratorio_(cultivo_espiritual)]]` | `[[oratorio]]` | En `lectura_en_la_mesa.md` y `reverencia.md` |

**Enlace corrupto corregido (1):**

| Wikilink original | Resuelto a | Nota |
|-------------------|-----------|------|
| `[[acto_espera(te)u]]` | `[[ethos_de_la_redención]]` | Nombre corrupto en `wiki/Resúmenes/Teologia del Cuerpo - Juan Pablo II/88_45_...md` |

**Resuelto de paso (1):** `[[espiritual_santo]]` → `[[espíritu_santo]]` en
la reescritura de `santidad_inicial.md`.

**Re-sembrado intencional (1):** `[[respuesta_divina]]` (1 ref) restaurado
en el «Ver también» de `configuración_con_cristo.md` al fusionar el
artículo fuente; queda pendiente de artículo.

**Total resueltos por limpieza de paréntesis: 6** (2 fusiones + 1 renombre +
4 variantes + 1 enlace corrupto, con `[[espiritual_santo]]` resuelto de paso;
neto −5 por el re-sembrado de `[[respuesta_divina]]`). La tabla del registro
quedó regenerada (1495 huérfanos únicos, excluido el falso positivo
`[[concepto]]`).

## Cap. VII de Elegidos en Cristo para ser santos (2026-08-06)

Huérfanos sembrados por el procesamiento del Cap. VII (virtudes morales y
dones del Espíritu Santo). Son partes de la imprudencia (especies según el
acto de la razón) y una expresión de la prudencia.

**Nuevos huérfanos (4):**

| Wikilink | Referencias | Nota |
|----------|-------------|------|
| `[[precipitación]]` | 2 | Especie de la imprudencia (defecto en el consejo); desde `imprudencia.md` |
| `[[inconsideración]]` | 2 | Especie de la imprudencia (defecto en el juicio); desde `imprudencia.md` |
| `[[inconstancia]]` | 1 | Especie de la imprudencia (defecto en el imperio); desde `imprudencia.md` |
| `[[recta_razón]]` | 1 | Expresión de la prudencia (recta ratio agibilium); desde `prudencia_presupone_virtudes_morales.md` |

Los tres primeros son candidatos a un único artículo sobre las especies de
la imprudencia; `[[recta_razón]]` podría resolverse enlazando a `[[prudencia]]`.

## Normalización de nombres con paréntesis (2026-08-08)

Resueltos al renombrar a filenames planos los artículos de `wiki/conceptos/`
con paréntesis (convención: ni `/` ni `()`). `intencionalidad.md` pasó a
existir como artículo propio, resolviendo el huérfano sembrado antes.

**Resueltos (1):**

| Wikilink | Referencias | Nota |
|----------|-------------|------|
| `[[intencionalidad]]` | 1 | Creado `intencionalidad.md` (antes `intencionalidad_(libertad).md`) |

## Sembrados por los resúmenes de Avisos espirituales (2026-08-10)

Al completar los 8 resúmenes de la fuente AvEsp se sembraron intencionalmente
los siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/Resúmenes/Avisos_espirituales/` y en la fuente raw:

| Wikilink | Referencias | Fuente |
|----------|-------------|--------|
| `[[amor_del_prójimo]]` | 1 | AvEsp §7.9 |
| `[[entrega_total_a_dios]]` | 1 | AvEsp §8.6 |
| `[[imitación_de_cristo]]` | 2 | AvEsp §5.2, §8.35 |
| `[[imperfecciones]]` | 1 | AvEsp §4.42 |
| `[[muerte_mística]]` | 1 | AvEsp §7.2 |
| `[[providencia_de_dios]]` | 1 | AvEsp §3.64 |
| `[[pureza_de_conciencia]]` | 1 | AvEsp §3.12 |
| `[[purgativa]]` | 2 | AvEsp §3.49, §6.4 |
| `[[soledad_sagrada]]` | 1 | AvEsp §3.79 |
| `[[suplicio_místico]]` | 1 | AvEsp §7.13 |
| `[[virtud_cardinal_prudencia]]` | 1 | AvEsp §3.45 |

## Sembrados por los resúmenes de Computer Power and Human Reason (2026-08-13)

Al completar los 13 resúmenes de la fuente CPA se sembraron intencionalmente
los siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/Resúmenes/Computer Power and Human Reason -- Joseph Weizenbaum/`
y en la fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[razón_instrumental]]` | 11 | 01, 02, 03, 04, 05, 06, 07, 10, 11, 12, 13 |
| `[[computador]]` | 2 | 01, 13 |
| `[[autonomía]]` | 1 | 04 |
| `[[lógica]]` | 1 | 08 |
| `[[progreso]]` | 1 | 09 |

## Sembrados por los resúmenes de Consciousness Beyond Life (2026-08-13)

Al completar los 24 resúmenes de la fuente CBL se sembraron intencionalmente
los siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/Resúmenes/Consciousness_Beyond_Life_The_Science_of_the_Near-Death_--_Pim_van_Lommel_--_2011/`
y en la fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[amor_incondicional]]` | 3 | 02, 04, 05 |
| `[[experiencia_extracorporal]]` | 1 | 05 |
| `[[reencarnación]]` | 1 | 06 |

## Sembrados por los resúmenes de Catequesis sobre Jesús SS JPII (2026-08-14)

Al completar los 26 resúmenes de la fuente CJeS se sembraron intencionalmente
los siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/Resúmenes/Catequesis sobre Jesus SS Juan Pablo II/` y en la
fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[abandono_de_dios]]` | 1 | 22 |
| `[[aniquilamiento]]` | 1 | 13 |
| `[[identidad_de_cristo]]` | 1 | 03 |
| `[[señorío_de_cristo]]` | 2 | 24, 26 |
| `[[sepulcro_vacío]]` | 1 | 24 |
| `[[vencedor_de_la_muerte]]` | 1 | 24 |

## Sembrados por los resúmenes de Los dones de la imperfección (2026-08-14)

Al completar el resumen 19 restante de la fuente LDI (ya tenía 18) se
sembraron intencionalmente los siguientes wikilinks sin artículo (forward
references). Su contenido está tratado en
`wiki/Resúmenes/Los_dones_de_la_imperfeccion_capitulos/` y en la fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[autenticidad]]` | 8 | 01-19 |
| `[[conexión]]` | 13 | 01-19 |
| `[[coraje]]` | 11 | 01-19 |
| `[[valía_personal]]` | 10 | 01-19 |
| `[[dicha]]` | 5 | 01-19 |
| `[[juego]]` | 4 | 01-19 |
| `[[límites_sanos]]` | 3 | 01-19 |
| `[[perfeccionismo]]` | 3 | 01-19 |
| `[[resiliencia]]` | 3 | 01-19 |
| `[[autocompasión]]` | 2 | 01-19 |
| `[[creatividad]]` | 2 | 01-19 |
| `[[calma]]` | 1 | 01-19 |
| `[[intuición]]` | 1 | 01-19 |
| `[[los_dones_de_la_imperfeccion_brene_brown]]` | 1 | 19 |

## Sembrados por los resúmenes del Catecismo de la Iglesia Católica (2026-08-14)

Al completar los primeros 5 resúmenes de la fuente CEC (Lote 1: README,
Prólogo y Primera Parte Sección 1) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/Resúmenes/Catecismo_Iglesia_Católica/` y en la fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[vida_en_cristo]]` | 1 | 01 |
| `[[simbolo_de_nicea_constantinopla]]` | 1 | 05 |

Dos huérfanos ya registrados aumentan sus conteos (la tabla principal se
actualizará en la re-auditoría integral):

| Wikilink | Conteo previo | Conteo actual | Nota |
|----------|---------------|---------------|------|
| `[[pedagogia_divina]]` | 1 | 2 | Nuevo en resumen 04 (ya figuraba en la tabla, fila 1141) |
| `[[simbolo_de_los_apostoles]]` | 1 | 2 | Nuevo en resumen 05 (ya figuraba en la tabla, fila 1335) |

### Lote 2 (2026-08-14)

Al completar los resúmenes 06-08 (Primera Parte Sección 2, Capítulo Tercero,
Artículos 8-12 del Credo) se sembraron intencionalmente los siguientes
wikilinks sin artículo (forward references). Su contenido está tratado en
`wiki/Resúmenes/Catecismo_Iglesia_Católica/` y en la fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[creo_en_dios]]` | 1 | 06 |
| `[[revelacion_del_nombre_divino]]` | 1 | 06 |
| `[[yave]]` | 1 | 06 |
| `[[dios_es_amor]]` | 1 | 06 |
| `[[dios_es_verdad]]` | 1 | 06 |
| `[[creatio_ex_nihilo]]` | 1 | 06 |
| `[[caida_de_los_angeles]]` | 1 | 06 |
| `[[hombre_imagen_de_dios]]` | 1 | 06 |
| `[[nombre_de_jesus]]` | 1 | 07 |
| `[[ley_antigua]]` | 1 | 07 |
| `[[tentaciones_de_jesus]]` | 1 | 07 |
| `[[misterios_de_la_vida_de_cristo]]` | 1 | 07 |
| `[[cristo_total]]` | 1 | 08 |
| `[[consolador]]` | 1 | 08 |
| `[[ruah]]` | 1 | 08 |
| `[[simbolos_del_espiritu_santo]]` | 1 | 08 |
| `[[iglesia_una]]` | 1 | 08 |
| `[[iglesia_santa]]` | 1 | 08 |
| `[[culto_mariano]]` | 1 | 08 |
| `[[muerte_cristiana]]` | 1 | 08 |
| `[[economia_sacramental]]` | 1 | 08 |

Dos huérfanos ya registrados en secciones anteriores aumentan sus conteos
(`[[sepulcro_vacio]]` pasa de 1 a 2 con el resumen 07, además del resumen 24
de CJeS; `[[institutos_seculares]]` de 1 a 2 con el resumen 08). Los conteos
de la tabla principal se actualizarán en la re-auditoría integral.

### Lote 3 (2026-08-14)

Al completar los resúmenes 09-14 (Segunda Parte Sección 2, Capítulos 1-4:
sacramentos de la iniciación cristiana, de curación y al servicio de la
comunidad, y otras celebraciones litúrgicas, más el inicio de la Tercera
Parte) se sembraron intencionalmente los siguientes wikilinks sin artículo
(forward references). Su contenido está tratado en
`wiki/Resúmenes/Catecismo_Iglesia_Católica/` y en la fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[liturgia_celestial]]` | 2 | 09, 10 |
| `[[presencia_de_cristo]]` | 1 | 09 |
| `[[catolicidad_de_la_iglesia]]` | 1 | 10 |
| `[[culturas]]` | 1 | 10, 13, 14 |
| `[[canto_sagrado]]` | 1 | 10 |
| `[[iconos]]` | 1 | 10 |
| `[[santo_crisma]]` | 1 | 11 |
| `[[pena_temporal]]` | 1 | 12 |
| `[[pena_eterna]]` | 1 | 12 |
| `[[sacerdocio_de_la_antigua_alianza]]` | 1 | 13 |
| `[[alianza_matrimonial]]` | 1 | 13 |
| `[[nulidad_del_matrimonio]]` | 1 | 13 |
| `[[apertura_a_la_fecundidad]]` | 1 | 13 |
| `[[virginidad_por_el_reino]]` | 1 | 13 |
| `[[exequias_cristianas]]` | 1 | 14 |
| `[[unidad_de_los_cristianos]]` | 1 | 11 |

Huérfanos ya registrados en secciones anteriores que aumentan sus conteos
(los de la tabla principal se actualizarán en la re-auditoría integral):

| Wikilink | Conteo previo | Conteo actual | Nota |
|----------|---------------|---------------|------|
| `[[cristo_cabeza_de_la_iglesia]]` | 4 | 5 | Nuevo en resumen 09 (tras Lote 2) |
| `[[cristo_total]]` | 1 | 2 | Nuevo en resumen 10 (ya en Lote 2, resumen 08) |
| `[[lex_orandi_lex_credendi]]` | 1 | 2 | Nuevo en resumen 09 |
| `[[marana_tha]]` | 1 | 2 | Nuevo en resumen 11 |
| `[[memorial]]` | 1 | 3 | Nuevo en resúmenes 09-13 |
| `[[sacrificio_de_la_misa]]` | 1 | 2 | Nuevo en resumen 11 |
| `[[vida_en_cristo]]` | 1 | 2 | Nuevo en resumen 14 (ya en Lote 1, resumen 01) |
| `[[virtudes_humanas]]` | 1 | 2 | Nuevo en resumen 14 |

Nota: se retira del registro del Lote 2 la fila `[[templo_de_jerusalen]]`:
no es huérfano, pues existe `wiki/conceptos/templo_de_Jerusalén.md` (el
detector normaliza acentos y no lo reporta).

### Lote 4 (2026-08-14)

Al completar los resúmenes 15-20 (Tercera Parte: la vida en Cristo — el
Decálogo) se sembraron intencionalmente los siguientes wikilinks sin
artículo (forward references). Su contenido está tratado en
`wiki/Resúmenes/Catecismo_Iglesia_Católica/` y en la fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[segundo_mandamiento]]` | 1 | 18 |
| `[[septimo_mandamiento]]` | 1 | 18 |
| `[[suicidio]]` | 1 | 18 |

### Lote 5 (2026-08-14)

Al completar los resúmenes 21-24 (Cuarta Parte: la oración cristiana — la
oración del Señor "Padre Nuestro") se sembró intencionalmente el siguiente
wikilink sin artículo (forward reference). Su contenido está tratado en
`wiki/Resúmenes/Catecismo_Iglesia_Católica/` y en la fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[doxologia]]` | 2 | 21, 24 |

Huérfano ya registrado en secciones anteriores que aumenta su conteo (el de
la tabla principal se actualizará en la re-auditoría integral):

| Wikilink | Conteo previo | Conteo actual | Nota |
|----------|---------------|---------------|------|
| `[[marana_tha]]` | 2 | 3 | Nuevo en resumen 24 (ya en Lote 3, resumen 11) |

Nota: en el resumen 22 se corrigió `[[mónada|santos]]` → `[[santos]]` (el
destino `mónada` no existe y no se sembró como huérfano).

## Sembrados por los resúmenes de Formación religiosa de jóvenes -- Tihamer Toth (2026-08-16)

Al completar los resúmenes 16-31 de la fuente FRD (plantillas 16-31) se
sembraron intencionalmente los siguientes wikilinks sin artículo (forward
references). Su contenido está tratado en
`wiki/Resúmenes/Formación religiosa de jóvenes -- Tihamer Toth/` y en la
fuente raw:

| Wikilink | Referencias | Resúmenes |
|----------|-------------|-----------|
| `[[santidad_de_vida]]` | 2 | 19 |
| `[[reato_de_pena_temporal]]` | 2 | 17 |
| `[[moral_católica]]` | 2 | 16 |
| `[[gracia_sanativa]]` | 1 | 17 |
| `[[escrúpulos]]` | 1 | 17 |
| `[[defecto_dominante]]` | 1 | 17 |
| `[[contracepción]]` | 1 | 23 |
| `[[confesión_frecuente]]` | 1 | 17 |
| `[[alegría_espiritual]]` | 1 | 16 |
| `[[maría]]` | 1 | 24 |

Huérfanos ya registrados que aumentan sus conteos (los de la tabla
principal se actualizarán en la re-auditoría integral):

| Wikilink | Conteo previo | Conteo actual | Nota |
|----------|---------------|---------------|------|
| `[[historia_de_la_iglesia]]` | 3 | 5 | Nuevo en resumen 16 |
| `[[imitación_de_cristo]]` | 2 | 4 | Nuevo en resumen 19 (ya en AvEsp §5.2, §8.35) |
| `[[padres]]` | 1 | 2 | Nuevo en resumen 29 |

## Sembrados por el procesamiento de Evangelization & Culture n.º 8 «Humor» (2026-08-22)

Al procesar la fuente EAC-8 (24 archivos) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/documentos/evangelization_and_culture_issue_8_humor.md`,
en los artículos nuevos ([[humor]], [[sátira]], [[humor_negro]],
[[criaturidad]]) y en las personas creadas:

| Wikilink | Referencias | Ubicación |
|----------|-------------|-----------|
| `[[ocio]]` | 1 | oscar_wilde (leisure como base de la cultura; Pieper) |
| `[[amor_sacrificial]]` | 1 | oscar_wilde (El príncipe feliz) |
| `[[cultura_de_la_cancelación]]` | 1 | evangelization_and_culture_issue_8_humor |
| `[[imaginación_creativa]]` | 1 | j_r_r_tolkien (Ordway) |
| `[[literatura_moderna]]` | 1 | j_r_r_tolkien |
| `[[mártires]]` | 1 | alfred_delp (testigos hasta el martirio) |

Huérfano ya registrado que aumenta su conteo:

| Wikilink | Conteo previo | Conteo actual | Nota |
|----------|---------------|---------------|------|
| `[[problema_del_mal]]` | 4 | 5 | Nuevo en viktor_frankl (EAC-8, archivo 15) |

## Sembrados por el procesamiento de Evangelization & Culture n.º 9 «Poetry» (2026-08-23)

Al procesar la fuente EAC-9 (22 archivos) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/documentos/evangelization_and_culture_issue_9_poetry.md`,
en los artículos nuevos ([[poesía]], [[mysterium_tremendum_et_fascinans]],
[[teología_negativa]], [[verdadero_y_falso_yo]], [[summum_bonum]],
[[memento_mori]]), las personas creadas ([[gerard_manley_hopkins]],
[[virgilio]], [[william_faulkner]], [[bob_dylan]],
[[santa_brígida_de_kildare]], [[vittoria_colonna]], [[jacques_maritain]])
y los resúmenes en `wiki/Resúmenes/Evangelization and culture - 9/`:

| Wikilink | Referencias | Ubicación |
|----------|-------------|-----------|
| `[[conversión_cristiana]]` | 3 | 17_the_journey_of_cory_mendenhall, summum_bonum, verdadero_y_falso_yo |
| `[[dana_gioia]]` ✅ resuelto 2026-08-23 | 1 | evangelization_and_culture_issue_9_poetry (persona: poeta, ex-presidente NEA) — artículo creado: `wiki/personas/dana_gioia.md` |
| `[[milagros_de_jesús]]` | 1 | 18_southern_sacramental__miracle («Miracle» de Heaney, Mc 2) |

Nota: ningún huérfano ya registrado aumenta su conteo con EAC-9. Los
huérfanos intencionales del índice de la fuente (`rudolf_otto`,
`etienne_gilson`, etc.) ya figuraban en el registro de procesamientos
previos o quedan cubiertos por artículos existentes.

Correcciones aplicadas durante la auditoría (evitaron huérfanos falsos):
`[[gloria_de_Dios]]` → `[[gloria_de_dios]]` (providencia_divina) y
`[[doctrina_social]]` → `[[doctrina_social_de_la_iglesia]]`
(evangelization_and_culture).

## Sembrados por el procesamiento de Evangelization & Culture n.º 10 «Freedom» (2026-08-23)

Al procesar la fuente EAC-10 (19 archivos) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/documentos/evangelization_and_culture_issue_10_freedom.md`,
en los artículos nuevos ([[dictadura_del_relativismo]], [[ocio_sagrado]],
[[libertad_de_prensa]]), las personas creadas ([[whittaker_chambers]],
[[alfred_hitchcock]], [[jane_austen]], [[john_stuart_mill]],
[[san_juan_maría_vianney]], [[santa_isabel_ana_seton]], [[romano_guardini]],
[[zena_hitz]]) y los resúmenes en `wiki/Resúmenes/Evangelization and culture - 10/`:

| Wikilink | Referencias | Ubicación |
|----------|-------------|-----------|
| `[[virtud_de_la_estudia]]` | 1 | 12_reading_to_see_the_fullness_of_things, lectura_espiritual (trabajo intelectual del alma) |
| `[[icono]]` | 2 | evangelization_and_culture_issue_10_freedom, 12_reading_to_see..., lectura_espiritual (Marion: el icono nos mira) |
| `[[duc_in_altum]]` | 1 | 15_the_journey_of_rachel_bulman, evangelization_and_culture_issue_10_freedom (echarse al agua) |
| `[[sello_de_la_confesion]]` | 2 | alfred_hitchcock, 04_hitchcocks_i_confess... (sello sacramental) |
| `[[santa_teresa_de_ávila]]` | 1 | 02_the_freedom_of_edith_stein__zena_hitz (conversión de Stein vía su autobiografía) |
| `[[vida_intelectual]]` | 1 | zena_hitz (Lost in Thought; aprendizaje interior) |
| `[[paternidad_divina]]` | 1 | 15_the_journey_of_rachel_bulman (padres primer rostro de Dios) |
| `[[oracion_poetica]]` | 1 | índice EAC-10 (poema «Daily Bread Adorned in Gold» de Becklo) |
| `[[revelación_progresiva]]` | 1 | 14_contours_of_the_great_story... (Ireneo: Dios educa a sus hijos) |
| `[[belleza_bondad_verdad]]` | 1 | 17_the_calling_of_catholic_media (anhelo trascendente en la crisis del alma) |
| `[[formación_en_la_fe]]` | 1 | índice EAC-10 (Clarence Thomas y Myers Anderson) |
| `[[ideología]]` | 2 | índice EAC-10, dictadura_del_relativismo (la Iglesia como anti-ideología) |

Nota: ningún huérfano ya registrado aumenta su conteo con EAC-10. Los
huérfanos intencionales del índice de la fuente (`libertad_de_los_hijos_de_dios`,
`testimonio_cristiano`, etc.) ya figuraban en el registro de procesamientos
previos o quedan cubiertos por artículos existentes ([[testimonio_cristiano]],
[[cine]], [[esperanza_cristiana]], [[cristo_rey]], [[amor_de_dios]]).

## Sembrados por el procesamiento de Evangelization & Culture n.º 11 «The Four Last Things» (2026-08-23)

Al procesar la fuente EAC-11 (24 archivos) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/documentos/evangelization_and_culture_issue_11_four_last_things.md`,
en los artículos nuevos ([[imanentización_del_escatón]], [[incurvatus_in_se]],
[[viático]], [[novísimos]] enriquecido), las personas creadas
([[san_nicolás_de_tolentino]], [[walker_percy]],
[[georg_wilhelm_friedrich_hegel]], [[charles_péguy]], [[henri_de_lubac]])
y los resúmenes en `wiki/Resúmenes/Evangelization and culture - 11/`:

| Wikilink | Referencias | Ubicación |
|----------|-------------|-----------|
| `[[benedictus_deus]]` | 3 | vision_beatifica, viático, índice EAC-11 (bula de Benedicto XII, 1336) |
| `[[santo_tomás_moro]]` | 2 | walker_percy, índice EAC-11 (antepasado ficticio del Dr. Tom More; «la tierra no tiene pena que el cielo no pueda curar») |
| `[[deificación]]` | 3 | viático, novísimos, cielo, juicio... (2 Pe 1,4; Atanasio) |
| `[[theosis]]` | 2 | vision_beatifica, henri_de_lubac (participación de la vida divina) |
| `[[causa_final]]` | 2 | DeClue resumen, índice EAC-11 (telos constitutivo de la naturaleza) |
| `[[gracia_y_naturaleza]]` | 1 | 16_last_things_first (gratia praesupponit naturam) |
| `[[Dios_todo_en_todos]]` | 1 | 17_recentering_christian_eschatology (1 Cor 15,28) |
| `[[esponsales_de_cristo_y_la_iglesia]]` | 1 | 17_recentering... (Mt 25; Ap 19,7-9; Pitre) |
| `[[cristo_viator_y_comprehensor]]` | 2 | vision_beatifica, 14_the_eucharist... (SmTh III q.15 a.10) |
| `[[eterno_retorno]]` | 1 | 11_science (Nietzsche, amor fati; de Lubac) |
| `[[los_hermanos_karamázov]]` | 1 | 11_science / índice (Gran Inquisidor) |
| `[[solo_Dios_basta]]` | 1 | 11_science (santa Teresa de Jesús) |
| `[[escatología_bíblica]]` | 1 | 11_science (Biblia: historia como drama hacia un punto) |
| `[[muerte_como_encuentro]]` | 1 | índice/12_art («no es la Muerte, es el buen Dios», Teresita) |
| `[[descartes]]` | 1 | walker_percy (separación cuerpo-mente; angelism-bestialism) |
| `[[dualismo_cuerpo_alma]]` | 2 | walker_percy, 07_stacks resumen |
| `[[utopía]]` | 2 | imanentización_del_escatón, 11_science (Kojève: la sombra de la utopía) |
| `[[orden_de_san_agustín]]` | 1 | san_nicolás_de_tolentino (agustinos de Tolentino) |
| `[[oración_por_los_difuntos]]` | 1 | san_nicolás_de_tolentino (sufragio como práctica cotidiana) |
| `[[media_vita_in_morte_sumus]]` | 2 | memento_mori, 23_peripheries (canto de completas) |
| `[[escala_de_jacob]]` | 2 | 22_soul resumen, cielo (fronteras porosas cielo-tierra) |
| `[[james_matthew_barrie]]` | 1 | 15_tolkien (Peter Pan; esquive de lo oscuro) |
| `[[peter_pan]]` | 1 | 15_tolkien («morir será una gran aventura»; Peterpantismo) |
| `[[george_macdonald]]` | 1 | 15_tolkien (*Lilith*; duelo por sus hijos) |
| `[[caída_de_númenor]]` | 1 | 15_tolkien (rebelión contra la mortalidad) |
| `[[identidad_en_cristo]]` | 1 | 03_word_from_institute resumen (primer principio WoF) |
| `[[vocación_del_artista]]` | 1 | 09_stevens (Carta a los artistas de JPII) |
| `[[bautismo_con_fuego]]` | 1 | 09_stevens (Mt 3,11; lava bautismal) |
| `[[fin_del_mundo]]` | 1 | 23_peripheries (Moody Lizzie; doomsday-ism) |
| `[[word_on_fire]]` | 2 | masthead resumen, 19_bible resumen (ministerio editor) |
| `[[medicina_y_fe]]` | 2 | 20_ken_may resumen, índice (curación como arte guiado por el Espíritu) |
| `[[método_histórico_crítico]]` | 1 | 20_ken_may resumen (limitaciones que despiertan la fe intelectual) |
| `[[imaginación]]` | 2 | 15_tolkien resumen + preexistente en resúmenes TPCr/Youth and Chastity (facultad de dar sentido) |
| `[[caos_y_orden]]` | 1 | 21_chaos_magick resumen (orden ordinario vs caos ritual) |
| `[[presencia_de_Dios]]` | 1 | 24_meditatio resumen (Dios camina entre nosotros, Hollas) |
| `[[escasez_y_abundancia]]` | 1 | 08_film resumen (anti-cristiana sobreestimación de la escasez; agua de la roca) |

Nota: ningún huérfano ya registrado aumenta su conteo con EAC-11. Las
variantes fueron corregidas antes del registro: `[[justicia_de_Dios]]` →
`[[justicia_de_dios]]`, `[[nueva_jerusalen]]` → `[[nueva_jerusalen]]`,
`[[reino_de_Dios]]` → `[[reino_de_dios]]`, `[[maría_madre_de_dios]]` →
`[[madre_de_dios]]`, `[[cs_lewis]]` → `[[c_s_lewis]]`, `[[arte_sagrado]]` →
`[[arte_sacro]]`, `[[regla_de_san_benito]]` → `[[la_regla_de_san_benito]]`,
`[[alma_y_cuerpo]]` → `[[dualismo_cuerpo_alma]]`.

## Resueltos por lote 1 de alta densidad (2026-08-23)

Cobertura de huérfanos por lotes, de mayor a menor número de referencias
(lotes de 5). Lote 1 crea los cinco artículos más referenciados:

| Wikilink | Referencias | Artículo creado |
|----------|-------------|-----------------|
| `[[silencio_interior]]` | 18 | `wiki/conceptos/silencio_interior.md` (fuente principal: AvEsp) |
| `[[conexión]]` | 13 | `wiki/conceptos/conexión.md` (Brown, *Los dones de la imperfección*) |
| `[[coraje]]` | 11 | `wiki/conceptos/coraje.md` (Brown; afín a la fortaleza) |
| `[[razón_instrumental]]` | 11 | `wiki/conceptos/razón_instrumental.md` (Weizenbaum, cap. 13) |
| `[[valía_personal]]` | 10 | `wiki/conceptos/valía_personal.md` (Brown, cap. 5; convergente con la dignidad humana) |

La tabla de resultados se regeneró con el detector (2026-08-23): total
1817 huérfanos con conteos actualizados. Los artículos nuevos enlazan a
huérfanos ya registrados ([[pertenencia]], [[autenticidad]]) como forward
references — no siembran duplicados.

## Resueltos por lote 2 de alta densidad (2026-08-23)

| Wikilink | Referencias | Resolución |
|----------|-------------|------------|
| `[[noche_oscura_del_alma]]` | 9 | Retarget a `[[noche_oscura]]` (artículo canónico preexistente; 5 archivos corregidos) |
| `[[reinterpretación_tipológica]]` | 8 | Nuevo: `wiki/conceptos/reinterpretación_tipológica.md` (EcC7: Hahn, Petrilak) |
| `[[pobreza_espiritual]]` | 8 | Retarget a `[[pobreza_de_espíritu]]` + sección nueva «Según San Juan de la Cruz (AvEsp)» en el canónico |
| `[[autenticidad]]` | 8 | Nuevo: `wiki/conceptos/autenticidad.md` (Brown, Hito 1) |
| `[[lenguaje]]` | 6 | Nuevo: `wiki/conceptos/lenguaje.md` (Weizenbaum caps. 8/10; Orwell) |

Nota metodológica: antes de crear artículo se verifica si el huérfano es
variante de un nombre canónico existente (skill wiki-links); si lo es, se
retargetean los enlaces y se enriquece el canónico con las fuentes que
habían motivado la variante.

## Resueltos por lote 3 de alta densidad (2026-08-23)

| Wikilink | Referencias | Resolución |
|----------|-------------|------------|
| `[[pertenencia]]` | 9 | Nuevo: `wiki/conceptos/pertenencia.md` (Brown cap. 5 + TdC n. 33) |
| `[[castigo]]` | 6 | Nuevo: `wiki/conceptos/castigo.md` (sentido pedagógico; Pinocchio) |
| `[[problema_del_mal]]` | 7 | Nuevo: `wiki/conceptos/problema_del_mal.md` (Konner, Frankl, EAC-8) |
| `[[adulterio_en_el_corazón]]` | 5 | Nuevo: `wiki/conceptos/adulterio_en_el_corazón.md` (TdC nn. 40-43; Catequesis matrimonio) |
| `[[comunicación_y_transparencia]]` | 5 | Nuevo: `wiki/Espiritualidad_LC-wiki/comunicación_y_transparencia.md` (Concepto LC; Proteger y sanar) |

Nota: `[[pobreza_espiritual]]` y `[[noche_oscura_del_alma]]` fueron
retargeteados en el lote 2; los enlaces de los resúmenes de Avisos
espirituales ahora apuntan a [[pobreza_de_espíritu]], enriquecido con la
sección de San Juan de la Cruz.

## Resueltos por lote 4 de alta densidad (2026-08-23)

| Wikilink | Referencias | Resolución |
|----------|-------------|------------|
| `[[cristo_cabeza_de_la_iglesia]]` | 5 | Retarget a `[[cabeza_de_la_iglesia]]` (artículo canónico preexistente; 5 archivos) |
| `[[dicha]]` | 5 | Nuevo: `wiki/conceptos/dicha.md` (Brown, Hito 4; vs felicidad) |
| `[[espiritualización]]` | 5 | Nuevo: `wiki/conceptos/espiritualización.md` (TdC nn. 66-67) |
| `[[historia_de_la_iglesia]]` | 5 | Nuevo: `wiki/conceptos/historia_de_la_iglesia.md` (JvC + marco eclesial) |
| `[[moralidad_secular]]` | 5 | Nuevo: `wiki/conceptos/moralidad_secular.md` (Konner cap. XIV) |

## Resueltos por lote 5 de alta densidad (2026-08-23)

| Wikilink | Referencias | Resolución |
|----------|-------------|------------|
| `[[prescripción_acción_penal]]` | 5 | Retarget a `[[prescripción_de_la_acción_criminal]]` (artículo canónico preexistente) |
| `[[ocio]]` | 5 | Nuevo: `wiki/conceptos/ocio.md` (Pinocchio + Wilde/EAC-8) |
| `[[recta_razón]]` | 5 | Nuevo: `wiki/conceptos/recta_razón.md` (Ele_Xto_Stos Cap. VII + TPCr) |
| `[[significado_nupcial_del_cuerpo]]` | 5 | Nuevo: `wiki/conceptos/significado_nupcial_del_cuerpo.md` (TdC nn. 13-40) |
| `[[antropología]]` | 4 | Nuevo: `wiki/conceptos/antropología.md` (Weizenbaum + irreductibilidad de la persona) |

Nota adicional del lote 5: se corrigió también `[[fiesta]]` → `[[fiestas]]`
en `reposo.md` (variante no registrada detectada al enlazar).

## Resueltos por lote 1 de cobertura de huérfanos de mayor densidad (2026-09-03)

Primer lote de cobertura sistemática de huérfanos, ordenados por número de
referencias (de mayor a menor). Se resolvieron 15 huérfanos: 6 con artículo
nuevo y 9 con retarget a artículo canónico existente.

| Wikilink | Referencias | Resolución |
|----------|-------------|------------|
| `[[donacion_mutua]]` | 6 | Nuevo: `wiki/conceptos/donacion_mutua.md` (TdC qq. 17, 32-33; FC §20; CEC §1646, §2370) |
| `[[juego]]` | 5 | Nuevo: `wiki/conceptos/juego.md` (SmTh II-II Q168; TPCr eutrapelia; EAC-17 Brown; JvC; CVV) |
| `[[escritura_sagrada]]` | 4 | Retarget a `[[sagrada_escritura]]` (artículo canónico) |
| `[[espiritualidad_del_cuerpo]]` | 4 | Nuevo: `wiki/conceptos/espiritualidad_del_cuerpo.md` (TdC qq. 6, 59, 69) |
| `[[evolucion]]` | 4 | Nuevo: `wiki/conceptos/evolución.md` (CEC; Humani Generis; Pascendi; Benedicto XVI; VocTeoBib) |
| `[[fe_vs_razon]]` | 4 | Retarget a `[[fe_y_razón]]` (artículo canónico preexistente) |
| `[[felicidad]]` | 4 | Retarget a `[[felicidad_humana]]` (artículo canónico) |
| `[[idolo]]` | 4 | Retarget a `[[idolatría]]` (artículo canónico) |
| `[[imaginacion]]` | 4 | Retarget a `[[imaginación]]` (artículo canónico; creado 2026-08-24) |
| `[[indulgencia]]` | 4 | Retarget a `[[indulgencias]]` (artículo canónico) |
| `[[infallibilidad]]` | 4 | Retarget a `[[infalibilidad]]` (artículo canónico) |
| `[[maria]]` | 4 | Nuevo: `wiki/conceptos/maría.md` (hub mariano que remite a [[virgen_maría]], [[madre_de_dios]], dogmas marianos) |
| `[[mirada]]` | 4 | Nuevo: `wiki/conceptos/mirada.md` (TdC qq. 39-43, 13; VS; TPCr) |
| `[[potencia_apetitiva_y_cognoscitiva]]` | 4 | Retarget a `[[potencias_del_alma]]` (artículo canónico) |
| `[[purgativa]]` | 4 | Retarget a `[[vía_purgativa]]` (artículo canónico) |

**Nota:** los 6 artículos nuevos sembraron wikilinks a artículos ya existentes
(relaciones doctrinales y «Ver también»), por lo que este lote no introduce
huérfanos nuevos verificables; solo se corrigieron las variantes indicadas.

## Sembrados por el procesamiento de Evangelization & Culture n.º 2 «Economics» (2026-08-24)

Al procesar la fuente EAC-2 (21 archivos) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/documentos/evangelization_and_culture_issue_2_economics.md`,
en los artículos nuevos ([[distributismo]], [[scientismo]]) y las personas
creadas ([[dorothy_day]], [[pier_giorgio_frassati]]):

| Wikilink | Referencias | Ubicación |
|----------|-------------|-----------|
| `[[movimiento_obrero_católico]]` | 2 | dorothy_day, distributismo (Catholic Worker Movement, Day + Maurin, 1933) |
| `[[pobreza_voluntaria]]` | 1 | dorothy_day (pobreza voluntaria vs. destitución; «ascetismo saludable») |
| `[[peter_maurin]]` | 1 | dorothy_day (cofundador del Catholic Worker; muere en 1949, aniversario de la Rerum Novarum) |
| `[[sociedad_de_san_vicente_de_paúl]]` | 1 | pier_giorgio_frassati (Sociedad de San Vicente de Paúl; Frassati miembro y fundador de sede parroquial) |

Nota: `[[alma_humana]]` (huérfano preexistente, 2→3 referencias) recibe una
referencia nueva desde scientismo. Ningún otro huérfano ya registrado
aumenta su conteo con EAC-2.

## Resueltos por el procesamiento de Evangelization & Culture n.º 1 «Creativity» (2026-08-24)

El procesamiento conceptual de EAC-1 (24 archivos) resolvió los siguientes
huérfanos ya registrados mediante la creación de artículos nuevos:

| Wikilink | Referencias previas | Resolución |
|----------|---------------------|------------|
| `[[creatividad]]` | 3 | Nuevo: `wiki/conceptos/creatividad.md` (Kaczor, Ramelow OP, Greenwalt, Scalia, Nelson, Barron) |
| `[[imaginacion]]` / `[[imaginación]]` | 4 + 2 | Nuevo: `wiki/conceptos/imaginación.md` (Guite: Shakespeare, Lewis, Encarnación como *poesis* divina; Scalia: imaginación católica) |
| `[[nihilismo]]` | 2 | Nuevo: `wiki/conceptos/nihilismo.md` (O'Connor «hillbilly Thomist»; *Death to the World*; Solzhenitsyn/Miłosz/Steiner) |

Además se creó la persona `wiki/personas/fra_angelico.md` (beato Juan de
Fiesole, patrono de los artistas) y se enriquecieron [[belleza]], [[arte]],
[[vía_de_la_belleza]], [[imagen_de_Dios]], [[encarnación]],
[[pecado_original]], [[soberbia]], [[evangelización_de_la_cultura]] y
Flannery O'Connor con secciones EAC-1.

Nota: el procesamiento de EAC-1 **no siembra huérfanos nuevos** (verificado
con el detector tras el procesamiento); todos los wikilinks introducidos
resuelven contra artículos existentes o los creados en este lote.
La variante residual `[[imaginacion_creativa]]` (Tolkien/Ordway) queda como
huérfano distinto, pendiente de retarget o artículo propio.

Nota general sobre conteos: la tabla regenerada con el detector arroja
1797 huérfanos únicos (2026-08-24), neto +1 respecto del registro anterior
(1796): los 3 resueltos por EAC-1 quedan compensados por variantes menores
detectadas fuera de este procesamiento; revisar en próxima auditoría integral.

## Sembrados por el completado de JvC-Rel (Formación religiosa de jóvenes, 2026-08-24)

El procesamiento conceptual completo de la fuente (74 filas del índice,
archivos 02-45) siembra dos huérfanos nuevos, como forward references que
documentan dónde reside ya su contenido:

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[educación_de_la_afectividad]]` | 1 | Contenido en `wiki/conceptos/castidad.md` y `wiki/conceptos/educación_a_la_castidad.md` (JvC-Rel, archivo 12: educación de sentimientos e imaginación); candidato a artículo propio |
| `[[fervor_misionero]]` | 1 | Referido desde el nuevo `wiki/conceptos/fervor_espiritual.md`; sinónimo próximo de [[alegría_de_evangelizar]] |

Huérfanos ya registrados cuyos enlaces se refuerzan con esta fuente:
[[santidad_de_vida]], [[imitación_de_cristo]]. Los wikilinks del índice
raw ([[apostolado_laical]], [[autoridad_evangélica]], [[laicado_apostólico]],
[[enseñanza_religiosa]], [[desarrollo_humano]], [[educación_en_internado]],
[[educación_gradual]], [[perfección_moral]]) no generan huérfanos nuevos
(residen solo en raw/, fuera del escaneo); su contenido está incorporado
en [[dirección_espiritual]], [[formación_cristiana]], [[seminario]],
[[catequesis]], [[adolescencia]] y [[educación]] respectivamente.

## Sembrados por los resúmenes de Catholicism (Word on Fire, 2026-08-25)

La generación de los 10 resúmenes por lección siembra seis huérfanos
nuevos (forward references que documentan dónde reside su contenido):

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[teotocos]]` | 1 | Contenido en `wiki/Resúmenes/Catholicism-Word_on_Fire/04_lección_4_la_solitaria_presunción.md` (Éfeso 431); candidato a artículo propio en mariología |
| `[[sacrificio_expiatorio]]` | 1 | Contenido en el resumen 04 (Girard: chivo expiatorio vs Cristo víctima); relacionado con [[sacrificio]] y [[cruz]] |
| `[[marcas_de_la_iglesia]]` | 1 | Contenido en el resumen 06 (una, santa, católica, apostólica); candidato a artículo propio eclesiológico |
| `[[caminito]]` | 2 | Contenido en el resumen 08 (niñez espiritual de Santa Teresita); candidato a artículo propio |
| `[[castillo_interior]]` | 2 | Contenido en el resumen 09 (Teresa de Ávila); candidato a artículo propio |
| `[[desarrollo_de_la_doctrina]]` | 1 | Contenido en el resumen 06 (Newman); candidato a artículo propio |

## Sembrados por los resúmenes de Colaciones I — Juan Casiano (2026-08-25)

La generación de los 12 resúmenes siembra trece huérfanos nuevos
(forward references que documentan dónde reside su contenido). Los
wikilinks [[casiano]], [[san_antonio_abad]] y los conceptos principales
([[fin_ultimo_del_monje]], [[pureza_del_corazon]], [[tres_renuncias]],
[[ocho_vicios_capitales]], [[discreción]], [[movilidad_del_alma]]) ya
resuelven a artículos existentes.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[yermo_de_escete]]` | 1 | Contexto en todos los resúmenes de Colaciones I; candidato a artículo propio |
| `[[oracion_continua]]` | 2 | Contenido en resúmenes IX-X de Colaciones I; núcleo de la doctrina casianense |
| `[[especies_de_oracion]]` | 1 | Resumen IX: las cuatro especies de 1 Tim 2,1 |
| `[[compuncion]]` | 1 | Resumen IX; relacionado con [[compuncion_del_corazon]] y [[espiritu_de_compuncion]] ya registrados |
| `[[formula_de_oracion]]` | 1 | Resumen X: el versículo «Deus in adiutorium» |
| `[[recuerdo_continuo_de_dios]]` | 1 | Resumen X |
| `[[herejia_antropomorfita]]` | 1 | Resumen X (Serapión) |
| `[[marta_y_maria]]` | 1 | Resumen I (Lc 10, vida activa vs contemplativa) |
| `[[centurion_espiritual]]` | 1 | Resumen VII (Mt 8,9) |
| `[[armas_espirituales]]` | 1 | Resumen VII (Ef 6) |
| `[[ambidextros]]` | 1 | Resumen VI (Job, José; 2 Cor 6,7) |
| `[[caida_de_lucifer]]` | 1 | Resumen VIII (Ez 28, Is 14) |
| `[[hijos_de_set]]` | 1 | Resumen VIII (Gén 6 interpretado) |

## Sembrados por la consulta «Predicación: la fe que transforma lo imposible» (2026-08-25)

La nota de consulta `wiki/notas/consultas/predicación_la_fe_que_transforma_lo_imposible.md`
siembra un huérfano intencional como forward reference al pasaje de referencia.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[curación_del_hijo_del_funcionario_real]]` | 1 | Nota de consulta (Jn 4,46-54); candidato a artículo propio sobre el segundo signo de Cana |

## Sembrados por los resúmenes del Concilio Vaticano II (2026-08-27)

La generación de los 16 resúmenes de los documentos del Concilio sembró 34
huérfanos (forward references). Al completar el procesamiento de los 16
documentos conciliares (lotes 1-16 de `progreso/ConcVatII_progress.md`) todos
quedaron resueltos o retargeteados (ver lista al final de esta sección).

Resueltos con artículo propio (concepto o documento): `[[actividad_misionera]]`, `[[acto_de_fe]]`, `[[adaptación_cultural]]`, `[[adaptación_litúrgica]]`, `[[búsqueda_de_la_verdad]]`, `[[consejo_pastoral]]`, `[[cristo_hombre_nuevo]]`, `[[cumbre_y_fuente]]`, `[[derecho_a_la_educación]]`, `[[derecho_a_la_información]]`, `[[diálogo_iglesia_mundo]]`, `[[educación_religiosa]]`, `[[hinduismo]]`, `[[inmunidad_de_coacción]]`, `[[ley_divina_eterna]]`, `[[liturgia_celestial]]`, `[[matrimonio_y_familia]]`, `[[matrimonios_mixtos]]`, `[[misterio_de_la_iglesia]]`, `[[necesidad_de_la_iglesia_para_la_salvación]]`, `[[orden_público]]`, `[[paz_y_guerra]]`, `[[pedagogía_divina]]`, `[[presencia_de_cristo_en_la_liturgia]]`, `[[ritos_orientales]]`, `[[sínodo_episcopal]]`, `[[tradición_apostólica]]`, `[[universidades_católicas]]`.

Variantes retargeteadas a su artículo canónico: `[[institutos_seculares]]` → [[instituto_secular]], `[[espiritualidad_laical]]` → [[espiritualidad_seglar]], `[[religiones_no_cristianas]]` → [[religiones]], `[[sacramento_universal_de_salvación]]` → [[iglesia_como_sacramento_universal_de_salvación]], `[[conversión_del_corazón]]` → [[conversión]].

Nota (Lote 16, PO): el índice raw enlazaba `[[fraternidad_sacerdotal]]`; el artículo canónico es [[fraternidad_presbiteral]], al que se corrigió el enlace (el término se enriqueció con PO 8).

## Sembrados por los resúmenes de Historia de la Iglesia (2026-08-27)

La generación de los 41 resúmenes de la *Historia de la Iglesia* de
P. Antonio Rivero L.C. siembra 57 huérfanos nuevos (forward references
que documentan dónde reside su contenido).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[absolutismo]]` | 1 | Resumen 34; absolutismo regio en la Edad Moderna |
| `[[absolutismo_regalismo_galicanismo_galileo_américa_cristiana]]` | 1 | Cabecera del siglo XVII (resumen 33) |
| `[[brígida_de_suecia]]` | 1 | Resumen 28; mística del siglo XIV, santa |
| `[[catalina_de_siena]]` | 1 | Resumen 28; mística y doctora de la Iglesia |
| `[[cisma_de_acacio]]` | 1 | Resumen 10; cisma del siglo V |
| `[[cisma_de_oriente_avión]]` | 1 | Cabecera del siglo XIV (resumen 27) |
| `[[cister]]` | 1 | Resumen 24; orden cisterciense |
| `[[concilio_de_constantinopla]]` | 1 | Resumen 08; II Concilio Ecuménico |
| `[[concilio_de_jerusalén]]` | 1 | Resumen 02; concilio apostólico |
| `[[concordato_de_1801]]` | 1 | Resumen 39; Napoleón y la Santa Sede |
| `[[cristiandad]]` | 1 | Resumen 14; ideal de la Edad Media |
| `[[cruzadas_císter_escolástica]]` | 1 | Cabecera del siglo XII (resumen 23) |
| `[[deísmo]]` | 1 | Resumen 37; racionalismo religioso del s. XVIII |
| `[[descubrimiento_de_américa]]` | 1 | Resumen 30; 1492 |
| `[[encomienda]]` | 1 | Resumen 30; institución colonial americana |
| `[[era_constantiniana]]` | 1 | Resumen 08; Constantino y la libertad de la Iglesia |
| `[[erasmo_de_rotterdam]]` | 1 | Resumen 32; humanista cristiano del Renacimiento |
| `[[evangelización_de_américa]]` | 1 | Resumen 30; primera evangelización del Nuevo Mundo |
| `[[galileo_galilei]]` | 1 | Resumen 34; el caso Galileo |
| `[[gregorio_vii]]` | 1 | Resumen 22; reforma gregoriana |
| `[[ilustración]]` | 1 | Resumen 35; filosofía del siglo XVIII |
| `[[imperio_bizantino]]` | 1 | Resumen 16; Constantinopla |
| `[[inocencio_iii_órdenes_mendicantes_inquisición_universidades]]` | 1 | Cabecera del siglo XIII (resumen 25) |
| `[[josefismo]]` | 1 | Resumen 35/37; regalismo austríaco del s. XVIII |
| `[[juana_de_arco]]` | 1 | Resumen 28; heroína y santa del s. XV |
| `[[justificación_por_la_fe]]` | 1 | Resumen 32; doctrina de la Reforma protestante |
| `[[leyenda_negra]]` | 1 | Resumen 30; polémica anti-hispánica |
| `[[martín_lutero]]` | 1 | Resumen 32; iniciador de la Reforma |
| `[[marxismo]]` | 1 | Resumen 39; ideología del s. XIX (mov. obrero) |
| `[[napoleón_bonaparte]]` | 1 | Resumen 39; emperador francés |
| `[[nazismo_alemán]]` | 1 | Resumen 40; totalitarismo del s. XX |
| `[[píos_x]]` | 1 | Resumen 40; papa de la crisis modernista (nota: nombre con tilde inusual, revisar normalización) |
| `[[pío_vii]]` | 1 | Resumen 39; papa de Napoleón |
| `[[reducciones_del_paraguay]]` | 1 | Resumen 34; misiones jesuíticas guaraníes |
| `[[reforma_de_lutero_y_reforma_católica_trento_jesuitas]]` | 1 | Cabecera del siglo XVI (resumen 31) |
| `[[regla_de_san_benito]]` | 1 | Resumen 12; monacato occidental |
| `[[renacimiento_descubrimiento_conquista_y_evangelización_de_américa]]` | 1 | Cabecera del siglo XV (resumen 29) |
| `[[revolución_francesa]]` | 1 | Resumen 35/37; 1789 |
| `[[revolución_industrial]]` | 1 | Resumen 39; s. XIX |
| `[[revolución_rusa]]` | 1 | Resumen 40; 1917, comunismo |
| `[[san_basilio]]` | 1 | Resumen 08; Padre capadocio |
| `[[san_bernardo_de_claraval]]` | 1 | Resumen 24; místico del Císter |
| `[[san_domingo_de_guzmán]]` | 1 | Resumen 26; fundador de los Dominicos |
| `[[san_gregorio_de_nisa]]` | 1 | Resumen 08; Padre capadocio |
| `[[san_ignacio_de_antioquía]]` | 1 | Resumen 04; mártir del siglo I/II |
| `[[san_juan_bautista_de_la_salle]]` | 1 | Resumen 34; educación cristiana popular |
| `[[san_pedro_claver]]` | 1 | Resumen 34; apóstol de los esclavos |
| `[[san_rosa_de_lima]]` | 1 | Resumen 34; santa peruana, patrona de América |
| `[[santa_teresa_de_ávila]]` | 1 | Resumen 32; doctora de la Iglesia, mística |
| `[[san_vicente_de_paúl]]` | 1 | Resumen 34; caridad y formación sacerdotal |
| `[[supresión_de_la_compañía_de_jesús]]` | 1 | Resumen 37; supresión de la orden en 1773 |
| `[[teocracia]]` | 1 | Resumen 28; aspiración medieval del poder temporal |
| `[[teología_de_la_liberación]]` | 1 | Resumen 40; corriente teológica del s. XX |
| `[[tomás_de_kempis]]` | 1 | Resumen 28; autor de la Imitación de Cristo |
| `[[unam_sanctam]]` | 1 | Resumen 30; bula de Bonifacio VIII (1302) |
| `[[virgen_de_guadalupe]]` | 1 | Resumen 32; patrona de América |
| `[[voltaire]]` | 1 | Resumen 37; filósofo de la Ilustración |

## Sembrados por los resúmenes de Iluminados por una gloria oculta (Ejercicios Espirituales 2026 a la Curia Romana, 2026-08-27)

La generación de los 14 resúmenes de los Ejercicios Espirituales de
Cuaresma de 2026 (Mons. Erik Varden) siembra 3 huérfanos nuevos.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[ángeles_de_la_guarda]]` | 1 | Resumen 09 (cap. 8 Los Ángeles de Dios); custodios de la santidad |
| `[[cistercienses]]` | 1 | Resumen 03 (cap. 2 Bernardo el Idealista); movimiento cisterciense del siglo XII |
| `[[san_juan_xxiii]]` | 1 | Resumen 12 (cap. 11 Comunicar Esperanza); apertura del Concilio Vaticano II (1962) |

## Sembrados por los resúmenes de La Regla de San Benito (2026-08-27)

La generación de los 74 resúmenes de la Regla de San Benito de Nursia
(prólogo + 73 capítulos, edición bilingüe BAC) siembra 3 huérfanos nuevos
(`superior` ya constaba en la tabla global).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[anacoreta]]` | 1 | Cap. 1 (¿clases de monjes): eremitas que tras años en el cenobio pasan a la soledad |
| `[[portero]]` | 1 | Cap. 66 (los porteros del monasterio): monje prudente que recibe a los huéspedes y pobres |
| `[[superior]]` | 1 | Cap. 40 (la medida de la bebida): el superior puede aumentar la ración según la necesidad (ya en tabla global) |

## Sembrados por los resúmenes de La vocación explicada (Juan Pablo II, 2026-08-27)

La generación de los 18 resúmenes de la catequesis *La vocación explicada*
(juan Pablo II, audiencias generales 1978) siembra 3 huérfanos nuevos
(`maría` ya constaba en la tabla global; hay artículo `virgen_maría`).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[coherencia]]` | 1 | Resumen 09 (dificultades para la vocación): firmeza cristiana frente al ambiente contrario; toda época exige «coherencia» |
| `[[maría]]` | 1 | Resumen 18 (el ejemplo de María): Madre y Maestra, modelo de disponibilidad; su «sí» hizo posible la Navidad (ya en tabla global; artículo `virgen_maría`) |
| `[[vocación_matrimonial]]` | 3 | Resúmenes 03 (sumario), 06 (entrega total), 15 (vocación matrimonial): el matrimonio como vocación al amor, la familia y la santidad; defensa de la vida y la indisolubilidad |

## Sembrados por los resúmenes de Ley_protección_menores (Legge N. CCXCVII, 2026-08-27)

La generación de los 16 resúmenes de la Ley N. CCXCVII del Estado de la
Ciudad del Vaticano sobre la protección de los menores y de las personas
vulnerables (29.03.2019) siembra 9 huérfanos nuevos.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[obligación_de_denuncia]]` | 1 | Art. 3 (denuncia): obligación de denunciar los delitos contra menores y personas vulnerables |
| `[[derechos_de_la_víctima]]` | 2 | Art. 4 (medidas generales): derechos de la víctima y su defensa durante el procedimiento |
| `[[audición_del_menor]]` | 2 | Art. 5 (audición): escucha del menor con asistencia psicológica; videodeposición como prueba |
| `[[investigación_prioritaria]]` | 1 | Art. 6 (investigación): carácter prioritario y medidas cautelares |
| `[[juicio_a_puerta_cerrada]]` | 1 | Art. 7 (juicio): proceso a puerta cerrada y videoconferencia para declarar |
| `[[servicio_de_acompañamiento]]` | 3 | Arts. 8-9: servicio de acompañamiento y asistencia a las víctimas |
| `[[asistencia_a_víctimas]]` | 2 | Arts. 8-9: asistencia médica, social y psicológica a las víctimas |
| `[[formación_prevención_abusos]]` | 1 | Art. 10 (formación): formación en identificación y prevención de abusos |
| `[[verificación_idoneidad_personal]]` | 1 | Art. 11 (selección): verificación de idoneidad del personal que trabaja con menores |

## Sembrados por los resúmenes del Viaje Apostólico de León XIV a España (2026-08-28)

La generación de los 23 resúmenes del Viaje Apostólico del Papa León XIV a
España (6-12 junio 2026) siembra los siguientes huérfanos nuevos (conceptos
sin artículo propio). Nota: varios enlaces con display text (p. ej.
`[[escuela_de_salamanca|Escuela de Salamanca]]`) apuntan a artículos ya
existentes (como `wiki/conceptos/escuela_de_salamanca.md`), por lo que no se
listan aquí.

| Wikilink | Contenido actual / artículo futuro |
|----------|-------------------------------------|
| `[[migración_e_integración]]` | Acogida e integración de migrantes (Arguineguín, Las Raíces, La Laguna): integración como camino recíproco |
| `[[amistad_con_cristo]]` | Realidades de caridad: ser cristiano como gracia y amistad con Jesús |
| `[[carta_a_diogneto]]` | Vigilia con jóvenes: «el alma en el cuerpo» (Diogneto 6) |
| `[[ignacio_de_loyola]]` | Encuentro con Autoridades: discernimiento ignaciano, preferir la paz a las armas |
| `[[santo_tomás_de_villanueva]]` | Vigilia con jóvenes: santos referentes de la Iglesia en España y América |
| `[[santo_toribio_de_mogrovejo]]` | Vigilia con jóvenes: santos referentes de la Iglesia en España y América |

## Sembrados por el resumen del Motu Proprio sobre protección de menores (2026-08-28)

El resumen consolidado del Motu Proprio *Sulla protezione dei minori e delle
persone vulnerabili* (Francisco, 26-III-2019) siembra 2 huérfanos nuevos.
Nota: `[[obligación_de_denuncia]]` y `[[derechos_de_la_víctima]]` ya estaban
registrados (sección de la Ley N. CCXCVII); `[[sigilo_sacramental]]` y
`[[justicia]]` tienen artículo propio.

| Wikilink | Contenido actual / artículo futuro |
|----------|-------------------------------------|
| `[[protección_de_los_menores]]` | Tutela de los menores y personas vulnerables como parte del mensaje evangélico (Mt 18,5) |
| `[[prevención_de_abusos]]` | Formación del personal y verificación de idoneidad para prevenir y contrastar abusos |

## Sembrados por los resúmenes de Lineas_guia_Protección_menores (2026-08-29)

La generación de los 11 resúmenes de las *Linee guida per la protezione dei
minori e delle persone vulnerabili* del Vicariato de la Ciudad del Vaticano
(29.03.2019) siembra 24 huérfanos nuevos. Los conceptos
`[[verificación_idoneidad_personal]]`, `[[formación_prevención_abusos]]`,
`[[derechos_de_la_víctima]]`, `[[asistencia_a_víctimas]]`,
`[[obligación_de_denuncia]]` y `[[prevención_de_abusos]]` ya estaban
registrados (Ley N. CCXCVII / Motu Proprio) y ven reforzadas sus
referencias; `[[acompañamiento_de_víctimas]]` tiene artículo propio.

| Wikilink | Contenido actual / artículo futuro |
|----------|-------------------------------------|
| `[[información_a_colaboradores]]` | Secc. C.3: información a los colaboradores ocasionales sobre comportamientos en la interacción con menores |
| `[[prudencia_en_relación_con_menores]]` | Secc. D.1: prudencia y respeto al relacionarse con los menores |
| `[[visibilidad_obligatoria_operadores]]` | Secc. D.1: ser siempre visibles cuando están en presencia de menores |
| `[[tutela_de_la_imagen_privada]]` | Secc. D.1 y F.11: respeto de la esfera de reserva, la imagen y la confidencialidad |
| `[[información_a_padres_tutores]]` | Secc. D.1 y E.1: información a padres o tutores de las actividades propuestas |
| `[[prudencia_en_comunicación_digital]]` | Secc. D.1: prudencia en la comunicación telefónica y en redes sociales |
| `[[prohibición_de_castigos_corporales]]` | Secc. D.2: prohibición severa de todo castigo corporal |
| `[[prohibición_relación_preferencial_menor]]` | Secc. D.2: prohibición de relación preferencial con un solo menor |
| `[[prohibición_pedir_secreto_al_menor]]` | Secc. D.2: prohibición de pedir a un menor mantener un secreto |
| `[[prohibición_regalos_discriminatorios]]` | Secc. D.2: prohibición de hacer regalos discriminando al resto del grupo |
| `[[consentimiento_escrito_fotos_videos]]` | Secc. D.2 y E.2: consentimiento escrito para fotografiar o filmar |
| `[[prohibición_publicar_imágenes_menores]]` | Secc. D.2: prohibición de publicar imágenes reconocibles sin consentimiento |
| `[[espacios_seguros_para_menores]]` | Secc. D.3: locales adecuados y no ocultos a la vista ni sin control |
| `[[atención_a_bullying_entre_menores]]` | Secc. D.4: afrontar prontamente el bullying entre menores, informando a padres o tutores |
| `[[consentimiento_escrito_padres]]` | Secc. E.1: consentimiento escrito indispensable para la participación de los menores |
| `[[custodia_de_datos_sensibles]]` | Secc. E.3: conservación cuidadosa de las autorizaciones con datos sensibles |
| `[[formalización_por_escrito_denuncia]]` | Secc. F.4: formalización escrita de la señalación para el promotor de justicia |
| `[[comunicación_a_ordinario]]` | Secc. F.5: comunicación al Ordinario propio o Superior Mayor si el autor es clérigo o consagrado |
| `[[separación_del_presunto_autor]]` | Secc. F.6: alejamiento del presunto autor de las actividades pastorales |
| `[[colaboración_con_autoridades_civiles]]` | Secc. F.8 y F.10: indagación previa sin perjuicio de las investigaciones civiles |
| `[[rehabilitación_de_culpables]]` | Secc. F.15: remoción de culpables con apoyo para la rehabilitación psicológica, espiritual y la reinserción |
| `[[coordinación_prevención_abusos]]` | Secc. B: coordinación de las actividades de prevención y formación por el Referente |
| `[[operadores_pastorales]]` | Secc. A: destinatarios de las líneas guía; secc. C: selección, formación y actuación |
| `[[persona_vulnerable]]` | Secc. A: equiparación de las personas vulnerables a los menores |

## Sembrados por los resúmenes de Normae de delictis gravioribus (2026-08-29)

La generación de los 47 resúmenes de las *Normae de delictis gravioribus*
(reforma 2010, Benedicto XVI) siembra 36 huérfanos nuevos. Refuerzan
huérfanos ya registrados (sin siembra nueva): `[[congregación_para_la_doctrina_de_la_fe]]`,
`[[delitos_contra_la_fe]]`, `[[derecho_a_la_defensa]]` y `[[abogado_canónico]]`;
tienen artículo propio `[[abuso_sexual_de_menores]]`, `[[promotor_de_justicia]]`,
`[[secreto_pontificio]]`, `[[prescripción_canónica]]`, `[[medidas_cautelares_canónicas]]`,
`[[proceso_penal_canónico]]`, `[[deposición]]`, `[[absolución_del_cómplice]]`,
`[[solicitación]]`, `[[violación_del_sigilo_sacramental]]`, `[[derecho_canónico]]` y
`[[sacramentorum_sanctitatis_tutela]]` (documento).

| Wikilink | Contenido actual / artículo futuro |
|----------|-------------------------------------|
| `[[tribunal_supremo_apostólico_cdf]]` | CDF como supremo tribunal apostólico (art. 8-9) |
| `[[delitos_contra_la_penitencia]]` | Delitos contra la Penitencia (art. 4) |
| `[[presentación_directa_al_papa]]` | Presentación de casos gravísimos al Sumo Pontífice (art. 21 §2 n.2) |
| `[[delitos_contra_la_eucaristía]]` | Delitos eucarísticos (art. 3) |
| `[[cosa_juzgada_canónica]]` | Adquisición de la cosa juzgada (art. 28) |
| `[[sanación_de_actos_procesales]]` | Sanación de actos por la CDF (art. 18) |
| `[[recurso_contra_actos_ddf]]` | Recurso a la Congregación Ordinaria (art. 27) |
| `[[proceso_penal_extrajudicial]]` | Vía por decreto extrajudicial (art. 21 §2 n.1) |
| `[[preliminares_por_cdf_directamente]]` | Preliminares realizados por la propia CDF (art. 17) |
| `[[pornografía_infantil]]` | Pornografía infantil <14 años (art. 6 §1 n.2) |
| `[[excomunión_latae_sententiae]]` | Penas latae sententiae (arts. 2-6) |
| `[[dispensa_de_requisitos_para_jueces]]` | Dispensa de sacerdocio y doctorado (art. 15) |
| `[[competencia_ddf_sobre_obispos]]` | Derecho de juzgar a Cardenales, Patriarcas y Obispos (art. 1) |
| `[[atentada_ordenación_de_mujer]]` | Atentada ordenación de una mujer (art. 5) |
| `[[uso_imperfecto_de_la_razón]]` | Equiparación al menor de la persona con uso imperfecto de la razón (art. 6) |
| `[[tutela_del_sigilo_en_procesos]]` | Tutela del sigilo sacramental en procesos (art. 24) |
| `[[turno_de_jueces_cdf]]` | Turno de tres o cinco jueces (art. 22) |
| `[[transmisión_de_actas_a_cdf]]` | Transmisión de los actos a la CDF (art. 26) |
| `[[sentencias_cdf_sin_aprobación_papal]]` | Sentencias no sujetas a aprobación pontificia (art. 8 §3) |
| `[[segunda_instancia_cdf]]` | Jurisdicción en segunda instancia (art. 20) |
| `[[sanción_por_violación_de_secreto]]` | Sanción por violación del secreto (art. 30 §2) |
| `[[sacerdotes_para_funciones_judiciales]]` | Solo sacerdotes en otros tribunales (art. 14) |
| `[[requisitos_para_jueces_canónicos]]` | Requisitos de los jueces (art. 10) |
| `[[presentación_a_cdf_tras_investigación]]` | Presentación a la CDF tras la investigación previa (art. 16) |
| `[[notario_canónico]]` | Oficio de notario y canciller (art. 12) |
| `[[jueces_del_tribunal_cdf]]` | Padres de la Congregación como jueces (art. 9) |
| `[[grabación_divulgación_confesión]]` | Captación y divulgación de la confesión (art. 4 §2) |
| `[[dimisión_y_deposición]]` | Dimisión del estado clerical o deposición (art. 21 §2 n.2) |
| `[[delitos_reservados_ddf]]` | Delitos reservados a la CDF |
| `[[delitos_conexos]]` | Delitos juzgados por conexión de personas y complicidad (art. 8 §2) |
| `[[cuestiones_incidentales_en_proceso]]` | Cuestiones incidentales resueltas por decreto (art. 25) |
| `[[costas_judiciales_canónicas]]` | Costas judiciales (art. 29) |
| `[[consagración_sacrífega]]` | Consagración sacrífega de materia (art. 3) |
| `[[autorización_extrajudicial_por_cdf]]` | Mandato de la CDF para penas expiatorias perpetuas (art. 21 §2 n.1) |
| `[[aplicación_código_cic_cceo]]` | Aplicación de los cánones del CIC y el CCEO (art. 31) |
| `[[acusación_en_apelación]]` | Acusación diversa en grado de apelación (art. 23) |

## Sembrados por los resúmenes de Para Salvarte (2026-08-29)

La generación de los 31 resúmenes del manual *Para Salvarte* de Jorge Loring
SJ siembra 30 huérfanos nuevos. Refuerzan huérfanos ya registrados (sin
siembra nueva): `[[coronación_de_maría]]`, `[[espiritismo]]`, `[[hostia]]`,
`[[protestantismo]]`, `[[reencarnación]]` y `[[segundo_mandamiento]]`.

| Wikilink | Contenido actual / artículo futuro |
|----------|-------------------------------------|
| `[[alma_inmortal]]` | El más allá: inmortalidad del alma y retribución |
| `[[apostolado_de_la_oración]]` | Reza todos los días: Apostolado de la Oración |
| `[[autoestima]]` | En el hombre y en la mujer: amor propio y egoísmo |
| `[[autoridad_de_la_iglesia]]` | Iglesia: la autoridad eclesiástica frente a la libre interpretación |
| `[[bendición_de_la_mesa]]` | La Salve: bendición de la mesa y devociones |
| `[[cáliz]]` | Eucaristía: vasos sagrados |
| `[[corazón_de_maría]]` | Reza todos los días: devoción al Corazón de María |
| `[[corazón_inmaculado_de_maría]]` | Al comulgar: consagración al Corazón Inmaculado de María |
| `[[credo_de_los_apóstoles]]` | Santo Rosario: el Credo |
| `[[culto_de_dulía]]` | Eucaristía: culto de latría y dulía a los santos |
| `[[cumplimiento_pascual]]` | Al confesarte: precepto pascual |
| `[[dignidad_del_templo]]` | Segundo mandamiento: reverencia al templo |
| `[[dolor_de_los_pecados]]` | En el hombre y en la mujer: dolor de los pecados |
| `[[erotismo]]` | En el hombre y en la mujer: erotismo y lujuria |
| `[[fecundidad_conyugal]]` | Adáptate a su vida: fecundidad y paternidad responsable |
| `[[formación_religiosa]]` | Libros recomendables: necesidad de formación |
| `[[indulgencia_plenaria]]` | Santo Rosario: indulgencias |
| `[[jaculatorias]]` | Reza todos los días: jaculatorias |
| `[[letanías_lauretanas]]` | Santo Rosario: letanías |
| `[[libre_interpretación]]` | Iglesia: libre interpretación de la Biblia y desunión |
| `[[muerte_eterna]]` | El más allá: infierno y muerte eterna |
| `[[ofrecimiento_de_obras]]` | Reza todos los días: ofrecimiento de obras |
| `[[pecado_grave]]` | No olvides nunca / Al confesarte: gravedad del pecado |
| `[[persignarse]]` | Reza todos los días: la señal de la cruz |
| `[[propósito_de_enmienda]]` | Examen para la confesión: propósito de enmienda |
| `[[regulación_natural_de_la_natalidad]]` | Al confesarte / Adáptate a su vida: métodos naturales |
| `[[religión_verdadera]]` | Redención: la religión verdadera |
| `[[salve]]` | La Salve: oración a la Virgen |
| `[[secreto_de_confesión]]` | Acto de contrición: sigilo sacramental |
| `[[séptimo_mandamiento]]` | Cuarto mandamiento: examen de conciencia (robo) |

## Sembrados por los resúmenes de Paradoxes of Faith (2026-08-29)

La generación de los 16 resúmenes de *Paradoxes of Faith* (Henri de Lubac,
1948) siembra 22 huérfanos nuevos. Refuerzan huérfanos ya registrados (sin
siembra nueva): `[[acto_de_fe]]`, `[[beatitud]]`, `[[cristianismo]]`,
`[[felicidad]]`, `[[marxismo]]`, `[[nietzsche]]`, `[[ortodoxia]]`,
`[[sacerdote]]` y `[[tolerancia]]`. Se retargetean a variantes canónicas:
`[[paradoja]]`→[[paradoja_teológica]], `[[beatitudes]]`→[[bienaventuranzas]],
`[[péguy]]`→[[charles_péguy]], `[[dante]]`→[[dante_alighieri]],
`[[newman]]`→[[john_henry_newman]], `[[pobre]]`→[[pobres]],
`[[mediocridad]]`→[[mediocridad_cristiana]].

| Wikilink | Contenido actual / artículo futuro |
|----------|-------------------------------------|
| `[[bergson]]` | Testimonio: crítica a la intuición bergsoniana como criterio |
| `[[compromiso_cristiano]]` | Socialización: el cristiano comprometido sin integrarse al mundo |
| `[[conciencia_del_pecado]]` | El hombre: pérdida del sentido del pecado en el hombre moderno |
| `[[creencia_en_el_pecado]]` | Socialización: fe en el pecado original y el mal |
| `[[decadencia]]` | Paradoja: decadencia por instalarse sin autocrítica ni renuncia |
| `[[dialéctica]]` | Paradoja: diferencia entre paradoja y dialéctica |
| `[[diferencia]]` | Los otros: la diferencia no es enemistad sino armonía |
| `[[ens_et_verum_convertuntur]]` | Verdad: el ser y la verdad se convierten (principio tomista) |
| `[[espíritu_de_infancia]]` | Cristianismo: infancia espiritual como grandeza |
| `[[fanatismo]]` | Los otros: diferencia frente a fanatismo |
| `[[fariseísmo]]` | La fe: el fariseo que se instala en la verdad poseída |
| `[[léon_bloy]]` | Encarnación: autor citado sobre la encarnación del cristianismo |
| `[[orden_social]]` | Socialización: orden social cristiano como ideal futuro |
| `[[pascal]]` | Cristianismo/Adaptación/Espíritu/Fe: Blaise Pascal, apologética de la paradoja |
| `[[platón]]` | Desinterés: el desinterés contemplativo platónico |
| `[[psicología]]` | El hombre: ciencia psicológica, útil pero no exhaustiva |
| `[[santa_catalina_de_génova]]` | Paradoja: purgatorio, alegría en el sufrimiento |
| `[[sociología]]` | El hombre: ciencia sociológica, útil pero no exhaustiva |
| `[[sociología_de_la_religión]]` | El hombre: sociología de la religión y su límite |
| `[[sócrates]]` | Desinterés: la sabiduría socrática desinteresada |
| `[[unidad_cristiana]]` | El mundo: unidad de los cristianos en la comunión |
| `[[vida_mística]]` | Paradoja/Interioridad: la vida mística como triunfo de la paradoja |

## Sembrados por el procesamiento de Evangelization & Culture n.º 12 «Childhood» (2026-08-29)

Al procesar la fuente EAC-12 (24 archivos) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/documentos/evangelization_and_culture_issue_12_childhood.md`,
en los artículos nuevos ([[atención_como_principio_de_oración]],
[[autismo_y_fe]], [[evangelización_de_la_cultura_gamer]], [[deseo_de_hijos]]),
las personas creadas ([[san_nicolás_de_myra]], [[beato_carlo_acutis]],
[[san_vicente_de_paúl]], [[santa_luisa_de_marillac]], [[santa_isabel_ana_seton]]
ya existente) y los artículos enriquecidos ([[infancia_espiritual]], [[niño]],
[[paternidad]], [[misericordia]], [[pureza_de_corazón]], [[sufrimiento_cristiano]],
[[intercesión_de_los_santos]], [[educación_católica]], [[jóvenes]],
[[videojuegos]], [[belleza]], [[formación_humana]]):

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|------------------------------------|
| `[[atención_en_la_oración]]` | 1 | atención_como_principio_de_oración (práctica de la atención como condición natural de la oración) |
| `[[semillas_del_verbo]]` | 1 | evangelización_de_la_cultura_gamer (verdades y deseos religiosos presentes en los videojuegos; LG 16) |
| `[[predilección_divina_por_los_débiles]]` | 1 | autismo_y_fe (la cruz y la misericordia brotan del amor preferencial de Dios por el débil) |

`[[escucha_de_la_palabra]]` ya registrado (n.º 860) aumenta su contexto con
atención_como_principio_de_oración (la escucha atenta de la Palabra como
fundamento de la oración). Variantes corregidas antes del registro:
`[[paternidad_divina]]` → `[[paternidad]]`, `[[misericordia_dos_partes]]` →
`[[misericordia]]`, `[[atencion_principio_oracion]]` →
`[[atención_como_principio_de_oración]]`, `[[comunión_personas_trinidad]]` →
`[[comunión_de_personas]]`, `[[salvifici_doloris]]` → `[[sufrimiento_redentor]]`,
`[[maria_madre_dolorosa]]` → `[[dolor_de_maría]]`, `[[agustin_dinamica_conversion]]`
→ `[[conversión]]`, `[[fiesta_de_los_niños]]` → `[[navidad]]`,
`[[mujer_y_vocación]]` → `[[dignidad_de_la_mujer]]`.

## Sembrados por el procesamiento de Evangelization & Culture n.º 13 «The Eucharist» (2026-08-30)

Al procesar la fuente EAC-13 (22 archivos) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/documentos/evangelization_and_culture_issue_13_eucharist.md`,
en los artículos nuevos ([[cristificación]], [[persona_eucarística]],
[[hora_santa]], [[milagros_eucarísticos]]), las personas creadas
([[jose_granados]], [[brett_salkeld]], [[timothy_omalley]]) y los artículos
enriquecidos ([[eucaristía]], [[presencia_real]], [[adoración_eucarística]],
[[sacrificio_eucarístico]], [[transubstanciación]], [[viático]],
[[liturgia_de_las_horas]], [[ecumenismo]]), así como en los 22 resúmenes del
número en `wiki/Resúmenes/Evangelization and culture - 13/`:

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|------------------------------------|
| `[[cultura_eucarística]]` | 1 | persona_eucarística (una cultura formada por la Eucaristía que renueva todas las cosas en Cristo; O'Malley) |
| `[[banquete_celestial]]` | 1 | eucaristía (anticipo del banquete del cielo; escatología eucarística; Barron) |
| `[[sagrada_eucaristía]]` | 1 | eucaristía (el pan consagrado se ha convertido en Dios; Worner) |
| `[[primeras_comuniones]]` | 1 | eucaristía (aprehensión del milagro eucarístico por niño y adulto; Worner) |
| `[[teología_sacramental]]` | 1 | sacramentos (los sacramentos como punto de vista desde el cual estudiar teología; Granados/Mixa) |
| `[[pequeños_cristos]]` | 1 | cristificación (llegar a ser «pequeños Cristos» que llevan el mensaje al mundo; Zimmerer, CEC) |
| `[[dimensión_eucarística]]` | 1 | eucaristía (efectos de la Eucaristía: gracia, remisión de los pecados veniales; Barron/Aquino) |
| `[[misioneras_de_la_caridad]]` | 1 | madre_teresa_de_calcuta (congregación religiosa fundada por Santa Teresa de Calcuta; Johnson) |
| `[[intercesión_de_la_virgen_maría]]` | 1 | maría (recurso al Rosario y a los santos en la tribulación; Pihl) |
| `[[transformación_del_corazón]]` | 1 | sanación (el herido interior convertido en lugar de comunión y amor que se da; Torres) |

`[[lex_orandi_lex_credendi]]` ya registrado (n.º 259) aumenta su contexto con
teología_sacramental (la liturgia, la profesión de fe y las buenas obras;
Granados/Mixa). Variantes corregidas antes del registro:
`[[santa_teresita_de_lisieux]]` → `[[santa_teresa_de_lisieux]]`,
`[[sufrir]]` → `[[sufrimiento_redentor]]`,
`[[santa_misa]]` → `[[misa]]` (ya registrado), `[[maría]]` (ya registrado),
`[[word_on_fire]]` (ya registrado).

## Sembrados por el procesamiento de Evangelization & Culture n.º 14 «Joy» (2026-08-31)

Al procesar la fuente EAC-14 (24 archivos) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/documentos/evangelization_and_culture_issue_14_joy.md`,
en las personas creadas ([[blaise_pascal]], [[beato_stanley_rother]],
[[eric_rohmer]], [[haley_stewart]]), las personas enriquecidas
([[duns_escoto]], [[san_juan_bosco]], [[gerard_manley_hopkins]]) y los
artículos enriquecidos ([[alegría]], [[gozo]], [[alegría_litúrgica]],
[[alegría_cristiana]], [[alegría_de_evangelizar]], [[evangelización]],
[[primacía_de_cristo]], [[inmaculada_concepción]], [[misterios_del_rosario]],
[[unión_transformante]], [[frutos_del_espíritu_santo]], [[vida_humana]],
[[vía_de_la_belleza]], [[libertad]]), así como en los 24 resúmenes del número
en `wiki/Resúmenes/Evangelization and culture - 14/`:

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|------------------------------------|
| `[[condición_humana]]` | 1 | blaise_pascal (grandeza y miseria del hombre, la «condición humana» según Pascal) |
| `[[univocidad]]` | 1 | duns_escoto (univocidad del ser aplicada a Dios como doctrina escotista frente al analógico tomista; Ward) |

Variantes corregidas antes del registro (`cinema_y_fe` → [[cine]],
`persecución_religiosa` → [[persecución]]). `[[vicios]]` y
`[[imaginación_formadora]]` del detector corresponden a otros procesamientos,
no a EAC-14.

## Sembrados por el procesamiento de Evangelization & Culture n.º 15 «Suffering» (2026-09-02)

Al procesar la fuente EAC-15 (25 archivos) se sembraron intencionalmente los
siguientes wikilinks sin artículo (forward references). Su contenido está
tratado en `wiki/documentos/evangelization_and_culture_issue_15_suffering.md`,
en las personas creadas ([[friedrich_nietzsche]], [[raniero_cantalamessa]],
[[george_weigel]], [[christopher_kaczor]], [[gary_saul_morson]],
[[michael_casey]], [[peter_kreeft]], [[henri_nouwen]]), los conceptos creados
([[amor_al_enemigo]], [[libro_de_job]], [[qoheleth]], [[divina_misericordia]],
[[acompañamiento_pastoral]], [[parábola_del_buen_samaritano]],
[[consolación_espiritual]], [[salvifici_doloris]]) y los artículos enriquecidos
([[sufrimiento_cristiano]], [[problema_del_mal]], [[teodicea]],
[[misterio_pascual]], [[sufrimiento_redentor]], [[siervo_de_yahvé]],
[[desolación_espiritual]], [[kenosis]], [[cruz]], [[redención]],
[[providencia]], [[fe_y_razón]], [[opción_preferencial_por_los_pobres]],
[[pecado_original]], [[misericordia_divina]]), así como en los 24 resúmenes del
número en `wiki/Resúmenes/Evangelization and culture - 15/`:

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|------------------------------------|
| `[[amor_kenótico]]` | 1 | mixa/nietzsche: el amor kenótico de Cristo frente a la «muerte de Dios» |
| `[[autoestima_cristiana]]` | 1 | hren/bernanos: el amor santo de sí mismo como «gracia suprema» del cura |
| `[[calvario]]` | 1 | weigel: el Gólgota, el sufrimiento en el que Dios «no ahorró a su propio Hijo» |
| `[[carpe_diem]]` | 1 | casey/qoheleth: gozar el presente donado por Dios en contraste con el hedonismo |
| `[[comunidad_eclesial]]` | 1 | meditatio_contemplatio: el sufrimiento vivido y cargado en comunidad |
| `[[cristianismo]]` | 1 | mixa/nietzsche: la fe cristiana como anuncio frente a la «muerte de Dios» |
| `[[cuidado_paliativo]]` | 1 | may/medicina: límites de la medicina y cuidado del sufrimiento del alma |
| `[[cultura_de_la_muerte]]` | 1 | mixa/nietzsche: nihilismo y negación del sufrimiento en la cultura contemporánea |
| `[[heroísmo]]` | 1 | worner/whitman: el heroísmo cristiano atravesado por el sufrimiento |
| `[[hevel]]` | 1 | casey/qoheleth: «vapor»/vanidad como categoría cosmológica del Eclesiastés |
| `[[literatura_rusa]]` | 2 | morson + meditatio_contemplatio: el sufrimiento como tema capital de la novela rusa |
| `[[maría_de_betania]]` | 1 | kaczor/stump: figura narrativa de la defensa de Dios frente al sufrimiento |
| `[[mezcla_de_vida]]` | 1 | casey/qoheleth: «mixity», la condición mixta de tiempos buenos y malos |
| `[[mysterium_iniquitatis]]` | 1 | becklo/malick: el sufrimiento que nos infligimos unos a otros |
| `[[mixity]]` | 1 | casey/qoheleth: la coexistencia de gracia y miseria, gozo y sufrimiento |
| `[[paz_de_cristo]]` | 1 | fowerbaugh/litania: la paz que «sobrepasa todo entendimiento» (Flp 4,7) |
| `[[proceso_de_conocimiento]]` | 1 | kaczor/stump: conocimiento «dominicano» vs. «franciscano» (familiar vs. proposicional) |
| `[[proyecto_rachel]]` | 1 | mcclusky: ministerio de reconciliación y sanación tras el aborto |
| `[[ressentiment]]` | 1 | hren/bernanos: el resentimiento como tentación frente al sufrimiento |
| `[[sansón]]` | 1 | kaczor/stump: figura bíblica de la narración de la defensa de Dios |
| `[[soledad_espiritual]]` | 1 | frost: el «lugar desierto» del alma, la desolación interior |
| `[[sufrimiento_espiritual]]` | 1 | may/medicina: el sufrimiento del alma frente al dolor físico |
| `[[teodrama]]` | 1 | mixa/nietzsche: el drama de Dios como clave teológica (Balthasar) |
| `[[vanidad_de_vanidades]]` | 1 | casey/qoheleth: «vanidad de vanidades» (Qo 1,2) |
| `[[árbol_de_la_vida]]` | 1 | becklo/malick: la cruz como árbol de la vida frente al árbol del conocimiento |

Variantes corregidas antes del registro (`cruz_de_cristo` → [[cruz]],
`amor_por_los_enemigos` → [[amor_al_enemigo]],
`sufrimiento_de_cristo` → [[sufrimiento_cristiano]], `acompañamiento` →
[[acompañamiento_pastoral]], `san_juan_pablo_ii` → [[juan_pablo_ii]],
`incarnación` → [[encarnación]]). `[[misterio_del_mal]]` ya estaba registrado
y `[[sufrimiento_de_cristo]]`/`[[cruz_de_cristo]]` se retargetaron a variantes
canónicas; los demás huérfanos del detector pertenecen a otros procesamientos.

## Sembrados por los resúmenes de Evangelization & Culture n.º 16 «Benedict XVI» (2026-09-02)

Al completar los 22 resúmenes del número 16 (dedicado a Benedicto XVI, código
EAC-16) se sembraron intencionalmente los siguientes wikilinks sin artículo
(forward references). Su contenido está tratado en
`wiki/documentos/evangelization_and_culture_issue_16_benedict_xvi.md` y en los
22 resúmenes de `wiki/Resúmenes/Evangelization and culture - 16_capitulos/`
(template `NN`):

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[absolutos_morales]]` | 16 | rowland: la defensa de los absolutos morales por Benedicto XVI |
| `[[aggiornamento]]` | 6 | intro to christianity: presentar de modo nuevo la sustancia de la fe antigua |
| `[[amor_a_cristo]]` | 5 | st benedict: «Prefiere nada al amor de Cristo» |
| `[[amor_como_conocimiento]]` | 6 | intro to christianity: el amor es fuente de conocimiento (San Gregorio Magno) |
| `[[anglicanorum_coetibus]]` | 18 | ordway: constitución apostólica que crea los Ordinariatos personales |
| `[[antropogénesis]]` | 10 | science: el surgimiento del espíritu, que no puede excavarse con una pala |
| `[[ateísmo_práctico]]` | 8 | reader: creer en Dios superficialmente y vivir *etsi Deus non daretur* |
| `[[bioética]]` | 17 | bradford: la bioética católica aplicada a la salud y las ciencias de la vida |
| `[[cientismo]]` | 10 | science: la visión reduccionista del hombre como mero producto material |
| `[[communio_teología]]` | 16 | rowland: la revista *Communio* fundada por Ratzinger, de Lubac y Balthasar |
| `[[cripta_de_la_esperanza]]` | 11 | artists: el tema paulino del Cristo resucitado como Camino, Verdad y Vida |
| `[[crucifijo]]` | 19 | pauli: la mirada al crucifijo como signo del amor de Jesús («tanto») |
| `[[damnación]]` | 4 | midnight oil: la *Confutatis maledictis* frente a la *Voca me cum benedictis* |
| `[[diálogo_con_la_cultura]]` | 11 | artists: la propuesta de Benedicto de diálogo con los artistas y la cultura |
| `[[espiritualidad_benedictina]]` | 8 | reader: la espiritualidad de san Benito en el pensamiento de Benedicto |
| `[[ética_cristiana]]` | 15 | seewald: la moral y la ética cristiana frente a la cultura moderna |
| `[[evangelio_de_la_vida]]` | 17 | bradford: la defensa de la vida y los no nacidos |
| `[[evolución]]` | 10 | science: la evolución biológica y su relación con la creación |
| `[[experimento_de_la_fe]]` | 6 | intro to christianity: la fe como opción y experimento existencial |
| `[[fe_bíblica]]` | 6 | intro to christianity: la fe de Israel frente al cosmos helenista |
| `[[fe_como_amistad]]` | 6 | intro to christianity: la fe como amistad con Dios |
| `[[fe_y_cultura]]` | 9,12 | guardini/intro features: la relación entre fe y cultura |
| `[[génesis]]` | 10 | science: el libro del Génesis y la creación |
| `[[hermenéutica_de_la_reforma]]` | 16 | rowland: la interpretación del Vaticano II según la reforma, no la revolución |
| `[[hombre_como_unidad_de_cuerpo_y_espíritu]]` | 10 | science: la unidad cuerpo-espíritu del hombre |
| `[[homo_liturgicus]]` | 13 | fessio: el hombre como ser litúrgico |
| `[[humanismo_encarnacional]]` | 16 | rowland: el humanismo cristiano de la Encarnación |
| `[[identidad_cristiana_de_europa]]` | 7 | europe: la misión de Europa de reclamar su herencia cristiana |
| `[[inmanentizar_el_escatón]]` | 4 | midnight oil: el error de traer el Reino a la tierra |
| `[[minorías_creativas]]` | 7 | europe: la pequeña minoría creativa que sostiene la cultura cristiana |
| `[[misticismo]]` | 3 | word from institute: la dimensión mística de la vida cristiana |
| `[[modernidad]]` | 9 | guardini: la subordinación del logos al ethos, la autonomía, la licencia y la tecnología |
| `[[monacato_occidental]]` | 7 | europe: el monacato benedictino y la cultura de Europa |
| `[[monoteísmo]]` | 6 | intro to christianity: la fe en un solo Dios |
| `[[persona_de_cristo]]` | 9 | guardini: la persona de Cristo |
| `[[raíces_cristianas_de_europa]]` | 7 | europe: las raíces cristianas de la identidad europea |
| `[[reforma]]` | 16 | rowland: la «reforma» como hermenéutica del Vaticano II |
| `[[relación_con_dios]]` | 8,9,10 | reader/guardini/science: la relación personal con Dios |
| `[[revuelta_contra_la_reforma]]` | 16 | rowland: la interpretación rupturista del Vaticano II |
| `[[san_escolástica]]` | 5 | st benedict: la hermana de san Benito |
| `[[simbolismo]]` | 9 | guardini: el valor del símbolo en la liturgia |
| `[[símbolo]]` | 9 | guardini: el símbolo como mediación de la presencia divina |
| `[[teología_de_cristo]]` | 9 | guardini: la cristología |
| `[[teología_de_la_belleza]]` | 11 | artists: la belleza como vía teológica |
| `[[teología_devocional]]` | 12 | intro features: la teología de la piedad popular |
| `[[teología_litúrgica]]` | 16 | rowland: la teología de la liturgia |
| `[[teologías_de_la_liberación]]` | 16 | rowland: la crítica de Ratzinger a las teologías de la liberación |
| `[[via_pulchritudinis]]` | 11 | artists: la vía de la belleza hacia Dios |
| `[[visión_sacramental_del_mundo]]` | 9 | guardini: el mundo como signo de lo sagrado |

Variantes corregidas antes del registro (`papa_benedicto_xvi` → [[benedicto_xvi]],
`segundo_concilio_vaticano` → [[concilio_vaticano_ii]], `de_lubac` →
[[henri_de_lubac]], `san_benito_de_nursia` → [[san_benito]], `teo-drama` →
[[teodrama]], `persona` → [[persona_divina]]/[[persona_humana]], `relación` →
[[relaciones_trinitarias]], `verdad_en_el_amor` → [[verdad_en_la_caridad]],
`cristo_centro` → [[cristocentrismo]], `iglesia_una_santa_católica_apostólica`
→ [[notas_de_la_iglesia]], `dignidad` → [[dignidad_humana]], `gracias` →
[[gracia]], `curiaño_litúrgico` → [[año_litúrgico]], `adores` → [[belleza]]).
`[[alma_inmortal]]`, `[[desarrollo_de_la_doctrina]]`, `[[amistad_con_cristo]]`,
`[[cristiandad]]`, `[[doctor_de_la_iglesia]]`, `[[identidad]]`,
`[[misa_de_requiem]]`, `[[opus_dei]]`, `[[regla_de_san_benito]]` y
`[[sacramentalidad]]` ya estaban registrados por procesamientos anteriores.

## Sembrados por el procesamiento de Evangelization & Culture n.º 17 «Education» (2026-09-02)

Al procesar el número 17 (dedicado a la educación, código EAC-17) se sembraron
intencionalmente los siguientes wikilinks sin artículo propio (forward
references). Su contenido está tratado en
`wiki/documentos/evangelization_and_culture_issue_17_education.md` y en los
26 resúmenes de `wiki/Resúmenes/Evangelization and culture - 17/`:

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[trascendentales]]` | 7 | el ser como uno, verdadero, bueno y bello; el marco metafísico de la educación clásica (flanders 13, youngblood 21, metafísica) |
| `[[bien_supremo]]` | 1 | el fin último de toda disciplina: la subordinación de las artes liberales al bien supremo que es Dios (barron 02) |

Los demás wikilinks relevantes que la fuente menciona como conceptos
(«principio de noncontradicción», «expertocracia», «anti-natalismo»,
«revolución sexual», «enunciados autodefensivos») se dejaron como texto plano
o como conceptos con artículo propio ([[metafísica]], [[asombro]],
[[paternidad_espiritual]], [[artes_liberales]]) y no requieren registro.

## Sembrados por los resúmenes de las fuentes de abusos y de la Sapientia Christi (2026-09-05/06)

Al completar los resúmenes de cuatro fuentes legionarias se sembraron
intencionalmente (forward references) los wikilinks sin artículo que se listan
a continuación. Su contenido está tratado en los resúmenes
(`wiki/Resúmenes/<fuente>/`); el número de la columna «Resúmenes» remite al
número de plantilla en el que aparece cada concepto.

### Informe-2020-legionarios-de-Cristo-verdad-justicia-y-sanacion-abusos-víctimas-ambientes-seguros (29 nuevos)

| Wikilink | Resúmenes |
|----------|-----------|
| `[[acreditación]]` | 08, 10 |
| `[[comunidad_terapéutica]]` | 09 |
| `[[conversión_continua]]` | 01 |
| `[[conversión_y_reparación]]` | 01, 02 |
| `[[coordinadores_territoriales]]` | 08 |
| `[[cultura_cero_abusos]]` | 02, 06, 08 |
| `[[código_numérico]]` | 06 |
| `[[denuncias_nuevas_2020]]` | 11 |
| `[[encubrimiento_o_negligencia]]` | 07, 10 |
| `[[esclarecimiento_encubrimiento]]` | 03 |
| `[[estadísticas_globales_2020]]` | 11 |
| `[[formación_y_sensibilización]]` | 08 |
| `[[junta_de_revisión]]` | 08 |
| `[[justa_transparencia]]` | 02, 06 |
| `[[levantamiento_de_prescripción]]` | 05 |
| `[[modalidades_publicación]]` | 06 |
| `[[política_ambientes_seguros]]` | 03, 08 |
| `[[retractación_de_juicios]]` | 02 |
| `[[revisión_casos_1941_2019]]` | 05 |
| `[[revisión_y_actualización]]` | 03 |
| `[[sanación_víctimas]]` | 02 |
| `[[seminaristas_que_abusaron_2020]]` | 11 |
| `[[situación_judicial_2020]]` | 11 |
| `[[trauma_complejo]]` | 04 |
| `[[tribunal_canónico]]` | 07 |
| `[[vademécum_cdf_2020]]` | 05 |
| `[[verdad_justicia_sanación]]` | 03 |
| `[[vía_independiente_eshmá]]` | 04 |
| `[[víctimas_conocidas]]` | 11 |

### informe-comisión-abusos-es-1941-2019 (14 nuevos)

| Wikilink | Resúmenes |
|----------|-----------|
| `[[abuso_de_menores]]` | 04 |
| `[[cadena_de_abuso]]` | 02, 11 |
| `[[capítulo_general_2014]]` | 07 |
| `[[congregación_para_la_doctrina_de_la_fe]]` | 04 |
| `[[cultura_del_cuidado_y_protección_del_menor]]` | 03, 09, 12 |
| `[[diagnóstico_histórico]]` | 08 |
| `[[justicia_temporal]]` | 05 |
| `[[límites_y_alcance_del_estudio]]` | 01 |
| `[[origen_y_objetivo_del_estudio]]` | 01 |
| `[[procedimiento_canónico]]` | 05 |
| `[[reparación_y_reconciliación]]` | 05 |
| `[[seminaristas]]` | 11 |
| `[[víctimas_de_abuso]]` | 05, 11 |
| `[[álvaro_corcuera]]` | 10 |

### Sapientia Christi - Ratio studiorum (22 nuevos)

| Wikilink | Resúmenes |
|----------|-----------|
| `[[agentes_de_la_formación]]` | 11 |
| `[[apostolado_intelectual]]` | 05 |
| `[[asentimiento_de_la_fe]]` | 04 |
| `[[búsqueda_de_la_verdad]]` | 04 |
| `[[casas_de_formación]]` | 10 |
| `[[centros_vocacionales]]` | 08, 10 |
| `[[comunidad_educativa]]` | 10 |
| `[[constituciones_lc_2020]]` | 01, 04 |
| `[[director_territorial]]` | 11 |
| `[[estudios_filosóficos]]` | 08 |
| `[[estudios_teológicos]]` | 08 |
| `[[etapas_de_formación]]` | 07, 08 |
| `[[evaluación_académica]]` | 09 |
| `[[formación_internacional]]` | 10 |
| `[[humanidades]]` | 08 |
| `[[mente_de_cristo]]` | 03, 04, 05 |
| `[[perfil_intelectual]]` | 01, 05 |
| `[[prefecto_de_estudios]]` | 11 |
| `[[principios_de_formación_intelectual]]` | 06 |
| `[[profesores]]` | 11 |
| `[[prácticas_apostólicas]]` | 08 |
| `[[renovación_en_la_continuidad]]` | 04 |

### Informe abusos Legionarios de Cristo_ Conv - Legionarios de Cristo (55 nuevos)

| Wikilink | Resúmenes |
|----------|-----------|
| `[[abusadores_fueron_víctimas]]` | 08 |
| `[[abusadores_superiores]]` | 08 |
| `[[abuso_sexual_menor]]` | 04 |
| `[[abusos_seminaristas]]` | 05 |
| `[[actualizaciones_estándares_2017]]` | 07 |
| `[[ambientes_seguros_compromiso]]` | 06 |
| `[[apoyo_iglesia_sociedad]]` | 02 |
| `[[cadenas_abuso_p_maciel]]` | 05, 08 |
| `[[canales_independientes_denuncia]]` | 07 |
| `[[capacitación_ambientes_seguros]]` | 07 |
| `[[capítulo_general_2014]]` | 07 |
| `[[capítulo_general_2020]]` | 01 |
| `[[carencias_históricas_lc]]` | 01 |
| `[[carta_dg_2018]]` | 07 |
| `[[certeza_moral]]` | 04 |
| `[[certificación_praesidium]]` | 07 |
| `[[comisión_casos_abuso]]` | 05, 06 |
| `[[comisión_casos_abuso_pasado]]` | 07 |
| `[[comité_revisión]]` | 04 |
| `[[compromiso_enmienda]]` | 01 |
| `[[compromiso_reparación_reconciliación]]` | 06 |
| `[[conferencia_dg_méxico_2019]]` | 07 |
| `[[conservación_información]]` | 07 |
| `[[conversión_institucional_continua]]` | 06 |
| `[[decreto_promulgación]]` | 03 |
| `[[delitos_6to_mandamiento]]` | 04 |
| `[[derecho_propio]]` | 04 |
| `[[encubrimiento_negligencia]]` | 05 |
| `[[estado_sacerdotes_abusadores]]` | 08 |
| `[[estadísticas_abusos_lc]]` | 05, 08 |
| `[[estándares_acreditación_ambientes_seguros]]` | 07 |
| `[[etapas_respuesta_institucional]]` | 05 |
| `[[evolución_histórica_1941_2019]]` | 08 |
| `[[examen_conciencia_institucional]]` | 01 |
| `[[implementación_plazo]]` | 03 |
| `[[justicia_canónica]]` | 02 |
| `[[líneas_guía_atención_pastoral_víctimas]]` | 07 |
| `[[medidas_sanciones]]` | 02 |
| `[[normativa_canónica]]` | 03 |
| `[[obligatoriedad_diferida]]` | 03 |
| `[[padre_marcial_maciel]]` | 05 |
| `[[pedido_perdón_institucional]]` | 06 |
| `[[pedido_perdón_víctimas]]` | 01 |
| `[[pendiente_encubrimiento_negligencia]]` | 06 |
| `[[plan_respuesta_rápida]]` | 04 |
| `[[reconocimiento_honestidad_vergüenza]]` | 06 |
| `[[sacerdotes_abusadores_lc]]` | 08 |
| `[[sanación_víctimas]]` | 02 |
| `[[seminarios_menores_abusos]]` | 08 |
| `[[seminarios_menores_lc]]` | 05 |
| `[[territorio]]` | 04 |
| `[[transgresión_límites]]` | 04 |
| `[[transparencia_institucional]]` | 02 |
| `[[valencia_universal]]` | 03 |
| `[[víctimas_abusos_lc]]` | 08 |

## Sembrados por el procesamiento de Evangelization & Culture n.º 18 «Conversión» (2026-09-05)

Al procesar el número 18 (dedicado a la conversión, código EAC-18; 24 archivos
en `raw/Bases_doctrinales-raw/Evangelization and culture - 18_capitulos/`) se
sembraron intencionalmente (forward references) los siguientes wikilinks sin
artículo propio. Su contenido está tratado en
`wiki/documentos/evangelization_and_culture_issue_18_conversion.md`, en los
23 resúmenes de `wiki/Resúmenes/Evangelization and culture - 18_capitulos/` y
en los artículos nuevos creados (conceptos y personas).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[neófitos]]` | 21_soul, era_secular | los recién bautizados y su acompañamiento en la mystagogia (RCIA 200-205) |
| `[[pastoral_de_acompañamiento]]` | 21_soul, era_secular | acompañar al converso para que la conversión no se desvanezca en la parroquia indiferente |
| `[[conversión_de_san_ignacio]]` | 19_poetry_ignatius | la conversión de Ignacio tras Pamplona (1521); ver [[san_ignacio_de_loyola]] y [[conversión_de_san_pablo]] |
| `[[escrutinios]]` | 16_the_encounter | ritos del catecumenado en el período de purificación e iluminación (RCIA 200-205) |
| `[[intelecto]]` | 10_minds | la conversión del intelecto de Agustín (Confesiones, Libro 7) previa a la conversión de la voluntad |
| `[[vida_sacramental]]` | 11_ethics | los sacramentos como sostén de la conversión a lo largo de la vida |
| `[[libertad_de_conciencia]]` | 11_ethics | el derecho genuino a la libertad de conciencia frente al proselitismo |
| `[[proselitismo]]` | 11_ethics | la evangelización no es proselitismo (CEC 116) |
| `[[conocimiento_de_sí]]` | 14_bulman | verse a uno mismo como Dios nos ve; condición del camino de conversión |
| `[[palabras_de_vida_eterna]]` | 06_quo_vadis | «Señor, ¿a quién iremos? Tú tienes palabras de vida eterna» (Jn 6,68; *Quo Vadis*) |
| `[[resurrección_espiritual]]` | 08_poetry_convert | la conversión como resurrección del alma a la vida en Cristo (Chesterton, «The Convert») |
| `[[doctrina]]` | encuentro_personal_con_cristo | la fe como adhesión a la persona y a la totalidad de su doctrina |
| `[[participación_sacramental]]` | totus_christus | incorporarse a la Iglesia es participar sacramentalmente del Cristo total |

Retarget realizado: `[[auto-donación]]` → `[[donación_de_sí]]` (artículo
canónico existente; resumen 14_bulman).

Notas:
- `[[evangelii_nuntiandi]]` ya estaba registrado como huérfano (pendiente de
  artículo sobre la exhortación de Pablo VI); el procesamiento EAC-18 añade
  nuevas referencias desde el resumen 22_peripheries.
- `[[conversión_continua]]` (sembrado anteriormente por los resúmenes del
  Informe-2020 legionario) queda **resuelto** con la creación hoy de
  `wiki/conceptos/conversión_continua.md`.

## Sembrados por el enriquecimiento EAC-19 de los artículos de persona (2026-09-07)

Al enriquecer los artículos de persona con las fuentes del número 19
(dedicado a la inteligencia artificial, código EAC-19;
`raw/Bases_doctrinales-raw/Evangelization and culture - 19_capitulos/`) se
siembra intencionalmente (forward reference) el siguiente wikilink sin
artículo propio. Su contenido está tratado en
`wiki/documentos/evangelization_and_culture_issue_19_artificial_intelligence.md`
y en los artículos de persona (j_r_r_tolkien, daniel_granitto, etc.).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| ~~`[[subcreación]]`~~ | j_r_r_tolkien, daniel_granitto, EAC-19 documento | **Resuelto** con la creación hoy de `wiki/conceptos/subcreación.md` |

## Sembrados por los conceptos y resúmenes de Evangelization & Culture n.º 19 «Artificial Intelligence» (2026-09-07)

Al crear los 17 artículos de concepto nuevos y los 24 resúmenes de la fuente
`raw/Bases_doctrinales-raw/Evangelization and culture - 19_capitulos/` (EAC-19)
se siembran intencionalmente (forward references) los siguientes wikilinks sin
artículo propio. Su contenido está tratado en los artículos de concepto
referenciados.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[angustia_espiritual]]` | 08_film_an_ai_filmography (resumen) | la angustia espiritual subyacente en el cine de IA (Schiffer): el bien contra el mal que lleva al espectador a buscar a Dios |
| `[[conflicto_humano]]` | 06_stacks_hamlets_mirror__andre_vlok (resumen) | el conflicto como marco para entender la IA: toda actividad que se opone a nuestros intereses (Vlok) |
| `[[creación_del_alma]]` | 03_a_word_from_the_institute__matthew_r_petrusek (resumen) | el privilegio de crear el alma pertenece solo al Creador; el alma no pertenece al reino del tiempo y el espacio (Petrusek) |
| `[[falsos_profetas]]` | 05_lives_st_dymphnas_aid_for_ai_anxieties (resumen) | Mt 7,15: los falsos profetas «disfrazados de ovejas»; la IA como discurso suave que ataca el alma racional (Jendro) |
| `[[progreso]]` | 11_minds_technology_its_dangers_dietrich_von_hildebrand (resumen), mesianismo_terrestre | la ambigüedad del término «progreso»: desarrollo inmanente vs. mejora; el progreso técnico no garantiza el progreso como tal (von Hildebrand) |
| `[[responsabilidad_moral]]` | estadística_y_libertad | la responsabilidad (o su evasión) de los creadores y operadores de máquinas que toman decisiones (Ramelow, Jonas) |
| `[[utopía]]` | mesianismo_terrestre, 11_minds (resumen) | la ilusión del paraíso terrestre mediante la tecnología; el mesianismo terrestre que niega la condición de criatura (von Hildebrand) |

### Añadidos por el enriquecimiento de conceptos y personas EAC-19 (2026-09-07)

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[word_on_fire_institute]]` | robert_barron | el instituto del Word on Fire fundado por Barron; autor institucional de EAC-19 |
| `[[conflicto]]` | andre_vlok | el conflicto como categoría: toda actividad que se opone a nuestros intereses; marco para la IA (Vlok) |
| `[[cultura_católica]]` | jason_paone | la cultura que el ressourcement busca revitalizar (Paone) |
| `[[deseo_rectamente_ordenado]]` | justin_litke | lo valioso cuando los artefactos de habilidad son baratos: *rightly ordered desire* (Askonas & Litke) |
| `[[enfermedad_mental]]` | angela_m_jendro, santa_dymphna | la ansiedad y depresión bajo la mirada de Dios; JPII: Cristo tomó sobre sí todo sufrimiento humano, incluso la enfermedad mental |
| `[[ex_corde_ecclesiae]]` | jonathan_askonas | la encíclica de JPII sobre las universidades católicas (Askonas & Litke) |
| `[[formación_del_carácter]]` | jonathan_askonas, justin_litke | el propósito de la educación: cultivar santos y ciudadanos, no artefactos (Askonas & Litke) |
| `[[jerarquía_de_bienes]]` | dietrich_von_hildebrand | el confort ocupa un lugar bajo en la jerarquía de bienes; la verdadera jerarquía ante los ojos (von Hildebrand) |
| `[[mente_humana]]` | edward_feser | las mentes tienen contenido mental intrínseco; el programa no puede constituir la mente (Searle, Feser) |
| `[[pintura]]` | daniel_granitto | la pintura analógica como conexión intensa con la realidad (Granitto) |
| `[[reduccionismo]]` | joseph_vukov | el reduccionismo: máquinas de computación en carne; negado por la antropología católica (Vukov) |
| `[[sigmund_freud]]` | tom_hoopes | Freud sobre la soledad como miedo real (Hoopes) |
| `[[trivium]]` | artes_liberales | las artes liberales del trivium (gramática, lógica, retórica) en la educación católica (Askonas & Litke) |
| `[[anestesia_espiritual]]` | amy_baxt | el riesgo de insensibilizarse espiritualmente (Baxt) |
| `[[heridas_familiares]]` | amy_baxt | la sanación de las heridas familiares en el camino del perdón (Baxt) |

## Sembrados por el procesamiento de Evangelization & Culture n.º 21 «Democracy» (2026-09-09)

Al procesar el número 21 (dedicado a la democracia, código EAC-21; 26 archivos
en `raw/Bases_doctrinales-raw/Evangelization and culture - 21/`) se sembraron
intencionalmente (forward references) los siguientes wikilinks sin artículo
propio. Su contenido está tratado en
`wiki/documentos/evangelization_and_culture_issue_21_democracy.md`, en los
resúmenes de `wiki/Resúmenes/Evangelization and culture - 21/` y en los
artículos nuevos creados (conceptos y personas).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[participación_política]]` | ciudadanía_celestial | la participación del ciudadano en la vida pública; la ciudadanía celestial como paradigma de la participación terrena |
| `[[peregrinación_eclesial]]` | ciudadanía_celestial | la Iglesia como pueblo peregrino hacia la ciudad celestial; la peregrinación como condición de la ciudadanía cristiana |
| `[[ciudad_de_dios_y_ciudad_terrenal]]` | libido_dominandi, ciudadanía_celestial | la dialéctica agustiniana entre las dos ciudades: el amor de sí hasta el desprecio de Dios frente al amor de Dios hasta el desprecio de sí |
| `[[gobierno_limitado]]` | abraham_lincoln, edmund_burke, thomas_jefferson, gobierno_representativo | el poder político acotado por la ley y la tradición; pilar de la libertad ordenada según la tradición anglosajona |
| `[[igualdad_humana]]` | abraham_lincoln, thomas_jefferson | la igualdad como fundamento de la democracia americana; su raíz en la dignidad de la persona creada |
| `[[legitimidad_política]]` | soberanía_popular | el fundamento de la autoridad política; la soberanía popular y su ordenación al bien común |
| `[[orden_moral_natural]]` | valores_predemocráticos | el orden moral objetivo que precede y funda la democracia; base de los valores predemocráticos |
| `[[separación_de_poderes]]` | gobierno_representativo | la división del poder político como salvaguarda de la libertad y del gobierno limitado |
| `[[virtud_cívica]]` | edmund_burke | la formación del ciudadano virtuoso; condición de la libertad ordenada y de la república |
| `[[conservadurismo]]` | edmund_burke | la tradición política de Burke: continuidad, sabiduría acumulada y rechazo de la abstracción ideológica |
| `[[cristianos_de_oriente]]` | bashar_matta_warda | las antiguas comunidades cristianas de Oriente Medio (caldeos); su testimonio y su catástrofe demográfica |
| `[[cultura_contemporánea]]` | aleksandr_solzhenitsyn | el diagnóstico de Solzhenitsyn sobre la cultura moderna: el totalitarismo, el sentido y la autolimitación |
| `[[derechos_naturales]]` | thomas_jefferson | los derechos inalienables de la Declaración de Independencia americana; variante plural de [[derecho_natural]] |
| `[[dostoievski]]` | aleksandr_solzhenitsyn | novelista ruso; referente literario y ético de Solzhenitsyn sobre el alma eslava |
| `[[kody_w_cooper]]` | 13_introduction (resumen) | autor del feature de EAC-21 sobre los orígenes cristianos de la política estadounidense |
| `[[winston_churchill]]` | dwight_eisenhower, 13_introduction (resumen) | estadista británico; su célebre definición de la democracia como «la peor forma de gobierno, excepto por todas las demás» |

Retargets realizados:
- `[[tolstói]]` → `[[león_tolstoy]]` (artículo canónico existente; aleksandr_solzhenitsyn).
- `[[deificación]]` → `[[divinización]]` (artículo canónico existente; robert_barron).
- `[[persecución_religiosa]]` → `[[persecución]]` (artículo canónico existente; bashar_matta_warda).
- `[[santa_teresa_de_ávila]]` → `[[santa_teresa_de_jesús]]` (artículo canónico existente; documento EAC-21).
- Se retira `[[iraq]]` (nombre de lugar, no concepto, de bashar_matta_warda).

Notas:
- `[[sócrates]]`, `[[totalitarismo]]` y `[[acta_de_supremacía]]` ya estaban
  registrados como huérfanos; EAC-21 añade nuevas referencias (platón,
  aleksandr_solzhenitsyn, tomás_moro).
- `[[utopía]]` y `[[word_on_fire_institute]]` ya estaban registrados por EAC-19;
  EAC-21 añade nuevas referencias (tomás_moro, robert_barron) sin duplicar el
  registro.

## Sembrados por el procesamiento de Evangelization & Culture n.º 22 «Courage» (2026-09-10)

Al procesar el número 22 (dedicado al coraje, código EAC-22; 25 archivos
en `raw/Bases_doctrinales-raw/Evangelization and culture - 22_capitulos/`) se
sembraron intencionalmente (forward references) los siguientes wikilinks sin
artículo propio. Su contenido está tratado en
`wiki/documentos/evangelization_and_culture_issue_22_courage.md`, en los
resúmenes de `wiki/Resúmenes/Evangelization and culture - 22_capitulos/` y en
los artículos nuevos y enriquecidos del número (conceptos, personas).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[conversión_de_san_pedro]]` | cobardía | Pedro que niega a Cristo por miedo y, convertido, lo confiesa (Lc 22,61-62; Jn 21); paradigma bíblico de la cobardía superada por la gracia frente a la negación permanente |
| `[[cultura_de_la_autoinvención]]` | consejos_evangélicos | la mentalidad moderna «yo decido quién soy, yo decido el significado de mi vida, yo decido incluso mi género»; repugnante al consejo de obediencia (EAC-22, 09) |
| `[[estoicismo]]` | boecio, thomas_m_ward | la filosofía estoica como terapia del alma frente al miedo; su crítica al cientismo y al individualismo auto-inventado de la modernidad |
| `[[hans_urs_von_balthasar]]` | joseph_fessio (EAC-16), 09_spotlight (resumen EAC-22) | teólogo suizo; autor de la teodramática; la distinción ego-drama/theo-drama como marco de la vocación y la obediencia |
| `[[jose_maria_escriva]]` | minuto_heroico | fundador del Opus Dei; autor del «minuto heroico» —el coraje de comenzar el día venciendo la pereza— |
| `[[diálogo_iglesia_mundo]]` | 23_peripheries (resumen EAC-22); ya registrado (Gaudium et Spes, resumen 03) | apertura de la Iglesia al diálogo con el mundo moderno; necesidad misionera (de Lubac, el ressourcement); EAC-22 añade referencias sin duplicar el registro |

Retargets realizados (variantes a artículos canónicos existentes):
- `[[teo-drama]]` → `[[theo-drama]]` (resumen de EAC-4, 19_cinema; artículo canónico `wiki/conceptos/theo-drama.md`).
- `[[teodramática_de_hans_urs_von_balthasar]]` → `[[theo-drama]]` (resumen de EAC-14, 21_the_journey_of_dante_romito).

Notas:
- `[[diálogo_iglesia_mundo]]` ya estaba registrado; EAC-22 añade referencias
  (23_peripheries) sin duplicar el registro.
- Se crean esta sesión los artículos que resuelven los wikilinks previamente
  sembrados por el índice del número: santa_juana_de_arco, winston_churchill
  (ya registrado por EAC-21), boecio, graham_greene, yves_congar,
  marie_dominique_chenu, jean_danielou, thomas_m_ward, robert_frost, temor_filial,
  cobardía, minuto_heroico.

## Resueltos por el procesamiento del clúster Legión/Regnum Christi (2026-09-10)

Procesamiento del clúster de huérfanos «Legión/Regnum Christi» (los de mayor
densidad del wiki, sembrados por los resúmenes de `capitulos_lc_frg`,
`Federación_RC-Estatutos-Reglamentos`, `Antologia_delegado_pontificio`,
`Conversión_Reparación-Proteger_Sanar`, `Constutuciones_de_los_Legionarios_de_Cristo-2020`
y los artículos de espiritualidad legionaria). Se resolvió en tres tandas un
total de **21 huérfanos**: 4 con artículo nuevo en `wiki/Espiritualidad_LC-wiki/`
y 17 con retarget a artículo canónico existente.

**Primera tanda (alta densidad):** 9 huérfanos resueltos.

| Wikilink | Referencias | Resolución |
|----------|-------------|------------|
| `[[legionarios_de_cristo]]` | 26 | Nuevo: `wiki/Espiritualidad_LC-wiki/legionarios_de_cristo.md` (CLC-2020 cap. 1-2; FRC-2019 proemio y 1.ª parte cap. 1; CapExt-2014; Asambleas-RC-2018; CapGral-2020) |
| `[[laicos_consagrados_del_regnum_christi]]` | 21 | Nuevo: `wiki/Espiritualidad_LC-wiki/laicos_consagrados_del_regnum_christi.md` (FRC-2019; Asambleas-RC-2018 archivos 06, 26, 28, 29) |
| `[[consagradas_del_regnum_christi]]` | 18 | Nuevo: `wiki/Espiritualidad_LC-wiki/consagradas_del_regnum_christi.md` (FRC-2019; Asambleas-RC-2018 archivos 05, 22, 23, 24) |
| `[[asamblea_general_del_regnum_christi]]` | 29 | Retarget a `[[asamblea_general_regnum_christi]]` (artículo canónico preexistente) |
| `[[capitulo_general_extraordinario_de_los_legionarios_de_cristo]]` | 15 | Retarget a `[[capítulo_general]]` (artículo canónico preexistente) |
| `[[capitulo_general_extraordinario]]` | 8 | Retarget a `[[capítulo_general]]` (artículo canónico preexistente; abarca el Capítulo General Extraordinario de 2014) |
| `[[capitulo_general_2020]]` | 7 | Retarget a `[[capítulo_general_2020_legionarios_de_cristo]]` (artículo canónico preexistente) |
| `[[carisma_de_la_legion_de_cristo]]` | 8 | Retarget a `[[carisma_legionario]]` (artículo canónico preexistente) |
| `[[estatutos_de_la_federacion_regnum_christi]]` | 8 | Retarget a `[[estatutos_federación_regnum_christi]]` (artículo canónico preexistente en `wiki/Espiritualidad_LC-wiki/documentos/`) |

**Segunda tanda (menor densidad):** 10 huérfanos resueltos.

| Wikilink | Referencias | Resolución |
|----------|-------------|------------|
| `[[asamblea_general_de_las_consagradas_del_regnum_christi]]` | 6 | Retarget a `[[consagradas_del_regnum_christi]]` |
| `[[constituciones_de_los_legionarios_de_cristo]]` | 5 | Retarget a `[[constituciones_legionarios_de_cristo]]` |
| `[[direccion_general_de_los_legionarios_de_cristo]]` | 3 | Retarget a `[[gobierno_congregacional]]` |
| `[[capitulo_general_de_los_legionarios_de_cristo]]` | 2 | Retarget a `[[capítulo_general]]` |
| `[[constituciones_de_las_consagradas_del_regnum_christi]]` | 2 | Retarget a `[[consagradas_del_regnum_christi]]` |
| `[[asamblea_general_de_los_laicos_consagrados_del_regnum_christi]]` | 1 | Retarget a `[[laicos_consagrados_del_regnum_christi]]` |
| `[[constituciones_de_la_congregacion_de_los_legionarios_de_cristo]]` | 1 | Retarget a `[[constituciones_legionarios_de_cristo]]` |
| `[[capitulo_general_extraordinario_2014_legionarios_de_cristo]]` | 1 | Retarget a `[[capítulo_general_extraordinario_2014]]` |
| `[[directora_general_de_las_consagradas_del_regnum_christi]]` | 1 | Retarget a `[[consagradas_del_regnum_christi]]` |
| `[[legionarios_ancianos]]` | 1 | Nuevo: `wiki/Espiritualidad_LC-wiki/legionarios_ancianos.md` (CLC-2020 cap. 12 nn. 116-119; CVV-2020 §909) |

**Variantes del mismo clúster detectadas tras la segunda tanda**
(título de obra y capítulo general de 2014):

| Wikilink | Referencias | Resolución |
|----------|-------------|------------|
| `[[capitulo_general_extraordinario_de_los_legionarios_de_cristo_y_las_asambleas_del_regnum_christi_2018]]` | 1 | Retarget a `[[asambleas_generales_regnum_christi_2018]]` |
| `[[capitulo_general_2014]]` | 2 | Retarget a `[[capítulo_general_extraordinario_2014]]` |

Los retargets se aplicaron sobre todos los `.md` de `wiki/` (resúmenes,
documentos y artículos), excluido este registro. Los wikilinks de los
resúmenes usaban formas capitalizadas/acentuadas (`[[Capítulo_General_Extraordinario_de_los_Legionarios_de_Cristo]]`, `[[Asamblea_General_del_Regnum_Christi]]`, `[[Estatutos_de_la_Federación_Regnum_Christi]]`, `[[carisma_de_la_legion_de_cristo]]`, `[[capitulo_general_2020]]`, `[[capitulo_general_extraordinario]]`, `[[Constituciones_de_los_Legionarios_de_Cristo]]`, `[[Asamblea_General_de_las_Consagradas_del_Regnum_Christi]]`, etc.), que el detector normaliza; todas se corrigieron a los wikilinks canónicos minúsculos con guiones bajos.

**No queda ningún pendiente del clúster:** con la segunda tanda se resolvieron
todas las variantes registradas de «Legión/Regnum Christi».

## Sembrados por los artículos de persona de Evangelization & Culture n.º 23 «Prayer» (2026-09-11)

Al crear los seis artículos de persona del número 23 (dedicado a la oración,
código EAC-23) se sembraron intencionalmente (forward references) los
siguientes wikilinks sin artículo propio. Su contenido está tratado en
`wiki/personas/san_domingo_de_guzmán.md`, `wiki/personas/paul_murray.md`,
`wiki/personas/billy_swan.md`, `wiki/personas/shia_labeouf.md`,
`wiki/personas/anne_brontë.md` y `wiki/personas/ryan_wilson.md`.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[orden_de_los_predicadores]]` | san_domingo_de_guzmán, paul_murray | la Orden de los Predicadores (dominicos), fundada por Santo Domingo en 1216; misión de predicación fundada en la contemplación (contemplata aliis tradere) |
| `[[tradición_dominicana]]` | paul_murray, san_domingo_de_guzmán | la tradición contemplativa dominicana: las Nueve Maneras de Orar (MS. de Ste. Sabine), Tauler, Catalina de Siena, Suso, Eckhart, Humbert of Romans |
| `[[padre_pio]]` | shia_labeouf | San Pío de Pietrelcina; la película de 2022 y la conversión de Shia LaBeouf durante su preparación (formado por los Frailes Capuchinos; bautizado por el Obispo Robert Barron) |
| `[[fe_y_duda]]` | anne_brontë | la fe que duda y su purificación; el camino de la duda no consentida como purificación de la fe («The Doubter's Prayer» de Anne Brontë; EAC-23, 06) |
| `[[literatura_y_fe]]` | anne_brontë | la relación entre literatura y fe en la obra de Anne Brontë y otros autores de EAC |
| `[[purificación_espiritual]]` | anne_brontë | la purificación de la fe a través de la duda y la prueba en la oración («The Doubter's Prayer», EAC-23, 06) |

Retargets realizados (variantes a artículos canónicos existentes):
- `[[testimonio_contemporáneo]]` → `[[testimonio_cristiano]]` (shia_labeouf.md).
- `[[poesía_contemporánea]]` → `[[poesía]]` (ryan_wilson.md; artículo canónico `wiki/conceptos/poesía.md`).

Notas:
- `[[temporalidad]]` ya estaba registrado; ryan_wilson.md añade referencias
  (poema «Nunc Est Bibendum», EAC-23, 20) sin duplicar el registro.
- Se crean esta sesión los artículos que resuelven otros wikilinks sembrados
  por EAC-23: san_domingo_de_guzmán, paul_murray, billy_swan, shia_labeouf,
  anne_brontë, ryan_wilson.

## Sembrados por el enriquecimiento de conceptos con EAC-23 «Prayer» (2026-09-11)

Al enriquecer los artículos `comunión_de_los_santos`,
`intercesión_de_los_santos` y `oración_litúrgica` con el número 23 de
Evangelization & Culture (EAC-23, «Prayer») se sembró intencionalmente
(forward reference) el siguiente wikilink sin artículo propio. El resto
de wikilinks introducidos apuntan a artículos ya existentes
(`wiki/personas/san_josé.md`, `wiki/personas/santa_dymphna.md`,
`wiki/personas/santo_tomás_de_aquino.md`, `wiki/personas/san_efrén.md`,
`wiki/personas/santa_teresa_de_lisieux.md`, `wiki/personas/robert_barron.md`,
`wiki/personas/shia_labeouf.md`, etc.) o a huérfanos ya registrados
(`[[padre_pio]]`, ver sección anterior).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[maría_desatanudos]]` | comunión_de_los_santos, intercesión_de_los_santos | advocación mariana invocada por Tod Worner «para los grandes problemas» junto a San Judas Tadeo (EAC-23, 04_midnight_oil.md); la «María Desatanudos» de la devoción popular |

Notas:
- `[[padre_pio]]` (San Pío de Pietrelcina) ya estaba registrado; los artículos
  de concepto añaden referencias sin duplicar el registro.

## Sembrados por el procesamiento de Il senso religioso (SR) (2026-09-12)

Al procesar `Il_Senso_Religioso_capitoli` (Luigi Giussani) —creación de 17
artículos de concepto, enriquecimiento de 51 y generación de 24 resúmenes—
se sembró intencionalmente (forward reference) 1 wikilink sin artículo
propio. El resto de wikilinks introducidos apuntan a artículos existentes
(`wiki/conceptos/asombro.md`, `wiki/conceptos/realismo.md`,
`wiki/conceptos/misterio.md`, etc.) o a huérfanos ya registrados.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[estupor]]` | atención | el «estupor de la presencia» como reacción originaria ante lo real (SR, cap. X); contenido estrechamente ligado al artículo canónico [[asombro]] (Giussani, Kant, Burke, Heschel) — candidato a retarget a [[asombro]] |

Notas:
- `[[violencia]]`, sembrado en `ideología.md` y `totalitarismo.md` (del
  mismo procesamiento SR), ya estaba registrado con 4 referencias; enriquece
  sin duplicar.
- Los wikilinks a los resúmenes (`[[01_trama]]`…`[[24_capitolo_quindicesimo]]`)
  resuelven contra `wiki/Resúmenes/Il_Senso_Religioso_capitoli/` y no se
  registran como huérfanos.

## Resueltos por cobertura de alta densidad (lote 7, 2026-09-17)

Lote 7: resuelve 20 huérfanos de la banda media-alta de densidad (6-11 referencias).

**Artículo nuevo creado (1):**

| Wikilink | Resuelto con | Densidad |
|----------|--------------|----------|
| `[[meditación trascendental]]` | wiki/conceptos/meditación_trascendental.md | 10 |

**Retargets a artículos canónicos (19 variantes):**

| Wikilink | Retarget a |
|----------|-----------|
| `[[espiritu_de_dios]]` | [[espíritu_santo]] |
| `[[carismas_del_espíritu_santo]]` | [[carismas]] |
| `[[enfermedad__curación]]` | [[enfermedad_y_curación]] |
| `[[Consagración_laical]]` | [[consagración]] |
| `[[voto_proprio]]` | [[voto_privado]] (LC) |
| `[[tribunal_supremo_apostólico_cdf]]` | [[dicasterio_para_la_doctrina_de_la_fe]] |
| `[[vida_fraterna]]` | [[vida_fraterna_religiosa]] (LC) |
| `[[obediencia_franciscana]]` | [[obediencia]] |
| `[[perfeccion]]` | [[perfección_cristiana]] |
| `[[pastor]]` | [[buen_pastor]] |
| `[[proceso]]` (canónico) | [[proceso_canónico]] |
| `[[proceso]]` (cristológico/bíblico) | [[proceso_de_jesús]] / [[juicio]] |
| `[[anatema]]` | [[excomunión]] |
| `[[pobreza_espiritual]]` | [[pobreza_de_espíritu]] |
| `[[fe_cristiana]]` | [[fe]] |
| `[[día]]` | [[día_del_señor]] / [[día_del_juicio]] |
| `[[mieses]]` | [[pentecostés]] / [[trabajo]] / [[juicio]] |
| `[[obra]]` | [[mérito]] / [[parusía]] |
| `[[bautismo_de_cristo]]` | [[bautismo]] |
| `[[formación_religiosa]]` | [[formación_cristiana]] |

Notas:
- `[[juvenesccit_ecclesia]]` era retipográfico del documento *Iuvenescit Ecclesia*
  (CDF, 2016); los usos se corrigen a `[[iuvenescit_ecclesia]]`, que queda sembrado
  como huérfano intencional hasta crear su artículo descriptivo.
- Los usos polisémicos (`proceso`, `obra`, `mieses`, `día`) se resolvieron
  caso por caso según el contexto de cada archivo.

## Resueltos por cobertura de alta densidad (lote 6, 2026-09-17)

Lote 6: resuelve los 19 huérfanos de mayor densidad de referencia.

**Artículos nuevos creados (7):**

| Wikilink | Resuelto con | Densidad |
|----------|--------------|----------|
| `[[new_age]]` | wiki/conceptos/nueva_era.md | 17 |
| `[[ocultismo]]` | wiki/conceptos/ocultismo.md | 13 |
| `[[kundalini]]` | wiki/conceptos/kundalini.md | 14 |
| `[[reencarnacion]]` (reencarnación) | wiki/conceptos/reencarnación.md | 26 |
| `[[genio_femenino]]` | wiki/conceptos/genio_femenino.md | 12 |
| `[[mulieris_dignitatem]]` | wiki/documentos/mulieris_dignitatem.md (Documento) | 12 |
| `[[san_juan_XXIII]]` / `[[san_juan_xxiii]]` / `[[juan_xxiii]]` | wiki/personas/san_juan_xxiii.md (Persona) | 11+5+3 |
| `[[gurúes]]` | wiki/conceptos/gurúes.md | 11 |

**Retargets a artículos canónicos (12 variantes):**

| Wikilink | Retarget a |
|----------|-----------|
| `[[virtud_cardinal]]` / `[[virtud cardinal]]` | [[virtudes_cardinales]] |
| `[[virtud_cardinal_prudencia]]` | [[virtud_de_la_prudencia]] |
| `[[santa_Teresa_de_Avila]]` / `[[santa_teresa_de_avila]]` / `[[santa_teresa_de_ávila]]` | [[santa_teresa_de_jesús]] |
| `[[Edith_Stein]]` / `[[edith_stein]]` | [[beata_edith_stein]] |
| `[[infalibilidad_pontificia]]` | [[infalibilidad_papal]] |
| `[[canon_de_la_escritura]]` | [[canon_bíblico]] |
| `[[consustancial]]` | [[consustancialidad]] |
| `[[herejía_nestoriana]]` | [[nestorianismo]] |
| `[[mártires]]` | [[mártir]] |
| `[[relativismo_moral]]` | [[relativismo]] |
| `[[beatitudes]]` | [[bienaventuranzas]] |

Notas:
- Los artículos nuevos del clúster Nueva Era (nueva_era, kundalini, reencarnación,
  ocultismo, gurúes) se apoyan en el documental *Dioses de la nueva era* (DocNDE),
  Fides et Ratio, CEC 2115-2117 y NA 2.
- [[genio_femenino]] y [[mulieris_dignitatem]] se apoyan en la Recopilación de
  mensajes a las mujeres (Muj) de Juan Pablo II.
- [[san_juan_xxiii]] se apoya en los resúmenes de Ejercicios espirituales 2026,
  mensajes a las mujeres y el documento del Concilio Vaticano II.
- Los enlaces [[bautismo|bautismo]], [[ansiedad]], [[escepticismo]],
  [[espiritu_de_dios]], [[identidad]], [[proceso]], [[perfeccion]], [[pastor]],
  [[obra]], [[ritual]], [[lomos]] permanecen huérfanos por ahora (conceptos
  genéricos que requieren redacción propia o retargets no triviales).

## Sembrados por el procesamiento de Dare la vita per l'opera di un Altro (DLV) (2026-09-18)

El procesamiento de DLV (L. Giussani, *Dare la vita per l'opera di un Altro*, PerCorso vol. 6,
23 archivos, ~1.467 líneas) sembró intencionalmente (forward reference) 2 wikilinks sin artículo
propio, además de los ya registrados que sus artículos reutilizan (percorso, comunión_y_liberación).
Los 14 artículos nuevos y 19 enriquecimientos apuntan mayoritariamente a artículos existentes.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[compasión_de_cristo]]` | dare_la_vita_per_lopera_di_un_altro (documento) y esperanza (sección DLV) | la compasión de Cristo ante el llanto de la viuda de Naín (Lc 7,11-17; DLV 20, 3-25) — conexa a [[misericordia_de_dios]] |
| `[[cristo_en_cruz]]` | cristo_resucitado (wiki/conceptos/) | la muerte redentora que precede a la victoria — conexa a [[misterio_pascual]] y [[victoria_de_cristo]] |

Los huérfanos pre-registrados que DLV reutiliza (percorso, comunión_y_liberación,
conocimiento, ministerios, bien, ser_necesario, bondad_de_la_creación) no se duplican.

## Sembrados por el procesamiento de Perché la Chiesa (PLDC) (2026-09-17)

El procesamiento de PLDC (L. Giussani, *Perché la Chiesa*, PerCorso vol. 3,
8 archivos, ~1.500 líneas) sembró intencionalmente (forward reference)
4 wikilinks sin artículo propio. Son conceptos específicos de la teología
fundamental de Giussani, cubiertos por la obra pero aún sin artículo en el
wiki. El resto de wikilinks introducidos apuntan a artículos existentes
(iglesia, convivenza, pretesa_cristiana, milagro, fiat, etc.).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[percorso]]` | perché_la_chiesa (documento), 01_perché_la_chiesa, 07_parte_quarta (resúmenes) | el itinerario tripartito de Giussani: Il senso religioso, All'origine della pretesa cristiana, Perché la Chiesa; «piedras miliarias del caminar razonable» (homo viator) |
| `[[centuplo]]` | 07_parte_quarta (resumen); *céntuplo* citado en perché_la_chiesa | la promesa de Mc 10,29-30 como criterio al culmine: experiencia de plenitud sin parangón verificable en quien acepta el itinerario cristiano |
| `[[cristo_metodo]]` | 05_sezione_seconda (resumen) | «Cristo non è la verità»: Cristo como método con que la verdad (el Verbo) se comunicó; analogía con la Iglesia como método con que Cristo se comunica |
| `[[verifica]]` | índice PLDC; *verificación* en resúmenes PLDC | la verificación de la pretesa cristiana en la experiencia: el lugar humano de la comprobación («dal frutto si conosce l'albero») |

Notas:
- `[[merito]]` (PLDC, unidad como impostación de la vida) se retargeta a
  `[[mérito]]` (canónico: wiki/conceptos/mérito.md) junto con la instancia
  previa en voluntad_de_cristo.
- `[[esperienza_elementale]]` (índice PLDC) se retargeta a
  `[[experiencia elemental]]` (canónico: wiki/conceptos/experiencia_elemental.md,
  ya usado por SR).

## Sembrados por los resúmenes de God Is Near Us (GINU) (2026-09-14)

Al completar los 15 resúmenes de `god_is_near_us_capitulos` (Joseph
Ratzinger / Benedicto XVI, *God Is Near Us: The Eucharist, the Heart of
Life*) se sembraron intencionalmente (forward reference) 7 wikilinks sin
artículo propio. La mayoría son conceptos técnicos de la eclesiología
eucarística y la escatología de Ratzinger, cubiertos por la obra pero aún
sin artículo en el wiki. El resto de wikilinks introducidos apuntan a
artículos existentes (presencia_real, transustanciación, adoración_eucarística,
misterio_pascual, cuerpo_místico, vida_eterna, etc.).

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[catolicismo]]` | 12_a_church_of_all_times_and_places (resumen) | el catolicismo como superación de los propios límites hacia la Iglesia de todos los tiempos y lugares (GINU 11); incluye 1 Cor 10,17 |
| `[[dios_con_nosotros]]` | 01_introduction, 14_my_joy_is_to_be_in_thy_presence (resúmenes) | horizonte amplio del libro: Dios Trinidad sale a nuestro encuentro, «Emmanuel»; la presencia de Dios junto al hombre fundada en la encarnación (Mt 1,23) |
| `[[iglesia_del_sufrimiento]]` | 03_gods_yes_and_his_love_are_maintained_even_in_death (resumen) | los testigos que dan credibilidad a Cristo; el sufrimiento como lugar eclesial de comunicación de la fe |
| `[[sinagoga]]` | 05_banquet_of_the_reconciledfeast_of_the_resurrection (resumen) | liturgia de la palabra junto al culto del Templo; la composición del culto cristiano entre sinagoga y Eucaristía |
| `[[statio]]` | 05_banquet_of_the_reconciled, 09_standing_before_the_lord (resúmenes) | *statio*: reunión del pueblo en torno a un obispo y un altar; raíz del Corpus Christi; *statio urbis* romana |
| `[[sustancia]]` | 06_the_presence_of_the_lord_in_the_sacrament (resumen) | lo que la Iglesia quiso decir con el término en la transustanciación: el fundamento profundo del ser, no los *quanta* mensurables (anti-reduccionismo) |
| `[[transignificación]]` | 06_the_presence_of_the_lord_in_the_sacrament (resumen) | posición rechazada como insuficiente (simple «cambio de uso»); la Eucaristía como lo más real; contrasta con transustanciación |

Notas:
- `[[reencarnación]]` (GINU 13, resumen: regreso de imágenes arcaicas con la
  decadencia de la fe en el Dios vivo) y `[[utopía]]` (GINU 13: contraposición
  entre utopía y esperanza escatológica, el fruto de Tántalo) ya estaban
  registrados (EAC-19 y 14_catequesis_de_jesús/06); enriquecen sin duplicar.
- Los wikilinks a los resúmenes (`[[01_introduction]]`…`[[15_list_of_sources]]`)
  resuelven contra `wiki/Resúmenes/god_is_near_us_capitulos/` y no se
  registran como huérfanos.

## Sembrados y resueltos por el procesamiento de Il Volto dei Santi vol. III (VdS) (2026-09-14)

El procesamiento de VdS (A. M. Sicari, 12 archivos, ~2.055 líneas) resolvió
los siguientes huérfanos creando artículos nuevos:

| Wikilink | Resuelto con |
|----------|--------------|
| `[[beato_angelo_paoli]]` | wiki/personas/beato_angelo_paoli.md |
| `[[venerable_francesco_paolo_gravina]]` | wiki/personas/venerable_francesco_paolo_gravina.md |
| `[[san_charbel_makhlouf]]` | wiki/personas/san_charbel_makhlouf.md |
| `[[beato_giovanni_fausti]]` | wiki/personas/beato_giovanni_fausti.md |
| `[[beato_paolo_manna]]` | wiki/personas/beato_paolo_manna.md |
| `[[paolo_takashi_nagai]]` | wiki/personas/paolo_takashi_nagai.md |
| `[[beato_stefan_wyszyński]]` | wiki/personas/beato_stefan_wyszyński.md |
| `[[beata_sandra_sabattini]]` | wiki/personas/beata_sandra_sabattini.md |
| `[[il_volto_dei_santi]]` | wiki/documentos/il_volto_dei_santi.md |

Huérfanos sembrados intencionalmente por VdS (forward references,
conceptos cubiertos por la fuente aún sin artículo):

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[carmelo]]` | 1 | la Orden del Carmelo y su fecundidad «mística y caritativa» (Merton, Balthasar; Paoli, VdS 1) |
| `[[conformidad_con_cristo]]` | 2 | «essere un altro Cristo... una sola strada: quella del Calvario» (Charbel, VdS 4); «Come Gesù» de Daher; complementa a [[conformación_a_cristo]] si existe |
| `[[cuerpo_y_resurrección]]` | 1 | el cuerpo «proprietà sacra di Dio... deve ritornare in vita come corpo glorioso» (Nagai, VdS 7); complementa a [[resurrección_de_la_carne]] |
| `[[libertad_de_la_iglesia]]` | 1 | el «Non possumus!» de Wyszyński: «Non possiamo immolare le cose di Dio sugli altari di Cesare» (VdS 8) |
| `[[nostra_aetate]]` | 1 | Fausti como precursor del diálogo islamo-cristiano que la declaración conciliar oficializa (VdS 5) |
| `[[vía_crucis]]` | 1 | la instituida por Paoli en el Coliseo (VdS 1); ya existe [[vía_sacra]]/[[viacrucis]] como variante a verificar |
| `[[resumen_vds_*]]` (12) | 12 | resúmenes pendientes de la fase 9 del flujo; se resolverán con los resúmenes por capítulo |

Notas:
- `[[santa_teresa_de_lisieux]]` y `[[beato_carlo_acutis]]` resuelven contra
  artículos existentes en wiki/personas/ (enriquecidos con VdS en esta sesión).
- `[[san_carlo_acutis]]` no se ha sembrado aún: el artículo existente lleva
  el título «beato» (anterior a la canonización de 7-IX-2025); renombrado
  pendiente, registrado en `progreso/VdS_progress.md`.

## Resueltos por el procesamiento de Ritratti di santi (RdS) (2026-09-14)

El procesamiento de RdS (13 capítulos, ~2.621 líneas) resolvió los
siguientes huérfanos creando artículos nuevos:

| Wikilink | Resuelto con |
|----------|--------------|
| `[[benedetta_bianchi_porro]]` | wiki/personas/benedetta_bianchi_porro.md |
| `[[san_camilo_de_lelis]]` | wiki/personas/san_camilo_de_lelis.md (fusión de `san_camillo_de_lellis`, 2026-11-06) |
| `[[san_giuseppe_benedetto_cottolengo]]` | wiki/personas/san_giuseppe_benedetto_cottolengo.md |
| `[[santa_maría_goretti]]` | wiki/personas/santa_maría_goretti.md |
| `[[ritratti_di_santi]]` | wiki/documentos/ritratti_di_santi.md |
| `[[devoción_mariana]]` | wiki/conceptos/devoción_mariana.md |
| `[[muerte_cristiana]]` | wiki/conceptos/muerte_cristiana.md |
| `[[cultura_de_la_muerte]]` | wiki/conceptos/cultura_de_la_muerte.md |
| `[[humanismo_cristiano]]` | wiki/conceptos/humanismo_cristiano.md |
| `[[dignidad_de_la_persona_enferma]]` | wiki/conceptos/dignidad_de_la_persona_enferma.md |
| `[[obras_de_caridad]]` | wiki/conceptos/obras_de_caridad.md |
| `[[sistema_preventivo]]` | wiki/conceptos/sistema_preventivo.md |
| `[[amorevolezza]]` | wiki/conceptos/amorevolezza.md |
| `[[fidelidad_al_papa]]` | wiki/conceptos/fidelidad_al_papa.md |

Huérfanos sembrados intencionalmente por RdS (forward references,
conceptos cubiertos por la fuente aún sin artículo):

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[cristo_en_nosotros]]` | 1 | **RESUELTO (2026-09-14, sesión VdS)**: wiki/conceptos/cristo_en_nosotros.md — Gal 2,20 vivido como experiencia (Benedetta Bianchi Porro, RdS 3); contra el «narcótico espiritual»; pareja con cristo_en_los_pequeños |
| `[[cristo_en_los_pequeños]]` | 1 | **RESUELTO (2026-09-14, sesión VdS)**: wiki/conceptos/cristo_en_los_pequeños.md — «I poveri infermi sono pupilla et cuore di Dio» (Camillo, RdS 4); «I poveri sono Gesù, non una sua immagine» (Cottolengo, RdS 9); Mt 25,40; distinción presencia real ≠ metáfora devota |
| `[[muerte_a_sí_mismo]]` | 1 | vivere = «morire a se stessi per vivere a Gesù Cristo crocifisso nei malati» (Camillo, RdS 4); complementa [[muerte_a_si_mismo]]/
      muertos al pecado (Rm 6) |
| `[[sacrificio_expiatorio]]` | 1 | la ofrenda de Edith Stein como «vittima espiatrice per la vera pace» y «piccola Ester» (RdS 5) |
| `[[beata_pierina_morosini]]` | 1 | **RESUELTO (2026-09-14)**: wiki/personas/beata_pierina_morosini.md — obrera bergamasca (Gandino), martirizada 1947, beatificada por JPII 4-X-1987 junto a Antonia Mesina (RdS 11) |
| `[[beata_antonia_mesina]]` | 1 | **RESUELTO (2026-09-14)**: wiki/personas/beata_antonia_mesina.md — joven de Orgosolo, martirizada 1935, beatificada por JPII 4-X-1987 (RdS 11) |
| `[[santa_agnes_de_roma]]` | 1 | **RESUELTO (2026-09-14)**: wiki/personas/santa_agnes_de_roma.md — arquetipo hagiográfico de la virgen mártir (c. 304) del que María Goretti es la «Santa Agnese del secolo XX» (RdS 11); también memoria particular de la Legión (GLit-2024 n. 31) |
| `[[san_juan_de_dios]]` | 1 | antecedente hospitalario de Camillo de Lellis (Ver también, RdS 4) |
| `[[san_vicente_de_paul]]` | 1 | modelo caritativo que Cottolengo lee en su crisis vocacional (RdS 9); también S. Vincenzo de Paoli paralelo a don Bosco (RdS 7) |
| `[[educación_cristiana]]` | — | RESUELTO: el artículo existente fue completado con secciones RdS (Mamma Margherita, Goretti, Moro, Bosco) |
| `[[domenico_savio]]` | 1 | discípulo de don Bosco: «qui facciamo consistere la santità nello stare molto allegri» (RdS 7) |
| `[[maría_auxiliadora]]` | 1 | ya existía como artículo; verificado (RdS 7: Santuario de María Ausiliatrice) — no huérfano |

Notas:
- `[[santa_maria]]` (16 referencias previas) sigue siendo la forma canónica
  para la Virgen; `[[santa_maría_goretti]]` es un filename distinto (persona)
  y no colisiona.
- `[[giussani]]` y `[[GS]]` (movimiento juvenil de Acción Católica italiana,
  contexto de Benedetta, RdS 3) no se sembraron: el índice de la fuente los
  registra como contexto biográfico; a la espera de artículos sobre
  Luigi Giussani (ya referenciado en AED/SR) y GS.
- Los wikilinks `[[beata_edith_stein]]`, `[[san_francisco_de_asís]]`,
  `[[san_juan_bosco]]`, `[[san_juan_maría_vianney]]`, `[[san_maximiliano_kolbe]]`,
  `[[tomás_moro]]`, `[[santa_teresa_de_lisieux]]` resuelven contra artículos
  existentes en wiki/personas/ (enriquecidos con RdS en esta sesión).

## Sembrados por el procesamiento de All'origine della pretesa cristiana (ODPC) (2026-09-15)

El procesamiento completo de ODPC (Giussani, PerCorso vol. 2 — 14 archivos, 20 conceptos nuevos, 30 enriquecimientos) siembra **1 huérfano nuevo**:

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[inviolabilidad]]` | 1 | Nota de creación del hombre a imagen de Dios en dependencia_de_dios (ODPC 1: la dependencia como contenido de la religiosidad y de la moralidad); la dignidad inviolable de la persona. Candidato a artículo propio junto a dignidad_humana. |

Notas de la sesión:
- `[[utopía]]` — sembrado previamente por EAC-19 — queda **resuelto** con la creación de su artículo en esta sesión.
- Los enlaces con variante canónica se retargetaron: `[[religiosidad]]`→`[[religiosidad_natural]]`, `[[autosuficiencia]]`→`[[soberbia]]`, `[[omnisciencia_de_cristo]]`→`[[omnisciencia]]`, `[[pedagogía]]`→`[[pedagogía_religiosa]]`, `[[historia]]`→`[[teología_de_la_historia]]`, `[[realismo_cristiano]]`→`[[realismo]]`, `[[historia_de_las_religiones]]`→`[[religiones]]`, `[[primeros_mandamientos]]`→`[[primer_mandamiento]]`, `[[dependencia_recíproca]]`→`[[comunión]]`, `[[resurrección_de_jesús]]`→`[[resurrección_de_cristo]]`, `[[comunión_y_liberación]]`→`[[comunione_e_liberazione]]` (artículo existente), `[[preexistencia_de_cristo]]`→`[[preexistencia_del_verbo]]` (fusión de duplicado).
- `[[vertigine_dell_esistencia]]` era typo de `[[vertigine_dell_esistenza]]` (corregido en misterio y exigencia_de_revelación).
- Los wikilinks `[[cristología_joánica]]`, `[[persona_del_hijo]]`, `[[segunda_persona_de_la_trinidad]]`, `[[razón]]`, `[[fe]]`, `[[atención]]`, `[[conciencia]]`, `[[cruz]]`, `[[misterio_pascual]]`, `[[eucaristía]]`, `[[caridad]]`, `[[virginidad]]`, `[[matrimonio]]`, `[[egoísmo]]`, `[[moralismo]]`, `[[idolatría]]`, `[[humildad]]`, `[[asombro]]`, `[[dominio_de_sí]]`, `[[libertad_de_indiferencia]]`, `[[preferencia_por_cristo]]`, `[[afección]]`, `[[morada]]`, `[[compañía]]`, `[[sacrificio]]`, `[[oración]]`, `[[milagros_de_jesús]]`, `[[resurrección]]`, `[[historia_de_la_salvación]]` resuelven contra artículos existentes.

## Sembrados por el procesamiento de St Thomas Aquinas: Teacher of Truth (STA) (2026-09-15)

El procesamiento completo de STA (Selman, T&T Clark 1992 — 14 archivos, 1 artículo descriptivo, persona enriquecida, 68 conceptos enriquecidos, 14 resúmenes) siembra **6 huérfanos nuevos**:

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[bautismo|bautismo]]` | 1 | Los misterios de la vida de Cristo en el resumen 09_8_christ (STA 08: el bautismo como ejemplo, cielos abiertos, revelación de la Trinidad, hijos adoptivos). Candidato a artículo propio dentro del bloque de misterios de Cristo. |
| `[[comunicatio_idiomatum]]` | 1 | La comunicación de las propiedades en el resumen 09_8_christ (STA 08: «Dios nació», «Dios fue crucificado»; León Magno, Ep. 28 a Flaviano). El contenido está cubierto por [[encarnación]] (sección STA); artículo latino específico pendiente. |
| `[[conservación_de_las_criaturas]]` | 1 | La conservación como continuidad de la acción creadora en el resumen 05_4_creation (STA 04: ni relojero ni intervención; «quita la causa y no hay efecto»). El contenido está cubierto por [[creación]] (sección STA). |
| `[[inmutabilidad]]` | 1 | Atributo divino mencionado en la primera vía (resumen 03_2_god: «si Dios fuera mudable, habría en Él potencia y se quitaría su simplicidad»). Candidato a artículo propio junto a simplicidad_de_dios. |
| `[[simplicidad_de_dios]]` | 1 | La simplicidad como fundamento de la incomprehensibilidad y de la identidad de esencia y existencia (resumen 04_3_analogy). Candidato a artículo propio; contenido cubierto parcialmente por [[esencia_y_existencia]]. |
| `[[f_j_selman]]` | 1 | Autor de la fuente STA; bio mínima en el resumen 01_preface (Cambridge 1992; agradecimientos a Nichols, Foster, Geach). Persona pendiente. |

Notas de la sesión:
- Conceptos sin artículo citados desde el índice de la fuente ([[cinco_vías]], [[nombres_de_dios]], [[existencia_intencional]], [[misterios_de_cristo]], [[alma_y_cuerpo]]) se integraron como contenido de los artículos canónicos ([[existencia_de_dios]], [[analogía]], [[abstracción]], [[encarnación]], [[alma]]) y no se enlazan como huérfanos desde los artículos.
- Los wikilinks [[alcuino_de_york]], [[beato_de_liébana]], [[voto_de_caridad]], [[maternidad_divina_de_maría]], [[participación_en_la_naturaleza_divina]], [[epistemología_tomista]], [[mision]], [[filiación_divina_de_cristo]], [[concilio_de_roma_382]] aparecen en archivos STA tocados (adopcionismo, caridad, verbo_mental, misiones_divinas, nestorianismo, divinización) pero fueron sembrados por sesiones anteriores: ya figuraban en el registro acumulativo o en el detector general.

## Sembrados por el procesamiento de Sexualidad humana: verdad y significado (SHVS) (2026-09-15)

El procesamiento completo de SHVS (Pontificio Consejo para la Familia, 8-XII-1995 — 21 archivos, 1 artículo descriptivo, 4 conceptos nuevos, 61 conceptos enriquecidos, 19 resúmenes) siembra **3 huérfanos nuevos**:

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[espíritu_encarnado]]` (resuelto) | — | Creado como artículo en esta sesión (`wiki/conceptos/espíritu_encarnado.md`). No queda como huérfano; se lista solo para trazabilidad. |
| `[[cinco_mandamientos]]` (resuelto) | — | Retargetado a [[mandamientos]] (canónico) en aborto.md. |
| `[[donación_mutua]]` (resuelto) | — | Retargetado a [[donación_de_sí]] (canónico) en masculinidad_y_feminidad. |
| `[[unión_conyugal]]` (resuelto) | — | Retargetado a [[acto_conyugal]] (canónico) en significado_esponsal_del_cuerpo. |
| `[[transmisión_de_la_vida]]` (retirado) | — | Link retirado de significado_esponsal_del_cuerpo (el concepto está cubierto por [[procreación]]). |
| `[[familia_cristiana]]` | ya registrado | Ya figuraba en el registro acumulativo. |
| `[[voto_de_caridad]]` | ya registrado | Ya figuraba en el registro acumulativo (aparece ahora también en caridad.md). |
| `[[corazon]]` | ya registrado | Variante sin acento ya registrada. |

Notas de la sesión:
- Los 19 wikilinks a los resúmenes ([[01_introducción]]…[[19_conclusion]]) resuelven por nombre dentro de `wiki/Resúmenes/sexualidad_humana_verdad_y_significado/` (convención Obsidian, igual que AED/STA): no son huérfanos.
- [[contracepción]] (huérfano ya registrado desde la sesión 23 de un archivo anterior) fue retargetado a [[anticoncepción]] (canónico) en los artículos nuevos apertura_a_la_vida y pubertad.
- [[espíritu_encarnado]], [[años_de_la_inocencia]], [[pubertad]] y [[apertura_a_la_vida]] se crearon como artículos en esta sesión: eran huérfanos sembrados por el índice de la fuente y quedan resueltos.
- La sección SHVS usa el código de fuente «SHVS» con numeración de párrafos (SHVS n), que no es wikilink.

## Sembrados por los resúmenes de Affezione e dimora (AED) (2026-09-17)

Al completar los 36 resúmenes de `Affezione_e_dimora-Volume_5-Luigi_Giussani`
(Luigi Giussani, PerCorso vol. 5 — charlas de sobremesa a los *Memores
Domini*, 1990-1995) se sembraron intencionalmente (forward references)
**27 wikilinks sin artículo propio** (28 originales menos
`[[virtud_de_la_tristeza]]`, retirado por rotulación errónea — ver nota al
final). Son conceptos giussanianos con peso
propio en la fuente. El resto de wikilinks introducidos apuntan a artículos
existentes (presencia_de_cristo, preferencia_por_cristo, afección,
capacidad_afectiva, morada, compañía, etc.) o a huérfanos ya registrados.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[acción_del_espíritu_santo]]` | 35_sul_nostro_fragile_s (resumen) | la obra que el Espíritu edifica sobre la fragilidad del «sí» (AED 35) |
| `[[amor_ágape]]` | 28_il_legame_pi_forte, 29_al_cuore_dellapparenza (resúmenes) | el amor que atraviesa todas las condiciones y permanece, más fuerte que cualquier repugnancia; la perspectiva última: dejarse atraer hasta el corazón de la apariencia, que es Cristo (AED 28-29). Converge con caridad |
| `[[amor_virginal]]` | 05_se_avesse_avuto_tempo_da_perdere (resumen) | el amor de José por María, más potente que el amor ordinario; un modo más potente con que el Ser se comunica al hombre (AED 05). Complementa a virginidad |
| `[[atarassia]]` | 07_incollamenti_e_strappi (resumen) | la imperturbabilidad estoica como falsa solución a la fragilidad afectiva (AED 07) |
| `[[crisis_de_la_paternidad]]` | 07_incollamenti_e_strappi (resumen) | el rechazo moderno de la paternidad y la tradición (AED 07) |
| `[[domanda_esenziale]]` | 31_la_radice_della_compagnia, 32_la_lotta_di_tersite (resúmenes) | la insatisfacción (Camus, Kafka) como lo primero positivo pero no cosa entera: le falta la domanda; todos los problemas se reducen a uno: si Dios se ha hecho carne y continúa como presencia (AED 31-32). Forma italiana conservada del índice |
| `[[encuentro_con_dios]]` | 26_un_luogo, 27_per_la_tua_corsa_nel_mondo (resúmenes) | el encuentro con Dios posible solo mediante la modalidad que Él establece: un hombre concreto, Jesús; el Misterio solo se entiende si Él mismo habla de sí (AED 26-27). Matiz del método frente a encuentro_con_cristo |
| `[[esigenze_originali]]` | 07_incollamenti_e_strappi (resumen) | las exigencias originales del corazón como criterio de juicio ante las atracciones (AED 07) |
| `[[ideal_cristiano]]` | 34_un_altro_mondo (resumen) | el ideal por el que vale la pena dar la vida (AED 34) |
| `[[identificación_con_cristo]]` | 35_sul_nostro_fragile_s (resumen) | la immedesimazione con Cristo, de la que resulta herederos de la promesa (AED 35) |
| `[[incapacidad_humana]]` | 05_se_avesse_avuto_tempo_da_perdere, 12_la_preferenza_per_cristo (resúmenes) | el pecado más grave contra la propia vida es insistir en el propio mal; la condición existencial del hombre sin Cristo (AED 05, 12) |
| `[[inmanencia_y_trascendencia_de_dios]]` | 23_la_distanza__esser_dentro (resumen) | la distancia de Dios es estar dentro: la trascendencia como intimidad (midollo) de las cosas (AED 23) |
| `[[madurez_cristiana]]` | 17_laffermazione_amorosa, 32_la_lotta_di_tersite (resúmenes) | la madurez como afirmación de la unidad de la vida: el justo coincide con la letizia; cómo se vuelve adulto: fe, esperanza, posesión/amor (AED 17, 32). Complementa a madurez_espiritual / madurez_afectiva |
| `[[memores_domini]]` | 03_nota_per_la_lettura, 36_legenda (resúmenes) | asociación eclesial nacida en Comunión y Liberación, reconocida por la Santa Sede; los miembros viven la virginidad en la vida laical; destinatarios de las *Tischreden* (AED 03, 36) |
| `[[mundanidad]]` | 12_la_preferenza_per_cristo (resumen) | la mentalidad mundana opone lo real a su verdad (AED 12). Matiz giussaniano frente a mundanidad_espiritual |
| `[[naturaleza_del_corazón]]` | 17_laffermazione_amorosa (resumen) | la naturaleza del corazón es simpatía original al ser, a la vida (AED 17) |
| `[[pasión_por_el_mundo]]` | 15_il_cuore_della_questione (resumen) | el pecado más grave es la falta de pasión por el mundo, la ausencia de misión y de testimonio (AED 15) |
| `[[política]]` | 19_per_rendere_vero_2 (resumen) | la política por su naturaleza es un compromiso (Ratzinger); la razón de una elección política para el cristiano es la libertad de la Iglesia (AED 19) |
| `[[preferencia]]` | 07_incollamenti_e_strappi, 09_limplicazione_totalizzante, 13_non__un_pretesto, 24_preferenza_e_segno (resúmenes) | la preferencia como reconocimiento ingenuo de la belleza; cada persona es el punto en que el Misterio te prefiere; el signo preferencial como misericordia pedagógica (AED 07, 09, 13, 24). Concepto general distinto de preferencia_por_cristo |
| `[[protagonismo_cristiano]]` | 08_perché_mi__data_questa_umanit (resumen) | la llamada a ser «primer agente», generador de la propia vida (AED 08) |
| `[[realización_de_sí]]` | 16_secondo_larmonia_generale, 17_laffermazione_amorosa (resúmenes) | la realización de sí viene después y a través del sacrificio; «ci sono le cose» afirmado con toda la persona (AED 16-17) |
| `[[reserva_afectiva]]` | 20_situazione_temporalesca (resumen) | la reserva enquistada es un «no» a la vocación, como Adán y Eva (Gen 3,5); lo tolerado tiende a hacerse hegemónico (AED 20) |
| `[[revolución_cristiana]]` | 24_preferenza_e_segno (resumen) | las cosas más humanas (el amor, la búsqueda del verdadero, el estupor del bello) son revolucionadas sin destruirse (AED 24) |
| `[[seriedad_cristiana]]` | 18_per_rendere_vero_1, 19_per_rendere_vero_2 (resúmenes) | «la vita è una cosa seria»: solo el infinito o el nulla; la seriedad de la vida es el amor a esta Presencia (AED 18-19) |
| `[[tischreden]]` | 01_quasi_tischreden, 02_dialoghi_a_tavola (resúmenes) | las charlas de sobremesa que titulan la serie («Quasi Tischreden»), homenaje a las *Tischreden* de Lutero; más de doscientos encuentros semanales con jóvenes de los Memores Domini desde 1990 (AED 01-02) |
| `[[unidad_y_comunión]]` | 33_la_discrezione (resumen) | el milagro del mundo es la unidad; el Tú se conoce y se ama en el articularse del actuar en casa (AED 33) |
| `[[vacío_existencial]]` | 18_per_rendere_vero_1 (resumen) | cada acción, al terminar, deja un vacío; el grido ante el vacío (AED 18; Carducci, «Su Monte Mario») |

Nota de corrección (2026-09-17): se eliminó el wikilink `[[virtud_de_la_tristeza]]`
(rotulación errónea de AED 24). La fuente dice «Deve prevalere una tristezza,
se uno è sincero»: no existe tal "virtud"; el concepto correcto es
`[[tristeza]]` (artículo canónico existente), enriquecido con la perspectiva
de AED 24. El wikilink del resumen `24_preferenza_e_segno.md` se actualizó a
`[[tristeza]]`.

Retargets aplicados (no se siembran como huérfanos, conforme a la convención
de variantes del skill wiki-links):
- `[[cristo_en_mí]]` → `[[cristo_en_nosotros]]` (Gal 2,20: «Vivo, non io, sei Tu che vivi in me», AED 31).
- `[[cristo_presente]]` → `[[presencia_de_cristo]]` (artículo canónico de AED; *Magister adest*, la fe como ser-captado por Cristo, AED 22, 23, 31).
- `[[fraternidad_cristiana]]` → `[[fraternidad]]` (compañías totalmente libres que se ayudan a caminar hacia Dios, AED 22).
- `[[pueblo_bíblico]]` → `[[pueblo_elegido]]` (la historia hebraica como signo histórico y su método: la scelta y la fidelidad a la alianza, AED 24).

Notas:
- `[[libertad_de_la_iglesia]]` (AED 19) ya estaba registrado con 5
  referencias; enriquece sin duplicar.
- Los wikilinks a los resúmenes (`[[01_quasi_tischreden]]`…`[[36_legenda]]`)
  resuelven contra `wiki/Resúmenes/Affezione_e_dimora-Volume_5-Luigi_Giussani/`
  y no se registran como huérfanos.

## Resueltos por cobertura de alta densidad (lote 1, 2026-09-17)

Trabajo de huérfanos de mayor densidad del re-auditorio del detector
(3547 huérfanos únicos el 2026-09-17). El lote 1 resuelve los 5 wikilinks
más repetidos, conforme a la convención de variantes del skill wiki-links
(retarget a la forma canónica de un artículo existente) y de artículos
combinados del Vocabulario de Teología Bíblica (creación):

| Wikilink | Referencias | Resuelto con |
|----------|-------------|--------------|
| `[[reino]]` | 120 | Retarget a `[[reino_de_dios]]` (canónico) |
| `[[siervo_de_yahveh]]` | 89 | Retarget a `[[siervo_de_yahvé]]` (canónico) |
| `[[dia_domini]]` | 72 | Retarget a `[[día_del_señor]]` (canónico) |
| `[[prueba_tentacion]]` | 62 | Retarget a `[[prueba_y_tentación]]` (canónico) |
| `[[penitencia_conversion]]` | 63 | Creación de `wiki/conceptos/penitencia_y_conversión.md` (entrada VocTeoBib 205 «Penitencia - Conversión»), retarget de la variante |

Notas:
- `[[penitencia_y_conversión]]` es el artículo combinado que sigue la
  entrada única del VocTeoBib; se enlaza desde `[[penitencia]]` y
  `[[conversión]]` sin duplicar su contenido.
- Los retargets se aplicaron con `/tmp/opencode/retarget.py` (reemplazo
  de `[[variante]]`→`[[canónico]]` y `[[variante|texto]]`→`[[canónico|texto]]`,
  matching sin acentos, ignorando `index.md` y `huérfanos.md`). No quedan
  referencias a las variantes fuera del registro.

## Resueltos por cobertura de alta densidad (lote 2, 2026-09-17)

Continuación del trabajo de huérfanos de mayor densidad. El lote 2 resuelve
5 wikilinks más, todos retargets a la forma canónica de artículos existentes
(convención de variantes del skill wiki-links):

| Wikilink | Referencias | Resuelto con |
|----------|-------------|--------------|
| `[[satan]]` | 56 | Retarget a `[[satanás]]` (canónico) |
| `[[imagen]]` | 45 | Retarget a `[[imagen_de_dios]]` (canónico) |
| `[[liberacion_libertad]]` | 41 | Retarget a `[[liberación_y_libertad]]` (canónico) |
| `[[babel_babilonia]]` | 38 | Retarget a `[[babel]]` (canónico) |
| `[[bestia_bestias]]` | 37 | Retarget a `[[bestia]]` (canónico) |

Nota: `[[liberacion_libertad]]` era la variante sin acentos de
`[[liberación_y_libertad]]`, artículo ya existente; no se creó nuevo.

## Resueltos por cobertura de alta densidad (lote 3, 2026-09-17)

Continuación del trabajo de huérfanos de mayor densidad. El lote 3 resuelve
5 wikilinks más, todos retargets a la forma canónica de artículos existentes
(convención de variantes del skill wiki-links):

| Wikilink | Referencias | Resuelto con |
|----------|-------------|--------------|
| `[[enfermedad_curacion]]` | 34 | Retarget a `[[enfermedad_y_curación]]` (canónico) |
| `[[puro]]` | 27 | Retarget a `[[pureza]]` (canónico; la entrada VocTeoBib «Puro» ya está integrada como sección de pureza.md) |
| `[[iglesia_catolica]]` | 26 | Retarget a `[[iglesia]]` (canónico) |
| `[[san_juan_pablo_ii]]` | 20 | Retarget a `[[juan_pablo_ii]]` (canónico) |
| `[[congregacion_para_la_doctrina_de_la_fe]]` | 19 | Retarget a `[[dicasterio_para_la_doctrina_de_la_fe]]` (canónico) |

Nota: `[[puro]]` no se creó como artículo porque duplicaría `[[pureza]]`,
cuyo artículo ya recoge la trayectoria bíblica de la entrada «Puro» del
VocTeoBib (pureza cultual → moral → NT).

## Resueltos por cobertura de alta densidad (lote 4, 2026-09-17)

Continuación del trabajo de huérfanos de mayor densidad. El lote 4 resuelve
5 wikilinks: 3 retargets a la forma canónica de artículos existentes y 2
creaciones de artículo (convención de variantes del skill wiki-links y
artículos de concepto con peso propio):

| Wikilink | Referencias | Resuelto con |
|----------|-------------|--------------|
| `[[noche]]` | 18 | Creación de `wiki/conceptos/noche.md` (entrada VocTeoBib 181, simbolismo bíblico de la noche) |
| `[[santa_maria]]` | 16 | Retarget a `[[maría]]` (canónico; las refs eran `[[santa_María]]`, que normalizan a santa_maria) |
| `[[dignidad_de_la_persona_humana]]` | 15 | Retarget a `[[dignidad_de_la_persona]]` (canónico) |
| `[[hinduismo]]` | 15 | Creación de `wiki/conceptos/hinduismo.md` (NA 2, UDE, Documental Dioses de la nueva era) |
| `[[vigna]]` | 15 | Retarget a `[[viña]]` (canónico) |

Notas:
- `[[noche]]` enlaza con los artículos existentes [[noche_oscura]],
  [[noche_del_sentido]] y [[noche_del_espíritu]] como transposición mística
  del simbolismo bíblico, sin duplicarlos.
- `[[santa_maria]]` se detecta por normalización NFD de `[[santa_María]]`
  (16 refs en los resúmenes «Recopilación de mensajes a las mujeres — Juan
  Pablo II»); el canónico `[[maría]]` es el artículo sobre la Virgen en
  `wiki/conceptos/`.

## Resueltos por cobertura de alta densidad (lote 5, 2026-09-17)

Quinto lote del trabajo de huérfanos de mayor densidad. Resuelve 5 wikilinks:
4 retargets a la forma canónica de artículos existentes y 1 creación de
artículo (convención de variantes del skill wiki-links):

| Wikilink | Referencias | Resuelto con |
|----------|-------------|--------------|
| `[[discipulos_de_cristo]]` | 14 | Retarget a `[[discípulo]]` (canónico) |
| `[[santa_misa]]` | 14 | Retarget a `[[misa]]` (canónico); también la variante con espacio `[[Santa Misa]]` (11 refs) |
| `[[santisimo_sacramento]]` | 14 | Retarget a `[[eucaristía]]` (canónico) |
| `[[yoga]]` | 14 | Creación de `wiki/conceptos/yoga.md` (Documental Dioses de la nueva era) |
| `[[maria_santisima]]` | 13 | Retarget a `[[maría]]` (canónico) |

Notas:
- La variante `[[Santa Misa]]` (espacio y mayúscula) se normalizó a
  `[[misa]]` en 6 archivos de resumen (TPC y Para_encuentro_profesores).
- `[[santisimo_sacramento]]` se detecta por normalización NFD de
  `[[santísimo_sacramento]]`; el canónico `[[eucaristía]]` ya posee
  sección sobre el sacramento y su culto.
- `[[yoga]]` enlaza con los huérfanos sembrados [[kundalini]] y [[new_age]]
  (que permanecen pendientes de artículo) sin crearlos en este lote.

## Sembrados por los resúmenes de El amor es más fuerte — Álvaro Corcuera (LC) (2026-09-18)

Al completar los 14 resúmenes de la antología «¡El amor es más fuerte!» del
P. Álvaro Corcuera, L.C. (fuente LC-2015) se sembraron (forward references)
**5 wikilinks sin artículo propio** como tracker de artículos futuros.

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[sentido_de_eternidad]]` | 04_capítulo_3_el_artífice_de_nuestra_santificación, 05_capítulo_4_eucaristía, 08_capítulo_7_la_oración_en_nuestra_vida (resúmenes) | «somos ciudadanos del cielo» y peregrinos; cada momento es momento de salvación (EAE 04, 05, 08). Concepto medular de la espiritualidad de Álvaro Corcuera. |
| `[[amor_a_la_iglesia]]` | 07_capítulo_6_amor_apasionado_a_la_iglesia (resumen) | el amor apasionado a la Iglesia que titula el capítulo 6 (EAE 07). |
| `[[madre_del_buen_consejo]]` | 06_capítulo_5_la_santísima_virgen (resumen) | invocación mariana en el capítulo sobre la Virgen (EAE 06). Complementa a advocaciones_marianas. |
| `[[cofundadores_legionarios]]` | 14_capítulo_13_legión_y_regnum_christi (resumen) | los legionarios que formaron la primera comunidad; el texto insiste en que la Legión no es «obra humana» (EAE 14). Artículo futuro legionario. |
| `[[ángelus]]` | 06_capítulo_5_la_santísima_virgen (resumen) | la oración mariana del Ángelus en la vida de oración (EAE 06). |

Notas:
- Ya estaban registrados: `[[votos_religiosos]]` (4 refs, ahora también 12_capítulo_11_algunas_virtudes_y_los_votos), `[[mandamiento_nuevo]]` (4 refs, ahora también 05_capítulo_4_eucaristía), `[[vocaciones]]` (3 refs, ahora también 07_capítulo_6_amor_apasionado_a_la_iglesia), `[[sacramento_universal_de_salvación]]` (2 refs, ahora también 07_capítulo_6_amor_apasionado_a_la_iglesia).
- El wikilink `[[benedicencia y la humildad]]` de 13_capítulo_12_el_celo_apostólico (malformado: espacios y doble concepto) se corrigió a `[[benedicencia]]` y `[[humildad]]` (artículos existentes).
- `[[sagrado_corazón]]`, `[[celo_apostólico]]` y `[[fracción_del_pan]]` resuelven por normalización contra artículos existentes; no se siembran.
- Los wikilinks a los resúmenes (`[[01_presentación]]`…`[[14_capítulo_13_legión_y_regnum_christi]]`) resuelven contra `wiki/Resúmenes/El amor es mas fuerte - Alvaro Corcuera LC/` y no se registran.

### Preexistentes del sub-wiki legionario (personas cofundadoras)

Revisando los huérfanos de la fuente LC-2015 aparecen **6 wikilinks de
persona** preexistentes sin registrar (enlazados desde el artículo descriptivo
el_amor_es_mas_fuerte y otros artículos del sub-wiki legionario ya procesados:
cofunsadores_legionarios, tercer_grado, acompañamiento_espiritual,
pureza_de_intencion). No los sembraron los resúmenes; se registran para
completar el seguimiento:

| Wikilink | Referencias | Contenido actual / artículo futuro |
|----------|-------------|-------------------------------------|
| `[[p_arumí]]` | 5 refs (acompañamiento_espiritual, cofunsadores_legionarios, el_amor_es_mas_fuerte, pureza_de_intencion, tercer_grado) | cofundador de la Legión de Cristo; artículo de persona en `wiki/personas/` |
| `[[p_escribano]]` | 4 refs | cofundador de la Legión de Cristo |
| `[[cesar_fernández]]` | 3 refs | cofundador de la Legión de Cristo |
| `[[p_tena]]` | 2 refs | cofundador de la Legión de Cristo |
| `[[p_lagoa]]` | 2 refs | cofundador de la Legión de Cristo |
| `[[p_yépez]]` | 2 refs | cofundador de la Legión de Cristo |

### AMS (Así mueren los santos) — 2026-09-19

El procesamiento de AMS resuelve ~50 huérfanos de persona (39 artículos
nuevos en `wiki/personas/` + enriquecimiento de los existentes) y crea 5
conceptos nuevos (`iglesia_esposa`, `santos_inocentes`,
`caridad_de_la_verdad`, `martirio_cotidiano`, `hagiografía`).

**Huérfanos sembrados intencionalmente por AMS** (conceptos cubiertos por
la fuente sin artículo propio aún; contenido localizable en el índice de
la fuente):

| Wikilink | Referencias | Contenido / artículo futuro |
|----------|-------------|------------------------------|
| `[[libertad_de_la_iglesia]]` | 2 (becket, anselmo) | cuestión medieval y moderna; AMS caps. I, VI |
| `[[martirio_cotidiano]]` | resuelto | concepto creado en este lote |
| `[[cristo_rey]]` | 1 (beato_miguel_agustín_pro) | fiesta de Cristo Rey y martirio de México |
| `[[obras_de_misericordia]]` | varias | obras corporales y espirituales; AMS caps. IV-V |
| `[[maternidad_espiritual]]` | varias | maternidad espiritual de los santos; AMS caps. III-IV, VIII |
| `[[ciencia_y_fe]]` | varias | amistad entre ciencia y fe; AMS cap. VI (Alberto Magno), VIII (Moscati, Lejeune) |
| `[[arte_y_fe]]` | 1 (chmielowski) | fin del arte y santidad; AMS cap. V |
| `[[leyenda_negra]]`, `[[cruzadas_cister_escolastica]]`, `[[era_constantiniana]]` | preexistentes (Historia de la Iglesia, P. Rivero) | sin relación AMS |

**Variantes detectadas para retarget futuro** (huérfanos preexistentes que
apuntan a artículos ahora creados o existentes bajo otro nombre):
`[[oscar_romero]]`→`san_oscar_romero`, `[[domenico_savio]]`→`santo_domingo_savio`,
`[[santa_catalina_laboure]]`→`catalina_labouré`, `[[santa_faustina]]`→`santa_faustina_kowalska`,
`[[san_bernardo_de_claraval]]`→`san_bernardo`, `[[san_jose_cottolengo]]`→`san_giuseppe_benedetto_cottolengo`,
`[[santa_vicente_de_paul]]`→`san_vicente_de_paúl`, `[[hilario_de_poitiers]]`→`san_hilario_de_poitiers`.

### Resueltos por cobertura de alta densidad (lote 8, 2026-09-19)

Lote de **retarget de variantes** hacia artículos canónicos: **500 wikilinks
distintos retargeteados, 3.589 enlaces reescritos en 788 archivos**. Dos
naturalezas de variante:

1. **Variantes estructurales** (contadas como huérfanos por el detector):
   `[[oscar_romero]]`→`san_oscar_romero`, `[[óscar_romero]]`→`san_oscar_romero`,
   `[[domenico_savio]]`→`santo_domingo_savio`, `[[santa_catalina_laboure]]` y
   `[[santa_catalina_labouré]]`→`catalina_labouré`, `[[santa_faustina]]`→`santa_faustina_kowalska`,
   `[[autor_sicari]]`→`antonio_maria_sicari`, `[[santo_tomás_moro]]`/`[[santo_tomas_moro]]`→`tomás_moro`,
   `[[santo_domingo_de_guzmán]]`→`san_domingo_de_guzmán`, `[[santa_vicente_de_paúl]]`/`[[san_vicente_de_paul]]`→`san_vicente_de_paúl`,
   `[[hilario_de_poitiers]]`→`san_hilario_de_poitiers`, `[[santa_Brigida_de_Suecia]]`/`[[brígida_de_suecia]]`→`santa_brígida_de_suecia`,
   `[[catalina_de_siena]]`→`santa_catalina_de_siena`, `[[santa_maria_goretti]]`→`santa_maría_goretti`,
   `[[francisco_de_asís]]`→`san_francisco_de_asís`, `[[maximiliano_kolbe]]`→`san_maximiliano_kolbe`,
   `[[teresa_de_jesús]]`→`santa_teresa_de_jesús`, `[[josemaria_escriva]]`→`san_josemaría_escrivá`,
   `[[juana_de_arco]]`→`santa_juana_de_arco`, `[[santa_bernadette_soubirous]]`→`bernadette_soubirous`,
   `[[ignacio_de_loyola]]`→`san_ignacio_de_loyola`, `[[jerónimo]]`→`san_jerónimo`,
   `[[antonio_abad]]`→`san_antonio_abad`, `[[atanasio]]`→`san_atanasio`,
   `[[pablo]]`→`san_pablo`, `[[pablo_vi]]`/`[[san_pablo_VI]]`→`san_pablo_vi`,
   `[[Nietzsche]]`/`[[nietzsche]]`→`friedrich_nietzsche`, `[[pilato]]`→`poncio_pilato`,
   `[[martín_lutero]]`→`martin_lutero`, `[[tolstoy]]`→`león_tolstoy`,
   `[[santa_Brigida…]]`, `[[kénosis]]`→`kenosis`, `[[simeón]]`→`simeon`, `[[sinaí]]`→`sinai`,
   `[[Magnificat]]`/`[[magnificat]]`→`magníficat`, `[[Papa_Francisco]]`… y ~450 más
   (variación de acentos, mayúsculas iniciales, espacios→guion bajo y prefijos de santidad).

2. **Variantes tipográficas** (el detector las resolvía por normalización pero
   Obsidian/Quartz no): `[[Espiritu]]`/`[[Espíritu]]`/`[[espiritu]]`→`espíritu`,
   `[[Espíritu_Santo]]`/`[[Espíritu Santo]]`/`[[espiritu_santo]]`→`espíritu_santo`,
   `[[Eucaristia]]`/`[[eucaristia]]`→`eucaristía`, `[[Iglesia]]`→`iglesia`,
   `[[oracion]]`→`oración`, `[[bendicion]]`→`bendición`, `[[corazon]]`→`corazón`,
   `[[creacion]]`→`creación`, `[[mision]]`→`misión`, `[[salvacion]]`→`salvación`,
   `[[resurreccion]]`→`resurrección`, `[[revelacion]]`→`revelación`, etc.

## Sembrados por el índice de Retratos de santos (RetS) — A. M. Sicari (2026-09-25)

Al indexar `raw/Bases_doctrinales-raw/Retratos de santos - Antonio Maria Sicari/`
se sembraron o confirmaron los siguientes wikilinks sin artículo propio
(forward references). Su contenido está tratado en la fuente raw y en el
índice de la fuente:

| Wikilink | Referencias | Nota |
|----------|-------------|------|
| `[[beatificación]]` | 1 | Nuevo en `14_luis_gonzaga.md` (L13-17: beatificado en 1604, «apenas catorce años después de su muerte», por presión popular). No confundir con `[[visión_beatífica]]`, que es la visión beata; el proceso canónico tiene artículo afín en `[[canonización]]`. Requiere artículo propio. |
| `[[jesuitas]]` | ya registrado (nº 59) | Reaparece en `14_luis_gonzaga.md` (L13-17, L19-31): la Compañía de Jesús presionó para retrasar la canonización de san Luis respecto a Ignacio de Loyola, y es el instrumento de la acusación de «imbécil exaltado artificialmente por los jesuitas». Suma referencias. |
| `[[misticismo]]` | ya registrado (nº 3527) | Reaparece en `14_luis_gonzaga.md` (L3-11: la experiencia «mística» de los santos, «más real que cualquier otra cosa»). Se mantiene como huérfano legítimo: **no** se retargetea a `[[falso_misticismo]]` por ambigüedad semántica (aquí se trata de la experiencia mística auténtica, no de la mística falsa). |
| `[[triple_munus]]` | 1 | Nuevo, sembrado en `wiki/conceptos/santidad_laical.md` (Relaciones doctrinales): el don y tarea de profeta, sacerdote y rey que nace del Bautismo, Confirmación y Eucaristía de todo fiel. Contenido ya descrito en prosa en `wiki/conceptos/laicado.md` («triple munus»), pero sin artículo propio. **No** se retargetea a `[[laicado]]`: son conceptos distintos (el munus pertenece a la santidad, no a la naturaleza del estado secular). |
| `[[cantar_de_los_cantares]]` | ya registrado (nº 144) | Reaparece en `wiki/documentos/retratos_de_santos.md`: la tesis del retrato de [[san_juan_de_la_cruz]] es que su vida «es una verdadera repetición y prolongación» del Cantar. Se adopta la forma en minúsculas ya registrada. |
| `[[catolicismo_social]]` | 1 | Nuevo, sembrado en `wiki/personas/pier_giorgio_frassati.md` (RetS, «Función de bisagra»): la fuente sitúa el asociacionismo entendido como «amistad cristiana» como «destinado al nacimiento de un catolicismo social». Término con fuerte presencia en el magisterio social del siglo XX; la wiki tiene [[doctrina_social_de_la_iglesia]] pero no este artículo. Requiere artículo propio. |
| `[[turati_filippo]]` | 1 | Nuevo, sembrado en `17_pier_giorgio_frassati.md` (L186-194): el socialista Filippo Turati («Filippo» es la forma italianizada de Felice) es a la vez quien dedicó a san Luis Gonzaga un soneto blasfemo (`14_luis_gonzaga.md`, L23) y quien escribió el necrologio elogioso de Frassati («actúa como cree, habla como siente y obra como predica»). Testigo clave desde fuera de la fe sobre el laico cristiano. Requiere artículo de persona. |
| `[[pax_romana]]` | 1 | Nuevo, sembrado en `17_pier_giorgio_frassati.md` (L135): «ferviente apasionado de la asociación internacional Pax Romana, que unía a los universitarios católicos de todas las naciones». Requiere artículo propio. |
| `[[partito_popolare]]` | 1 | Nuevo, sembrado en `17_pier_giorgio_frassati.md` (L117-121): el «partido popular» ({{it|Partito Popolare Italiano}}, fundado por don Luigi Sturzo en 1919), en el que Frassati estuvo inscrito desde su fundación. La fuente refiere su cercanía a Giuseppe Donati, que despidió en la frontera antes de exiliarse. Requiere artículo propio. |

**Metodología:** análisis programático de todos los wikilinks contra el
inventario de artículos; solo se retargetearon huérfanos con **un único
candidato canónico inequívoco** (normalización NFD + prefijos de santidad +
apellido→nombre completo). Se excluyeron por ambigüedad semántica 30+ casos
(`anacoreta`→jose_anacoreta, `misticismo`→falso_misticismo, `daniel`→san_daniel_comboni,
`jerarquía`→interconexión_y_jerarquía_vital, `indiferencia`→santa_indiferencia,
`abandono`→oración_de_abandono, `valor`→libertad_como_valor_y_tarea_ética,
`justo`→salario_justo, `cenáculo`→maría_en_el_cenáculo, `santa_cruz`→cruz,
`san_escolástica`→escolástica, `autoestima`, `intimidad`, `naturaleza`,
`criatura`, `materia`, `infidelidad`, `escrituras`, `viaje`, `profesores`,
`celam`, `laico`, `autonomía`, `enemigos`, `bien`, `hijo`, `sábado`,
`abraham`, `constituciones`, `curación`, `realidad`, `medio`) que permanecen
como huérfanos legítimos o requieren artículo propio.

**Hallazgo colateral:** 172 autoenlaces (artículo que se enlaza a sí mismo,
principalmente en «Se relaciona con» y «Ver también»). Son inofensivos para
Obsidian/Quartz; quedan anotados como mejora futura de estilo.
| `[[santidad_como_don]]` | 1 | Nuevo, sembrado en `01_introducción_la_santidad_del_cristiano.md` (sección «Santidad como don y como riqueza», L47-73): la santidad como «don-acontecimiento» que ocurre gratis al hombre (en el sentido de *gracia*) y lo modifica sustancialmente: nueva creación, regeneración, filiación, unción del Espíritu. Clave contra la herejía pelagiana que reduce la gracia de Cristo a su ejemplo. Distinto de [[santidad_como_tarea]] y de [[gracia_santificante]]. Requiere artículo propio. |
| `[[santidad_como_tarea]]` | 1 | Nuevo, sembrado en `01_introducción_la_santidad_del_cristiano.md` (sección «Santidad como tarea», L75-135): «Cada don confía una tarea» y «llega a ser lo que eres»; el don se despliega en tarea paciente, con un rostro común y una impronta propia irrepetible (*proprio quodam modo*), y se inscribe siempre en un perímetro eclesial. Distinto de [[santidad_como_don]] y de [[crecimiento_en_la_santidad]]. Requiere artículo propio. |
| `[[unión_mística]]` | 1 | Nuevo, sembrado en `07_catalina_de_siena.md` (L201-203, 313-355): el corazón arrancado y sustituido por otro «más parecido al Suyo» (cumplimiento de «Yo os daré un corazón nuevo») y la contemplación del «Puente», Cristo inmóvil tendido entre cielo y tierra. Distinto de [[unión_con_dios]] y de [[desposorio_espiritual]]. Requiere artículo propio. |
| `[[extasis]]` | 1 | Nuevo, sembrado en `07_catalina_de_siena.md` (L371-385): estado en que Catalina «pierde todos los sentidos excepto el habla» mientras Dios Padre le habla y sus amanuenses transcriben el *Libro*. Clave para entender la escritura de la *Doctrina* de Santa Catalina. Requiere artículo propio. |
| `[[mística_franciscana]]` | 1 | Nuevo, sembrado en `07_catalina_de_siena.md` (L397-399): la mística franciscana del triple beso —*osculum pedum, oris et cordis*— con que se recorre con adoración el cuerpo de Cristo «Puente». Requiere artículo propio. |
| `[[osculum_pedum]]` | 1 | Nuevo, sembrado en `07_catalina_de_siena.md` (L397-399): el beso a los pies, primer momento del triple beso franciscano; el del «secreto del corazón» y el de la «boca del Amor crucificado por nosotros». Requiere artículo propio. |
| `[[estilo_vulgar_en_teología]]` | 1 | Nuevo, sembrado en `07_catalina_de_siena.md` (L401): «demostrar que la lengua vulgar podía usarse también como idioma en la teología y en la literatura mística», con lo que Catalina completa lo que Dante había comenzado. Requiere artículo propio. |
| `[[castillo_interior]]` | 1 | Nuevo, sembrado en `09_teresa_de_jesus.md` (L367-381): la metáfora del castillo del alma con moradas y miles de aposentos dispuestos concéntricamente en torno a la morada central donde habita la Santísima Trinidad; la puerta de entrada es la oración, siempre abierta. Título de la obra maestra de santa Teresa de Jesús. Requiere artículo propio. |
| `[[memoria_de_dios]]` | 1 | Nuevo, sembrado en `09_teresa_de_jesus.md` (L189-193): el «recuerdo lo llena de silencio» (Laurentius el Eremita) que permite decir y amar de nuevo todo, pero «en Él»; el silencio último de quien recuerda siempre lo que le ha sucedido. Requiere artículo propio. |
| `[[voto_de_lo_más_perfecto]]` | 1 | Nuevo, sembrado en `09_teresa_de_jesus.md` (L317-323): compromiso de «actuar con la máxima perfección posible», elegir en cada ocasión la mejor manera de complacer a Dios; tan radical que los confesores de Teresa lo hicieron matizar. Distinto de [[voto_de_castidad]], [[voto_de_pobreza]] y [[voto_de_obediencia]]. Requiere artículo propio. |

## Sembrados por el índice de La convenienza umana della fede (CUDF) — L. Giussani (2026-09-29)

Al indexar y validar `raw/Bases_doctrinales-raw/la_convenienza_umana_della_fede_capitoli/`
(*La convenienza umana della fede*, 1985-1987; *Cristianesimo alla prova*, vol. 2,
a cura di Julián Carrón) se sembraron **30 forward references** sin artículo
propio. Verificación programática: 109 wikilinks únicos en el índice, 79
resueltos contra el inventario de `wiki/`, estos 30 pendientes en el momento
de la siembra.

**Actualización de 2026-09-29 (fase 5):** al crear el artículo de la persona,
uno de estos 30 queda resuelto — `[[julian_carron]]`
(`wiki/personas/julian_carron.md`) y `[[conveniencia_humana_de_la_fe]]`
(`wiki/conceptos/conveniencia_humana_de_la_fe.md`, fase 7). Quedan **28
huérfanos** pendientes.

⚠️ **Dos nombres distintos, ahora ambos con artículo:** el descriptivo de la
obra es `la_convenienza_umana_della_fede.md`
(`wiki/documentos/`), porque sigue el título completo del volumen, como
`affezione_e_dimora.md` o `il_senso_religioso.md`. La **noción** —la
«conveniencia humana» de la fe— tiene su propio artículo de concepto,
`conveniencia_humana_de_la_fe.md` (`wiki/conceptos/`). No fusionarlos.

La columna «Índice» da las líneas del `índice.md` de la fuente, para poder
volver al pasaje concreto del raw.

| Wikilink | Índice | Nota |
|----------|--------|------|
| `[[julian_carron]]` | L52, L61, L767 | **RESUELTO** (`wiki/personas/julian_carron.md`, creado 2026-09-29). Era el único de los 30 ya cubierto. Firma de la presentación (00, 5, 99, 119) y curador de los cinco volúmenes de *Cristianesimo alla prova*. **Corrige un error previo:** `progreso/GiussaniCL_progress.md` afirmaba que ya tenía artículo. Es la figura central de las 5 fuentes del lote. |
| `[[conveniencia_humana_de_la_fe]]` | L38, L249, L354, L776 | **RESUELTO** (`wiki/conceptos/convenienza_umana_della_fede.md`, 2026-09-29). ⚠️ No confundir con el documento `la_convenienza_umana_della_fede.md`. La noción era: la noción que da título a la obra — la «convenienza umana» de la fe, «al di là di ogni calcolo» (00, 27-29, 91; 01, 329-333, 359). La wiki tiene `[[fe]]` y `[[razonabilidad]]`, pero no esta tesis de fondo. |
| `[[compagnia_vocacional]]` | L162, L772 | Nuevo: la Fraternità de CL y sus «condizioni» (02, 229-257) como grupo de vida vocacional; 03 (199) lo liga al «fare un tipo umano». **No** se retargetea a `[[vocación]]`: la vocación es un tema individual, la compagnia es eclesiológica. |
| `[[caritas]]` | L771-772 (03, 181-183) | Nuevo: la parábola rusa de la carriola, donde el amor es lo que la vida no puede dejar de ser y acaba siendo reconocido como caridad. Se conserva la forma latina *caritas* del original; la wiki usa `[[caridad]]`. |
| `[[heroísmo_de_santidad]]` | L165 (01, 343-347) | Nuevo: el cristianismo como «concretez» y la gran compañía de la Iglesia. Distinto de `[[santidad]]` (estado) y de `[[santidad_como_tarea]]`/`[[santidad_como_don]]` ya registradas: aquí el foco es el carácter heroico de la vocación cristiana. |
| `[[historicidad]]` | L | **RESUELTO** (`wiki/conceptos/historicidad.md`, 2026-09-29).170, L429 (01, 343-347; 03, 251) | Nuevo: el «rapporto storico» de Cristo con nosotros, tesis del título de 03 (*Sperimentare Cristo in un rapporto reale e storico*). Sin candidato canónico en la wiki. |
| `[[identificación_con_cristo]]` | L | **RESUELTO** (`wiki/conceptos/identificación_con_cristo.md`, 2026-09-29).120, L349 (00, 35-39; 03, 59-93) | Nuevo: la identificación con Cristo a través de Zaqueo (Lc 19). **No** se retargetea a `[[unión_mística]]` ni a `[[unión_con_cristo]]`: aquí es la identificación consciente y voluntaria —«è il tuo nome»—, no un estado de unión mística. |
| `[[jesus_hombre_y_dios]]` | L46, L51, L61, L339 (00, 69-73; 02, 55-73) | Nuevo: el Padre como centro di gravità de la vida de Cristo y la dependencia radical de Cristo (Gregorio Nazianzeno, *Carmina* II/I). La wiki tiene artículos cristológicos, pero no esta noción unitaria. |
| `[[alienación]]` | L55 (01, 81-85) | Nuevo: la libertad que elige alienarse por «altro che non Cristo» — satisfacción, dinero, salud, reconocimiento. Distinto de la alienación en sentido marxista; la wiki no tiene artículo propio. |
| `[[caducidad_del_hombre]]` | L | **RESUELTO** (`wiki/conceptos/caducidad_del_hombre.md`, 2026-09-29).35, L327 (00, 17-21; 01, 71-73) | Nuevo: la caducidad como dato antropológico previo a la fe. Va emparejado con `[[nulidad_del_hombre]]`; la wiki no tiene artículo para ninguno de los dos. |
| `[[nulidad_del_hombre]]` | L | **RESUELTO** (`wiki/conceptos/nulidad_del_hombre.md`, 2026-09-29).36, L98, L105, L368 (00, 23; 01, 71-73, 107-109) | Nuevo: la nulidad del hombre como raíz de la que brotan la caducidad y la fragilidad. El índice ya lo usa de forma canónica como `nulidad_del_hombre`. |
| `[[fragilidad_humana]]` | L35, L138, L273, L301, L341 (00, 17-23; 01, 189; 03, 125-135) | Nuevo: la fragilidad «senza sponde» (sin apoyo), con Os 6,4-5 como texto citado; el origen del pecado está «nel dimenticarsi, ma è anche la fragilità». |
| `[[sentido_del_destino]]` | L | **RESUELTO** (`wiki/conceptos/sentido_del_destino.md`, 2026-09-29).37, L101, L229, L325 (00, 25; 01, 77-83) | Nuevo: el «algo grande» con el que el hombre se topa (Machado, Jiménez) y frente al cual la fe da sentido al destino. |
| `[[ideal]]` | L | **RESUELTO** (`wiki/conceptos/ideal.md`, 2026-09-29).38, L270, L347 (00, 27-29; 01, 161-167; 02, 201) | Nuevo: el ideal como «totalità di cui siamo funzione», inseparable de la *convenienza umana*. |
| `[[instante]]` | L47, L127, L198, L227, L350, L430 (00, 55, 79; 01, 125-127, 169-173; 02, 199-203) | Nuevo: la fuente usa el término con dos acepciones, (a) vivir el momento (Zaqueo) y (b) el «instante effimero» que no edifica ni genera. El artículo deberá distinguirlas. |
| `[[olvido]]` | L89, L124, L271, L335 (01, 53, 87-89, 145-159; 02, 143-147) | Nuevo: la *dimenticanza* como raíz del pecado y como pérdida del pasado. |
| `[[regla]]` | L | **RESUELTO** (`wiki/conceptos/regla.md`, 2026-09-29).100, L281, L384, L408 (01, 361; 02, 239-241) | Nuevo: la «regola» de la Fraternità y las *Costituzioni/Statuto*. La wiki tiene `[[regla_de_fe]]`, `[[la_regla_de_san_benito]]` y `[[regla_moral]]`; **no** se retargetea por ambigüedad semántica (regla de vida religiosa ≠ regla de fe ≠ norma moral). |
| `[[simplicidad]]` | L60, L281, L391, L397 (00, 95; 02, 213-217) | Nuevo: «Se non sarete come bambini» (Mt 18,3) y la *semplicità* como condición del corazón. **No** se retargetea a `[[simplicidad_divina]]`: aquí es virtud humana, no la simplicidad divina de la teología clásica. |
| `[[escuela_de_comunidad]]` | L155, L220, L360, L416 (01, 95-97, 313; 02, 239-241; 03, 29-41) | Nuevo: la *scuola di comunità viva*, donde la victoria de Cristo sobre el mal se vuelve evidencia cuando cambia algo significativo en la vida de la comunidad. |
| `[[familiaridad_con_dios]]` | L138 (02, 173-179) | Nuevo: «che Dio diventi familiare» como lo que el corazón del hombre más desea, y el método del Misterio. La wiki no tiene artículo propio. |
| `[[madurez_cristiana]]` | L148 (01, 231-239) | Nuevo: «La Fraternità o non è nient'altro che la maturità di fede, quindi di volontà di ascesi». |
| `[[crítica_a_la_sociedad_moderna]]` | L155, L359, L422 (02, 123-137) | Nuevo: las tres flexiones de la mentalidad mundana. La crítica giussaniana no es negación del mundo, sino deslinde de su lógica. |
| `[[crisis_del_mundo_moderno]]` | L82, L210, L424 (03, 5-13) | Nuevo: corrupción política y crisis económica de 1987, con el argumento bíblico de los «que perturban la paz» (Sap 9,15; Rm 1,26-32; 2Tm 3,2-5; Gv 17,9). |
| `[[perdida_de_la_libertad]]` | L168, L432 (02, 143-147) | Nuevo: la «perdita totale della libertà» como consecuencia de la *dimenticanza*, y la perplexidad de quien ha perdido el pasado. |
| `[[oración_de_cristo]]` | L211 | Nuevo: la oración como mendicanza y su relación con la fragilidad (03, 125-135). No se retargetea a `[[oración]]` por especificidad. |
| `[[lumen_fidei]]` | L148, L777 (00, 75) | Nuevo: la luz de la fe como conocimiento que da sentido al destino; contraparte de la `[[crisis_del_mundo_moderno]]`. |
| `[[humanidad_nueva]]` | L185, L394 (01, 377-379) | Nuevo: «l'umanità nuova o la morale nuova che dalla Fraternità deve dilatarsi nella nostra vita». |
| `[[icaro]]` | L126, L227, L348 (00, 9-11; 02, 193-203) | Nuevo: el símbolo del *Icaro* de Matisse — el hombre que intenta coser su pequeña vida con el pullular de los seres; el «punto rojo» como símbolo de una insignia invisible. |
| `[[valor]]` | L49 (01, 59-61) | Nuevo: el valor de lo cotidiano y de la conciencia viva («che la nostra coscienza sia viva, che sia all'erta»; Pavese). **No** se retargetea a `[[libertad_como_valor_y_tarea_ética]]`, ya excluida por ambigüedad semántica en el lote de RetS. |
| `[[vida_quotidiana]]` | L369 | Nuevo: la vida cotidiana como lugar de la fe y del «ricominciare». |

**Nota sobre la numeración.** Las líneas de la columna «Índice» son las del
`índice.md` de la fuente, no las del texto raw. Las localizaciones entre
paréntesis sí son líneas del raw.

**Metodología:** se extrajeron todos los wikilinks del `índice.md` de la
fuente y se contrastaron contra el inventario real de `wiki/` con
normalización NFD. No se aplicó ningún retarget: todos los candidatos
encontrados (vocación, caridad, santidad, regla_de_fe, simplicidad_divina,
oración, libertad) son ambiguos o de otro alcance semántico.

## Sembrados por el procesamiento de Attraverso la compagnia dei credenti (TACDC) — L. Giussani (2026-10-10)

Al completar el enriquecimiento y los resúmenes de `Attraverso la compagnia
dei credenti` (*Cristianesimo alla prova*, vol. 5, 1994-1996, a cura di
Julián Carrón) se sembraron **3 forward references** sin artículo propio.
Antes de registrar se aplicaron los retargets a artículos canónicos que ya
existían.

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[destino]]` | 4 (05_alla_ricerca_del_volto_umano_1996.md, presentimiento_del_vero.md) | miscelánea |
| `[[hipotesis_de_la_revelacion]]` | 1 (hecho_cristiano.md) | dogmática |
| `[[nada]]` | 1 (03_il_tempo_si_fa_breve_1994.md) | miscelánea |

Notas:
- `[[destino]]`: el término neutro que Giussani distingue de
  `[[sentido_del_destino]]` (el «algo grande» que da sentido) y de
  `[[destino_del_hombre]]`. Se conserva como forward reference compartida con CUDF.
- `[[hipotesis_de_la_revelacion]]`: la «hipótesis de la revelación» como
  estatuto epistémico del hecho cristiano (Giussani, ODPC/CUDF). **No** se
  retargetea a `[[exigencia_de_revelación]]` (distinta: la exigencia de que
  Dios se revele) ni a `[[revelación]]` (el hecho revelado).
- `[[nada]]`: «el cruce entre el ser y la nada en el yo» (03, 34); `[[ser]]`
  ya estaba registrado. La nada como drama del yo, no el `[[nihilismo]]` como
  doctrina.
- **Resueltos por retarget (no registrados):** `[[péguy]]` → `[[charles_péguy]]`
  (02, 05); `[[ratzinger]]` → `[[benedicto_xvi]]` (02, 03); `[[presencia]]` →
  `[[presencia_de_cristo]]` (historicidad). Los tres apuntaban a artículos
  existentes bajo nombre canónico o con enlace mal formado.

## Sembrados por el procesamiento de Il miracolo dell'ospitalità (MDO) — L. Giussani (2026-10-10)

Al procesar `Il miracolo dell'ospitalità` (Piemme, Milano 2003; conversaciones
con las Famiglie per l'Accoglienza) y sus 13 resúmenes, se sembraron **12
forward references** sin artículo propio. Antes de registrar se aplicaron los
retargets a artículos canónicos ya existentes.

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[trascendencia]]` | 1 (03_la_ragione_della_carita.md) | dogmática |
| `[[sacralidad_de_la_vida]]` | 1 (00_preliminares.md) | moral |
| `[[discapacidad]]` | 2 (05_un_esperienza_nuova_dell_umano.md, 12_storia) | moral |
| `[[fragmentación]]` | 1 (01_introduzione_di_julian_carron.md) | miscelánea |
| `[[imitación_de_dios]]` | 1 (03_la_ragione_della_carita.md) | ascética |
| `[[don_total_de_sí]]` | 2 (06, 08) | ascética |
| `[[ser_padre]]` | 1 (familiaridad_con_dios.md) | familia |
| `[[agradecimiento]]` | 1 (05_un_esperienza_nuova_dell_umano.md) | ascética |
| `[[levadura_de_la_gratuidad]]` | 1 (famiglie_per_l_accoglienza.md) | miscelánea |
| `[[refectorio]]` | 1 (hospitalidad.md) | miscelánea |
| `[[historia]]` | 1 (carla_massari.md) | miscelánea |
| `[[voto_de_caridad]]` | 1 (hospitalidad.md) | derecho canónico |

Notas:
- `[[trascendencia]]`: la trascendencia como el «Diverso por excelencia»
  (Dios); **no** se retargetea a `[[trascendencia_divina]]` (atributo divino)
  ni a `[[trascendentales]]` (propiedades del ser).
- `[[discapacidad]]`: el enfoque técnico no basta, se requiere un «sguardo
  diverso» (12_storia, «Gli amici di Giovanni»); Daniele y la malformación
  (05, 39-43).
- `[[fragmentación]]`: la fragmentación del tejido comunitario que erosiona
  la experiencia elemental (Carrón, 01, 11); distinta de
  `[[desintegración]]` si existiera, y del `[[nihilismo]]` como doctrina.
- `[[imitación_de_dios]]`: «la più difficile imitazione di Dio» es el perdón
  (03, 59); distinta de `[[imitación_de_cristo]]` (que sí tiene artículo).
- `[[voto_de_caridad]]`: la wiki tiene `[[voto_de_castidad]]`,
  `[[voto_de_obediencia]]` y `[[voto_de_pobreza]]`, pero no el consejo de
  caridad como voto.
- **Resueltos por creación en este lote (no registrados aquí):** `[[nada]]` y
  `[[destino]]` (antes sembrados por TACDC) ahora tienen artículo propio
  (`wiki/conceptos/nada.md`, `wiki/conceptos/destino.md`).
- **Resueltos por retarget (no registrados):** `[[familiaridad]]` →
  `[[familiaridad_con_dios]]`; `[[predicacion]]` → `[[predicación]]`;
  `[[perdon_de_pecados]]` → `[[perdón_de_los_pecados]]`; `[[Cristo]]` →
  `[[cristo]]`; `[[afido]]`/`[[affido]]` → `[[acogimiento_familiar]]`;
  `[[sindicato_de_las_famiglie]]` → `[[sindicato_de_las_familias]]`.
- **Registro previo corregido:** `[[familiaridad_con_dios]]`, listado como
  huérfano en la sección de CUDF, **no es huérfano**: el artículo
  `wiki/conceptos/familiaridad_con_dios.md` existe.

## Sembrados por el procesamiento de Realtà e giovinezza. La sfida (REG) — L. Giussani (2026-10-11)

Al procesar `Realtà e giovinezza. La sfida` (BUR Rizzoli, Milano 2018; a cura
di Julián Carrón), su 23 resúmenes, el documento descriptivo, 7 personas y 15
conceptos nuevos, se sembraron las siguientes **forward references** sin
artículo propio. Antes de registrar se retargetearon a canónicos algunos
enlaces mal formados.

### Desde los artículos del wiki (documento + 15 conceptos nuevos + 8 enriquecidos)

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[hipotesis_positiva]]` | 2 (verificación.md) | epistemología |
| `[[insatisfacción]]` | 1 (exigencias_fundamentales.md) | antropología |
| `[[distracción]]` | 1 (tiempo_libre.md) | ascética |
| `[[estudio]]` | 1 (tiempo_libre.md) | ascética |
| `[[disponibilidad]]` | 1 (tiempo_libre.md) | ascética |
| `[[madurez]]` | 1 (tiempo_libre.md) | ascética |
| `[[educación_religiosa]]` | 1 (libertad_de_educación.md) | pastoral |
| `[[conformismo]]` | 1 (libertad_de_educación.md) | moral |
| `[[sentimentalismo]]` | 1 (fuerza_moral.md) | moral |
| `[[bien]]` | 2 (fuerza_moral.md, personalidad.md) | moral |
| `[[padre]]` | 2 (educación.md, autoridad.md) | familia |
| `[[problema]]` | 1 (duda.md) | epistemología |
| `[[una_strana_compagnia]]` | 1 (documento REG) | documento |

### Desde los 12 enriquecimientos del lote 2 (2026-10-11)

Secciones «Giussani — Realtà e giovinezza. La sfida (REG)» añadidas a
`deseo`, `corazón`, `amistad`, `misterio`, `compañía`, `ideal`,
`presencia_de_cristo`, `tradición`, `vocación`, `libertad`, `persona` y
`familia`. Único forward reference nuevo introducido (los demás wikilinks de
estas secciones resuelven a artículos existentes):

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[tedio]]` | 1 (persona.md) | ascética |

Notas:
- `[[religiosidad]]` (comunicación_de_sí.md, corazón.md, persona.md; en el
  sentido de «religiosidad auténtica» de Giussani) se **retargeteó** a su forma
  canónica `[[religiosidad_natural]]` (convención ya fijada en ODPC), con alias
  de visualización.
- `[[infierno]]` (libertad.md) **resuelve** contra el artículo existente
  `[[infierno]]` (`wiki/conceptos/infierno.md`), ya enlazado por todo el bloque
  de escatología; no es huérfano.
- `[[tedio]]` es **retarget de `[[noia]]`** (término italiano, no español).
  Aparece en los resúmenes `02_uno_sguardo_vero` y `12_la_forza_morale...` y en
  `persona.md`; forward reference legítima (el *tedio* como fruto de la falta de
  respuesta a una presencia, REG 12; Moravia: «la realtà non mi persuade della
  sua esistenza»).

### Desde los 23 resúmenes

`[[adultez]]`, `[[aleksandr_men]]`, `[[ambiente]]`,
`[[antropocentrismo]]`, `[[ausencia]]`, `[[avvenimento]]` (canónico:
`acontecimiento`), `[[coherencia]]`, `[[educabilidad]]`, `[[emoción]]`,
`[[empirismo]]`, `[[evidencia]]`, `[[fatalismo]]`, `[[filiación]]`,
`[[fiódor_dostoievski]]`, `[[idealismo]]`.

Notas:
- Ya registrados por lotes anteriores (MDO, EAC-19/EAC-21, TACDC):
  `[[trascendencia]]`, `[[ser]]`, `[[historia]]`, `[[estoicismo]]`,
  `[[sentimentalismo]]`, `[[distracción]]`, `[[estudio]]`.
- **Resueltos por retarget (no registrados):** `[[incontro]]` →
  `[[encuentro]]`; `[[fede]]` → `[[fe]]`; `[[ideale]]` → `[[ideal]]`;
  `[[sogno]]` → `[[sueño]]` (documento REG y `fe_razonable.md`);
  `[[noia]]` → `[[tedio]]` (resúmenes 02 y 12, `persona.md`);
  `[[maturità]]` → `[[madurez]]` (`tiempo_libre.md`).
- `[[una_strana_compagnia]]` es otra obra de Giussani no incorporada al
  `raw/`; forward reference legítima.
- `[[hipotesis_positiva]]` es término central del método educativo de REG
  (16, 18): la hipótesis de trabajo que la educación propone y que se somete a
  [[verificación]].

## Resueltos tras el registro REG (2026-10-11)

- `[[tedio]]` → **creado** `wiki/conceptos/tedio.md` (a partir de `[[noia]]` de
  REG 02 y 12; enlazado desde `persona.md` y los resúmenes).
- `[[madurez]]` → creado `wiki/conceptos/madurez.md` (hub de la madurez moral y
  espiritual: SmTh II-II q.24 a.9 / q.180 a.4; FMC cap. XV; REG 01, 03, 07, 08;
  enlazado desde `tiempo_libre.md`).
- `acidia` → **retarget** a `[[acedia]]` (resumen `11_l_incontro_con_un_altro...`);
  `acedia` ya existe en `wiki/conceptos/acedia.md`. Retirado del registro.
- `[[bajada_a_los_infiernos]]` → **retarget** a `[[descenso_a_los_infiernos]]` en
  `limbo_de_los_padres.md` (2 referencias: Relaciones doctrinales y Ver también);
  `descenso_a_los_infiernos.md` ya existe y se enriqueció con el backlink a
  `[[limbo_de_los_padres]]`. Retirado del registro (`[[bajada_a_los_infiernos]]`
  era además término asistemático: el canónico es *descenso*).

## Sembrados por el procesamiento de Quasi Tischreden, vol. 4 (QT4) (2026-10-11)

Nuevos forward references introducidos por el documento descriptivo
`wiki/documentos/quasi_tischreden_vol_4.md`, sus 19 resúmenes, las 15 personas
y los 23 conceptos nuevos de QT4:

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[distancia]]` | 3 (documento; `límite.md`, `unidad_de_la_persona.md`, resumen `15_14...`) | espiritualidad |
| `[[factores_de_la_realidad]]` | 3 (documento, `realidad.md`, resumen `04_3__realt_e_ragione`) | gnoseología |
| `[[immanuel_kant]]` | 1 (resumen `16_15_il_punto_di_fuga`) | filosofía |
| `[[inteligencia_ventosa]]` | 2 (`afecto.md`, `evidencias.md`) | ascética |
| `[[milagro_de_rudder]]` | 1 (resumen `18_17_inevitabili_rimandi`) | hagiografía |
| `[[proyecto]]` | 1 (documento-registro) | ascética |
| `[[significado]]` | 2 (resumen `11_10_essere_bambini`, documento) | gnoseología |
| `[[totalidad]]` | 1 (resumen `07_6_da_un_impegno...`) | antropología |
| `[[vida_entera]]` | 1 (resumen `07_6_da_un_impegno...`) | espiritualidad |

Notas:
- **Resueltos por retarget (no registrados):** `[[avvenimiento]]` →
  `[[acontecimiento]]` (resumen 17); `[[ireneus]]` → `[[ireneo_de_lion]]`
  (resumen 03); `[[leopardi]]` → `[[giacomo_leopardi]]` (resumen 09);
  `[[luther]]` → `[[martin_lutero]]` (documento y preliminares);
  `[[pietro]]` → `[[pedro]]` (resúmenes 02 y 03); `[[schlier]]` →
  `[[heinrich_schlier]]` (resumen 12); `[[sorpresa]]` → `[[asombro]]`
  (resumen 02); `[[menzogna]]` → `[[mentira]]` (resumen 11); `[[lucha]]` →
  `[[lucha_espiritual]]` (resumen 10); `[[angustia]]` →
  `[[angustia_espiritual]]` (resumen 04); `[[moralidad.]]` → `[[moralidad]]`
  (resumen 06, signo de puntuación espurio); `[[distanza]]` → `[[distancia]]`
  (resumen 15) y `[[distanzia]]` → `[[distancia]]` (documento, `límite.md`,
  `unidad_de_la_persona.md`).
- `[[immanuel_kant]]`: el resumen 16 enlazaba `[[kant]]`; se retargeteó a la
  forma canónica de nombre completo.

## Sembrados por el procesamiento de Pureza y hermosura (PyH) — Mons. Tihámer Tóth (2026-10-13)

Se sembraron intencionalmente (forward references) **40 wikilinks sin artículo propio** en `Resúmenes/Pureza y hermosura - Tihamer Toth`. El resto de wikilinks introducidos apuntan a artículos existentes o a huérfanos ya registrados.

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[blanca_de_castilla]]` | 3 (06_capítulo_iii__escarchas_de_primavera.md, 07_capítulo_iv__en_el_fondo_del_abismo.md, 10_capítulo_vii__alma_sonriente_ojos_de_fuego.md) | miscelánea |
| `[[san_luis]]` | 3 (06_capítulo_iii__escarchas_de_primavera.md, 07_capítulo_iv__en_el_fondo_del_abismo.md, 10_capítulo_vii__alma_sonriente_ojos_de_fuego.md) | personas |
| `[[caida]]` | 2 (06_capítulo_iii__escarchas_de_primavera.md, 07_capítulo_iv__en_el_fondo_del_abismo.md) | miscelánea |
| `[[sifilis]]` | 2 (07_capítulo_iv__en_el_fondo_del_abismo.md, 08_capítulo_v__a_luchar.md) | miscelánea |
| `[[eve_lavalliere]]` | 2 (08_capítulo_v__a_luchar.md, 10_capítulo_vii__alma_sonriente_ojos_de_fuego.md) | miscelánea |
| `[[seneca]]` | 2 (08_capítulo_v__a_luchar.md, 10_capítulo_vii__alma_sonriente_ojos_de_fuego.md) | miscelánea |
| `[[contagio_moral]]` | 2 (09_capítulo_vi__ánimo_confía.md) | moral |
| `[[candor]]` | 1 (01_habré_acertado.md) | miscelánea |
| `[[enciclica]]` | 1 (02_advertencia_editorial.md) | miscelánea |
| `[[adaptacion]]` | 1 (02_advertencia_editorial.md) | miscelánea |
| `[[misterio_sagrado]]` | 1 (04_capítulo_i__los_planes_del_creador.md) | miscelánea |
| `[[menstruacion]]` | 1 (05_capítulo_ii__adónde_por_dónde_he_de_ir.md) | miscelánea |
| `[[primer_amor]]` | 1 (05_capítulo_ii__adónde_por_dónde_he_de_ir.md) | miscelánea |
| `[[fantasia]]` | 1 (06_capítulo_iii__escarchas_de_primavera.md) | miscelánea |
| `[[cornelia]]` | 1 (07_capítulo_iv__en_el_fondo_del_abismo.md) | miscelánea |
| `[[gracos]]` | 1 (07_capítulo_iv__en_el_fondo_del_abismo.md) | miscelánea |
| `[[leonardo_da_vinci]]` | 1 (07_capítulo_iv__en_el_fondo_del_abismo.md) | miscelánea |
| `[[judas]]` | 1 (07_capítulo_iv__en_el_fondo_del_abismo.md) | miscelánea |
| `[[pietro_bandinelli]]` | 1 (07_capítulo_iv__en_el_fondo_del_abismo.md) | miscelánea |
| `[[ciencia_medica_y_castidad]]` | 1 (08_capítulo_v__a_luchar.md) | miscelánea |
| `[[fray_luis_de_leon]]` | 1 (08_capítulo_v__a_luchar.md) | biblia |
| `[[susana]]` | 1 (08_capítulo_v__a_luchar.md) | miscelánea |
| `[[santas_ines,_lucia,_agueda_y_cecilia]]` | 1 (08_capítulo_v__a_luchar.md) | personas |
| `[[santa_fausta]]` | 1 (08_capítulo_v__a_luchar.md) | personas |
| `[[epicteto]]` | 1 (08_capítulo_v__a_luchar.md) | miscelánea |
| `[[alejandro_magno]]` | 1 (08_capítulo_v__a_luchar.md) | miscelánea |
| `[[diogenes]]` | 1 (08_capítulo_v__a_luchar.md) | miscelánea |
| `[[isabel_clara_eugenia]]` | 1 (08_capítulo_v__a_luchar.md) | miscelánea |
| `[[lecturas]]` | 1 (09_capítulo_vi__ánimo_confía.md) | miscelánea |
| `[[espectaculos]]` | 1 (09_capítulo_vi__ánimo_confía.md) | miscelánea |
| `[[teatro]]` | 1 (09_capítulo_vi__ánimo_confía.md) | miscelánea |
| `[[baile]]` | 1 (09_capítulo_vi__ánimo_confía.md) | miscelánea |
| `[[moda]]` | 1 (09_capítulo_vi__ánimo_confía.md) | miscelánea |
| `[[vida_higienica]]` | 1 (09_capítulo_vi__ánimo_confía.md) | miscelánea |
| `[[postrimerias]]` | 1 (09_capítulo_vi__ánimo_confía.md) | miscelánea |
| `[[maria_teresa_de_austria]]` | 1 (09_capítulo_vi__ánimo_confía.md) | miscelánea |
| `[[blanca_de_navarra]]` | 1 (10_capítulo_vii__alma_sonriente_ojos_de_fuego.md) | miscelánea |
| `[[schiller]]` | 1 (10_capítulo_vii__alma_sonriente_ojos_de_fuego.md) | miscelánea |
| `[[ciceron]]` | 1 (10_capítulo_vii__alma_sonriente_ojos_de_fuego.md) | miscelánea |
| `[[goethe]]` | 1 (10_capítulo_vii__alma_sonriente_ojos_de_fuego.md) | miscelánea |

Notas:
- Verificar posibles retargets a artículos canónicos antes de registrar como huérfano (skill wiki-links).
- Los wikilinks a los resúmenes resuelven contra `wiki/Resúmenes/` y no se registran como huérfanos.

Notas adicionales:
- **Retargets aplicados (no registrados):** `[[virtud cristiana]]` → `[[virtudes cristianas]]` (resumen 01);
  `[[Santísima Virgen María]]` → `[[virgen_maría]]` (resumen 09);
  `[[seducción pecaminosa]]` → `[[seducción]]` (resumen 04).
- El documento `wiki/documentos/pureza_y_hermosura.md` y los artículos enriquecidos (28 conceptos)
  introducen además enlaces, pero la mayoría apunta a conceptos ya existentes; el detector integral
  (`--solo-nuevos`) confirma que los listados arriba son los únicos nuevos sembrados por PyH.

## Sembrados por el procesamiento de Il rischio educativo (IRE) — L. Giussani (2026-10-16)

Cierre de IRE (resúmenes 4/4 y verificación final de enlaces). Los artículos
del procesamiento (documento + conceptos enriquecidos) y los 4 resúmenes
introducen solo **2 wikilinks sin artículo propio**, ambos forward references
sembrados en `wiki/conceptos/estupor.md`:

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[estupor_filosófico]]` | 1 (`estupor.md`, Relaciones doctrinales) | filosofía |
| `[[pregunta]]` | 1 (`estupor.md`, Ver también) | gnoseología |

Notas:
- `[[padre]]` y `[[problema]]` ya estaban registrados (sección REG). IRE solo
  aumenta el conteo de `[[problema]]` (+1 en `crisis.md`, enriquecida por IRE);
  la referencia en `autoridad.md` es preexistente.
- **Retargets aplicados (no registrados):** `[[Luigi_Giussani]]` →
  `[[luigi_giussani]]` (documento IRE, «Ver también»); `[[Giussani_CL]]` se
  retiró (el lote no tiene artículo propio; se enlaza `[[comunione_e_liberazione]]`).
- Los 55 wikilinks de los 4 resúmenes `wiki/Resúmenes/il_rischio_educativo_capitoli/`
  resuelven íntegramente (0 huérfanos nuevos desde los resúmenes).
- Índice raw de IRE: columna «Procesado» actualizada (42 filas a «Sí»); solo
  queda «No» la fila de `[[padre]]` (huérfano registrado).

## Resueltos por cobertura de huérfanos de mayor densidad (2026-10-16)

Cobertura de los huérfanos de mayor densidad aún pendientes de artículo
(lista recalculada con `scripts/detectar_huerfanos.py`). Se resolvieron
**12 huérfanos**: 5 con artículo nuevo y 7 con retarget a artículo canónico.
Criterio de retarget: el huérfano designaba un concepto ya cubierto por un
artículo canónico, de modo que crear un artículo nuevo habría duplicado
contenido.

### Artículos nuevos (5)

| Wikilink | Refs. (al detectar) | Artículo nuevo | Fuentes |
|----------|--------------------:|----------------|---------|
| `[[encuentro_con_dios]]` | 10 | `wiki/conceptos/encuentro_con_dios.md` | Giussani — AD (*Affezione e dimora*, vol. 5, caps. 26-27); CUF (*La convenienza umana della fede*) |
| `[[distancia]]` | 7 | `wiki/conceptos/distancia.md` | Giussani — QT4 (*Quasi Tischreden*, vol. 4, cap. 14) |
| `[[insatisfacción]]` | 6 | `wiki/conceptos/insatisfacción.md` | Giussani — REG (*Realtà e giovinezza. La sfida*) |
| `[[sentimentalismo]]` | 5 | `wiki/conceptos/sentimentalismo.md` | Giussani — REG (cap. 12); Tóth — JvC-Rel (Archivos 02, 13, 14) |
| `[[beatificación]]` | 5 | `wiki/conceptos/beatificación.md` | CIC c. 1403 §1-2; Com-CIC-Eunsa (Libro VII); RdS / VdS |

### Retargets a artículos canónicos (7 nombres, 50 referencias)

| Wikilink (huérfano) | Refs. | Resolución |
|---------------------|------:|------------|
| `[[padre]]` (`[[Padre]]`) | 9 | → `[[padres_y_padre]]` (4: padre humano/educación) / `[[dios_padre]]` (5: Dios Padre, contextos trinitarios y bíblico-teológicos) |
| `[[CIC]]` | 9 | → `[[código_de_derecho_canónico]]` |
| `[[SST]]` | 7 | → `[[sacramentorum_sanctitatis_tutela]]` |
| `[[bien]]` | 7 | → `[[bondad]]` (cubre el bien trascendental, SmTh Iª q.5-6) |
| `[[pecado_grave]]` | 6 | → `[[pecado_mortal]]` |
| `[[SST-2010]]` | 6 | → `[[normae_de_gravioribus_delictis]]` |
| `[[ateísmo_práctico]]` | 6 | → `[[ateísmo]]` |

Los retargets se aplicaron con pipe (`[[canónico|texto mostrado]]`) para
preservar el texto original en el cuerpo de los artículos.

### Huérfano nuevo sembrado (1)

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[dicasterio_de_las_causas_de_los_santos]]` | 2 (`beatificación.md`) | personas |

### Conteos actualizados de huérfanos ya registrados

- `[[intelectualismo]]`: 2 → 5 (nuevas referencias en `sentimentalismo.md`;
  ya en `voluntarismo.md`, `pedagogía_religiosa.md`).
- `[[insaciabilidad]]`: 2 → 3 (`insatisfacción.md`).
- `[[virtud_heroica]]`: 1 → 4 (`siervo_de_dios.md`, `beatificación.md`).

### Notas

- El artículo `wiki/conceptos/siervo_de_dios.md` ya existía y enlazaba
  `[[beatificación]]`; con la creación del artículo se cierra el ciclo
  (beatificación ↔ siervo_de_dios).
- `[[beatificación]]` y `[[canonización]]` se distinguen como pasos canónicos
  distintos (culto local vs. universal; el segundo con juicio infalible).
- `[[distancia]]`, `[[insatisfacción]]` y `[[sentimentalismo]]` pertenecen al
  cuerpo doctrinal de Giussani ya incorporado (QT4, REG); `[[encuentro_con_dios]]`
  completa la serie antropológica de AD/CUF.
- Verificación: tras aplicar los retargets no queda ninguna referencia a las
  formas huérfanas (`[[padre]]`, `[[CIC]]`, `[[SST]]`, `[[SST-2010]]`,
  `[[bien]]`, `[[pecado_grave]]`, `[[ateísmo_práctico]]`) fuera de este registro.

## Sembrados por el procesamiento de Youth and Chastity (JvC-Eng) — Mons. Tihámer Tóth (2026-10-16)

La fuente canónica `raw/Bases_doctrinales-raw/youth_and_chastity/` fue procesada y sus 8 resúmenes completados. Durante la verificación de huérfanos, se registraron los siguientes wikilinks sin artículo propio sembrados por los resúmenes y los artículos enriquecidos.

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[instinto_de_imitación]]` | 1 (`06_capítulo_v_luchando_contra_el_dragón.md`) | moral |

Notas:
- El resto de huérfanos referenciados por los 8 resúmenes y por `wiki/conceptos/castidad.md`, `continencia.md`, `vergüenza.md`, `abnegación.md`, `embriaguez.md`, `educación_a_la_castidad.md`, `educación_sexual.md`, `educación_del_carácter.md` ya figuraban registrados en el tracker.

## Sembrados por el procesamiento de Introducción al Antiguo Testamento (IAT) — J. L. Sicre

Fecha: 2026-10-19. Fuente: `raw/Bases_doctrinales-raw/Introduccion_al_Antiguo_Testamento_capitulos/`.

**Artículos nuevos (resuelven huérfanos previos):**

- [[pentateuco]] — artículo nuevo.
- [[historia_deuteronomista]] — artículo nuevo.
- [[guerra_santa]] — artículo nuevo.

**Huérfanos nuevos sembrados** (forward references desde los artículos enriquecidos):

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[conquista_de_canaán]]` | 2 (`historia_deuteronomista.md`, `guerra_santa.md`) | Biblia |
| `[[deuteronomio]]` | 2 (`historia_deuteronomista.md`, `guerra_santa.md`) | Biblia |
| `[[historia_de_israel]]` | 2 (`historia_deuteronomista.md`, `josé_luis_sicre` vía documento) | Biblia |
| `[[josué]]` | 1 (`historia_deuteronomista.md`) | Personas |
| `[[jueces]]` | 1 (`historia_deuteronomista.md`) | Biblia |
| `[[profetismo]]` | 2 (`profetas.md`, `josé_luis_sicre.md`) | Biblia |
| `[[salomón]]` | 1 (`historia_deuteronomista.md`) | Personas |

Los demás wikilinks de los artículos IAT resuelven a artículos canónicos ya existentes (`maná`, `intercesión`, `promesas_de_dios`, `sabiduría_divina`, `fe_de_abraham`, `misericordia_divina`, `conocimiento_de_dios`, `ciencia_y_fe`, etc.).

## Sembrados por el procesamiento de Hail, Holy Queen (HHQ) — Scott Hahn

Fecha: 2026-10-19. Fuente: `raw/Bases_doctrinales-raw/Hail, Holy Queen  the Mother of God in the word of God - Hahn, Scott/`.

**Artículos nuevos (resuelven o crean referencias):**

- [[hermanos_de_jesús]] — artículo nuevo (Mc 6,3; Helvidio y Jerónimo; «primogénito»).
- [[mujer_del_apocalipsis]] — artículo nuevo (Ap 12; María, Iglesia e Israel; el Arca).
- [[hail_holy_queen]] — documento nuevo.

**Huérfanos nuevos sembrados** (forward references desde los artículos enriquecidos y el documento):

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[abba]]` | 1 (`filiación_divina.md`) | Teología bíblica |
| `[[familia_de_nazaret]]` | 1 (`hermanos_de_jesús.md`) | Cristología |
| `[[santiago_el_menor]]` | 1 (`hermanos_de_jesús.md`) | Personas |

`salve_regina`, `letanías_lauretanas` y `sacerdocio_real` ya estaban registrados como huérfanos por fuentes anteriores; HHQ añade una referencia a `salve_regina` desde el documento descriptivo. Los demás wikilinks de los artículos HHQ resuelven a artículos canónicos existentes (`caná`, `misterios_del_rosario`, `jerusalén_celestial`, `providencia`, `apologética`, `ecumenismo`, `evangelización`, `mérito`, `justificación`, `dogma`, `patrística`, `recapitulación`, `david`, `apocalipsis`, etc.).

## Sembrados por el procesamiento de Jesús and the Jewish Roots of Mary (JRM) — Brant Pitre

Fecha: 2026-10-19. Fuente: `raw/Bases_doctrinales-raw/Jesus_and_the_Jewish_Roots_of_Mary_-_Brant_James_Pitre_capitoli/`.

**Artículos nuevos:**

- [[nueva_raquel]] — artículo nuevo (Raquel, Jer 31,15; Mt 2,18; maternidad doliente e intercesión).
- [[brant_pitre]] — persona nueva.
- [[jesus_and_the_jewish_roots_of_mary]] — documento nuevo.

**Huérfanos nuevos sembrados** (forward references desde los artículos enriquecidos, el documento y los resúmenes):

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[raquel]]` | 2 (`nueva_raquel.md`, resumen 12) | Personas / AT |
| `[[josé_hijo_de_jacob]]` | 2 (`nueva_raquel.md`, resumen 12) | Personas / AT |
| `[[nuevo_moisés]]` | 1 (`arca_de_la_nueva_alianza.md`) | Cristología |
| `[[hora_de_jesús]]` | 1 (`dolor_de_maría.md`, resumen 11) | Cristología joánica |
| `[[maría_en_el_calvario]]` | 2 (`madre_de_la_iglesia.md`, resumen 14) | Mariología |
| `[[sion]]` | 1 (índice JRM, resumen 11) | Teología bíblica |
| `[[iglesia_de_jerusalén]]` | 1 (`hermanos_de_jesús.md`) | Eclesiología |
| `[[edward_sri]]` | 1 (`reina_madre.md`, nota de JRM) | Personas |
| `[[tradición_judía]]` | 1 (índice JRM) | Teología bíblica |

Los demás wikilinks de los artículos JRM resuelven a artículos canónicos existentes (`belén`, `discípulo_amado`, `magníficat`, `caná`, `éxodo`, `sábado`, `pasión_de_cristo`, `sepultura_de_cristo`, `mesianismo_de_cristo`, `resurrección_de_la_carne`, `prefiguraciones_de_cristo`, `patrística`, etc.).

## Sembrados por el procesamiento de Il dono della confessione (IDC) — Antonio María Sicari

Fecha: 2026-10-19. Fuente: `raw/Bases_doctrinales-raw/il_dono_della_confessione_capitoli/`.

**Artículos nuevos:**

- [[ateísmo_práctico]] — artículo nuevo (negación existencial de Dios por la conducta).
- [[pecado_como_mal_camino]] — artículo nuevo (el pecado como «camino malo»).
- [[il_dono_della_confessione]] — documento nuevo.

**Huérfanos nuevos sembrados** (forward references desde los artículos enriquecidos y los resúmenes):

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[falso_testimonio]]` | 3 (`mentira.md`, resumen 03, `../Vocabulario_bíblico/144_labios.md`) | Moral |
| `[[vida_eclesial]]` | 2 (resumen 06) | Eclesiología |
| `[[acto_de_dolor]]` | 1 (resumen 09) | Moral / Sacramental |

**Retarget (variante canónica):**

- `[[honra_a_los_padres]]` → `[[cuarto_mandamiento]]` (resumen 03): «Honra a tu padre y a tu madre» es el cuarto mandamiento, ya tratado en `cuarto_mandamiento.md`; se conserva `[[piedad_filial]]` para la virtud.

Los wikilinks `[[01_il_dono_della_confessione]]` a `[[09_come_celebrare_il_sacramento_della_riconciliazione]]` enlazan los resúmenes de `wiki/Resúmenes/il_dono_della_confessione_capitoli/` y el detector los resuelve (no son huérfanos). Los demás wikilinks de los artículos IDC resuelven a artículos canónicos existentes (`verdad`, `conciencia`, `tentación`, `familia`, `perdón`, `misericordia`, `amor`, `alianza`, etc.).

## Sembrados por el procesamiento de Instituciones cenobíticas (IC) — Juan Casiano

Fecha: 2026-10-19. Fuente: `raw/Bases_doctrinales-raw/instituciones_capitulos/`. Artículos ya existentes desde la sesión anterior (7 vicios capitales + [[casiano]]); en esta fase se completaron los 15 resúmenes de la fuente.

**Huérfanos nuevos sembrados** (forward references desde los resúmenes de `wiki/Resúmenes/instituciones_capitulos/`):

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[discernimiento_de_pensamientos]]` | 4 (resúmenes 07, 09 y 12) | Ascética / logismoi casianos (no confundir con [[discernimiento_de_espíritus]]) |
| `[[salmodia]]` | 2 (resúmenes 05 y 06) | Liturgia / oración |
| `[[juicio_temerario]]` | 2 (resúmenes 10 y 12) | Moral ascética |
| `[[teófilo_de_alejandría]]` | 1 (resumen 02) | Persona / historia |
| `[[san_basilio]]` | 1 (resumen 03; ya registrado antes, se mantiene) | Persona / Padres capadocios |
| `[[oración_habitual]]` | 1 (resumen 01) | Ascética / oración |
| `[[oración_de_lectura]]` | 1 (resumen 05) | Liturgia / oración |
| `[[instabilidad_monástica]]` | 1 (resumen 10) | Espiritualidad monástica |
| `[[horas_canónicas]]` | 1 (resumen 06) | Liturgia |
| `[[celo_espiritual]]` | 1 (resumen 13) | Ascética |
| `[[apatheia]]` | 1 (resumen 01) | Ascética patrística (pureza y paz de la mente) |
| `[[castor]]` | 1 (resumen 03) | Persona / obispo de Apto, destinatario |

**Retarget (variantes canónicas):**

- `[[pobreza_evangelica]]` → `[[pobreza_evangélica]]`
- `[[frutos_del_Espíritu_Santo]]` → `[[frutos_del_espíritu_santo]]`
- `[[juan_crisóstomo]]` → `[[san_juan_crisóstomo]]`
- `[[lucifer]]` → `[[satanás]]` (resumen 15: caída de Luzbel)

**Corrección ortográfica (2026-10-19):** los artículos `discrecion` e `instituciones_cenobiticas` se renombraron con tilde a `[[discreción]]` y `[[instituciones_cenobíticas]]`; todos los wikilinks del vault se actualizaron. Los antiguos retargets hacia las formas sin tilde ya no aplican.

Los demás wikilinks de los resúmenes IC resuelven a artículos canónicos existentes (`monaquismo`, `castidad`, `humildad`, `obediencia_religiosa`, `paciencia`, `acedia`, `vanagloria`, `soberbia`, `ocho_vicios_capitales`, `trabajo_manual`, `cenobitismo`, `renuncia_y_seguimiento`, `temor_de_dios`, `perfección_cristiana`, `ayuno`, `abstinencia`, `gula`, `avaricia`, `ira`, `tristeza`, `fornicación`, etc.).

## Sembrados por el procesamiento de Kings and Prophets (KOC) — 2026-10-19

Procesamiento integral de `raw/Bases_doctrinales-raw/kings_ocr_clean/`: 35 personas (Salomón a Sedecías), 7 conceptos nuevos ([[división_del_reino]], [[reino_de_israel]], [[reino_de_judá]], [[profetismo]], [[samaritanos]], [[unción_de_los_reyes]], [[historia_deuteronomista]]), 4 conceptos enriquecidos y 62 resúmenes. Los siguientes wikilinks quedan sembrados como forward references desde los artículos y resúmenes; ninguno tiene artículo propio todavía.

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[asiria]]` | Alta (documento, rr. 39, 42, 44, 47, 50) | Historia / imperio |
| `[[deuteronomio]]` | Alta (documento, rr. 49, 50) | AT / Pentateuco |
| `[[restauración]]` | Alta (documento, rr. 58, 60) | Teología de la historia |
| `[[castigo_de_dios]]` | Media (rr. 44, 58) | Teología bíblica |
| `[[siria]]` | Alta (rr. 21–23, 27, 29) | Historia / reinos vecinos |
| `[[baal]]` | Alta (rr. 17–18, 53) | Religiones antiguas |
| `[[becerros_de_oro]]` | Media (rr. 09, 11) | Idolatría |
| `[[reina_del_cielo]]` | Baja (r. 53) | Idolatría / religiones del Próximo Oriente |
| `[[senaquerib]]` | Media (rr. 47, 48) | Persona / Asiria |
| `[[nabot]]` | Baja (r. 20) | Persona / narrativa de Ajab |
| `[[baruc]]` | Baja (r. 56) | Persona / escriba de Jeremías |
| `[[hananías]]` | Baja (r. 55) | Persona / falso profeta |
| `[[meguido]]` | Baja (rr. 50, 51) | Lugar / geografía bíblica |
| `[[laquis]]` | Baja (r. 57) | Lugar / arqueología |
| `[[carquemis]]` | Baja (rr. 50, 54) | Lugar / batalla |
| `[[silo]]` | Baja (r. 53) | Lugar / santuario |
| `[[anatot]]` | Baja (rr. 52, 56) | Lugar / patria de Jeremías |
| `[[samaria]]` | Media (rr. 44, 51) | Ciudad / capital del Norte |
| `[[medos]]` | Baja (rr. 50, 51) | Historia / pueblos |
| `[[caldeos]]` | Baja (r. 51) | Historia / pueblos |
| `[[escitas]]` | Baja (r. 51) | Historia / pueblos |
| `[[tiglat-pileser_iii]]` | Baja (r. 42) | Persona / Asiria |
| `[[salmaneser_v]]` | Baja (r. 44) | Persona / Asiria |
| `[[sargón_ii]]` | Baja (r. 44) | Persona / Asiria |
| `[[neco_ii]]` | Baja (rr. 50–52) | Persona / Egipto |
| `[[nabopolasar]]` | Baja (rr. 50, 51) | Persona / Babilonia |
| `[[ciáxares]]` | Baja (r. 51) | Persona / Medía |
| `[[guedalías]]` | Baja (r. 57) | Persona / gobernador de Judá |
| `[[helcías]]` | Baja (rr. 48, 52) | Persona / sumo sacerdote y padre de Jeremías |
| `[[joacaz]]` | Baja (rr. 52) | Persona / rey de Judá |
| `[[joaquín]]` | Baja (rr. 52, 54) | Persona / rey de Judá |
| `[[reforma_de_josías]]` | Media (rr. 48, 49) | Historia / reforma religiosa |
| `[[reforma_de_ezequías]]` | Media (rr. 46, 47) | Historia / reforma religiosa |
| `[[asedio_de_jerusalén]]` | Media (rr. 47, 54, 57) | Historia / 597 y 587 a.C. |
| `[[destrucción_del_templo]]` | Media (rr. 53, 57) | Historia / teología del Templo |
| `[[cartas_de_laquis]]` | Baja (r. 57) | Arqueología |
| `[[tradición_yahvista]]` | Baja (r. 49) | AT / fuentes documentarias |
| `[[tradición_elohísta]]` | Baja (r. 49) | AT / fuentes documentarias |
| `[[código_de_la_alianza]]` | Baja (rr. 49, 60) | AT / derecho |
| `[[diez_mandamientos]]` | Baja (rr. 49, 60) | Moral / AT |
| `[[reino_davídico]]` | Baja (rr. 45, 60) | Teología política |
| `[[día_del_señor]]` | Resuelto (artículo canónico `día_del_señor`) | — |

**Resueltos por este procesamiento:** `[[profetismo]]`, `[[salomón]]`, `[[deuteronomio]]` (nuevo, en la lista de lagunas), `[[templo_de_jerusalén]]` (renombrado a minúsculas), `[[jeremías]]` y `[[ezequiel]]` (movidos de `conceptos/` a `personas/`).

**Total detectado por el script tras el lote: 3.677 huérfanos únicos.**

## Resueltos por cobertura de los huérfanos de mayor densidad de KOC — 2026-10-19

Se crearon los cinco artículos de mayor densidad detectados tras el procesamiento de Kings and Prophets:

| Artículo nuevo | Huérfano resuelto | Fuentes principales |
|----------------|-------------------|---------------------|
| `[[asiria]]` | `asiria` | VocTeoBib («Naciones», «Autoridad», «Agua»), KOC 39-51, IAT 25 |
| `[[baal]]` | `baal` | VocTeoBib («Ídolos», «Elías»), SmTh II-II q.64/111/172, KOC 17-20 y 53, IAT 26 |
| `[[siria]]` | `siria` | VocTeoBib («Naciones»), KOC 21-29 y 42, IAT 25 |
| `[[deuteronomio]]` | `deuteronomio` | CEC §120/2096/2129/2449/2697, VocTeoBib, KOC 48-50, IAT 10 |
| `[[restauración]]` | `restauración` | VocTeoBib («Agua», «Designio de Dios», «Babel», «Autoridad», «Celo»), KOC 56-59, IAT 26 |

**Huérfanos nuevos sembrados por estos artículos** (forward references sin artículo propio):

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[ageo]]` | `restauración` | Persona / profeta postexílico |
| `[[zacarías]]` | `restauración` | Persona / profeta postexílico |
| `[[tritoisaías]]` | `restauración` | AT / crítica literaria (Is 56-66) |
| `[[deuteroisaías]]` | `restauración` | AT / crítica literaria (Is 40-55) |

Los demás wikilinks de los cinco artículos resuelven a canónicos existentes (`idolatría`, `profetismo`, `naciones`, `imperio`, `exilio`, `babilonia`, `jerusalén`, `pentateuco`, `ley`, `alianza`, `pueblo_elegido`, `justicia_social`, `nueva_alianza`, `resto_de_israel`, `mesías`, `esperanza`, `teología_de_la_historia`, `siervo_de_yahvé`, etc.).

## Resueltos: profetas de la restauración — 2026-10-19

Se crearon los cuatro artículos que cerraban los huérfanos sembrados por [[restauración]] y por el procesamiento de KOC:

| Artículo nuevo | Huérfano resuelto | Fuentes principales |
|----------------|-------------------|---------------------|
| [[ageo]] | `ageo` | IAT 26; KOC 15; VocTeoBib «Templo», «Profeta»; CEC §120; Ag 1-2; Esd 3-6 |
| [[zacarías]] | `zacarías` | IAT 26; KOC 15; VocTeoBib «Templo», «Profeta»; CEC §120; Zac 1-8 |
| [[deuteroisaías]] | `deuteroisaías` | IAT 26; KOC 41; CEC §120; Is 40-55 |
| [[tritoisaías]] | `tritoisaías` | IAT 26; VocTeoBib «Templo»; CEC §120; Is 56-66 |

**Huérfanos nuevos sembrados por estos artículos** (forward references sin artículo propio):

| Wikilink | Referencias | Categoría |
|----------|-------------|-----------|
| `[[ciro]]` | `ageo`, `deuteroisaías` | Persona / Persia aqueménida |
| `[[zorobabel]]` | `ageo`, `zacarías` | Persona / gobernador de Judá |
| `[[apocalíptica]]` | `zacarías` | AT / género literario |

Los demás wikilinks de los cuatro artículos resuelven a canónicos existentes (`restauración`, `templo_de_jerusalén`, `exilio`, `profetas`, `profetismo`, `isaías`, `ezequiel`, `siervo_de_yahvé`, `profecía_mesiánica`, `justicia_social`, `babilonia`, `baal`, `alianza`, `pueblo_elegido`, `nueva_alianza`, `esperanza`).

## Clasificación de huérfanos de alta densidad — 2026-10-19

Se clasificaron los cuatro huérfanos de mayor densidad indicados en la sesión, aplicando el criterio del skill: **Nuevo** (concepto genuino sin artículo), **Variante** (mismo concepto bajo otro nombre) o **Sin cobertura**.

| Huérfano | Refs. | Clasificación | Acción ejecutada |
|----------|-------|---------------|------------------|
| `doctrina_social` | 6 | **Variante** de [[doctrina_social_de_la_iglesia]] | Retarget de los 6 wikilinks al artículo canónico |
| `imagen_y_semejanza_de_dios` | 5 | **Variante** de [[imagen_y_semejanza_divina]] | Retarget de los 5 wikilinks (link original `imagen_y_semejanza_de_Dios`) |
| `corazon_inmaculado_de_maria` | 5 | **Variante** de [[inmaculado_corazón_de_maría]] | Retarget de los 5 wikilinks (link original `corazón_inmaculado_de_maría`) |
| `proposito_de_enmienda` | 6 | **Nuevo** | Creado [[propósito_de_enmienda]] con CEC §1450-1453, SmTh IIIª q.85-86, TPCr, PS e IDC |

**Variantes adyacentes resueltas en el mismo paso** (no solicitadas, pero del mismo concepto):

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `doctrina_social_cristiana` | 2 | Variante de [[doctrina_social_de_la_iglesia]] | Retarget |
| `imagen_y_semejanza` | 2 | Variante de [[imagen_y_semejanza_divina]] | Retarget |

**Criterio de la clasificación de `propósito_de_enmienda` como Nuevo:** no es una variante de [[contrición]] —aunque la integra— ni del [[compromiso_de_enmienda]] legionario (conversión institucional). Tiene tratamiento propio en CEC §1451, SmTh IIIª q.85 a.5 y q.86 a.2, TPCr (disposición fundamental para el fruto del sacramento) y PS (tercera de las cinco condiciones de una buena confesión). Queda enlazado desde [[contrición]], [[reincidencia]] y [[sacramento_de_la_reconciliación]].

## Resueltos por lotes de alta densidad (1-3) — 2026-10-19

Se atacaron los huérfanos de mayor repetición en tres lotes de cinco, aplicando el criterio del skill: **Nuevo**, **Variante**, **Demasiado genérico** o **Sin cobertura**.

### Lote 1

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `uzzías` | 11 | Variante de [[uzías]] (doble z) | Retarget de los 11 wikilinks |
| `factores_de_la_realidad` | 6 | Integrado como especificación de [[realidad]] | Sección «Los factores de la realidad» + retarget de los 6 enlaces |
| `nabot` | 6 | **Nuevo** | Creado [[nabot]] (KOC 20; 1 Re 21) |
| `jehoyadá` | 6 | **Nuevo** | Creado [[jehoyadá]] (KOC 36; 2 Re 11-12) |
| `ben_hadad` | 6 | **Nuevo** | Creado [[ben_hadad]] (KOC 21-23; 1 Re 15; 20; 22) |

### Lote 2

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `samaria` | 14 | **Nuevo** | Creado [[samaria]] (KOC 13, 22, 27, 44; 2 Re 17) |
| `conversión_cristiana` | 5 | Variante de [[conversión]] | Retarget de los 5 wikilinks |
| `jerarquía` | 5 | Variante de [[jerarquía_eclesiástica]] | Retarget de los 5 wikilinks |
| `intelectualismo` | 5 | **Nuevo** (dos sentidos: filosófico y pedagógico) | Creado [[intelectualismo]] (Pinckaers; Tóth) |
| `angustia_espiritual` | 5 | **Nuevo** | Creado [[angustia_espiritual]] (QT4; EAC-19) |

### Lote 3

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `resurrección_de_los_cuerpos` | 5 | Variante de [[resurrección_de_la_carne]] | Retarget de los 5 wikilinks |
| `tertuliano` | 5 | **Nuevo** | Creado [[tertuliano]] (Ele_Xto_Stos; patripasianismo; TOTH; HHQ) |
| `historia` | 5 | **Demasiado genérico** | Enlaces convertidos a texto plano: los usos (historia como dimensión, como narración, como período) no se reducen a un concepto único |
| `unidad_cristiana` | 5 | Variante de [[ecumenismo]] | Retarget de los 5 wikilinks |
| `p_arumí` | 5 | **Nuevo** | Creado [[p_arumí]] (LC-2015; documentos legionarios) |

**Variantes adyacentes resueltas en el mismo paso:** `nicea_i` → [[concilio_de_nicea_i]] y `cipriano_de_cartago` → [[san_cipriano]].

**Nuevos huérfanos sembrados por estos artículos:** `cipriano_de_cartago` y `nicea_i` quedaron retargeteados; no se añadieron nuevos enlaces sin destino.

## Lotes 4-6 de cobertura de alta densidad — 2026-10-19

Continuación de los lotes 1-3 con el mismo criterio: **Nuevo**, **Variante**, **Demasiado genérico** o **Sin cobertura**.

### Lote 4

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `gran_mandamiento` | 6 | Variante de [[mandamiento_del_amor]] | Retarget de los 6 wikilinks |
| `beatitud` | 5 | Variante de [[bienaventuranzas]] | Retarget |
| `alma_humana` | 5 | Variante de [[alma]] | Retarget |
| `pena_de_daño` | 5 | Variante de [[pena_de_daño_y_de_sentido]] | Retarget |
| `doctrina_social_de_la_iglesia` | 5 | Variante tipográfica de [[doctrina_social_de_la_iglesia]] | Corrección de acentos del enlace |

### Lote 5

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `word_on_fire` | 6 | **Nuevo** | Creado [[word_on_fire]] (EAC-1, EAC-13) |
| `tantra` | 5 | **Nuevo** | Creado [[tantra]] (DocNDE) |
| `sadhus` | 5 | Integrado en [[hinduismo]] | Retarget de los 5 wikilinks |
| `mandamiento_nuevo` | 4 | Variante de [[mandamiento_del_amor]] | Retarget |
| `sacerdocio_real` | 4 | Variante de [[sacerdocio_bautismal]] | Retarget |

**Normalización adicional:** 47 archivos con wikilinks de varias palabras separados por espacios (p. ej. `[[gracia santificante]]`, `[[adoración eucarística]]`) se normalizaron a la convención de guiones bajos cuando el artículo canónico existía.

### Lote 6

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `jotam` | 4 | **Nuevo** | Creado [[jotam]] (KOC 36-41; 2 Re 15; 2 Cr 27) |
| `gobierno_limitado` | 4 | **Nuevo** | Creado [[gobierno_limitado]] (EAC-21) |
| `jesuitas` | 4 | Variante de [[compañía_de_jesús]] | Retarget |
| `baasa` | 4 | **Nuevo** | Creado [[baasa]] (KOC 12-13, 21; 1 Re 15-16) |
| `zorobabel` | 4 | **Nuevo** | Creado [[zorobabel]] (IAT 35; VocTeoBib «rey»; Ag 2; Zac 3-6) |

## Sembrados por el análisis cultural de Corazón (COR) — Edmondo De Amicis (2026-10-20)

Fecha: 2026-10-20. Fuente: `raw/Analisis_cultural-raw/corazon_capitulos/` (*Corazón* / *Cuore*, 1886). Análisis: `wiki/analisis_cultural/corazon_de_amicis.md`.

**Naturaleza del lote:** la fuente es una obra secular; no crea artículos de concepto ni de persona. Los wikilinks de su índice y de su nota de análisis apuntan a artículos canónicos existentes, salvo los que aquí se siembran como huérfanos intencionales.

**Huérfanos nuevos sembrados:**

| Wikilink | Referencias | Categoría | Nota |
|----------|-------------|-----------|------|
| `[[luto]]` | 7 (mapa mensual COR: Mar, Abr, Jun, Oct, Nov) | Antropología / escatología | Retarget desde el homónimo «duelo» (combate): aquí designa el luto por la muerte de un ser querido |
| `[[estudio]]` | 5 (Feb, Nov, Dic) | Educación | Se retargetó «amor de la ciencia» a este concepto; el artículo existente [[estudiosidad]] cubre la virtud, no el acto de estudiar |
| `[[generosidad]]` | 3 (Feb, Nov) | Moral | Ya registrado; COR añade referencias |
| `[[desinterés]]` | 3 (Mar, Jun, Nov) | Moral | Distinto de [[desprendimiento]] (este último sí tiene artículo) |
| `[[mala_compañía]]` | 3 (Mar, Dic) | Moral / educación | Categoría central en la pedagogía de De Amicis (Franti, Votino, Garofi) |
| `[[garibaldi]]` | 3 (Mar, Jun) | Personas / Risorgimento | Figura histórica; aparece en «El pequeño vigía lombardo» y en el elogio fúnebre de marzo |
| `[[cavour]]` | 2 (Mar) | Personas / Risorgimento | Junto a Garibaldi en el discurso patriótico |
| `[[mazzini]]` | 2 (Abr) | Personas / Risorgimento | Mencionado en el relato patriótico de abril |
| `[[víctor_manuel_ii]]` | 1 (Ene) | Personas / Risorgimento | El rey citado como padre de la patria |

**Retargets y decisiones de enlace aplicadas en el índice COR:**

- «valor» (coraje) → [[fortaleza]]; se evita el homónimo axiológico [[valor]] (Giussani).
- «duelo» (combate) → [[fortaleza]]; el duelo por la muerte → `[[luto]]`.
- «piedad filial» / «amor filial» hacia los padres → [[cuarto_mandamiento]]; se evita el sentido teológico de [[piedad_filial]] y [[amor_filial]] (hacia Dios).
- «amor maternal» → [[maternidad]].
- «respeto» (reverencia debida a maestros, ancianos, superioridad social) → [[honor]]; se evita [[respeto]] en su sentido de virtud de la templanza / Teología del Cuerpo.
- «vejez» → [[ancianos]]; «infancia» → [[niño]]; «amor de la ciencia» → `[[estudio]]`.
- «admiración» se deja como texto plano (no hay artículo ni concepto correlativo claro).

Los demás wikilinks del índice COR resuelven a artículos canónicos (`caridad`, `pobreza`, `educación`, `trabajo`, `patria`, `sacrificio`, `cuarto_mandamiento`, `fortaleza`, `muerte`, `amistad`, `gratitud`, `compasión`, etc.).

## Resueltos por cobertura de huérfanos de mayor densidad (lote 7, 2026-10-20)

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `pranayama` | 6 | **Nuevo** | Creado [[pranayama]] (DocNDE; cf. [[yoga]], [[kundalini]], [[tantra]]) |
| `josue` | 6 | **Nuevo** | Creado [[josué]] como persona (IAT cap. 13; CEC §§120.707; VocTeoBib; CrSJP; EAC) |
| `estudio` | 5 | **Nuevo** | Creado [[estudio]] (CEC; COR; REG; Pinocchio; Sicari; Constituciones LC) |
| `discapacidad` | 5 | **Nuevo** | Creado [[discapacidad]] (CEC §1700; MDO caps. 5 y 12; CMC) |
| `conversion_personal` | 5 | **Nuevo** | Creado [[conversión_personal]] (CEC §§1431-1432; RC; CRPS-2020; Informe 1941-2019; Antología LC) |

**Retargets aplicados:** `[[conversión personal]]` y `[[Conversión personal]]` → `[[conversión_personal]]` en `wiki/Resúmenes/Para_encuentro_profesores/` (3 enlaces en 3 archivos).

**Huérfanos nuevos sembrados (forward references):** `[[río_jordán]]` (1) y `[[jericó]]` (1), ambos desde [[josué]]; cuentan con material suficiente en IAT y en la tradición bíblica para artículo propio.

## Resueltos por cobertura de huérfanos de mayor densidad (lote 8, 2026-10-20)

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `zacqueo` | 6 | **Nuevo** | Creado [[zaqueo]] (Lc 19,1-10; CrSJP; identificación_con_cristo; nulidad_del_hombre) |
| `votos_especificos_rc` | 4 | **Nuevo** | Creado [[votos_específicos_rc]] (Estatutos RC Art. 5; LC-Wik; cf. [[voto_privado]]) |
| `virtud_heroica` | 4 | **Nuevo** | Creado [[virtud_heroica]] (causas de canonización; Sicari; EAC-12; TPCr) |
| `virtudes_teorales` | 4 | **Retarget** | [[virtudes_teorales]] → [[virtudes_teologales]] (Constituciones LC; Consideraciones carismas) |
| `vida_fraterna_en_comunidad` | 4 | **Nuevo** | Creado [[vida_fraterna_en_comunidad]] (Constituciones LC cap. 4; Capítulos 2014/2018; El encuentro con Cristo; Antología DP) |

**Retargets aplicados:** `[[zacqueo]]` en `wiki/conceptos/identificación_con_cristo.md` (2) y `wiki/conceptos/nulidad_del_hombre.md` (2).

## Sembrados por el procesamiento de 2 Samuel (2SamBr) — Robert Barron (2026-10-26)

Comentario teológico a 2 Samuel (Brazos, 2015). Índice raw auditado (30/30 archivos), documento descriptivo [[segundo_libro_de_samuel_barron]] y enriquecimiento de [[david]]. Los huérfanos siguientes proceden del índice, del documento y de la sección «Según 2 Samuel (Barron)» de [[david]], y quedan como referencias prospectivas con material suficiente en la fuente para artículo propio.

**Conceptos (13)**

| Huérfano | Refs. | Clasificación | Dónde aparece |
|----------|-------|---------------|---------------|
| `[[trascendencia_no_competitiva]]` | 3 (índice, documento, David) | Dogmática / teología de la historia | Introducción; 2 Sm 6–7; clave hermenéutica de todo el comentario |
| `[[alianza_davídica]]` | 3 | Biblia / alianza | 2 Sm 7; cf. [[hijo_de_david]], [[mesías_rey]] |
| `[[dinastía_davídica]]` | 3 | Biblia / mesianismo | 2 Sm 7; 23; promesa de la casa de David |
| `[[primacía_de_la_gracia]]` | 3 | Gracia / soteriología | 2 Sm 7; 9 (*hesed* a Mefibóset); 12 |
| `[[templo_del_cuerpo_de_cristo]]` | 1 | Cristología / templo | 2 Sm 7 (Jn 2,19-21); 24 (era de Arauna) |
| `[[mosaico_bíblico]]` | 1 | Hermenéutica | Prefacio de la serie (imagen de Ireneo) |
| `[[censo]]` | 2 | Biblia / moral | 2 Sm 24 |
| `[[demagogia]]` | 2 | Moral / política | 2 Sm 15 (Absalón roba los corazones) |
| `[[rebelión]]` | 2 | Moral / política | 2 Sm 15; 20 |
| `[[asesinato]]` | 2 | Moral | 2 Sm 11 (Urías); 3 (Abner); 4 (Isbaal) |
| `[[abandono]]` | 1 | Espiritualidad / pasión | 2 Sm 15 (huida de David) |
| `[[rechazo_de_cristo]]` | 1 | Cristología | 2 Sm 10 (embajadores humillados) |
| `[[violación]]` | 1 | Moral | 2 Sm 13 (Tamar) |

**Personas (15)**

| Huérfano | Refs. | Clasificación | Dónde aparece |
|----------|-------|---------------|---------------|
| `[[saúl]]` | 1 | Persona / AT | 2 Sm 1; 3–4 (casa de Saúl) |
| `[[natán]]` | 1 | Persona / profeta | 2 Sm 7; 12 |
| `[[absalón]]` | 1 | Persona / AT | 2 Sm 13–19 |
| `[[joab]]` | 1 | Persona / AT | 2 Sm 2–3; 11; 14; 18; 20 |
| `[[mefibóset]]` | 1 | Persona / AT | 2 Sm 9 (cf. [[david]]) |
| `[[mical]]` | 1 | Persona / AT | 2 Sm 6 |
| `[[urías]]` | 1 | Persona / AT | 2 Sm 11 |
| `[[betsabé]]` | 1 | Persona / AT | 2 Sm 11–12 |
| `[[amnón]]` | 1 | Persona / AT | 2 Sm 13 |
| `[[tamar]]` | 1 | Persona / AT | 2 Sm 13 |
| `[[simei]]` | 1 | Persona / AT | 2 Sm 16; 19 |
| `[[ahitofel]]` | 1 | Persona / AT | 2 Sm 15–17 |
| `[[husai]]` | 1 | Persona / AT | 2 Sm 15–17 |
| `[[rizpa]]` | 1 | Persona / AT | 2 Sm 21 |
| `[[arauna]]` | 1 | Persona / AT | 2 Sm 24 (era del jebuseo) |

**Ya registrados o canónicos (no se duplican):** `[[creatio_ex_nihilo]]` (retargetado a [[creación]] el 2026-10-26), `[[contrición]]`, `[[problema_del_mal]]`, `[[belleza]]`, `[[calumnia]]`, `[[confianza_en_dios]]`, `[[nueva_alianza]]` (todos con artículo).

**Retargets aplicados en el índice de la fuente:** `[[elección_divina]]` → [[eleccion_divina]]; `[[lealtad]]` → [[fidelidad]].

**Resueltos el 2026-10-26 (cobertura del lote 2SamBr):** se crean 2 artículos nuevos —[[trascendencia_no_competitiva]] (con CEC §§300-308, SmTh Iª q.105 a.4-5, 2Samuel, Catholicism y ARGREL) y [[alianza_davídica]] (con CEC §§559, 709, 2579, VocTeoBib, 2Samuel y Hahn)— y se enriquece [[creación]] con la sección «Según 2 Samuel (Barron)» sobre la *creatio ex nihilo*. Retargets: `[[dinastía_davídica]]` → [[alianza_davídica]] (en [[david]], [[atalía]], [[división_del_reino]], resumen de 2 Sm 18 y documento 2SamBr); `[[asesinato]]` → [[homicidio]] (documento 2SamBr y resumen de 2 Sm 11); `[[creatio_ex_nihilo]]` → [[creación]] (resumen CEC y índice raw de 2SamBr). Permanecen sembrados: `[[primacía_de_la_gracia]]`, `[[templo_del_cuerpo_de_cristo]]`, `[[mosaico_bíblico]]`, `[[censo]]`, `[[demagogia]]`, `[[rebelión]]`, `[[abandono]]`, `[[rechazo_de_cristo]]`, `[[violación]]` y las 15 personas.

## Resueltos por cobertura de huérfanos de mayor densidad (lote 9, 2026-10-26)

| Huérfano | Refs. | Clasificación | Acción |
|----------|-------|---------------|--------|
| `[[gracia_eficaz]]` | 3 | **Nuevo** | Creado [[gracia_eficaz]] (CEC §§2001-2022; SmTh Iª-IIª q.111 a.2, q.112 a.3; TPCr II Parte cap. IV y III Parte Libro II cap. IV; Denzinger D-1090/D-1097; ciencia media y escuelas tomista/molinista) |
| `[[primacía_de_la_gracia]]` | 3 | **Nuevo** | Creado [[primacía_de_la_gracia]] (CEC §§2001/2022; EG 112; 2SmBr 2 Sm 7, 9, 12; Pinckaers FMC cap. XVII; CLC-2020 55; CVV-2020 386; EFRC 22) |
| `[[cristo_jesus]]` | — | **Retarget** | → [[jesucristo]] (3 resúmenes del Vocabulario bíblico: justicia, justificación, lámpara) |
| `[[constituciones_de_la_legion_de_cristo]]` | — | **Retarget** | → [[constituciones_legionarios_de_cristo]] (3 resúmenes de la Antología del delegado pontificio) |
| `[[esposa_de_cristo]]` | 2 | **Retarget** | → [[iglesia_esposa]] ([[bodas_del_cordero]], resumen CEC 08 y [[juan_de_la_cruz]]) |
| `[[naturaleza_de_cristo]]` | — | **Retarget** | → [[unión_hipostática]] (4 resúmenes del Denzinger: Constantinopla II, Teodoro I, Francfort, Nicea II) |
| `[[pecado_contra_la_castidad]]` | 2 | **Retarget** | → [[lujuria]] ([[impureza]] y 2 resúmenes de *Youth and Chastity*) |
| `[[amor_de_cristo]]` | 0 | **Conservado** como referencia prospectiva (distinción theologal: "amor de Cristo" ≠ "amor a Cristo") |

**Retargets aplicados:** 17 archivos de `wiki/` (conceptos y resúmenes). No se tocó el registro de huérfanos.

**Huérfanos nuevos sembrados (forward references):** `[[disputa_de_auxiliis]]` y `[[molinismo]]`, ambos desde [[gracia_eficaz]], con material suficiente en Denzinger y en la historia de la controversia *De Auxiliis*; `[[christus_vita_vestra]]`, desde [[primacía_de_la_gracia]], con material en CVV-2020 386 y en el índice raw de la fuente.

**Nota de desambiguación:** `naturaleza_de_cristo` se retargeta a [[unión_hipostática]] y no a [[naturaleza_humana_de_cristo]], porque los textos conciliares citados afirman las dos naturalezas en una sola persona. Los dos artículos casi homónimos ([[unión_hipostática]] y [[unidad_hipostática]]) se consolidaron el 2026-10-27 (ver sección final).

## Resueltos por la re-auditoría SmTh IIIa Pars Q16–Q26 y consolidación de duplicados (2026-10-27)

| Huérfano / duplicado | Refs. | Clasificación | Acción |
|----------------------|-------|---------------|--------|
| `[[operacion_de_cristo]]` | 1 | **Nuevo (variante sin tilde)** | Creado [[operación_de_cristo]] (SmTh IIIa q.19 aa.1-2; Denzinger D-264, D-266-267, D-268, D-291; Concilio de Letrán 649 y III de Constantinopla). Retarget de `[[operacion_de_cristo]]` → `[[operación_de_cristo]]` en [[voluntad_de_cristo]]. |
| `[[voluntades_de_cristo]]` | — | **Retarget** | → [[voluntad_de_cristo]] (artículo canónico; el enlace roto estaba en [[concilio_de_letrán_649]]). |
| [[unidad_hipostática]] | — | **Duplicado consolidado** | Contenido único (Denzinger D-13, D-16, D-20, D-25-27, D-39-40) fusionado en [[unión_hipostática]]; artículo eliminado; 13 archivos retargetados ([[eutiques]], [[concilio_de_calcedonia]], [[juan_ii_papa]], [[flaviano_constantinopla]], [[concilio_de_éfeso]], [[gelasio_i]], [[león_i_magno]], [[cirilo_de_alejandría]], [[definición_de_calcedonia]], [[consustancialidad]], [[theotokos]], [[símbolo_atanasiano]], [[tomus_ad_flavianum]]). |
| [[constituciones_lc]] | — | **Duplicado consolidado** | Contenido único (ediciones de 1984 y 1998) fusionado en [[constituciones_legionarios_de_cristo]]; artículo eliminado; 8 archivos retargetados. Variante `[[constituciones_lc_2020]]` → [[constituciones_legionarios_de_cristo]]. |

**Nota:** la consolidación de los dos pares de artículos homónimos cierra la recomendación registrada el 2026-10-26 al final de la sección del lote 9.

---

## Actualización 2026-10-30

- **Duplicado resuelto:** `imitacion_de_cristo` → remisión hacia `[[imitación_de_cristo]]` (fusionado el contenido doctrinal general, CEC, ConcVatII, SmTh, JPII, VS, CJeS, Kempis); 24 archivos repuntados (wiki/ y raw/).
- **Fuentes nuevas registradas** en `raw/Bases_doctrinales-raw/índice.md` (filas 142–151) y `fuentes.md`: 1Pet, JTW, IST, ImC, CathBr, EuchBr, LSC (índice preliminar) y SW, TBRB, TIMB (sin índice).
- **Bug corregido** en `scripts/detectar_pendientes.py`: la rama `else` (índice OK pero procesamiento pendiente) ahora se etiqueta `procesamiento_pendiente` en vez de `sin_índice`, con conteo separado en el resumen.
- **Progreso de resúmenes regenerado** (`scripts/actualizar_progreso_resumenes.py`): 1Pet 9/9, JTW 15/15, CathBr 15/15, LSC 10/10, EuchBr 7/8, IST 0/17, ImC 0/7, corazon 5/10.
- **Inventario de duplicados** creado en `wiki/auditoría/duplicados.md`: 22 pares pendientes (17 conceptos + 5 personas).
- El detector (`detectar_huerfanos.py`) arroja **3713 huérfanos únicos**; no se regeneró el archivo completo en esta sesión (coste alto). Pendiente para la siguiente.

## Actualización 2026-10-31 — artículos descriptivos de 6 fuentes

- **Creados** en `wiki/documentos/`: [[primera_carta_de_pedro]] (1Pet), [[introduccion_a_la_teologia_sacramental]] (IST), [[la_imitacion_de_cristo]] (ImC), [[catholicism_barron]] (CathBr), [[eucharist_barron]] (EuchBr) y [[letter_to_a_suffering_church]] (LSC). JTW y corazon ya tenían documento (`joy_to_the_world`, `analisis_cultural/corazon_de_amicis`).
- **Huérfano sembrado (1):** `crisis_de_los_abusos` — forward reference desde el documento LSC; ya venía siendo enlazado por los resúmenes de esa fuente. Candidato a artículo propio (distinto de [[abuso_sexual_de_menores]]: nombra la crisis eclesial en su conjunto).
- **Retargets aplicados al redactar:** `[[pablo]]`→[[san_pablo]], `[[banquete]]`→[[comida]] (evita dos huérfanos innecesarios).

## Actualización 2026-11-01 — resúmenes de La imitación de Cristo (ImC)

- **Completados los 7 resúmenes de `La_imitacion_de_Cristo_capitulos`** (portada, introducción de Jiménez Duque, bibliografía y los cuatro libros), con 14.600 palabras de resumen y 75 wikilinks distintos. Validados con `validar_resumenes.py` (7/7).
- **Huérfanos sembrados (forward references)** desde esos resúmenes:
  - `[[devotio_moderna]]` — movimiento del siglo XIV en que nace la obra; contenido disponible en la introducción (tres notas típicas, Gerardo Groote, autores, influencia).
  - `[[contemptus_mundi]]` — segundo nombre de la obra y base ascética del libro I; contenido en la introducción y en el c. 1 del libro I.
  - `[[tomás_de_kempis]]` — autor probable (el registro previo lo detectaba desde un resumen de otra fuente); material en la introducción («La cuestión del autor»).
  - `[[naturaleza_caída]]` — libro III, c. 55 («De la corrupción de la naturaleza»); transversal a TPCr y al CEC sobre el pecado original.
  - `[[vanidad_del_mundo]]` — libro I, c. 1 (Qo 1,2) y libro III, cc. 31-44.
  - `[[amor_a_jesucristo]]` — libros II (cc. 7-8) y III (c. 5); distinguir de [[amor_de_dios]] y de [[amor_de_cristo]].
- **Retarget aplicado al redactar:** `[[humildad]]` para el c. 2 del libro II (en lugar de un `humildad_monástica` inexistente).
- **Huérfano resuelto (2026-11-01):** `[[devotio_moderna]]` era variante del artículo canónico [[devoción_moderna]]; los 3 resúmenes que lo enlazaban ahora apuntan a `[[devoción_moderna|devotio moderna]]`, conservando la terminología de la fuente en la etiqueta.

## Actualización 2026-11-01 (bis) — cerrados los huérfanos de ImC

- **Artículos creados** (los huérfanos sembrados al procesar ImC quedan resueltos):
  - [[contemptus_mundi]] (concepto) — segundo nombre de la obra, base ascética del libro I; con CEC §2514 y TPCr n.208-215.
  - [[vanidad_del_mundo]] (concepto) — Qo 1,2 y la enumeración de ImC I,1; distinción expresa frente a [[vanidad]] (vanagloria).
  - [[naturaleza_caída]] (concepto) — CEC §402-406 y el díptico ImC III,54-55 (naturaleza y gracia).
  - [[tomás_de_kempis]] (persona) — semblanza, cuestión de la autoría y recepción; fuentes ImC (estudio preliminar) y HI.
- **Huérfano resuelto por retarget:** `[[amor_a_jesucristo]]` → [[amor_a_cristo|amor a Jesucristo]], enriquecido con sección de ImC (II,7; III,5-6; IV,13.16). Evita duplicar el concepto canónico.
- **Huérfanos nuevos sembrados (2)** desde [[tomás_de_kempis]], con material ya disponible en la introducción de ImC:
  - `[[gerardo_groote]]` — predicador fundador de los Hermanos de la Vida Común; su espíritu y el de Radewijns es el que la Imitación sintetiza.
  - `[[antiespeculativismo]]` — nota de la *devotio moderna* («los devotos desprecian la especulación»), con el «Quid prodest tibi alta de Trinitate disputare» como fórmula.

## Actualización 2026-11-02 — huérfanos sembrados al procesar PWL

- **Artículos creados** (los huérfanos sembrados al procesar PWL quedan resueltos):
  - [[paternidad_sacerdotal]], [[cristo_medico]], [[desarrollo_doctrinal]], [[minorías_creativas]], [[mistagogía]], [[oración_sacerdotal]], [[esponsalidad_sacerdotal]], [[nuevos_movimientos]].
- **Huérfanos nuevos sembrados** (conceptos mencionados en la fuente sin artículo propio; material ya disponible en el índice raw de PWL):
  - `[[parrhesia]]` — Ladaria I §3; *parrhesia* y valentía profética (2 Tim 4:2) frente al relativismo.
  - `[[cultura_cristiana]]` — Pell II §5; generar cultura cristiana para profesar la fe en la Encarnación.
  - `[[ambiente_cristiano]]` — Pell II §5; generar espacios donde no sea un milagro vivir como cristiano.
  - `[[comunidad_cristiana]]` — Chaput IV §5; fomentar comunidades pequeñas e intensas.
  - `[[presencia_pública_de_los_cristianos]]` — Chaput IV §5; la fe nunca es privada.
  - `[[liderazgo_sacerdotal]]` — Chaput IV §3; el sacerdocio diocesano exige ser líder y pastor.
  - `[[descanso_sacerdotal]]` — Chaput IV §4; el día libre como tiempo sin citas.
  - `[[transmisión_de_la_fe]]` — Chaput IV §7; transmitir la experiencia de Cristo.
  - `[[fecundidad_espiritual]]` — Granados prefacio; nueva fecundidad del sacerdote.
  - `[[entrevista]]` — Granados prefacio; género literario de la conversación.
  - `[[cohabitación]]` — Melina III §11; la cohabitación como falsificación presente del amor.
  - `[[amistad_sacerdotal]]` — Melina III §1; amistades sacerdotales y *Latenz/Begleitung*.
  - `[[fraternidad_sacerdotal]]` — Chaput IV §6; grupos de apoyo, examen de vida, oración y confesión en común.
  - `[[coherencia_sacerdotal]]` — Ladaria I §4; «predica el Evangelio; si además lo vives, tanto mejor».

## Actualización 2026-11-02 — huérfanos sembrados al procesar EPL

- **Artículos creados** (los huérfanos sembrados al procesar EPL quedan resueltos):
  - [[acción]], [[extrinsecismo]], [[veritatis_splendor]], [[bien]].
- **Conceptos mencionados en la fuente que ya tenían artículo** (enriquecidos con sección EPL):
  - [[teología_moral]], [[libertad]], [[fe]], [[comunión]], [[reino_de_dios]], [[esperanza]],
    [[espíritu_santo]], [[caridad]], [[amor]], [[deseo]], [[verdad]], [[gloria_de_dios]],
    [[vocación]], [[cristología]], [[eclesiología]], [[moral_cristiana]], [[moral_autónoma]],
    [[razón_práctica]], [[gracia]], [[virtudes]], [[prudencia]], [[ley_moral_natural]],
    [[ley_natural]], [[persona]], [[identidad]], [[dignidad_humana]], [[sacramentos]],
    [[eucaristía]], [[iglesia]], [[conciencia_moral]], [[discernimiento]], [[santidad]], [[moral]].

## Sesión 2026-11-03 — LTL (Living the Truth in Love)

Wikilinks sin artículo propio introducidos por el procesamiento de LTL (sembrados intencionalmente como forward references):

- `[[actus_personae]]` (1)
- `[[adicción]]` (3)
- `[[aelredo_de_rievaulx]]` (6)
- `[[apego]]` (4)
- `[[bob_schuchts]]` (6)
- `courage_y_encourage` (12) — hoy `iniciativas_apostólicas_courage_y_encourage`
- `[[culpa]]` (1)
- `[[daniel_c_mattson]]` (1)
- `[[david_prosen]]` (1)
- `[[deborah_savage]]` (4)
- `[[derechos_del_niño]]` (3)
- `[[desarrollo_psicológico]]` (2)
- `[[douglas_mainwaring]]` (1)
- `[[edith_stein]]` (2)
- `[[enfermedad_de_transmisión_sexual]]` (2)
- `[[eve_tushnet]]` (1)
- `[[fluidez_sexual]]` (3)
- `[[j_budziszewski]]` (1)
- `[[janelle_hallman]]` (2)
- `[[jennifer_roback_morse]]` (3)
- `[[joseph_prever]]` (3)
- `[[lenguaje_bíblico]]` (2)
- `[[orden_de_los_apetitos]]` (2)
- `[[peter_herbeck]]` (1)
- `[[robert_y_susan_cavera]]` (1)
- `[[robin_beck]]` (1)
- `[[salud_pública]]` (2)
- `[[suicidio]]` (2)
- `[[sínodo_de_la_familia]]` (2)
- `[[timothy_g_lock]]` (3)
- `[[timothy_p_flanigan]]` (1)
- `[[trauma]]` (2)

Total nuevos sembrados: 32. Medición global tras LTL: 3756 huérfanos únicos.

### Creados en la segunda pasada (2026-11-03)

- `[[apego]]` → artículo creado.
- `[[fluidez_sexual]]` → artículo creado.
- `[[derechos_del_niño]]` → artículo creado.
- `courage_y_encourage` → artículo creado (renombrado el 2026-11-03 a
  `iniciativas_apostólicas_courage_y_encourage` para que el título declare que
  son iniciativas apostólicas).
- `[[eve_tushnet]]` → artículo creado.
- `[[bob_schuchts]]` → artículo creado.

Medición global tras la segunda pasada: 3751 huérfanos únicos.

## Sembrados por el procesamiento de Word on Fire (WOF) — Robert Barron (2026-11-05)

Procesamiento integral de WOF (artículo descriptivo, 8/8 resúmenes, 18 conceptos enriquecidos). Se siembran
cuatro huérfanos intencionales (forward references con material en la fuente):

- `[[ley_del_don]]` — Gen 22,1-14 (parte III): «tu ser aumenta en la medida en que lo das»; también en `don_de_sí`.
- `[[universalidad_de_la_salvación]]` — Mt 2,1-12 (parte II): los Magos y la transnacionalidad del cuerpo místico.
- `[[nueva_jerusalen]]` — Ap 21,22 (parte VI): la ciudad sin templo.
- `[[identidad_católica]]` — «Ser americano, ser católico» y Neh 8 (parte VI): los muros de la identidad como condición de la misión.

Queda resuelto el huérfano previo `[[word_on_fire]]` con el artículo descriptivo `wiki/documentos/word_on_fire.md`.

## Sembrados por el procesamiento de The Strangest Way (STR) — Robert Barron (2026-11-05)

Procesamiento integral de STR (artículo descriptivo, 7/7 resúmenes, 20 conceptos enriquecidos, 4 artículos nuevos).
Queda resuelto el huérfano previo `[[the_strangest_way]]` con el artículo descriptivo. Se siembran:

- `[[descartes]]` — persona: el fundador de la modernidad y su *cogito*, eje de la crítica de STR (`cartesianismo`, cap. introductorio).
- `[[hauerwas]]` — persona: Stanley Hauerwas, fuente de la «modesta propuesta de paz» y del caso amish (`no_violencia`, `perdón`).
- `[[ego]]` — concepto: el yo replegado sobre sí (*incurvatus in se*) opuesto al centro (`centro_del_alma`).
- `[[hans_urs_von_balthasar]]` — persona: los tipos petrino, paulino y juanino y el theo-drama (`cartesianismo`, `práctica_cristiana`).

Retargets aplicados en los archivos nuevos: `[[práctica]]`→[[práctica_cristiana]], `[[theosis]]`→[[divinización]],
`[[newman]]`→[[john_henry_newman]].

## Resueltos por los artículos nuevos de WOF (2026-11-05)

- `[[ley_del_don]]` → `wiki/conceptos/ley_del_don.md` (artículo nuevo).
- `[[universalidad_de_la_salvación]]` → `wiki/conceptos/universalidad_de_la_salvación.md` (artículo nuevo).
- `[[identidad_católica]]` → `wiki/conceptos/identidad_católica.md` (artículo nuevo).
- `[[nueva_jerusalen]]` → retarget a `[[nueva_jerusalen]]`, artículo canónico enriquecido con la sección de WOF (no se creó duplicado).

## Resueltos por los artículos de persona de STR (2026-11-05)

- `[[descartes]]` → `wiki/personas/descartes.md` (artículo nuevo).
- `[[hauerwas]]` → `wiki/personas/hauerwas.md` (artículo nuevo).
- Siguen sembrados: `[[ego]]`, `[[hans_urs_von_balthasar]]`.

### Sembrados por los artículos de persona de Descartes y Hauerwas (2026-11-05)

- `[[subjetivismo]]` — concepto: el sesgo moderno que funda la verdad en la conciencia privada (`descartes`, `cartesianismo`).
- `[[cuerpo_y_alma]]` — concepto: la unidad sustancial que STR opone al dualismo cartesiano (`descartes`, `cartesianismo`).

## Sembrados por el procesamiento de LGR22 y LGR24 — Robert Barron (2026-11-06)

Se procesan las dos colecciones cuaresmales de Barron (LGR22, Cuaresma 2022; LGR24, Cuaresma 2024): dos documentos descriptivos, veinte resúmenes semanales y secciones por fuente en trece conceptos.

**Resuelto el mismo día (2026-11-06):** el huérfano `[[ego]]` —núcleo de la antropología de ambas fuentes («crucificar el ego»; el yo convertido en dios), citado también en STR y TPCr— se cierra con la creación de `wiki/conceptos/ego.md`, que integra CEC, SmTh, TPCr, STR y las dos colecciones cuaresmales, y queda enlazado desde [[amor_propio]], [[egoísmo]], [[ego-drama]] y [[humildad]].

## Resueltos por los huérfanos de mayor densidad (2026-11-06)

Recuento de enlaces entrantes sobre los 3.836 wikilinks sin artículo (excluidos los de `wiki/auditoría/`). Se crearon los cinco artículos con más demanda real, descartando los enlaces genéricos o artefactos de índice (`[[concepto]]`, 23) y los que ya tenían artículo con otra grafía o acentuación (`[[conferencia_de_pekin]]` → `conferencia_de_pekín`, `[[vocacion_materna]]` → `vocación_materna`, `[[Cristo]]` → `cristo`).

| Wikilink | Enlaces entrantes | Artículo creado |
|----------|------------------:|-----------------|
| `[[joab]]` | 16 | `wiki/personas/joab.md` |
| `[[absalón]]` | 16 | `wiki/personas/absalón.md` |
| `[[cultura_cristiana]]` | 13 | `wiki/conceptos/cultura_cristiana.md` |
| `[[extrinsecismo]]` | 7 | `wiki/conceptos/extrinsecismo.md` |
| `[[aelredo_de_rievaulx]]` | 7 | `wiki/personas/aelredo_de_rievaulx.md` |

Contenido de base: 2 Samuel (Barron) y VocTeoBib para Joab y Absalón; GS 43.53-62, MI, EAC, PWL y MCh para cultura cristiana; GS 43 y EPL cap. IV para el extrinsecismo; LTL cap. 06 (Dennis J. Billy) para Aelredo.

Quedan como candidatos inmediatos, por número de enlaces y peso doctrinal: `[[pastor]]` (7), `[[comunidad_cristiana]]` (7), `[[crisis_de_los_abusos]]` (7), `[[hans_urs_von_balthasar]]` (6), `[[comunión_y_liberación]]` (6), `[[positivismo_lógico]]` (6), `[[molinismo]]` (5) e `[[historia_de_israel]]` (5).

## Resueltos de los huérfanos sembrados por STR (2026-11-06)

Los cuatro wikilinks sembrados por el procesamiento de *The Strangest Way* quedan cerrados:

| Wikilink | Estado |
|----------|--------|
| `[[descartes]]` | `wiki/personas/descartes.md` (creado con STR) |
| `[[hauerwas]]` | `wiki/personas/hauerwas.md` (creado con STR) |
| `[[ego]]` | `wiki/conceptos/ego.md` (creado el 2026-11-05, con CEC, SmTh, TPCr, STR y LGR) |
| `[[hans_urs_von_balthasar]]` | `wiki/personas/hans_urs_von_balthasar.md` (creado el 2026-11-06) |

El artículo de Balthasar se apoya en STR (teología arrodillada, *theo-drama* y los tres arquetipos con la cita de *The Office of Peter and the Structure of the Church*), Catholicism, EAC (Fessio y la distinción ego-drama/theo-drama aplicada a los laicos) y Cabestrero («el Espíritu, exegeta de Jesús»).

## Resueltos: subjetivismo y cuerpo y alma (2026-11-06)

Dos huérfanos de la constelación STR/Descartes, que sostienen la crítica al cartesianismo:

| Wikilink | Enlaces previos | Artículo creado |
|----------|----------------:|-----------------|
| `[[subjetivismo]]` | 6 | `wiki/conceptos/subjetivismo.md` — genealogía cartesiana, traducción religiosa (Kant, Schleiermacher, Tillich, Rahner), consecuencias pastorales, EG 94 (gnosticismo como «fe encerrada en el subjetivismo»), crítica de Newman, Wittgenstein, Goethe y James, y JvC-Rel |
| `[[cuerpo_y_alma]]` | 3 | `wiki/conceptos/cuerpo_y_alma.md` — CEC §§362-368, GS 14, SmTh Iª q.75 a.2 y q.76 a.1, y el diagnóstico del dualismo moderno en STR |

Delimitaciones establecidas: `subjetivismo` frente a `[[subjetividad]]`, `[[relativismo]]`, `[[personalismo]]` e `[[interioridad]]`; `cuerpo_y_alma` frente a `[[dualismo]]`, `[[carne]]`, `[[cuerpo]]`, `[[alma]]` y `[[cuerpo_glorioso]]`.

Queda como candidato inmediato `[[modernidad]]` (4 enlaces), junto a los ya anotados de la sección anterior.

## Resueltos por cobertura de huérfanos de mayor densidad (lote 10, 2026-11-06)

Sesión dedicada íntegramente a huérfanos, priorizando calidad sobre cantidad.
Se detectaron con `scripts/detectar_huerfanos.py` (3.763 huérfanos únicos al
inicio de la sesión) y se eligieron los de mayor densidad con cobertura real
en las fuentes activas.

**Artículos nuevos (7):**

| Artículo | Huérfano resuelto | Fuentes principales |
|----------|-------------------|---------------------|
| [[mente_de_cristo]] | `[[mente_de_cristo]]` (3) | Sap_Chr-2021 nn. 14-16; CVV-2020 221/884 (PDV 26); CLC 2/4/96-100; 1 Co 2,16 |
| [[conciencia_del_pecado]] | `[[conciencia_del_pecado]]` (3) | VS-1993; VocTeoBib «Penitencia-Conversión»; CVV 221-223; JvC 16; Pinkaers V; PoF |
| [[sacrificio_expiatorio]] | `[[sacrificio_expiatorio]]` (2) | CEC 433/615/616/1476/2266; VocTeoBib «Sacrificio»; JdN-II c. «La muerte de Jesús como reconciliación»; Catholicism (Girard) |
| [[cristo_total]] | `[[cristo_total]]` (2) | CEC 695/726/795/1136/1140; TPCr (Cristo total y plenitud de la Iglesia) |
| [[senorio_de_cristo]] | `[[senorio_de_cristo]]` (3) | CompDS 431; VocTeoBib «Señor»; JdN-II (resurrección y confesión); Corcuera, *El amor es más fuerte* |
| [[misterios_de_la_vida_de_cristo]] | `[[misterios_de_la_vida_de_cristo]]` (2) | CEC 512-545; GLit-2024; Ritual_LC_2024 |
| [[cristo_puente]] | `[[cristo_puente]]` (2) | PP cap. 5 (Catalina de Siena); *Diálogo*; EAC-23 |

**Retargets a canónicos (7):**

- `[[bautismo_de_cristo]]` → [[bautismo_del_señor]]
- `[[redencion_de_cristo]]` → [[redención]]
- `[[primera_persona_de_la_trinidad]]` → [[dios_padre]]
- `[[tercera_persona_de_la_trinidad]]` → [[espíritu_santo]]
- `[[teosis]]` → [[divinización]]
- `[[cruz_de_cristo]]` → [[cruz]]
- `[[identidad_en_cristo]]` → [[identidad_cristiana]]

Se conservaron como huérfanos intencionales, por no ser asimilables sin pérdida
de precisión, `[[concilios_cristologicos]]` y `[[cristo_unico_mediador]]`.

## Resueltos por cobertura de huérfanos de densidad 2 (lote 11, 2026-11-06)

Segundo lote de la sesión, centrado en la franja de densidad 2 con cobertura
verificada en el texto de las fuentes.

**Artículos nuevos (3):**

| Artículo | Fuentes principales |
|----------|---------------------|
| [[incorporacion_a_cristo]] | TPCr 352 y 716 (incorporación como piedra angular; sacramentos como perfeccionamiento de la gracia bautismal); escuela francesa (Bérulle, Condren, Isabel de la Trinidad); Rom 6; Col 2-3; Gal 2,20; Jn 15 |
| [[ejemplo_de_cristo]] | CEC 520/561/562; TPCr (causalidad ejemplar en persona, obras y doctrina); 1 Pe 2,21-25; Jn 13,15 |
| [[instauracion_del_reino_de_cristo]] (Concepto LC) | CLC-2020 2 §1; Sap_Chr-2021 n. 3; Corcuera, *El amor es más fuerte* (con RM 20); CompDS 431 |

**Retargets a canónicos (5):**

- `[[milagros_de_jesus]]` → [[milagros_de_cristo]]
- `[[ciudad_de_dios_y_ciudad_terrenal]]` → [[ciudad_de_dios]]
- `[[vida_en_cristo]]` → [[vida_cristiana]]
- `[[cristo_unico_mediador]]` → [[mediador]]
- `[[encuentro_personal_con_cristo_en_la_palabra]]` → [[encuentro_personal_con_cristo]]

Se dejan como huérfanos intencionales `[[concilios_cristologicos]]`, `[[temor_de_cristo]]` y
`[[jesus_historico_y_cristo_de_la_fe]]`, que exigen un tratamiento propio y no
admiten asimilación sin pérdida de precisión.

## Artículos nuevos y retargets del lote 12 (2026-11-06)

- **Artículos nuevos (2):** `hijo_pródigo` (CEC 1439/1465/2839; VocTeoBib «Pecado», «Penitencia-conversión», «Misericordia», «Confesión», «Comida»; Introducción al AT sobre Os 11; Juan Pablo II, *Levantaos, vamos*; Corcuera; Giussani; Barron) y `cantar_de_los_cantares` (CEC 1611; CVV 116; catequesis de Juan Pablo II sobre Gn 2,23; San Bernardo, sermones 40 y 83; Corcuera con DCE 5; Sicari; EAC-9).
- **Retargets a canónicos (4):** `lealtad`→`fidelidad` (TPCr define la fidelidad como lealtad), `pastor`→`pastor_y_rebaño`, `san_bernardo_de_clairvaux`→`san_bernardo`, `comunidad_cristiana`→`comunidad`.
- **Huérfanos descartados por falta de cobertura real:** `molinismo` (0 archivos), `ambiente_cristiano` (1), `positivismo_lógico` (2), `marana_tha` (7 sin desarrollo).

## Huérfanos sembrados por SCV (2026-11-07)

Procesamiento de *Sharing in Christ's Virtues* (Livio Melina). No se crearon artículos de concepto en este lote —el material se integró en artículos canónicos—; los siguientes wikilinks quedan sembrados intencionalmente como forward references, con cobertura real en la fuente:

| Huérfano | Cobertura en SCV | Nota |
|----------|------------------|------|
| ~~cristocentrismo_de_la_virtud~~ | 01:33-35; 06 (todo el capítulo) | **Creado el 2026-11-07 como [[cristocentrismo_en_las_virtudes]]** (nombre canónico definitivo) |
| ~~bien_de_la_persona~~ | 03:101-153; 04:101-153 | **Creado el 2026-11-07** como artículo propio; su complemento, [[bienes_humanos]], también quedó creado ese día |
| [[cruciformidad]] | 06:91-107 | *Cruciformitas* bonaventuriana |
| [[incendium_amoris]] | 06:107-119 | El fuego del Espíritu como principio de las virtudes |
| [[sentire_cum_ecclesia]] | 09:75-95 | Criterio de autenticidad del discernimiento |
| [[norma_categórica_concreta]] | 06:23-55 | Tesis de Balthasar, expuesta con su crítica |
| [[morum_regula]] | 07:15-31 | La Iglesia como regla de costumbres (Agustín) |
| [[fe_que_obra_por_la_caridad]] | 05:51-71 | Ga 5,6 como fórmula de la moral de fe |

**Conceptos existentes enriquecidos (no huérfanos):** `virtud`, `virtud_como_hábito_electivo`, `virtudes_morales_infusas`, `acto_moral`, `conciencia_moral`, `prudencia`, `caridad`, `veritatis_splendor`. `objeto_moral` también existe y se ha usado como enlace válido.

## Huérfanos sembrados por ECP (2026-11-14)

Procesamiento de *Entre chicos por primera vez* (P. Héctor Antoñana, S.I.). Los cuatro conceptos centrales de la fuente se crearon como artículos: [[disciplina_educativa]], [[educación_de_la_libertad]], [[educación_social]] y [[educador_cristiano]]. Quedan sembrados intencionalmente, con cobertura real en la fuente, los siguientes forward references:

| Huérfano | Cobertura en ECP | Nota |
|----------|------------------|------|
| ~~recreo~~ | 14:3-161 | El patio como espacio educativo, los juegos y la organización de la Olimpiada. **Creado el 2026-11-15** como [[recreo]] |
| ~~compañerismo~~ | 04:13-17; 14:47-51; 15:3-83; 16:35-37; 18:45-61 | **Creado el 2026-11-15** como [[compañerismo]] (con VocTeoBib «Prójimo» y JvC 11:7) |
| ~~timidez~~ | 04:7; 04:21-27; 17:53; 18:101-123 | **Creado el 2026-11-15** como [[timidez]] (aviso de método, tres niveles y `## Juicio antropológico y moral`) |
| ~~pedagogía~~ | 12:21-119; 19:169-191; 20:109-121 | Arte de enseñar; se distingue de [[educación]] (el fin) y de [[disciplina_educativa]] (el medio). **Creado el 2026-11-15** como [[pedagogía]] |

**Corrección de variante:** los resúmenes enlazaban `[[ignacio_de_loyola]]`; el canónico es [[san_ignacio_de_loyola]] (ya existente). Retargeteado en `07_orden_orden` y `21_puntos_de_examen`.

## Huérfanos sembrados por la Guía de salud mental (2026-11-15)

Procesamiento de *Salud mental y acompañamiento pastoral en el contexto de crisis humanitarias* (Dicasterio para el Servicio del Desarrollo Humano Integral). Los 13 resúmenes introducen un forward reference:

| Huérfano | Cobertura | Nota |
|----------|-----------|------|
| [[resiliencia]] | cap. 6 completo («Reconocer y fomentar la resiliencia») | Término de origen psicológico: si se crea artículo propio, exige el método de `juicio-doctrinal` (aviso de método y `## Juicio antropológico y moral`) — **resuelto el 2026-11-15** |

**Correcciones de variante:** `[[acompañamiento]]` → [[acompañamiento_pastoral]] y `[[desarrollo_humano_integral]]` → [[desarrollo_integral]] (ambos canónicos ya existentes).

## Resuelto: resiliencia (2026-11-15)

`[[resiliencia]]` tenía 3 referencias y era el huérfano más citado de la Guía de salud mental. Creado `wiki/conceptos/resiliencia.md` con el método de `juicio-doctrinal`: aviso de método, tres niveles (descriptivo, interpretativo y normativo —el salto de «puede» a «debe»), `## Juicio antropológico y moral` con CEC §1808, §1805, §1731, §1733, §1817-1818, §301, §307, §309, §1505 y §618, y `## Perspectivas por fuente` con SMACP (cap. 6 completo) y *Los dones de la imperfección* de Brené Brown (hitos 3 y 6). Se añade backlink en `salud_mental` (Relaciones doctrinales y Ver también).

## Sembrados por LGR21 — 2026-11-21

Procesamiento de *Lenten Gospel Reflections* (Robert Barron, Word on Fire, Cuaresma 2021). Los 64 resúmenes enlazan los siguientes conceptos y personas sin artículo propio; la cobertura se da en el número de resumen (`wiki/Resúmenes/Lenten Gospel Reflections/`). Se han aplicado los retargets anotados arriba. Los que ya figuraban en el registro (`diablo`, `judas`, `regla_de_oro`) solo añaden referencias.

| Huérfano | Resúmenes |
|----------|-----------|
| [[auto_glorificación]] | 22 |
| [[auto_justificación]] | 55 |
| [[buena_noticia_a_los_pobres]] | 45 |
| [[caifás]] | 40 |
| [[causas_secundarias]] | 53 |
| [[chivo_expiatorio]] | 35, 40 |
| [[communio]] | 24 |
| [[complot]] | 40 |
| [[consummatum_est]] | 61 |
| [[cristóforo]] | 54 |
| [[cuatro_adcciones]] | 59 |
| [[cumplimiento]] | 61 |
| [[curación]] | 45 |
| [[deificación_del_ego]] | 37 |
| [[diablo]] | 37 |
| [[divisiones]] | 33 |
| [[egocentrismo]] | 25 |
| [[eikon]] | 57 |
| [[esclavitud]] | 37 |
| [[grano_de_trigo]] | 34 |
| [[humildad_del_logos]] | 31 |
| [[icono_del_padre]] | 19, 31 |
| [[jonás]] | 09 |
| [[judas]] | 43, 44 |
| [[luz_y_tinieblas]] | 27 |
| [[mandamiento]] | 23 |
| [[misterio_del_mal]] | 43 |
| [[negación_de_sí_mismo]] | 03 |
| [[nuevo_david]] | 50 |
| [[nuevo_moisés]] | 23 |
| [[obras_de_dios]] | 39 |
| [[opresión]] | 29 |
| [[principio_y_fin]] | 32 |
| [[publicanos_y_pecadores]] | 05 |
| [[purificación_del_templo]] | 20 |
| [[rechazo]] | 21 |
| [[regla_de_oro]] | 10, 14 |
| [[rené_girard]] | 35, 40 |
| [[rescate]] | 16 |
| [[respetabilidad]] | 57 |
| [[ruach_yahweh]] | 45 |
| [[santo_sepulcro]] | 63 |
| [[sepulcro_vacío]] | 47, 48 |
| [[serpiente_de_bronce]] | 27 |
| [[simón_de_cirene]] | 54 |
| [[traición]] | 43 |
| [[trono_de_david]] | 38, 41 |
| [[validez_de_los_sacramentos]] | 15 |
| [[verónica]] | 55 |

**Candidatos inmediatos** por densidad y centralidad en la fuente: `[[sepulcro_vacío]]`, `[[santo_sepulcro]]`, `[[misterio_del_mal]]`, `[[ruach_yahweh]]`, `[[consummatum_est]]`, `[[cristóforo]]`, `[[simón_de_cirene]]`, `[[verónica]]` y las personas `[[judas]]`, `[[caifás]]`, `[[jonás]]` y `[[rené_girard]]`.

## Sembrados por BCF — *Building a Culture of the Family* (2026-11-22)

Procesada la fuente de Livio Melina (20/20 resúmenes, documento descriptivo y
8 artículos enriquecidos), quedan registrados como forward references **2
enlaces sin artículo**, todos nuevos. Se usaron canónicos existentes para el
resto de conceptos (`familia`, `cultura`, `teología_del_cuerpo`, `cuerpo`,
`castidad`, `perdón`, `homosexualidad`, `paternidad_responsable`,
`pastoral_familiar`, `misericordia`, `ideología_de_género`, …). «Misterio
nupcial» se retargeteó al canónico `[[teología_nupcial]]`, que ya tiene artículo.

| Huérfano | Resúmenes que lo enlazan | Prioridad |
|----------|--------------------------|-----------|
| [[diferencia_sexual]] | 08, 09, 10 | Alta — eje de la teología del cuerpo en BCF; ya desarrollado en `teología_del_cuerpo` y `cuerpo` |
| [[economía_divina]] | 01 (prólogo de Scott Hahn) | Media — aparece en la descripción del método teológico del libro |

**Nota:** `iglesia_doméstica`, `esperanza`, `fe`, `iglesia`, `medios_de_comunicación`,
`lenguaje`, `lenguaje_del_cuerpo` y `teología_nupcial` ya tenían canónico o
registro previo; no se han duplicado.

## Sembrados por CyF — *Cristo y los Fariseos* (Leonardo Castellani) (2026-11-23)

Procesada la fuente CyF (26/26 resúmenes, documento descriptivo, ficha del autor
y 22 artículos nuevos), quedan registrados como forward references **20 wikilinks
nuevos sin artículo** en el documento, los artículos y los resúmenes. Los ya
registrados `caifas`, `jesus_historico`, `abominacion_de_la_desolacion`, `idolo` y
`sublimacion` solo suman referencias y no se duplican. Se retargetearon a los
resúmenes numerados reales todas las referencias sin numerar a capítulos
(`el_dulce_nazareno`→`05_ii_el_dulce_nazareno`, `sobre_la_castidad`→`24_sobre_la_castidad`,
`la_ultima_parabola`→`19_apéndice_iv_la_última_parábola`, …).

| Wikilink | Referencias | Categoría | Prioridad |
|----------|-------------|-----------|-----------|
| `[[juicio_doctrinal]]` | 14 | miscelánea | Alta — skill de método; las 14 citas son avisos de cautela del autor |
| `[[reglas_para_sentir_con_la_iglesia]]` | 4 | miscelánea | Alta — regla ignaciana, cubierta en `ejercicios_espirituales` |
| `[[expulsion_de_los_tratantes_del_templo]]` | 4 | biblia | Alta — episodio evangélico central en la defensa de Cristo |
| `[[mesianismo_politico]]` | 4 | miscelánea | Media — categoría de la tentación mesiánica |
| `[[dad_al_cesar]]` | 3 | miscelánea | Media — episodio evangélico (Mt 22,15-22) |
| `[[carlos_biestro]]` | 2 | biblia | Alta — corrector de la edición; persona sin ficha |
| `[[antonio_quarracino]]` | 2 | miscelánea | Media — primado argentino, prologuista de la obra |
| `[[lazarillo_de_tormes]]` | 2 | miscelánea | Baja — referencia literaria del autor |
| `[[mascara_y_mentira]]` | 2 | miscelánea | Alta — núcleo de la tesis del fariseísmo en CyF |
| `[[soberbia_religiosa]]` | 1 | miscelánea | Alta — componente del fariseísmo |
| `[[ovejas]]` | 1 | miscelánea | Media — imagen del pastor y las ovejas |
| `[[gran_receso]]` | 1 | miscelánea | Media — hipótesis escatológica del autor |
| `[[doble_profericion_del_elenco]]` | 1 | miscelánea | Media — exégesis de Lucas 11 y Mateo 23 |
| `[[cuerpo_social]]` | 1 | miscelánea | Media — analogía de la secta como cáncer |
| `[[oportunismo_politico]]` | 1 | miscelánea | Media — vicio denunciado en la última parábola |
| `[[concordia]]` | 1 | miscelánea | Media — amistad social, base de la sociedad |
| `[[marx]]` | 1 | miscelánea | Media — persona; el concepto `marxismo` ya tiene artículo |
| `[[guerra_espanola]]` | 1 | miscelánea | Baja — juicio histórico del autor (apéndice III) |
| `[[celos]]` | 1 | miscelánea | Baja — referencia al capítulo IX |
| `[[bibliografia]]` | 1 | miscelánea | Baja — entrada del índice onomástico |

## Sembrados por CAM — *Calvary and the Mass* (Fulton J. Sheen, 2026-11-23)

Forward references introducidas por el índice raw, el documento descriptivo, los
10 resúmenes y los artículos enriquecidos. Los ya registrados `noche_oscura_del_alma`
y `pobres` solo suman referencias y no se duplican. Se han retargeteado a canónicos
existentes `padre celestial`→[[dios_padre]], `Magdalena`→[[santa_maría_magdalena]],
`colecta`→[[pobres]], `consummatum_est`→[[cruz]], `envío_misionero`→[[evangelización]],
`sanctus_de_zacarías`→[[veneración]] y `veneración_de_maría`→[[madre_de_dios]].

| Wikilink | Referencias | Categoría | Prioridad |
|----------|-------------|-----------|-----------|
| `[[veneración]]` | 4 | mariología | Alta — distinta del culto de latría; la fuente la usa para María y los santos |
| `[[iglesia_triunfante]]` | 4 | eclesiología | Alta — los coros celestes responden «Deo gratias» al final de la Misa |
| `[[vestiduras_litúrgicas]]` | 4 | liturgia | Media — el Calvario como catedral del Sumo Sacerdote; imagen final de la sacristía |
| `[[abel]]` | 3 | biblia | Media — sangre que clama al cielo, figura del Cordero (cap. 6) |
| `[[ángeles_caídos]]` | 3 | angelología | Media — conocieron el mal con claridad y su decisión fue irrevocable (cap. 1) |
| `[[co_redentora]]` | 3 | mariología | Alta — expresión devocional de Sheen, no definición dogmática; cotejar con CEC/ConcVatII |
| `[[deicidio]]` | 3 | cristología | Media — acusación a los verdugos; el perdón de la primera Palabra la relativiza (cap. 1) |
| `[[felix_culpa]]` | 3 | soteriología | Media — «He made our very crime a happy fault» (cap. 5) |
| `[[oveja_perdida]]` | 3 | biblia | Media — imagen de la humanidad extraviada vuelta al Padre (cap. 7) |
| `[[talentos]]` | 3 | escatología | Media — parábola de Mt 25,14-30 en el balance del Último Evangelio (cap. 7) |
| `[[isabel_cheney]]` | 2 | miscelánea | Baja — autora del poema citado al cierre de la obra (cap. 7) |

## Sembrados por SW — *Seeds of the Word* (Robert Barron)

Forward references introducidas por el índice de la fuente, el documento descriptivo y los cinco resúmenes. Los enlaces se retargetearon a canónicos existentes cuando había variante: `doctrina_social`→[[doctrina_social_de_la_iglesia]], `política`→[[cristianismo_y_política]], `propiedad`→[[propiedad_privada]], `varón`→[[varón_y_mujer]].

| Wikilink | Referencias | Categoría | Prioridad |
|----------|-------------|-----------|-----------|
| `[[técnica]]` | 1 | teología de la cultura | Media — Bacon y Descartes, el dominio de la naturaleza y la arrogancia tecnológica (parte IV); ya usado por Weizenbaum y [[ciencia_y_fe]] |
| `[[edad_media]]` | 1 | historia de la teología | Media — la *curiositas* mal entendida, la *studiositas* y la deuda medieval de la modernidad (parte II); ya usado por NDC |

## Sembrados por NDC — *Newman on Doctrinal Corruption*

Referencias contadas sobre los resúmenes, el documento descriptivo, los artículos nuevos y las secciones añadidas a [[desarrollo_doctrinal]], [[infalibilidad_papal]] y [[john_henry_newman]].

| Wikilink | Referencias | Categoría | Prioridad |
|----------|-------------|-----------|-----------|
| `[[richard_hurrell_froude]]` | 2 | persona | Media — historiador y aliado antierastiano de Newman (cap. 2) |
| `[[joseph_fessler]]` | 2 | persona | Media — secretario del Vaticano I y autor de *True and False Infallibility* (cap. 5) |
| `[[john_acton]]` | 2 | persona | Media — interlocutor de Döllinger, «set the university in the place of the hierarchy» (cap. 5) |
| `[[johannes_franzelin]]` | 1 | persona | Baja — oficio *discendi* del pueblo fiel (conclusión) |
| `[[reinhard_hütter]]` | 1 | persona | Media — criterio de continuidad y crítica del presentismo eclesial |
| `[[alfred_loisy]]` | 2 | persona | Media — el modernismo que usa a Newman (introducción y cap. 5) |
| `[[marie_joseph_lagrange]]` | 1 | persona | Baja — respuesta exegética a Loisy (cap. 5) |
| `[[richard_frederick_littledale]]` | 1 | persona | Baja — destinatario de las cartas de 1872 sobre los límites de la infalibilidad |
| `[[anglicanismo]]` | +2 | eclesiología | Ya registrado — la *Via Media* y el Movimiento de Oxford (cap. 2) |
| `[[historia]]` | +3 | teología fundamental | Ya registrado — la historia como lugar del desarrollo y del dogma (caps. 1-2, 5) |


## Sembrados por FTH — *Finding True Happiness* (Fulton J. Sheen, 2026-11-25)

Procesada la fuente FTH (19/19 resúmenes, documento `finding_true_happiness.md`, dos conceptos nuevos —[[contentamiento]] y [[placer]]— y doce artículos canónicos enriquecidos). Quedan sembrados **12 wikilinks sin artículo propio**, con el contenido ya localizado en el raw para cuando se aborden:

| Wikilink | Referencias en FTH | Contenido disponible |
|---|---|---|
| `[[john_neumann]]` | dedicatoria (portada) e introducción, L43-49 | Obispo de Filadelfia (1811-1860), primer obispo canonizado de EE. UU.; la depresión de sus años veinte, el abandono del consuelo y «You, my God, are the font both of aridity and grace»; el paralelo con Sheen |
| `[[voluntad_propia]]` | cap. 10, L7; cap. 12, L5 | La filosofía de la propia voluntad y el choque de egos; el río con orillas frente al pantano «liberal» |
| `[[juicio_temerario]]` | cap. 6, L9; cap. 9, L13 | La crítica ajena como consuelo de conciencias inquietas; buscar manchas en otros para distraer la propia miseria (Lc 18,11) |
| `[[sumisión]]` | cap. 12, L3; introd., L51 | Necesidad profunda del corazón; liberalismo falso y totalitarismos; «you gain control by submission» |
| `[[martirio_de_la_verdad]]` | cap. 12, L15 | El sendero estrecho, las vetas de metal y los granos de oro; «it takes a heap of virtuous living… to discover Truth» |
| `[[santificación_del_trabajo]]` | cap. 4, L13; cap. 16, L19 | El trabajo en la perspectiva de la eternidad; «mopping an office for the love of God is "bigger" than running the office for the love of money» |
| `[[autoestima]]` | cap. 8, L5; cap. 10, L9; cap. 5, L7 | Crítica del «complejo de inferioridad» como enfermedad; el pretendido complejo es de superioridad; la humildad como verdad |
| `[[autoexpresión]]` | cap. 10, L5 | La cultura de la «self-expression» que excluye todo autodominio y su efecto en la salud mental |
| `[[riqueza]]` | cap. 6, L5; cap. 5, L5 | Tener frente a ser; el rico humilde que ayuda al pobre en lugar de usarlo |
| `[[celos]]` | cap. 14, L5 | Cuarta causa del descontento, ocasionada por la melancolía o por el odio a quien posee lo deseado |
| `[[hedonismo]]` | `placer.md` | La tercera ley del placer: buscado como fin se pierde; ayuno y fiesta frente a fiesta y resaca |
| `[[descontento]]` | `contentamiento.md` | Las cuatro causas y los tres remedios; «el descontento nunca es rico» |

Los ya registrados `envidia`, `codicia`, `tristeza`, `soledad`, `silencio` y `descanso` solo suman referencias. Medición con `detectar_huerfanos.py --md` tras el lote: **3.602 huérfanos únicos** (3.590 antes de FTH).

**Resuelto (2026-11-25):** `[[john_neumann]]` cuenta ya con artículo propio en `wiki/personas/john_neumann.md`, con la dedicatoria y la semblanza de FTH (portada, L15-18; introducción, L41-51), su lugar entre los santos de América (*Ecclesia in America*, cap. VI, nota 35) y el decreto de aprobación de sus virtudes citado por *Lumen gentium* (nota 155). Quedan **11 sembrados** de este lote. El artículo no siembra ninguno nuevo: la aridez se trata como texto llano y se enlaza a `[[noche_oscura]]` y `[[consolación]]`.

## Sembrados por CJC — *The Cries of Jesus from the Cross* (fases 1-4, 2026-11-26)

Procesadas las cuatro fases de CJC (60 archivos: portada, introducción, las siete palabras completas y apéndices), con documento `the_cries_of_jesus_from_the_cross.md`, 60 resúmenes y secciones por fuente en [[siete_palabras_de_cristo]], [[perdón]], [[misericordia]], [[amor_de_dios]], [[libertad]], [[avaricia]], [[caridad]], [[pobreza]], [[contentamiento]] y [[fulton_sheen]]. Quedan sembrados **17 wikilinks** sin artículo propio; el contenido ya está localizado en el raw:

> **Fase 4 (2026-11-26):** no sembró huérfanos nuevos. Sus wikilinks se retargetearon a canónicos existentes ([[pecado_original]], [[abraham]], [[compasión_de_maría]], [[cielo]], [[visión_beatífica]], [[sacramento_de_la_penitencia]], [[sanación]], [[unión_con_dios]], [[mandamientos]], [[amor_al_prójimo]], [[generosidad]], [[duda]], [[pensamiento]], [[inteligencia]], [[sentido_de_la_vida]], [[apóstoles]], [[ambición]], [[maría_magdalena]], [[esclavitud]], [[dispersión]], [[consagración]], [[dios_padre]], [[amistad]], [[canonización]], [[gratitud]], [[episcopado]]); los únicos tres sin artículo que aparecen en los textos nuevos —`celos` (ya sembrado en fase 1), `falta_de_confianza_en_dios` y `voto_de_caridad`— son preexistentes y ya constan en el registro.

| Wikilink | Contenido disponible |
|---|---|
| `[[celos]]` | variante afectiva de la envidia (cap. 4) |
| `[[cristo_crucificado]]` | «to know nothing… except Jesus Christ and him crucified» (1 Cor 2,2; introd.) |
| `[[deicidio]]` | «the Crucifixion is not murder; it is deicide» (cap. 5) |
| `[[juicio_temerario]]` | juzgar sin mandato ni conocimiento del corazón (cap. 3) |
| `[[mártires]]` | el P. Pro, Esteban y los 12.000 asesinados en España (caps. 3 y 4) |
| `[[the_seven_last_words]]` | obra de 1933, primera columna de la antología (documento) |
| `[[viudez]]` | la cruz de las viudas, «particularly dear to Him» (cap. 7 de la Segunda Palabra) |
| `[[ángeles_caídos]]` | los que «knew what they were doing» y no tienen redención (cap. 1) |
| `[[abandono]]` | abandono del alma por Dios y de Dios por el alma; cuarta palabra (caps. 27-30) |
| `[[indiferencia]]` | tibieza, «seated in indifference»; hambre de justicia (caps. 36-37, 40) |
| `[[burla]]` | burla como saludo del infierno; intelligentsia (cap. 32) |
| `[[túnica_inconsútil]]` | Jn 19,23, tejida por María; unidad de la Iglesia (cap. 25) |
| `[[verónica]]` | el rostro de Cristo en el velo (cap. 22) |
| `[[mediación_de_maría]]` | María vínculo con Cristo y la Iglesia; Visitación/Rosario (cap. 25) |
| `[[sensacionalismo]]` | religión dramática frente a la fe silenciosa (cap. 48) |
| `[[lujo]]` | exceso de confort y olvido del alma (cap. 38) |
| `[[disciplina]]` | disciplina sistemática y «la hora» de la Cruz (cap. 49) |

Los ya registrados o existentes como canónicos (`comunismo`, `ira`, `envidia`, `esperanza`, `fortaleza`, `ignorancia`, `humanismo`, `sed`, `intención`, `obras`, `pecado_de_omisión`, `historia_de_la_salvación`, `reparación`) solo suman referencias.

## Sembrados por LIWL — *Life Is Worth Living* (Fulton J. Sheen) (2026-11-26)

Procesada la fuente LIWL (49/49 resúmenes, índice verificado, documento
descriptivo y 11 artículos enriquecidos: `sufrimiento`, `conciencia`,
`libertad`, `comunismo`, `educación`, `mujer`, `trabajo`, `oración`,
`matrimonio`, `sexualidad` y `carácter`). Se retargetearon cuatro enlaces a
canónicos existentes en lugar de sembrarlos: `lincoln` → `abraham_lincoln`,
`lucas_evangelista` → `san_lucas`, `tomás_de_aquino` → `santo_tomás_de_aquino`
y `civilización` → `civilización_y_cultura`. Quedan **35 wikilinks nuevos sin
artículo**, sembrados desde los resúmenes y el documento:

| Huérfano | Prioridad | Dónde aparece |
|----------|-----------|----------------|
| [[autoexpresión]] | Alta | 14, 44 — teoría pedagógica criticada; par conceptual de `represión` |
| [[represión]] | Alta | 17, 44 — «reprimir el mal libera el bien» |
| [[conocimiento_por_sustitución]] | Alta | 43 — la erudición sin inteligencia |
| [[unidad_del_conocimiento]] | Alta | 43 — teoría de la pirámide frente a la estantería |
| [[intención_divina]] | Alta | 39, 48 — santificación del trabajo |
| [[santificación_del_trabajo]] | Alta | 39 — remedio espiritual a la alienación |
| [[materialismo_dialéctico]] | Alta | 10, 42 — Hegel, Feuerbach, Marx |
| [[lucha_de_clases]] | Alta | 10, 42 — motor de la historia |
| [[problema_social]] | Alta | 46 — el buen samaritano como respuesta |
| [[filantropía]] | Media | 46 — distinta de la caridad |
| [[revelación_privada]] | Media | 35 — Fátima |
| [[fatiga]] | Media | 24 — estancamiento frente a agotamiento |
| [[aburrimiento]] | Media | 39 — efecto del trabajo mecanizado |
| [[amor_utilitario]] | Media | 13 — el otro amado por el placer que da |
| [[intimidad]] | Media | 28 — grados de intimidad; distinto de `derecho_a_intimidad` |
| [[hijos]] | Media | 29 — bendición y carga |
| [[psicología]] | Media | 34, 40 — método patológico universalizado |
| [[complejo_de_inferioridad]] | Media | 34 — leído como soberbia |
| [[idea_directriz]] | Baja | 33 — hablar con una sola idea |
| [[libertad_de_expresión]] | Baja | 18 — límites de la tolerancia |
| [[flexibilidad]] | Baja | 31 — el «liberal» como esnob del tiempo |
| [[altruismo]] | Baja | 37 — evolución del amor (raw truncado) |
| [[cruz_roja]] | Baja | 30 — ejemplo institucional |
| [[juramento_de_hipócrates]] | Baja | 30 — ética médica |
| [[energía_atómica]] | Baja | 06 — ciencia y responsabilidad |
| [[mujer_adúltera]] | Baja | 38 — escena evangélica |
| [[nacimiento_de_cristo]] | Baja | 36 — Navidad |
| [[salvador_del_mundo]] | Baja | 36 — título cristológico |
| [[adoración_en_espíritu_y_verdad]] | Baja | 21 — la samaritana |
| [[david_y_goliat]] | Baja | 49 — historia de una nación |
| [[rusia]] | Baja | 16, 42 — historia y psicología religiosa |
| [[dostoievski]] | Baja | 39 — «no hay culpa, solo hambre» |
| [[jung]] | Baja | 39 — neurosis y sentido |
| [[kafka]] | Baja | 32 — el absurdo contemporáneo |
| [[tomás_apóstol]] | Baja | 25 — la duda y la reparación |

**Nota:** los conceptos centrales de la fuente ya tenían artículo y se
enriquecieron en lugar de duplicarse. Medición tras el lote: **3.737
huérfanos únicos** (3.661 antes de LIWL; 3.741 antes de los cuatro retargets).

## Sembrados por TPC — *The Priority of Christ* (Robert Barron) (2026-11-26)

Procesada la fuente TPC (28/28 resúmenes, índice verificado, documento
descriptivo y tres artículos enriquecidos: `prioridad_de_cristo`,
`santísima_trinidad` e `iconos`). Se aplicaron tres retargets a canónicos
existentes en lugar de sembrarlos: `no_competitividad_divina` →
`trascendencia_no_competitiva`, `anismo` (errata de «anarquismo») →
`anarquismo` y la mención `icono` → `iconos`. Quedan **21 wikilinks nuevos
sin artículo**, sembrados desde los resúmenes, el índice y el documento:

| Huérfano | Dónde aparece |
|----------|----------------|
| [[agnosticismo_teológico]] | cap. 11 — agnosticismo en Tomás y James |
| [[anarquismo]] | cap. 11 — posición moderna frente a la teología natural |
| [[bernard_longergan]] ✅ retargeteado a [[bernard_lonergan]] (2026-11-30) | caps. 6, 10 y bibliografía — *Method in Theology* |
| [[bonaventura]] | índice analítico — entrada «Bonaventure» |
| [[bruce_marshall]] ✅ resuelto 2026-11-30 | cap. 7 y contraportada — *The Priority of Christ* |
| [[concilio_de_efeso]] | cap. 1 y bibliografía — Marian dogmas |
| [[david_tracy]] | cap. 8 — hermenéutica de la correlación |
| [[deontologismo]] ✅ resuelto 2026-11-30 | cap. 15, documento e índice — ética kantiana y occamista |
| [[edmund_husserl]] | cap. 17 y bibliografía — fenomenología y Edith Stein |
| [[emmanuel_levinas]] | caps. 16-17 y bibliografía — el rostro y la alteridad |
| [[fundacionalismo]] | documento — criterio epistémico moderno |
| [[guillermo_de_occam]] ✅ retargeteado a [[guillermo_de_ockham]] (2026-11-30) | cap. 15 — origen del deontologismo |
| [[jean_luc_marion]] ✅ resuelto 2026-11-30 | cap. 3, índice y bibliografía — *God without Being* |
| [[jürgen_habermas]] | cap. 10 y bibliografía — *The Theory of Communicative Action* |
| [[pequeño_camino]] | cap. 18 — espiritualidad de Teresa de Lisieux |
| [[relaciones_subsistentes]] | cap. 14 — Tomás contra los arrianos |
| [[teología_postliberal]] | documento e índice analítico — propuesta de Barron |
| [[univocidad_del_ser]] | cap. 11 — ocamismo y Dios «ser supremo» |
| [[verbo_interior]] | cap. 14 — emanación del Verbo en *Summa contra gentiles* |
| [[william_james]] | cap. 11 y bibliografía — pragmatismo religioso |
| [[índice_analítico]] | apéndice — inventario de la edición impresa |

Ya registrados, y que solo suman referencias: `coinherencia`,
`epistemología`, `experiencialismo_expresivo`, `intersubjetividad`,
`rené_girard`, `simplicidad_de_dios`, `wittgenstein` y otros. Medición tras
el lote: **3.758 huérfanos únicos** (3.737 antes de TPC).

## Sembrados por LCh — *Life of Christ* (fase 1, 2026-11-27)

Wikilinks introducidos por la fase 1 de LCh (preliminares y capítulos 1-8) sin artículo propio. Se siembran como referencias adelantadas; cada uno indica dónde está su contenido.

| Wikilink | Dónde aparece | Contenido disponible en el raw |
|---|---|---|
| `cansancio` | índice LCh, cap. 8 | «Christ was weary in His work, not of it»; las dos grandes conversiones hechas en la fatiga (cap. 8, L13-17) |
| `comercio` | índice LCh, cap. 6 | El mercado del templo, los hijos de Anás y el cambio de moneda (cap. 6, L5) |
| `discípulos` | índice LCh, cap. 5 | Los cinco primeros llamados en el Jordán (cap. 5, L16) |
| `esteban` | índice LCh, cap. 6 | Su martirio y la acusación contra el Lugar Santo (Hch 6,13; cap. 6, L53) |
| `felipe` | índice LCh, cap. 4 | El eunuco de Etiopía y la explicación de Is 53 (Hch 8,32; cap. 4, L45-49) |
| `hora_de_cristo` | índice LCh, cap. 5 | La «Hora» como Pasión, muerte y gloria; siete menciones en Juan (cap. 5, L47-79) |
| `magnificat` | índice LCh, cap. 2 | El cántico como revolución de los humildes (cap. 2, L43-52) |
| `magos` | resumen 03, índice LCh, cap. 2 | «The scientists of the East»; oro, incienso y mirra (cap. 2, L396-410) |
| `nombre_de_jesús` | índice LCh, cap. 2 | «Josué», «Emmanuel» y la salvación espiritual (cap. 2, L187-205) |
| `presentación_de_jesús` | índice LCh, cap. 2 | Simeón, el *Nunc dimittis* y el signo de contradicción (cap. 2, L311-359) |
| `sabiduría_de_la_cruz` | índice LCh, cap. 7 | La muerte como clave de la doctrina; contraste con Buda y Sócrates (cap. 7, L165-176) |
| `salvador` | resumen 09, índice LCh, cap. 8 | «Savior of the world» por primera vez en Jn 4,42 (cap. 8, L219-223) |
| `samaritana` | resumen 09, documento e índice LCh, cap. 8 | La escala de títulos y la gracia que actúa al cooperar el alma (cap. 8, L38-70 y L219-233) |
| `santos_joaquín_y_ana` | índice LCh, cap. 2 | Mencionados sólo al tratar a los «hermanos» del Señor (cap. 2, L229-247) |
| `simeón` | índice LCh, cap. 2 | El anciano que esperaba la Luz y anuncia la espada (cap. 2, L327-395) |

No se siembran enlaces a `nicodemo`, `herodes_el_grande`, `matanza_de_los_inocentes` ni `nueva_eva`: ya tienen artículo y sólo suman referencias.

### Sembrados por LCh — *Life of Christ* (fase 2, 2026-11-27)

Wikilinks introducidos por los capítulos 9-16 sin artículo propio.

| Wikilink | Dónde aparece | Contenido disponible en el raw |
|---|---|---|
| `banquete` | resumen 14, índice LCh, cap. 13 | El cumpleaños de Herodes, la danza de Salomé y el juramento imprudente; «the organized joy of the jaded» (cap. 13, L77-101) |
| `herodes_antipas` | resumen 14, índice LCh, caps. 13-14 | El tetrarca que teme al Bautista, lo manda decapitar y luego quiere ver a Jesús (caps. 13-14) |
| `judas_iscariote` | resumen 16, índice LCh, caps. 10 y 15 | El primer crack en Cafarnaún, el que robaba de la bolsa y el que se ahorca (cap. 15, L43-51; cap. 16, L115) |
| `san_andrés` | índice LCh, cap. 10 | El que introduce a su hermano en el camino del Señor; la tradición del aceite hirviendo (cap. 10, L47-63) |
| `san_bartolomé` | índice LCh, cap. 10 | Natanael, «no falsehood in him», y la escalera de Jacob cumplida en Cristo (cap. 10, L65-105) |
| `san_felipe` | índice LCh, cap. 10 | El llamado en el Jordán, el cálculo de los doscientos denarios y el «¿qué es esto entre tantos?» (cap. 10, L65; cap. 14, L15-19) |
| `santiago_el_mayor` | índice LCh, cap. 10 | Boanerges, el fuego sobre Samaría y el primer apóstol martirizado (cap. 10, L47-63) |
| `santiago_el_menor` | índice LCh, cap. 10 | El «hermano del Señor», el obispo de Jerusalén y su muerte por la piedra angular (cap. 10, L105-157) |
| `simón_el_zelote` | índice LCh, cap. 10 | El nacionalista y el publicano hechos uno por la llamada | 
| `tomás_el_apóstol` | índice LCh, cap. 10 | «The twins of unbelief and faith»; el apóstol de la duda que confiesa | 
| `unción_de_betania` | resumen 13, índice LCh, cap. 12 | El perfume derramado que anticipa el sepulcro y el beso de Judas (cap. 12, L9-15) |
| `abandono` | resumen 16, índice LCh, cap. 15 | La soledad creciente de Cristo cuando se van la masa, los sabios y Judas |

### Sembrados por LCh — *Life of Christ* (fase 3, 2026-11-27)

Los capítulos 17-30 añaden cinco enlaces sin artículo propio (el resto de sus wikilinks apuntan a canónicos existentes o a huérfanos ya registrados, como `hora_de_cristo`, `luz_del_mundo`, `herodes_antipas`, `magos` y `santiago_el_mayor`):

| Wikilink | Dónde aparece | Contenido disponible en el raw |
|---|---|---|
| `humillación` | índice LCh, caps. 17 y 23 | «It took restraint to hide the Divinity» y la *kenosis* como vaciamiento de la gloria (cap. 18, L11; cap. 23, L15) |
| `luz_del_mundo` | índice LCh, caps. 17, 20 y 22 | Jn 8,12: la Persona, no la doctrina, como luz; los candelabros del atrio (cap. 17, L13; cap. 20, L112) |
| `sinagoga` | índice LCh, cap. 22 | La expulsión del ciego curado y la Puerta que se abre cuando se cierra la sinagoga (cap. 22, L7 y L51) |
| `pueblo_de_israel` | índice LCh, caps. 24 y 28 | La distinción entre descendencia carnal y descendencia según la fe; los doce y las doce tribus; «salvation is of the Jews» (cap. 24, L110-114; cap. 28, L13; cap. 29, L208) |
| `gentiles` | índice LCh, caps. 25, 28 y 29 | El anticipo en Elías y Naamán (cap. 25, L58-64); la misión que pasa a los gentiles tras el rechazo (cap. 28, L101-143); la pared derribada en el Calvario (cap. 28, L139) |

**Medición al cerrar la fase 3: 3.767 huérfanos únicos** (3.763 tras la fase 2). Los dos sembrados nuevos de esta mitad son `pueblo_de_israel` y `gentiles`; la diferencia restante procede de referencias de otras fuentes y de la sincronización del vault, no de este lote.

### Sembrados por LCh — *Life of Christ* (fase 4, 2026-11-27)

Los capítulos 31-45 añaden seis enlaces sin artículo propio. Se enriquecieron además nueve canónicos (`eucaristía`, `sacerdocio_de_cristo`, `lavatorio_de_los_pies`, `pasión_de_cristo`, `juicio`, `resurrección_de_lázaro`, `entrada_en_jerusalén`, `espíritu_santo`, `san_pedro`); los demás wikilinks de la fase apuntan a artículos existentes o a huérfanos ya registrados (`hora_de_cristo`, `gentiles`, `judas_iscariote`, `herodes_antipas`, `unción_de_betania`, `abandono`, `santiago_el_mayor`).

| Wikilink | Dónde aparece | Contenido disponible en el raw |
|---|---|---|
| `lázaro` | resumen 32, índice LCh, cap. 31 | El amigo de Betania: la enfermedad «no es para muerte», el llanto de Cristo y las tres resurrecciones escalonadas (cap. 31, L17-45, L133-165) |
| `betania` | resúmenes 33 y 42, índice LCh, caps. 31-32 y 41 | La casa de Marta, María y Lázaro; la unción en casa de Simón el leproso; el camino del Jueves Santo hacia el huerto (cap. 32, L3; cap. 41, L29) |
| `caifás` | resúmenes 32 y 44, índice LCh, caps. 31 y 43 | El sumo sacerdote que profetiza sobre la muerte vicaria sin saber lo que dice (Jn 11,49-52) y que rasga sus vestiduras ante el «Yo soy» (cap. 43, L116-184) |
| `agonía_de_cristo` | resumen 42, índice LCh, cap. 41 | El sudor de sangre y el primer Rosario; las dos naturalezas y el valor infinito del sufrimiento (cap. 41, L60-104) |
| `traición_de_judas` | resúmenes 39 y 43, índice LCh, caps. 38 y 42 | Los treinta siclos de Za 11,12, el beso como señal convenida y el bocado que abre la puerta a Satanás (cap. 38, L47-55; cap. 42, L3-23) |
| `negación_de_pedro` | resumen 45, índice LCh, cap. 44 | Las tres negaciones escalonadas —la criada, el pórtico, el acento galileo— y la mirada que convierte (cap. 44, L3-66) |

**Retargets aplicados** en los 15 resúmenes y en el índice de la fuente: `san_agustín_de_hipona`→[[agustín_de_hipona]], `nombre_de_jesús`→[[nombre_de_jesus]], `humillación`→[[humillación_de_cristo]], `pueblo_de_israel`→[[israel]] y `mandamiento_nuevo`→[[mandamiento_del_amor]].

**Medición al cerrar la fase 4: 3.772 huérfanos únicos** (3.767 tras la fase 3). El aumento neto de cinco refleja los seis sembrados nuevos menos los enlaces absorbidos por los retargets y los que ya contaban desde otras fuentes; tomar siempre la cifra del detector.

### Sembrados por LCh — *Life of Christ* (fase 5, 2026-11-28)

La fase final (caps. 46-62) añade quince enlaces sin artículo propio. Se enriquecieron ocho canónicos (`siete_palabras_de_cristo`, `resurrección`, `crucifixión`, `ascensión`, `cuerpo_místico_de_cristo`, `primado_de_pedro`, `sagrado_corazón`, `maría`); el resto de los wikilinks de la fase apunta a artículos existentes (`santa_maría_magdalena`, `san_juan_evangelista`, `san_pedro`, `nicodemo`, `sepultura_de_cristo`, `pentecostés`, `notas_de_la_iglesia`, `humanismo`, `profesión_de_tomás`, `bautismo_de_sangre`, `nueva_eva`) o a huérfanos ya registrados (`judas_iscariote`, `simón_de_cirene`, `tomás_el_apóstol`, `túnica_inconsútil`, `sepulcro_vacío`).

| Wikilink | Dónde aparece | Contenido disponible en el raw |
|---|---|---|
| `barrabás` | resumen 48, índice LCh, cap. 47 | El sedicioso y homicida liberado en lugar de Cristo; su mirada que «ya no se atreve a subir»; el símbolo de la libertad comprada por la muerte del Justo (cap. 47, L17-91) |
| `claudia_procula` | resumen 48, índice LCh, cap. 47 | La mujer de Pilato: hija de Julia y nieta de Augusto, el matrimonio que aseguró la carrera de Pilato, el mensaje del sueño como delito castigable y el epítome de lo que el cristianismo haría por la mujer pagana (cap. 47, L163-198) |
| `centurión` | resumen 51, índice LCh, cap. 50 | El que confiesa «verdaderamente este hombre era Hijo de Dios» tras el terremoto; el pagano que cree sin sueños, frente a Claudia (cap. 50, L143-156) |
| `corona_de_espinas` | resumen 48, índice LCh, cap. 47 | La corona trenzada por los soldados, el manto de púrpura y la caña como insignias de la realeza burlada (Is 53,4-5) (cap. 47, L93-135) |
| `descendimiento` | resumen 54, índice LCh, cap. 53 | El Cuerpo bajado y puesto en brazos de la Madre; Nicodemo y José de Arimatea desclavando y retirando la corona (cap. 53, L3-9) |
| `emmaús` | resumen 55, índice LCh, cap. 54 | Los dos discípulos, Cleofás y la interpretación de las Escrituras desde Moisés; el reconocimiento «al partir el pan» y el camino como catequesis pascual (cap. 54, L228-326) |
| `flagelación` | resumen 48, índice LCh, cap. 47 | El «bautismo de sangre»; el azote como componenda de Pilato; el cuerpo abierto antes de la púrpura y las espinas (cap. 47, L93-135) |
| `josé_de_arimatea` | resumen 54, índice LCh, cap. 53 | El rico que pide el Cuerpo a Pilato y da el sepulcro nuevo; «rico en su muerte» (Is 53,9); el huerto y el sepulcro virgen (cap. 53, L5-17) |
| `longino` | resumen 53, índice LCh, cap. 52 | El soldado que abre el costado: curado de una enfermedad de la vista según san Agustín, obispo y mártir, fiesta el 15 de marzo (cap. 52, L27-33) |
| `mujeres_de_jerusalén` | resumen 49, índice LCh, cap. 48 | Las que lloraban en el camino y fueron enviadas a llorar por sí mismas y por sus hijos; el árbol verde y el árbol seco (Lc 23,28-31) (cap. 48, L50-104) |
| `pastoreo` | resumen 58, índice LCh, cap. 57 | «Apacienta mis corderos, apacienta mis ovejas»: el triple encargo que repara la triple negación y la autoridad que nace del amor (cap. 57, L32-49) |
| `sed_de_cristo` | resumen 50, índice LCh, cap. 49 | La quinta palabra: la sed física y la sed de almas; el hisopo, la esponja y el Salmo 68,21-22; «dadme de beber» como «dame tu corazón» (cap. 49, L144-203) |
| `soldado_romano` | resumen 51, índice LCh, cap. 50 | Los legionarios que se burlan del «Rey de los judíos» pensando que cada nación tiene su dios; los que sortean la túnica y los que guardan el sepulcro (cap. 50, L120-143) |
| `título_de_la_cruz` | resumen 49, índice LCh, cap. 48 | «Jesús Nazareno, Rey de los judíos» en hebreo, latín y griego; las tres ciudades y las tres lenguas; «lo que he escrito, escrito está» (Jn 19,19-22) (cap. 48, L104-133) |
| `velo_del_templo` | resumen 52, índice LCh, cap. 51 | Los dos velos rasgados: el del templo, de arriba abajo, y el de la carne; el fin del sacerdocio levítico y el acceso al Santo de los Santos (Hb 9-10) (cap. 51, L3-54) |

**Medición al cerrar la fase 5: 3.785 huérfanos únicos** (3.772 tras la fase 4). **La fuente LCh queda cerrada por completo** (63/63 archivos).

## Sembrados por DdPF — *El diario personal del papa Francisco* (2026-11-28)

Fuente procesada por completo (8/8 archivos, 8/8 resúmenes, índice verificado). No se sembraron wikilinks huérfanos nuevos: los conceptos, personas y documentos citados por la fuente se resolvieron contra artículos existentes o se crearon en la misma unidad (`víctor_manuel_fernández`, `pedro_favre`, `rené_voillaume`, `león_xiv`, `fratelli_tutti`, `dignitas_infinita`, `dilexit_nos`, `aparecida`, `puebla`, `salus_populi_romani`, `virgen_de_fátima`, `virgen_de_luján`). Los candidatos temáticos (`curiosidad reduccionista`, `acusación de sí mismo`, `diario espiritual`) se integraron en artículos canónicos existentes (`curiosidad`, `discernimiento_de_espíritus`, `confianza_en_dios`, `papa_francisco`) en lugar de crear artículos separados.

## Sembrados por PINO — *The Priest Is Not His Own* (2026-11-29)

Fuente procesada por completo (19/19 archivos, índice `archivo → temas` verificado, 19/19 resúmenes validados, documento descriptivo `wiki/documentos/the_priest_is_not_his_own.md`). La mayoría de los conceptos de la fuente se resolvieron contra artículos canónicos existentes (`sacerdocio_ministerial`, `sacerdocio_de_cristo`, `eucaristía`, `presencia_real`, `sacrificio_de_la_misa`, `hora_santa`, `adoración_eucarística`, `sagrario`, `melquisedec`, `víctima`, `kenosis`, `paternidad_sacerdotal`, `virginidad`, `pureza`, `ex_opere_operato`, `liturgia_de_las_horas`, `dirección_espiritual`, `conciencia_moral`, `confesión`, `espíritu_santo`, `pobreza`, `predicación`, `avaricia`, `desesperación`, `contrición`, `maría`). **Cerrados el 30-nov:** los seis wikilinks sembrados tienen ya artículo propio, redactado con citas verificadas en el raw y formato canónico:

| Artículo | Contenido | Capítulos |
|---|---|---|
| `escalera_de_jacob` | Gn 28,12: Cristo, escalera de mediación; el sacerdote como *alter Christus* con relaciones verticales y horizontales; Luza y Bethel | cap. 2 |
| `pan_de_la_presencia` | El «pan de la faz» (Lv 24,7; Ex 25,30): doce panes por las doce tribus, memorial continuo; figura de la Presencia eucarística y de la lámpara del santuario | cap. 12 |
| `sacrificio_vivo` | Rom 12,1 aplicado al cuerpo del sacerdote: la Misa continua, *sarx* y *soma*, la Víctima que marca al ministro | caps. 1 y 16 |
| `vocaciones_sacerdotales` | La vocación como llamada de Dios (Hb 5,4); la oración como medio primario; Ana, Samuel y Timoteo; la santidad como semillero | caps. 2 y 4 |
| `activismo` | La espada de Pedro como símbolo; la «herejía de la acción» (Pío XI y Pío XII); activismo frente a quietismo | caps. 5, 10 y 14 |
| `fracción_del_pan` | La fracción como símbolo de la inmolación; los cántaros de Gedeón; «no unbroken bread, no unbroken bodies» | cap. 1 |

`fracción_del_pan` ya existía (con la IGMR §83) y se enriqueció con la perspectiva de PINO, añadiendo «Distinciones importantes» y «Relaciones doctrinales»; no se duplicó. Los otros cinco son artículos nuevos.

**Cerrado el 29-nov:** `judas_iscariote` (resúmenes 12 y 15) tiene ya artículo propio en `wiki/personas/judas_iscariote.md`, redactado con PINO (cap. 13) y LCh (caps. 38 y 46). No recrearlo ni reabrirlo.

Los enlaces `[[abel]]` (resumen 03), `[[oveja_perdida]]` (resumen 08) y `[[resurrección_de_los_muertos]]` corresponden a huérfanos ya registrados o a artículos existentes, y solo suman referencias.

**Medición tras el lote: 3.816 huérfanos únicos** (3.793 antes de PINO; el aumento corresponde al recuento global del detector).

## Sembrados por TBRB — *The Theology of Robert Barron* (Matthew Levering, 2026-11-30)

Fuente procesada por completo (11/11 archivos, índice `archivo → temas` verificado, 11/11 resúmenes validados, documento descriptivo `wiki/documentos/the_theology_of_robert_barron.md`). El registro anterior daba el lote por cerrado sin huérfanos nuevos; la auditoría de enlaces encontró once wikilinks sin artículo, seis de ellos **variantes ortográficas de páginas existentes** (no debían ser huérfanos) y tres **huérfanos reales sin registrar**.

**Retargets aplicados** en los resúmenes correspondientes:

| Enlace roto | Resumen | Canónico |
|---|---|---|
| `[[michel_corbin]]` | 05 y 11 | `michel_corbin_sj` |
| `[[tomás_de_aquino]]` | 05 | `santo_tomás_de_aquino` |
| `[[anselmo_de_canterbury]]` | 05 | `san_anselmo` |
| `[[causa_no_competitiva]]` | 05 | `trascendencia_no_competitiva` |
| `[[2_samuel]]` | 06 | `segundo_libro_de_samuel_barron` |
| `[[joseph_ratzinger]]` | 11 | `benedicto_xvi` |
| `[[intrínsecamente_malo]]` | 08 | `intrinsece_malum` |

**Huérfanos reales sembrados** (material suficiente para artículo propio):

| Huérfano | Dónde aparece | Contenido disponible |
|---|---|---|
| `andrew_greeley` | resumen 04 (cap. 1), `índice.md` L3-121 | Interlocutor central de «Evangelización»: los veranos en su casa desde 1988; *The Great Mysteries*, *The Catholic Imagination*, *God in Popular Culture*, *The Catholic Revolution*; «religion is grounded in human experience» frente a la irrupción divina; el «Dios loco» y Zaqueo; la crítica a los obispos por *The Thorn Birds*; balance de lo recibido (narración, cultura popular, centralidad de la cruz) y lo no seguido (fundamentar en la experiencia, hostilidad al magisterio) (cap. 1) |
| `luke_timothy_johnson` | resumen 11 (bibliografía), `índice.md` L133-139 | Exégeta de la «exégesis alternativa»: «return from the academic captivity of the church», citado por Barron en el cambio de paradigma junto a N. T. Wright (cap. 2) |
| `jesús_histórico` | resumen 06 (cap. 3), `índice.md` L1-5, L53-55, L103-125, L243-251, L281-287 | El «historical Jesus» como construcción académica frente a los Evangelios como proclamación; los cinco criterios de historicidad; el «Jesús marginal»; «eludes all our neat theological programs»; la crítica de Küng y de Meier (cap. 3) |

`[[shekinah]]` ya estaba registrado de un lote anterior y solo suma una referencia desde el resumen 06.

**Medición tras el lote: 3.810 huérfanos únicos** (3.816 antes de esta revisión; bajan porque los siete retargets eliminaron variantes y solo se añadieron los tres sembrados y contadas referencias nuevas).

### Fase de artículos de VNC (3-dic) — sin huérfanos nuevos

Los ocho conceptos nuevos de la fase de artículos de *Vivendo nella carne* —`centuplo`, `singularidad`, `intensidad`, `humanidad`, `proyecto`, `búsqueda`, `disponibilidad`, `consistencia`— enlazan sólo a páginas existentes (`esperanza`, `sacrificio`, `carne`, `vida_eterna`, `experiencia`, `gloria_de_cristo`, `totalidad`, `libertad`, `idolatría`, `amor`, `deseo`, `alegría`, `encarnación`, `compromiso`, `compañía`, `unidad`, `trabajo`, `ofrenda`, `gracia`, `templo`, `razón`, `caridad`, `obediencia`, `trascendencia`, `historicidad`). El único enlace sin artículo era `[[historia]]` en `proyecto`, retargeteado a `[[historicidad]]` (concepto canónico de HEE) antes del commit. Las 23 secciones `### Según *Vivendo nella carne* (VNC)` no introducen wikilinks. **Sin huérfanos sembrados por esta fase.**

### Análisis cultural de *Pensando en sistemas* (4-dic) — tres huérfanos sembrados

Procesada la obra secular de Donella H. Meadows (11 archivos, 11 resúmenes, índice `archivo → temas` 11/11, análisis en `wiki/analisis_cultural/pensando_en_sistemas.md`). Se siembran **tres forward references** intencionales, todas ellas conceptos centrales de la fuente sin artículo propio:

- `[[paradigma]]` — el punto de influencia superior del cap. 6 y el «trascender los paradigmas»; no debe confundirse con [[paradigma_tecnocrático]], que existe y trata de otro concepto.
- `[[complejidad]]` — la propiedad del mundo no lineal y autoorganizado (introducción, cap. 4 y cap. 7); hoy se cubre en parte con [[ecología]] y [[resiliencia]], pero no hay artículo propio.
- `[[límites_del_crecimiento]]` — el arquetipo del cap. 2 y el contexto biográfico de la autora.

Los demás wikilinks del análisis y de los 11 resúmenes resuelven a artículos existentes. **Medición tras el análisis: 3.876 huérfanos únicos** (cifra del detector, `python3 scripts/detectar_huerfanos.py --md`).

### Cierre de los tres huérfanos de *Pensando en sistemas* (4-dic)

Los tres que sembró el análisis cultural quedan **cerrados con artículo propio**:

- [[paradigma]] (`wiki/conceptos/paradigma.md`) — aviso de método, tres niveles (descriptivo, interpretativo y normativo: la tesis de que «ningún paradigma es verdadero») y `## Juicio antropológico y moral` con CEC 2465-2467 y 1427-1428 verificados en el raw. Perspectivas: Meadows, cap. 6. Distingue expresamente paradigma de [[paradigma_tecnocrático]].
- [[complejidad]] (`wiki/conceptos/complejidad.md`) — aviso de método, tres niveles (incluida la «celebración» de la complejidad y la ética de la tierra de Leopold) y juicio con CEC 302, 303 y 306. Distingue complejidad de complicación, de [[ecología]] y de [[resiliencia]].
- [[límites_del_crecimiento]] (`wiki/conceptos/límites_del_crecimiento.md`) — aviso de método, tres niveles (arquetipo, diagnosis cultural y programas normativos, con la cautela sobre el control de la natalidad) y juicio con CEC 2415 y 2418, GS 69 y CompDS 482. Distingue el arquetipo del artículo doctrinal de [[ecología]].

**Comprobación previa de colisiones:** `paradigma_tecnocrático` trata de la ideología de la eficiencia y el control (MH, EAC-9) y no define el concepto epistemológico; `resiliencia` trata de la capacidad psicológica de rehacerse tras la adversidad; `ecología` es el artículo doctrinal sobre la creación y su cuidado. Ninguno de los tres existía ni se solapa en contenido, de modo que se crean sin duplicar ni reescribir artículos previos.

**Enlaces entrantes:** el análisis `[[pensando_en_sistemas]]` enlaza ya a los tres; además, `paradigma` recibe enlaces desde [[complejidad]] y [[límites_del_crecimiento]] desde su propio bloque de relaciones, y los tres aparecen en el «Ver también» de los artículos con que se relacionan, de modo que no quedan islas. Los tres llevan frontmatter válido, `description` entre comillas, `## Referencias` al final y ninguna cita sin verificar en el raw.

**Detector:** `python3 scripts/detectar_huerfanos.py --md` → **3.873 huérfanos únicos** (3.876 antes de este cierre); los tres dejan de aparecer en la lista.

### Fuente SUF — *Show Us the Father* (4-dic) — un huérfano sembrado

Procesada la fuente `raw/Para_analizar-raw/Show_Us_the_Father_capitulos/` (9 archivos, 1.765 líneas; 9/9 resúmenes validados). Se siembra **un** forward reference intencional:

- `[[varón]]` (2 referencias: resumen del secreto 2 y su ficha del índice) — la esencia masculina como iniciativa y donación de sí, eje del capítulo 2. No existe artículo con ese nombre y **no se retargetea a [[hombre]]**: el libro distingue expresamente varón y mujer, y el concepto genérico no cubre esa distinción.

`[[batalla_espiritual]]`, usado en la introducción, se retargeteó a [[combate_espiritual]] (canónico existente) antes del commit. Los enlaces del documento descriptivo a los resúmenes (`[[01_preliminares_portada]]` …) son la convención habitual de las fichas de fuente y el detector los cuenta como huérfanos, igual que en SCS y HEE.

**Detector:** `detectar_huerfanos.py --md` → **3.882 huérfanos únicos** (3.873 antes de la fuente; el aumento corresponde a `varón` y a los enlaces a resúmenes del documento).

## Lotes 12 y 13 del plan de los 100 huérfanos (2026-12-10)

- **Lote 12** (commit `b47b2a92`): `racismo`, `medicina`, `secreto_sacramental`, `poder_de_dios`, `música` — 5 artículos nuevos, citas verificadas (0 sin respaldo).
- **Lote 13** (commit `de9f09e1`): `hombre_de_deseo`, `memoria_historica`, `epistemologia` — 3 artículos; retargets `judas`→[[judas_iscariote]] y `don_total_de_sí`→[[don_de_sí|don total de sí]].
- Detector: 3.428 → 3.423 huérfanos (cerrados 212). `--nuevos`: 0. Contador del plan: 25/100.

## Fuente ELB — *Explícame la bioética* (2026-12-11)

Procesada la fuente `raw/Bases_doctrinales-raw/Explícame la bioética -- Ramón Lucas Lucas/` (21 archivos canónicos, 20/20 resúmenes). Los resúmenes enlazan **solo conceptos con artículo existente**; los términos técnicos y los conceptos de bioética que aún no tienen ficha se dejaron como texto plano para no sembrar huérfanos. Quedan **registrados aquí como candidatos** para la campaña de los 100 huérfanos, con la fuente donde está su material:

| Concepto pendiente | Dónde está el material |
|--------------------|------------------------|
| `cigoto` | ELB Parte 2, cap. 2, y Parte 4, cap. 1 (02, 05, 12) |
| `pre-embrión` | ELB Parte 4, cap. 1 (12) |
| `clonación_reproductiva` / `clonación_terapéutica` | ELB Parte 3, cap. 3 (11) |
| `inseminación_artificial` | ELB Parte 2, cap. 3 (06) |
| `madre_de_alquiler` | ELB Parte 2, cap. 3 (06) |
| `reducción_embrional` | ELB Parte 2, cap. 3 (06) |
| `embrión_híbrido` | ELB Parte 3, cap. 3 (11) |
| `célula_madre_embrionaria` / `célula_madre_adulta` | ELB Parte 3, cap. 3 (09, 11) |
| `totipotencia` / `pluripotencia` | ELB Parte 3, cap. 1 (09) |
| `proyecto_genoma_humano` | ELB Parte 3, cap. 1 (09) |
| `terapia_génica_germinal` / `terapia_génica_somática` | ELB Parte 3, cap. 2 (10) |
| `discriminación_genética` | ELB Parte 3, cap. 2 (10) |
| `indisponibilidad_de_la_persona` | ELB Parte 3, cap. 3 (11) |
| `aborto_espontáneo` / `aborto_eugenésico` / `aborto_indirecto` | ELB Parte 4, cap. 2, y cap. 3 (13, 14) |
| `experimentación_con_embriones` / `experimentación_pura` / `experimentación_terapéutica` | ELB Parte 4, cap. 4 (15) |
| `comercio_de_embriones` / `comercio_de_órganos` | ELB Parte 4, cap. 4, y Parte 5, cap. 4 (15, 19) |
| `suicidio_asistido` | ELB Parte 5, cap. 1 (16) |
| `estado_vegetativo` / `muerte_cortical` / `coma` | ELB Parte 5, cap. 4 (19) |
| `xenotrasplante` / `autotrasplante` | ELB Parte 5, cap. 4 (19) |
| `enfermo_terminal` | ELB Parte 5, cap. 2 (17, 18) |
| `cuidados_normales` / `analgésicos` | ELB Parte 5, cap. 3 (18) |
| `proporcionalidad_de_los_cuidados` | ELB Parte 5, cap. 2 (17) |

**Retargets hechos en esta pasada:** `[[efecto_doble]]` → [[doble_efecto]] (8 enlaces en los resúmenes) y `[[unión_alma-cuerpo]]` → [[unidad_alma_cuerpo]] (2). `verificar-enlaces.py --nuevos`: **nuevos 0, cerrados 214**; total 3.421.


## Lote 14 del plan de los 100 huérfanos (2026-12-18)

- **Commit `36687505`**: artículos nuevos [[capax_dei]] y [[castillo_interior]] (18 citas cada uno, 0 sin respaldo) y tres retargets con alias: `maledicencia`→[[detracción]], `herejía_origenista`→[[origenismo]] y `ley_del_amor`→[[ley_nueva]].
- Detector: 3.422 → 3.417 huérfanos. `verificar-enlaces.py --nuevos`: 0. Contador: 30/100.

## Lote 15 del plan de los 100 huérfanos (2026-12-18)

- Artículos nuevos: [[semilla]] (15 citas, 0 sin respaldo) y [[rebelión]] (21 citas únicas, 20 literales y 1 referencia aceptada, 0 sin respaldo).
- Retargets con alias en el canónico: `justificación_por_la_fe`→[[justificación|justificación por la fe]] (3 enlaces), `samaritana`→[[mujer_samaritana|samaritana]] (3 enlaces) y `judas`→[[judas_iscariote|judas]] (3 enlaces; los resúmenes de YLIWL habían reintroducido el enlace sin pipe después del lote 13).
- Detector: **3412 huérfanos** (base 3635; cerrados 223; nuevos 0). `verificar-enlaces.py --nuevos`: **nuevos 0**. Índice regenerado, snapshot refrescado (7.241 líneas) y commit local. Sin despliegue.


## Lote 16 del plan de los 100 huérfanos (2026-12-18)

- Artículos nuevos: [[intimidad]] (7 citas, 0 sin respaldo), [[individualismo]] (13 citas, 0 sin respaldo), [[ortodoxia]] (6 citas, 0 sin respaldo) y [[perfeccionismo]] (10 citas, 0 sin respaldo). Los dos conceptos culturales llevan aviso de método y juicio doctrinal.
- Retarget con alias en el canónico: `llamada`→[[vocación|llamada]] (3 enlaces en los resúmenes de Teología del Cuerpo).
- Detector: **3408 huérfanos** (base 3635; cerrados 227; nuevos 0). `verificar-enlaces.py --nuevos`: **nuevos 0**. Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 17 del plan de huérfanos (2026-12-19, a petición del usuario: 30 artículos en seis sub-lotes de 5, con commit por sub-lote y despliegue al final)

- **Personas:** [[dostoievski]], [[emmanuel_levinas]], [[antonio_orbe]], [[voltaire]], [[blanca_de_castilla]], [[baruc]].
- **Conceptos morales:** [[ciencia_moral]], [[moral_fundamental]], [[responsabilidad_moral]], [[norma_personalista]], [[agradar_a_dios]].
- **Conceptos teológicos:** [[temor_de_cristo]], [[dios_personal]], [[sentido_de_la_eternidad]], [[ideal_cristiano]], [[fe_y_moral]].
- **Bíblicos y sacramentales:** [[falsos_profetas]], [[apocalipsis_12]], [[eficacia_de_los_sacramentos]], [[impedimentos_matrimoniales]], [[votos_perpetuos]], [[concupiscencia_de_los_ojos]], [[donacion]], [[humildad_intelectual]], [[crecimiento_espiritual]], [[revolucion_industrial]].
- **Documentos:** [[ecclesiam_suam]], [[ex_corde_ecclesiae]] (en `wiki/documentos/`).
- **Espiritualidad LC:** [[carisma_del_regnum_christi]], [[director_territorial]] (en `wiki/Espiritualidad_LC-wiki/`).
- Verificado con `verificar-citas.py`: 0 «sin respaldo» en los 30. `verificar-enlaces.py --nuevos`: **nuevos 0**. Detector: **3376 huérfanos** (base 3635; cerrados 259; nuevos 0).
- Commits: `8d382830`, `07489330`, `b48fb778`, `f1e36c84`, `8482ace3` y `a504c08e`. Despliegue autorizado por el usuario tras alcanzar los 30 artículos.

## Lote 18 de huérfanos maduros (2026-12-19, dos sub-lotes de 5)

- **Sub-lote 1 (commit `1e61c55e`):** [[inquietud]], [[transformacion]], [[narrativa]], [[shekina]], [[amor_paterno]].
- **Sub-lote 2:** [[integridad_moral]], [[contagio_moral]], [[generosidad]], [[formacion_religiosa]], [[mala_compania]].
- Citas: 0 «sin respaldo»; `verificar-enlaces.py --nuevos`: nuevos 0. Detector: **3368 huérfanos** (base 3635; cerrados 269).

## Lote 19 de huérfanos maduros (2026-12-20, a petición del usuario: lotes de 5 con commit por lote)

- **Artículos nuevos (4):** [[j_budziszewski]] (persona; LTL 08/23 y EAC-20; 13 citas, 0 sin respaldo), [[san_raimundo_de_peñafort]] (persona; TPCr nn. 853 y 859, HI cap. 26, PS; 5 citas, 0 sin respaldo), [[san_luis_de_francia]] (persona; HI cap. 26, TPCr, STLT, Tóth; 12 citas, 0 sin respaldo) y [[ecclesia_de_eucharistia]] (documento; TOTH, EAC-11, TWL; 13 citas, 0 sin respaldo).
- **Retargets (2 destinos):** `escritura_sagrada` → [[sagrada_escritura|escritura sagrada]] en `baruc.md` y `narrativa.md` (3 enlaces); `san_luis` → [[san_luis_de_francia|San Luis]] en `blanca_de_castilla.md` (2) y en los tres resúmenes de *Pureza y hermosura* de Tóth.
- Verificado con `verificar-citas.py`: **0 «sin respaldo»** en los 4 artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3361 huérfanos** (base 3635; cerrados 274; 5 menos que los 3366 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 20 de huérfanos maduros (2026-12-20, segundo lote de 5)

- **Artículos nuevos (5):** [[gerardo_groote]] (persona; introducción a *La imitación de Cristo*; 12 citas, 0 sin respaldo), [[jaime_i_de_aragón]] (persona; HI cap. 26; 5 citas, 0 sin respaldo), [[rené_girard]] (persona; TPC, ANS, SW, LFL, LGR24, TBRB; 14 citas, 0 sin respaldo), [[confesiones_de_san_agustín]] (documento; EAC-18, EAC-23 y Formación religiosa de Tóth; 12 citas, 0 sin respaldo) y [[asentimiento_definitivo]] (concepto; Respuesta del 28-10-1995 y comentario a *Ordinatio sacerdotalis*; 9 citas, 0 sin respaldo).
- Nota de grafía: los enlaces usaban las formas con tilde (`jaime_i_de_aragón`, `rené_girard`, `confesiones_de_san_agustín`), por eso los archivos se crean con tilde; el detector las muestra normalizadas sin tilde.
- Verificado con `verificar-citas.py`: **0 «sin respaldo»**. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3356 huérfanos** (base 3635; cerrados 279). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 21 de huérfanos maduros (2026-12-20, tercer lote de 5)

- **Artículos nuevos (3):** [[joseph_prever]] (persona; LTL 10 y 23; 10 citas, 0 sin respaldo), [[jonatán]] (persona; 2Sb caps. 1 y 9; 8 citas, 0 sin respaldo) y [[mujer_educadora_de_paz]] (concepto; JPII-M archivos 03, 04, 05 y 06; 11 citas, 0 sin respaldo).
- **Retargets (2 destinos):** `sentido_de_eternidad` → [[sentido_de_la_eternidad|sentido de eternidad]] (3 enlaces en los resúmenes de *El amor es más fuerte* de Álvaro Corcuera) y `herejía_eutiquiana` → [[monofisismo|herejía eutiquiana]] (3 enlaces en el resumen de Denzinger 39: uno simple y dos con pipe «Eutiques»).
- Verificado con `verificar-citas.py`: **0 «sin respaldo»**. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3351 huérfanos** (base 3635; cerrados 284; 5 menos que los 3356 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 22 de huérfanos maduros (2026-12-20, cuarto lote de 5)

- **Artículos nuevos (4):** [[doctrina_sagrada]] (concepto; Summa Theologiae I, q. 1; 8 citas, 0 sin respaldo), [[creador]] (concepto; Summa I, q. 46; Compendio DSI; Catequesis sobre el matrimonio; Teología del Cuerpo; Vocabulario bíblico; 0 sin respaldo), [[don_sincero_de_sí]] (concepto; Compendio DSI 218; Teología del Cuerpo 15 y 17; Tihamer Tóth 22 y 27; 0 sin respaldo) y [[hombre_histórico]] (concepto; Catequesis sobre el matrimonio 3; Teología del Cuerpo 25 y 49; 0 sin respaldo).
- **Retarget (1 destino):** `iglesia_en_estado_de_misión` → [[iglesia_misionera|en estado de misión]] (3 enlaces en `evangelii_nuntiandi.md`: uno con pipe y dos simples).
- `verificar-citas.py`: **0 «sin respaldo»**. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3346 huérfanos** (base 3635; cerrados 289; 5 menos que los 3351 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 23 de huérfanos maduros (partes 1-5, 2026-12-21; quinta parte incompleta hasta hoy)

- **Partes 1-4 (commits `227a271a`, `bf069dfe`, `26353c86`, `be1c3211`):** asesinato, amor a sí mismo, Dios de vivos, Evangelio de Marcos, tentaciones de Jesús; María Auxiliadora, realeza de María, Salve Regina, Ángelus, Shemá; consuelo, desasimiento, oración afectiva, aridez espiritual, muerte mística; preparación a la Comunión, santidad de María, Reina de la paz, María en el Calvario, familia de Dios.
- **Parte 5 (commit de cierre):** artículos nuevos [[autoridad_del_magisterio]] (CEC §88-90, §95, §100; 3 citas, 0 sin respaldo), [[casa_de_dios]] (CEC §553, §756, §1181, §1186, §2691; 4 citas, 0 sin respaldo), [[iglesia_triunfante]] (CEC §954-959; 3 citas, 0 sin respaldo), [[postrimerias]] (CEC y Tihamer Tóth cap. VI; 5 citas, 0 sin respaldo) y [[subsistencia_del_alma]] (CEC §1116; 4 citas, 0 sin respaldo).
- `verificar-citas.py`: **0 «sin respaldo»** en los cinco. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3321 huérfanos** (base 3635; cerrados 314). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 23 de huérfanos maduros — parte 6 (2026-12-22)

- **Artículos nuevos (3):** [[vía_mística]] (CEC §2712-2719, TPCr Tercera Parte Libro II cap. III nn. 492-514, MI cap. 6; 10 citas, 0 sin respaldo), [[hábito_religioso]] (CIC c. 669, PC 17, SmTh II-II q.185 a.8, Constituciones LC 2020 n. 44, Tóth *Eucaristía* cap. 15; 8 citas, 0 sin respaldo) y [[revelación_del_cuerpo]] (TdC 68 y 69; 11 citas, 0 sin respaldo).
- **Retargets con alias en el canónico (2 destinos):** `pobreza_voluntaria` → [[pobreza_evangélica|pobreza voluntaria]] (4 enlaces: dorothy_day, desasimiento ×2 y resumen de EAC-2; alias añadido a [[pobreza_evangélica]]) y `ayuno_cuaresmal` → [[ayuno|ayuno cuaresmal]] (2 enlaces en medida_de_comida y medida_de_bebida; alias añadido a [[ayuno]]).
- `verificar-citas.py`: **0 «sin respaldo»** en los tres artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3316 huérfanos** (base 3635; cerrados 319; 5 menos que los 3321 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 23 de huérfanos maduros — parte 7 (2026-12-22)

- **Artículos nuevos (3):** [[federico_ii]] (persona; HI cap. 26: sexta cruzada, constitución de 1220, Concilio de Lyon de 1245, enfrentamiento pontificado-imperio; 8 citas, 0 sin respaldo), [[evangelios_sinópticos]] (concepto; CEC §1338 y §2053, VocTeoBib y CrSJP; 10 citas, 0 sin respaldo) y [[conocimiento_bíblico]] (concepto; VocTeoBib «Conocer» y TdC 20-21; 16 citas, 0 sin respaldo).
- **Retargets con alias en el canónico (2 destinos):** `santa_teresa_de_ávila` → [[santa_teresa_de_jesús|Santa Teresa de Ávila]] (2 enlaces en resúmenes de TPC; alias añadidos a la ficha existente) y `san_josé_cottolengo` → [[san_giuseppe_benedetto_cottolengo|San José Cottolengo]] (2 enlaces en san_luis_orione; alias añadidos a la ficha existente).
- `verificar-citas.py`: **0 «sin respaldo»** en los tres artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3311 huérfanos** (base 3635; cerrados 324; 5 menos que los 3316 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 23 de huérfanos maduros — parte 8 (2026-12-22)

- **Artículos nuevos (5):** [[sentido_ilativo]] (concepto; TPC cap. 1 y cap. 10: Newman, inferencia informal, asentimiento y crítica a Locke; 8 citas, 0 sin respaldo), [[experiencialismo_expresivo]] (concepto; TPC Introducción y cap. 1: Schleiermacher, Tillich y Rahner frente a la prioridad de Cristo; 11 citas, 0 sin respaldo), [[concordato_de_1801]] (concepto; HI cap. 37 y cap. 39: cláusulas, Artículos Orgánicos, Pío VII y Napoleón; 11 citas, 0 sin respaldo), [[huida_a_egipto]] (concepto; TIHL cap. II: Mateo, apócrifos, Heliópolis, Matariya y Abu Sarga; 6 citas, 0 sin respaldo) y [[nuevos_movimientos_eclesiales]] (concepto; DA 6.4.4: don del Espíritu, dimensión carismática e integración diocesana; 8 citas, 0 sin respaldo).
- `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3305 huérfanos** (base 3635; cerrados 330; 5 menos que los 3310 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 24 de huérfanos maduros (partes 1-3, 2026-12-22)

- **Parte 1 (`4f5887f5`):** [[frutos_de_la_misa]], [[inteligencia_ventosa]], [[luis_de_molina]] (persona), [[serpiente]] y [[jerico]] (archivo sin tilde; `title: "Jericó"`).
- **Parte 2 (`72a1ff48`):** [[zarza_ardiente]], [[monoteismo]], [[fideismo]], [[aburrimiento]] y [[oveja_perdida]].
- **Parte 3 (`f9468785`):** [[grano_de_trigo]], [[fatalismo]], [[orden_social]], [[conformismo]] y [[barrabas]] (persona).
- `verificar-citas.py` sobre los 15 artículos: **236 citas, 0 «sin respaldo»**. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3290 huérfanos** (base 3635; cerrados 345; 15 menos que los 3305 previos). Tracking de prompts completado en la revisión de calidad del 22-dic; índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 25 de huérfanos maduros — parte 1 (2026-12-23)

- **Artículos nuevos (4):** [[parabolas_de_la_misericordia]] (CEC §605, §1439 y §1465, DM 4 y 6, VocTeoBib, TPCr; 22 citas, 0 sin respaldo), [[fatiga]] (CEC §1044 y §2184-2185, LIWL cap. 23; 19 citas, 0 sin respaldo), [[vacio_existencial]] (con aviso de método y `## Juicio antropológico y moral`: CEC §27-30, EG 1, CJeS 22, Rivero cap. 40; 13 citas, 0 sin respaldo) y [[fenomenologia]] (MI cap. 2, ISR cap. 11, *Ritratti di santi* 5, EAC-3/7/10, TBRR, Catholicism, Elegidos en Cristo; 16 citas, 0 sin respaldo).
- **Retarget con alias:** `maternidad_de_maría` → [[maternidad_divina|maternidad de María]] (11 enlaces en 6 artículos; alias añadido a la ficha).
- `verificar-enlaces.py --nuevos`: **nuevos 0**; índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 25 de huérfanos maduros — parte 2 (2026-12-23)

- **Artículos nuevos (5):** [[anatemas_eclesiasticos]] (CEC §1463, CIC c. 1364, Denzinger D-326/D-883/D-1473, VocTeoBib; 10 citas, 0 sin respaldo), [[no_tengais_miedo]] (VocTeoBib «temor», JPII LPVC y *La vocación explicada*, León XIV Viaje España 04 y 06; 16 citas, 0 sin respaldo), [[apostolado_juvenil]] (EG 105-106, JPII *Cruzando el umbral* XIX, CapGral 2026 nn. 100-102, Estatutos ECYD; 14 citas, 0 sin respaldo), [[cesar_fernandez]] (persona; Corcuera *El amor es más fuerte* cap. 13; 9 citas, 0 sin respaldo) y [[nobleza_de_alma]] (TPCr n. 435, Tóth *El joven de carácter* cap. I, *Formación religiosa de jóvenes* cap. 19, *La joven de carácter* cap. I; 9 citas, 0 sin respaldo).
- Fix menor del lote anterior: `[[razón_y_fe]]` → `[[fe_y_razón]]` en `fenomenologia.md`.
- `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3276 huérfanos** (base 3635; cerrados 359; 5 menos que los 3281 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 25 de huérfanos maduros — parte 3 (2026-12-23)

- **Artículos nuevos (5):** [[kierkegaard]] (persona; Catholicism 04, And Now I See cap. 11, Advent 29.XI, El hombre espíritu encarnado cap. XII, Vivendo nella carne cap. 16, The Priority of Christ, Cristo y los Fariseos cap. IV; 14 citas, 0 sin respaldo), [[marie_joseph_lagrange]] (persona; Newman on Doctrinal Corruption cap. 5 y bibliografía, Raymond Brown 03; 5 citas, 0 sin respaldo), [[coronacion_de_maria]] (CEC §966, María en la Biblia 10 Asunción, VocTeoBib «mujer», Fulton Sheen índice; 8 citas, 0 sin respaldo), [[estipendio_de_misa]] (CIC cc. 945-953, Comentarios Eunsa; 15 citas, 0 sin respaldo) y [[separacion_conyugal]] (CEC §§1649, 2383, 2385, CIC cc. 1151-1155, Comentarios Eunsa; 16 citas, 0 sin respaldo).
- `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3271 huérfanos** (base 3635; cerrados 364; 5 menos que los 3276 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 25 de huérfanos maduros — parte 4 (2026-12-23)

- **Artículos nuevos (5):** [[redemptoris_missio]] (documento; CompDS 50, 415, 523, 538 y The Way of Love 25; 7 citas, 0 sin respaldo), [[religion_y_politica]] (CEC §§2244-2246, CompDS 50, *Paradoxes of Faith* cap. 11, *Seeds of the Word* cap. 6, *La Biblia del ateo* cap. V con aviso de método; 11 citas, 0 sin respaldo), [[abominacion_de_la_desolacion]] (VocTeoBib «anticristo», *Cristo y los Fariseos* cap. 16; 19 citas, 0 sin respaldo), [[desconfianza]] (CEC §2317, DM III, TPCr 06 y 08, *El hombre, espíritu encarnado* cap. IV, *El diario personal del papa Francisco* caps. 2 y 4, Tóth cap. 7, *Conversaciones cruciales* cap. 14; 14 citas, 0 sin respaldo) y [[ora_et_labora]] (CEC §2834, CompDS 266, *Así mueren los santos* VII, *How Saints Die* VI, *The Pivotal Players* 2, Rivero 12; 16 citas, 0 sin respaldo).
- `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3266 huérfanos** (base 3635; cerrados 369; 5 menos que los 3271 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 25 de huérfanos maduros — parte 5 (2026-12-23)

- **Artículo nuevo (1):** [[escucha_de_la_palabra]] (CEC §§1167, 2584, 2716 y 2724, VocTeoBib «fe», EG 174, León XIV Viaje España 04, *The Mass* 1958 caps. VII y IX, *Jesús de Nazaret* prólogo, *Aparecida* cap. 6; 17 citas, 0 sin respaldo).
- **Retargets con alias en el canónico (4 destinos):** `agradecimiento` → [[acción_de_gracias|agradecimiento/gratitud]] (2 enlaces: gratuidad y resumen de Pinocchio), `escuela_antioquena` → [[escuela_exegética_de_antioquía|escuela antioquena]] (2 enlaces en escuela_alejandrina), `jose_maria_escriva` → [[san_josemaría_escrivá|San Josemaría Escrivá]] (2 enlaces en minuto_heroico) y `autonomia_de_las_realidades_temporales` → [[autonomía_de_las_realidades_terrenas|autonomía de las realidades temporales]] (1 enlace en separación_iglesia_estado).
- `verificar-citas.py`: **0 «sin respaldo»** en el artículo nuevo. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3261 huérfanos** (base 3635; cerrados 374; 5 menos que los 3266 previos). Índice regenerado, snapshot refrescado y commit local. **Se alcanzan 70 conceptos gestionados y se procede al despliegue autorizado.**

## Lote 26 de huérfanos maduros (2026-12-24)

- **Artículos nuevos (5):** [[cultura_del_cuidado_y_protección_del_menor]] (CEC §§2284-2285 y 2353, *Informe 1941-2019* cap. III y Anexo I, CRPS, León XIV Viaje España 08; 21 citas, 0 sin respaldo), [[pornografía_infantil]] (CEC §§2353-2354, SST-2010 art. 6, VELM art. 1 §§1-2, Vademécum nn. 2, 4, 6 y 7, Ley vaticana CCXCVII; 24 citas, 0 sin respaldo), [[refectorio]] (Regla de San Benito caps. 38, 41, 43 y 56, Casiano *Instituciones* cap. XVII, TPCr, Tóth cap. IV; 12 citas, 0 sin respaldo), [[trivium]] (EAC-17, Youngblood, 20_spotlight_youngblood.md; 12 citas, 0 sin respaldo), [[consolamentum]] (Denzinger D-401, HI caps. 24 y 26; 11 citas, 0 sin respaldo).
- `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3256 huérfanos** (base 3635; cerrados 379; 5 menos que los 3261 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 27 de huérfanos maduros (2026-12-31)

- **Artículos nuevos (5):** [[rapiña]] (concepto; CEC §2534 y SmTh II-II q.66 a.4, a.7, a.8 y a.9: definición, distinción del hurto, autoridad pública, necesidad extrema y gravedad; 12 citas, 0 sin respaldo), [[pornovisión]] (concepto; Juan Pablo II, Teología del Cuerpo caps. 61-63: término, límite de la vergüenza, verdad sobre el hombre, artista y espectador; 18 citas, 0 sin respaldo), [[varón]] (concepto; CEC §383 y §2333-2334, VocTeoBib «Mujer», TOB cap. 97 y SUF secreto 2: igual dignidad, diferencia, masculinidad como iniciativa y donación; 14 citas, 0 sin respaldo), [[causalidad]] (concepto; CEC §300-311, SmTh I q.115 a.1 y TMO Lessons Two y Four: causa primera y causas segundas, contingencia, mal moral; 12 citas, 0 sin respaldo) y [[llamada_de_los_apóstoles]] (concepto; CEC §551-553, VocTeoBib «Apóstoles» y «Discípulo», CrSJP 36 y catequesis 16: elección de los Doce, envío, nuevo Israel; 21 citas, 0 sin respaldo).
- `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3251 huérfanos** (base 3635; cerrados 384; 5 menos que los 3256 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 28 de huérfanos maduros (2026-12-31)

- **Artículos nuevos (4):** [[analogía_personal]] (concepto; TOB cap. 33 y catequesis 04: pertenencia recíproca, semejanza y desemejanza, concupiscencia; 14 citas, 0 sin respaldo), [[materia]] (concepto; CEC §362, §364 y §365, SmTh I q.66 a.1 y q.115 a.1 ad 4, QT4 cap. 6: creación, materia y espíritu, potencia pasiva; 10 citas, 0 sin respaldo), [[macario_de_escete]] (persona; Casiano *Colaciones* I, V y VII y II, XV, y JvC cap. III: ayuno sin testigos, milagro ante el eunomiano, caridad del racimo; 15 citas, 0 sin respaldo) y [[sublimación]] (concepto; TOB cap. 63 y CyF carta III: sublimación artística y de los afectos; 7 citas, 0 sin respaldo).
- **Retarget con alias en el canónico (1 destino):** `principio_de_doble_efecto` → [[doble_efecto|principio de doble efecto]] (2 enlaces: elizabeth_anscombe y acto_moral; alias añadidos a [[doble_efecto]]). También se retargeteó `juan_casiano` → [[casiano|Juan Casiano]] en [[macario_de_escete]] (alias añadido a [[casiano]]).
- `verificar-citas.py`: **0 «sin respaldo»** en los cuatro artículos nuevos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3246 huérfanos** (base 3635; cerrados 389; 5 menos que los 3251 previos). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 29 de huérfanos maduros (2026-12-31)

- **Artículos nuevos (3):** [[infancia_de_jesús]] (concepto; CEC §525-534, *Jesús de Nazaret III* cap. II y LCh cap. 2: misterios de la infancia, interpretación de los relatos, humildad de la Nueva Alianza; 19 citas, 0 sin respaldo), [[conversión_de_san_pedro]] (concepto; LCh caps. 44 y 46 y EAC-22, introducción: negación, mirada de Cristo, arrepentimiento y llanto, confianza de Cristo en el pecador; 14 citas, 0 sin respaldo) y [[padres]] (concepto; CEC §2197, §2199, §2201, §2221-2223, §2225 y §2228: cuarto mandamiento, educación, evangelización de los hijos; 12 citas, 0 sin respaldo).
- **Retargets con alias en el canónico (2 destinos):** `templo_del_espíritu` → [[templo_del_espíritu_santo|templo del Espíritu]] (2 enlaces: resumen YLIWL 32 e inhabitación del Espíritu Santo; alias añadidos a [[templo_del_espíritu_santo]]) y `contracepción` → [[anticoncepción|contracepción]] (2 enlaces en regulación natural de la natalidad; alias ya existente).
- `verificar-citas.py`: **0 «sin respaldo»** en los tres artículos nuevos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3242 huérfanos** (base 3635; cerrados 393). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 30 de huérfanos maduros (2026-12-31)

- **Artículos nuevos (5):** [[conversión_eclesial]] (concepto; EG §§25-30 y 33: reforma permanente, fidelidad a la vocación, misión frente a autopreservación; 7 citas, 0 sin respaldo), [[espiritualidad_misionera]] (concepto; EG §§78-81: vida espiritual ordenada a la misión, individualismo, relativismo práctico, acedia egoísta; 9 citas, 0 sin respaldo), [[autoeducación]] (concepto; Toth *El joven de carácter* caps. I-II y TOB cap. 48: combate, voluntad de Dios, dominio de sí; 14 citas, 0 sin respaldo), [[belleza_espiritual]] (concepto; TOB cap. 48: belleza del signo del cuerpo, dominio de sí, ethos y eros, espontaneidad madura; 7 citas, 0 sin respaldo) y [[desasosiego]] (concepto; CompDS §114, León XIV *Viaje apostólico a España* 08-vescovi y Toth *Pureza y hermosura* cap. 6: corazón inquieto hasta descansar en Dios, ausencia de Dios, turbación del pecado; 5 citas, 0 sin respaldo).
- `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3237 huérfanos** (base 3635; cerrados 398). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## Lote 31 de huérfanos maduros (2026-12-31)

- **Artículos nuevos (4):** [[saladino]] (persona; HI cap. 24 y *Sulle tracce di Cristo* cap. 08: sultán rival de los cruzados, conquista de Jerusalén en 1187, acuerdo con Ricardo; 4 citas, 0 sin respaldo), [[literatura_rusa]] (concepto; EAC-15 17_feature_morson y EAC-21 17_feature_morson: sufrimiento como tema central, mal y bien en el corazón humano, respuesta al sufrimiento; 15 citas, 0 sin respaldo), [[máscara_y_mentira]] (concepto; VocTeoBib «fariseos» y CyF prólogo: el fariseo como máscara, mentira de sí mismo, vicio espiritual; 14 citas, 0 sin respaldo en texto) y [[veneración]] (concepto; CEC §2131-2132 y §2138, CAM cap. 4: veneración frente a adoración, imágenes, intercesión; 10 citas, 0 sin respaldo).
- **Retarget:** `caída` → [[pecado|caída]] (2 enlaces en resúmenes de *Pureza y hermosura*) y [[caída_original|caída]] (1 enlace en resumen YLIWL 29); alias «Caída» añadido a [[caída_original]].
- `verificar-citas.py`: **0 «sin respaldo»** en los cuatro artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3232 huérfanos** (base 3635; cerrados 403). **100 de 100** conceptos gestionados. Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## 2026-12-31 — Nuevo plan de 100 conceptos huérfanos (plan)

- **Alcance:** 100 conceptos huérfanos en lotes de 5 (artículos nuevos o retargets con alias cuando exista ya el canónico). Cada lote: citas verificadas en el `raw/` (0 «sin respaldo»), índice regenerado, snapshot refrescado y commit local. Sin despliegue.
- **Lote 1 (Thomismo):** potencia_acto_y_habito, intelecto_agente_y_posible, quinque_viae, voluntarismo_teologico, voluntario_y_lo_involuntario.
- **Lote 2 (Biblia):** genesis, destierro_de_babilonia, arbol_de_la_ciencia_del_bien_y_del_mal, ultimo_adan, profecia_de_simeon.
- **Lote 3 (Cristo y Evangelios):** signo_de_contradiccion, simon_de_cirene, uncion_de_betania, traicion_de_judas, sacramento_de_unidad.
- **Lote 4 (Liturgia y sacramentos):** vestiduras_liturgicas, propio_de_la_misa, rubricas, sacerdocio_comun_y_ministerial, sacramento_de_unidad.
- **Lote 5 (Documentos e historia):** pacem_in_terris, aggiornamento, sacro_imperio, tres_capitulos, damaso_i, dollinger (se reparten en dos lotes de 5 con los pendientes de los lotes 1–4).
- **Candidatos restantes (75):** orden_de_san_agustin, dicasterio_de_las_causas_de_los_santos, capilla_sixtina, liturgia_de_san_juan_crisostomo, monte_carmelo (→ carmelo), causalidad_segunda (→ causas_segundas), inteligencia_de_la_fe, credenda, bautismo_en_el_espiritu, epektasis, cruciformidad, incendium_amoris, beatitud_beatifica, verdad_subjetiva, verdad_objetiva, vita_nova, estructura_de_la_iglesia, teologia_sistematica, gnosis, teologia_de_la_nacion, teologia_de_la_mujer, teologia_de_la_belleza, literatura_moderna, conflicto, compromiso_politico, poder_temporal, igualdad_humana, arquitectura_religiosa, ofrecimiento, amasa, isbaal, asahel, hebron, tamar, antonio_quarracino, carlos_biestro, reinhard_hutter, opus_dei, movimiento_obrero_catolico, wittgenstein, vida_eclesial, vita_consecrata, vision_integral_del_hombre, virgen_de_guadalupe, violencia_religiosa, vinculo_de_caridad, vida_eucaristica, vestimenta_religiosa, veritatem_facere_in_caritate, verdad_sobre_el_hombre, varon_de_dolores, trono_de_david, tres_trascendentales, trascendentales_del_ser, transparencia_institucional, testamento_de_san_francisco, supresion_de_la_compania_de_jesus, suplicio_mistico, status_naturae_redemptae, status_naturae_lapsae, statio, solidarnosc, solidaridad_de_dios, socialismo, sinodo_de_la_familia, sinergismo, silencio_de_dios, silencio_contemplativo, sentido_comun, sensibilidad_personal, sello_de_la_confesion, satanas_y_el_demonio, santidad_de_vida, salmo_22, shekinah (→ shekina), siete_palabras (→ siete_palabras_de_cristo), estipendio (→ estipendio_de_misa).

## 2026-12-31 — Lote 1 del nuevo plan (5 artículos nuevos)

- **Artículos nuevos (5):** [[potencia_acto_y_habito]] (concepto; CEC §1804, STh I q.25 a.1, q.79 a.2, I-II q.49 pról. y a.1, TPCr nn. 99 y 102; 12 citas, 0 sin respaldo), [[intelecto_agente_y_posible]] (concepto; STh I q.79 a.2-4, TPCr n. 256; 11 citas, 0 sin respaldo), [[quinque_viae]] (concepto; CEC §31-34, STh I q.2 a.1 y a.3; 14 citas, 0 sin respaldo), [[voluntarismo_teologico]] (concepto; Pinckaers caps. XI, XIV y XV; 6 citas, 0 sin respaldo) y [[voluntario_y_lo_involuntario]] (concepto; CEC §1734, §1745 y §1860, STh I-II q.6 a.1, a.4, a.5 y a.8; 11 citas, 0 sin respaldo).
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3228 huérfanos** (base 3635; cerrados 408). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## 2026-12-31 — Lote 2 del nuevo plan (5 artículos nuevos)

- **Artículos nuevos (5):** [[genesis]] (concepto; CEC §289 y §388, IAT caps. 10 y 12; 9 citas, 0 sin respaldo), [[destierro_de_babilonia]] (concepto; IAT caps. 6 y 35, HI cap. 28; 8 citas, 0 sin respaldo), [[arbol_de_la_ciencia_del_bien_y_del_mal]] (concepto; CEC §396-401, VocTeoBib «confianza» y «fruto»; 12 citas, 0 sin respaldo), [[ultimo_adan]] (concepto; CEC §359 y §388, VocTeoBib «Adán» y «hombre»; 14 citas, 0 sin respaldo) y [[profecia_de_simeon]] (concepto; CEC §529, RM §16, VJ cap. 8; 13 citas, 0 sin respaldo).
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3222 huérfanos** (base 3635; cerrados 413). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## 2026-12-31 — Lote 3 del nuevo plan (5 artículos nuevos)

- **Artículos nuevos (5):** [[simon_de_cirene]] (concepto; *Una Visita de Dios* primera parte, *Jesús de Nazaret* II cap. 37; 9 citas, 0 sin respaldo), [[uncion_de_betania]] (concepto; *Eucaristía, misterio de amor* nn. 47-48, *Jesús de Nazaret* I cap. 4; 12 citas, 0 sin respaldo), [[traicion_de_judas]] (concepto; VocTeoBib «pecado», *Jesús de Nazaret* II cap. 20; 10 citas, 0 sin respaldo), [[sacramento_de_unidad]] (concepto; CEC §775, §1140 y §2305, LG §22; 8 citas, 0 sin respaldo) y [[sacerdocio_comun_y_ministerial]] (concepto; LG §10, CEC §1141, §1268 y §1535, CIC-Eunsa lib. II; 11 citas, 0 sin respaldo).
- **Nota de plan:** `signo_de_contradiccion` ya tiene canónico en [[señal_de_contradicción]] (se retargeteará con alias en un lote posterior); se avanza con los restantes.
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3217 huérfanos** (base 3635; cerrados 418). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## 2026-12-31 — Lote 4 del nuevo plan (5 artículos nuevos)

- **Artículos nuevos (5):** [[vestiduras_liturgicas]] (concepto; IGMR nn. 194, 335, 338, 339, 350 y 394; 6 citas, 0 sin respaldo), [[propio_de_la_misa]] (concepto; CIC-Eunsa lib. III c. 767, IGMR 394; 6 citas, 0 sin respaldo), [[rubricas]] (concepto; IGMR introducción y cap. V, CIC-Eunsa introducción general; 5 citas, 0 sin respaldo), [[pacem_in_terris]] (documento; HI cap. 40, *Memoria e identidad* cap. 10, CompDS 386-387; 12 citas, 0 sin respaldo) y [[aggiornamento]] (concepto; HI cap. 40, *The Epiphany of Love* preliminares, EAC-16 cap. 5; 10 citas, 0 sin respaldo).
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3212 huérfanos** (base 3635; cerrados 423). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## 2026-12-31 — Lote 5 del nuevo plan (5 artículos nuevos + 1 retarget)

- **Artículos nuevos (5):** [[sacro_imperio_romano_germánico]] (concepto; HI caps. 16 y 20; 13 citas, 0 sin respaldo), [[tres_capítulos]] (concepto; Denzinger D-212 a D-228; 6 citas, 0 sin respaldo), [[damaso_i]] (persona; Denzinger D-58, D-59, D-78, D-79, D-1976, TPCr Parte II; 8 citas, 0 sin respaldo), [[orden_de_san_agustin]] (concepto; HI caps. 24, 26, 30, 32 y 34, León XIV Viaje España 16; 8 citas, 0 sin respaldo) y [[bautismo_en_el_espíritu]] (concepto; VocTeoBib «bautismo», «espíritu de Dios» y «pentecostés»; 11 citas, 0 sin respaldo).
- **Retarget con alias:** `sacro_imperio` → [[sacro_imperio_romano_germánico|Sacro Imperio]] en [[león_iii]] (2 enlaces).
- **Nota de plan:** `dollinger` ya tenía artículo canónico ([[johann_joseph_ignaz_von_döllinger]]); no se duplica. Se sustituyó en el lote por `bautismo_en_el_espiritu`. `tres_capitulos` se crea como [[tres_capítulos]] para resolver los enlaces existentes en [[justiniano_i]] y en el resumen del Denzinger.
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3206 huérfanos** (base 3635; cerrados 429). Índice regenerado, snapshot refrescado y commit local. Sin despliegue.

## 2026-12-31 — Lote 6 del nuevo plan (5 artículos nuevos)

- **Artículos nuevos (5):** [[capilla_sixtina]] (HI caps. 30 y 32, MI cap. 9, Sicari; 5 citas, 0 sin respaldo), [[inteligencia_de_la_fe]] (FR §8 y cap. V; 3 citas, 0 sin respaldo), [[epektasis]] (*The Pivotal Players* cap. 6; 4 citas, 0 sin respaldo), [[silencio_de_dios]] (VocTeoBib «silencio», UDE cap. XXII, *Vida de Jesús*; 9 citas, 0 sin respaldo) y [[verdad_subjetiva]] (PS §08, EAC-12 06; 8 citas, 0 sin respaldo).
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3201 huérfanos** (base 3635; cerrados 434). Índice regenerado, snapshot refrescado y commit local.

## 2026-12-31 — Lote 7 del nuevo plan (5 artículos nuevos)

- **Artículos nuevos (5):** [[cruciformidad]] y [[incendium_amoris]] (SCV cap. 6; 4 y 6 citas, 0 sin respaldo), [[beatitud_beatifica]] (EPL caps. 2 y 8, Centered cap. 9; 4 citas, 0 sin respaldo), [[verdad_objetiva]] (PS §08, EAC-14 23, EAC-12 06; 7 citas, 0 sin respaldo) y [[gnosis]] (FR §37, VocTeoBib «conocer», «escuchar» y «mediador», Catequesis sobre el matrimonio; 11 citas, 0 sin respaldo).
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3196 huérfanos** (cerrados 439). Índice regenerado, snapshot refrescado y commit local.

## 2026-12-31 — Lote 8 del nuevo plan (5 artículos nuevos)

- **Artículos nuevos (5):** [[teologia_de_la_mujer]] (VocTeoBib «mujer», UDE cap. XXXIII; 5 citas, 0 sin respaldo), [[literatura_moderna]] (EAC-8 08_07, *Pureza y hermosura* cap. 6; 5 citas, 0 sin respaldo), [[conflicto]] (EAC-19 06; 4 citas, 0 sin respaldo), [[compromiso_politico]] (CompDS §§546, 565, 566; 4 citas, 0 sin respaldo) y [[poder_temporal]] (CompDS §379, D-1776a; 4 citas, 0 sin respaldo).
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3191 huérfanos** (cerrados 444). Índice regenerado, snapshot refrescado y commit local.

## 2026-12-31 — Lote 9 del nuevo plan (5 artículos nuevos)

- **Artículos nuevos (5):** [[igualdad_humana]] (EAC-21 15 y 09; 3 citas, 0 sin respaldo), [[arquitectura_religiosa]] (EAC-14 11; 2 citas, 0 sin respaldo), [[opus_dei]] (EAC-16 04, Comentarios al CIC-Eunsa c. 296; 3 citas, 0 sin respaldo), [[wittgenstein]] (SR cap. 9, EAC-14 06; 4 citas, 0 sin respaldo) y [[vida_eclesial]] (SC cap. I y nn. 10-11, Comentarios al CIC-Eunsa c. 617; 2 citas, 0 sin respaldo).
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3186 huérfanos** (cerrados 449). Índice regenerado, snapshot refrescado y commit local.

## 2026-12-31 — Lote 10 del nuevo plan (5 artículos nuevos)

- **Artículos nuevos (5):** [[estructura_de_la_iglesia]] (UR 3, Comentarios al CIC-Eunsa c. 617; 1 cita, 0 sin respaldo), [[sentido_comun]] (*Formación religiosa de jóvenes*, caps. «El autor» y «La dirección espiritual»; 4 citas, 0 sin respaldo), [[varon_de_dolores]] (Catequesis sobre Jesús 20, *Vida de Jesús*, RM 5; 6 citas, 0 sin respaldo), [[vida_eucaristica]] (*Formación religiosa de jóvenes*, caps. «La Eucaristía» y «La dirección espiritual de los pequeños»; 5 citas, 0 sin respaldo) y [[salmo_22]] (Catequesis sobre Jesús 13 y 18, *Eucaristía, misterio de amor* 15; 5 citas, 0 sin respaldo).
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los cinco artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3181 huérfanos** (base 3635; cerrados 454). Índice regenerado, snapshot refrescado y commit local. **Plan: 50/100 gestionados.**


## 2026-12-31 — Lotes 11–13 del nuevo plan (15 artículos nuevos)

- **Lote 11:** [[vida_consecrata]] (Comentarios al CIC-Eunsa cc. 573 y 598-602, *Vos estis lux mundi* §1; 3 citas, 0 sin respaldo), [[socialismo]] (CompDS n. 89, *Memoria e Identidad* cap. 3; 3 citas, 0 sin respaldo), [[satanas_y_el_demonio]] (VocTeoBib «Satán», CIC 550, 1237 y 2851; 5 citas, 0 sin respaldo), [[verdad_sobre_el_hombre]] (Catequesis sobre el matrimonio 03 y 04; 3 citas, 0 sin respaldo) y [[teologia_de_la_nacion]] (*Memoria e Identidad* cap. 13; 2 citas, 0 sin respaldo).
- **Lote 12:** [[sinergismo]] (*Cruzando el umbral de la esperanza* cap. 29; 3 citas, 0 sin respaldo), [[trono_de_david]] (VocTeoBib «David», *María en la Biblia* sesión 1; 3 citas, 0 sin respaldo), [[solidaridad_de_dios]] (*Cruzando el umbral de la esperanza* cap. 10; 3 citas, 0 sin respaldo), [[sello_de_la_confesion]] (Comentarios al CIC-Eunsa cc. 983 y 1388; 3 citas, 0 sin respaldo) y [[testamento_de_san_francisco]] (*Writings of Saint Francis of Assisi*, «Testament»; 4 citas, 0 sin respaldo).
- **Lote 13:** [[virgen_de_guadalupe]] (*María en la Biblia*, informe sesión 2; 4 citas, 0 sin respaldo), [[veritatem_facere_in_caritate]] (*Cruzando el umbral de la esperanza* cap. 23; 3 citas, 0 sin respaldo), [[trascendentales_del_ser]] (*Catholicism* Lección 10, *Evangelization and Culture* 17; 3 citas, 0 sin respaldo), [[movimiento_obrero_catolico]] (*Retratos de santos* cap. 15, *Evangelization and Culture* 2; 2 citas, 0 sin respaldo) y [[supresion_de_la_compania_de_jesus]] (*Historia de la Iglesia* cap. 37; 4 citas, 0 sin respaldo).
- **Verificación:** `verificar-citas.py`: **0 «sin respaldo»** en los quince artículos. `verificar-enlaces.py --nuevos`: **nuevos 0**; detector: **3167 huérfanos** (base 3635; cerrados 468). Índice regenerado, snapshot refrescado y commit local. **Plan: 65/100 gestionados.**
