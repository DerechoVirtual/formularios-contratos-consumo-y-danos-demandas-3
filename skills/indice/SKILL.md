---
name: indice
description: "Índice de los 17 formularios de Contratos civiles y consumo — Demandas y solicitudes III. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos civiles y consumo — Demandas y solicitudes III: índice de formularios

> Plugin `formularios-contratos-consumo-y-danos-demandas-3` · 17 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los contratos entre particulares y con consumidores: compraventa, préstamo, permuta, obra y servicios, renta vitalicia, arras y opción de compra, reclamaciones de consumo y cláusulas abusivas, y resolución e incumplimiento de contratos. Los accidentes, seguros y daños están en `formularios-accidentes-y-responsabilidad-civil`.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-consumo-y-danos-demandas-3:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-consumo-y-danos`: Demandas y solicitudes I
- `formularios-contratos-consumo-y-danos-demandas-2`: Demandas y solicitudes II
- `formularios-contratos-consumo-y-danos-escritos-y-documentos`: Contestaciones y oposiciones, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras
- `formularios-contratos-consumo-y-danos-contratos-1`: Contratos y pactos I
- `formularios-contratos-consumo-y-danos-contratos-2`: Contratos y pactos II
- `formularios-contratos-consumo-y-danos-contratos-3`: Contratos y pactos III

### Demandas, peticiones y solicitudes iniciales (17)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0749 | Demanda para resolver la compra de vivienda en construcción y reclamar lo entregado al banco | `demanda-resolver-compra-vivienda-construccion-reclamar-civ-0749` |
| CIV-0753 | Demanda del cooperativista para que la cooperativa de viviendas le devuelva lo aportado | `demanda-cooperativista-cooperativa-viviendas-le-civ-0753` |
| CIV-0757 | Demanda del subcontratista contra el dueño de la obra por la acción directa del artículo 1597 CC | `demanda-subcontratista-contra-dueno-obra-accion-civ-0757` |
| CIV-0767 | Demanda para resolver una compraventa mercantil por incumplimiento del vendedor y reclamar cantidad | `demanda-resolver-compraventa-mercantil-incumplimiento-civ-0767` |
| CIV-0774 | Demanda por incumplimiento de la entrega en una venta como cuerpo cierto con defecto de cabida | `demanda-incumplimiento-entrega-venta-como-cuerpo-civ-0774` |
| CIV-0778 | Demanda por incumplimiento de compraventa de inmueble entregado con menor cabida de la pactada | `demanda-incumplimiento-compraventa-inmueble-entregado-civ-0778` |
| CIV-0780 | Demanda genérica de juicio ordinario de reclamación de cantidad por incumplimiento de contrato | `demanda-generica-juicio-ordinario-reclamacion-cantidad-civ-0780` |
| CIV-0782 | Demanda de repetición de la promotora contra arquitecto, aparejador y constructora de la edificación | `demanda-repeticion-promotora-contra-arquitecto-civ-0782` |
| CIV-0787 | Demanda para resolver la compraventa de inmueble por retraso en la entrega y recuperar lo pagado | `demanda-resolver-compraventa-inmueble-retraso-entrega-civ-0787` |
| CIV-0788 | Demanda para resolver la compraventa de inmueble por falta de entrega del bien por la promotora | `demanda-resolver-compraventa-inmueble-falta-entrega-civ-0788` |
| CIV-0790 | Demanda de rescisión de un contrato garantizado con hipoteca | `demanda-rescision-contrato-garantizado-hipoteca-civ-0790` |
| CIV-0807 | Demanda sobre venta de bienes muebles a plazos con exhibición de los bienes y depositario | `demanda-sobre-venta-bienes-muebles-plazos-exhibicion-civ-0807` |
| CIV-0818 | Demanda ordinaria de rescisión por lesión según el Código civil catalán, con dictamen pericial | `demanda-ordinaria-rescision-lesion-segun-codigo-civil-civ-0818` |
| CIV-0852 | Demanda por deuda reconocida en documento privado con causa fiduciaria o simulación relativa | `demanda-deuda-reconocida-documento-privado-causa-civ-0852` |
| CIV-2560 | Demanda del contratista contra la comunidad de propietarios para cobrar el saldo de la obra | `demanda-contratista-contra-comunidad-propietarios-civ-2560` |
| CIV-2623 | Demanda del lesionado en un medio de transporte que no es vehículo a motor contra el transportista | `demanda-lesionado-medio-transporte-no-es-vehiculo-civ-2623` |
| CIV-2658 | Demanda ordinaria del usuario contra la concesionaria de la autopista, supuesto general | `demanda-ordinaria-usuario-contra-concesionaria-civ-2658` |
