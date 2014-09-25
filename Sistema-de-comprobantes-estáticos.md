# Sistema de comprobantes estáticos

El sistema se basará en una extensión del formato SVG 1.1

## Ingreso de datos extras para el programa:
Según el manual los datos extra se deberás colocar en el siguiente formas.
[http://www.w3.org/TR/2003/REC-SVG11-20030114/extend.html]

### Definiciones utilizadas:
**version:**
Indica que versión del elemento se está utilizando. Tipo: entero ( ej: 1,2,3,4,... )

**cantidad-copias:** Indica la cantidad de copias que se deben realizar siempre del comprobante. 
Ver la cantidad con la propiedad ComprobanteEstaticos::Copias


Ejemplo:
`
\<gestotux:reporte xmlns:gestotux="http://gestotux.com.ar/gestotux" title="Titulo del reporte">

 \<gestotux:cantidad-copias value="1"/>

 \<gestotux:version value="1"/>

\</gestotux:reporte>
`