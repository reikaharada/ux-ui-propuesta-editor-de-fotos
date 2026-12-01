# Propuesta UI/UX de Edición Fotográfica con IA

Diseño de interfaz de escritorio orientada a fotógrafos profesionales, enfocada en combinar revelados manuales de precisión con edición generativa localizada.

![Diseño de interfaz](./interfaz_editor_de_fotos.jpg)

## Decisiones de diseño y criterios de UX

* **Entorno oscuro neutro:** Uso de tonos carbón (`#121212` y `#1B1B1B`) con un único acento azul para evitar que colores saturados en la interfaz contaminen la percepción del color o la exposición de la fotografía.
* **Jerarquía centrada en la imagen:** Lienzo protagonista con barra izquierda minimalista de herramientas esenciales (subir, recortar, ajustes, máscara, color e historial) y una **pestaña colapsable en el panel derecho** junto con modo pantalla completa para inspeccionar detalles sin distracciones.
* **Comparativa Antes / Después no destructiva:** Divisor vertical arrastrable sobre la misma fotografía, complementado con vista lado a lado y acceso rápido para ver la imagen original sin apartar la vista del encuadre.
* **Ajustes básicos con precisión:** Controles de **Brillo, Contraste y Tono** agrupados en el panel principal con valores numéricos exactos y reinicio rápido mediante doble clic.
* **Edición con IA y control espacial (Pincel de Máscara):** Además del selector de modelo y el campo de texto (*prompt*), se incorporó un **pincel de máscara y borrador** (con ajuste de tamaño, dureza e intensidad) para indicar con exactitud en qué zona de la foto debe actuar la IA sin alterar el resto de la toma.
* **Mosaico de pruebas / variantes:** Cuadrícula inferior que conserva la imagen original como referencia fija junto a las distintas iteraciones generadas, permitiendo comparar resultados y volver atrás con un clic.
