# Evaluación Parcial 1 - Desarrollo de Aplicaciones Móviles (DSY1105)

**Alumno:** Joaquín Sandoval  
**Sección:** DSY1105-009V  
**Proyecto:** PetCare — Sistema de Gestión de Boxes Veterinarios  

---

## Descripción del Proyecto

Este proyecto corresponde a la primera evaluación de la asignatura, donde se implementó la lógica de negocio para la clínica veterinaria PetCare SpA. El objetivo principal fue construir un sistema de consola en Kotlin aplicando conceptos avanzados de Programación Orientada a Objetos (POO), manejo exhaustivo de estados, validaciones de reglas de cobro y llamadas asíncronas con corrutinas para simular la interacción con sensores de los boxes.

---

## Estructura del Código

El proyecto se modularizó separando responsabilidades en dos paquetes principales:

```text
src/main/kotlin/
├── model/
│   ├── TipoDueno.kt      # Enum con los tipos de cliente (Particular, Convenio, Municipal)
│   ├── EstadoBox.kt      # Sealed class con los 4 estados posibles de cada Box
│   ├── Paciente.kt       # Clase abstracta base y subclases (Canino, Felino, Exotico)
│   ├── Box.kt            # Data class que modela la unidad de atención física
│   └── Ticket.kt         # Data class del comprobante final emitido
├── service/
│   └── PetCareSystem.kt  # Gestión de boxes, registro asíncrono, cálculos y reportes
└── Main.kt               # Flujo de ejecución principal y casos de prueba
