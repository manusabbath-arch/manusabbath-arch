<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <img alt="Manu Martínez: datos públicos de Uruguay y la región, de la fuente primaria" src="assets/banner-light.svg" width="100%" />
</picture>

[![mcp-uruguay](https://img.shields.io/badge/mcp--uruguay-56%20herramientas-1F6FB2)](https://github.com/manusabbath-arch/mcp-uruguay)
[![uydatos](https://img.shields.io/badge/uydatos-46%20lectores-1F6FB2)](https://github.com/manusabbath-arch/uy-datos-abiertos)
[![Vitrina](https://img.shields.io/badge/vitrina-abrir-E2A516)](https://mcp.cuantocuestauruguay.com/)

</div>

## Los dos proyectos

**[mcp-uruguay](https://github.com/manusabbath-arch/mcp-uruguay)** es un servidor MCP: le da a
Claude, o a cualquier cliente MCP, 56 herramientas sobre datos públicos de Uruguay. Cotizaciones e
índices del BCU, IPC y salarios del INE, combustibles de ANCAP, clima de INIA e INUMET, el río
Uruguay y la red nacional de ríos, agua de OSE, compras del Estado, elecciones, Parlamento,
impuestos y validación de cédula y RUT.

Se puede probar sin instalar nada en `https://mcp.cuantocuestauruguay.com/mcp`.

**[uydatos](https://github.com/manusabbath-arch/uy-datos-abiertos)** es la base: 46 lectores
estrictos en Python puro, sin dependencias. Cada uno conoce las trampas de su fuente, las documenta
y levanta una excepción con el motivo.

## La regla

**Rechazar en vez de arreglar.** Cada fuente pública de acá tiene al menos una trampa que no da
error y produce una serie creíble pero falsa: una respuesta de error guardada como un mes sin
datos, columnas con los nombres invertidos, un separador decimal que cambia por localidad, un
espejo del catálogo congelado cinco años atrás. Un agente que recibe un número plausible lo repite;
uno que recibe un error con motivo puede decirlo.

Cada respuesta lleva `fuente` y `bajado`, y las que salen de un archivo, el sha256 de los bytes que
se leyeron. El número se verifica contra los bytes, no contra la palabra del servidor.

## Cómo se mide

Las preguntas de prueba tienen respuesta oficial y trampas donde lo correcto es avisar. Con el
plugin, Claude respondió bien 24 de 24; sin él, con búsqueda web, 16 de 24. Son ocho casos con un
modelo y miden servidor y skills juntos: es una orientación, no una tasa de acierto.

La [vitrina](https://mcp.cuantocuestauruguay.com/) cuenta los casos con más detalle.
