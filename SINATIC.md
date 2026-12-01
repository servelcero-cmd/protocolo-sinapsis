# SINATIC — Arquitectura conceptual

**Proprietary — Not Open Source**

SINATIC es la expresión operativa de Protocolo Sinapsis: una arquitectura de coordinación de inteligencias artificiales bajo reglas explícitas de gobierno y responsabilidad humana.

## Centro de control

SINATIC constituye el punto de contacto bidireccional entre las personas y los modelos. Controla reglas, autoridad y evidencia; puede detener o derivar una operación cuando corresponda. La decisión final y la responsabilidad permanecen en la autoridad humana.

```mermaid
flowchart TD
    H[Autoridad humana] <--> S[SINATIC — Centro de control]
    S <--> G[GPT — Integra]
    S <--> Q[Qwen — Analiza]
    S <--> D[DeepSeek — Cuestiona]
```

El esquema representa relaciones conceptuales, no una topología de despliegue ni una secuencia obligatoria de ejecución. El contraste permite preservar discrepancias relevantes cuando existan.

## Principios

- Coordinación de modelos con funciones diferenciadas.
- Control de entrada y salida.
- Límites de autoridad y supervisión humana.
- Trazabilidad de decisiones y evidencia.
- Capacidad de detener o derivar operaciones.

## Alcance

Esta descripción presenta la arquitectura conceptual. Los resultados documentados de desarrollo se resumen en [Engineering Validation](ENGINEERING_VALIDATION.md). No se afirma que el cierre integral, la disponibilidad comercial ni el desempeño en clientes estén certificados.

La implementación, el código y los mecanismos internos permanecen fuera del corpus público.

**Autor:** Sergio Valenzuela Elgani.

**Desarrollo e implementación comercial:** Activa Consultores SpA, Chile, bajo autorización del titular.

© 2026 Sergio Valenzuela Elgani. Todos los derechos reservados. Véase [LICENSE](LICENSE).
