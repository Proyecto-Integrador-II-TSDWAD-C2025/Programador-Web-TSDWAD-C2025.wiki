# Requerimientos 🖋️

## Funcionales

| ID | Actor | Descripción | Prioridad |
|---|---|---|---|
| RF01 | Usuario no registrado | El usuario completa un formulario con nombre, email y contraseña; el sistema crea la cuenta y redirige al perfil. | Must |
| RF02 | Usuario registrado | El usuario ingresa email y contraseña; si son correctas el sistema muestra su panel; si no, muestra error descriptivo. | Must |
| RF03 | Usuario registrado | El usuario puede crear y editar su perfil; el sistema actualiza las recomendaciones al guardar. | Must |
| RF04 | Usuario registrado | El sistema genera una rutina semanal personalizada con ejercicios, series, repeticiones y días de descanso. | Must |
| RF05 | Usuario registrado | El sistema muestra recomendaciones alimenticias diarias con calorías y macronutrientes. | Must |
| RF06 | Usuario registrado | El usuario selecciona y contrata un plan premium; el sistema procesa el pago y habilita funciones adicionales. | Should |

## No Funcionales

| ID | Categoría | Descripción | Métrica |
|---|---|---|---|
| RNF01 | Rendimiento | Respuesta en tiempos aceptables bajo carga normal. | < 2 segundos para el 95% de las peticiones |
| RNF02 | Seguridad | Protección de datos con cifrado y buenas prácticas. | HTTPS, PBKDF2, JWT con expiración 24 hs |
| RNF03 | Usabilidad | Interfaz intuitiva accesible para usuarios sin conocimientos técnicos. | WCAG 2.1 Nivel A |
| RNF04 | Compatibilidad | Funciona en los navegadores más utilizados. | Chrome 120+, Firefox 120+, Edge 120+ |

