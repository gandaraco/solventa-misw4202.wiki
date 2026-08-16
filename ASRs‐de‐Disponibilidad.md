# ASRs de Disponibilidad

Estas son las historias de arquitectura enfocadas exclusivamente en el atributo de calidad de disponibilidad (Detección de fallas).

[ASR-D1] Detectar errores en el cálculo de una cotización
Como director comercial
Cuando un cliente o socio de distribución solicite una cotización de seguro
Dado que el sistema puede presentar una falla de software y calcular una prima que no corresponde con las reglas vigentes del producto
Yo quiero detectar que el valor calculado de la cotización es incorrecto antes de enviarlo al solicitante
Para que el cliente o socio no reciba una cotización inválida
Esto debe suceder en máximo 100 milisegundos.

[ASR-D2] Detectar inconsistencias en el perfil de riesgo
Como analista de riesgo
Cuando se genere el perfil de riesgo de un cliente utilizando información de Open Finance y Open Data
Dado que el sistema de perfilamiento puede producir una clasificación de riesgo inconsistente con los datos y reglas disponibles
Yo quiero detectar que el perfil generado es inválido antes de que sea utilizado para calcular una oferta
Para que las decisiones de precio y suscripción se realicen utilizando información de riesgo confiable
Esto debe suceder en máximo 150 milisegundos.

[ASR-D3] Detectar una decisión incorrecta de suscripción
Como analista de suscripción
Cuando el sistema determine si un riesgo debe ser aceptado, rechazado o ajustado
Dado que una falla de software puede producir una decisión de suscripción que contradiga las reglas vigentes
Yo quiero detectar la decisión inconsistente antes de continuar con la emisión de la póliza
Para que no se emitan pólizas a partir de decisiones de suscripción incorrectas
Esto debe suceder en máximo 300 milisegundos.
