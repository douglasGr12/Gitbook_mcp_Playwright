# Mcp Plawright para cursor

## Guía General

### Uso y Mantenimiento del MCP para Flujos de IA en Openbravo

### 1. Objetivo

El presente documento tiene como finalidad proporcionar una referencia clara, centralizada y fácil de consultar sobre el uso del MCP dentro del proyecto de automatización de Openbravo.

El objetivo de esta guía no es únicamente describir la implementación realizada, sino establecer un **marco operativo** que permita al equipo:

* Comprender cómo utilizar el MCP en las actividades diarias.
* Gestionar la creación y mantenimiento de flujos automatizados de forma ordenada.
* Reducir errores operativos durante la ejecución o actualización de pruebas.
* Garantizar la continuidad del conocimiento cuando se incorporen nuevos miembros al equipo.

En este sentido, el documento funciona como **manual operativo del equipo para la automatización asistida mediante IA**.

***

## 2. Alcance y público objetivo

Esta guía está dirigida a cualquier integrante del equipo que participe en actividades relacionadas con:

* Creación de nuevos flujos automatizados.
* Ejecución de pruebas funcionales automatizadas.
* Mantenimiento y actualización de flujos existentes.
* Soporte y análisis de fallos en ambientes de prueba.

El enfoque descrito aplica a cualquier módulo funcional de Openbravo, incluyendo, entre otros:

* Datos maestros
* Compras y ventas
* Pagos y cobros
* Flujos con líneas de detalle
* Ventanas con múltiples pestañas
* Procesos de negocio complejos

***

## 3. Qué es el MCP en este proyecto y cómo se utiliza

Dentro de este repositorio, el MCP (Model Context Protocol) actúa como un puente que facilita la interacción automatizada con la interfaz de usuario de Openbravo de manera asistida, estructurada y reproducible.

El flujo general de trabajo es el siguiente:

1. El equipo define el flujo de negocio que desea automatizar.
2. El agente utiliza MCP en conjunto con Playwright para construir y ejecutar dicho flujo.
3. La ejecución produce evidencia verificable (PASS/FAIL, reportes, trazas y capturas).
4. El conocimiento generado queda documentado para facilitar su mantenimiento en el tiempo.

#### Beneficios del uso del MCP en el equipo

La adopción de este enfoque aporta varios beneficios operativos:

* Reducción del trabajo manual repetitivo.
* Mayor estandarización de flujos entre distintos desarrolladores.
* Menor dependencia del conocimiento concentrado en una sola persona.
* Mejora en la capacidad para detectar errores funcionales reales del sistema.

***

## 4. Flujo de trabajo recomendado (uso diario y mantenimiento)

Para asegurar la sostenibilidad del sistema de pruebas automatizadas, se recomienda seguir la siguiente rutina operativa:

1. Definir con claridad el flujo funcional que se desea automatizar.
2. Solicitar la generación del flujo al agente utilizando un prompt estructurado (ver `docs/agent-prompts.md`).
3. Ejecutar el test de manera individual.
4. Analizar el resultado obtenido.
5. En caso de fallo, clasificar el tipo de error:
   * Técnico (automatización)
   * Funcional (regla de negocio)
   * Datos o ambiente
6. Realizar los ajustes mínimos necesarios.
7. Reejecutar la prueba y almacenar evidencia.
8. Documentar los cambios en lenguaje claro para facilitar el mantenimiento futuro.

#### Reglas prácticas de mantenimiento

* No modificar la lógica base del framework sin autorización.
* Priorizar cambios pequeños, controlados y verificables.
* Mantener la documentación y los prompts alineados con el código.
* Registrar siempre:
  * comando ejecutado
  * resultado obtenido
  * ruta del reporte generado.

***

## 5. Reglas de calidad para los specs

Para garantizar estabilidad y mantenibilidad en los tests automatizados, se deben seguir las siguientes prácticas:

* Utilizar selectores resilientes mediante helpers, labels y fallbacks controlados.
* Evitar el uso de índices frágiles cuando exista una alternativa basada en texto o estado del elemento.
* No forzar acciones sobre elementos que la interfaz indique como deshabilitados.
* Cuando un campo obligatorio cambie de etiqueta, implementar un fallback técnico.
* Mantener nombres de tests y scripts claros y alineados con el dominio funcional.

***

## 6. Caso de referencia: flujo de Tercero

Spec de referencia:

```
packages/ob-playwright/tests/tercero-ai.spec.ts
```

Buenas prácticas aplicadas en este flujo:

* Implementación de fallback para CIF/NIF mediante `input[name="taxID"]`.
* Validación explícita de que los campos obligatorios no queden vacíos.
* Guardado condicional basado en validación funcional.
* Uso de datos válidos por defecto para evitar falsos fallos\
  (por ejemplo `OB_TERCERO_CEDULA` o generación de identificadores válidos).

Aunque el ejemplo corresponde al módulo **Tercero**, el mismo patrón puede aplicarse a cualquier otro documento o flujo de negocio.

***

## 7. Solicitud de nuevos flujos al agente (metodología recomendada)

Para generar nuevos flujos de manera eficiente, se recomienda utilizar prompts estructurados (ver `docs/agent-prompts.md`) que incluyan:

* Nombre del flujo
* Ruta exacta del menú
* Resultado esperado
* Datos de entrada
* Regla de guardado condicional
* Exigencia de ejecución individual con reporte real

Cuanto más preciso sea el prompt, **menor será la cantidad de iteraciones necesarias** para obtener un flujo estable.

***

## 8. Ejecución de pruebas

### 8.1 Ejecución directa

Desde el directorio:

```
packages/ob-playwright
```

Ejecutar:

```
npx playwright test tests/<flujo>.spec.ts --headed --reporter=list
```

***

### 8.2 Ejecución mediante scripts npm (raíz del proyecto)

Desde el directorio:

```
ob-qa-platform
```

Ejecutar:

```
npm run test:<dominio>:ai
```

o

```
npm run test:<dominio>:ai -- --reporter=list
```

#### Ejemplos

```
npm run test:factura:ai -- --reporter=list
npm run test:tercero:ai:list
```

***

## 9. Interpretación de resultados (PASS / FAIL)

**PASS**\
El flujo se ejecutó correctamente y cumplió el objetivo funcional esperado.

**FAIL técnico**\
Existe un problema relacionado con:

* selectores
* sincronización
* infraestructura de pruebas

**FAIL funcional**\
El sistema rechazó la operación debido a una **regla de negocio válida** de Openbravo, por ejemplo:

* datos inválidos
* permisos insuficientes
* estado incorrecto del documento

⚠️ Importante:

Un **FAIL funcional correctamente reportado también es un resultado válido de QA**.\
El objetivo del test no es forzar un PASS, sino reflejar el comportamiento real del sistema.

***

## 10. Evidencias y reportes

Ubicaciones principales de reportes:

```
HTML report
packages/ob-playwright/playwright-report/index.html
```

```
OB report
packages/ob-playwright/playwright-report/ob-report.html
```

```
Artefactos por corrida
packages/ob-playwright/test-results/<test-name>/
```

#### Artefactos generados

* `test-failed-1.png`
* `video.webm`
* `trace.zip`
* `error-context.md`

Para analizar una traza:

```
npx playwright show-trace packages/ob-playwright/test-results/<test-name>/trace.zip
```

***

## 11. Variables de entorno recomendadas

Variables de entorno utilizadas con frecuencia:

```
OB_TERCERO_CEDULA
OB_TERCERO_TAXID
OB_TERCERO_NAME
OB_PRODUCT_KEY
OB_PRODUCT_NAME
OB_LINE_QTY
```

#### Recomendación

Definir **datos estables por ambiente** mediante variables de entorno para reducir fallos intermitentes en las pruebas.

***

## 12. Checklist de Definition of Done (DoD)

Antes de cerrar una tarea relacionada con un nuevo flujo, verificar:

* Spec dedicado creado en\
  `packages/ob-playwright/tests/`
* Scripts npm agregados en el workspace y en la raíz del proyecto.
* Documentación actualizada en\
  `docs/getting-started.md`
* Test ejecutado individualmente.
* Resultado real reportado (PASS o FAIL).
* Ruta de evidencia incluida.
* No se realizaron cambios no autorizados en la lógica base del framework.

***

## 13. Problemas comunes y soluciones

### 13.1 Campo obligatorio no localizado

* Verificar label alternativo.
* Implementar fallback por atributo `name`.
* Confirmar visibilidad del campo en la ventana o pestaña correspondiente.

***

### 13.2 Botón de guardar deshabilitado

* Revisar campos obligatorios faltantes.
* Verificar mensajes en la barra de mensajes de Openbravo.
* No forzar clics ni manipular estados de UI mediante script.

***

### 13.3 Selector de entidad no selecciona valor

* Abrir el selector o popup correspondiente.
* Seleccionar el primer registro válido.
* Confirmar que el campo final no quede vacío.

***

### 13.4 Test falla por reglas locales de negocio

* Reportar el mensaje funcional exacto.
* Ajustar los datos de prueba si corresponde.
* Reejecutar el test y adjuntar evidencia.

***

## 14. Recomendaciones operativas para el equipo

Para mantener consistencia en la automatización:

* Mantener una carpeta centralizada de prompts estándar\
  (`docs/agent-prompts.md`).
* Reutilizar el mismo **contrato de calidad** en todos los dominios.
* Ejecutar pruebas individuales antes de correr suites completas.
* Documentar cada flujo nuevo con:
  * comando de ejecución
  * ejemplo de salida
  * ruta de evidencia.

***

## 15. Conclusión

La adopción de este enfoque permite construir **flujos automatizados basados en IA que son reproducibles, auditables y alineados con el comportamiento real de Openbravo**.

Si el equipo mantiene estas prácticas de trabajo, obtendrá:

* Menor deuda técnica.
* Pruebas más estables y menos frágiles.
* Mejor trazabilidad de fallos funcionales.
* Mayor velocidad para ampliar la cobertura de pruebas.
