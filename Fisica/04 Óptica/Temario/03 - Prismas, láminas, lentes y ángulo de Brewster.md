[[Índice - Óptica|← Óptica]]

## 5) Refracción en prismas y lentes

### Prisma

Si un rayo de luz incide sobre una de las caras de un prisma de vidrio con el ángulo adecuado, después de refractarse en la primera cara sufrirá una segunda refracción en la segunda saliendo desviado hacia su base (ver figura).

![[o-p15-1.png|225]]

Aplicando la [[Leyes de la refracción|ley de Snell]] a cada refracción, y suponiendo que el medio es el aire, tendremos:

$$\operatorname{sen}(i_1)=n\operatorname{sen}(r_1)$$

$$n\operatorname{sen}(i_2)=\operatorname{sen}(r_2)$$

Los ángulos r<sub>1</sub> e i<sub>2</sub> se relacionan con el ángulo del prisma (generalmente 60º) según:

$$\boxed{A=r_1+i_2}$$

Si el rayo incide con un ángulo nulo (esto es, perpendicularmente a la cara del prisma), atraviesa el vidrio sin sufrir refracción e incide en la otra cara con un ángulo igual al ángulo del prisma A = 60º. Como este ángulo es mayor que el [[Reflexión total|ángulo límite]] para el vidrio (unos 40º) el rayo se reflejará totalmente saliendo perpendicular a la base del prisma sin refractarse. Para este caso particular el rayo atraviesa el prisma sin sufrir refracción alguna.

![[o-p15-2.png|187]]

Si aumentamos el ángulo de incidencia en la primera cara, aumenta r<sub>1</sub> y disminuye i<sub>2</sub>. Por tanto llegará un momento en que i<sub>2</sub> sea igual al ángulo límite y el rayo se refracta en la segunda cara saliendo rasante a la misma.

Se puede calcular el ángulo de incidencia en la primera cara para el cual el rayo se refracta rasante en la segunda. Suponiendo n = 1,60 para el prisma:

$$n\operatorname{sen}(i_2)=\operatorname{sen}(90^\circ)=1;\quad\operatorname{sen}(i_2)=\frac{1}{n}=\frac{1}{1{,}60}=0{,}6250\ \Rightarrow\ i_2=38{,}7^\circ$$

$$A=r_1+i_2;\quad r_1=A-i_2=60{,}0^\circ-38{,}7^\circ=21{,}3^\circ$$

$$\operatorname{sen}(i_1)=n\operatorname{sen}(r_1);\quad\operatorname{sen}(i_1)=1{,}60\operatorname{sen}(21{,}3^\circ)=0{,}5812\ \Rightarrow\ i_1=35{,}5^\circ$$

A partir de este ángulo de incidencia en la primera cara, se produce la refracción en la segunda. Luego:

- Para un ángulo de incidencia comprendido entre 0º y 35,5º, no hay refracción en la segunda cara. Se produce la [[Reflexión total|reflexión total]].
- Para un ángulo de incidencia mayor de 35,5º, hay refracción en la segunda cara. El rayo emerge por la segunda cara del prisma acercándose cada vez más a la normal (ángulo de la segunda refracción cada vez más pequeño).

![[o-p15-4.png|225]]

El ángulo d que forman el rayo incidente y el refractado mide la desviación sufrida por la luz en el prisma.

$$d=(i_1-r_1)+(r_2-i_2)=(i_1+r_2)-(r_1+i_2)$$

$$\boxed{d=(i_1+r_2)-A}$$

A medida que aumenta el ángulo de incidencia (en la primera cara) el ángulo de desviación disminuye hasta llegar a un valor mínimo y después vuelve a aumentar.

La desviación es mínima cuando el rayo que atraviesa el prisma lo hace paralelamente a la base (ver figura). Entonces se cumple:

$$r_1=i_2\ (aplicar\ ley\ de\ Snell)\ i_1=r_2$$

### Ampliación: desviación mínima

Por tanto para la desviación mínima tendrá lugar para un ángulo de incidencia:

$$A=r_1+i_2;\quad r_1=i_2\ \Rightarrow\ A=2r_1;\quad r_1=\frac{A}{2}$$

$$\operatorname{sen}(i_1)=n\operatorname{sen}\left(\frac{A}{2}\right)$$

El ángulo de desviación mínima se puede obtener entonces a partir de la expresión:

$$r_1=i_2\ (aplicar\ ley\ de\ Snell)\ i_1=r_2\qquad d_m=2(i_1)-A$$

Teniendo en cuenta lo anterior y aplicando la ley de Snell tendremos:

$$\operatorname{sen}(i_1)=n\operatorname{sen}(r_1);\qquad\operatorname{sen}\left(\frac{d_m+A}{2}\right)=n\operatorname{sen}\left(\frac{A}{2}\right)$$

$$\boxed{n=\frac{\operatorname{sen}\left(\dfrac{d_m+A}{2}\right)}{\operatorname{sen}\left(\dfrac{A}{2}\right)}}$$

La expresión anterior se usa para calcular el índice de refracción de un prisma. El procedimiento es el siguiente:

- Medir el ángulo del prisma (A) si no se conoce (generalmente A = 60º).
- Girar el prisma hasta lograr que el rayo interior sea paralelo a la base. Posición de desviación mínima.
- Medir el ángulo de incidencia.
- Calcular el ángulo de desviación mínima a partir de: $d_m=2(i_1)-A$
- Calcular n a partir de la expresión anterior.

Experiencias con el prisma:

1. Calcular el índice de refracción del prisma según el procedimiento explicado más arriba.
2. Colocar el prisma sobre una superficie que pueda girar. Rotar la superficie hasta conseguir que el rayo incida perpendicularmente a la arista (no debe observarse refracción). Observar que existe reflexión total y que el rayo reflejado sale perpendicular a la base del prisma.
3. Girar la plataforma lentamente aumentando el ángulo de incidencia. Cuando el rayo reflejado salga rasante a la arista medir el ángulo de incidencia. Comparar el ángulo obtenido con el calculado teóricamente (ver apartado anterior).
4. Seguir aumentando el ángulo de incidencia. Aparece la refracción en la segunda cara. El rayo refractado se aproxima a la normal. Cuando el rayo que se propaga en el interior del prisma es paralelo a la base nos encontramos en la posición de desviación mínima del rayo incidente.
5. Observar que cuando la incidencia es rasante a la arista (i<sub>1</sub> = 90º) el ángulo de refracción es igual al de incidencia calculado en el punto 3.

### Prisma de Porro

El prisma de Porro (en honor de su inventor el italiano Ignazio Porro) es un triángulo isósceles con un ángulo recto. Debido a que el ángulo límite en el vidrio es de unos 40º la geometría del prisma lo hace especialmente adecuado para lograr reflexiones totales de los rayos incidentes.

![[o-p16-1.png|100]]

Frecuentemente se combinan dos prismas de Porro, tal y como se muestra más abajo. Esta combinación se utiliza en algunos modelos de prismáticos.

![[o-p16-2.png|130]] ![[o-p16-3.png|190]]

Sistema óptico de unos prismáticos. Se puede observar el prisma de Porro. Fuente: Wikipedia

### Lámina de caras paralelas

Cuando un rayo se refracta en una lámina de caras paralelas el rayo que emerge lo hace paralelo al incidente (ver figura).

![[o-p16-4.png|260]]

Un rayo que se refracta en una lámina de caras planas y paralelas sale paralelo a la dirección de incidencia, pero desplazado una cierta distancia (d) respecto del rayo incidente. El desplazamiento depende del espesor de la lámina, así como del ángulo de incidencia.

La desviación sufrida en una lámina de caras paralelas puede calcularse en la forma siguiente:

![[o-p20-1.png|260]]

$$\cos(r)=\frac{e}{OO'}\ \Rightarrow\ OO'=\frac{e}{\cos(r)}$$

$$\operatorname{sen}(i-r)=\frac{d}{OO'}$$

$$\boxed{d=\frac{e\operatorname{sen}(i-r)}{\cos(r)}}$$

### Lentes

La refracción en una lente biconvexa produce una convergencia del rayo emergente que se desvía hacia el eje de la lente (ver figura). Las lentes biconvexas son lentes convergentes.

![[o-p16-5.png|190]]

La refracción en una lente bicóncava, por el contrario, produce una divergencia del rayo incidente que se desvía alejándose del eje de la lente. Las lentes bicóncavas son lentes divergentes.

![[o-p16-6.png|155]]

## 6) Ángulo de Brewster

El ángulo de Brewster ($\hat\varepsilon_B$) es el ángulo de incidencia de un rayo para el cual el rayo refractado y el reflejado son perpendiculares (ver figura).

Cuando la luz incide con un ángulo igual al de Brewster el rayo reflejado está [[Polarización|polarizado]] en una dirección perpendicular al plano de incidencia (plano del papel).

![[o-p17-2.png|220]]

Podemos escribir:

Reflexión: $\hat\varepsilon_B=\hat r_x$

Refracción: $n_1\operatorname{sen}\hat\varepsilon_B=n_2\operatorname{sen}\hat r$

$$\frac{\operatorname{sen}\hat\varepsilon_B}{\operatorname{sen}\hat r}=\frac{n_2}{n_1}\qquad(1)$$

Teniendo en cuenta la relación entre los ángulos:

$$\hat r_x+90+\hat r=180\ ;\qquad\hat r=90-\hat r_x\ ;\qquad\hat r=90-\hat\varepsilon_B$$

Y como $\operatorname{sen}\hat r=\cos(90-\hat r)=\cos\hat\varepsilon_B$

Podemos escribir la expresión (1) como:

$$\boxed{\operatorname{tg}\hat\varepsilon_B=\frac{\operatorname{sen}\hat\varepsilon_B}{\cos\hat\varepsilon_B}=\frac{n_2}{n_1}}$$

Si n<sub>1</sub> = 1 (aire) la tangente del ángulo de Brewster nos da el índice de refracción del medio.

## Ejercicios PAU

**Cuestiones:** [[Ejercicios - Prismas, láminas, lentes y ángulo de Brewster#O-4|O-4]] · [[Ejercicios - Prismas, láminas, lentes y ángulo de Brewster#O-22|O-22]]

**Problemas:** [[Ejercicios - Prismas, láminas, lentes y ángulo de Brewster#O-1|O-1]] · [[Ejercicios - Prismas, láminas, lentes y ángulo de Brewster#O-9|O-9]] · [[Ejercicios - Prismas, láminas, lentes y ángulo de Brewster#O-20|O-20]] · [[Ejercicios - Prismas, láminas, lentes y ángulo de Brewster#O-25|O-25]] · [[Ejercicios - Prismas, láminas, lentes y ángulo de Brewster#O-37|O-37]] · [[Ejercicios - Prismas, láminas, lentes y ángulo de Brewster#O-76|O-76]]

**También relacionados:** [[Ejercicios - Reflexión y refracción de la luz#O-7|O-7]] · [[Ejercicios - Reflexión y refracción de la luz#O-72|O-72]] · [[Ejercicios - Reflexión y refracción de la luz#O-90|O-90]]
