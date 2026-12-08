---
title: "Ejercicio 6 - Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
| :-- |

## Revisa el trabajo

A lo largo de este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario. Has usado el modo de agente para añadir filtros en el cliente y el servidor, el servidor MCP de Playwright para probarlos manualmente en un navegador y un agente personalizado para implementar mejoras de accesibilidad con controles para los temas de alto contraste y claro. También has guiado la sesión en curso para ampliar el trabajo. Ahora publicarás esos cambios locales y los revisarás como lo haría tu equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al incorporar IA generativa. Sigue siendo necesario revisar el trabajo de Copilot mediante un proceso real. Publicarás los cambios de accesibilidad desde tu codespace, abrirás una solicitud de incorporación de cambios y revisarás el diff antes de involucrar al resto del equipo.

## Publica las funciones de accesibilidad

Los controles de alto contraste y del tema claro que implementaste con el agente personalizado en el [ejercicio 4][exercise-4] y el [ejercicio 5][exercise-5] están confirmados en el codespace. Publica los cambios en una rama y abre una PR para que el equipo pueda revisarlos.

1. Vuelve a tu codespace.
2. Abre la vista **Source Control** en VS Code.
3. Confirma que los cambios de accesibilidad están confirmados mediante commits. Si quedan cambios sin confirmar del ejercicio 5, prepáralos y confírmalos con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama con **Publish Branch** (o abre el menú **...** y selecciona **Push**).
5. VS Code ofrecerá abrir la rama nueva en github.com. Acepta o abre el repositorio manualmente y selecciona **Compare & pull request** en el aviso de la rama.
6. Escribe un título claro, como `Add high-contrast and light-mode toggles`, y una descripción breve que resuma qué has hecho y por qué.
7. Selecciona **Create pull request**.
8. Cuando se abra la PR, selecciona **Files changed** y revisa todos los cambios. Presta especial atención a:
   - los componentes de la interfaz para cambiar de modo;
   - el uso del almacenamiento local para conservar las preferencias;
   - los cambios CSS o de estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación con teclado;
   - el código JavaScript o TypeScript que gestiona el cambio de modo.
9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos. Si todo va bien, se superarán las comprobaciones.

> [!TIP]
> ¿Quieres una segunda opinión sobre los cambios de accesibilidad? Menciona a `@copilot` en un comentario de la PR y pídele, por ejemplo, que revise otros problemas de WCAG o sugiera mejoras en la navegación con teclado. Copilot iniciará una sesión nueva para responder.

## Ejercicio opcional: sigue explorando localmente

Trabajar de forma iterativa con un agente en el IDE es una habilidad que se desarrolla con la práctica. Puedes probar estas ideas en sesiones posteriores desde VS Code:

- Añadir un formulario de interés para patrocinadores en la página de detalles del juego.
- Implementar paginación en la página de listado de juegos.
- Añadir validación de entradas y gestión de errores a los helpers de acceso a datos de `src/lib/`.
- Ampliar el alcance del agente de accesibilidad; por ejemplo, revisar el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el itinerario de VS Code. En este taller:

- **Usaste Playwright MCP para probar manualmente la funcionalidad.** Añadiste el servidor MCP de Playwright y dejaste que Copilot controlara un navegador para comprobar el filtrado antes de abrir una PR.
- **Guiaste al modo de agente para coordinar cambios en varias capas.** Añadiste una funcionalidad de filtrado que afecta al cliente, al servidor y a las pruebas en una sola sesión.
- **Usaste un agente personalizado.** Seleccionaste en el selector de agentes el agente personalizado de accesibilidad y observaste cómo implementaba el modo de alto contraste en el repositorio.
- **Gestionaste y guiaste una sesión de agente.** Revisaste los cambios propuestos en el editor, aceptaste los que querías y ampliaste la sesión con una solicitud posterior para el tema claro.
- **Cerraste el proceso con una solicitud de incorporación de cambios.** Publicaste el trabajo local y lo revisaste de principio a fin como lo haría el equipo.

## Repaso y siguientes pasos

Has completado el itinerario obligatorio de VS Code. Puedes detenerte aquí; el taller está terminado.

Si quieres explorar otras capacidades de los agentes de Copilot, los demás itinerarios cubren escenarios relacionados en distintas interfaces:

- 💻 **[Itinerario de CLI](../../cli/)**: entrega desde el terminal dos cambios revisados con los modos Plan y Autopilot, habilidades, un agente de QA personalizado, Playwright MCP, Agent Merge y transferencias con contexto.
- ☁️ **[Itinerario del agente en la nube](../../cloud/)**: asigna incidencias al agente en la nube, supervisa las sesiones desde la página de agentes e itera de forma asíncrona sobre las solicitudes de incorporación de cambios.

También puedes seguir ampliando el trabajo. [awesome-copilot][awesome-copilot] ofrece archivos de instrucciones, agentes personalizados y habilidades que puedes adaptar a tus proyectos.

Como ampliación opcional, [Opcional: Incorporar Foundry][exercise-7] utiliza VS Code y Microsoft Foundry Toolkit para preparar un modelo, desplegar un Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo de agente][agent-mode]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
