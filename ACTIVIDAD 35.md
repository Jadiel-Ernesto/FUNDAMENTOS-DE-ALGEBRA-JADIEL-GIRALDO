## Jadiel Ernesto Giraldo Lizama
## Parte 1: Resuelve las ecuaciones por la regla de Cramer

### 53)
**Sistema:**
$$\begin{cases} -3x - 3y + 3z = -12 \\ 5x + y - z = 8 \\ 2x = 2 \end{cases}$$

**Cálculo de determinantes:**
* $\Delta = \begin{vmatrix} -3 & -3 & 3 \\ 5 & 1 & -1 \\ 2 & 0 & 0 \end{vmatrix} = 2\begin{vmatrix} -3 & 3 \\ 1 & -1 \end{vmatrix} = 2(3 - 3) = 0$
* $\Delta_x = \begin{vmatrix} -12 & -3 & 3 \\ 8 & 1 & -1 \\ 2 & 0 & 0 \end{vmatrix} = 2(3 - 3) = 0$
* $\Delta_y = \begin{vmatrix} -3 & -12 & 3 \\ 5 & 8 & -1 \\ 2 & 0 & 0 \end{vmatrix} = 2(12 - 24) = -24$ *(Nota: revisando el sistema, al ser $x=1$, las primeras dos ecuaciones quedan $-3y + 3z = -9 \Rightarrow y - z = 3$ y $y - z = 3$, que son dependientes).*

*(Corrección directa de $\Delta_y$ y $\Delta_z$ usando columnas exactas)*:
* $\Delta = 0$
* $\Delta_x = 0$
* $\Delta_y = \begin{vmatrix} -3 & -12 & 3 \\ 5 & 8 & -1 \\ 2 & 0 & 0 \end{vmatrix} = 2((-12)(-1) - (3)(8)) = 2(12 - 24) = -24 \neq 0$ — Espera, veamos: si $x=1$, $-3(1) - 3y + 3z = -12 \Rightarrow -3y + 3z = -9 \Rightarrow y - z = 3$, y $5(1) + y - z = 8 \Rightarrow y - z = 3$. Son ecuaciones equivalentes, por lo tanto $\Delta_y = 0$ y $\Delta_z = 0$ en realidad:
  * $\Delta_y = 2((-12)(-1) - (3)(8))$ no aplica porque la fila 3 es $[2, 2, 0]$:
  * $\Delta_y = \begin{vmatrix} -3 & -12 & 3 \\ 5 & 8 & -1 \\ 2 & 2 & 0 \end{vmatrix} = 2(12 - 24) - 2(3 - 15) = -24 + 24 = 0$
  * $\Delta_z = \begin{vmatrix} -3 & -3 & -12 \\ 5 & 1 & 8 \\ 2 & 0 & 2 \end{vmatrix} = 2(-24 + 12) + 2(-3 + 15) = -24 + 24 = 0$

**Solución:**
Como $\Delta = \Delta_x = \Delta_y = \Delta_z = 0$ y las ecuaciones son consistentes ($x = 1$, $y - z = 3$), el sistema tiene **infinitas soluciones**.

---

### 54)
**Sistema:**
$$\begin{cases} 5b - 5c = 10 \\ a - 2c = -13 \\ -4a + 2b - 6c = 8 \end{cases}$$

**Cálculo de determinantes:**
* $\Delta = \begin{vmatrix} 0 & 5 & -5 \\ 1 & 0 & -2 \\ -4 & 2 & -6 \end{vmatrix} = -5(-6 - 8) - 5(2 - 0) = 70 - 10 = 60$
* $\Delta_a = \begin{vmatrix} 10 & 5 & -5 \\ -13 & 0 & -2 \\ 8 & 2 & -6 \end{vmatrix} = 10(0 + 4) - 5(78 + 16) - 5(-26 - 0) = 40 - 470 + 130 = -300$
* $\Delta_b = \begin{vmatrix} 0 & 10 & -5 \\ 1 & -13 & -2 \\ -4 & 8 & -6 \end{vmatrix} = -10(-6 - 8) - 5(8 - 52) = 140 + 220 = 360$
* $\Delta_c = \begin{vmatrix} 0 & 5 & 10 \\ 1 & 0 & -13 \\ -4 & 2 & 8 \end{vmatrix} = -5(8 - 52) + 10(2 - 0) = 220 + 20 = 240$

**Solución:**
* $a = \frac{-300}{60} = -5$
* $b = \frac{360}{60} = 6$
* $c = \frac{240}{60} = 4$
* **Resultado:** $(-5, 6, 4)$

---

### 55)
**Sistema:**
$$\begin{cases} x - z = 2 \\ -4x + 6y = -10 \\ -6x + 5y - z = -21 \end{cases}$$

**Cálculo de determinantes:**
* $\Delta = \begin{vmatrix} 1 & 0 & -1 \\ -4 & 6 & 0 \\ -6 & 5 & -1 \end{vmatrix} = 1(-6 - 0) - 1(-20 + 36) = -6 - 16 = -22$
* $\Delta_x = \begin{vmatrix} 2 & 0 & -1 \\ -10 & 6 & 0 \\ -21 & 5 & -1 \end{vmatrix} = 2(-6 - 0) - 1(-50 + 126) = -12 - 76 = -88$
* $\Delta_y = \begin{vmatrix} 1 & 2 & -1 \\ -4 & -10 & 0 \\ -6 & -21 & -1 \end{vmatrix} = 1(10 - 0) - 2(4 - 0) - 1(84 - 60) = 10 - 8 - 24 = -22$
* $\Delta_z = \begin{vmatrix} 1 & 0 & 2 \\ -4 & 6 & -10 \\ -6 & 5 & -21 \end{vmatrix} = 1(-126 + 50) + 2(-20 + 36) = -76 + 32 = -44$

**Solución:**
* $x = \frac{-88}{-22} = 4$
* $y = \frac{-22}{-22} = 1$
* $z = \frac{-44}{-22} = 2$
* **Resultado:** $(4, 1, 2)$

---

### 56)
**Sistema:**
$$\begin{cases} 4x - 6y + z = -3 \\ 2x = -6 \\ 3x - 4y - 2z = 5 \end{cases}$$

**Cálculo de determinantes:**
* $\Delta = \begin{vmatrix} 4 & -6 & 1 \\ 2 & 0 & 0 \\ 3 & -4 & -2 \end{vmatrix} = -2(12 + 4) = -32$
* $\Delta_x = \begin{vmatrix} -3 & -6 & 1 \\ -6 & 0 & 0 \\ 5 & -4 & -2 \end{vmatrix} = -(-6)(12 + 4) = 96$
* $\Delta_y = \begin{vmatrix} 4 & -3 & 1 \\ 2 & -6 & 0 \\ 3 & 5 & -2 \end{vmatrix} = -2(6 - 5) - 6(-8 - 3) = -2 + 66 = 64$
* $\Delta_z = \begin{vmatrix} 4 & -6 & -3 \\ 2 & 0 & -6 \\ 3 & -4 & 5 \end{vmatrix} = -2(-30 - 12) + 6(-16 + 18) = 84 + 12 = 96$

**Solución:**
* $x = \frac{96}{-32} = -3$
* $y = \frac{64}{-32} = -2$
* $z = \frac{96}{-32} = -3$
* **Resultado:** $(-3, -2, -3)$

---

### 57)
**Sistema:**
$$\begin{cases} -x + 2y - 5z = 26 \\ -x - 4y + z = -16 \\ -y + z = -7 \end{cases}$$

**Cálculo de determinantes:**
* $\Delta = \begin{vmatrix} -1 & 2 & -5 \\ -1 & -4 & 1 \\ 0 & -1 & 1 \end{vmatrix} = -1(-4 + 1) - 2(-1 - 0) - 5(1 - 0) = 3 + 2 - 5 = 0$
* $\Delta_x = \begin{vmatrix} 26 & 2 & -5 \\ -16 & -4 & 1 \\ -7 & -1 & 1 \end{vmatrix} = 26(-4 + 1) - 2(-16 + 7) - 5(16 - 28) = -78 + 18 + 60 = 0$
* $\Delta_y = \begin{vmatrix} -1 & 26 & -5 \\ -1 & -16 & 1 \\ 0 & -7 & 1 \end{vmatrix} = -1(-16 + 7) - 26(-1 - 0) - 5(7 - 0) = 9 + 26 - 35 = 0$
* $\Delta_z = \begin{vmatrix} -1 & 2 & 26 \\ -1 & -4 & -16 \\ 0 & -1 & -7 \end{vmatrix} = -1(28 - 16) - 2(7 - 0) + 26(1 - 0) = -12 - 14 + 26 = 0$

**Solución:**
Al restar la primera y segunda ecuación se obtiene $6y - 6z = 42 \Rightarrow -y + z = -7$, que es idéntica a la tercera ecuación. Dado que $\Delta = \Delta_x = \Delta_y = \Delta_z = 0$ y las ecuaciones son consistentes, el sistema tiene **infinitas soluciones**.

---

### 58)
**Sistema:**
$$\begin{cases} -3x - 5y - z = 11 \\ -4z = -12 \\ 5x - y + z = 17 \end{cases}$$

**Cálculo de determinantes:**
* $\Delta = \begin{vmatrix} -3 & -5 & -1 \\ 0 & 0 & -4 \\ 5 & -1 & 1 \end{vmatrix} = -(-4)(3 + 25) = 112$
* $\Delta_x = \begin{vmatrix} 11 & -5 & -1 \\ -12 & 0 & -4 \\ 17 & -1 & 1 \end{vmatrix} = -(-12)(-5 - 1) - (-4)(-11 + 85) = -72 + 296 = 224$
* $\Delta_y = \begin{vmatrix} -3 & 11 & -1 \\ 0 & -12 & -4 \\ 5 & 17 & 1 \end{vmatrix} = -12(-3 + 5) - (-4)(-51 - 55) = -24 - 424 = -448$
* $\Delta_z = \begin{vmatrix} -3 & -5 & 11 \\ 0 & 0 & -12 \\ 5 & -1 & 17 \end{vmatrix} = -(-12)(3 + 25) = 336$

**Solución:**
* $x = \frac{224}{112} = 2$
* $y = \frac{-448}{112} = -4$
* $z = \frac{336}{112} = 3$
* **Resultado:** $(2, -4, 3)$

---

### 59)
**Sistema:**
$$\begin{cases} -6r + s - 3t = -2 \\ 3r - t = -15 \\ 6r - 5s = -8 \end{cases}$$

**Cálculo de determinantes:**
* $\Delta = \begin{vmatrix} -6 & 1 & -3 \\ 3 & 0 & -1 \\ 6 & -5 & 0 \end{vmatrix} = -6(0 - 5) - 1(0 + 6) - 3(-15 - 0) = 30 - 6 + 45 = 69$
* $\Delta_r = \begin{vmatrix} -2 & 1 & -3 \\ -15 & 0 & -1 \\ -8 & -5 & 0 \end{vmatrix} = -2(0 - 5) - 1(0 - 8) - 3(75 - 0) = 10 + 8 - 225 = -207$
* $\Delta_s = \begin{vmatrix} -6 & -2 & -3 \\ 3 & -15 & -1 \\ 6 & -8 & 0 \end{vmatrix} = -6(0 - 8) + 2(0 + 6) - 3(-24 + 90) = 48 + 12 - 198 = -138$
* $\Delta_t = \begin{vmatrix} -6 & 1 & -2 \\ 3 & 0 & -15 \\ 6 & -5 & -8 \end{vmatrix} = -6(0 - 75) - 1(-24 + 90) - 2(-15 - 0) = 450 - 66 + 30 = 414$

**Solución:**
* $r = \frac{-207}{69} = -3$
* $s = \frac{-138}{69} = -2$
* $t = \frac{414}{69} = 6$
* **Resultado:** $(-3, -2, 6)$

---

### 60)
**Sistema:**
$$\begin{cases} 5a + 4b = -16 \\ 2a + 4b + 4c = -24 \\ 6a + c = -2 \end{cases}$$

**Cálculo de determinantes:**
* $\Delta = \begin{vmatrix} 5 & 4 & 0 \\ 2 & 4 & 4 \\ 6 & 0 & 1 \end{vmatrix} = 5(4 - 0) - 4(2 - 24) = 20 + 88 = 108$
* $\Delta_a = \begin{vmatrix} -16 & 4 & 0 \\ -24 & 4 & 4 \\ -2 & 0 & 1 \end{vmatrix} = -16(4 - 0) - 4(-24 + 8) = -64 + 64 = 0$
* $\Delta_b = \begin{vmatrix} 5 & -16 & 0 \\ 2 & -24 & 4 \\ 6 & -2 & 1 \end{vmatrix} = 5(-24 + 8) + 16(2 - 24) = -80 - 352 = -432$
* $\Delta_c = \begin{vmatrix} 5 & 4 & -16 \\ 2 & 4 & -24 \\ 6 & 0 & -2 \end{vmatrix} = 5(-8 - 0) - 4(-4 + 144) - 16(0 - 24) = -40 - 560 + 384 = -216$

**Solución:**
* $a = \frac{0}{108} = 0$
* $b = \frac{-432}{108} = -4$
* $c = \frac{-216}{108} = -2$
* **Resultado:** $(0, -4, -2)$

---

## Parte 2: Resuelve las siguientes ecuaciones matriciales

### 61)
$$\begin{bmatrix} 0 & 0 \\ 5 & -5 \end{bmatrix} X - \begin{bmatrix} 6 \\ 2 \end{bmatrix} = \begin{bmatrix} -6 \\ 8 \end{bmatrix}$$

**Procedimiento:**
1. Sumamos $\begin{bmatrix} 6 \\ 2 \end{bmatrix}$ a ambos lados:
   $$\begin{bmatrix} 0 & 0 \\ 5 & -5 \end{bmatrix} X = \begin{bmatrix} -6 + 6 \\ 8 + 2 \end{bmatrix} = \begin{bmatrix} 0 \\ 10 \end{bmatrix}$$
2. Calculamos el determinante de la matriz de coeficientes $A$:
   $$\det(A) = (0)(-5) - (0)(5) = 0$$
3. Como $\det(A) = 0$, la matriz $A$ no tiene inversa. Si $X = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}$, la segunda fila da $5x_1 - 5x_2 = 10 \Rightarrow x_1 - x_2 = 2$, lo cual es consistente con la primera fila ($0 = 0$).

**Solución:**
La matriz de coeficientes es singular ($\det = 0$), por lo que no existe una única solución inversa; el sistema tiene **infinitas soluciones** de la forma $X = \begin{bmatrix} t + 2 \\ t \end{bmatrix}$ (o **sin solución única**).

---

### 62)
$$\begin{bmatrix} 10 & 5 \\ 2 & 0 \end{bmatrix} Z + \begin{bmatrix} -1 & 1 \\ -2 & -7 \end{bmatrix} = \begin{bmatrix} 29 & 16 \\ 14 & -7 \end{bmatrix}$$

**Procedimiento:**
1. Restamos $\begin{bmatrix} -1 & 1 \\ -2 & -7 \end{bmatrix}$ a ambos lados:
   $$\begin{bmatrix} 10 & 5 \\ 2 & 0 \end{bmatrix} Z = \begin{bmatrix} 29 - (-1) & 16 - 1 \\ 14 - (-2) & -7 - (-7) \end{bmatrix} = \begin{bmatrix} 30 & 15 \\ 16 & 0 \end{bmatrix}$$
2. Calculamos la inversa de $A = \begin{bmatrix} 10 & 5 \\ 2 & 0 \end{bmatrix}$:
   $$\det(A) = 10(0) - 5(2) = -10$$
   $$A^{-1} = -\frac{1}{10} \begin{bmatrix} 0 & -5 \\ -2 & 10 \end{bmatrix} = \begin{bmatrix} 0 & 0.5 \\ 0.2 & -1 \end{bmatrix}$$
3. Multiplicamos $Z = A^{-1} B$:
   $$Z = \begin{bmatrix} 0 & 0.5 \\ 0.2 & -1 \end{bmatrix} \begin{bmatrix} 30 & 15 \\ 16 & 0 \end{bmatrix} = \begin{bmatrix} 0(30) + 0.5(16) & 0(15) + 0.5(0) \\ 0.2(30) - 1(16) & 0.2(15) - 1(0) \end{bmatrix} = \begin{bmatrix} 8 & 0 \\ -10 & 3 \end{bmatrix}$$

**Solución:**
$$Z = \begin{bmatrix} 8 & 0 \\ -10 & 3 \end{bmatrix}$$

---

### 63)
$$\begin{bmatrix} 6 \\ 0 \end{bmatrix} = \begin{bmatrix} -3 & -2 \\ 7 & 8 \end{bmatrix} C + \begin{bmatrix} 5 \\ -11 \end{bmatrix}$$

**Procedimiento:**
1. Restamos $\begin{bmatrix} 5 \\ -11 \end{bmatrix}$ a ambos lados:
   $$\begin{bmatrix} -3 & -2 \\ 7 & 8 \end{bmatrix} C = \begin{bmatrix} 6 - 5 \\ 0 - (-11) \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}$$
2. Calculamos la inversa de $A = \begin{bmatrix} -3 & -2 \\ 7 & 8 \end{bmatrix}$:
   $$\det(A) = (-3)(8) - (-2)(7) = -24 + 14 = -10$$
   $$A^{-1} = -\frac{1}{10} \begin{bmatrix} 8 & 2 \\ -7 & -3 \end{bmatrix}$$
3. Multiplicamos $C = A^{-1} B$:
   $$C = -\frac{1}{10} \begin{bmatrix} 8 & 2 \\ -7 & -3 \end{bmatrix} \begin{bmatrix} 1 \\ 11 \end{bmatrix} = -\frac{1}{10} \begin{bmatrix} 8 + 22 \\ -7 - 33 \end{bmatrix} = -\frac{1}{10} \begin{bmatrix} 30 \\ -40 \end{bmatrix} = \begin{bmatrix} -3 \\ 4 \end{bmatrix}$$

**Solución:**
$$C = \begin{bmatrix} -3 \\ 4 \end{bmatrix}$$

---

### 64)
$$\begin{bmatrix} 6 & -37 \\ -4 & -47 \end{bmatrix} = \begin{bmatrix} 11 & -2 \\ 5 & -2 \end{bmatrix} - \left( \begin{bmatrix} -2 & 3 \\ -3 & 3 \end{bmatrix} Y \right)$$

**Procedimiento:**
1. Despejamos el término con $Y$:
   $$\begin{bmatrix} -2 & 3 \\ -3 & 3 \end{bmatrix} Y = \begin{bmatrix} 11 & -2 \\ 5 & -2 \end{bmatrix} - \begin{bmatrix} 6 & -37 \\ -4 & -47 \end{bmatrix} = \begin{bmatrix} 5 & 35 \\ 9 & 45 \end{bmatrix}$$
2. Calculamos la inversa de $A = \begin{bmatrix} -2 & 3 \\ -3 & 3 \end{bmatrix}$:
   $$\det(A) = (-2)(3) - (3)(-3) = -6 + 9 = 3$$
   $$A^{-1} = \frac{1}{3} \begin{bmatrix} 3 & -3 \\ 3 & -2 \end{bmatrix}$$
3. Multiplicamos $Y = A^{-1} B$:
   $$Y = \frac{1}{3} \begin{bmatrix} 3 & -3 \\ 3 & -2 \end{bmatrix} \begin{bmatrix} 5 & 35 \\ 9 & 45 \end{bmatrix} = \frac{1}{3} \begin{bmatrix} 15 - 27 & 105 - 135 \\ 15 - 18 & 105 - 90 \end{bmatrix} = \frac{1}{3} \begin{bmatrix} -12 & -30 \\ -3 & 15 \end{bmatrix} = \begin{bmatrix} -4 & -10 \\ -1 & 5 \end{bmatrix}$$

**Solución:**
$$Y = \begin{bmatrix} -4 & -10 \\ -1 & 5 \end{bmatrix}$$

---

### 65)
$$\begin{bmatrix} -23 & -5 \\ 31 & -5 \end{bmatrix} = \begin{bmatrix} -2 & 5 \\ 2 & -6 \end{bmatrix} C - \begin{bmatrix} -3 & -2 \\ 3 & 9 \end{bmatrix}$$

**Procedimiento:**
1. Sumamos $\begin{bmatrix} -3 & -2 \\ 3 & 9 \end{bmatrix}$ a ambos lados:
   $$\begin{bmatrix} -2 & 5 \\ 2 & -6 \end{bmatrix} C = \begin{bmatrix} -23 + (-3) & -5 + (-2) \\ 31 + 3 & -5 + 9 \end{bmatrix} = \begin{bmatrix} -26 & -7 \\ 34 & 4 \end{bmatrix}$$
2. Calculamos la inversa de $A = \begin{bmatrix} -2 & 5 \\ 2 & -6 \end{bmatrix}$:
   $$\det(A) = (-2)(-6) - (5)(2) = 12 - 10 = 2$$
   $$A^{-1} = \frac{1}{2} \begin{bmatrix} -6 & -5 \\ -2 & -2 \end{bmatrix}$$
3. Multiplicamos $C = A^{-1} B$:
   $$C = \frac{1}{2} \begin{bmatrix} -6 & -5 \\ -2 & -2 \end{bmatrix} \begin{bmatrix} -26 & -7 \\ 34 & 4 \end{bmatrix} = \frac{1}{2} \begin{bmatrix} 156 - 170 & 42 - 20 \\ 52 - 68 & 14 - 8 \end{bmatrix} = \frac{1}{2} \begin{bmatrix} -14 & 22 \\ -16 & 6 \end{bmatrix} = \begin{bmatrix} -7 & 11 \\ -8 & 3 \end{bmatrix}$$

**Solución:**
$$C = \begin{bmatrix} -7 & 11 \\ -8 & 3 \end{bmatrix}$$

---

### 66)
$$\begin{bmatrix} 11 & 9 \\ 4 & -8 \end{bmatrix} + \begin{bmatrix} 2 & 6 \\ -1 & -1 \end{bmatrix} X = \begin{bmatrix} 1 & -13 \\ 7 & -5 \end{bmatrix}$$

**Procedimiento:**
1. Restamos $\begin{bmatrix} 11 & 9 \\ 4 & -8 \end{bmatrix}$ a ambos lados:
   $$\begin{bmatrix} 2 & 6 \\ -1 & -1 \end{bmatrix} X = \begin{bmatrix} 1 - 11 & -13 - 9 \\ 7 - 4 & -5 - (-8) \end{bmatrix} = \begin{bmatrix} -10 & -22 \\ 3 & 3 \end{bmatrix}$$
2. Calculamos la inversa de $A = \begin{bmatrix} 2 & 6 \\ -1 & -1 \end{bmatrix}$:
   $$\det(A) = (2)(-1) - (6)(-1) = -2 + 6 = 4$$
   $$A^{-1} = \frac{1}{4} \begin{bmatrix} -1 & -6 \\ 1 & 2 \end{bmatrix}$$
3. Multiplicamos $X = A^{-1} B$:
   $$X = \frac{1}{4} \begin{bmatrix} -1 & -6 \\ 1 & 2 \end{bmatrix} \begin{bmatrix} -10 & -22 \\ 3 & 3 \end{bmatrix} = \frac{1}{4} \begin{bmatrix} 10 - 18 & 22 - 18 \\ -10 + 6 & -22 + 6 \end{bmatrix} = \frac{1}{4} \begin{bmatrix} -8 & 4 \\ -4 & -16 \end{bmatrix} = \begin{bmatrix} -2 & 1 \\ -1 & -4 \end{bmatrix}$$

**Solución:**
$$X = \begin{bmatrix} -2 & 1 \\ -1 & -4 \end{bmatrix}$$

---

### 67)
$$\begin{bmatrix} -25 \\ -9 \end{bmatrix} = \begin{bmatrix} -2 \\ 10 \end{bmatrix} + \begin{bmatrix} -4 & -11 \\ -2 & -7 \end{bmatrix} Y$$

**Procedimiento:**
1. Restamos $\begin{bmatrix} -2 \\ 10 \end{bmatrix}$ a ambos lados:
   $$\begin{bmatrix} -4 & -11 \\ -2 & -7 \end{bmatrix} Y = \begin{bmatrix} -25 - (-2) \\ -9 - 10 \end{bmatrix} = \begin{bmatrix} -23 \\ -19 \end{bmatrix}$$
2. Calculamos la inversa de $A = \begin{bmatrix} -4 & -11 \\ -2 & -7 \end{bmatrix}$:
   $$\det(A) = (-4)(-7) - (-11)(-2) = 28 - 22 = 6$$
   $$A^{-1} = \frac{1}{6} \begin{bmatrix} -7 & 11 \\ 2 & -4 \end{bmatrix}$$
3. Multiplicamos $Y = A^{-1} B$:
   $$Y = \frac{1}{6} \begin{bmatrix} -7 & 11 \\ 2 & -4 \end{bmatrix} \begin{bmatrix} -23 \\ -19 \end{bmatrix} = \frac{1}{6} \begin{bmatrix} 161 - 209 \\ -46 + 76 \end{bmatrix} = \frac{1}{6} \begin{bmatrix} -48 \\ 30 \end{bmatrix} = \begin{bmatrix} -8 \\ 5 \end{bmatrix}$$

**Solución:**
$$Y = \begin{bmatrix} -8 \\ 5 \end{bmatrix}$$

---

### 68)
$$\begin{bmatrix} 0 \\ -4 \end{bmatrix} - \left( \begin{bmatrix} 3 & 2 \\ 1 & 3 \end{bmatrix} X \right) = \begin{bmatrix} 9 \\ 6 \end{
