# 📋 Discovery Document — Menú Inteligente para Restaurantes
**Versión:** 0.1 — Etapa de Discovery  
**Fecha:** Marzo 2026  

---

## 1. Resumen Ejecutivo

Este documento define el alcance, los actores involucrados y las necesidades identificadas para el desarrollo de una plataforma de **menú digital inteligente para restaurantes de mesa (fine dining y casual dining)**.

La plataforma permitirá a los comensales explorar el menú, ordenar con asistencia de IA, hacer seguimiento de su pedido y pagar desde su dispositivo, mientras el restaurante gestiona todo desde un backoffice centralizado.

El objetivo de esta fase (Discovery) es **alinear expectativas, definir el problema real y sentar las bases del producto** antes de escribir una sola línea de código.

---

## 2. Problema que se Resuelve

### 2.1 Desde la perspectiva del comensal
- Los menús físicos son estáticos, no muestran fotos, descripciones detalladas ni alertas de alérgenos.
- El proceso de ordenar depende de la disponibilidad del mesero, generando fricciones y tiempos de espera.
- No existe una forma sencilla de pedir recomendaciones personalizadas en tiempo real.
- Solicitar la cuenta sigue siendo un punto de fricción innecesario.

### 2.2 Desde la perspectiva del restaurante
- Los menús físicos tienen costos de impresión y son difíciles de actualizar.
- No hay datos claros sobre qué platos se consultan más, cuáles generan abandono o cuáles tienen mayor conversión.
- La gestión manual de pedidos aumenta el margen de error (órdenes mal tomadas, platos repetidos, etc.).
- No existe visibilidad en tiempo real del estado de los pedidos ni integración con cocina.

---

## 3. Visión del Producto

> *"Un sistema que conecta al comensal con la cocina de forma fluida, inteligente y sin fricción, desde el momento en que se sienta hasta que paga."*

La plataforma se compone de tres módulos principales:

| Módulo | Actor principal | Canal |
|---|---|---|
| **Menú Digital + IA** | Comensal | QR → Web app (mobile-first) |
| **Panel de Cocina** | Chef / Cocinero | Tablet / pantalla interna |
| **Backoffice** | Administrador del restaurante | Web desktop |

---

## 4. Stakeholders

### 4.1 Stakeholders Internos (lado del restaurante)

| Rol | Descripción | Interés principal |
|---|---|---|
| **Dueño / Gerente General** | Toma decisiones de negocio y aprueba la inversión | ROI, reducción de costos, diferenciación |
| **Administrador del sistema** | Opera el backoffice (menús, precios, reportes) | Facilidad de uso, control total |
| **Jefe de Cocina / Chef** | Recibe y gestiona los pedidos | Claridad en órdenes, sin errores |
| **Mesero / Anfitrión** | Rol que puede cambiar con la plataforma | Reducir carga operativa; posible resistencia al cambio |
| **Cajero / Contador** | Gestiona pagos y cierres de caja | Integración con pagos, reportes financieros |

### 4.2 Stakeholders Externos

| Rol | Descripción | Interés principal |
|---|---|---|
| **Comensal** | Usuario final del menú digital | Rapidez, experiencia agradable, recomendaciones útiles |
| **Pasarela de pago** | Proveedor externo (ej. Wompi, Stripe, PayU) | Integración técnica, comisiones |
| **Proveedor de IA** | API de LLM (ej. OpenAI, Anthropic) | Consumo por token, latencia |
| **Equipo de desarrollo (nosotros)** | Construye y mantiene la plataforma | Claridad de requerimientos, contratos estables |

---

## 5. Usuarios y Personas

### Persona 1 — El Comensal
- **Contexto:** Va a un restaurante nuevo con amigos, no conoce el menú
- **Necesidades:** Ver fotos del plato, saber si tiene gluten, pedir recomendación según su preferencia (vegetariana), etc
- **Frustración actual:** Tiene que esperar al mesero para preguntar; a veces no sabe explicar bien lo que busca

### Persona 2 — El Administrador del Restaurante
- **Contexto:** Maneja 2 restaurantes, quiere control sin depender del equipo técnico
- **Necesidades:** Actualizar precios y disponibilidad fácilmente, ver qué platos se venden más, desactivar ítems agotados
- **Frustración actual:** Tiene que llamar a alguien para cambiar el menú; no tiene datos de comportamiento del cliente

### Persona 3 — El Chef de Turno
- **Contexto:** Trabaja en cocina durante el servicio, no puede mirar un celular constantemente
- **Necesidades:** Ver los pedidos en orden de llegada, marcar cuando un plato está listo, saber si hay notas especiales
- **Frustración actual:** Órdenes escritas a mano que a veces no entiende, comunicación con el salón es verbal y propensa a errores

---

## 6. Alcance del Proyecto (Fase 1 — MVP)

### ✅ En alcance

**Módulo Comensal (Web App — acceso por QR)**
- Escaneo de QR por mesa → acceso al menú sin instalación de app
- Visualización del menú con fotos, descripciones, alérgenos y categorías
- Asistente de IA para recomendaciones y ayuda para ordenar (chat o lenguaje natural)
- Carrito de pedido y envío de orden a cocina
- Seguimiento del estado del pedido (recibido / en preparación / listo)
- Pago desde el dispositivo (integración con pasarela de pagos)
- Solicitud de cuenta / split de cuenta básico

**Módulo Cocina (Tablet / pantalla)**
- Vista en tiempo real de órdenes entrantes
- Indicador de mesa, ítems y notas especiales
- Cambio de estado del pedido (recibido → en preparación → listo)
- Alertas sonoras / visuales para nuevas órdenes

**Backoffice (Web)**
- Gestión de menú: crear, editar, desactivar ítems
- Gestión de categorías y subcategorías
- Control de disponibilidad en tiempo real
- Gestión de mesas y QRs asociados
- Historial de órdenes y pagos
- Dashboard básico: platos más vendidos, ingresos del día

### ❌ Fuera de alcance (por ahora)

- App nativa (iOS / Android)
- Integración con sistemas POS existentes (ej. Siesa, Toast, Square)
- Módulo de reservas
- Fidelización / programa de puntos
- Múltiples idiomas
- Módulo de delivery / take-out
- Contabilidad avanzada o integración con ERP

---

## 7. Supuestos del Proyecto

1. El restaurante tiene WiFi disponible para comensales y cocina.
2. El comensal accede desde su propio celular (no se proveen tablets por mesa en esta fase).
3. El restaurante ya cuenta con un sistema de caja independiente; la integración no es requerida en MVP.
4. El cliente (restaurante) provee el contenido del menú (fotos, descripciones, precios) para la carga inicial.
5. La plataforma se desplegará como SaaS multitenant desde el inicio.

---

## 8. Riesgos Identificados

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Resistencia del personal (meseros) al cambio | Alta | Medio | Diseñar el rol del mesero como "asistente premium", no eliminarlo |
| Baja adopción del comensal (no escanea el QR) | Media | Alto | UX del QR debe ser muy clara; opción física como respaldo |
| Latencia alta del asistente de IA | Media | Alto | Respuestas en streaming + fallback a recomendaciones estáticas |
| Problemas de conectividad en cocina | Media | Alto | Modo offline básico con sincronización diferida |
| Falta de contenido de calidad (fotos del menú) | Alta | Medio | Ofrecer servicio de fotografía o plantillas con ícono genérico |
| Disputas en pagos / errores de cobro | Baja | Muy alto | Integrar pasarela certificada + logs de transacción detallados |

---

## 9. Preguntas Abiertas (a resolver con el cliente)

- [ ] ¿El restaurante maneja propinas? ¿Deben integrarse en el pago digital?
- [ ] ¿Cuántas mesas tiene el restaurante? ¿Maneja varias salas o pisos?
- [ ] ¿El menú cambia con frecuencia (estacionalidad, platos del día)?
- [ ] ¿Existe algún sistema de gestión actual (POS, planilla, otro)?
- [ ] ¿Quién actualiza el menú en el día a día? ¿Tiene habilidades técnicas básicas?
- [ ] ¿El restaurante quiere branding propio en la app (colores, logo)?
- [ ] ¿Se requiere soporte para dividir la cuenta entre comensales?
- [ ] ¿Cuál es el presupuesto estimado y el tiempo esperado para tener el MVP?

---

## 10. Alto Nivel — Arquitectura Conceptual

```
┌─────────────────────────────────────────────────────────┐
│                     COMENSAL (móvil)                    │
│         Menú Digital + Asistente IA + Pago              │
└───────────────────────┬─────────────────────────────────┘
                        │ HTTPS / WebSocket
┌───────────────────────▼─────────────────────────────────┐
│                    API / Backend                         │
│   (Órdenes, Menú, Pagos, Sesiones, IA Gateway)          │
└──────┬─────────────────────────────┬────────────────────┘
       │                             │
┌──────▼──────┐              ┌───────▼────────┐
│  Panel      │              │   Backoffice   │
│  Cocina     │              │   (Admin)      │
│  (Tablet)   │              │   (Web)        │
└─────────────┘              └───────┬────────┘
                                     │
                          ┌──────────▼──────────┐
                          │  Base de datos       │
                          │  + Pasarela de pago  │
                          │  + API de IA (LLM)   │
                          └─────────────────────┘
```

> **Nota:** El stack tecnológico se definirá en la fase de Architecture Design (Etapa 1), con base en los requerimientos de escalabilidad, equipo disponible y presupuesto.

---

## 11. Métricas de Éxito (cómo sabremos que funciona)

| Métrica | Meta MVP |
|---|---|
| Tiempo promedio para completar una orden | < 3 minutos |
| Tasa de adopción del QR por mesa | > 60% de comensales |
| Errores de pedido reportados | < 2% de órdenes |
| Satisfacción del comensal (CSAT) | > 4.0 / 5.0 |
| Tiempo de onboarding de un restaurante nuevo | < 1 día hábil |

---

## 12. Próximos Pasos (Post-Discovery)

| Paso | Descripción | Responsable |
|---|---|---|
| **Etapa 1 — Architecture Design** | Definir stack, modelo de datos, flujos de integración | Equipo técnico |
| **Etapa 2 — UX / Wireframes** | Diseñar flujos del comensal, cocina y backoffice | Diseñador UX |
| **Etapa 3 — Estimación y Propuesta** | Roadmap, sprints, costos y cronograma | PM + Dev |
| **Kick-off** | Reunión de inicio con el cliente para alinear todos los puntos | Todos |

---

*Documento preparado por el equipo de producto. Versión sujeta a revisión tras sesión de validación con el cliente.*
