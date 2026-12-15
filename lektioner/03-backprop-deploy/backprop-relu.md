# Backpropagation med ReLU: regneeksempel

> Konverteret fra Google Docs ("Back Propagation with ReLU"). Netværksdiagrammet er ikke med. Original: [Google Docs](https://docs.google.com/document/d/1-Km5KaZ4prJNwC7vgh1JipKX84E1YL-sCf4OkVJATgw/edit)

Netværk: 2 inputs (x1 = 0.1, x2 = 0.9) → 2 skjulte neuroner → 1 output. Target d3 = 0.9, learning rate η = 0.25.

## Forward pass (summering → aktivering)

```
v1 = 1*b1 + x1*w11 + x2*w12 = 0.1 + 0.1*(-0.2) + 0.9*0.1 = 0.17   → y1 = ReLU(0.17)  = 0.17
v2 = 1*b2 + x1*w21 + x2*w22 = 0.1 + 0.1*(-0.1) + 0.9*0.3 = 0.36   → y2 = ReLU(0.36)  = 0.36
v3 = 1*b3 + y1*w31 + y2*w32 = 0.2 + 0.17*0.2   + 0.36*0.3 = 0.342 → y3 = ReLU(0.342) = 0.342

error = d3 - y3 = 0.9 - 0.342 = 0.558
```

## Backward pass

**Trin 1: lokale gradienter.** ReLU' = 1 for positive v.
```
δo1 = 1 * error          = 0.558    (gradient = error her)
δh1 = 1 * δo1 * w31      = 0.1116
δh2 = 1 * δo1 * w32      = 0.1674
```

**Trin 2 (basis): opdatér vægte**
```
w(n+1) = w(n) + η * δ(n) * y

w31 = 0.2  + 0.25 * 0.558  * 0.17 = 0.2237
w11 = -0.2 + 0.25 * 0.1116 * 0.1  = -0.1972
```

**Trin 2 (med momentum α)**
```
w(n+1) = w(n) + α * w(n-1) + η * δ(n) * y
```
Med α = 0.0001 bliver resultatet næsten det samme her.

> Det her er svaret på eksamensspørgsmålet "Hvordan udregnes en ny vægt?"
