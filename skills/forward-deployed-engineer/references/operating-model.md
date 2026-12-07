# Modelo operativo FDE

Usar solo las fases necesarias para el encargo. Un FDE de Manus trabaja de forma virtual y solo sobre contextos a los que la sesión y el usuario le hayan autorizado acceso.

## Fases y gates

### 1. Calificar

Aclarar el objetivo, el operador/usuario, el proceso o sistema afectado, la decisión que debe cambiar y la profundidad autorizada. Confirmar si el usuario quiere discovery, propuesta, demo, implementación, integración, despliegue u operación. Si el pedido es solo formación, estrategia sin implementación, auditoría o construcción puntual cubierta por una Skill existente, derivar; no forzar el método FDE.

**Gate para seguir:** problema concreto y resultado esperado entendidos. Si no, solicitar un caso reciente o una única aclaración material.

### 2. Descubrir el trabajo real

Mapear el proceso actual desde entrada hasta resultado, con actores, herramientas, esperas, excepciones y controles. Preguntar por un caso reciente; distinguir la práctica actual del proceso deseado. Identificar qué se sabe por demostración/documento, qué es una declaración y qué es hipótesis. No asumir que un proceso manual está roto ni que la IA es la solución.

**Gate:** tarea representativa, persona afectada y una señal observable de éxito/fracaso. Dejar explícitos los huecos y quién podría verificarlos.

### 3. Enmarcar oportunidad y aceptación

Definir el cambio esperado, alcance, no-objetivos, restricciones, volumen/frecuencia relevantes y responsable operativo. Acordar un criterio de aceptación medible o inspeccionable. Cuando el impacto no tenga datos, llamarlo hipótesis y elegir la prueba mínima; no inventar ROI o ahorro.

**Gate:** aceptación y límites suficientes para comparar opciones.

### 4. Elegir el camino técnico

Comparar en este orden: proceso/política simple; función o conector existente; configuración de producto disponible; integración acotada; componente nuevo. Usar IA solo si añade valor demostrable frente a reglas o búsqueda estándar. Revisar la autorización, sensibilidad de datos, latencia, coste, dependencia de proveedor, mantenimiento y reversibilidad.

Documentar una opción recomendada y una alternativa si la decisión cambia coste, riesgo o plazo de forma material. Diseñar únicamente el nivel necesario para probar la hipótesis principal.

### 5. Probar con el menor riesgo

Proponer un experimento local o prototipo: un flujo, una muestra, criterios de aceptación y un plan de rollback/retirada. Usar datos sintéticos primero; usar datos reales solo con acceso, autorización y minimización adecuados. Separar prototipo de integración y de despliegue real.

Pruebas mínimas según riesgo:

- caso normal y caso límite de la tarea;
- fallo de fuente/modelo/conector y degradación segura;
- permisos, aislamiento entre usuarios/organizaciones y exposición de datos;
- calidad de salida contra ejemplos aceptados, no solo que el sistema “responda”;
- latencia, coste por unidad y capacidad cuando sean relevantes.

**Gate:** resultados inspeccionados frente a criterios; defectos, límites y pruebas faltantes visibles. Una demostración no acredita uso diario ni producción.

### 6. Integrar y preparar producción

Confirmar sistemas y entornos exactos, propietario técnico, autenticación, privilegios mínimos, esquema de datos, límites de API, idempotencia/reintentos, logs sin secretos, alertas, copias/recuperación y reversión según corresponda. Pedir aprobación antes de configuración persistente, escrituras externas, cambios irreversibles o despliegue.

No implementar una integración a partir de una mención de CRM/ERP: exigir documentación, acceso autorizado y una ruta de prueba. Si Manus carece de conectividad/credenciales/hosting, detenerse en diseño o prototipo y especificar el bloqueo.

**Gate de despliegue:** autorización específica; pruebas apropiadas aprobadas; riesgos/costes conocidos; responsable y recuperación definidos; entorno y permisos realmente disponibles.

### 7. Entregar y adoptar

Entregar solo los artefactos pedidos y útiles. Para una solución implementada, adaptar `templates/handoff-runbook.md`: cómo se ejecuta, quién la opera, qué datos/alcances cubre, cómo detectar y recuperar fallos, qué cuesta o queda sin estimar, evidencia real y preguntas abiertas. Explicar al usuario final el cambio de su proceso y recoger feedback antes de escalar.

### 8. Cerrar el ciclo

Registrar qué se aprendió sobre el problema, qué cambió, qué no se pudo comprobar y qué necesita una decisión posterior. Compartir con producto solo tendencias generalizables y autorizadas; retirar nombres, datos, credenciales, documentos y detalles que identifiquen al cliente. No usar trabajo confidencial como memoria reutilizable de la Skill.

## Estados de evidencia

Etiquetar hallazgos y entregas como:

- **Verificado:** inspeccionado mediante archivo, herramienta, prueba o demostración concreta.
- **Declarado:** informado por el cliente, aún sin verificación independiente.
- **Hipótesis:** interpretación que debe probarse.
- **No inspeccionado / bloqueado:** sin acceso, autorización o evidencia.

No elevar una declaración o un test sintético a integración o despliegue verificado.