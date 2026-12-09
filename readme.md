# Network Randomization en CartPole-v1

Código fuente de la replicación experimental de *Network Randomization* para la materia **Simulación [TB028]** (FIUBA).

## Instalación de dependencias

```bash
pip install gymnasium torch numpy matplotlib
```

## Ejecución

Correr el script principal:

```bash
python experimento_cartpole_nr.py
```

### Salida generada

Al finalizar, el script imprime en consola las tablas comparativas de evaluación entre **PPO Estándar** y **PPO + NR** (desempeño por dominio, sensibilidad del estimador de Monte Carlo y robustez frente a ruido gaussiano de `0%` a `30%`) y guarda los siguientes gráficos en el directorio de trabajo:

* `recompensas_entrenamiento.png`: evolución de la recompensa acumulada durante el entrenamiento sobre 3 semillas.
* `comparacion_dominios.png`: comparación de recompensa media y desviación estándar entre semillas en los distintos dominios.
* `efecto_monte_carlo.png`: sensibilidad respecto de la cantidad de muestras $M$ en el Dominio Nuevo C.
* `robustez_ruido_gaussiano.png`: desempeño frente a niveles crecientes de ruido gaussiano aditivo en las observaciones.