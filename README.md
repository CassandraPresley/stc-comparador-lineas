# Central Integral de Movilidad y Entorno - Comparador Visual STC Metro CDMX

Aplicacion web interactiva hecha con Nuxt 3, Vue 3 y TypeScript para comparar las 12 lineas del Metro de la CDMX, revisar correspondencias y conexiones intermodales, y consultar puntos de interes cercanos.

## De que trata el proyecto

Es un tablero visual interactivo enfocado en la red del Metro de la CDMX que permite comparar 2 o 3 lineas lado a lado, consultar sus datos principales, identificar enlaces directos o correspondencias compartidas, revisar conexiones con otros medios de transporte y filtrar estaciones o lugares cercanos.

## Para que es

- Comparar 2 o 3 lineas del Metro de forma rapida (incluyendo rutas y comparativas sugeridas).
- Ubicar correspondencias compartidas, enlaces directos entre lineas y conexiones con Metrobus, Cablebus, Tren Ligero, Trolebus, Tren Suburbano y CETRAM.
- Consultar la hora oficial de la CDMX, simular escenarios de clima y filtrar por Turismo, Entretenimiento y Cultura.
- Alternar entre modo claro y modo oscuro, intercambiar columnas, copiar el resumen o descargar la ficha en formato .md.

## Lenguajes y tecnologias utilizadas

- TypeScript: tipado de datos y logica de comparacion y filtros.
- Vue 3: componentes reactivos (<script setup lang='ts'>) y manejo de estado.
- Nuxt 3: framework web, servidor de desarrollo y entrega de archivos estaticos.
- HTML5 y CSS3: estructura de la interfaz, diseno adaptable y tema claro/oscuro.

## Resumen del codigo

- app/app.vue: contiene el catalogo de las 12 lineas del Metro, el reloj en tiempo real de CDMX, el simulador de clima, los filtros de busqueda y categoria, la vista de 2 o 3 columnas, el copiado de ficha y la descarga .md.
- public/images/logo-stc.png: imagen del logotipo mostrada en el encabezado superior de la aplicacion.
- nuxt.config.ts y package.json: configuracion del proyecto, dependencias y scripts (npm run dev, npm run build).

## Ejecucion local

npm install
npm run dev
