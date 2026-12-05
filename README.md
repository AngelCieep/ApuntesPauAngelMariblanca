# Apuntes de Física PAU

Apuntes de Física (2º de Bachillerato / PAU) organizados como vault de [Obsidian](https://obsidian.md), con estilo wiki: texto seguido por bloques y enlaces a cada concepto.

> Para verlos correctamente, abre la carpeta como vault en Obsidian. GitHub no interpreta los enlaces `[[ ]]` ni las notas incrustadas `![[ ]]`.

## Estructura

```
├── index.md                  ← punto de entrada
├── README.md                 ← directrices y formato
├── _src/                     ← PDF originales
├── .obsidian/snippets/       ← hoja.css
├── 01 Campo gravitatorio/
│   ├── Índice - Campo gravitatorio.md
│   ├── Temario/              ← bloques de teoría
│   ├── Conceptos/            ← accesos a conceptos
│   ├── Problemas/            ← accesos a problemas resueltos
│   └── Imágenes/
├── 02 Electromagnetismo/
│   └── (misma estructura)
├── 03 Vibraciones y ondas/
│   └── (misma estructura)
├── 04 Óptica/
│   └── (misma estructura)
├── 05 Relatividad/
│   └── (misma estructura)
├── 06 Física cuántica/
│   └── (misma estructura)
└── 07 Física nuclear/
    └── (misma estructura)
```

## Directrices de contenido

1. **Mismas palabras que el original.** Se reorganiza el contenido; no se resume ni se reescribe.
2. **Mismo orden que los PDF.**
3. **Toda la teoría vive en el bloque.** Cada texto existe en un solo sitio.
4. **Las notas de concepto y problema no tienen texto propio:** solo incrustan su apartado del bloque.
5. **Sin cadenas de notas:** un bloque no incrusta otras notas.
6. **Enlazar los conceptos** cuando se mencionan, sin cambiar el texto.
7. **Erratas del original:** se conservan y se anotan en [Erratas detectadas](#erratas-detectadas).
8. **Añadidos permitidos:** títulos, enlaces e imágenes necesarios para organizar.

## Nombres de archivo

| Tipo | Formato | Ejemplo |
|---|---|---|
| Índice de tema | `Índice - Tema.md` | `Índice - Campo gravitatorio.md` |
| Bloque | `NN - Nombre.md` | `01 - Leyes de Kepler y gravitación universal.md` |
| Concepto | `Nombre.md` | `Excentricidad.md` |
| Problema | `Problema - Nombre.md` | `Problema - Masa del Sol.md` |
| Imagen | `minusculas-con-guiones.png` | `kepler-areas.png` |

Los nombres no deben repetirse dentro del vault.

## Formato

### Bloque

La primera línea es el enlace de vuelta al índice:

```markdown
[[Índice - Campo gravitatorio|← Campo gravitatorio]]
```

| Elemento | Formato |
|---|---|
| Apartado principal | `## 1) Título` |
| Subapartado | `### Título` |
| Detalle | `#### Título` |
| Ley o definición destacada | `> *texto*` |
| Fórmula en bloque | `$$ ... $$` |
| Fórmula en línea | `$ ... $` |
| Subíndice en el texto | `m<sub>1</sub>` |
| Imagen | `![[nombre.png\|350]]` |
| Decimales en fórmulas | `6{,}67` |

Enunciado de un problema:

```markdown
### Problema: Nombre

> [!question] Enunciado
> Texto del enunciado.
```

Los problemas van bajo un título propio para que no se incluyan al incrustar un concepto de teoría.

### Nota de concepto

Contiene una sola línea:

```markdown
![[01 - Leyes de Kepler y gravitación universal#Excentricidad]]
```

El título debe coincidir con el del bloque. Al incrustar un título se incluyen sus subapartados.

### Enlaces

```markdown
[[Excentricidad|excentricidad]]
```

## Estilo visual

El archivo `.obsidian/snippets/hoja.css` muestra las notas como una hoja, con colores por nivel de título y fondo en las fórmulas.

1. `Ajustes → Apariencia → Fragmentos CSS` → activar `hoja`.
2. `Ajustes → Editor` → activar la longitud de línea legible.
3. Leer en modo lectura (`Ctrl+E`).

## Estado

| Contenido | Estado |
|---|---|
| Gravitatorio: bloques 01–07 | Hecho |
| Electromagnetismo: bloques 01–07 | Hecho |
| Vibraciones y ondas: bloques 01–09 | Hecho |
| Óptica: bloques 01–08 | Hecho |
| Relatividad: bloques 01–06 | Hecho |
| Física cuántica: bloques 01–06 | Hecho |
| Ejercicios PAU con solución (gravitatorio, electromagnetismo, vibraciones y ondas, óptica, relatividad, física cuántica, física nuclear) | Hecho |
| Física nuclear: bloques 01–07 | Hecho |
| Resúmenes de fórmulas (se enlazan como PDF, sin convertir) | Pendiente |
| Revisión de las notas contra los PDF | Pendiente |

En electromagnetismo, muchos esquemas con rótulos se han recortado como imagen; su texto no aparece en el buscador de Obsidian.

## Erratas detectadas

Páginas de `Campogravitatorio.pdf`.

| Pág. | Errata |
|---|---|
| 3 | "se puede considera" (en el apartado de la segunda ley) |
| 5 | En la masa de la Tierra falta elevar al cuadrado el radio en la sustitución |
| 5 | "velocidad en de la Tierra" |
| 6 | Con los datos dados, la masa del Sol es ≈ 1,97·10³⁰ kg, no 1,99·10³⁰ |
| 8 | La unidad N·kg se ve sin el signo del exponente; se escribe N·kg⁻¹ |
| 9 | En g₂ aparece r₁ en lugar de r₂ |
| 12 | Llama t²ᵀ al instante; es tᵀ |
| 13 | "ya" en lugar de yₐ, y "entre por dicha fuerza" |
| 14 | Al caer el cuerpo, el último trabajo debería ser de *b* a *a* |
| 18 | Falta un signo menos en la segunda igualdad de −ΔEp y se mezclan m y m₂ |
| 23 | "Tras recorrer 2 mm" en el enunciado; la resolución usa 2 m |
| 24 | "0,98 − 0,34 = 0,2·1" debería ser 0,2·a; "potenical" |
| 25 | "elásica" (elástica); 0,5·9,8·50,08 ≈ 245,4, no 245,5 |
| 26–27 | "de cumple"; vA², vB² y vC² se igualan a la raíz (es v, sin cuadrado) |
| 27 | En la ecuación del punto C aparece EcB en lugar de EcC |
| 30 | "bien dada" (viene dada) |
| 32 | "densiad" |
| 33–34 | "potenical", "respresenta" |
| 35 | "raiz cuadrada de la altura": depende de la distancia al centro (R_T + h); "se también" |
| 36–37 | "menor menos negativa"; "Exprexión" |
| 38–39 | "Dependiento"; "pues Fue" |
| 40–41 | "u.n"; "Em = =" (en las notas se escribe un solo =); "requierirá" |
| 43 | "con es Sol" |

Páginas de `Electromagnetismo.pdf`.

| Pág. | Errata |
|---|---|
| 1 | "alguna cosas"; "Carga de lo cuerpos" |
| 2 | "con un constante" |
| 7 | "es un distribución" |
| 8 | "distancia el eje" |
| 10 | "Ep- 0,6 J" (falta el signo =) |
| 12–13 | "extremos de imán"; "del primen al segundo" |
| 15 | "Si ocurre los contrario" |
| 18–19 | "su comportamientos"; "un espira" |
| 20 | Revisar: en el centro de un solenoide largo B = NμI/L; NμI/2L corresponde a los extremos |
| 22 | "se crearan" |
| 24–26 | "Lorenz" (Lorentz); "Wilhem"; "tiene a dificultar" (tiende) |
| 25–26 | Al convertir las páginas a imagen no se ve la Δ; en las notas se escribe Δφ/Δt |

Páginas de `MAS y ondas.pdf`.

| Pág. | Errata |
|---|---|
| 59 | "con si viaje" (su viaje) |
| 63 | "las mimas"; "se pude comprobar" |
| 66 | En los datos del punto D aparece 9,25 cm; el enunciado y la resolución usan 9,15 cm |
| 67 | "una oda" (onda) |
| 72 | "pero se el número de nodos" |

Páginas de `OPTICA.pdf`.

| Pág. | Errata |
|---|---|
| 9–10 | En la tabla de la solución del ejemplo 4 la experiencia 1 figura con r = 17,5º y n = 1,41; el enunciado dice 17,2º. En las notas se usa 17,2º (n = 1,43); la media sigue siendo 1,44 |
| 15 y 18–19 | El apartado del prisma aparece dos veces (teoría y ampliación); en la nota se reúne en un solo bloque |
| 29 | El texto sobre los criterios de signos de las lentes se solapa con el de la potencia en el PDF |

Páginas de `Relatividad.pdf`.

| Pág. | Errata |
|---|---|
| 9 | "1 eV = 1,67·10⁻¹⁹ J" y conversiones con 1,67·10⁻¹⁹ en lugar de 1,60·10⁻¹⁹ (también en el ejemplo de la pág. 10: 7,2 MeV en lugar de 7,5 MeV). Se mantiene el texto original |
| 7 | En el ejemplo de contracción con v = 0,80c el resultado es 35,3·10⁶ km en el PDF; el cálculo exacto da 35,4·10⁶ km |

Páginas de `FisicaCuantica.pdf`.

| Pág. | Errata |
|---|---|
| 12–13 | En los ejemplos se usa h = 6,626·10⁻³⁴ J·s en los datos y 6,63·10⁻³⁴ o 6,625·10⁻³⁴ en los cálculos; se mantienen los valores del original |
| 15 | "cuando menor sea la frecuencia" (cuanto menor) |

Páginas de `FisicaNuclear.pdf`.

| Pág. | Errata |
|---|---|
| 2 | Defecto de masa definido como Δm = M(núclido) − [Z·m_p + (A−Z)·m_n] (negativo) y E de enlace con el signo contrario; el ejemplo 1 usa Δm positivo. Se conserva el texto original |
| 13 | El texto dice T½(¹⁴C) = 5730 años y el ejemplo 3 usa 5570 años |
| 16 | La reacción global del ciclo CNO lleva un solo ν_e (corresponden dos) |
| 20 | En la tabla del U-238, Po 218 figura con producto At 218 y Rn 218 con producto Pb 214 (físicamente: Po 218 → Pb 214, At 218 → Bi 214, Rn 218 → Po 214). Se reproduce como en el original |
| 21 | Premio Nobel de Física "2105" (2015) |
| 9 | "Nuclear Phisyc" |

En óptica, los ejercicios PAU de espejos esféricos no tienen teoría en `OPTICA.pdf` (solo espejos planos); se agrupan en el bloque 05.

## Fuentes y créditos

El contenido pertenece a sus autores originales.

| Material | Autoría indicada | Licencia indicada |
|---|---|---|
| `Campogravitatorio.pdf` | Felipe Moreno Romero ([escritoscientificos.es](http://www.escritoscientificos.es)); los anexos finales pueden tener otra procedencia | CC BY-NC-SA 3.0 ES (pág. 28) |
| `Electromagnetismo.pdf` | IES El Clot; procedencia FisQuiWeb | Creative Commons (ver pág. 27) |
| `MAS y ondas.pdf` | Felipe Moreno Romero ([escritoscientificos.es](http://www.escritoscientificos.es)), 2010 | CC BY-NC-SA 3.0 ES (pág. 76) |
| `OPTICA.pdf` | IES El Clot (Dto. Física y Química); procedencia FisQuiWeb | No indicada en el PDF; revisar antes de redistribuir |
| `Relatividad.pdf` | IES El Clot (Dto. Física y Química); procedencia FisQuiWeb | No indicada en el PDF; revisar antes de redistribuir |
| `FisicaNuclear.pdf` | IES El Clot (Dto. Física y Química); procedencia FisQuiWeb | No indicada en el PDF; revisar antes de redistribuir |
| `FisicaCuantica.pdf` | IES El Clot (Dto. Física y Química); procedencia FisQuiWeb | No indicada en el PDF; revisar antes de redistribuir |
| Resúmenes y ejercicios PAU | [www.uv.es/jmarques](http://www.uv.es/jmarques) | Revisar antes de redistribuir |
