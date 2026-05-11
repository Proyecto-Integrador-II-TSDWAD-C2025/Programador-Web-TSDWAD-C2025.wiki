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