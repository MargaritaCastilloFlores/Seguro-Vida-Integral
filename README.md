# Seguro de Vida con Decrementos Múltiples (VLP)

## Descripción del Proyecto
Este proyecto consiste en el diseño, tarificación y valuación de un Seguro de Vida de Largo Plazo (VLP) bajo un esquema de decrementos múltiples. Fue desarrollado como proyecto final para la asignatura de Matemáticas Actuariales del Seguro de Personas II en la Facultad de Ciencias de la UNAM.

El producto, denominado "Seguro Vida Integral", está dirigido a adultos de entre 40 y 50 años, con una temporalidad de 20 años, y cuenta con tres coberturas: Fallecimiento (SA decreciente), Muerte Accidental (SA creciente) y Enfermedades Graves (SA constante).

El proyecto abarca desde el ajuste estadístico de curvas biométricas hasta la implementación de un tarificador funcional en Excel con macros (VBA).

## Mi Contribución al Proyecto
Dentro del equipo de 5 integrantes, mis responsabilidades principales se centraron en:
* Cálculo y modelado de la Reserva Técnica (BEL): Implementación del enfoque prospectivo de flujos netos descontados utilizando la curva de tasas libres de riesgo y tablas de la CNSF.
* Cálculo de Valores Garantizados: Modelado del Valor de Rescate, Seguro Saldado y Seguro Prorrogado.
* Desarrollo del Tarificador: Diseño de una interfaz con validación de datos y una macro que automatiza el cálculo y consulta de la prima de tarifa, la reserva técnica y los valores garantizados según el año de valuación seleccionado.

## Tecnologías y Herramientas 
* Excel Intermedio: Modelado financiero y actuarial, funciones lógicas y de manejo de errores (SI, SI.ERROR), validación de datos, funciones matriciales (SUMAPRODUCTO) y funciones de búsqueda y referencia (BUSCARV, INDICE).
* VBA (Visual Basic for Applications): Creación de macros para automatizar el cálculo de reservas y el tarificador final.
* Python: Ajuste estadístico de curvas de mortalidad mediante Máxima Verosimilitud (MLE).

## Características Técnicas del Modelo
1. Ajuste Biométrico: Se utilizó un modelo paramétrico de Makeham para suavizar la experiencia propia, comparándolo con un suavizamiento de Whittaker-Henderson.
2. Decrementos Múltiples (DUD): Modelado de 4 causas de salida (Muerte Natural, Muerte Accidental, Enfermedad Grave y Caducidad) utilizando el supuesto de Distribución Uniforme de Decrementos.
3. Prima de Tarifa: Cálculo con tasa técnica del 8%, incluyendo gastos de adquisición (10%), administración (5%) y margen de utilidad (10%). La prima es decreciente (5% anual).
4. Reserva Técnica (BEL): Valuación prospectiva (Best Estimate Liability) utilizando la curva de Tasas Libres de Riesgo (Tasas LR) y tablas estatutarias CNSF-2013.
5. Valores Garantizados: Cálculo de Valor de Rescate, Seguro Saldado y Seguro Prorrogado.

## El Tarificador (Software de Cálculo)
El archivo principal (Tarificador.xlsm) incluye una interfaz amigable que permite a cualquier usuario cotizar el seguro sin necesidad de conocer las fórmulas actuariales subyacentes.

Funcionamiento:
* El usuario ingresa la Edad (40-50 años), la Suma Asegurada ($100,000 - $5,000,000 MXN) y el Tiempo de Valuación t (1-20 años).
* Las celdas cuentan con validación de datos para evitar errores de entrada.
* Al presionar el botón "Cotizar Seguro", una macro (VBA) se ejecuta en segundo plano para:
    1. Calcular la Prima de Tarifa correspondiente al año t.
    2. Correr el modelo prospectivo para calcular la Reserva Técnica (BEL) en ese año.
    3. Generar los Valores Garantizados (Rescate, Seguro Saldado y Prorrogado) para ese momento específico.
    4. Imprimir los resultados en la hoja "Tarificador"

## Estructura del Repositorio
* Nota Técnica - Seguro Vida Integral.pdf: Documento formal con el sustento matemático, regulatorio y metodológico del producto.
* Tarificador - Seguro Vida Integral.xlsm: Archivo Excel con las macros, tablas biométricas, cálculos de primas, reservas y el tarificador interactivo.

<h2>Capturas del Proyecto</h2>

<h3>Ajuste de la Curva de Mortalidad</h3>
<em>Modelo paramétrico de Makeham estimado por Máxima Verosimilitud (MLE) vs Muestra.</em>
<br>
<img src="ajuste_curva.png" alt="Ajuste de curva de mortalidad" width="700">
<br><br>

<h3>Tabla de Cálculo de Primas</h3>
<em>Modelado de decrementos múltiples (DUD) y cálculo de la prima de riesgo y tarifa.</em>
<br>
<img src="tabla_primas.png" alt="Tabla de cálculo de primas" width="700">
<br><br>

<h3>Tabla de Reserva Técnica (BEL)</h3>
<em>Cálculo prospectivo de la reserva por cobertura y reserva global.</em>
<br>
<img src="tabla_reservas.png" alt="Tabla de reservas técnicas" width="700">
<br><br>

<h3>Gráficas de Primas y Reservas</h3>
<em>Comportamiento de la prima de tarifa decreciente y la curva de la reserva a lo largo de la vigencia.</em>
<br>
<img src="graficas.png" alt="Gráficas de prima y reserva" width="700">
<br><br>

<h3>Tabla de Valores Garantizados</h3>
<em>Cálculo del Valor de Rescate, Seguro Saldado y Seguro Prorrogado a partir del año 5.</em>
<br>
<img src="tabla_vg.png" alt="Tabla de valores garantizados" width="700">
<br><br>

<h3>Interfaz del Tarificador Automatizado</h3>
<em>Panel de control del usuario con macros (VBA) y validación de datos.</em>
<br>
<img src="tarificador.png" alt="Interfaz del tarificador en Excel" width="700">
<br><br>

---
Autores: 
* Kevin Jiménez
* Diana Fernandez
* Alexis Sánchez
* Margarita Castillo
* Angel Romero
