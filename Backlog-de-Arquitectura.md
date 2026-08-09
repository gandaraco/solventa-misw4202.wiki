# Backlog de Arquitectura

Este backlog reúne los ASRs, es decir las historias de usuario de arquitectura, que identificamos al leer el caso Solventa, archivo MISW4202-202614-Proyecto-V2.pdf. Corresponde a la actividad Visión de Arquitectura del curso MISW4202.

## Dónde vive el backlog

Cada ASR es un issue del repositorio, etiquetado con `ASR` y con el atributo de calidad que le dio origen. Así podemos filtrar, priorizar y comentar cada historia como se haría en Jira o Azure Boards.

Ver los issues: https://github.com/gandaraco/solventa-misw4202/issues?q=is%3Aissue+label%3AASR

## Cómo armamos cada historia

Escribimos cada ASR como una historia de usuario: como tal rol, quiero tal capacidad, para lograr tal beneficio. Le sumamos el atributo de calidad que la dispara, el motivador de negocio detrás, el escenario de estímulo y respuesta tomado del caso, y una prioridad justificada.

## Las 10 historias

1. **ASR-01**, [issue #12](https://github.com/gandaraco/solventa-misw4202/issues/12), Latencia, prioridad alta. Fijar un presupuesto de latencia de máximo 120 ms por cada dependencia externa que consulta la cotización, con timeout duro a 700 ms.
2. **ASR-02**, [issue #2](https://github.com/gandaraco/solventa-misw4202/issues/2), Latencia, prioridad alta. Degradar con caché o un valor por defecto cuando un proveedor externo está lento o caído, sin romper el presupuesto total del journey.
3. **ASR-03**, [issue #3](https://github.com/gandaraco/solventa-misw4202/issues/3), Escalabilidad, prioridad alta. Absorber el pico de una campaña de un socio, pasando de 500 a 50.000 cotizaciones por minuto con autoescalado en menos de 60 segundos.
4. **ASR-04**, [issue #4](https://github.com/gandaraco/solventa-misw4202/issues/4), Escalabilidad, prioridad media. Ingerir al menos un millón de eventos paramétricos en 10 minutos sin perder ninguno, usando contrapresión.
5. **ASR-05**, [issue #5](https://github.com/gandaraco/solventa-misw4202/issues/5), Disponibilidad, prioridad alta. Seguir operando ante la caída de una zona o de una región completa de la nube, con RTO y RPO acotados.
6. **ASR-06**, [issue #6](https://github.com/gandaraco/solventa-misw4202/issues/6), Disponibilidad, prioridad alta. Garantizar idempotencia en el cobro de primas y el pago de indemnizaciones, sin perder ni duplicar ninguna transacción confirmada.
7. **ASR-07**, [issue #7](https://github.com/gandaraco/solventa-misw4202/issues/7), Seguridad, prioridad alta. Cifrar en tránsito y en reposo, tokenizar la información personal y cumplir PCI-DSS en pagos.
8. **ASR-08**, [issue #8](https://github.com/gandaraco/solventa-misw4202/issues/8), Seguridad, prioridad alta. Permitir revocar el consentimiento en menos de 5 minutos y que toda decisión de suscripción sea trazable y explicable al 100%.
9. **ASR-09**, [issue #9](https://github.com/gandaraco/solventa-misw4202/issues/9), Facilidad de modificación, prioridad media. Lanzar un ramo de seguro nuevo tocando solo componentes acotados, en máximo 2 semanas equipo.
10. **ASR-10**, [issue #13](https://github.com/gandaraco/solventa-misw4202/issues/13), Facilidad de integración, prioridad alta. Integrar a un socio de distribución nuevo en menos de una semana, sin tocar el núcleo de la plataforma.

## Qué tan cubierto queda el caso

Con estas 10 historias tocamos los seis atributos de calidad que pide el caso: dos de latencia, dos de escalabilidad, dos de disponibilidad, dos de seguridad, una de facilidad de modificación y una de facilidad de integración. Es una primera lista, no la lista final. El caso trae más escenarios por atributo que iremos sumando al backlog a medida que avancemos en las decisiones de arquitectura.

## Qué sigue

Priorizar ASR-01, ASR-05, ASR-07 y ASR-10 como los primeros candidatos a experimento en Flask, por ser los de mayor riesgo y mayor impacto de negocio. Después sumar historias derivadas del caso insignia de perfilamiento para el seguro de vida hipotecario, que toca los seis atributos al mismo tiempo.
