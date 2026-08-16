# [ASR-D2] Detectar inconsistencias en el perfil de riesgo
**Como** analista de riesgo  
**Cuando** se genere el perfil de riesgo de un cliente utilizando información de Open Finance y Open Data  
**Dado que** el sistema de perfilamiento puede producir una clasificación de riesgo inconsistente con los datos y reglas disponibles  
**Yo quiero** detectar que el perfil generado es inválido antes de que sea utilizado para calcular una oferta  
**Para que** las decisiones de precio y suscripción se realicen utilizando información de riesgo confiable  
**Esto debe suceder** en máximo 150 milisegundos.