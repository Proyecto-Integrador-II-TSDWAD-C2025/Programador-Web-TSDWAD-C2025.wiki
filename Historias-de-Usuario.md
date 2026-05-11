# Historias de Usuario

## US-01 — Registro de nuevo usuario

**Como** visitante no registrado,
**quiero** crear una cuenta ingresando nombre, email y contraseña,
**para** acceder a las funcionalidades personalizadas de NutriApp.

**Criterios de aceptación:**
- **Dado que** estoy en la pantalla de registro
- **Cuando** completo todos los campos y presiono "Crear cuenta"
- **Entonces** el sistema crea la cuenta y me redirige al perfil

| Campo | Detalle |
|---|---|
| Prioridad | Must |
| Story Points | 3 |

---

## US-02 — Inicio de sesión

**Como** usuario registrado,
**quiero** crear una cuenta ingresando nombre, email y contraseña,
**para** acceder a las funcionalidades personalizadas de NutriApp.

**Criterios de aceptación:**
- **Dado que** El usuario tiene una cuenta activa y se encuentra en la pantalla de login
- **Cuando** Ingresa sus credenciales correctas y presiona 'Iniciar sesión'.
- **Entonces** El sistema valida las credenciales y redirige al panel principal del usuario en menos de 2 segundos.

| Campo | Detalle |
|---|---|
| Prioridad | Must |
| Story Points | 2 |

---
## US-03 —  Gestión de perfil y objetivos

**Como** usuario registrado,
**quiero** poder configurar y editar mi perfil (edad, peso, altura, nivel de actividad y objetivo —perder peso, mantener, ganar masa—),
**para**  para que las rutinas y recomendaciones se adapten a mis necesidades reales.


**Criterios de aceptación:**
- **Dado que** El usuario ha iniciado sesión y accede a la sección 'Mi Perfil'
- **Cuando** Modifica uno o más campos de su perfil y presiona 'Guardar cambios'.
- **Entonces** El sistema persiste los cambios y actualiza las rutinas y el plan nutricional reflejando el nuevo perfil.

| Campo | Detalle |
|---|---|
| Prioridad | Must |
| Story Points | 5 |
---

# **US-04 — Visualización de rutina semanal**

**Como **usuario con perfil completo, **quiero **ver mi rutina de ejercicios semanal personalizada, **para **saber qué ejercicios realizar cada día y cómo ejecutarlos correctamente.

**Criterios de aceptación:**
**Dado que** el usuario tiene un perfil completo y navega a la sección "Mi Rutina"
**Cuando** accede a la pantalla de rutina
**Entonces** el sistema muestra una rutina con al menos 3 días activos, indicando nombre del ejercicio, número de series, repeticiones y día de descanso

| Campo | Detalle |
|---|---|
| Prioridad | Must |
| Story Points | 8 |
---

# **US-05 — Recomendaciones nutricionales diarias**

**Como **usuario con perfil completo, **quiero** ver mis recomendaciones alimenticias diarias incluyendo calorías y macronutrientes,** para** planificar mi alimentación de acuerdo con mis objetivos de fitness.

**Criterios de aceptación:**
**Dado que** el usuario tiene un perfil con objetivos definidos y accede a "Mi Plan Nutricional"
**Cuando** visualiza su plan nutricional
**Entonces **el sistema muestra el total de calorías diarias recomendadas y la distribución en gramos de proteínas, carbohidratos y grasas

| Campo | Detalle |
|---|---|
| Prioridad | Must |
| Story Points | 8 |
---


