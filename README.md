# Seguro de Vida con Decrementos Múltiples (VLP)

## Descripción del Proyecto
Este proyecto consiste en el diseño, tarificación y valuación de un Seguro de Vida de Largo Plazo (VLP) bajo un esquema de decrementos múltiples. Fue desarrollado como proyecto final para la asignatura de Matemáticas Actuariales del Seguro de Personas II en la Facultad de Ciencias de la UNAM.

El producto, denominado "Seguro Vida Integral", está dirigido a adultos de entre 40 y 50 años, con una temporalidad de 20 años, y cuenta con tres coberturas: Fallecimiento (SA decreciente), Muerte Accidental (SA creciente) y Enfermedades Graves (SA constante).

El proyecto abarca desde el ajuste estadístico de curvas biométricas hasta la implementación de un tarificador funcional en Excel con macros (VBA).

## Mi Contribución Principal (Rol en el Proyecto)
Dentro del equipo de 5 integrantes, mis responsabilidades principales se centraron en:
* Cálculo y modelado de la Reserva Técnica (BEL): Implementación del enfoque prospectivo de flujos netos descontados utilizando la curva de tasas libres de riesgo y tablas de la CNSF.
* Cálculo de Valores Garantizados: Modelado del Valor de Rescate, Seguro Saldado y Seguro Prorrogado.
* Desarrollo del Tarificador (Software de Cálculo): Diseño y programación del archivo interactivo en Excel utilizando macros (VBA) para automatizar la interacción entre las hojas de primas, reservas y el panel de control del usuario.

## Tecnologías y Herramientas 
* Excel Avanzado: Modelado financiero y actuarial, uso de funciones matriciales (SUMAPRODUCTO, BUSCARV, INDICE).
* VBA (Visual Basic for Applications): Creación de macros para automatizar el cálculo de reservas y el tarificador final.
* Python: Ajuste estadístico de curvas de mortalidad mediante Máxima Verosimilitud (MLE).

## Características Técnicas del Modelo
1. Ajuste Biométrico: Se utilizó un modelo paramétrico de Makeham para suavizar la experiencia propia, comparándolo con un suavizamiento de Whittaker-Henderson.
2. Decrementos Múltiples (DUD): Modelado de 4 causas de salida (Muerte Natural, Muerte Accidental, Enfermedad Grave y Caducidad) utilizando el supuesto de Distribución Uniforme de Decrementos.
3. Prima de Tarifa: Cálculo con tasa técnica del 8%, incluyendo gastos de adquisición (10%), administración (5%) y margen de utilidad (10%). La prima es decreciente (5% anual).
4. Reserva Técnica (BEL): Valuación prospectiva (Best Estimate Liability) utilizando la curva de Tasas Libres de Riesgo (Tasas LR) y tablas estatutarias CNSF-2013.
5. Valores Garantizados: Cálculo de Valor de Rescate, Seguro Saldado y Seguro Prorrogado.

## El Tarificador (Software de Cálculo)
El archivo principal (Proyecto_Equipo6_Tarificador.xlsm) incluye una interfaz amigable que permite a cualquier usuario cotizar el seguro sin necesidad de conocer las fórmulas actuariales subyacentes.

Funcionamiento:
* El usuario ingresa la Edad (40-50 años), la Suma Asegurada ($100,000 - $5,000,000 MXN) y el Tiempo de Valuación t (1-20 años).
* Las celdas cuentan con validación de datos para evitar errores de entrada.
* Al presionar el botón "Cotizar Seguro", una macro (VBA) se ejecuta en segundo plano para:
    1. Calcular la Prima de Tarifa correspondiente al año t.
    2. Correr el modelo prospectivo para calcular la Reserva Técnica (BEL) en ese año.
    3. Generar los Valores Garantizados (Rescate, Seguro Saldado y Prorrogado) para ese momento específico.
    4. Imprimir los resultados en la hoja "Tarificador"

## Estructura del Repositorio
* Nota_Tecnica.pdf: Documento formal con el sustento matemático, regulatorio y metodológico del producto.
* Tarificador.xlsm: Archivo Excel con las macros, tablas biométricas, cálculos de primas, reservas y el tarificador interactivo.
* Ajuste_Biometrico_Eq6.ipynb: Cuaderno de Python con el código para el ajuste de la curva de mortalidad.

## Capturas de Pantalla del Tarificador

Interfaz del cotizador automatizado con macros.

---
Autores: 
* Kevin Jiménez
* Diana Fernandez
* Alexis Sánchez
* Margarita Castillo
* Angel Romero
