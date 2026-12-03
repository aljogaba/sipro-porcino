# SIPRO-Porcino

**Simulador Integral de Producción Porcina**

SIPRO-Porcino es una herramienta técnico-económica para modelar producción, flujo e inventarios, alimentación, costos operativos, pie de cría, escenarios y resultados económicos en sistemas porcícolas.

Forma parte del **Laboratorio de Sistemas Porcícolas**.

## Créditos

- **Modelo conceptual original:** Eduardo Antonio Barrera Mora.
- **Ampliación, corrección y evolución del modelo técnico-económico:** Alberto Jorge Galindo-Barboza.
- **Desarrollo e implementación del software:** Alberto Jorge Galindo-Barboza — https://aljogaba.github.io/

## Versión y estado

Versión actual: `v1.2.4-dev`

Estado: **en desarrollo y validación**. La versión `-dev` no debe interpretarse como una liberación estable ni como un modelo completamente validado.

## Funciones principales

- parámetros y flujo productivo;
- inventarios productivos y reproductivos;
- consumo y costo de alimento;
- dietas compradas o formulación económica propia;
- medicación y premezclas como costo no ponderal por tonelada;
- gastos sanitarios, impuestos y servicios;
- pie de cría, reemplazos y desechos;
- resumen económico mensual;
- escenarios predefinidos y pruebas rápidas de sensibilidad;
- tablero gráfico de decisión;
- auditoría interna de consistencia y trazabilidad;
- reporte técnico independiente en HTML.

## Alcance

La versión actual representa una **granja de ciclo completo** mediante un modelo determinista técnico-económico derivado de un modelo Excel privado y trasladado progresivamente a una aplicación web. Los parámetros base son valores de referencia editables y no deben interpretarse como recomendaciones universales.

## Limitaciones importantes

- La validación fina contra el Excel fuente continúa abierta para varios módulos.
- La formulación propia es **económica**, no un balance nutricional.
- El porcentaje de fertilidad se conserva como entrada, pero actualmente no interviene directamente en las fórmulas productivas implementadas.
- Existen convenciones heredadas del modelo fuente que permanecen pendientes de validación formal; se describen en `docs/validation.md` y `docs/model-description.md`.
- Los escenarios y la sensibilidad son herramientas exploratorias y no sustituyen una validación técnica del sistema real.

## Aplicación y documentación

- Aplicación: https://aljogaba.github.io/sipro-porcino/
- Validación técnica: [docs/validation.md](docs/validation.md)
- Descripción del modelo: [docs/model-description.md](docs/model-description.md)
- Supuestos: [docs/assumptions.md](docs/assumptions.md)
- Guía de usuario: [docs/user-guide.md](docs/user-guide.md)
- Expediente de trazabilidad y preparación para registro: [docs/trazabilidad-registro.md](docs/trazabilidad-registro.md)

## Cita sugerida

Galindo-Barboza, A. J. & Barrera-Mora, E. A. (2026). *SIPRO-Porcino: Simulador Integral de Producción Porcina* (v1.2.4-dev). Laboratorio de Sistemas Porcícolas.

Consulte también `CITATION.cff` y `docs/citation-and-license.md`.

## Derechos

© 2026 Alberto Jorge Galindo-Barboza. Derechos reservados sobre sus aportaciones originales.

La aplicación pública es de uso gratuito con cita. El código original es propietario; no se concede licencia abierta ni permiso general de redistribución, modificación o explotación del software. Se respetan los derechos de Eduardo sobre el antecedente conceptual y los de terceros. Consultar [LICENSE](LICENSE) y [créditos](docs/citation-and-license.md).
