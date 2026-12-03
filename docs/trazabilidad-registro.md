# Trazabilidad y preparación para registro — SIPRO-Porcino
**Software:** Simulador Integral de Producción Porcina. **Versión:** v1.2.4-dev. **Corte:** 2026-12-03. **Repositorio:** https://github.com/aljogaba/sipro-porcino. **Aplicación:** https://aljogaba.github.io/sipro-porcino/.

## 1. Origen, aportaciones y reconocimiento
El autor del desarrollo informático, Alberto Jorge Galindo-Barboza, declara que el antecedente fue un modelo Excel inicial compartido por Eduardo Antonio Barrera Mora, con autorización expresa de adaptación según su declaración. Alberto corrigió, amplió y evolucionó su propio modelo técnico-económico, e implementó el software; Eduardo desarrolló su propia evolución por separado. El desarrollo informático se declara realizado con equipo, recursos y tiempo propios, independiente de INIFAP y EPISUIS. El antecedente conceptual y las aportaciones posteriores se distinguen del código. La cita científica reconoce a ambos; no implica por sí sola cotitularidad sobre el software ni autoriza registrar o redistribuir componentes ajenos.

La precisión de créditos y el alcance de la licencia de uso público quedan pendientes de decisión expresa y comprobación del permiso pertinente. Conservar el modelo original, versiones propias y evidencias auténticas de autorización en custodia privada. No publicar Excel fuente ni datos de benchmarking. Los métodos generales, valores ilustrativos, datos de usuarios y aportaciones ajenas mantienen su régimen propio. La licencia vigente es restrictiva; no declarar armonización hasta resolver el alcance.

## 2. Fuente de verdad
Base revisada: commit `29fb25846f6d754a44d0c741f92eb2f3549f5c6c`. Historial Git y CHANGELOG documentan la evolución; README, LICENSE, CITATION.cff, [guía](user-guide.md), [modelo](model-description.md), [supuestos](assumptions.md), [validación](validation.md) y [créditos](citation-and-license.md) forman el expediente. No duplicar contenido. No se considera fecha de creación la fecha del expediente. GitHub y copia local declarados; copia externa independiente pendiente.

## 3. Estado y límites
Modelo determinista técnico-económico de ciclo completo. La validación fina contra Excel sigue abierta; formulación económica no es balance nutricional; fertilidad capturada no interviene directamente en las fórmulas productivas vigentes según README; convenciones heredadas y valores de referencia requieren revisión. No presentar escenarios como predicción validada, recomendación universal o resultado económico garantizado. Revisión documental de guía, modelo y validación; no se ejecutaron pruebas nuevas ni contraste contra Excel privado. No se identificó batería automatizada en árbol main revisado.

## 4. Preparación de una versión candidata
- [x] Identidad, versión de desarrollo y manual/modelo/validación localizados.
- [x] Expediente interno creado y enlazado.
- [ ] Resolver alcance de permiso de adaptación/publicación/registro y crédito de contribuciones; decidir licencia de uso gratuito con cita limitada a derechos legítimos, sin ceder ni apropiarse del modelo ajeno.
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
