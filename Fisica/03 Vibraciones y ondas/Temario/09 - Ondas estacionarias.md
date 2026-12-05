[[Índice - Vibraciones y ondas|← Vibraciones y ondas]]

## 6) Superposición de ondas: ondas estacionarias

### ¿Qué son? ¿cuándo se producen?

> *Las ondas estacionarias se producen por interferencia de dos ondas idénticas (misma amplitud, frecuencia y longitud de onda) que se propagan en sentidos opuestos.*

### Ejemplos

- Si en una cuerda con un extremo fijo y el otro libre generamos una oda en el extremo libre, éste se propaga hasta el extremo fijo y se refleja volviendo por la cuerda hasta el extremo libre. La onda incidente y reflejada tienen las mismas características.

![[v-p67-1.png|300]]

- Las ondas estacionarias se producen en instrumentos musicales, como guitarras y violines, son ondas que se propagan en medios no abiertos o limitados pues tienen obstáculos (los límites de las cuerdas) en los que son reflejadas, entonces las ondas reflejadas interfieren con las ondas incidentes y forman ondas estacionarias.
- También se producen ondas estacionarias en tubos sonoros, como la flauta.

Distinguiremos pues tres casos:

- Ondas estacionarias en una cuerda fija por un extremo
- Ondas estacionarias en una cuerda fija por dos extremos
- Ondas estacionarias en tubos sonoros

### Observación de una onda estacionaria

![[v-p67-2.png|250]]

Características.

El resultado de la interferencia es que unos puntos están siempre en reposo y otros presentan movimiento vibratorio armónico de distintas amplitudes, alcanzando todos en el mismo instante posiciones centrales y extremos de vibración.

- Reciben el nombre de ondas estacionarias porque el perfil de la onda no se desplaza. Cada punto del medio está vibrando siempre de la misma manera.
- Los puntos que vibran con mayor amplitud se llaman vientres. Hay puntos que no vibran, se llaman nodos.
- Si la onda estacionaria no se desplaza, en realidad no es una onda pues no hay transporte de energía ya que hay puntos en reposo permanente (nodos) que no la transmiten. En una onda estacionaria se está transformando de forma permanente y para cada partícula vibrante (excepto nodos), energía cinética en energía potencial elástica y viceversa.

### Ecuación de una onda estacionaria

![[v-p68-1.png|220]]

La situación de partida será la de la figura adjunta, una onda se propaga por una cuerda en el sentido negativo del eje OX, su ecuación:

$$y_i=A\operatorname{sen}(\omega t+kx)$$

Al llegar al origen de coordenadas la onda es reflejada. La función de la onda reflejada será:

$$y_r=A\operatorname{sen}(\omega t-kx+\pi)$$

Donde podemos observar que dicha onda está desfasada 180º respecto de la onda incidente (ha habido un cambio de fase en la reflexión). Ahora bien, como $\operatorname{sen}(\alpha+\pi)=-\operatorname{sen}\alpha$

$$y_r=A\operatorname{sen}(\omega t-kx+\pi)=-A\operatorname{sen}(\omega t-kx)$$

Si queremos analizar cualquier punto de la cuerda, la función de onda dicho punto será, según el [[Principio de superposición|principio de superposición]],

$$y=y_i+y_r=A\operatorname{sen}(\omega t+kx)-A\operatorname{sen}(\omega t-kx)$$

Como

$$\operatorname{sen}a-\operatorname{sen}b=2\cdot\cos\frac{a+b}{2}\cdot\operatorname{sen}\frac{a-b}{2}$$

entonces

$$y=2A\cos\left(\frac{\omega t+kx+\omega t-kx}{2}\right)\operatorname{sen}\left(\frac{\omega t+kx-\omega t+kx}{2}\right)$$

$$\boxed{y=2A\operatorname{sen}(kx)\cos(\omega t)}$$

La ecuación resultante es la ecuación de la onda estacionaria, que depende de la posición y del tiempo separadamente. Si llamamos amplitud resultante a $A_r=2A\operatorname{sen}(kx)$, entonces

$$y=A_r\cos(\omega t)$$

Como vemos en la ecuación, una onda estacionaria tiene la misma frecuencia y [[Longitud de onda|longitud de onda]] originales y su amplitud depende de la localización de la partícula en la cuerda y no del tiempo. Además vemos que se trata de la ecuación del m.a.s. con la particularidad de que, dependiendo de la partícula que se trate, así será la amplitud de dicho m.a.s.

### Otras ecuaciones de ondas estacionarias

Dependiendo de la función de onda incidente y reflejada que se utilice, se obtienen diferentes formas de la función de onda estacionaria, tal como se observa en la tabla siguiente.

| Onda incidente y onda reflejada | Onda estacionaria |
|---|---|
| $y_i=A\operatorname{sen}(\omega t+kx)$ y $y_r=A\operatorname{sen}(\omega t-kx+\pi)$ | $y=2A\operatorname{sen}(kx)\cos(\omega t)$ |
| $y_i=A\operatorname{sen}(\omega t+kx)$ y $y_r=A\operatorname{sen}(\omega t-kx)$ | $y=2A\cos(kx)\operatorname{sen}(\omega t)$ |
| $y_i=A\cos(\omega t+kx)$ y $y_r=A\cos(\omega t-kx)$ | $y=2A\operatorname{sen}(kx)\operatorname{sen}(\omega t)$ |
| $y_i=A\cos(\omega t-kx)$ y $y_r=A\cos(\omega t+kx+\pi)$ | $y=2A\operatorname{sen}(kx)\operatorname{sen}(\omega t)$ |

Por tanto, la ecuación de la onda estacionaria depende de las ecuaciones de las ondas incidente y reflejada que se elijan.

### Posición de nodos y vientres

Utilizaremos la onda estacionaria deducida en «Ecuación de una onda estacionaria», es decir,

$$y=2A\operatorname{sen}(kx)\cos(\omega t)$$

$$y=A_r\cos(\omega t)\qquad A_r=2A\operatorname{sen}(kx)$$

#### Vientres

- La amplitud es máxima cuando $\operatorname{sen}(kx)=\pm1$, en esta situación, A<sub>r</sub> = 2A.
- Cuando ocurre esta circunstancia,

$$kx=(2n+1)\frac{\pi}{2}$$

$$\frac{2\pi}{\lambda}x=(2n+1)\frac{\pi}{2}\qquad\boxed{x=(2n+1)\frac{\lambda}{4}}\qquad n=0,1,2,3,\ldots$$

- Todos los puntos que distan un número impar de cuartos de longitudes de onda del extremo fijo son vientres.

![[v-p69-1.png|220]]

- En la figura adjunta se puede ver que la distancia entre vientres consecutivos es $\lambda/2$.

#### Nodos

- La amplitud es mínima cuando $\operatorname{sen}(kx)=0$, en esta situación A<sub>r</sub> = 0.
- Cuando ocurre esta circunstancia,

$$kx=n\pi$$

$$\frac{2\pi}{\lambda}x=n\pi\qquad\boxed{x=n\frac{\lambda}{2}}\qquad n=0,1,2,3,\ldots$$

- Todos los puntos que distan un número entero de veces la mitad de la longitud de onda son nodos.
- En la figura anterior también se puede ver que la distancia entre nodos consecutivos es $\lambda/2$.

### 6.1.- Ondas estacionarias en una cuerda fija por un extremo y en un tubo con un extremo abierto

Sea una cuerda, de longitud L, con un extremo fijo y otro libre. En el extremo fijo debe existir un nodo y en el libre, un vientre.

La condición de vientre en una onda estacionaria es, según hemos visto

$$x=(2n+1)\frac{\lambda}{4}$$

Si aplicamos la condición de vientre al extremo libre, hacemos x = L

$$L=(2n+1)\frac{\lambda}{4}$$

Despejamos la longitud de onda

$$\boxed{\lambda=\frac{4L}{(2n+1)}}$$

Esta condición es la que deben cumplir todas las ondas estacionarias que se creen en esta cuerda y que vienen descritos en la tabla y figuras siguientes.

| n | Modo de vibración | Longitud de onda | Frecuencia ($f=v/\lambda$) | Descripción |
|---|---|---|---|---|
| 0 | Fundamental | $\lambda_1=4L$ | $f_1=\dfrac{v}{4L}$ | 1 nodo, 1 vientre |
| 1 | Tercer armónico | $\lambda_2=\dfrac{4L}{3}=\dfrac{\lambda_1}{3}$ | $f_2=3\dfrac{v}{4L}=3f_1$ | 2 nodos, 2 vientres |
| 2 | Quinto armónico | $\lambda_3=\dfrac{4L}{5}=\dfrac{\lambda_1}{5}$ | $f_3=5\dfrac{v}{4L}=5f_1$ | 3 nodos, 3 vientres |
| 3 | Séptimo armónico | $\lambda_4=\dfrac{4L}{7}=\dfrac{\lambda_1}{7}$ | $f_4=7\dfrac{v}{4L}=7f_1$ | 4 nodos, 4 vientres |

Ondas estacionarias en una cuerda fija por un extremo

![[v-p71-1.png|450]]

Ondas estacionarias en un tubo con un extremo abierto cumplen las mismas condiciones

![[v-p71-2.png|250]]

### 6.2.- Ondas estacionarias en una cuerda fija por sus dos extremos y en tubos con los dos extremos abiertos

Sea una cuerda, de longitud L, con los dos extremos fijos. En estas condiciones los dos extremos fijos son dos nodos.

La condición de nodo en una onda estacionario es, según hemos visto

$$x=n\frac{\lambda}{2}$$

Si aplicamos la condición de nodo a uno de los extremos, hacemos x = L

$$L=n\frac{\lambda}{2}$$

Despejamos la longitud de onda

$$\boxed{\lambda=\frac{2L}{n}}$$

Esta condición es la que deben cumplir todas las ondas estacionarias que se creen en esta cuerda y que vienen descritos en la tabla y figuras siguientes.

| n<sup>(1)</sup> | Modo de vibración | Longitud de onda | Frecuencia ($f=v/\lambda$) | Descripción |
|---|---|---|---|---|
| 1 | Fundamental | $\lambda_1=2L$ | $f_1=\dfrac{v}{2L}$ | 2 nodos, 1 vientre |
| 2 | Segundo armónico | $\lambda_2=\dfrac{2L}{2}=\dfrac{\lambda_1}{2}$ | $f_2=2\dfrac{v}{2L}=2f_1$ | 3 nodos, 2 vientres |
| 3 | Tercer armónico | $\lambda_3=\dfrac{2L}{3}=\dfrac{\lambda_1}{3}$ | $f_3=3\dfrac{v}{2L}=3f_1$ | 4 nodos, 3 vientres |
| 4 | Cuarto armónico | $\lambda_4=\dfrac{2L}{4}=\dfrac{\lambda_1}{4}$ | $f_4=4\dfrac{v}{2L}=4f_1$ | 5 nodos, 4 vientres |

<sup>(1)</sup> El valor n=0 correspondería al nodo de uno de los dos extremos. Si estamos haciendo x=L el valor n=1 correspondería al nodo del otro extremo, que es por el que se empieza a contar aquí.

Ondas estacionarias en una cuerda fija por sus dos extremos

![[v-p72-1.png|380]]

Ondas estacionarias en tubos con los dos extremos abiertos. Cumplen las mismas condiciones (longitud de onda y frecuencia), pero se el número de nodos y de vientres se intercambian respecto de los mencionados en una cuerda. Por ejemplo, en el segundo armónico de una cuerda hay 3 nodos y dos vientres, y en el segundo armónico de un tubo abierto hay 3 vientres y dos nodos.

![[v-p72-2.png|250]]

### Tres problemas resueltos

#### Problema: Cuerda de guitarra de 0,4 m

> [!question] Enunciado
> a) Se hace vibrar una cuerda de guitarra de 0,4 m de longitud, sujeta por los dos extremos. Calcule la frecuencia fundamental de vibración, suponiendo que la velocidad de propagación de la onda en la cuerda es de 352 m s<sup>-1</sup>.
> b) Explique por qué, si se acorta la longitud de una cuerda en una guitarra, el sonido resulta más agudo.

Datos:

- L = 0,4 m
- v = 352 m·s<sup>-1</sup>

a) Cuando una cuerda se sujeta por los dos extremos dichos extremos son nodos. Si la [[Amplitud resultante de una interferencia|amplitud resultante]] de las ondas estacionarias generadas en la misma tiene la forma

$$A_r=2A\operatorname{sen}kx$$

La condición de nodo es

$$x=n\frac{\lambda}{2}\qquad\lambda=\frac{2x}{n}$$

Si aplicamos la condición de nodo a uno de los extremos, hacemos x = L = 0,4 m

$$\lambda=\frac{2x}{n}=\frac{2L}{n}$$

Despejamos la longitud de onda

$$\lambda=\frac{0{,}8}{n}$$

El modo fundamental de vibración tiene lugar cuando n = 1, entonces $\lambda$ = 0,8 m. Conocida la longitud de onda del modo fundamental, la frecuencia se puede determinar si se sabe la velocidad de la onda en la cuerda,

$$v=\lambda\cdot f\qquad f=\frac{v}{\lambda}=\frac{352}{0{,}8}=440\ Hz$$

b) La frecuencia en función de la longitud de la cuerda viene dada por

$$f=\frac{v}{\lambda}=\frac{v}{\dfrac{2L}{n}}=\frac{n\,v}{2L}$$

Si de la frecuencia fundamental se trata

$$f=\frac{v}{2L}$$

Como vemos la longitud de la cuerda está en el denominador. Así, si la longitud disminuye la frecuencia aumenta. En el caso del sonido el [[Tono|tono]] es la cualidad que está relacionada con la frecuencia, los tonos agudos corresponden a frecuencias más altas, que es lo que ocurre cuando la cuerda se acorta.

#### Problema: Onda estacionaria con cosenos

> [!question] Enunciado
> Una onda estacionaria tiene por ecuación $y=10\cos\left(\dfrac{\pi}{6}x\right)\cos(10\pi t)$ donde x e y se miden en cm y t en segundos. Determina:
> a) Magnitudes características de las ondas que al interferir dan lugar a la onda estacionaria.
> b) La posición de los nodos y la distancia entre un nodo y un vientre consecutivos.
> c) La velocidad de vibración instantánea de la partícula situada en la posición x = 3 cm.
> d) La velocidad máxima de vibración de la partícula situada en la posición x = 6 cm.

$$y=10\cos\left(\frac{\pi}{6}x\right)\cos(10\pi t)$$

a) La ecuación de la onda estacionaria del enunciado tiene como forma general

$$y=2A\cos(kx)\cos(\omega t)$$

Por tanto, en dicha ecuación podemos encontrar las magnitudes características de las dos ondas que interfieren. Así, identificando entre las dos ecuaciones encontramos que,

- Amplitud: 2A = 10 cm → A = 5 cm
- Frecuencia: $\omega=10\pi\ \dfrac{rad}{s}$ → $f=\dfrac{\omega}{2\pi}=\dfrac{10\pi}{2\pi}=5$ Hz
- Longitud de onda: $k=\dfrac{\pi}{6}\ m^{-1}$ → $\lambda=\dfrac{2\pi}{k}=\dfrac{2\pi}{\pi/6}=12$ cm
- Velocidad de propagación: $v=\lambda\cdot f=12\cdot5=60$ cm/s

b) Nodos son los puntos en los que la amplitud es cero. La amplitud de la onda estacionaria dada es

$$A_r=10\cos\left(\frac{\pi}{6}x\right)$$

Dicha amplitud será cero si $\cos\left(\dfrac{\pi}{6}x\right)=0$, es decir,

$$\left(\frac{\pi}{6}x\right)=(2n+1)\frac{\pi}{2}\qquad donde\ n=0,\,1,\,2,\,3,\ldots$$

Despejando x,

$$x=3(2n+1)=6n+3$$

Los nodos están situados en las posiciones x = 3 cm, 9 cm, 15 cm, 21 cm, ...

![[v-p74-1.png|300]]

Dado que la distancia entre dos nodos consecutivos es media longitud de onda, 6 cm, la distancia entre un nodo y un vientre es un cuarto de longitud de onda, es decir, 3 cm (ver figura). Se puede observar en la representación de la onda estacionaria que cuando x = 0 la amplitud es máxima, como corresponde a la ecuación de la onda que aparece en el enunciado.

c) La velocidad de vibración de las partículas del medio se puede obtener derivando la función de onda estacionaria respecto del tiempo,

$$v=\frac{dy}{dt}=-10\pi\cdot10\cos\left(\frac{\pi}{6}x\right)\operatorname{sen}(10\pi t)=-100\pi\cos\left(\frac{\pi}{6}x\right)\operatorname{sen}(10\pi t)$$

La velocidad de vibración de la partícula situada a 3 cm del extremo de la cuerda será, en cm/s,

$$v(3,t)=-100\pi\cos\left(\frac{\pi}{6}\cdot3\right)\operatorname{sen}(10\pi t)=0$$

La partícula situada en x = 3 cm es un nodo y, por tanto, su velocidad siempre es cero. Esta circunstancia ya se podía observar en la figura anterior.

d) A partir de la expresión de la velocidad de vibración del apartado anterior, para la partícula situada a 6 cm de extremo de la cuerda,

$$v(6,t)=-100\pi\cos\left(\frac{\pi}{6}\cdot6\right)\operatorname{sen}(10\pi t)=-100\pi\cos\pi\operatorname{sen}(10\pi t)=100\pi\operatorname{sen}(10\pi t)$$

Dicha velocidad es máxima si $\operatorname{sen}(10\pi t)=\pm1$, entonces,

$$v_{máx}=\pm100\pi\ \frac{cm}{s}=\pm314\ \frac{cm}{s}$$

Este punto es un vientre, su velocidad de vibración es máxima cuando pasa por su posición de equilibrio siendo +314 cm/s cuando se dirige en el sentido positivo del eje OY, y -314 cm/s cuando lo hace en el sentido negativo de dicho eje.

#### Problema: Onda estacionaria en una cuerda tensa

> [!question] Enunciado
> En una cuerda tensa, sujeta por sus extremos, se tiene una onda de ecuación: $y=0{,}02\operatorname{sen}(4\pi\,x)\cos(200\pi\,t)$ (S.I.) Indicar el tipo de onda de que se trata y calcular razonadamente la longitud mínima de la cuerda que puede contener esa onda. ¿Podría existir esa onda en una cuerda más larga?

$$y=0{,}02\operatorname{sen}(4\pi\,x)\cos(200\pi\,t)\ (S.I.)$$

Se trata de una onda estacionaria unidimensional, transversal y armónica, resultado de la superposición de dos ondas iguales en amplitud, frecuencia y longitud de onda pero que se propagan en sentidos opuestos, una en sentido positivo del eje OX y la otra en sentido negativo.

Según se indica en el enunciado esta onda está "confinada" entre dos extremos, es decir, como mínimo puede vibrar formando dos nodos (los extremos) y un vientre. Este modo de vibración es el fundamental y en él los nodos se encuentran, según se ha dicho en x=0 y x=L, donde L es la longitud de la cuerda.

El número de onda, k, y la longitud de onda, $\lambda$, de esta onda estacionaria son

$$k=\frac{2\pi}{\lambda}=4\pi\ m^{-1}\ \rightarrow\ \lambda=0{,}5\ m$$

Los nodos de esta onda cumplen la siguiente condición,

$$\operatorname{sen}(kx)=0\ \rightarrow\ \frac{2\pi}{\lambda}x=n\cdot\pi\qquad(n=0,1,2,3,\ldots)$$

Si hacemos x = L y despejamos

$$4\pi\,L=n\pi\ \rightarrow\ L=\frac{n\lambda}{2}$$

El valor mínimo de L será cuando n = 1, entonces

$$L=\frac{\lambda}{2}=0{,}25\ m$$

![[v-p76-1.png|200]]

Por otra parte, si la cuerda fuera más larga la expresión obtenida para su longitud

$$L=\frac{n\lambda}{2}$$

nos indica que la longitud de la cuerda es directamente proporcional a la longitud de la onda estacionaria generada. En el modo fundamental de vibración (n=1), si la longitud de la cuerda cambia entonces la longitud de la onda estacionaria cambia y, por tanto, no se trata de la misma onda.

## Ejercicios PAU

**Cuestiones:** [[Ejercicios - Ondas estacionarias#V-13|V-13]]
