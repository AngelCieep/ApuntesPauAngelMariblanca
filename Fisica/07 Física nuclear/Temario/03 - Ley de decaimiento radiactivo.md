[[Índice - Física nuclear|← Física nuclear]]

## Ley de decaimiento radiactivo

Tal y como se ha discutido en el apartado anterior existen núclidos inestables que tratan de adquirir una mayor estabilidad emitiendo radiactividad: partículas y energía. Como consecuencia de este proceso los núclidos radiactivos van desapareciendo transformándose en otros más estables, proceso que recibe el nombre de "decaimiento radiactivo".

Si llamamos N<sub>0</sub> al número de núclidos inicialmente presentes, al cabo de un tiempo t estarán presentes una cantidad, N, dada por la expresión:

$$\boxed{N=N_0\,e^{-\lambda t}}$$

$\lambda$ es la constante de desintegración. Es característica de cada núclido y representa la probabilidad de desintegración por unidad de tiempo.

Es importante notar que es imposible predecir cuando se va a desintegrar un núcleo determinado. No obstante, sí podemos saber cuántos van a desintegrarse (o quedar) al cabo de un cierto tiempo usando la ecuación anterior.

### Periodo de desintegración

Se denomina periodo de desintegración (T<sub>1/2</sub>) al tiempo que tardan en desintegrarse la mitad de los núcleos presentes:

$$N=N_0\,e^{-\lambda t}\ ;\qquad\frac{N_0/2}{N_0}=e^{-\lambda T_{1/2}}\ ;\qquad e^{-\lambda T_{1/2}}=\frac12\ ;\qquad\ln\left(e^{-\lambda T_{1/2}}\right)=\ln\left(\frac12\right)$$

$$-\lambda\,T_{1/2}\cdot\ln e=\ln1-\ln2$$

$$\boxed{T_{1/2}=\frac{\ln2}{\lambda}}$$

### Vida media

Se denomina vida media ($\tau$) al tiempo medio que tarda un núclido en desintegrarse. La vida media es un concepto puramente estadístico y viene dada por la inversa de la constante de desintegración:

$$\boxed{\tau=\frac1\lambda=\frac{T_{1/2}}{\ln2}}$$

### Actividad

A la velocidad de desintegración de una sustancia radiactiva se denomina actividad (A) y se puede calcular derivando la expresión de la ley del decaimiento radiactivo respecto del tiempo.

$$\boxed{A=-\frac{dN}{dt}=\lambda\,N_0\,e^{-\lambda t}=N\,\lambda}$$

Dado que la tasa de desintegración (dN/dt) es negativa ya que cada vez quedan menos núcleos, se afecta a la derivada del signo menos para obtener una velocidad de desintegración (o actividad) positiva.

Como unidad de actividad se tomó inicialmente la correspondiente a 1,00 g de Ra (3,700·10<sup>10</sup> núcleos/s). La unidad S.I. es núcleos/s (ó s<sup>-1</sup>) que se conoce con el nombre de becquerel (Bq) o becquerelio. Se define como la actividad de una cantidad de material radioactivo con una tasa de decaimiento de un núcleo por segundo.

### Ley de decaimiento en función de la masa y de la actividad

La expresión dada para el decaimiento radiactivo ($N=N_0\,e^{-\lambda t}$) puede también expresarse en función de la masa del núclido considerado:

Si tenemos m<sub>0</sub> gramos iniciales del núclido ¿qué masa quedará sin desintegrar al cabo de un tiempo t?

Obtengamos el número de núclidos al inicio (N<sub>0</sub>) y al cabo de un tiempo t (N) y sustituyamos en la expresión anterior. Para ello necesitaremos saber la masa atómica del núclido. Supongamos que sea M (umas):

$$N_0=m_0\,(g)\cdot\frac{1\ mol\ núclidos}{M\ (g)}\cdot\frac{6{,}02\cdot10^{23}\ núclidos}{1\ mol\ núclidos}=m_0\left(\frac{6{,}02\cdot10^{23}}{M}\right)\ núclidos$$

Procediendo exactamente igual calcularíamos N:

$$N=m\,(g)\cdot\frac{1\ mol\ núclidos}{M\ (g)}\cdot\frac{6{,}02\cdot10^{23}\ núclidos}{1\ mol\ núclidos}=m\left(\frac{6{,}02\cdot10^{23}}{M}\right)\ núclidos$$

Sustituyendo los valores obtenidos en la expresión inicial, tendremos:

$$N=N_0\,e^{-\lambda t}\ ;\qquad m\left(\frac{6{,}02\cdot10^{23}}{M}\right)=m_0\left(\frac{6{,}02\cdot10^{23}}{M}\right)e^{-\lambda t}$$

$$\boxed{m=m_0\,e^{-\lambda t}}$$

Por tanto la actividad también se puede obtener como:

$$A=-\frac{dm}{dt}=\lambda\,m_0\,e^{-\lambda t}=\lambda\,m$$

Hay que tener en cuenta que si se calcula la actividad así no se obtiene en Bq, sino en unidades de masa/tiempo. Por ejemplo, si la masa está en gramos y la constante radiactiva se mide en días<sup>-1</sup>, obtendremos la actividad medida en gramos/día (gramos desaparecidos por día).

La actividad de una sustancia al cabo de un tiempo t también se puede relacionar con la actividad que tenía inicialmente (t = 0):

$$A=-\frac{dN}{dt}=\lambda\,N_0\,e^{-\lambda t}=N\,\lambda\ ;\qquad\text{para }t=0:\ A_0=\lambda\,N_0$$

Luego:

$$\boxed{A=A_0\,e^{-\lambda t}}$$

Esta expresión se puede usar para calcular la edad de una muestra midiendo su actividad. Es la técnica empleada en la datación de la antigüedad de una muestra con <sup>14</sup>C.

### Datación con carbono 14

![[n-p12-1.png|500]]

Gráfica en la que se muestra la proporción de <sup>14</sup>C en una muestra de material orgánico en función del tiempo (en años) transcurrido.

El <sup>14</sup>C es un isótopo radiactivo cuyo periodo de semidesintegración es de 5730 años. Mientras un organismo está vivo ingiere con los alimentos el isótopo <sup>12</sup>C, no radiactivo, junto con el <sup>14</sup>C, radiactivo. Este último isótopo se desintegra, pero como al alimentarnos lo reponemos constantemente, la cantidad de <sup>14</sup>C permanece constante en el organismo. Al morirse y dejar de ingerir alimentos la cantidad de <sup>14</sup>C disminuye exponencialmente con el tiempo según la ley de decaimiento radiactivo (ver gráfica). Al cabo de 5730 años el número de átomos presentes será la mitad de los originales (50%), al cabo de 5730 x 2 = 11 640 años solamente quedarán el 25 % y así sucesivamente.

Determinando la actividad del <sup>14</sup>C presente en la muestra se puede determinar su antigüedad. Esta técnica permite determinar la antigüedad de muestras hasta unos 50 000 años.

### Problema: Antigüedad de una momia egipcia

> [!question] Enunciado
> Sabiendo que el periodo de semidesintegración del <sup>14</sup>C es de 5570 años averiguar la antigüedad de una momia egipcia que presenta tres cuartas partes de la actividad correspondiente a un ser vivo.

$$\lambda=\frac{\ln2}{T_{1/2}}=\frac{\ln2}{5570\ años}=1{,}24\cdot10^{-4}\ años^{-1}$$

$$A=A_0\,e^{-\lambda t}\ ;\qquad\frac34A_0=A_0\,e^{-\lambda t}\ ;\qquad\frac34=e^{-\lambda t}\ ;\qquad\ln\frac34=-\lambda t$$

$$t=-\frac{\ln\frac34}{\lambda}=-\frac{(-0{,}2877)}{1{,}24\cdot10^{-4}\ años^{-1}}=2320\ años$$

### Problema: Actividad del sodio 22

> [!question] Enunciado
> El <sup>22</sup>Na es un nucleido radiactivo con un periodo de semidesintegración (tiempo necesario para que el número de núcleos se reduzca a la mitad) de 2,60 años.
> a) ¿Cuánto vale su constante de desintegración?
> b) En el instante (t=0) en que una muestra tiene 4,3·10<sup>16</sup> núcleos de <sup>22</sup>Na ¿cuál es su actividad en becquerelios (desintegraciones por segundo)?
> c) Cual será su actividad para t = 1 año?
> d) ¿Cuánto valdrá su constante de desintegración para t = 1 año?
> e) ¿Cuándo será nula su actividad?

a) La constante de desintegración y periodo de semidesintegración son inversamente proporcionales:

$$\lambda=\frac{\ln2}{T_{1/2}}=\frac{\ln2}{2{,}60\ años}=0{,}2666\ años^{-1}$$

b) $A=\lambda\,N_0\,e^{-\lambda t}$

Para t = 0: $A_0=\lambda\,N_0=4{,}3\cdot10^{16}\cdot0{,}2666\ años^{-1}=1{,}146\cdot10^{16}\ años^{-1}$

$$A_0=1{,}146\cdot10^{16}\,\frac{1}{año}\cdot\frac{1\ año}{365\ días}\cdot\frac{1\ día}{24\ h}\cdot\frac{1\ h}{3\,600\ s}=3{,}63\cdot10^8\ s^{-1}$$

$$A_0=3{,}63\cdot10^8\ s^{-1}=3{,}63\cdot10^8\ \frac{núcleos}{s}=3{,}63\cdot10^8\ Bq$$

c) Al cabo de una año (t = 1 año), su actividad vendrá dada por:

$$A=A_0\,e^{-\lambda t}=3{,}63\cdot10^8\ (Bq)\ e^{-0{,}266\ años^{-1}\cdot1\ año}=2{,}78\cdot10^8\ Bq$$

También podremos hacer:

Calculemos el número de núclidos que quedan al cabo de un año:

$$N=N_0\,e^{-\lambda t}=4{,}3\cdot10^{16}\,e^{-0{,}2666\cdot1}=3{,}3\cdot10^{16}\ núclidos$$

$$A=-\frac{dN}{dt}=\lambda\,N_0\,e^{-\lambda t}=N\,\lambda=3{,}3\cdot10^{16}\cdot0{,}2666\ años^{-1}=8{,}78\cdot10^{15}\ años^{-1}$$

$$A=8{,}78\cdot10^{15}\,\frac1{año}\cdot\frac{1\ año}{365\ días}\cdot\frac{1\ día}{24\ h}\cdot\frac{1\ h}{3\,600\ s}=2{,}78\cdot10^8\ s^{-1}$$

$$A=2{,}78\cdot10^8\ s^{-1}=2{,}78\cdot10^8\ \frac{núcleos}{s}=2{,}78\cdot10^8\ Bq$$

d) La constante de desintegración, tal y como su nombre indica, no varía con el tiempo. Es una constante característica del núclido y que en este caso vale 0,2666 años<sup>-1</sup>.

e) Como $A=N\,\lambda$, la actividad será nula cuando N (número de núcleos presentes) sea cero. Según la ley de decaimiento radiactivo el número de núcleos sin desintegrar decrece de forma exponencial, lo que implica que será nula para un tiempo infinito (ver gráfica de decaimiento del <sup>14</sup>C), aunque en un tiempo finito (más o menos largo) su actividad será prácticamente nula.

## Ejercicios PAU

**Cuestiones:** [[Ejercicios - Ley de decaimiento radiactivo#N-8|N-8]] · [[Ejercicios - Ley de decaimiento radiactivo#N-27|N-27]] · [[Ejercicios - Ley de decaimiento radiactivo#N-28|N-28]] · [[Ejercicios - Ley de decaimiento radiactivo#N-32|N-32]] · [[Ejercicios - Ley de decaimiento radiactivo#N-34|N-34]] · [[Ejercicios - Ley de decaimiento radiactivo#N-35|N-35]] · [[Ejercicios - Ley de decaimiento radiactivo#N-39|N-39]] · [[Ejercicios - Ley de decaimiento radiactivo#N-47|N-47]] · [[Ejercicios - Ley de decaimiento radiactivo#N-52|N-52]] · [[Ejercicios - Ley de decaimiento radiactivo#N-55|N-55]] · [[Ejercicios - Ley de decaimiento radiactivo#N-56|N-56]] · [[Ejercicios - Ley de decaimiento radiactivo#N-58|N-58]] · [[Ejercicios - Ley de decaimiento radiactivo#N-67|N-67]] · [[Ejercicios - Ley de decaimiento radiactivo#N-70|N-70]] · [[Ejercicios - Ley de decaimiento radiactivo#N-76|N-76]] · [[Ejercicios - Ley de decaimiento radiactivo#N-78|N-78]]

**Problemas:** [[Ejercicios - Ley de decaimiento radiactivo#N-19|N-19]] · [[Ejercicios - Ley de decaimiento radiactivo#N-20|N-20]] · [[Ejercicios - Ley de decaimiento radiactivo#N-24|N-24]] · [[Ejercicios - Ley de decaimiento radiactivo#N-30|N-30]] · [[Ejercicios - Ley de decaimiento radiactivo#N-36|N-36]] · [[Ejercicios - Ley de decaimiento radiactivo#N-42|N-42]] · [[Ejercicios - Ley de decaimiento radiactivo#N-48|N-48]] · [[Ejercicios - Ley de decaimiento radiactivo#N-50|N-50]] · [[Ejercicios - Ley de decaimiento radiactivo#N-54|N-54]] · [[Ejercicios - Ley de decaimiento radiactivo#N-60|N-60]] · [[Ejercicios - Ley de decaimiento radiactivo#N-69|N-69]] · [[Ejercicios - Ley de decaimiento radiactivo#N-82|N-82]] · [[Ejercicios - Ley de decaimiento radiactivo#N-84|N-84]] · [[Ejercicios - Ley de decaimiento radiactivo#N-86|N-86]] · [[Ejercicios - Ley de decaimiento radiactivo#N-88|N-88]] · [[Ejercicios - Ley de decaimiento radiactivo#N-90|N-90]] · [[Ejercicios - Ley de decaimiento radiactivo#N-91|N-91]]

**También relacionados:** [[Ejercicios - El núcleo atómico y energía de enlace#N-26|N-26]] · [[Ejercicios - Estabilidad nuclear y radiactividad#N-73|N-73]]
