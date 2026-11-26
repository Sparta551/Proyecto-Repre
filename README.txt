==============================================================================
 MAGIC CHESS - Proyecto final
 Representación y solución automática de problemas
 Universidad del Rosario - Escuela de Ingeniería, Ciencia y Tecnología
 Autores: Camilo Perdomo, Juan Fajardo
==============================================================================

DESCRIPCIÓN
-----------
Versión simplificada del videojuego Magic Chess para dos jugadores. Cada
jugador compra unidades en una tienda de 3 fichas, las combina para subirlas
de nivel y las despliega en un tablero de capacidad creciente. Las unidades
son de agua, fuego o planta (agua vence a fuego, fuego a planta y planta a
agua). Al final de cada ronda gana el equipo de mayor poder:

    P = (suma de P_i * S_i) * E

donde P_i es el poder base de la unidad, S_i el multiplicador de sinergia
(1.2 con 2 fichas diferentes del mismo elemento, 1.5 con 3 o más) y E = 2 si
hay ventaja elemental. El perdedor pierde una vida; cada jugador empieza con
5 vidas.

Se implementaron tres agentes para la fase de preparación de cada ronda:

  1. Heurística    - Reglas ordenadas por prioridad (combinar, desplegar,
                     reemplazar, comprar, renovar, terminar), guiadas por el
                     cálculo del poder. Tiene 4 perfiles: agresivo,
                     equilibrado, ahorro y combos.
  2. Backtracking  - Búsqueda exhaustiva en profundidad con retroceso sobre
                     todas las acciones del turno, con poda de estados
                     repetidos. Encuentra el plan óptimo del turno.
  3. Q-learning    - Aprendizaje por refuerzo tabular. En cada ronda elige
                     qué perfil heurístico usar según un estado abstracto
                     (etapa, vidas, oro, fuerza relativa).


ESTRUCTURA DEL PROYECTO
-----------------------
  magic_chess_env.py         Ambiente: reglas, economía, tienda y combate.
  agentes.py                 Los tres agentes y las funciones de experimento
                             (comparar, torneo, entrenar Q-learning).
  utils.py                   Constantes, métricas, agente aleatorio, colores
                             y utilidades compartidas.
  magic_chess_gui.py         Interfaz gráfica en pygame.
  qtabla.json                Tabla Q ya entrenada (la usa el agente
                             Q-learning).
  comparacion_agentes.ipynb  Notebook con los experimentos y las gráficas.
  figuras/                   Gráficas de los resultados del notebook.
  requirements.txt           Dependencias.


REQUISITOS E INSTALACIÓN
------------------------
Se necesita Python 3.14 (Python 3.10 o superior también debería funcionar).

  1. (Opcional) Crear y activar un entorno virtual:
         python -m venv .venv
         .venv\Scripts\activate          (Windows)
         source .venv/bin/activate       (Linux / macOS)

  2. Instalar las dependencias:
         pip install -r requirements.txt

Nota: se usa pygame-ce (Community Edition) porque el paquete "pygame"
clásico no tiene instalador oficial para Python 3.14. El código no cambia:
pygame-ce también se importa con "import pygame". No instale "pygame" y
"pygame-ce" a la vez.

El ambiente y los agentes no necesitan paquetes externos; pygame solo hace
falta para la interfaz, y numpy/pandas/matplotlib/notebook solo para el
notebook.


USO
---
Interfaz gráfica:
    python magic_chess_gui.py [semilla]

  Modos: automático (dos agentes) o manual (usted controla al jugador de
  abajo con el mouse contra un agente).

  Controles con el mouse (modo manual):
    clic en una carta de la tienda ..... comprar
    clic en una unidad de la banca ..... desplegar en el tablero
    clic en una unidad del tablero ..... devolver a la banca
    botones Renovar / Combinar / Terminar turno

  Teclado:
    Espacio         reproducir / pausar
    Flechas         retroceder / avanzar un paso
    Inicio / Fin    ir al primer / último estado
    + / -           velocidad
    M               cambiar modo
    D               cambiar dificultad
    N               nueva partida
    Esc             salir

Experimentos desde la consola:
    python agentes.py comparar          Los tres algoritmos resuelven el
                                        mismo turno de ejemplo.
    python agentes.py torneo 50         Torneo entre los agentes (50
                                        partidas por emparejamiento).
    python agentes.py entrenar 3000     Entrena Q-learning con 3000 partidas
                                        y sobrescribe qtabla.json.

Prueba rápida del ambiente (dos agentes aleatorios):
    python magic_chess_env.py

Notebook de comparación:
    jupyter notebook comparacion_agentes.ipynb

  Ejecuta dos experimentos con dificultad normal y semilla 0:
    - Partidas completas: 100 partidas por emparejamiento, todos contra
      todos (incluye un agente aleatorio como línea base).
    - Un mismo turno: 100 turnos fijos resueltos por los tres algoritmos
      para medir optimalidad, brecha, tiempo y nodos.
  Guarda resultados_partidas.csv, resultados_turno.csv y resumen_agentes.csv.


RESULTADOS PRINCIPALES
----------------------
  Agente         Victorias   Turnos óptimos   Tiempo por turno
  Backtracking     90,7 %         100 %            19,1 ms
  Heurística       56,3 %          37 %            0,31 ms
  Q-learning       52,0 %          36 %            0,38 ms
  Aleatorio         1,0 %           -                 -


USO DE INTELIGENCIA ARTIFICIAL
------------------------------
Se usó IA generativa como apoyo para corregir errores en el código, realizar
la interfaz gráfica, elaborar el notebook de comparación y corregir la
redacción del informe.
