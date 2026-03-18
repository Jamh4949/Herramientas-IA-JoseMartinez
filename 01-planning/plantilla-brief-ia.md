# 📄 Technical Brief - [Nombre del Proyecto]

> **Instrucciones de uso:** Llena cada sección de manera clara y concisa. Una vez terminado, no escribas código aún; utiliza el prompt final para que la IA evalúe este documento y genere el plan de acción.

## 1. Contexto 🧠
*¿De qué se trata este proyecto? ¿Qué problema resuelve? ¿Cuál es el estado actual?*
- [Escribe aquí el contexto general para que la IA entienda el "por qué" y el "qué" estamos construyendo]

## 2. Requerimientos Técnicos 🛠️
*Especificaciones exactas de lo que se va a utilizar.*
- **Lenguaje / Frameworks:** [Ej. Python 3.10, React, Node.js]
- **Arquitectura:** [Ej. Hexagonal, MVC, Microservicios]
- **Modelos de Datos:** [Ej. Entidad Usuario (id, nombre, email)]
- **Entradas (Inputs):** [Ej. Un archivo CSV con datos de clientes]
- **Salidas (Outputs):** [Ej. Un JSON con el cálculo de métricas]

## 3. Restricciones y Límites 🚫
*Las reglas estrictas del juego. Qué NO debe hacer la IA y los casos borde.*
- **Prohibiciones:** [Ej. No usar librerías externas para X función, no usar clases (solo programación funcional)]
- **Principios:** [Ej. Mantener principios SOLID, código asíncrono obligatorio]
- **Casos Borde:** [Ej. ¿Qué pasa si el usuario sube un archivo vacío? ¿Qué pasa si falla la conexión a la base de datos?]

## 4. Definition of Done (Definición de Terminado) ✅
*¿Cuándo consideramos que este código está listo y es aceptable?*
- [ ] Pasa todas las pruebas unitarias (Coverage > 80%).
- [ ] [Ej. El endpoint responde en menos de 200ms].
- [ ] [Ej. El código pasa el linter sin advertencias].

----------------------------------------------------------------

Después de llegar lo anterior tenemos que ir paso a paso por fase haciendo lo siguiente:

## 🤖 Prompts de Transición (Fases B -> P -> I)

Aquí es para que le pidamos a la IA que itere sobre este brief y hagamos uno incluso mejor.

**Fase 1: Crítica del Brief (Mejora iterativa)**
> *"Actúa como un Tech Lead experto. Revisa el Technical Brief de arriba. Critícalo, encuentra posibles huecos lógicos, inconsistencias o falta de claridad. Hazme preguntas si necesitas más detalles, o propón mejoras para que sea un Brief definitivo y a prueba de errores."*

Aquí es cuando ya tenemos el brief definitivo y vamos a empezar a estudiar el plan. Como dijo el profe, "Encontrar un error en lenguaje natural puede tomar minutos, en código puede tomar horas..."

**Fase 2: Planificación (Plan)**
> *"Basado en el Technical Brief definitivo, genera un plan de implementación paso a paso. NO escribas código todavía. Solo lista los archivos que se crearán/editarán, explica la lógica estructural y las dependencias necesarias. Valídame este plan para que lo aprobemos antes de empezar."*

Aquí es la implementación pero peresoza para hacer una revisión continua y paulatina.

**Fase 3: Implementación Perezosa (Implementation)**
> *"El plan está aprobado. Vamos a codificar usando iteración perezosa (bloque por bloque). Empecemos SOLO por el Bloque 1 [Ej. Las interfaces / esquemas de base de datos]. Escribe el código de esta parte me detendré a revisarlo y, cuando te dé luz verde, pasaremos al Bloque 2."*