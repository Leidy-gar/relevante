MotoFind AI: Buscador inteligente de repuestos para motocicletas

## Resumen

Un asistente basado en inteligencia artificial que rastrea, compara y recomienda repuestos de moto a partir de múltiples páginas de venta masiva (marketplaces) y tiendas de almacenes en línea.

## ¿Qué problema resuelve?

Encontrar el repuesto exacto para una motocicleta en internet suele ser lento y frustrante. Los usuarios y mecánicos deben revisar decenas de sitios web y plataformas de venta masiva donde:
* Un mismo repuesto aparece con nombres distintos o códigos diferentes según el vendedor.
* Es difícil saber si una pieza genérica es realmente compatible con la marca, modelo y año específico de la moto.
* Comparar precios, disponibilidad y reputación entre varios almacenes toma mucho tiempo.

## ¿Cuál es la solución con IA?

*MotoFind AI* centraliza la búsqueda mediante inteligencia artificial para ofrecer resultados precisos y ordenados:
* *Reconocimiento visual y de texto:* El usuario puede buscar escribiendo el nombre de la pieza, el modelo de su moto o subiendo una foto del repuesto dañado.
* *Verificación de compatibilidad:* La IA cruza las especificaciones técnicas de las publicaciones con fichas técnicas de motocicletas para filtrar solo piezas compatibles.
* *Comparación inteligente:* Agrupa las ofertas de distintas tiendas en línea y marketplaces, ordenándolas por relación calidad-precio, cercanía y confiabilidad del vendedor.

## Datos necesarios

Para entrenar y alimentar el sistema se requieren las siguientes fuentes de información:
* *Catálogos de plataformas y almacenes:* Títulos, descripciones, precios, ubicaciones e imágenes extraídas de páginas de venta masiva y tiendas virtuales de repuestos.
* *Fichas técnicas de motocicletas:* Bases de datos con marcas, cilindrajes, modelos, años y referencias de piezas originales (OEM) y homologadas.
* *Interacciones de usuarios:* Historial de búsquedas, clics y calificaciones sobre si el repuesto recomendado funcionó correctamente.

## ¿Cómo funciona?

El proyecto combina varias técnicas vistas durante el curso Building AI:
1. *Procesamiento de Lenguaje Natural (PLN):* Analiza y normaliza las descripciones de los vendedores para entender que términos distintos (por ejemplo, "pastillas de freno" y "balatas") se refieren al mismo componente.
2. *Visión por Computador (Redes Neuronales Convolucionales):* Identifica el tipo de repuesto a partir de una fotografía tomada por el usuario.
3. *Algoritmos de Vecino Más Cercano (k-NN) y sistemas de recomendación:* Calcula la similitud entre la pieza buscada y los productos disponibles para sugerir las mejores alternativas y comparar precios en tiempo real.

## Limitaciones y consideraciones éticas

* *Actualización de inventario:* Los precios y la disponibilidad en tiendas externas cambian constantemente; si los datos no se sincronizan con frecuencia, el sistema podría mostrar productos agotados.
* *Riesgo de incompatibilidad:* En piezas críticas para la seguridad (como frenos o suspensión), un error de recomendación podría ser peligroso, por lo que el sistema siempre advertirá al usuario que confirme la referencia exacta con el vendedor.
* *Uso responsable de datos:* Se deben respetar los términos de uso y políticas de acceso de los sitios web consultados al recopilar información pública de precios.

## Próximos pasos

* *Integración con talleres locales:* Permitir que almacenes físicos pequeños suban su inventario mediante una foto o lista sencilla.
* *Alertas de precio:* Notificar al usuario cuando un repuesto costoso baje de precio o vuelva a estar disponible.
* *Estimación de envío:* Calcular el costo total incluyendo el transporte hasta la ciudad del comprador.
Usa el código con precaución.
2. Haz clic en el botón verde Commit changes... (arriba a la derecha) y confirma para guardar.
3. Regresa a la página del curso, verifica que en la casilla esté pegado únicamente https://github.com y haz clic en Enviar.
¿Te permitió enviar el proyecto después de quitar esos espacios al inicio de las líneas?
