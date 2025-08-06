# 🧰 Sistema de Gestión de Garaje - Proyecto Final POO

**Desarrollador**: Wilson Andrade  
**Lenguaje**: Java  
**Materia**: Programación Orientada a Objetos  
---
## 🧪 Ejecución

1. Abrir el proyecto en un IDE como Visual Studio Code, NetBeans o IntelliJ.
2. Ejecutar el archivo `GarajeTest.java` (que contiene el método `main`).
3. El sistema imprimirá en consola la información del garaje y de todos los vehículos registrados.

## 📋 Descripción

Proyecto final desarrollado para la materia *Programación Orientada a Objetos*, en el cual se modela un sistema de gestión para un garaje que recibe vehículos (autos y motos), registra su ingreso, calcula información general y simula un sistema de cambio de ruedas.

---

## 🧠 Características técnicas

- Código 100% orientado a objetos (sin herencia).
- Clases organizadas en paquetes:
  - `vehiculos`: clases `Coche` y `Moto`.
  - `sistemaGaraje`: clases `Garaje` y `GarajeTest` (con `main`).
- Aplicación de los pilares de la POO:
  - **Encapsulamiento**: atributos privados y acceso controlado mediante getters/setters.
  - **Abstracción**: separación clara entre entidades del dominio.
  - **Modularidad**: clases bien divididas y estructuradas.
  - **Polimorfismo limitado** (solo si agregaste algo opcional).
- Uso de contenedores (`ArrayList`) para almacenar vehículos.
- Comentarios en el código explicando los principios aplicados.
- Cálculos implementados:
  - Precio total de cambio de ruedas.
  - Kilometraje promedio.
  - Control de capacidad máxima.
  - Aviso cuando no hay lugar disponible.
 
- ## 📚 Conceptos aplicados
- Encapsulamiento
- Modularidad
- Contenedores (`ArrayList`)
- Métodos `toString()`
- Separación de capas
- Identificación y modelado de entidades del dominio
