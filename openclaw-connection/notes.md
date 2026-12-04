# Configuración OpenClaw - Decisiones y Problemas Encontrados

## Problemas Identificados

**Telegram**: OpenClaw posee su propio módulo nativo de Telegram. Inicialmente intentamos configurarlo a través de Zapier, pero esto causó conflictos. El principal problema era que el modelo quedaba pre-configurado como `litellm/online/openrouter/openai/gpt-6-luna` sin posibilidad de cambio hasta usar el comando interno `/models default` en Telegram.

## Soluciones Implementadas

- Utilizamos el comando `/models default` en Telegram para resetear la configuración de modelos.
- Solicitamos al agente OpenClaw (TUI) que configure Telegram de forma nativa para integración con los MCPs disponibles.
- Zapier resultó más sencillo de configurar una vez separado de Telegram.

## Decisión de Permisos

Se asignaron únicamente los permisos mínimos necesarios a cada aplicación (principio de menor privilegio).
