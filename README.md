# LASERON

Programa para Windows que controla por WiFi grabadoras y cortadoras láser de 2 ejes con
**FluidNC** o GRBL 1.1.

> **Versión beta.** Se probó sobre todo con un simulador; varias funciones todavía no se probaron
> en una máquina real. Un láser puede causar incendios y lesiones en los ojos: usalo bajo tu
> responsabilidad.

## Descarga

**[Descargar para Windows](https://github.com/DearFenix/LASERON/releases/latest)**: bajá el `.zip`,
descomprimilo completo y abrí `LASERON.exe`. No hace falta instalar nada.

- [Manual de uso (PDF)](Manual_LASERON.pdf)
- [Video de demostración](LASERON_demo.mp4) (de una versión anterior: no muestra todas las funciones)

## Qué hace esta versión

**Archivos que abre**
- Imágenes: JPG, PNG, BMP, GIF, TIF y WEBP.
- Dibujos vectoriales: SVG y DXF.
- Circuitos impresos: Gerber con taladros, incluso el `.zip` o la carpeta de salida de Altium.
  Genera una imagen por capa de cobre, con los agujeros; la capa inferior sale espejada.

**Preparar el trabajo**
- Mover, escalar, girar, espejar y duplicar sobre la mesa, con reglas en milímetros.
- Varios dibujos a la vez, cada uno con sus ajustes y con la opción de procesarlo o no.
- Pincel de tamaño ajustable para excluir zonas del grabado y del corte.

**Modos**
- **Grabar:** barrido horizontal, vertical o cruzado, con varias pasadas, en escala de grises,
  blanco y negro o tramado.
- **Cortar:** en imágenes, por el centro del trazo (sin doble línea) o por la silueta exterior;
  en SVG y DXF, por las líneas del dibujo.
- **Grabar y cortar:** primero graba todo y después corta.
- **Isla:** quema solo una franja en el borde del trazo, hacia fuera o hacia dentro, desde 0,1 mm.

**Control de la máquina**
- Conexión por WiFi (TCP o WebSocket) o por cable USB.
- Home, movimientos manuales, **Centrar** (recorre el contorno del trabajo) y **Seguimiento**
  (la cabeza va donde hacés clic).
- Simulación en pantalla antes de iniciar, sin mover la máquina.
- Pausa, reanudar y detener. También permite guardar el G-code.

**Envío cuidado**
- No llena el buffer de la placa y espera la confirmación de cada orden.
- Ante un error, una alarma o un corte de conexión, detiene el trabajo y avisa.
- Usa potencia dinámica (M4) por defecto; la potencia constante (M3) es opcional.

## Lo que todavía no hace
- Guardar proyectos (la ubicación y los ajustes se pierden al cerrar).
- Retomar un trabajo detenido.
- Compensar el ancho del haz al cortar.
- Abrir textos de SVG o DXF sin convertirlos antes a trayectos.

## Requisitos
- Windows de 64 bits.
- Grabadora de 2 ejes con FluidNC o GRBL 1.1 en modo láser.

## Seguridad
Usá gafas adecuadas para tu láser, ventilá el lugar, no dejes la máquina sola y tené a mano un
corte de energía físico.

## Apoyá el proyecto
☕ Si LASERON te sirve, [invitame un cafecito](https://cafecito.app/albertocasatti).

## Licencia y agradecimiento
(c) 2026 DearFenix. El programa se entrega sin ninguna garantía. Usa Qt y PySide6 bajo LGPL-3.0;
los avisos de todos los componentes están en la carpeta `LICENCIAS` del `.zip`.

Gracias al equipo de [FluidNC](https://github.com/bdring/FluidNC) por una magnífica herramienta.
