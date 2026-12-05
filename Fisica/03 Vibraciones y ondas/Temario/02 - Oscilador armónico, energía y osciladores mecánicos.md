[[Índice - Vibraciones y ondas|← Vibraciones y ondas]]

## 3) Oscilador armónico.

### 3.1.- Dinámica del m.a.s.

#### Consideraciones iniciales

- Las características de la fuerza recuperadora causante del m.a.s. ya han sido analizadas (pág. 4).
- En el estudio cinemático se ha visto que la partícula acelera cuando se dirige hacia la posición de equilibrio, mientras que su movimiento es retardado cuando se dirige hacia los extremos. Por tanto, la fuerza que se ejerce sobre la partícula que vibra tiene tendencia a llevar a la partícula a la posición de equilibrio (fuerza recuperadora).

#### Expresión para la fuerza recuperadora en un resorte horizontal

![[v-p16-1.png|250]]

Partiendo de la segunda ley de la Dinámica,

$$F=m\,a$$

Teniendo en cuenta la expresión de la aceleración del m.a.s.,

$$F=m\,(-\omega^2x)$$

Como la masa, m, y la pulsación, $\omega$, son magnitudes constantes, podemos escribir,

$$F=-k\,x$$

Donde,

$$k=m\,\omega^2$$

Vemos pues que la ley de Hooke (F = -k x), una ley experimental, se puede deducir a partir del principio fundamental de la Dinámica.

#### Observaciones

A partir de las expresiones anteriores podemos obtener la relación entre la pulsación, el periodo y la masa del cuerpo que vibra:

$$k=m\,\omega^2\ \rightarrow\ \omega=\sqrt{\frac{k}{m}}$$

$$además\ \rightarrow\ \omega=\frac{2\pi}{T}$$

$$\frac{2\pi}{T}=\sqrt{\frac{k}{m}}\ \rightarrow\ T=2\pi\sqrt{\frac{m}{k}}$$

El periodo de un oscilador sometido a una fuerza elástica depende sólo de la constante del resorte y de la masa que vibra, pero no depende de la amplitud del movimiento. Por tanto, un mismo resorte tarda el mismo tiempo en hacer oscilaciones con amplitudes diferentes.

#### Dos problemas resueltos

##### Problema: Cuerpo de 2 kg sujeto a un resorte

> [!question] Enunciado
> Cierto resorte tiene sujeto un cuerpo de 2 kg en su extremo libre y se requiere una fuerza de 8 N para mantenerlo a 20 cm del punto de equilibrio. Si el cuerpo realiza un m.a.s. al soltarlo, halla: a) la constante recuperadora del resorte; b) el periodo de su oscilación.

Datos:

- m = 2 kg
- F = 8 N = F<sub>tracción</sub> = F<sub>recuperadora</sub>
- A = 20 cm = 0,2 m

La situación en el instante inmediato a soltar el cuerpo es:

![[v-p17-1.png|250]]

a) En el instante en que se suelta el muelle podemos aplicar la ley de Hooke:

La situación una vez soltado el muelle, inicio del m.a.s., es:

![[v-p17-2.png|250]]

$$F_t=F_e$$

El módulo de la fuerza de tracción es igual al módulo de la fuerza recuperadora, es decir,

$$F_t=8=k\cdot x$$

El alargamiento del muelle (cuando la fuerza de tracción es de 8 N) es de 0,2 m, por tanto,

$$k=\frac{8}{0{,}2}=40\ N\cdot m^{-1}$$

b) El periodo de vibración de un resorte viene dado por la expresión

$$T=2\pi\sqrt{\frac{m}{k}}$$

Por tanto,

$$T=2\pi\sqrt{\frac{2}{40}}=1{,}4\ s$$

##### Problema: Duplicar la masa de un cuerpo unido a un resorte

> [!question] Enunciado
> Un cuerpo unido a un resorte horizontal oscila con m.a.s. sobre una superficie horizontal sin rozamiento. Si se duplica la masa del cuerpo, ¿cómo variarán la pulsación, el periodo, la velocidad máxima y la aceleración máxima?

Datos:

Si la masa del cuerpo que vibra es m, las expresiones necesarias son:

$$\omega_1=\sqrt{\frac{k}{m}}\qquad T_1=2\pi\sqrt{\frac{m}{k}}\qquad f_1=\frac{1}{T_1}\qquad v_{max1}=\pm A\omega_1\qquad a_{max1}=\pm A\omega_1^2$$

Si la masa se duplica, 2m, las expresiones serían:

$$\omega_2=\sqrt{\frac{k}{2m}}\qquad T_2=2\pi\sqrt{\frac{2m}{k}}\qquad f_2=\frac{1}{T_2}\qquad v_{max2}=\pm A\omega_2\qquad a_{max2}=\pm A\omega_2^2$$

Para ver cómo varían cada una de estas magnitudes las dividimos entre sí. Empezando por la pulsación,

$$\frac{\omega_1}{\omega_2}=\frac{\sqrt{\dfrac{k}{m}}}{\sqrt{\dfrac{k}{2m}}}=\sqrt2\ \rightarrow\ \omega_2=\frac{\omega_1}{\sqrt2}$$

En cuanto al periodo,

$$\frac{T_1}{T_2}=\frac{2\pi\sqrt{\dfrac{m}{k}}}{2\pi\sqrt{\dfrac{2m}{k}}}=\frac{1}{\sqrt2}\ \rightarrow\ T_1=\frac{1}{\sqrt2}T_2$$

La relación entre las frecuencias será inversa a la relación entre los periodos, es decir,

$$f_1=\sqrt2\,f_2$$

En cuanto a la velocidad máxima,

$$\frac{v_{max1}}{v_{max2}}=\frac{\pm A\omega_1}{\pm A\omega_2}=\frac{\sqrt2\,\omega_2}{\omega_2}\ \rightarrow\ v_{max1}=\sqrt2\,v_{max2}$$

Finalmente, la aceleración máxima,

$$\frac{a_{max1}}{a_{max2}}=\frac{\pm A\omega_1^2}{\pm A\omega_2^2}=\frac{2\omega_2^2}{\omega_2^2}\ \rightarrow\ a_{max1}=2\,a_{max2}$$

### 3.2.- Energía del oscilador armónico

Si el oscilador armónico está en movimiento es claro que debe tener una energía cinética pues es la asociada al movimiento de los cuerpos.

Prescindiendo de la vibración en vertical que también daría lugar a una energía potencial gravitatoria, un oscilador armónico tiene una "Energía potencial elástica" ya que el movimiento armónico es consecuencia de una fuerza conservativa (una fuerza es conservativa si el trabajo que realiza sobre un objeto en movimiento entre dos puntos es independiente de la trayectoria que el objeto tome entre los puntos. En otras palabras, el trabajo realizado sobre un objeto por una fuerza conservativa depende sólo de las posiciones inicial y final del objeto).

Lo mencionado en los dos párrafos anteriores se puede esquematizar de la siguiente manera:

| Movimiento Armónico Simple | | |
|---|---|---|
| Una masa m se mueve con una velocidad variable | | Provocado por una fuerza conservativa |
| Tiene energía cinética | Tiene energía potencial elástica | Tiene energía potencial gravitatoria (vertical) |
| E<sub>c</sub> | E<sub>p(e)</sub> | E<sub>p(g)</sub> |

$$\text{Energía del oscilador}=E_c+E_{p(e)}\ (+E_{p(g)})$$

#### 3.2.1.- Energía cinética del oscilador armónico.

$$E_c=\frac{1}{2}m\,v^2$$

Si

$$v=A\,\omega\cos\omega t$$

donde se ha considerado, para simplificar que $\varphi=0$, entonces,

$$E_c=\frac{1}{2}m\,A^2\omega^2\cos^2\omega t$$

Si $\omega^2=k/m$, entonces,

$$E_c=\frac{1}{2}A^2k\cos^2\omega t$$

Como $\cos^2x+\operatorname{sen}^2x=1$, entonces $\cos^2x=1-\operatorname{sen}^2x$, luego

$$E_c=\frac{1}{2}A^2k\left[1-\operatorname{sen}^2\omega t\right]=\frac{1}{2}k\,A^2-\frac{1}{2}k\,A^2\operatorname{sen}^2\omega t$$

Si $x=A\operatorname{sen}\omega t$, entonces

$$\boxed{E_c=\frac{1}{2}k\,A^2-\frac{1}{2}k\,x^2=\frac{1}{2}k\,(A^2-x^2)}$$

#### 3.2.2.- Energía potencial elástica.

La energía potencial elástica es el trabajo que hay que realizar para desplazar el resorte una distancia x, venciendo la fuerza recuperadora. Este trabajo no se puede calcular a partir de la expresión

$$W=\vec F\cdot\vec d=F\,d\cos\alpha$$

ya que la fuerza elástica no es constante sino variable.

El procedimiento que se sigue es calcular el trabajo con la expresión anterior pero para un desplazamiento infinitesimal, dx. En ese desplazamiento tan pequeño la fuerza elástica se puede considerar constante. A continuación se calcula el trabajo en el siguiente desplazamiento infinitesimal y así sucesivamente hasta cubrir todo el recorrido. El trabajo total será

$$E_{p(e)}=W_T=W_1+W_2+W_3+\ldots+W_n=\sum_{i=1}^{n}W_i$$

Cuando el desplazamiento es infinitesimal el símbolo sumatorio se cambia por el de la integral, es decir:

$$E_{p(e)}=W_T=\int_0^x\vec F\cdot d\vec x$$

Como la fuerza elástica se opone a la posición medida desde el punto de equilibrio, el ángulo que forman es de 180º.

$$E_{p(e)}=W_T=\int_0^x\vec F\cdot d\vec x=\int_0^x-k\,x\,dx\cos\pi=k\int_0^xx\,dx=\left[k\frac{x^2}{2}\right]_0^x$$

En definitiva:

$$\boxed{E_{p(e)}=\frac{1}{2}k\,x^2}$$

#### 3.2.3.- Energía mecánica.

Sin tener en cuenta energía potencial gravitatoria, por ejemplo, en un resorte horizontal,

$$E_m=E_c+E_{p(e)}$$

$$\boxed{E_m=\frac{1}{2}k\,(A^2-x^2)+\frac{1}{2}k\,x^2=\frac{1}{2}k\,A^2}$$

Consideraciones:

1) En un m.a.s. la energía mecánica no depende de la posición de la partícula que vibra. Sólo depende de las características del oscilador (k) y de la amplitud (A).

Obviamente esta consideración es sólo para el oscilador. Si éste está colocado de forma que la gravedad influya, entonces la energía mecánica también tendrá una componente de energía potencial gravitatoria.

2) En ausencia de rozamientos, como ocurre en el m.a.s., la energía mecánica permanece constante.

3) Si representamos gráficamente las variaciones de la energía cinética, potencial y la mecánica, vemos que,

![[v-p21-1.png|350]]

- Podemos ver que la parábola que representa la variación de la energía cinética del oscilador durante una vibración es negativa.
    - La energía cinética es máxima cuando la velocidad es máxima, es decir, en el punto de equilibrio.
    - La energía cinética es cero cuando el cuerpo vibrante está detenido, es decir, en los extremos de vibración, cuando x = A.
- La parábola que representa la variación de la energía potencial elástica del oscilador durante una vibración es positiva.
    - La energía potencial elástica es máxima cuando la elongación es máxima, es decir, en los extremos de vibración.
    - La energía potencial elástica es nula cuando la elongación es cero, es decir, en el punto de equilibrio.
- Un oscilador es un sistema conservativo. La energía potencial aumenta a medida que la energía cinética disminuye, y viceversa. Existen dos valores de elongación para los cuales ambas energías son iguales. Se puede demostrar que esto ocurre cuando

$$x=\pm\frac{A}{\sqrt2}\ \rightarrow\ E_c=E_{p(e)}=\frac{1}{4}k\,A^2$$

#### 3.2.4.- Dos problemas resueltos

##### Problema: Muelle que se alarga 5 cm con una masa de 1 kg

> [!question] Enunciado
> Disponemos de un muelle que se alarga 5 cm cuando se cuelga de él una masa de 1,0 kg. Colocamos después este muelle unido a una masa de 500 g sobre una mesa horizontal sin rozamiento. La masa se separa 3 cm de su posición de equilibrio y se deja vibrar sobre el eje horizontal. Calcula: a) la constante de recuperación del resorte; b) la energía potencial en el punto de máxima deformación en horizontal; c) La energía cinética cuando x = 2 cm; d) la velocidad de la partícula en el punto mencionado en el apartado anterior.

Datos:

- En vertical:
    - x = 5 cm = 0,05 m, cuando se cuelga una masa de 1 kg.
- En Horizontal:
    - m = 500 g = 0,5 kg
    - A = 3 cm = 0,03 m

a) En la figura adjunta se representa la situación en vertical. En primer lugar el muelle sin estirar, en posición de equilibrio. Luego la situación al colgar una masa de 1 kg, situación también de equilibrio en la que podemos establecer que el peso y la fuerza elástica (recuperadora) son iguales en módulo:

![[v-p22-1.png|150]]

$$P=F_e$$

$$m\,g=k\,x$$

$$k=\frac{m\,g}{x}=\frac{1\cdot9{,}8}{0{,}05}=196\ N\cdot m^{-1}$$

b) La máxima deformación se produce cuando x = A. En este punto la energía potencial elástica coincide con la energía mecánica de la partícula vibrante. Por tanto,

$$E_m=E_{p(e)}=\frac{1}{2}k\,x^2=\frac{1}{2}k\,A^2=\frac{1}{2}\cdot196\cdot0{,}03^2=0{,}088\ J$$

c) Si la elongación vale 2 cm, la energía cinética será (forma 1):

$$E_c=\frac{1}{2}K\,(A^2-x^2)=\frac{1}{2}\cdot196\cdot(0{,}03^2-0{,}02^2)=0{,}049\ J$$

Otra forma puede ser calcular la energía potencial cuando la elongación es de 2 cm y después calcular la energía cinética a partir de la energía mecánica:

$$E_{p(e)}=\frac{1}{2}k\,x^2=\frac{1}{2}\cdot196\cdot0{,}02^2=0{,}039\ J$$

$$E_m=E_c+E_{p(e)};\qquad E_c=0{,}088-0{,}039=0{,}049\ J$$

d) La velocidad cuando la elongación vale 2 cm se pude calcular rápidamente si se conoce la energía cinética de la partícula en ese punto,

$$E_c=\frac{1}{2}m\,v^2;\qquad v=\pm\sqrt{\frac{2E_c}{m}}=\pm\sqrt{\frac{2\cdot0{,}049}{0{,}5}}=\pm0{,}443\ m\cdot s^{-1}$$

##### Problema: Dos partículas de masas m y m'

> [!question] Enunciado
> Dos partículas de masas m y m' (m' > m) están animadas de m.a.s. de igual amplitud, unidas a resortes de la misma constante k; a) ¿qué partícula tiene mayor energía mecánica? b) ¿Cuál de las dos partículas tiene mayor energía cinética al pasar por la posición de equilibrio? c) ¿Cuál de las dos pasa por la posición de equilibrio a mayor velocidad?

a) La expresión de la energía mecánica de un cuerpo con m.a.s. es

$$E_m=\frac{1}{2}k\,A^2$$

Por tanto, la energía mecánica no depende de la masa del cuerpo, sólo depende de la constante recuperadora k y de la amplitud A, magnitudes que, según el enunciado no cambian.

b) Cuando una partícula con m.a.s. pasa por la posición de equilibrio su energía cinética es máxima pues en este punto la velocidad de la partícula es máxima. En este punto la partícula no tiene energía potencial elástica y, por tanto,

$$E_m=E_c$$

La respuesta es pues que las dos partículas tienen la misma energía cinética al pasar por la posición de equilibrio pues la energía mecánica no depende de la masa de la partícula que vibra tal como se ha explicado en el apartado a).

c) La velocidad de la partícula en la posición de equilibrio es máxima, su expresión es:

$$v_{max}=\pm A\,\omega$$

Donde $\omega$ es la pulsación del movimiento, que se puede calcular a partir de la siguiente expresión:

$$\omega=\sqrt{\frac{k}{m}}$$

Donde m es la masa de la partícula vibrante y k es la constante recuperadora del muelle. Por tanto,

$$v_{max}=\pm A\sqrt{\frac{k}{m}}$$

Si se cambia la masa por m' la expresión será,

$$v'_{max}=\pm A\sqrt{\frac{k}{m'}}$$

Como m' > m, $v'_{max}<v_{max}$, pues la masa aparece en el denominador. Es decir, la partícula de menor masa pasará más rápida por la posición de equilibrio.

Este resultado es congruente con el obtenido en el apartado b). Las energías cinéticas de las dos partículas son iguales a pesar de que la de menor masa pase a mayor velocidad. Los valores de energía cinética se igualan al compensarse el aumento de la masa de la partícula con la disminución de la velocidad de la misma.

Ampliación del problema

También varía, al aumentar la masa, la pulsación $\omega$, y, por tanto, la frecuencia.

$$E_m=\frac{1}{2}k\,A^2=\frac{1}{2}m\,\omega^2A^2$$

en esta expresión podemos ver que si la masa aumenta la pulsación disminuye para mantener así constante la energía mecánica. También, si la pulsación disminuye, la frecuencia disminuye ya que,

$$\omega=2\pi f$$

## 4) Amortiguamiento

Hasta ahora se ha estudiado el m.a.s. de sistemas ideales que, bajo la acción de una fuerza recuperadora, se considera que pueden oscilar indefinidamente. Sin embargo, en los sistema reales, como una persona que se columpia, o una cuerda de guitarra, la amplitud de las oscilaciones decrece. Esto se debe a la pérdida de energía mecánica, principalmente por la intervención de fuerzas de rozamiento. En este caso decimos que el movimiento está amortiguado y que el cuerpo realiza oscilaciones amortiguadas.

> *Un movimiento oscilatorio es amortiguado si la energía mecánica de su movimiento disminuye gradualmente; como consecuencia, aunque se mantienen las oscilaciones, éstas disminuyen su amplitud con el tiempo.*

La disminución de la amplitud con el tiempo suele ser de tipo exponencial

$$x=A\,e^{-\gamma t}\operatorname{sen}(\omega t+\varphi)$$

En los sistemas osciladores reales la amplitud de las oscilaciones disminuye debido a la disipación de la energía. Ahora bien, es posible mantener dicha amplitud si un agente externo le suministra la energía que pierde por rozamiento. En este caso decimos que el sistema realiza oscilaciones forzadas.

> *Llamamos oscilaciones forzadas a las producidas en un sistema oscilante debido a la energía suministrada desde el exterior; dicho sistema es un oscilador forzado.*

Si la acción de las fuerzas externas compensa exactamente la de las fuerzas disipativas que reducen la amplitud de las oscilaciones, es posible mantener constante la amplitud de éstas en el sistema oscilador.

Un ejemplo de este tipo de sistemas es el reloj de péndulo, donde la amplitud del movimiento del péndulo se mantiene gracias a un resorte en espiral al que está conectado. Otro ejemplo muy común es una persona que se mantiene en movimiento en un columpio y se impulsa únicamente lo suficiente para compensar las pérdidas de energía por rozamiento.

Si la frecuencia con que actúa una fuerza externa coincide con la frecuencia natural del oscilador, la energía absorbida por éste es máxima. Entonces decimos que ésta es una frecuencia resonante y que el oscilador entra en resonancia.

La resonancia no se produce porque la fuerza externa sea muy grande, sino porque actúa con la misma frecuencia que la natural del sistema oscilante. En el caso de que la energía externa llegue al oscilador con más rapidez que lo que tarda en disiparse, lo que ocurre es que aumenta excesivamente la amplitud de las oscilaciones y puede llegar a producirse la rotura del oscilador o a perjudicar seriamente su estructura interna.

## 5) Estudio de algunos osciladores mecánicos

### 5.1.- Masa colgada de un resorte vertical

① Situación inicial: un muelle de constante elástica k y longitud l<sub>o</sub> está suspendido de un extremo. Inicialmente el muelle no está deformado.

② Si colgamos una masa del extremo del muelle éste se estirará hasta una longitud l, el alargamiento que experimenta el muelle es

![[v-p24-1.png|250]]

$$\Delta l=l-l_o$$

En esta posición el sistema está en equilibrio. La posición de equilibrio de un muelle en vertical es muy útil para determinar la constante elástica de muelle, siempre que se conozca la masa que se cuelga y el estiramiento del muelle respecto de la posición inicial. En esta situación, como se ha visto en el problema de la página 22, se produce un equilibrio, la fuerza recuperadora (ley de Hooke) que tiende a llevar el muelle a la posición inicial se iguala con la fuerza peso. Por tanto, podemos igualar los módulos de ambas fuerzas,

$$P=F_e;\qquad P=k\,\Delta l$$

$$m\,g=k\,\Delta l$$

Esta expresión que se suele utilizar para determinar k (método estático),

$$k=\frac{m\,g}{\Delta l}$$

③ Si, partiendo de la situación ②, aplicamos verticalmente hacia abajo una fuerza externa, F<sub>ext</sub>, el muelle se deforma una cantidad adicional que llamaremos A. Mientras apliquemos la fuerza externa, el muelle permanece en equilibrio, por lo que el módulo de la fuerza recuperadora se incrementa en una cantidad igual a k·A.

Al soltar el cuerpo, como la fuerza recuperadora es mayor que el peso, comienza a desplazarse hacia la posición de equilibrio, de forma que inicia un m.a.s. en el que el módulo de la fuerza neta, F, que actúa sobre el cuerpo es,

$$F=F_e-P=k\,\Delta l+k\,A-k\,\Delta l=k\,A$$

Este es módulo de la fuerza neta que actúa sobre el cuerpo al iniciar el m.a.s. Como sabemos que el sentido de la fuerza recuperadora es contrario al del desplazamiento del muelle, es más correcto expresarla vectorialmente

$$\vec F=-k\,\vec A\quad o\quad F=-k\,A$$

Esta última expresión permite conocer la fuerza máxima al iniciarse el movimiento. El resto de ecuaciones que permiten estudiar el movimiento armónico que se produce ya se han visto a lo largo del tema.

### 5.2.- Péndulo simple

![[v-p25-1.png|150]]

Un péndulo simple es un oscilador fácil de observar que permite comprobar experimentalmente las características del m.a.s.

Un péndulo simple lo puede formar un cuerpo colgado de un hilo inextensible y que se mueve sin rozamiento. El hilo debe ser relativamente largo para que el ángulo desviado, $\theta$, sea pequeño.

El análisis de las fuerzas ejercidas sobre la masa oscilante ya se ha realizado en la página 4. La fuerza que no se equilibra, F<sub>tangencial</sub>, y que provoca el m.a.s. es,

$$F_t=m\,g\operatorname{sen}\theta$$

Para ángulos muy pequeños se puede aplicar la siguiente aproximación,

$$\theta\cong\operatorname{sen}\theta$$

Donde $\theta$ debe venir medido en radianes. El límite está en torno al ángulo de 15º,

$$15^o\rightarrow0{,}26\ rad.$$

$$sen\ 0{,}26=0{,}2571$$

Así, para ángulos de desviación pequeños,

$$F_t=m\,g\,\theta$$

Como arco = ángulo · radio,

![[v-p26-1.png|130]]

$$x=\theta\cdot l$$

$$F_t=m\,g\frac{x}{l}$$

Este es el módulo de la fuerza recuperadora en un péndulo simple de oscilaciones de ángulo pequeño. Al igual que en el muelle, sabemos que el sentido de la fuerza recuperadora es contrario al del desplazamiento del péndulo. Así es más correcto expresarla vectorialmente como

$$F_t=-\frac{m\,g}{l}x$$

Como m, g y l son constantes, la expresión es similar a la ley de Hooke

$$F=-k\,x\quad donde\quad k=\frac{m\,g}{l}$$

En el péndulo la fuerza recuperadora, F<sub>t</sub>, responsable del m.a.s. es de naturaleza gravitatoria. Esta fuerza provoca un movimiento acelerado que, de acuerdo con la ley de Newton,

$$a=\frac{F_t}{m}=-\frac{k}{m}x$$

$$a=-\omega^2x$$

$$\omega^2=\frac{k}{m}$$

Otras consideraciones sobre el péndulo:

- En el movimiento pendular x es el arco correspondiente al ángulo $\theta$ y representa la elongación o desplazamiento en un momento dado. Si la longitud del péndulo es grande, el arco es prácticamente una recta.
- La constante $k=\dfrac{m\,g}{l}$ tiene unidades de N·m<sup>-1</sup>, como si fuera una constante recuperadora de un resorte, pero sus significados son distintos. Así hemos visto que en un resorte el periodo de oscilación viene dado por,

$$T=2\pi\sqrt{\frac{m}{k}}$$

Si desarrollamos esta expresión en un péndulo,

$$T=2\pi\sqrt{\frac{m}{\dfrac{m\,g}{l}}}=2\pi\sqrt{\frac{l}{g}}$$

Como vemos, el periodo del m.a.s. de un resorte depende de la masa que oscila y de la naturaleza del propio resorte, mientras que el periodo de un péndulo no depende de la masa que cuelga sino de la longitud del péndulo y del lugar en el que se encuentre.

### 5.3.- Un problema resuelto

#### Problema: Péndulo simple de 0,5 kg

> [!question] Enunciado
> Un péndulo simple está constituido por una masa puntual de 0,5 kg que cuelga de un hilo de 1 m de longitud. Oscila con una amplitud de 8 grados en un lugar con gravedad igual a 9,8 m/s<sup>2</sup>. Determina: a) Su energía potencial máxima; b) su velocidad máxima.

Datos:

- m = 0,5 kg
- l = 1 m
- $\theta$ = 8º
- g = 9,8 m/s<sup>2</sup>

![[v-p27-1.png|150]]

a) "resolución gravitatoria"

La energía potencial gravitatoria de la masa m viene dada por

$$E_p=m\,g\,h$$

donde h = l – a = 1 – a. Por otra parte,

$$a=l\cos8=1\cos8=0{,}990\ m$$

Por tanto, h = 0,01 m y, en consecuencia,

$$E_p=m\,g\,h=0{,}5\cdot9{,}8\cdot0{,}01=0{,}049\ J$$

"resolución m.a.s."

Como el ángulo que da la amplitud es inferior a 15º, el movimiento del péndulo se asemeja a un m.a.s. Por tanto, podemos asimilar su energía potencial a la expresión de la energía potencial de un resorte, es decir,

$$E_p=\frac{1}{2}K\,x^2$$

Donde

$$k=\frac{m\,g}{l}=\frac{0{,}5\cdot9{,}8}{1}=4{,}9\ N/m$$

Por otra parte, el esquema se ha exagerado mucho porque el arco descrito por la masa y x prácticamente deben coincidir si el ángulo es muy pequeño, es decir,

$$x=\theta\cdot l=0{,}14\cdot1=0{,}14\ m$$

Donde el ángulo de 8º se ha puesto en radianes.

En definitiva,

$$E_p=\frac{1}{2}K\,x^2=\frac{1}{2}\cdot4{,}9\cdot0{,}14^2=0{,}048\ J$$

b) La energía potencial calculada en el apartado anterior corresponde también con la energía mecánica del oscilador ya que la posición de la masa oscilante es uno de los extremos de vibración. La velocidad máxima del oscilador tiene lugar cuando éste pasa por la posición de equilibrio, en ese punto el oscilador no tiene energía potencial pues ésta se ha transformado en energía cinética, cuyo valor corresponderá, por tanto, a la energía mecánica del oscilador. Por tanto, en la posición de equilibrio,

$$E_m=E_c=0{,}049\ J$$

A partir de la expresión de la energía cinética, despejamos la velocidad,

$$v=\sqrt{\frac{2E_c}{m}}=\sqrt{\frac{2\cdot0{,}049}{0{,}5}}=\pm0{,}45\ m/s$$

## Ejercicios PAU

**Cuestiones:** [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-3|V-3]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-4|V-4]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-16|V-16]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-19|V-19]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-26|V-26]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-34|V-34]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-39|V-39]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-43|V-43]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-44|V-44]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-53|V-53]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-60|V-60]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-69|V-69]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-74|V-74]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-82|V-82]]

**Problemas:** [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-21|V-21]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-51|V-51]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-66|V-66]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-68|V-68]] · [[Ejercicios - Oscilador armónico, energía y osciladores mecánicos#V-81|V-81]]

**También relacionados:** [[Ejercicios - Movimiento periódico y cinemática del MAS#V-9|V-9]] · [[Ejercicios - Movimiento periódico y cinemática del MAS#V-40|V-40]] · [[Ejercicios - Movimiento periódico y cinemática del MAS#V-47|V-47]]
