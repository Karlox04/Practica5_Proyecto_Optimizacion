# Optimizacion de escena para VR



## Entorno FAB utilizado

* Nombre: DetectiveOffice
* Creador: Anatolii Umanets
* Licencia: Fab Standard License (Licencia Estandar)
* Enlace: https://www.fab.com/listings/82fea2b7-ffde-4a9f-9ec7-17faa7504477
* Formato: Unreal Engine 5.8

## Metricas



Sin optimizar:

FPS => 130,13

CPU (ms)=> 7,38

GPU (ms)=> 5,42

Draws => 5,97

Triangulos dibujados => 931

Memoria de texturas => 2,41 GB



Optimizado:

FPS => 215,71

CPU (ms)=> 4,62

GPU (ms)=> 3,23

Draws => 3,14

Triangulos Dibujados => 418

Memoria de texturas => 227 MB



## Tecnicas aplicadas (un commit por tecnica)

1. Iluminacion bakeada: luces estaticas, Lumen desactivado.
2. Texturas reducidas: reducción de las texturas 4k originales.
3. Reduccion de draw calls: mallas fusionadas.
4. LODs configurados: Nanite desactivado, LODs generados que cambian según la distancia.

## Capturas

### Antes (escena-inicial)

![Escena sin optimizar](docs/captura_antes.png)

### Despues (main)

![Escena optimizada](docs/captura_despues.png)



