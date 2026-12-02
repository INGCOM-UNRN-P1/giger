# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **cfg**: giger cfg, grafo de flujo de control con código inalcanzable y bucles infinitos (Ola 19, QoL #423) (`107581f`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`0e25628`)

### Corregido

- **mensajes**: unificar términos con el apunte (lazo, tiempo límite, falla) (`27beefb`)
- **plugin**: informar a ripley la versión real de giger (`3ea053e`)

### Documentación

- **readme**: actualizar información de contacto (`b316ea7`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`8d62b00`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`9b4c50e`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`8f9588c`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`478afd0`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`22a3012`)
- **deps**: apuntar yutani a INGCOM-UNRN (`b71a359`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`db60cb4`)
- **ruff**: exigir las reglas B (bugbear, sin B008) (`398cd46`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`a9011a7`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`4981ec1`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`86edf87`)

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`5bc913c`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`747f047`)
- incorporar manual de uso integral y referencia tecnica (giger) (`f836d14`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`4556bbc`)
