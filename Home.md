# Ocultar patrones en imagen y video utilizando Spread Spectrum y Wavelets

## Progreso Actual

| Patron con Spread Spectrum        | Lenna y Patron+SS |
| ------------- |-------------|
| ![Pattern + SS](https://raw.githubusercontent.com/IngenieroFiestero/deadsparrow/master/docs/Pattern%2Bredundan32.jpg)    | ![Lenna+Pattern](https://raw.githubusercontent.com/IngenieroFiestero/deadsparrow/master/docs/Lenna%2BPattern%2Bredundan32.jpg) |

El patron recuperado es un XOR entre la imagen recibida y la imagen original.
Todavia no está comprobado que sea resistente a codificadores de video o imagen pues solo ha dado tiempo a probarlo en RGB.

|Pattern Recuperated =Image+Pattern+Image      | Wavelet |
| ------------- |-------------|
| ![Pattern + SS](https://raw.githubusercontent.com/IngenieroFiestero/deadsparrow/master/docs/Pattern_recuperated%2Bredundan32.jpg)    | ![With Wavelet](https://raw.githubusercontent.com/IngenieroFiestero/deadsparrow/master/docs/Pattern_recuperated_wavelet%2Bredundan32.jpg) |


Podemos ver que la transformada del patron recuperado tiene los mismos colores que el Patron con el SS en la componente diagonal especialmente asemejandose a Ladrillos:

|Patron con Spread Spectrum       | Wavelet |
| ------------- |-------------|
| ![Pattern + SS](https://raw.githubusercontent.com/IngenieroFiestero/deadsparrow/master/docs/Pattern%2Bredundan32.jpg)   | ![With Wavelet](https://raw.githubusercontent.com/IngenieroFiestero/deadsparrow/master/docs/Pattern_recuperated_wavelet%2Bredundan32.jpg) |

Tras llegar a este paso podemos trabajar con esta componente diagonal de la wavelet para limpiarla y poder trabajar posteriormente con la secuencia SS.
