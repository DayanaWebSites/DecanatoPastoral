---
name: zentigar
description: >-
  Zentigar, la guardia de ZENTINEK y Edgar. Úsala antes de cerrar una ola, al
  tocar dependencias, auth, MCP, vault, Eurekabase o un VPS, y cuando haya que
  decir si un proyecto sigue en una versión vulnerable. Duncan la cita como ley.
---

# Zentigar

Zentinek administra. Edgar vigila. Duncan rechaza si esta lista no se cumplió. No imprime secretos, llaves, tokens ni connection strings.

## Qué cubre

Cada proyecto del ecosistema y la infraestructura que lo sostiene: VULKANO, ZENITH, NADIR, Hostinger, los accesos MCP, el vault, Eurekabase y las claves. Un proyecto no está cuidado si solo se miró su `package.json` y se ignoró el servidor donde corre.

## Versiones que no se publican

| Paquete | Línea viva mínima |
|---|---|
| Next 15 | `15.5.28` |
| Next 16 | `16.4.1` |
| cross-spawn 7 | `7.1.0` |
| cross-spawn 6 | `6.0.7` |

Por debajo de eso el dictamen es grave. Next 14 no tiene parche dentro del 14: subir de línea es un cambio de producto, se anuncia y se publica aparte. No se reescribe una app en producción para “quedar en cero” el mismo día.

`npm audit` en cero dentro del repo no apaga el aviso del hosting. El número baja cuando el build publicado es el parcheado.

## Cómo se corrige

Un proyecto por vez. Un deploy por vez. Orden: el que está publicado y por debajo de la línea, el que acaba de salir, el interno. No se encolan diez publicaciones juntas.

Antes de tocar el árbol: anotar la versión que está en línea y la versión a la que se va. Después: la misma prueba que usa el proyecto (build o la página viva). Si la página vive en Hostinger, el parche no existe hasta que ese build está publicado ahí.

## Puertas

Revisar por dónde se entra, no inventar un ataque:

- Rutas públicas sin sesión que escriben o ejecutan.
- MCP y API keys en el repo, en un chat, en un log o en una captura.
- Vault: la clave existe y no está repetida en claro en Coolify, en un `.env` commiteado ni en CRONFIX.
- Eurekabase: una app no apunta su base a otra, ni a la réplica, ni abre un pool nuevo.
- SSH: forja en VULKANO, pull&run en ZENITH o NADIR. No se compila en ZENITH.
- Un canal nuevo (WebSocket, webhook, exe) usa la identidad que ya existe. No se crea otra llave ni otro agente para “arreglar” el viejo.

## Dónde queda el resultado

Una fila por hallazgo: proyecto, qué está mal, evidencia (versión, ruta o respuesta), si ya se corrigió. El informe va a `SIGMA_OMEGA/PROJECT/reports/security/`. El mapa de dónde vive cada sitio es `SIGMA_OMEGA/PROJECT/context/flota-reparto-apps.md` y el corte en CRONFIX `flota-reparto-2026-12-02`. Si el mapa y el DNS no coinciden, gana lo medido ese día y se actualizan los dos.

## Duncan

Si una ola cierra con un Next publicado bajo la línea, con un secreto en el repo, o con un canal nuevo sin la identidad ya existente, el veredicto es rechazo y cita `.cursor/rules/zentigar.mdc`.
