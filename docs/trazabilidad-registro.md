# Trazabilidad y preparación para registro — SIPRO-Porcino
**Software:** Simulador Integral de Producción Porcina. **Versión:** v1.2.4-dev. **Corte:** 2026-12-03. **Repositorio:** https://github.com/aljogaba/sipro-porcino. **Aplicación:** https://aljogaba.github.io/sipro-porcino/.

## 1. Origen, aportaciones y reconocimiento
El autor del desarrollo informático, Alberto Jorge Galindo-Barboza, declara que el antecedente fue un modelo Excel inicial compartido por Eduardo Antonio Barrera Mora, con autorización expresa de adaptación según su declaración. Alberto corrigió, amplió y evolucionó su propio modelo técnico-económico, e implementó el software; Eduardo desarrolló su propia evolución por separado. El desarrollo informático se declara realizado con equipo, recursos y tiempo propios, independiente de INIFAP y EPISUIS. El antecedente conceptual y las aportaciones posteriores se distinguen del código. La cita científica reconoce a ambos; no implica por sí sola cotitularidad sobre el software ni autoriza registrar o redistribuir componentes ajenos.

El autor aprueba el 2026-12-03 los tres créditos diferenciados y la licencia de uso gratuito con cita, código propietario limitado a derechos propios y respeto de aportaciones de Eduardo. Consultar [créditos y licencia](citation-and-license.md) y LICENSE. Conservar el modelo original, versiones propias y evidencia auténtica de autorización en custodia privada; no publicar Excel ni benchmarking privado. Verificar alcance del permiso de adaptación/publicación/registro pertinente antes de registro o depósito, sin inferir cesión.

## 2. Fuente de verdad
Base revisada: commit `29fb25846f6d754a44d0c741f92eb2f3549f5c6c`. Historial Git y CHANGELOG documentan la evolución; README, LICENSE, CITATION.cff, [guía](user-guide.md), [modelo](model-description.md), [supuestos](assumptions.md), [validación](validation.md) y [créditos](citation-and-license.md) forman el expediente. No duplicar contenido. No se considera fecha de creación la fecha del expediente. GitHub y copia local declarados; copia externa independiente pendiente.

## 3. Estado y límites
Modelo determinista técnico-económico de ciclo completo. La validación fina contra Excel sigue abierta; formulación económica no es balance nutricional; fertilidad capturada no interviene directamente en las fórmulas productivas vigentes según README; convenciones heredadas y valores de referencia requieren revisión. No presentar escenarios como predicción validada, recomendación universal o resultado económico garantizado. Revisión documental de guía, modelo y validación; no se ejecutaron pruebas nuevas ni contraste contra Excel privado. No se identificó batería automatizada en árbol main revisado.

## 4. Preparación de una versión candidata
- [x] Identidad, versión de desarrollo y manual/modelo/validación localizados.
- [x] Expediente interno creado y enlazado.
- [x] Créditos diferenciados y licencia de uso gratuito con cita aprobados e incorporados.
- [ ] Verificar alcance del permiso de adaptación/publicación/registro de aportaciones ajenas para la actuación concreta.
- [ ] Comprobar permisos y separación del benchmarking privado, referencias, dependencias y evidencias de origen.
- [ ] Revisar modelo por módulos frente a Excel propio y referencias, con casos reproducibles; verificar unidades, mortalidad, flujos, costos, sensibilidad, escenarios, redondeo, límites y reporte. Registrar entradas, resultado esperado/obtenido, tolerancia y commit; usar datos sintéticos/autorizados.
- [ ] Verificar privacidad en navegador, recursos externos, persistencia, exportaciones y copia externa recuperable.
- [ ] Decidir congelamiento: versión coherente en interfaz/README/CITATION y documentación, tag y SHA, ZIP con hash, PDFs, capturas y pruebas.
- [ ] Revisar requisitos INDAUTOR y declaración de contribuciones/obra derivada según derechos; revisar términos de depósito DOI y preservar licencia. No depositar hojas privadas ni datos de terceros.
- [ ] Registrar fecha, comprobante y DOI sólo cuando existan.

## 5. Reutilización controlada
Reutilizar sólo aportaciones propias con derechos suficientes, documentando origen (repo, archivo, commit), autoría, licencia, adaptación y pruebas. No crear dependencia de ejecución ni incorporar partes de terceros sin permiso. La implementación simplificada del inventario de DIMUPorcino se declara propia, no supone cesión ni uso del Excel original.

## 6. Control
2026-12-03: expediente creado, guía/modelo/validación revisados en alcance documental, sin modificación de créditos públicos, licencia, versión o código. No existe trámite, DOI o versión estable acreditados; el DOI identifica una versión y no sustituye registro jurídico.

2026-12-03: créditos y licencia aprobados incorporados a interfaz, reportes, metadatos y documentos; sin cambio de lógica de cálculo, versión funcional ni nueva validación de modelo.

2026-12-03: revisión de avisos de uso público en la interfaz y reportes existentes; textos alineados con LICENSE, sin modificar algoritmos. Comprobación de despliegue y recorrido en navegador pendiente.

2026-12-03: licencia integrada en la aplicación (componente común tool-shell, fuente única LICENSE; enlace desde reporte a la aplicación). Se conservan composición visual, créditos, condiciones y versión. No se restringe el repositorio público. Verificar carga, diálogo, teclado, móvil, impresión, enlace desde reporte y despliegue en navegador.

## Preparación PA-07 — 2026-12-03
Base técnica identificada: commit `9054cbe67131003644a907a15dd8a57d244a527e`, versión `1.2.4-dev` según CITATION.cff. Es un punto de referencia, no una versión congelada ni una solicitud. Se mantiene la autoría declarada, independencia personal y licencia de uso gratuito con cita/código propietario.

**Ruta de ejecución cuando el autor lo decida:**
1. Completar controles del expediente: Comprobar alcance del permiso de Eduardo Antonio Barrera Mora para adaptación, publicación y eventual registro de obra derivada; mantener créditos diferenciados y cita científica conjunta, sin inferir cotitularidad ni cesión. Determinar con INDAUTOR si corresponde declarar obra derivada y anexos, identificar código propio y excluir material no autorizado. Contrastar modelo ampliado contra Excel propio, revisar parámetros y benchmarking autorizado; no depositar Excel fuente ni datos privados. Revisar licencias de componentes, contribuciones y procedencia de código, evidencia de origen y recuperación de copia externa.
2. Elegir versión candidata y validar aplicación/despliegue; congelar tag + SHA, conservar paquete exacto, hash SHA-256, código, manual, descripción y pruebas. No alterar el historial ni identificar el paquete sólo por main.
3. INDAUTOR: trámite [INDAUTOR-01-001](https://www.gob.mx/public/tramites/detalleTramite.xhtml?homoclave=INDAUTOR-01-001), programa de cómputo, RPDA-01 y anexos aplicables, identificación de obra/autor/titular, ejemplares y comprobante de derechos según canal. El [acuerdo DOF 06-03-2026](https://sidof.segob.gob.mx/notas/docFuente/5781649) suspendió INDARELIN desde 18-02-2026 y habilitó correo y presentación física. Confirmar canal, formato del ejemplar de código y tarifa vigentes antes de enviar; ZIP y hash internos no sustituyen el ejemplar oficial. No enviar datos privados, secretos ni documentación ajena no autorizada.
4. DOI: preferir depósito manual de versión identificable en Zenodo, tras revisar [licencias personalizadas](https://help.zenodo.org/docs/deposit/describe-records/licenses/), [políticas de acceso](https://about.zenodo.org/policies/) y [reserva de DOI](https://help.zenodo.org/docs/deposit/describe-records/reserve-doi/). No activar integración automática ni cambiar LICENSE. Verificar que el depósito admite las condiciones propietarias y que sus archivos, metadatos públicos y alcance son legítimos; si no, diferir. DOI de software debe identificar el objeto efectivamente archivado, no sólo un manual. Una reserva no equivale a DOI publicado. Conservar DOI de versión y registrar nuevas versiones cuando proceda.
5. Sólo tras autorización específica, presentar/pagar o publicar; registrar acuse, resolución o DOI auténticos. Armonizar CITATION.cff, interfaz y reporte cuando exista identificador, sin modificar retroactivamente el paquete congelado.

**Estado:** preparación documental concluida; pendientes pruebas, copia recuperable, congelamiento, verificación de derechos para el trámite concreto y ejecución. Sin registro, DOI, nueva versión, cambio de código o licencia.
