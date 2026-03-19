# Proyecto Base: [Nombre de la Aplicación] - SENA
## Metodología: "Del Requerimiento al Producto"

Este repositorio constituye la base técnica y administrativa para el desarrollo del proyecto. No es solo un contenedor de código, sino una simulación de un entorno profesional (Software Factory) donde se aplican estándares de calidad, gestión ágil y flujos de trabajo colaborativos.

---

## 1. Introducción y Propósito
Este proyecto se enfoca en el desarrollo de una solución tecnológica funcional, priorizando la arquitectura limpia y el código sostenible.
* Objetivo: Dominar el ciclo de vida del desarrollo de software, desde la captura de requisitos hasta el despliegue final.
* Justificación: Alinea las expectativas técnicas con los objetivos de formación profesional, garantizando que cada línea de código contribuya a un producto final viable y trazable.

---

## 2. Roles de la Célula de Desarrollo
Para garantizar el orden y la responsabilidad técnica, el equipo se organiza bajo la siguiente estructura:

| Rol | Responsabilidad Principal | Tarea en GitHub |
| :--- | :--- | :--- |
| Líder (Arquitecto) | Integridad del repo y filtro de calidad. | Protege ramas, gestiona Milestones/Issues y aprueba Pull Requests. |
| Desarrollador (Albañil) | Construcción de módulos y lógica. | Desarrolla en ramas `feat/`, reporta avances y solicita revisión técnica. |

* Justificación: La división de roles evita la duplicidad de tareas y define una jerarquía de responsabilidad clara (segregación de funciones), esencial en equipos de alto rendimiento.

---

## 3. Configuración del Entorno (Local)
Para estandarizar el desarrollo y evitar errores de compatibilidad, siga estos pasos:

1. Clonación del Repositorio:
   `git clone [URL-del-repositorio-grupal]`

2. Instalación de Dependencias:
   `npm install`

3. Ejecución del Proyecto:
   `npm run dev`

* Justificación: Estandarizar el entorno de desarrollo asegura la paridad entre las máquinas de todos los colaboradores, eliminando el problema de "en mi máquina sí funciona".

---

## 4. Estructura del Proyecto
Mantenemos una organización modular para facilitar el mantenimiento y la escalabilidad:
```
├── .github/                # Plantillas de Issues y Pull Requests`
├── docs/                   # Guías de aprendizaje y reportes técnicos`
├── public/                 # Recursos estáticos (imágenes, iconos)`
├── src/                    # Código Fuente (Albañilería)`
│   ├── assets/             # Estilos globales y recursos multimedia`
│   ├── components/         # Piezas de interfaz reutilizables`
│   ├── services/           # Lógica de consumo de datos o APIs`
│   ├── views/              # Secciones o páginas principales`
│   └── main.js             # Punto de entrada de la aplicación`
```

* Justificación: Una estructura predecible facilita la ubicación de archivos y permite que varios desarrolladores trabajen simultáneamente sin generar conflictos de organización.

---

## 5. Metodología de Trabajo (GitFlow Profesional)
El flujo de trabajo es el corazón de la colaboración. Está estrictamente prohibido trabajar directamente sobre las ramas `main` o `develop`.

1. Sincronizar: Traer los últimos cambios del equipo.
   `git checkout develop`
   `git pull origin develop`

2. Rama de Tarea: Crear un espacio de trabajo para el requerimiento actual.
   `git checkout -b feat/nombre-tarea`

3. Desarrollar: Escribir código limpio y realizar commits descriptivos.

4. Sincronización Final: Antes de entregar, integra los cambios de tus compañeros en local para resolver conflictos:
   `git merge develop`

5. Solicitud de PR: Sube tu rama al servidor y solicita la revisión técnica.
   `git push origin feat/nombre-tarea`
   *(Posteriormente, abre el Pull Request hacia la rama `develop` desde la interfaz de GitHub).*

* Justificación: Este flujo protege la estabilidad del código base y permite una integración continua y ordenada de nuevas funcionalidades.

---

## 6. Blindaje de Ramas y Seguridad
Para garantizar la integridad del producto, el repositorio cuenta con reglas de protección activas:
* Rama `main`: Representa el estado de producción. Solo recibe código desde `develop` cuando el hito está completado.
* Restricción de Merge: El botón de "Merge" está bloqueado para los desarrolladores. Solo el Líder tiene el permiso final tras la revisión técnica.
* Justificación: El blindaje garantiza que el código en producción sea funcional y que cada cambio haya pasado por un filtro de calidad humano y técnico.

---

## 7. Estándares de Calidad (Checklist de PR)
Antes de que el Líder apruebe un Pull Request, el desarrollador debe confirmar:
- [ ] Limpieza: Sin `console.log`, variables sin uso o código comentado.
- [ ] Responsive: El diseño se adapta correctamente a dispositivos móviles.
- [ ] Sincronización: La rama no tiene conflictos con `origin/develop`.
- [ ] Vinculación: La descripción del PR incluye `Closes #X` para el cierre automático de la tarea.

* Justificación: Implementa un control de calidad preventivo que reduce la deuda técnica y asegura que el progreso administrativo sea automático.

---

## 8. Criterios de Entrega (Evaluación)
La entrega del proyecto se considera exitosa y lista para calificación cuando:
1. El Milestone correspondiente en GitHub marca el 100% de progreso.
2. Todas las tareas (Issues) están cerradas y vinculadas a sus respectivos Pull Requests.
3. El proyecto está desplegado en vivo (ej. Vercel o GitHub Pages) y el enlace es funcional.

* Justificación: Vincula la nota técnica al orden administrativo, enseñando que la gestión del proyecto es tan importante como la escritura del código mismo.

---

## 9. Instructor y Centro de Formación
* **Instructor:** [Tu Nombre Aquí]
* **Institución:** Servicio Nacional de Aprendizaje (SENA)
* **Centro:** [Nombre de tu Centro de Formación]
* **Programa:** Análisis y Desarrollo de Software

---
*Este repositorio es propiedad del equipo de desarrollo y se rige por las políticas de formación profesional del SENA.*