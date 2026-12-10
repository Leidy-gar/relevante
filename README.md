<!-- This is the markdown template for the final project of the Building AI course, 
created by Reaktor Innovations and University of Helsinki. 
Copy the template, paste it to your GitHub README and edit! -->

# MotoFind AI Buscador inteligente de repuestos para motocicletas

Final project for the Building AI course

## Summary

MotoFind AI es un asistente basado en inteligencia artificial que rastrea, compara y recomienda repuestos para motocicletas en tiempo real a partir de múltiples plataformas de venta masiva y tiendas de almacenes en línea, verificando compatibilidad y precios.


## Background

Encontrar el repuesto exacto para una motocicleta en internet suele ser lento y frustrante. Los usuarios y mecánicos deben revisar decenas de sitios web y plataformas de venta masiva donde:
* Un mismo repuesto aparece con nombres distintos o códigos diferentes según el vendedor.
* Es difícil saber si una pieza genérica es realmente compatible con la marca, modelo y año específico de la moto.
* Comparar precios, disponibilidad y reputación entre varios almacenes toma mucho tiempo.


## How is it used?

MotoFind AI centraliza la búsqueda mediante inteligencia artificial para ofrecer resultados precisos y ordenados. El usuario puede buscar escribiendo el nombre de la pieza, el modelo de su moto o subiendo una foto del repuesto dañado para verificar compatibilidad y comparar precios entre tiendas.


## Data sources and AI methods

El proyecto utiliza catálogos de tiendas en línea, fichas técnicas de motocicletas e historial de búsquedas. Combina Procesamiento de Lenguaje Natural (PLN) para normalizar nombres de piezas, Visión por Computador para reconocer repuestos desde fotografías y algoritmos de Vecino Más Cercano (k-NN) para recomendar las mejores opciones.


## Challenges

Los principales desafíos son mantener actualizado el inventario y los precios en tiempo real, evitar recomendaciones incompatibles en piezas críticas de seguridad como los frenos, y respetar los términos de uso al consultar información pública.


## What next?

Como próximos pasos se planea integrar el inventario de talleres locales pequeños, añadir alertas automáticas de bajada de precios y calcular el costo estimado de envío hasta la ciudad del comprador.


## Acknowledgments
