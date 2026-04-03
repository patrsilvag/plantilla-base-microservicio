# Plantilla Base - Arquetipo Microservicios (Semana 4)

Este proyecto funciona como la **plantilla base** (molde) diseñada para la generación de microservicios estandarizados bajo los lineamientos de la asignatura **Desarrollo Full Stack III**.

## 🎯 Propósito del Arquetipo
La finalidad de esta plantilla es proveer una estructura de carpetas y dependencias preconfiguradas que permitan "programar nuevamente" microservicios con una arquitectura limpia y consistente, asegurando que todos los proyectos sigan el mismo estándar empresarial.

## 🏗️ Estructura y Componentes Incluidos
A diferencia de un proyecto final, esta plantilla se entrega con los paquetes base y los componentes transversales de la arquitectura:
* **Estructura de Capas**: Organización de paquetes (Controller, Service, Repository, Model) lista para recibir la lógica de negocio.
* **Manejo de Errores Base**: Incluye las clases de excepción personalizadas y el manejador global (`GlobalExceptionHandler`) para estandarizar las respuestas de la API desde el inicio.
* **Configuración Maven**: Archivo `pom.xml` con las dependencias necesarias para Spring Boot, Oracle JDBC y Lombok ya validadas.

## 🛠️ Tecnologías Base
* **Spring Boot**: Framework principal para el desarrollo del microservicio.
* **Maven**: Herramienta utilizada para la creación y gestión del arquetipo.
* **Oracle JDBC**: Driver configurado para asegurar la comunicación con la base de datos empresarial.
* **Lombok**: Incluido para facilitar la futura implementación de patrones de diseño como Builder.

## ⚙️ Instrucciones de Registro
Para registrar esta plantilla como un arquetipo funcional en su repositorio local de Maven y usarlo en nuevos desarrollos, ejecute los siguientes comandos:
1. `mvn archetype:create-from-project`
2. `cd target/generated-sources/archetype`
3. `mvn install`

---
**Institución:** Duoc UC  
