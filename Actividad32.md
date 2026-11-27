## Resuelve las ecuaciones por Gauss

### 37)

```math
\left[\begin{array}{ccc|c}
6 & 1 & -1 & -22 \\
-1 & 3 & 3 & 22 \\
-6 & 0 & -6 & 12
\end{array}\right]
```

**Operaciones por fila:**
* $F_3 \leftarrow \frac{1}{6}F_3$
* $F_1 \leftrightarrow F_2$ (y $F_1 \leftarrow -F_1$)

```math
\left[\begin{array}{ccc|c}
1 & -3 & -3 & -22 \\
6 & 1 & -1 & -22 \\
-1 & 0 & -1 & 2
\end{array}\right]
```

* $F_2 \leftarrow F_2 - 6F_1$
* $F_3 \leftarrow F_3 + F_1$

```math
\left[\begin{array}{ccc|c}
1 & -3 & -3 & -22 \\
0 & 19 & 17 & 110 \\
0 & -3 & -4 & -20
\end{array}\right]
```

* $F_3 \leftarrow 19F_3 + 3F_2$

```math
\left[\begin{array}{ccc|c}
1 & -3 & -3 & -22 \\
0 & 19 & 17 & 110 \\
0 & 0 & -25 & -50
\end{array}\right]
```

**Sustitución hacia atrás:**
* $-25z = -50 \implies z = 2$
* $19y + 17(2) = 110 \implies 19y = 76 \implies y = 4$
* $x - 3(4) - 3(2) = -22 \implies x - 18 = -22 \implies x = -4$

**Solución:** $(x, y, z) = (-4, 4, 2)$

---

### 38)

```math
\left[\begin{array}{ccc|c}
-4 & -3 & -2 & -8 \\
1 & -4 & -2 & -3 \\
4 & -2 & 1 & 6
\end{array}\right]
```

**Operaciones por fila:**
* $F_1 \leftrightarrow F_2$

```math
\left[\begin{array}{ccc|c}
1 & -4 & -2 & -3 \\
-4 & -3 & -2 & -8 \\
4 & -2 & 1 & 6
\end{array}\right]
```

* $F_2 \leftarrow F_2 + 4F_1$
* $F_3 \leftarrow F_3 - 4F_1$

```math
\left[\begin{array}{ccc|c}
1 & -4 & -2 & -3 \\
0 & -19 & -10 & -20 \\
0 & 14 & 9 & 18
\end{array}\right]
```

* $F_3 \leftarrow 19F_3 + 14F_2$

```math
\left[\begin{array}{ccc|c}
1 & -4 & -2 & -3 \\
0 & -19 & -10 & -20 \\
0 & 0 & 31 & 62
\end{array}\right]
```

**Sustitución hacia atrás:**
* $31c = 62 \implies c = 2$
* $-19b - 10(2) = -20 \implies -19b = 0 \implies b = 0$
* $a - 4(0) - 2(2) = -3 \implies a - 4 = -3 \implies a = 1$

**Solución:** $(a, b, c) = (1, 0, 2)$

---

### 39)

```math
\left[\begin{array}{ccc|c}
1 & 5 & -4 & -14 \\
2 & -5 & -5 & -7 \\
3 & 3 & 2 & -2
\end{array}\right]
```

**Operaciones por fila:**
* $F_2 \leftarrow F_2 - 2F_1$
* $F_3 \leftarrow F_3 - 3F_1$

```math
\left[\begin{array}{ccc|c}
1 & 5 & -4 & -14 \\
0 & -15 & 3 & 21 \\
0 & -12 & 14 & 40
\end{array}\right]
```

* $F_2 \leftarrow -\frac{1}{3}F_2$
* $F_3 \leftarrow \frac{1}{2}F_3$

```math
\left[\begin{array}{ccc|c}
1 & 5 & -4 & -14 \\
0 & 5 & -1 & -7 \\
0 & -6 & 7 & 20
\end{array}\right]
```

* $F_3 \leftarrow 5F_3 + 6F_2$

```math
\left[\begin{array}{ccc|c}
1 & 5 & -4 & -14 \\
0 & 5 & -1 & -7 \\
0 & 0 & 29 & 58
\end{array}\right]
```

**Sustitución hacia atrás:**
* $29c = 58 \implies c = 2$
* $5b - 2 = -7 \implies 5b = -5 \implies b = -1$
* $a + 5(-1) - 4(2) = -14 \implies a - 13 = -14 \implies a = -1$

**Solución:** $(a, b, c) = (-1, -1, 2)$

---

### 40)

```math
\left[\begin{array}{ccc|c}
6 & 6 & 5 & 16 \\
-6 & 6 & 1 & 20 \\
2 & -2 & 3 & 0
\end{array}\right]
```

**Operaciones por fila:**
* $F_2 \leftarrow F_2 + F_1$
* $F_3 \leftarrow 3F_3 - F_1$

```math
\left[\begin{array}{ccc|c}
6 & 6 & 5 & 16 \\
0 & 12 & 6 & 36 \\
0 & -12 & 4 & -16
\end{array}\right]
```

* $F_2 \leftarrow \frac{1}{6}F_2$
* $F_3 \leftarrow F_3 + F_2_{\text{anterior}}$

```math
\left[\begin{array}{ccc|c}
6 & 6 & 5 & 16 \\
0 & 2 & 1 & 6 \\
0 & 0 & 10 & 20
\end{array}\right]
```

**Sustitución hacia atrás:**
* $10z = 20 \implies z = 2$
* $2y + 2 = 6 \implies 2y = 4 \implies y = 2$
* $6x + 6(2) + 5(2) = 16 \implies 6x + 22 = 16 \implies 6x = -6 \implies x = -1$

**Solución:** $(x, y, z) = (-1, 2, 2)$

---

### 41)

```math
\left[\begin{array}{ccc|c}
-2 & 1 & -4 & 7 \\
4 & 6 & 1 & 19 \\
-6 & -6 & -5 & -17
\end{array}\right]
```

**Operaciones por fila:**
* $F_2 \leftarrow F_2 + 2F_1$
* $F_3 \leftarrow F_3 - 3F_1$

```math
\left[\begin{array}{ccc|c}
-2 & 1 & -4 & 7 \\
0 & 8 & -7 & 33 \\
0 & -9 & 7 & -38
\end{array}\right]
```

* $F_3 \leftarrow 8F_3 + 9F_2$

```math
\left[\begin{array}{ccc|c}
-2 & 1 & -4 & 7 \\
0 & 8 & -7 & 33 \\
0 & 0 & -7 & -7
\end{array}\right]
```

**Sustitución hacia atrás:**
* $-7c = -7 \implies c = 1$
* $8b - 7(1) = 33 \implies 8b = 40 \implies b = 5$
* $-2a + 5 - 4(1) = 7 \implies -2a + 1 = 7 \implies -2a = 6 \implies a = -3$

**Solución:** $(a, b, c) = (-3, 5, 1)$

---

### 42)

```math
\left[\begin{array}{ccc|c}
5 & -3 & 5 & 22 \\
-4 & -1 & 1 & -16 \\
2 & 4 & -1 & 11
\end{array}\right]
```

**Operaciones por fila:**
* $F_1 \leftarrow F_1 + F_2$

```math
\left[\begin{array}{ccc|c}
1 & -4 & 6 & 6 \\
-4 & -1 & 1 & -16 \\
2 & 4 & -1 & 11
\end{array}\right]
```

* $F_2 \leftarrow F_2 + 4F_1$
* $F_3 \leftarrow F_3 - 2F_1$

```math
\left[\begin{array}{ccc|c}
1 & -4 & 6 & 6 \\
0 & -17 & 25 & 8 \\
0 & 12 & -13 & -1
\end{array}\right]
```

* $F_3 \leftarrow 17F_3 + 12F_2$

```math
\left[\begin{array}{ccc|c}
1 & -4 & 6 & 6 \\
0 & -17 & 25 & 8 \\
0 & 0 & 79 & 79
\end{array}\right]
```

**Sustitución hacia atrás:**
* $79c = 79 \implies c = 1$
* $-17b + 25(1) = 8 \implies -17b = -17 \implies b = 1$
* $a - 4(1) + 6(1) = 6 \implies a + 2 = 6 \implies a = 4$

**Solución:** $(a, b, c) = (4, 1, 1)$

---

### 43)

```math
\left[\begin{array}{ccc|c}
-3 & 5 & 0 & 26 \\
-6 & 4 & 1 & 26 \\
3 & 5 & 3 & 8
\end{array}\right]
```

**Operaciones por fila:**
* $F_2 \leftarrow F_2 - 2F_1$
* $F_3 \leftarrow F_3 + F_1$

```math
\left[\begin{array}{ccc|c}
-3 & 5 & 0 & 26 \\
0 & -6 & 1 & -26 \\
0 & 10 & 3 & 34
\end{array}\right]
```

* $F_3 \leftarrow 3F_3 + 5F_2$

```math
\left[\begin{array}{ccc|c}
-3 & 5 & 0 & 26 \\
0 & -6 & 1 & -26 \\
0 & 0 & 14 & -28
\end{array}\right]
```

**Sustitución hacia atrás:**
* $14c = -28 \implies c = -2$
* $-6b + (-2) = -26 \implies -6b = -24 \implies b = 4$
* $-3a + 5(4) = 26 \implies -3a = 6 \implies a = -2$

**Solución:** $(a, b, c) = (-2, 4, -2)$

---

### 44)

```math
\left[\begin{array}{ccc|c}
5 & -5 & -1 & -30 \\
5 & -6 & -1 & -29 \\
-5 & 4 & -4 & 6
\end{array}\right]
```

**Operaciones por fila:**
* $F_2 \leftarrow F_2 - F_1$
* $F_3 \leftarrow F_3 + F_1$

```math
\left[\begin{array}{ccc|c}
5 & -5 & -1 & -30 \\
0 & -1 & 0 & 1 \\
0 & -1 & -5 & -24
\end{array}\right]
```

* $F_3 \leftarrow F_3 - F_2$

```math
\left[\begin{array}{ccc|c}
5 & -5 & -1 & -30 \\
0 & -1 & 0 & 1 \\
0 & 0 & -5 & -25
\end{array}\right]
```

**Sustitución hacia atrás:**
* $-5c = -25 \implies c = 5$
* $-b = 1 \implies b = -1$
* $5a - 5(-1) - 5 = -30 \implies 5a = -30 \implies a = -6$

**Solución:** $(a, b, c) = (-6, -1, 5)$

---

## Resuelve las ecuaciones por Gauss-Jordan

### 45)

```math
\left[\begin{array}{ccc|c}
4 & -5 & -1 & -20 \\
-1 & 2 & 1 & -1 \\
-1 & 1 & 0 & -4
\end{array}\right]
```

**Operaciones por fila:**
* $F_1 \leftrightarrow F_3$ y $F_1 \leftarrow -F_1$

```math
\left[\begin{array}{ccc|c}
1 & -1 & 0 & 4 \\
-1 & 2 & 1 & -1 \\
4 & -5 & -1 & -20
\end{array}\right]
```

* $F_2 \leftarrow F_2 + F_1$
* $F_3 \leftarrow F_3 - 4F_1$

```math
\left[\begin{array}{ccc|c}
1 & -1 & 0 & 4 \\
0 & 1 & 1 & 3 \\
0 & -1 & -1 & -36
\end{array}\right]
```

* $F_3 \leftarrow F_3 + F_2$

```math
\left[\begin{array}{ccc|c}
1 & -1 & 0 & 4 \\
0 & 1 & 1 & 3 \\
0 & 0 & 0 & -33
\end{array}\right]
```

**Conclusión:** La última fila indica $0 = -33$, lo cual es una contradicción.
**Solución:** El sistema **no tiene solución** (sistema inconsistente).

---

### 46)

```math
\left[\begin{array}{ccc|c}
-5 & -5 & 5 & 10 \\
-6 & 0 & -2 & -16 \\
-6 & 0 & 1 & -19
\end{array}\right]
```

**Operaciones por fila:**
* $F_1 \leftarrow -\frac{1}{5}F_1$
* $F_3 \leftarrow F_3 - F_2$

```math
\left[\begin{array}{ccc|c}
1 & 1 & -1 & -2 \\
-6 & 0 & -2 & -16 \\
0 & 0 & 3 & -3
\end{array}\right]
```

* $F_3 \leftarrow \frac{1}{3}F_3$
* $F_2 \leftarrow F_2 + 6F_1$

```math
\left[\begin{array}{ccc|c}
1 & 1 & -1 & -2 \\
0 & 6 & -8 & -28 \\
0 & 0 & 1 & -1
\end{array}\right]
```

* $F_2 \leftarrow \frac{1}{2}(F_2 + 8F_3)$
* $F_1 \leftarrow F_1 + F_3$

```math
\left[\begin{array}{ccc|c}
1 & 1 & 0 & -3 \\
0 & 3 & 0 & -18 \\
0 & 0 & 1 & -1
\end{array}\right]
```

* $F_2 \leftarrow \frac{1}{3}F_2$
* $F_1 \leftarrow F_1 - F_2$

```math
\left[\begin{array}{ccc|c}
1 & 0 & 0 & 3 \\
0 & 1 & 0 & -6 \\
0 & 0 & 1 & -1
\end{array}\right]
```

**Solución:** $(a, b, c) = (3, -6, -1)$

---

### 47)

```math
\left[\begin{array}{ccc|c}
0 & -3 & -2 & -26 \\
1 & 0 & 2 & 1 \\
2 & -3 & 2 & 3
\end{array}\right]
```

**Operaciones por fila:**
* $F_1 \leftrightarrow F_2$

```math
\left[\begin{array}{ccc|c}
1 & 0 & 2 & 1 \\
0 & -3 & -2 & -26 \\
2 & -3 & 2 & 3
\end{array}\right]
```

* $F_3 \leftarrow F_3 - 2F_1$

```math
\left[\begin{array}{ccc|c}
1 & 0 & 2 & 1 \\
0 & -3 & -2 & -26 \\
0 & -3 & -2 & 1
\end{array}\right]
```

* $F_3 \leftarrow F_3 - F_2$

```math
\left[\begin{array}{ccc|c}
1 & 0 & 2 & 1 \\
0 & -3 & -2 & -26 \\
0 & 0 & 0 & 27
\end{array}\right]
```

**Conclusión:** La última fila indica $0 = 27$, lo cual es una contradicción.
**Solución:** El sistema **no tiene solución** (sistema inconsistente).

---

### 48)

```math
\left[\begin{array}{ccc|c}
3 & 0 & -1 & 8 \\
-2 & 1 & 0 & -5 \\
-3 & -3 & 5 & -1
\end{array}\right]
```

**Operaciones por fila:**
* $F_1 \leftarrow F_1 + F_2$

```math
\left[\begin{array}{ccc|c}
1 & 1 & -1 & 3 \\
-2 & 1 & 0 & -5 \\
-3 & -3 & 5 & -1
\end{array}\right]
```

* $F_2 \leftarrow F_2 + 2F_1$
* $F_3 \leftarrow F_3 + 3F_1$

```math
\left[\begin{array}{ccc|c}
1 & 1 & -1 & 3 \\
0 & 3 & -2 & 1 \\
0 & 0 & 2 & 8
\end{array}\right]
```

* $F_3 \leftarrow \frac{1}{2}F_3$
* $F_2 \leftarrow \frac{1}{3}(F_2 + 2F_3)$

```math
\left[\begin{array}{ccc|c}
1 & 1 & -1 & 3 \\
0 & 1 & 0 & 3 \\
0 & 0 & 1 & 4
\end{array}\right]
```

* $F_1 \leftarrow F_1 - F_2 + F_3$

```math
\left[\begin{array}{ccc|c}
1 & 0 & 0 & 4 \\
0 & 1 & 0 & 3 \\
0 & 0 & 1 & 4
\end{array}\right]
```

**Solución:** $(r, s, t) = (4, 3, 4)$

---

### 49)

```math
\left[\begin{array}{ccc|c}
0 & -6 & 3 & 15 \\
-3 & -6 & 0 & -6 \\
1 & -6 & 4 & 22
\end{array}\right]
```

**Operaciones por fila:**
* $F_1 \leftrightarrow F_3$
* $F_3 \leftarrow \frac{1}{3}F_3$

```math
\left[\begin{array}{ccc|c}
1 & -6 & 4 & 22 \\
-3 & -6 & 0 & -6 \\
0 & -2 & 1 & 5
\end{array}\right]
```

* $F_2 \leftarrow F_2 + 3F_1$

```math
\left[\begin{array}{ccc|c}
1 & -6 & 4 & 22 \\
0 & -24 & 12 & 60 \\
0 & -2 & 1 & 5
\end{array}\right]
```

* $F_2 \leftarrow -\frac{1}{12}F_2$

```math
\left[\begin{array}{ccc|c}
1 & -6 & 4 & 22 \\
0 & 2 & -1 & -5 \\
0 & -2 & 1 & 5
\end{array}\right]
```

* $F_3 \leftarrow F_3 + F_2$
* $F_1 \leftarrow F_1 + 3F_2$
* $F_2 \leftarrow \frac{1}{2}F_2$

```math
\left[\begin{array}{ccc|c}
1 & 0 & 1 & 7 \\
0 & 1 & -\frac{1}{2} & -\frac{5}{2} \\
0 & 0 & 0 & 0
\end{array}\right]
```

**Conclusión:** La última fila es $0 = 0$, por lo que existe un parámetro libre $z = t \in \mathbb{R}$.
**Solución:** Infinitas soluciones:
* $x = 7 - t$
* $y = -\frac{5}{2} + \frac{1}{2}t$
* $z = t$

---

### 50)

```math
\left[\begin{array}{ccc|c}
0 & -3 & 0 & 3 \\
2 & -2 & -6 & -6 \\
5 & 1 & 4 & -21
\end{array}\right]
```

**Operaciones por fila:**
* $F_1 \leftarrow -\frac{1}{3}F_1$
* $F_2 \leftarrow \frac{1}{2}F_2$
* $F_1 \leftrightarrow F_2$

```math
\left[\begin{array}{ccc|c}
1 & -1 & -3 & -3 \\
0 & 1 & 0 & -1 \\
5 & 1 & 4 & -21
\end{array}\right]
```

* $F_3 \leftarrow F_3 - 5F_1$

```math
\left[\begin{array}{ccc|c}
1 & -1 & -3 & -3 \\
0 & 1 & 0 & -1 \\
0 & 6 & 19 & -6
\end{array}\right]
```

* $F_3 \leftarrow F_3 - 6F_2$
* $F_1 \leftarrow F_1 + F_2$

```math
\left[\begin{array}{ccc|c}
1 & 0 & -3 & -4 \\
0 & 1 & 0 & -1 \\
0 & 0 & 19 & 0
\end{array}\right]
```

* $F_3 \leftarrow \frac{1}{19}F_3$
* $F_1 \leftarrow F_1 + 3F_3$

```math
\left[\begin{array}{ccc|c}
1 & 0 & 0 & -4 \\
0 & 1 & 0 & -1 \\
0 & 0 & 1 & 0
\end{array}\right]
```

**Solución:** $(r, s, t) = (-4, -1, 0)$

---

### 51)

```math
\left[\begin{array}{ccc|c}
-5 & 0 & 1 & -16 \\
-2 & 2 & 1 & -7 \\
5 & 2 & 4 & 11
\end{array}\right]
```

**Operaciones por fila:**
* $F_3 \leftarrow F_3 + F_1$
* $F_1 \leftarrow F_1 - 2F_2$

```math
\left[\begin{array}{ccc|c}
-1 & -4 & -1 & -2 \\
-2 & 2 & 1 & -7 \\
0 & 2 & 5 & -5
\end{array}\right]
```

* $F_1 \leftarrow -F_1$
* $F_2 \leftarrow F_2 + 2F_1$

```math
\left[\begin{array}{ccc|c}
1 & 4 & 1 & 2 \\
0 & 10 & 3 & -3 \\
0 & 2 & 5 & -5
\end{array}\right]
```

* $F_2 \leftrightarrow F_3$
* $F_3 \leftarrow F_3 - 5F_2$

```math
\left[\begin{array}{ccc|c}
1 & 4 & 1 & 2 \\
0 & 2 & 5 & -5 \\
0 & 0 & -22 & 22
\end{array}\right]
```

* $F_3 \leftarrow -\frac{1}{22}F_3$
* $F_2 \leftarrow \frac{1}{2}(F_2 - 5F_3)$

```math
\left[\begin{array}{ccc|c}
1 & 4 & 1 & 2 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & -1
\end{array}\right]
```

* $F_1 \leftarrow F_1 - 4F_2 - F_3$

```math
\left[\begin{array}{ccc|c}
1 & 0 & 0 & 3 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & -1
\end{array}\right]
```

**Solución:** $(r, s, t) = (3, 0, -1)$

---

### 52)

```math
\left[\begin{array}{ccc|c}
1 & 1 & -5 & 11 \\
-1 & -2 & -3 & 7 \\
6 & -5 & 0 & 28
\end{array}\right]
```

**Operaciones por fila:**
* $F_2 \leftarrow F_2 + F_1$
* $F_3 \leftarrow F_3 - 6F_1$

```math
\left[\begin{array}{ccc|c}
1 & 1 & -5 & 11 \\
0 & -1 & -8 & 18 \\
0 & -11 & 30 & -38
\end{array}\right]
```

* $F_2 \leftarrow -F_2$
* $F_3 \leftarrow F_3 + 11F_2$

```math
\left[\begin{array}{ccc|c}
1 & 1 & -5 & 11 \\
0 & 1 & 8 & -18 \\
0 & 0 & 118 & -236
\end{array}\right]
```

* $F_3 \leftarrow \frac{1}{118}F_3$

```math
\left[\begin{array}{ccc|c}
1 & 1 & -5 & 11 \\
0 & 1 & 8 & -18 \\
0 & 0 & 1 & -2
\end{array}\right]
```

* $F_2 \leftarrow F_2 - 8F_3$
* $F_1 \leftarrow F_1 + 5F_3$

```math
\left[\begin{array}{ccc|c}
1 & 1 & 0 & 1 \\
0 & 1 & 0 & -2 \\
0 & 0 & 1 & -2
\end{array}\right]
```

* $F_1 \leftarrow F_1 - F_2$

```math
\left[\begin{array}{ccc|c}
1 & 0 & 0 & 3 \\
0 & 1 & 0 & -2 \\
0 & 0 & 1 & -2
\end{array}\right]
```

**Solución:** $(x, y, z) = (3, -2, -2)$
