[[Índice - Vibraciones y ondas|← Vibraciones y ondas]]

## 4) Ecuación de una onda

### Función de onda

La ecuación de una onda es una función matemática de dos variables,

$$y=f(x,t)$$

- Se trata de una función armónica que contiene una función seno o una función coseno. En estos apuntes se trabaja fundamentalmente con ecuaciones de onda expresadas con una función seno.
- La ecuación de una onda también se suele llamar [[Función de onda|función de onda]].
- La dependencia de dos variables de la función de onda permite, por ejemplo,
    - Conocer el estado vibración de todas las partículas del medio en un instante determinado.
    - Conocer el estado de vibración de una partícula concreta del medio en función del tiempo. Es decir, la ecuación del [[Ecuación del m.a.s.|m.a.s.]] de esa partícula concreta.

### Deducción de la ecuación de una onda

#### Punto de partida

Supongamos una onda transversal que viaja sobre una cuerda estirada. El movimiento es hacia la derecha y se produce con una velocidad v (el sentido del movimiento es importante).

![[v-p35-1.png|300]]

En la figura adjunta se muestra la situación en el instante inicial (t = 0). La partícula situada en x = 0, el foco emisor, se encuentra en el estado de vibración y = 0.

En realidad la partícula x = 0 puede empezar su vibración en cualquier punto situado entre +A y –A, siendo A la amplitud de vibración del foco emisor y la amplitud del movimiento ondulatorio que se generará.

#### Situación cuando ha pasado un tiempo cualquiera t

![[v-p35-2.png|300]]

El la figura el foco emisor se encuentra en y = 0, mientras que el punto P de la cuerda, localizado en x, se encuentra en un estado de vibración y.

El punto P hace lo mismo que el foco emisor pero con un cierto retraso, el tiempo necesario para que la onda llegue desde el origen hasta dicho punto. Como la onda tiene un movimiento uniforme,

$$v=\frac{x}{t_r};\qquad t_r=\frac{x}{v}$$

Donde t<sub>r</sub> es el tiempo de retraso entre el foco emisor y el punto P.

La ecuación del m.a.s. del foco emisor (x =0) se puede escribir como

$$y(0,t)=A\operatorname{sen}(\omega t+\varphi)$$

En el ejemplo concreto representado en el punto de partida anterior $\varphi=0$. En efecto, en el instante inicial, t = 0,

$$y(0,0)=A\operatorname{sen}(\omega\cdot0+\varphi)=0$$

$$0=\operatorname{sen}(\varphi);\qquad\varphi=0$$

No obstante, el caso más general es considerar que existe una fase inicial.

La partícula situada a una distancia x del foco emisor empezará a moverse con un retrato, y su estado de vibración será en función de su tiempo t'

$$y(x,t')=A\operatorname{sen}(\omega t'+\varphi)$$

Ahora bien, sabemos que esta partícula vibra exactamente igual que el foco emisor solo que con un retraso en el tiempo, es decir,

$$t'=t-t_r=t-\frac{x}{v}$$

Por tanto, en función del tiempo medido desde el foco emisor,

$$y(x,t)=A\operatorname{sen}\left(\omega\left[t-\frac{x}{v}\right]+\varphi\right)$$

Transformemos la expresión anterior. Si $\omega=2\pi f=\dfrac{2\pi}{T}$

$$y(x,t)=A\operatorname{sen}\left(\frac{2\pi}{T}\left[t-\frac{x}{v}\right]+\varphi\right)$$

$$y(x,t)=A\operatorname{sen}\left(2\pi\left[\frac{t}{T}-\frac{x}{Tv}\right]+\varphi\right)=A\operatorname{sen}\left(2\pi\left[\frac{t}{T}-\frac{x}{\dfrac{v}{f}}\right]+\varphi\right)$$

$$\boxed{y(x,t)=A\operatorname{sen}\left(2\pi\left[\frac{t}{T}-\frac{x}{\lambda}\right]+\varphi\right)}\qquad(1)$$

$$y(x,t)=A\operatorname{sen}\left(\left[\frac{2\pi t}{T}-\frac{2\pi x}{\lambda}\right]+\varphi\right)$$

$$\boxed{y(x,t)=A\operatorname{sen}(\omega\,t-k\,x+\varphi)}\qquad(2)$$

Las expresiones (1) y (2) son dos maneras de expresar la ecuación de una onda armónica sinusoidal que se desplaza de izquierda a derecha.

#### Onda que se desplaza de derecha a izquierda

Si la onda se desplazara de derecha a izquierda la exposición sería la misma solo que cambiando la palabra "retraso" por "adelanto". Así, el resultado sería:

$$\boxed{y(x,t)=A\operatorname{sen}\left(2\pi\left[\frac{t}{T}+\frac{x}{\lambda}\right]+\varphi\right)}\qquad(3)$$

$$\boxed{y(x,t)=A\operatorname{sen}(\omega\,t+k\,x+\varphi)}\qquad(4)$$

Las expresiones (3) y (4) son dos maneras de expresar la ecuación de una onda armónica sinusoidal que se desplaza de derecha a izquierda.

### Consideraciones a tener en cuenta

a) La ecuación de onda permite calcular la elongación o estado de vibración de cualquier punto del medio y en cualquier instante.

b) Si en la ecuación se fija el valor de x, nos estamos fijando en una partícula concreta del medio y la función de onda nos dará cómo varía la elongación de esa partícula en función del tiempo. Es la ecuación del m.a.s. de dicha partícula.

- Ejemplo 1. Para el foco emisor, x = 0,

$$y(0,t)=A\operatorname{sen}(\omega\,t+\varphi)$$

donde $\varphi$ es la fase inicial del m.a.s. de la partícula x = 0.

- Ejemplo 2. Para la partícula situada en x = a,

$$y(a,t)=A\operatorname{sen}(\omega\,t+k\,a+\varphi)=y(a,t)=A\operatorname{sen}(\omega\,t+\xi)$$

donde $\xi=k\,a+\varphi$ es la fase inicial del m.a.s. de la partícula x = a.

c) Si en la función de onda se considera un instante concreto, es decir, se fija el tiempo, obtenemos el estado de vibración de todas las partículas del medio en dicho instante. Obtenemos así la "forma de la onda" que sería como si se tomara una foto instantánea de la onda en un momento concreto.

- Ejemplo 1. Para el instante inicial, t = 0,

$$y(x,0)=A\operatorname{sen}(k\,x+\varphi)$$

- Ejemplo 2. Para el instante t = a,

$$y(x,a)=A\operatorname{sen}(\omega\,a+k\,x+\varphi)=y(x,a)=A\operatorname{sen}(k\,x+\xi)$$

donde $\xi=\omega\,a+\varphi$ es un valor constante. La representación de esta función puede ser

![[v-p37-1.png|300]]

d) No se debe confundir la velocidad de propagación de la onda, v, con la llamada velocidad de fase, que representa la velocidad de vibración de las partículas y que en el caso de las ondas transversales también se suele llamar velocidad transversal.

- Velocidad de propagación, velocidad de la onda, velocidad de fase

$$v=\lambda\,f$$

- Velocidad de vibración,

$$v=\frac{dy}{dt}=A\,\omega\cos(\omega\,t+k\,x+\varphi)$$

Además, podemos calcular la velocidad de vibración máxima o velocidad máxima de fase,

$$v_{max}=\pm A\,\omega$$

e) Al término $(\omega\,t+k\,x+\varphi)$ se le denomina fase.

f) La función de onda también puede expresarse en función del coseno.

Si $\operatorname{sen}\alpha=\cos\left(\alpha-\dfrac{\pi}{2}\right)$

$$y(x,t)=A\operatorname{sen}\left(2\pi\left[\frac{t}{T}+\frac{x}{\lambda}\right]+\varphi\right)=A\cos\left(2\pi\left[\frac{t}{T}-\frac{x}{\lambda}\right]+\varphi-\frac{\pi}{2}\right)$$

$$y(x,t)=A\operatorname{sen}(\omega\,t-k\,x+\varphi)=A\cos\left(\omega\,t-k\,x+\varphi-\frac{\pi}{2}\right)$$

Estas son las ecuaciones de una onda armónica cosenoidal que se desplaza de izquierda a derecha, así como su relación con la misma onda pero sinusoidal.

### 4 Problemas resueltos

#### Problema: Onda armónica de 8 cm de amplitud

> [!question] Enunciado
> Una onda armónica que viaja en el sentido positivo del eje OX tiene una amplitud de 8 cm, una longitud de onda de 20 cm y una frecuencia de 8,0 Hz. El desplazamiento transversal en x = 0 para t = 0 es cero. Calcula: a) el número de onda; b) el periodo y la frecuencia angular; c) la velocidad de la onda; d) la ecuación de la onda.

Datos:

- Sentido positivo eje OX
- A = 8 cm = 0,08 m
- $\lambda$ = 20 cm = 0,2 m
- f = 8,0 Hz
- y(0,0) = 0

a) El número de onda, k, es el número de longitudes de onda que hay en una distancia igual a $2\pi$.

$$k=\frac{2\pi}{\lambda}=\frac{2\pi}{0{,}2}=10\,\pi\ m^{-1}$$

b) El periodo es la inversa de la frecuencia,

$$T=\frac{1}{f}=\frac{1}{8{,}0}=0{,}125\ s$$

En cuando a la frecuencia angular,

$$\omega=2\pi f=2\pi\cdot8{,}0=16\pi\ rad\cdot s^{-1}$$

c) La velocidad de la onda es

$$v=\lambda\,f=0{,}2\cdot8{,}0=1{,}6\ m\cdot s^{-1}$$

d) La ecuación general de una onda que se mueve de derecha a izquierda la podemos escribir como,

$$y(x,t)=A\operatorname{sen}(\omega\,t-k\,x+\varphi)$$

De esta ecuación se conoce todo excepto la fase inicial o constante de fase. Para conocerla debemos saber dónde se encuentra un punto del medio en un instante determinado. Según los datos aportados por el problema,

$$y(0,0)=A\operatorname{sen}(\omega\cdot0-k\cdot0+\varphi)=0$$

$$\operatorname{sen}\varphi=0$$

$$\varphi=\operatorname{arcosen}0=0$$

Por tanto, la ecuación de la onda será:

$$y(x,t)=0{,}08\operatorname{sen}(16\pi\,t-10\pi\,x)$$

Esta ecuación también se puede poner en función del coseno [$\operatorname{sen}\alpha=\cos(\alpha-\pi/2)$]

$$y(x,t)=0{,}08\cos\left(16\pi\,t-10\pi\,x-\frac{\pi}{2}\right)$$

#### Problema: Onda transversal en una cuerda con coseno

> [!question] Enunciado
> Una onda transversal se propaga por una cuerda según la ecuación $y(x,t)=0{,}40\cos(100\,t-0{,}5\,x)$ en unidades del S.I. Calcula: a) la longitud de onda; b) la velocidad de propagación de la onda; c) el estado de vibración de una partícula situada a x = 20 cm en el instante 0,500 s; d) La velocidad transversal de la partícula anterior; e) Representa gráficamente la variación de la elongación de la partícula anterior en función del tiempo; f) Representa gráficamente la forma que adopta la onda cuando transcurrido medio periodo.

Datos:

$$y(x,t)=0{,}40\cos(100\,t-0{,}5\,x)$$

Se trata de una onda armónica cosenoidal que se desplaza en el sentido positivo del eje OX. La ecuación general de este tipo de ondas es

$$y(x,t)=A\cos(\omega\,t-k\,x+\varphi)$$

a) Comparando la ecuación general con la ecuación dada, tenemos que

$$k=\frac{2\pi}{\lambda}=0{,}5\ m^{-1}$$

Por tanto,

$$\lambda=\frac{2\pi}{0{,}5}=4\pi\ m$$

b) Seguimos el mismo procedimiento que en el apartado anterior. La frecuencia angular nos permitirá determinar la frecuencia de vibración de las partículas del medio,

$$\omega=100\ rad/s=2\pi f;\qquad f=\frac{100}{2\pi}=\frac{50}{\pi}\ Hz$$

La velocidad de propagación de la onda es

$$v=\lambda\,f=4\pi\,\frac{50}{\pi}=200\ m/s$$

c) Sustituyendo la posición de la partícula y el instante concreto, determinamos su estado de vibración,

$$y(0{,}2;0{,}5)=0{,}40\cos(100\cdot0{,}5-0{,}5\cdot0{,}2)=0{,}4\cos(50-0{,}1)=0{,}4\cos(49{,}9)=0{,}37\ m$$

d) La velocidad transversal de las partículas, velocidad de vibración, del medio se obtiene derivando la ecuación de onda respecto del tiempo,

$$v=\frac{dy}{dt}=-0{,}40\cdot100\operatorname{sen}(100\,t-0{,}5x)=-40\operatorname{sen}(100t-0{,}5x)$$

La partícula del apartado c) tendrá una velocidad,

$$v(0{,}2;0{,}5)=-40\operatorname{sen}(100\cdot0{,}5-0{,}5\cdot0{,}2)=-40\operatorname{sen}(49{,}9)=14{,}3\ m/s$$

e) La ecuación del m.a.s. de la partícula situada a 20 cm del foco emisor es,

$$y(0{,}2,t)=0{,}40\cos(100\,t-0{,}5\cdot0{,}2)=0{,}40\cos(100\,t-0{,}1)$$

La representación gráfica de esta función coseno se puede hacer de forma aproximada encontrado los puntos de máxima elongación y los puntos de elongación cero, además de la elongación inicial. Averiguamos pues los instantes en los que la elongación de la partícula es máxima o cero. Podemos rellenar la siguiente tabla:

| Fase (rad) $(100\,t-0{,}1)$ | $\cos(100\,t-0{,}1)$ | t (s) | y (m) |
|---|---|---|---|
| - 0,1 | 0,995 ≅ 1 | 0 | 0,40 |
| 0 | 1 | 0,001 ≅ 0 | 0,40 |
| π/2 | 0 | 0,017 | 0 |
| π | -1 | 0,032 | -0,40 |
| 3π/2 | 0 | 0,048 | 0 |
| 2π | 1 | 0,064 | 0,40 |

La partícula vibrante está muy cerca del foco emisor, por lo que su desfase es despreciable,

![[v-p40-1.png|350]]

f) El periodo del movimiento ondulatorio es

$$T=\frac{1}{f}=\frac{\pi}{50}\ s$$

La ecuación que representa la forma de la onda al cabo de medio periodo, es decir, el estado de vibración de las partículas del medio cuando ha pasado un tiempo igual a T/2, es,

$$y(x,T/2)=0{,}40\cos\left(100\cdot\frac{\pi}{100}-0{,}5\,x\right)=0{,}40\cos(\pi-0{,}5\,x)$$

Procedemos igual que en el apartado anterior, empezando por el foco emisor,

| Fase (rad) $\pi-0{,}5\,x$ | $\cos(\pi-0{,}5\,x)$ | x (m) | y (m) |
|---|---|---|---|
| π | -1 | 0 | -0,40 |
| 0,5π | 0 | π | 0 |
| 0 | 1 | 2π | 0,40 |
| -0,5π | 0 | 3π | 0 |
| -π | 0 | 4π | -0,40 |

![[v-p40-2.png|400]]

#### Problema: Onda transversal de derecha a izquierda

> [!question] Enunciado
> Una onda transversal sinusoidal, que se propaga de derecha a izquierda, tiene una longitud de onda de 20 m, una amplitud de 4 m y una velocidad de propagación de 200 m/s. Si el foco emisor de ondas tiene una elongación máxima cuando t = 0, calcula: a) La ecuación de onda; b) la velocidad transversal máxima de un punto del medio; c) la función que da la forma de la onda a los 10 s; d) la diferencia de fase entre dos puntos que distan 10 m en un instante dado

Datos:

- Desplazamiento hacia valores negativos en el eje OX.
- $\lambda$ = 20 m
- A = 4 m
- v = 200 m/s
- y(0,0) = A

a) La ecuación general de una onda sinusoidal que se mueve de derecha a izquierda la podemos escribir como,

$$y(x,t)=A\operatorname{sen}(\omega\,t+k\,x+\varphi)$$

Para poder escribir la ecuación de la onda debemos determinar primero el número de onda, k, y la frecuencia angular, $\omega$. El número de onda es,

$$k=\frac{2\pi}{\lambda}=\frac{2\pi}{20}=0{,}1\,\pi\ m^{-1}$$

Para determinar la frecuencia angular utilizamos el dato de la velocidad de la onda,

$$v=\lambda\,f;\qquad f=\frac{v}{\lambda};\qquad\omega=2\pi f=2\pi\frac{v}{\lambda}=2\pi\frac{200}{20}=20\pi\ rad/s$$

Para conocer la fase inicial debemos saber dónde se encuentra un punto del medio en un instante determinado. Según los datos aportados por el problema,

$$y(0,0)=A=A\operatorname{sen}(\omega\cdot0+k\cdot0+\varphi)=0$$

$$\operatorname{sen}\varphi=1$$

$$\varphi=\operatorname{arcosen}1=\frac{\pi}{2}$$

En definitiva,

$$y(x,t)=4\operatorname{sen}(20\pi\,t+0{,}1\pi\,x+0{,}5\pi)$$

b) La velocidad transversal de un punto del medio será:

$$v=\frac{dy}{dt}=y(x,t)=4\cdot20\pi\cos(20\pi\,t+0{,}1\pi\,x+0{,}5\pi)$$

Esta velocidad es máxima cuando el coseno vale ±1. Entonces,

$$v_{max}=\pm A\omega=\pm4\cdot20\pi=80\pi\ m/s$$

c) La función de onda a los 10 segundos es,

$$y(x,10)=4\operatorname{sen}(20\pi\cdot10+0{,}1\pi\,x+0{,}5\pi)$$

$$y(x,10)=4\operatorname{sen}(0{,}1\pi\,x+200{,}5\pi)$$

d) Llamaremos $\delta$ a la diferencia de fase (en radianes) entre dos puntos o instantes, su expresión general será:

$$\delta=(\omega\,t_2+k\,x_2+\varphi)-(\omega\,t_1+k\,x_1+\varphi)$$

$$\delta=(\omega\,t_2+k\,x_2)-(\omega\,t_1+k\,x_1)$$

$$\delta=(\omega\,t_2-\omega\,t_1)+(k\,x_2-k\,x_1)=\omega(t_2-t_1)+k(x_2-x_1)$$

En este caso se pide la diferencia de fase entre dos puntos que distan 10 m en un mismo instante, es decir:

$$t_2=t_1$$

$$x_2-x_1=10\ m$$

Con estos datos,

$$\delta=k(x_2-x_1)=0{,}1\pi\cdot10=\pi\ rad$$

#### Problema: Puntos en fase y en oposición de fase

> [!question] Enunciado
> La ecuación de una onda es, $y(x,t)=25\operatorname{sen}(0{,}40\,t-3{,}14\,x)$ expresada en unidades del S.I. Calcula: a) Los puntos que están en fase y en oposición de fase; b) ¿Qué tiempo debe transcurrir para que un punto situado a 5,0 m del foco tenga velocidad máxima.

Datos:

$$y(x,t)=25\operatorname{sen}(0{,}40\,t+3{,}14\,x)$$

Un poco de teoría antes de empezar,

Dos puntos de un medio transmisor de una onda vibran en fase (también en concordancia de fase) cuando la distancia entre ellos es igual a una [[Longitud de onda|longitud de onda]]. En efecto, la diferencia de fase entre dos puntos es (véase último apartado del problema anterior),

$$\delta=\omega(t_2-t_1)+k(x_2-x_1)$$

estos dos puntos vibran en fase en un instante dado ($t_1=t_2$) si $\delta=2\pi$. Por tanto

$$\delta=2\pi=k(x_2-x_1)$$

$$2\pi=\frac{2\pi}{\lambda}(x_2-x_1)\ \rightarrow\ (x_2-x_1)=\lambda$$

![[v-p42-1.png|350]]

En la figura adjunta se puede observar lo que se acaba de deducir. Por otra parte, en la figura también se observa que todos los puntos que vibran en fase con un punto inicial considerado están sucesivamente a una distancia igual a

$$(x_2-x_1)=n\,\lambda\qquad donde\ n=1,\,2,\,3,\,4,\ldots.$$

Dos puntos de un medio transmisor de una onda están en oposición de fase cuando la distancia entre ellos es igual a media longitud de onda. En efecto, la diferencia de fase entre dos puntos es

$$\delta=\omega(t_2-t_1)+k(x_2-x_1)$$

estos dos puntos están en oposición de fase en un instante dado ($t_1=t_2$) si $\delta=\pi$. Por tanto

$$\delta=\pi=k(x_2-x_1)$$

$$\pi=\frac{2\pi}{\lambda}(x_2-x_1)\ \rightarrow\ (x_2-x_1)=\frac{\lambda}{2}$$

![[v-p42-2.png|350]]

En la figura adjunta se puede observar lo que se acaba de deducir. Por otra parte, en la figura también se observa que para un punto x, el primer punto que está en oposición de fase (x<sub>1</sub>) está a una distancia igual a $\lambda/2$, el siguiente punto (x<sub>2</sub>) que está en oposición de fase con el primero está a una distancia igual a $3\lambda/2$,.... Podemos pues establecer una expresión que determine los puntos que están en oposición de fase a partir de un punto concreto,

$$(x_2-x_1)=(2n-1)\frac{\lambda}{2}\qquad donde\ n=1,\,2,\,3,\,4,\ldots.$$

a) Empezaremos por determinar la longitud de onda. A partir de la ecuación de onda,

$$k=3{,}14=\pi=\frac{2\pi}{\lambda}\ \rightarrow\ \lambda=2\ m$$

Los puntos que se encuentran en fase cumplen que,

$$(x_2-x_1)=n\,\lambda\qquad donde\ n=1,\,2,\,3,\,4,\ldots.$$

es decir, se encuentran en fase aquellos puntos situados a 2n metros (2, 4, 6, 8,....)

Los puntos que se encuentran en oposición de fase cumplen que,

$$(x_2-x_1)=(2n-1)\frac{\lambda}{2}\qquad donde\ n=1,\,2,\,3,\,4,\ldots.$$

es decir, se encuentran en oposición de fase aquellos puntos situados a 2n-1 metros (1, 3, 5, 7,...)

b) La velocidad de un punto del medio (velocidad transversal) es, para este movimiento ondulatorio,

$$v=\frac{dy}{dt}=y(x,t)=25\cdot0{,}4\cos(0{,}4\,t-3{,}14\,x)=10\cdot\cos(0{,}4\,t-3{,}14\,x)$$

Esta velocidad es máxima si el coseno es ±1. Debemos poner esta condición para el punto situado a 5,0 metros del foco emisor como demanda el problema,

$$\cos(0{,}4\,t-3{,}14\cdot5{,}0)=\pm1$$

Esto ocurre si,

$$0{,}4\,t-3{,}14\cdot5{,}0=0;\qquad t=\frac{3{,}14\cdot5{,}0}{0{,}4}=39{,}3\ s$$

Pero también cuando

$$0{,}4\,t-3{,}14\cdot5{,}0=3{,}14;\qquad t=\frac{3{,}14+3{,}14\cdot5{,}0}{0{,}4}=47{,}1\ s$$

De estas dos soluciones vemos que tienen que ocurre antes la primera, la respuesta es 39,3 s.

## Ejercicios PAU

**Cuestiones:** [[Ejercicios - Ecuación de una onda#V-18|V-18]] · [[Ejercicios - Ecuación de una onda#V-20|V-20]] · [[Ejercicios - Ecuación de una onda#V-32|V-32]] · [[Ejercicios - Ecuación de una onda#V-45|V-45]] · [[Ejercicios - Ecuación de una onda#V-48|V-48]] · [[Ejercicios - Ecuación de una onda#V-49|V-49]] · [[Ejercicios - Ecuación de una onda#V-56|V-56]] · [[Ejercicios - Ecuación de una onda#V-58|V-58]] · [[Ejercicios - Ecuación de una onda#V-62|V-62]] · [[Ejercicios - Ecuación de una onda#V-71|V-71]] · [[Ejercicios - Ecuación de una onda#V-100|V-100]] · [[Ejercicios - Ecuación de una onda#V-104|V-104]]

**Problemas:** [[Ejercicios - Ecuación de una onda#V-1|V-1]] · [[Ejercicios - Ecuación de una onda#V-11|V-11]] · [[Ejercicios - Ecuación de una onda#V-23|V-23]] · [[Ejercicios - Ecuación de una onda#V-25|V-25]] · [[Ejercicios - Ecuación de una onda#V-28|V-28]] · [[Ejercicios - Ecuación de una onda#V-35|V-35]] · [[Ejercicios - Ecuación de una onda#V-50|V-50]] · [[Ejercicios - Ecuación de una onda#V-54|V-54]] · [[Ejercicios - Ecuación de una onda#V-73|V-73]] · [[Ejercicios - Ecuación de una onda#V-75|V-75]] · [[Ejercicios - Ecuación de una onda#V-78|V-78]] · [[Ejercicios - Ecuación de una onda#V-83|V-83]] · [[Ejercicios - Ecuación de una onda#V-87|V-87]] · [[Ejercicios - Ecuación de una onda#V-89|V-89]] · [[Ejercicios - Ecuación de una onda#V-91|V-91]] · [[Ejercicios - Ecuación de una onda#V-95|V-95]] · [[Ejercicios - Ecuación de una onda#V-99|V-99]] · [[Ejercicios - Ecuación de una onda#V-103|V-103]]

**También relacionados:** [[Ejercicios - Movimiento ondulatorio, clases y magnitudes de las ondas#V-27|V-27]] · [[Ejercicios - Movimiento ondulatorio, clases y magnitudes de las ondas#V-29|V-29]] · [[Ejercicios - Movimiento ondulatorio, clases y magnitudes de las ondas#V-31|V-31]] · [[Ejercicios - Movimiento ondulatorio, clases y magnitudes de las ondas#V-41|V-41]] · [[Ejercicios - Superposición de ondas e interferencias#V-67|V-67]] · [[Ejercicios - Movimiento ondulatorio, clases y magnitudes de las ondas#V-84|V-84]] · [[Ejercicios - Movimiento ondulatorio, clases y magnitudes de las ondas#V-92|V-92]] · [[Ejercicios - Movimiento ondulatorio, clases y magnitudes de las ondas#V-94|V-94]]
