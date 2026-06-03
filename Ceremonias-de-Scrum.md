# Ceremonias de Scrum

Las ceremonias de Scrum son reuniones que permiten organizar el trabajo del equipo, dar seguimiento al progreso y mejorar continuamente dentro del proyecto.

## 📅 Sprint Planning — Sprint 1

**Fecha:** Mayo 2025
**Duración del sprint:** 2 semanas
**Equipo:** Andreoli Fernando, Acosta Johana, Fernandez Ariel, 
Nieto Tomas, Rodas Ma. Catalina, Romero Pablo

---

## Objetivo del Sprint

Definir, documentar y estructurar las bases del proyecto NutriApp: 
una aplicación web de nutrición y ejercicio físico personalizado 
que permita a los usuarios mejorar su salud mediante rutinas de 
entrenamiento y planes alimenticios adaptados a su perfil.

---

## ¿Por qué este proyecto?

El equipo identificó que muchas personas buscan mejorar su 
condición física pero no tienen acceso fácil a información 
personalizada sobre nutrición y ejercicio. NutriApp nace como 
solución digital que esten ambas necesidades en una sola 
plataforma accesible y gratuita en su versión base.

---

## Definición del producto

| Campo | Detalle |
|---|---|
| Nombre | NutriApp |
| Tipo | Aplicación web responsive |
| Stack | Angular + Django REST Framework + MySQL |
| Usuarios objetivo | Personas que buscan mejorar su salud y condición física |
| Propuesta de valor | Planes personalizados de nutrición y entrenamiento según el perfil del usuario |

---

## Alcance definido en este sprint

### Lo que incluye NutriApp
- Registro e inicio de sesión de usuarios
- Configuración de perfil con objetivos personales
- Generación de rutinas de ejercicio semanales personalizadas
- Recomendaciones alimenticias con valores de calorías y macronutrientes
- Plan premium con funcionalidades adicionales

### Lo que NO incluye (por ahora)
- Aplicación móvil nativa
- Integración con wearables o dispositivos de salud
- Sistema de videollamadas con entrenadores/ nutricionistas
- Red social entre usuarios

---

## Distribución de tareas

| Integrante | Tarea asignada |
|---|---|
| Andreoli, Fernando | Backend — modelos Django y endpoints REST |
| Acosta, Johana | Frontend — componentes Angular y diseño Bootstrap |
| Fernandez, Ariel | Backend — autenticación y seguridad |
| Nieto, Tomas | Scrum Master — facilitación y documentación |
| Rodas, Ma. Catalina | Product Owner — backlog y criterios de aceptación |
| Romero, Pablo | Frontend — integración con API y rutinas |

---

## Definición de Done (DoD)

Una historia se considera terminada cuando:
- El código está commiteado en la rama correspondiente
- Pasó revisión de al menos un compañero mediante Pull Request
- Los criterios de aceptación están cumplidos
- Fue mergeado a la rama develop sin conflictos

---

## Tecnologías acordadas en este sprint

| Capa | Tecnología |
|---|---|
| Frontend | Angular v21+ con Bootstrap |
| Backend | Django REST Framework (Python) |
| Base de datos | MySQL |
| Control de versiones | Git + GitHub |
| Gestión de tareas | GitHub Projects (Kanban) |
---

## ☀️ Scrum Diario (Daily Scrum)
### 📅 Daily 1

**Fecha:** 05/05/2025
**Presentes:** Andreoli, Acosta, Fernandez, Nieto, Rodas, Romero

| Integrante | ¿Qué hice ayer? | ¿Qué hago hoy? | ¿Impedimentos? |
|---|---|---|---|
| Andreoli, Fernando | Configuré el entorno Django y la base de datos MySQL | Creo los modelos de Usuario y Perfil | Ninguno |
| Acosta, Johana | Inicialicé el proyecto Angular con Bootstrap | Desarrollo el componente de registro | Ninguno |
| Fernandez, Ariel | Revisé la documentación de DRF | Implemento los serializers de Usuario | Ninguno |
| Nieto, Tomas | Organicé el tablero Kanban en GitHub | Actualizo las historias de usuario en la Wiki | Ninguno |
| Rodas, Ma. Catalina | Refiné los criterios de aceptación de US-01 y US-02 | Documento el Sprint Planning en la Wiki | Ninguno |
| Romero, Pablo | Estudié la integración Angular con API REST | Creo el servicio HTTP para autenticación | Ninguno |

---

### 📅 Daily 2

**Fecha:** 06/05/2025
**Presentes:** Andreoli, Acosta, Fernandez, Nieto, Rodas, Romero

| Integrante | ¿Qué hice ayer? | ¿Qué hago hoy? | ¿Impedimentos? |
|---|---|---|---|
| Andreoli, Fernando | Creé los modelos de Usuario y Perfil | Desarrollo los endpoints de registro y login | Ninguno |
| Acosta, Johana | Desarrollé el componente de registro | Trabajo en el componente de login | Ninguno |
| Fernandez, Ariel | Implementé los serializers de Usuario | Configuro la autenticación JWT | Ninguno |
| Nieto, Tomas | Actualicé la Wiki con Sprint Planning | Facilito la daily y actualizo el Kanban | Ninguno |
| Rodas, Ma. Catalina | Documenté el Sprint Planning | Refino las historias US-03 y US-04 | Ninguno |
| Romero, Pablo | Creé el servicio de autenticación | Integro el login con el backend | Conflicto de merge en navbar.ts |

**Impedimento detectado:**
Romero Pablo encontró conflicto de merge en `navbar.ts`.
**Resolución:** Nieto Tomas asiste en la resolución del conflicto 
al finalizar la daily.

---

### 📅 Daily 3

**Fecha:** 07/05/2025
**Presentes:** Andreoli, Acosta, Fernandez, Nieto, Rodas, Romero

| Integrante | ¿Qué hice ayer? | ¿Qué hago hoy? | ¿Impedimentos? |
|---|---|---|---|
| Andreoli, Fernando | Desarrollé endpoints de registro y login | Inicio modelo de Rutinas de ejercicio | Ninguno |
| Acosta, Johana | Completé componente de login | Trabajo en el navbar y routing | Ninguno |
| Fernandez, Ariel | Configuré autenticación JWT | Pruebo endpoints con Postman | Ninguno |
| Nieto, Tomas | Asistí en resolución de conflicto de merge | Actualizo tablero Kanban y Wiki | Ninguno |
| Rodas, Ma. Catalina | Refiné US-03 y US-04 | Documento historias en la Wiki | Ninguno |
| Romero, Pablo | Resolví conflicto de merge con ayuda | Retomo integración del login | Ninguno |

---

## Impedimentos registrados en el Sprint

| Fecha | Integrante | Impedimento | Resolución |
|---|---|---|---|
| 06/05/2025 | Romero, Pablo | Conflicto de merge en navbar.ts | Resuelto con asistencia del Scrum Master |

---

## Notas

- El equipo mantiene buena comunicación y cumple los tiempos de la daily.
- Se recomienda hacer `git pull origin develop` antes de 
  iniciar cada jornada de trabajo para evitar conflictos.
- Las tareas avanzan según lo establecido en el Sprint Planning.

## ✔️ Revisión del Sprint (Sprint Review)

**Fecha:** Mayo 2025
**Duración:** 1 hora
**Participantes:** Andreoli Fernando, Acosta Johana, Fernandez Ariel,
Nieto Tomas, Rodas Ma. Catalina, Romero Pablo

---

## Objetivo del Sprint 1 — ¿Se cumplió?

El objetivo del sprint era definir, documentar y estructurar 
las bases del proyecto NutriApp como aplicación web de nutrición 
y ejercicio físico personalizado.

**Estado: ✅ Cumplido**

---

## Incremento entregado

Funcionalidades completadas y disponibles al final del sprint:

| Historia | Descripción | Estado |
|---|---|---|
| US-01 | Registro de nuevo usuario | ✅ Completado |
| US-02 | Inicio de sesión | ✅ Completado |
| US-03 | Gestión de perfil y objetivos | ✅ Completado |
| US-04 | Visualización de rutina semanal | 🔄 En progreso |
| US-05 | Recomendaciones nutricionales diarias | 🔄 En progreso |
| US-06 | Contratación de plan premium | ❌ Pendiente |

---

## Demostración realizada

Se presentaron las siguientes funcionalidades funcionando:

- Formulario de registro con validación de campos
- Inicio de sesión con manejo de errores
- Pantalla de perfil con edición de datos personales 
  y objetivos del usuario
- Estructura base del módulo de rutinas (en desarrollo)

---

## 🔁 Retrospectiva del Sprint (Sprint Retrospective)
**Objetivo:** Reflexionar sobre el proceso del equipo y proponer mejoras.  
**Frecuencia:** Al final de cada sprint, después del Sprint Review.

**Preguntas clave:**
- ¿Qué salió bien?
- ¿Qué podemos mejorar?
- ¿Qué vamos a cambiar en el próximo sprint?

---
## 📅  Sprint 2
### 📅 Daily 1

**Fecha:** 05/05/2025
**Presentes:** Andreoli, Acosta, Fernandez, Nieto, Rodas, Romero

| Integrante | ¿Qué hice ayer? | ¿Qué hago hoy? | ¿Impedimentos? |
|---|---|---|---|
| Andreoli, Fernando | Verificar endpoints del backend con Postman luego de la conexión front-back. | Ninguno |
| Acosta, Johana | Documentar el proceso de conexión front-back para el informe del sprint. | Ninguno |
| Fernandez, Ariel |
Soporte en testing de la conexión y revisión de CORS | Ninguno |
| Nieto, Tomas | Pruebas de integración básicas entre Angular y Django. | Ninguno |
| Rodas, Ma. Catalina | Continuar con el diseño responsive de los componentes del frontend.| Ninguno |
| Romero, Pablo | DER actualizado en draw.io y commiteado en la rama develop. | Ninguno |

# | Decisión
-- | --
1 | Se  confirma la conexión exitosa entre Angular (frontend) y Django REST Framework   (backend). Los servicios HTTP de Angular consumen correctamente los endpoints   de la API.
2 | Las   correcciones del modelo relacional y diagrama de clases 





[[Home]]