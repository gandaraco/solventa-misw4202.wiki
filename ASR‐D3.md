# [ASR-D3] Detectar una decisión incorrecta de suscripción
**Como** analista de suscripción  
**Cuando** el sistema determine si un riesgo debe ser aceptado, rechazado o ajustado  
**Dado que** una falla de software puede producir una decisión de suscripción que contradiga las reglas vigentes  
**Yo quiero** detectar la decisión inconsistente antes de continuar con la emisión de la póliza  
**Para que** no se emitan pólizas a partir de decisiones de suscripción incorrectas  
**Esto debe suceder** en máximo 300 milisegundos.