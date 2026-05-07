# tarea-6.1-ejercicio2


import numpy as np
import matplotlib.pyplot as plt

# Parámetros del problema
g = 9.81       # gravedad (m/s^2)
m = 2.0        # masa (kg)
k = 0.5        # coeficiente de fricción (kg/s)
t0, tf = 0, 10 # intervalo de tiempo (s)
n = 50         # número de pasos
h = (tf - t0)/n  # tamaño de paso

# Método de Euler
t = np.linspace(t0, tf, n+1)
v = np.zeros(n+1)
v[0] = 0  # condición inicial

for i in range(n):
    v[i+1] = v[i] + h*(g - (k/m)*v[i])

# Solución analítica
v_exact = (m*g/k)*(1 - np.exp(-(k/m)*t))

# Gráfica comparativa
plt.figure(figsize=(8,5))
plt.plot(t, v, 'o-', label="Euler", color="blue")
plt.plot(t, v_exact, '-', label="Analítica", color="red")
plt.xlabel("Tiempo (s)")
plt.ylabel("Velocidad (m/s)")
plt.title("Método de Euler - Caída libre con resistencia del aire")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("caida_libre_euler.png")
plt.show()

# Resultados en puntos clave
print(f"Velocidad en t=2s (Euler): {v[int(2/h)]:.2f} m/s | Analítica: {v_exact[int(2/h)]:.2f} m/s")
print(f"Velocidad en t=5s (Euler): {v[int(5/h)]:.2f} m/s | Analítica: {v_exact[int(5/h)]:.2f} m/s")
print(f"Velocidad en t=10s (Euler): {v[-1]:.2f} m/s | Analítica: {v_exact[-1]:.2f} m/s")
