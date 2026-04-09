# ♟️ Chess Game in Python

Un juego de ajedrez completo desarrollado en Python con Pygame.

## 🎮 Características

- ✅ Tablero de ajedrez 8x8
- ✅ Todas las piezas: Peón, Caballo, Alfil, Torre, Reina, Rey
- ✅ Movimientos válidos para cada pieza
- ✅ Sistema de turnos (Blanco y Negro)
- ✅ Interfaz gráfica con Pygame
- ✅ Selección de piezas y visualización de movimientos posibles

## 📋 Requisitos

- Python 3.7+
- Pygame 2.5.2+

## 🚀 Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/Ogro11/Juego.git
cd Juego
```

2. Instala las dependencias:
```bash
pip install -r requirements.txt
```

## 🎯 Cómo jugar

Ejecuta el juego:
```bash
python main.py
```

### Controles

- **Click izquierdo**: Selecciona una pieza o muévela a un destino
- **R**: Reinicia el juego
- **Cerrar ventana**: Salir del juego

## 📝 Reglas implementadas

- Movimientos válidos para cada tipo de pieza
- Los peones pueden moverse 1 o 2 casillas desde su posición inicial
- Los peones capturan en diagonal
- Las piezas no pueden ocupar el mismo espacio que otra pieza aliada
- Sistema de turnos alternos

## 🛠️ Estructura del proyecto

```
Juego/
├── main.py          # Punto de entrada del juego
├── game.py          # Lógica principal del juego
├── board.py         # Lógica del tablero
├── piece.py         # Definición de piezas
├── requirements.txt # Dependencias
└── README.md        # Este archivo
```

## 🎨 Interfaz

- Tablero con colores tradicionales de ajedrez
- Piezas representadas con símbolos Unicode
- Casillas amarillas para piezas seleccionadas
- Puntos verdes para mostrar movimientos posibles

## 🔮 Futuras mejoras

- Implementar jaque y jaque mate
- Sistema de captura de piezas
- Enroque
- Paso al paso (en passant)
- Coronación de peón
- Historial de movimientos
- Guardado de partidas
- Inteligencia artificial (IA)
- Temporizador para partidas rápidas
- Sonidos y efectos visuales

## 📄 Licencia

Este proyecto es de código abierto.

¡Disfruta jugando ajedrez! ♚