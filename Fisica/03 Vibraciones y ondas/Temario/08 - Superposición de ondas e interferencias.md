[[Índice - Vibraciones y ondas|← Vibraciones y ondas]]

## 5) Superposición de ondas. Interferencias.

Cuando dos ondas, producidas por dos focos diferentes, coinciden en un punto se produce una superposición o interferencia. Por ejemplo:

![[v-p59-1.png|200]]

Dos pulsos desfasados en 180 grados viajan por una misma cuerda en sentidos opuestos, como se muestra en la figura adjunta. Cuando las dos ondas coinciden en el punto central se han anulado por completo, pero sólo en ese instante pues después cada pulso sigue con si viaje.

### Idea principal

> *Cuando dos ondas se superponen en un punto, en dicho punto se produce una nueva onda cuya función de onda es la suma de las funciones de onda incidentes (principio de superposición).*

Supondremos que las ondas que se superponen son ondas coherentes, es decir, ondas que están en fase o cuya diferencia de fase es constante.

![[v-p59-2.png|200]]

En esta situación, si F<sub>1</sub> y F<sub>2</sub> son dos focos emisores de ondas cuyas funciones de onda son respectivamente

$$F_1\rightarrow y_1(x,t)$$

$$F_2\rightarrow y_2(x,t)$$

Sea P el punto donde se desea analizar el tipo de interferencia de estas dos ondas, según el [[Principio de superposición|principio de superposición]], en P la onda que tiene lugar tiene por ecuación

$$y=y_1(x_1,t)+y_2(x_2,t)$$

Donde x<sub>1</sub> y x<sub>2</sub> son, respectivamente, las distancias de los focos emisores F<sub>1</sub> y F<sub>2</sub> al punto considerado. Se puede observar que el tiempo para ambas ondas en el punto P es el mismo ya que en dicho punto ambas ondas coinciden en el mismo instante.

Esta será la situación que se analizará en estos apuntes donde para simplificar aún más se considerará que las ondas que interfieren tienen la misma amplitud, [[Longitud de onda|longitud de onda]] y frecuencia. Esto se hará en «Aplicación del principio de superposición», después de aprovechar el experimento de Young para explicar lo que ocurre.

### Descripción de lo que ocurre a través del Experimento de Young

En el caso de la luz se pueden conseguir dos fuentes de ondas coherentes de la misma amplitud, frecuencia y longitud de onda mediante un dispositivo experimental que aprovecha el fenómeno de [[Difracción|difracción]]. El dispositivo experimental no es más que una doble rendija a través de la cual se hace pasar la luz. Si el tamaño de la rendija es comparable a la longitud de la onda se produce difracción, en este caso doble difracción. Este experimento fue realizado por Thomas Young en 1801, se conoce también como experimento de la doble rendija, y sus resultados constituyeron un espaldarazo a la teoría ondulatoria de la luz.

![[v-p60-1.png|450]]

- Una fuente luminosa emite luz que es dirigida hacia una primera rendija (A) donde se produce una primera difracción que pretende conseguir luz de una determinada longitud de onda y frecuencia.
- Después la luz, que podemos suponer originada en A, se dirige hacia una doble rendija, S<sub>1</sub> y S<sub>2</sub>, donde se vuelve a producir difracción. Las dos rendijas son idénticas por lo que se crean dos focos emisores del mismo tipo de onda.
- La luz que procede de S<sub>1</sub> interfiere con la que procede de S<sub>2</sub> (y viceversa). Si se coloca una placa fotográfica a una cierta distancia de la doble rendija se obtiene una imagen (diferente según la distancia de la placa fotográfica a la doble rendija) como la que aparece en la figura anterior (idealizada).
- Se observan bandas luminosas y bandas oscuras que corresponden con zonas veladas y no veladas de la placa fotográfica. Resulta curioso que la zona central (C) es donde más luz ha llegado aunque dicho punto no está frente a ninguna de las rendijas. La intensidad luminosa de las bandas va disminuyendo conforme nos alejamos de C.
- Podemos llamar aquí zonas de vientres a las zonas veladas y zona de nodos a las zonas no veladas. Las zonas de vientres son zonas de [[Interferencia constructiva|interferencia constructiva]]. Las zonas de nodos son zonas de interferencia destructiva.
- En la figura anterior P, x<sub>1</sub> y x<sub>2</sub> tienen el mismo significado que en la figura explicativa de «Idea principal».

### Aplicación del principio de superposición

El principio de superposición debe explicar la aparición de estos vientres y nodos. Supongamos que en el punto P, las ecuaciones de las dos ondas emitidas por los focos F1 y F2 (ver «Idea principal») son respectivamente

$$y_1(x_1,t)=A\operatorname{sen}(\omega t-kx_1)$$

$$y_2(x_2,t)=A\operatorname{sen}(\omega t-kx_2)$$

Para una mayor simplificación, se ha supuesto que las dos ondas que interfieren son iguales en amplitud, frecuencia angular (y, por tanto, frecuencia) y [[Número de onda|número de onda]] (y por tanto, longitud de onda). Además, ambas ondas no tienen fase inicial, es decir, en el instante inicial su fase es cero.

Según el principio de superposición, la onda resultante en el punto P tiene por función

$$y=y_1(x_1,t)+y_2(x_2,t)=A\left[\operatorname{sen}(\omega t-kx_1)+\operatorname{sen}(\omega t-kx_2)\right]$$

Ahora bien, teniendo en cuenta que $\operatorname{sen}a+\operatorname{sen}b=2\cdot\operatorname{sen}\dfrac{a+b}{2}\cdot\cos\dfrac{a-b}{2}$, entonces,

$$y=2A\cdot\operatorname{sen}\frac{(\omega t-kx_1)+(\omega t-kx_2)}{2}\cdot\cos\frac{(\omega t-kx_1)-(\omega t-kx_2)}{2}$$

$$y=2A\cdot\operatorname{sen}\frac{2\omega t-k(x_1+x_2)}{2}\cdot\cos\left[\frac{k(x_2-x_1)}{2}\right]$$

$$y=2A\cdot\cos\left[\frac{k(x_2-x_1)}{2}\right]\cdot\operatorname{sen}\left(\omega t-k\frac{x_1+x_2}{2}\right)$$

$$\boxed{y=A_r\cdot\operatorname{sen}\left(\omega t-k\frac{x_1+x_2}{2}\right)}$$

Donde

$$\boxed{A_r=2A\cdot\cos\left[\frac{k(x_2-x_1)}{2}\right]}$$

A<sub>r</sub> recibe el nombre de amplitud resultante. Es la amplitud de la nueva onda en el punto P. Como podemos ver esta amplitud no es constante y del análisis de los valores que pueda tomar nos llevará a conclusiones importantes.

Por otra parte, la ecuación final se puede considerar la ecuación de la onda resultante en el punto P.

### Análisis de la expresión de la amplitud resultante en el punto P

$$A_r=2A\cdot\cos\left[\frac{k(x_2-x_1)}{2}\right]$$

- En primer lugar mencionar una vez más que la expresión anterior se ha obtenido al sumar dos ondas coherentes sinusoidales con la misma amplitud, frecuencia y longitud de onda. Para el mismo tipo de ondas pero con una ecuación en función del coseno la amplitud resultante tendría la misma expresión. Se puede comprobar esta afirmación teniendo en cuenta que, en este caso, $\cos a+\cos b=2\cdot\cos\dfrac{a+b}{2}\cdot\cos\dfrac{a-b}{2}$.
- En segundo lugar definir la diferencia de fase, $\Delta\Phi$, entre dos ondas coherentes de misma longitud de onda y frecuencia, en un mismo punto en un instante dado como

$$\Delta\phi=(\omega t-kx_1)-(\omega t-kx_2)=k(x_2-x_1)$$

- El valor de la amplitud resultante, A<sub>r</sub>, pasa por los valores que pueda tomar el coseno de su expresión. Veremos los casos extremos.

#### Interferencia constructiva

Son puntos del medio donde la amplitud resultante es máxima (correspondería a zonas de vientres o zonas veladas en el experimento de Young). Para que A<sub>r</sub> sea máxima,

$$\cos\left[\frac{k(x_2-x_1)}{2}\right]=1,\ es\ decir,\ \frac{k(x_2-x_1)}{2}=n\,\pi,\ donde\ n=0,1,2,3,\ldots$$

Sustituyendo el valor del número de onda, k, operando y simplificando obtenemos

$$\boxed{x_2-x_1=n\lambda}$$

Que es la condición que cumplen todos los puntos del medio donde la amplitud es máxima (vientres).

¿Qué ocurre con la diferencia de fase de las dos ondas confluyentes en estos puntos?

$$\frac{k(x_2-x_1)}{2}=n\,\pi=\frac{\Delta\phi}{2},\ luego\ \Delta\phi=n\,2\pi$$

Es decir, las ondas llegan en concordancia de fase, como se muestra en la figura, donde dos ondas emitidas por los focos F<sub>1</sub> y F<sub>2</sub> confluyen en el punto P en concordancia de fase.

![[v-p62-1.png|300]]

#### Interferencia destructiva

Son puntos del medio donde la amplitud resultante es cero (correspondería a zonas de nodos o zonas no veladas en el experimento de Young). Para que A<sub>r</sub> sea nula,

$$\cos\left[\frac{k(x_2-x_1)}{2}\right]=0,\ es\ decir,\ \frac{k(x_2-x_1)}{2}=(2n+1)\frac{\pi}{2}$$

Donde n = 0, 1, 2, 3,...Sustituyendo el valor del número de onda, k, operando y simplificando obtenemos

$$\boxed{x_2-x_1=(2n+1)\frac{\lambda}{2}}$$

Que es la condición que cumplen todos los puntos del medio donde la amplitud es nula (nodos).

¿Qué ocurre con la diferencia de fase de las dos ondas confluyentes en estos puntos?

$$\frac{k(x_2-x_1)}{2}=(2n+1)\frac{\pi}{2}=\frac{\Delta\phi}{2},\ luego\ \Delta\phi=(2n+1)\pi$$

Es decir, las ondas llegan en oposición de fase, como se muestra en la figura, donde dos ondas emitidas por los focos F<sub>1</sub> y F<sub>2</sub> confluyen en el punto P en oposición de fase.

![[v-p63-1.png|300]]

Los dos casos analizados están muy idealizados. Si la interferencia se da entre ondas de la misma frecuencia pero distinta amplitud las condiciones de interferencia constructiva o destructiva son las mimas pero en la destructiva la amplitud no llega a ser cero en ningún punto.

### Cuatro problemas resueltos

#### Problema: Dos ondas sonoras que interfieren en un punto

> [!question] Enunciado
> Dos ondas sonoras de ecuación $y=1{,}2\cos2\pi(170\,t-0{,}5\,x)$ Pa, proceden de dos focos coherentes e interfieren en un punto P que dista 20 m de un foco y 25 m de otro foco. Determina la perturbación que originan en el punto P cada uno de estos focos, en el instante t = 1 s. Calcula la diferencia de fase de las dos ondas al llegar al punto considerado y determina la amplitud de la perturbación total en el citado punto.

Datos:

- $y=1{,}2\cos(170\,t-0{,}5\,x)$ Pa, quiere decir que se trata de la ecuación de una onda de presión, es decir, y representa la variación de la presión en torno a un valor central.
- x<sub>1</sub> = 20 m
- x<sub>2</sub> = 25 m
- t = 1 s

La perturbación que origina cada onda generada por cada uno de los focos en el instante pedido es,

$$y_1(20,1)=1{,}2\cos2\pi(170\cdot1-0{,}5\cdot20)=1{,}2\cdot\cos(2\pi\cdot160)=1{,}2\ Pa$$

$$y_2(25,1)=1{,}2\cos2\pi(170\cdot1-0{,}5\cdot25)=1{,}2\cdot\cos(2\pi\cdot157{,}5)=-1{,}2\ Pa$$

Por el resultado obtenido se puede ver que las dos ondas llegan en oposición de fase. Podemos comprobarlo calculando la diferencia de fase de las dos ondas, que es lo que se pide.

$$\Delta\phi=2\pi(170\cdot1-0{,}5\cdot20)-2\pi(170\cdot1-0{,}5\cdot25)=2\pi\cdot(160-157{,}5)=5\pi\ rad$$

$$5\pi=2\cdot2\pi+\pi$$

Las ondas llegan en oposición de fase.

Para conocer la amplitud de la onda generada en el punto P debemos aplicar el principio de superposición. La onda generada en el punto P tendrá por ecuación,

$$y_t=y_1(20,1)+y_2(25,1)=0$$

Es decir, la interferencia en el punto P es destructiva. Esto también se pude comprobar al comparar la diferencia de recorridos de las dos ondas con la longitud de las mismas. Primero calculamos la longitud de onda,

$$\frac{1}{\lambda}=0{,}5,\qquad\lambda=2\ m$$

Si utilizamos la condición de [[Interferencia destructiva|interferencia destructiva]] para las distancias dadas,

$$x_2-x_1=(2n+1)\frac{\lambda}{2}$$

$$25-20=(2n+1)\frac{2}{2}$$

$$5=(2n+1);\qquad4=2n;\qquad n=2$$

Valor que indica que la diferencia entre las distancias de los dos focos es un número impar de veces (5) la semi-longitud de onda.

#### Problema: Dos ondas que se anulan en un punto

> [!question] Enunciado
> Dos ondas $y_1=0{,}3\cos(200\,t-0{,}050\,x_1)$ e $y_2=0{,}3\cos(200\,t-0{,}050\,x_2)$ se propagan por el mismo medio. Si las ondas se anulan en un punto distante 10 m del centro emisor de la primera onda, calcula el valor más pequeño de la distancia a la que se puede encontrar el segundo foco.

Datos

- $y_1=0{,}3\cos(200\,t-0{,}050\,x_1)$
- $y_2=0{,}3\cos(200\,t-0{,}050\,x_2)$
- x<sub>1</sub> = 10 m

La condición de interferencia destructiva (ondas que se anulan) es

$$x_2-x_1=(2n+1)\frac{\lambda}{2}$$

La longitud de estas ondas se puede determinar a partir del número de onda que viene dado en las expresiones de las funciones de onda,

$$k=0{,}050=\frac{2\pi}{\lambda};\qquad\lambda=\frac{2\pi}{0{,}050}=126\ m$$

Si utilizamos este valor en la condición de interferencia destructiva, y sustituimos n por 0 con objeto de encontrar el punto más cercano, podemos saber la posición del segundo foco,

$$x_2-10=(2\cdot0+1)\frac{126}{2}$$

$$x_2=63+10=73\ m$$

#### Problema: Dos ondas transversales desfasadas 30º

> [!question] Enunciado
> Dos ondas transversales polarizadas con el mismo plano de polarización se propagan por un medio, tienen la misma frecuencia (100 Hz), longitud de onda (82 m) y amplitud (0,02 m), pero están desfasadas en 30º. Calcular: a) la amplitud de la onda resultante y su ecuación de onda para los puntos equidistantes a los dos focos emisores; b) la velocidad máxima de un punto de la cuerda.

Datos

- f = 100 Hz, por tanto, $\omega=2\pi f=200\pi$ rad/s
- $\lambda$ = 82 m, por tanto, $k=2\pi/\lambda=\pi/41$ m<sup>-1</sup>
- A = 0,02 m
- Desfase entre las dos ondas: 30º = $\pi/6$

a) Empezaremos por las ecuaciones de las ondas. Las escribiremos en función del seno al no dar datos el problema de que no se pueda hacer.

$$onda\ 1\rightarrow y_1(x,t)=0{,}02\operatorname{sen}\left[200\pi\,t-\frac{\pi x}{41}\right]$$

$$onda\ 2\rightarrow y_2(x,t)=0{,}02\operatorname{sen}\left[200\pi\,t-\frac{\pi x}{41}+\frac{\pi}{6}\right]$$

Cuando estas dos ondas interfieren en un punto cualquiera, supuesto equidistante de los dos focos emisores, la onda resultante tiene por función, según el principio de superposición,

$$\begin{aligned}y=y_1+y_2&=2\cdot0{,}02\cdot\cos\left[\frac{\left(200\pi t-\frac{\pi x}{41}\right)-\left(200\pi t-\frac{\pi x}{41}+\frac{\pi}{6}\right)}{2}\right]\\&\qquad\cdot\operatorname{sen}\left[\frac{\left(200\pi t-\frac{\pi x}{41}\right)+\left(200\pi t-\frac{\pi x}{41}+\frac{\pi}{6}\right)}{2}\right]\end{aligned}$$

$$y=0{,}04\cdot\cos\left(-\frac{\pi}{12}\right)\cdot\operatorname{sen}\left[\frac{2\left(200\pi t-\frac{\pi x}{41}+\frac{\pi}{12}\right)}{2}\right]$$

$$y=0{,}039\cdot\operatorname{sen}\left[200\pi t-\frac{\pi x}{41}+\frac{\pi}{12}\right]$$

Que es la ecuación de la onda resultante para los puntos equidistantes de ambos focos. Su amplitud 0,039 m.

b) La velocidad de vibración de estos puntos será:

$$v=\frac{dy}{dt}=0{,}039\cdot200\pi\cdot\cos\left[200\pi t-\frac{\pi x}{41}+\frac{\pi}{12}\right]$$

Que será máxima si el coseno vale ±1. En estos casos,

$$v_{máx.}=\pm0{,}039\cdot200\pi=\pm24{,}5\ m/s$$

#### Problema: Cubeta de ondas con dos punzones

> [!question] Enunciado
> Al oscilador de una cubeta de ondas se le acopla un accesorio que consta de dos punzones separados por una distancia de 4 cm. Al incidir sobre la superficie del agua generan ondas coherentes con una frecuencia de 24 Hz, que se propagan con una velocidad de 12 cm/s. Determina el tipo de perturbación que existirá en los siguientes puntos: A que dista 10 cm de un foco y 12 del otro; B que dista 10 cm de un foco y 8,5 del otro; C que dista 8 cm de un foco y 9,75 cm del otro; D que dista 8 cm de un foco y 9,15 del otro.

Datos

- Distancia entre focos: 4 cm
- f = 24 Hz
- v = 12 cm/s
- Punto A: x<sub>1</sub> = 10 cm, x<sub>2</sub> = 12 cm; Punto B: x<sub>1</sub> = 10 cm, x<sub>2</sub> = 8,5 cm; Punto C: x<sub>1</sub> = 8 cm, x<sub>2</sub> = 9,75 cm; Punto D: x<sub>1</sub> = 8 cm, x<sub>2</sub> = 9,25 cm

En este problema es más cómodo trabajar con las distancias en centímetros. Calcularemos primero la longitud de onda de las ondas generadas (ondas coherentes que tienen la misma longitud de onda),

$$\lambda=\frac{v}{f}=\frac{12}{24}=0{,}5\ cm$$

Punto A.

Probaremos con la condición de interferencia constructiva,

$$x_2-x_1=n\lambda\qquad(n=1,2,3,\ldots)$$

$$12-10=2\ cm$$

$$2=n\cdot0{,}5\qquad n=4$$

Que es un número entero de longitudes de onda. Por tanto, las dos ondas llegan al punto A en fase y la interferencia es constructiva.

Punto B.

La diferencia entre las distancias de los focos al punto B es

$$x_2-x_1=10-8{,}5=1{,}5\ cm$$

$$1{,}5=n\cdot0{,}5\qquad n=3$$

Que es un número entero de longitudes de onda. Por tanto, las dos ondas llegan al punto B en fase y la interferencia es constructiva.

Punto C.

La diferencia entre las distancias de los focos al punto C es

$$x_2-x_1=9{,}75-8=1{,}75\ cm$$

Si utilizamos la condición de interferencia constructiva vemos que no es posible pues n no da un número entero,

$$1{,}75=n\cdot0{,}5\qquad n=3{,}5$$

Probamos entonces con la condición de interferencia destructiva

$$x_2-x_1=(2n+1)\frac{\lambda}{2}\qquad(n=0,1,2,3,\ldots)$$

$$1{,}75=(2n+1)\frac{0{,}5}{2}\qquad(2n+1)=7$$

Qué es un número impar de semilongitudes de onda. Por tanto, las dos ondas llegan al punto C en oposición de fase y la interferencia es destructiva.

Punto D.

La diferencia entre las distancias de los focos al punto D es

$$x_2-x_1=9{,}15-8=1{,}15\ cm$$

Se puede comprobar que esta diferencia entre distancias no cumple ni la condición de interferencia constructiva (n = 2,3) ni la condición de interferencia destructiva (n = 4,6). Se trata de un punto entre dos con interferencia constructiva y destructiva. Se podría calcular la diferencia de fase entre las dos ondas al llegar a este punto:

$$\Delta\phi=(\omega t-kx_1)-(\omega t-kx_2)=k(x_2-x_1)$$

$$\Delta\phi=\frac{2\pi}{0{,}5}(1{,}15)=4{,}6\pi\ rad$$

## Ejercicios PAU

**Cuestiones:** [[Ejercicios - Superposición de ondas e interferencias#V-30|V-30]]

**Problemas:** [[Ejercicios - Superposición de ondas e interferencias#V-24|V-24]] · [[Ejercicios - Superposición de ondas e interferencias#V-36|V-36]] · [[Ejercicios - Superposición de ondas e interferencias#V-61|V-61]] · [[Ejercicios - Superposición de ondas e interferencias#V-67|V-67]]
