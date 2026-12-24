# Rule of Rose Camera Mod

Cámara al hombro y primera persona para **Rule of Rose** (PS2) en PCSX2.

**Autor:** ALL44

## Funciones

- Cámara al hombro que sigue y gira con Jennifer, con movimiento suavizado.
- Modo primera persona.
- Giro y mirada con la palanca derecha.
- Cambio de vista y de hombro desde el mando, sin reiniciar.
- Al abrir puertas vuelve a la cámara original y después recupera tu vista.
- Funciona como un archivo `.pnach`, sin programas externos.

## Compatibilidad

| Dato | Valor |
|---|---|
| Versión | PAL (Europa) |
| Número de serie | SLES-54218 |
| CRC | 52585249 |
| Emulador | PCSX2 2.x |
| Mando | Probado con mando de PS4 |

No funciona con las versiones de Estados Unidos ni de Japón.

## Instalación
[Uploading SLES-54218_52585249.zip…]()

1. Guarda tu partida en la tarjeta de memoria.
2. Copia `SLES-54218_52585249.pnach` en la carpeta de trucos de PCSX2
   (**Ajustes → Carpetas → Trucos**).
3. Haz clic derecho en el juego → **Propiedades → Trucos** y activa los trucos.
4. Marca **solo una** opción:
   - **Camara con mando A**
   - **Camara con mando B**: úsala si con la A la cámara ve a Jennifer de frente.
5. Inicia el juego.

## Controles

| Control | Acción |
|---|---|
| R3 | Al hombro → primera persona → cámara original |
| L3 | Cambiar de hombro (vista al hombro) |
| Palanca derecha ← → | Girar |
| Palanca derecha ↑ ↓ | Mirar arriba o abajo |

Al soltar la palanca, la cámara se queda donde la dejaste y vuelve a seguir
a Jennifer cuando ella camina.

## Limitaciones conocidas (algunas se estan trabajando)

- La cámara no detecta paredes: puede atravesarlas y mostrar zonas sin dibujar.
- Después de una cinemática o de cargar partida, la cámara puede quedarse en
  original. Pulsa **R3** (o espera unos 20 segundos).
- No está comprobado que las cinemáticas usen la cámara original.
- Los controles de movimiento dependen de la cámara, así que al girar la
  vista cambia un poco la forma de moverse.

## Desinstalación

Desmarca el truco y **reinicia el juego**. No cargues un estado guardado
(*save state*) creado con el parche activo, porque conserva el código.

## Créditos

- **ALL44**: mod de cámara para la versión PAL.
- [PS2 Cam Acolyte](https://github.com/moonlessformless/ps2_cam_acolyte), de
  **Moonless Formless**: formato del bloque de cámara.

Proyecto no oficial hecho por un aficionado. No incluye el juego ni archivos
del juego; necesitas tu propia copia.
