# 🕵️‍♂️ Code Review Protocol - [Nombre del Proyecto]

> **Regla de oro:** No confíes ciegamente en el código. Aísla la ejecución, intenta romperlo en un entorno controlado y verifica cada uno de los siguientes puntos antes de hacer merge o integrar.

## 1. Alucinaciones (Hallucinations) 👻
*Las IAs a veces inventan cosas que no existen. Verifica la realidad del código.*
- [ ] ¿Las librerías y dependencias importadas realmente existen?
- [ ] ¿Los métodos usados en esas librerías son reales y no están deprecados?
- [ ] ¿Las URLs, endpoints o configuraciones por defecto tienen sentido?

## 2. Lógica de Negocio (Business Logic) ⚙️
*¿El código hace lo que realmente se pidió en el Brief?*
- [ ] El flujo de datos es correcto (Inputs generan los Outputs esperados).
- [ ] La estructura algorítmica tiene sentido y es óptima (no hay bucles innecesarios o lógica redundante).
- [ ] Los casos borde (edge cases) definidos en el Brief están manejados (ej. `try/catch`, validación de nulos).

## 3. Seguridad (Security Risks) 🔒
*La IA puede priorizar que el código funcione por encima de que sea seguro.*
- [ ] ¿Hay credenciales, API keys o tokens quemados (hardcoded) en el código?
- [ ] ¿El código es vulnerable a inyecciones (SQL, NoSQL, XSS)?
- [ ] ¿Se validan y sanitizan correctamente los inputs del usuario?

## 4. Ventana de Contexto (Context Retention) 🧠
*Las IAs olvidan cosas si la conversación es muy larga. ¿Se le olvidó alguna restricción?*
- [ ] ¿El código respeta la arquitectura y el lenguaje definidos originalmente?
- [ ] ¿Se rompió alguna regla de la sección de "Restricciones y Límites" del Brief?
- [ ] ¿La IA modificó partes del código anterior que ya funcionaban sin que se lo pidieras?

## 5. Pruebas y Herramientas (Tooling & Tests) 🧪
*Calidad de ingeniería y robustez.*
- [ ] **Tests:** ¿Se generaron pruebas unitarias/integración útiles y no solo de relleno? ¿Pasan con éxito?
- [ ] **Linters:** ¿El código cumple con los estándares de estilo (ESLint, PEP8, etc.)?
- [ ] **Logs:** ¿Hay un buen sistema de logging para rastrear errores, o usa simples `prints`/`console.log`?
- [ ] **Dependencias:** ¿Se añadieron las dependencias al archivo correspondiente (`package.json`, `requirements.txt`, etc.)?

---
**Resultado de la Auditoría:**
- [ ] **Aprobado** (Listo para integrar).
- [ ] **Rechazado** (Devolver a la IA con el siguiente prompt: *"He revisado tu código y he encontrado los siguientes errores de [Seguridad/Lógica/Alucinación]: [Describir error]. Por favor, arréglalo manteniendo el contexto del resto del código."*)