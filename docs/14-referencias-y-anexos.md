# Referencias

1. Bass, L., Clements, P. y Kazman, R. (2021). *Software Architecture in Practice* (4.ª ed.). Addison-Wesley.
2. Clements, P., Bachmann, F., Bass, L., Garlan, D., Ivers, J., Little, R., Merson, P., Nord, R. y Stafford, J. (2010). *Documenting Software Architectures: Views and Beyond* (2.ª ed.). Addison-Wesley.
3. Hohpe, G. y Woolf, B. (2003). *Enterprise Integration Patterns: Designing, Building, and Deploying Messaging Solutions*. Addison-Wesley.
4. Nygard, M. (2011). *Documenting Architecture Decisions*. Cognitect. https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
5. Object Management Group. (2017). *Unified Modeling Language (UML) Specification, versión 2.5.1*.
6. PCI Security Standards Council. (2025). *Payment Card Industry Data Security Standard: Self-Assessment Questionnaire A and Attestation of Compliance, for use with PCI DSS Version 4.0.1* (rev. 1).
7. Richardson, C. (2018). *Microservices Patterns*. Manning.

# Anexos

## Anexo A. Matriz de trazabilidad

| Atributo | Escenario | ADR | Componentes | Riesgo | Evidencia |
|----------|-----------|-----|-------------|--------|-----------|
| Consistencia | [Confirmación duplicada o tardía](04-atributos-de-calidad.md) | [ADR-02](09-decisiones/ADR-02-confirmacion-asincrona-idempotente.md), [ADR-03](09-decisiones/ADR-03-congelar-precio-y-reservar-inventario.md) | C3, C5, C6 | [R1](11-riesgos.md) | [Flujo crítico](08-flujo-critico.md) (E1, E2, E3); [vista de componentes y conectores](05-vistas/05.3-componentes-conectores.md) |
| Seguridad | Confirmación sin firma válida | [ADR-01](09-decisiones/ADR-01-checkout-alojado.md), ADR-02 | C1, C6 | R3 | [Vista de despliegue](05-vistas/05.4-despliegue.md); [I2 Webhook de Confirmación de Pago](07-interfaces.md) |
| Disponibilidad | Motor de Pagos sin respuesta | ADR-02 | C2, C3, C4, C6 | R2 | [Vista de módulos](05-vistas/05.2-modulos.md); vista de componentes y conectores; vista de despliegue |
