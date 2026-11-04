El despliegue es continuo: cada cambio que pasa CI en `main` (o cada tag `vX.Y.Z`) se publica, se firma y se despliega solo en mi máquina, y solo se da por bueno si pasa la prueba de humo y el SLO.

## El runner autohospedado

El job de despliegue corre en un runner de GitHub Actions que registré en mi portátil (`Carvaslaptop`), con las etiquetas `self-hosted`, `Linux`, `X64` y `dyas`. El workflow busca justamente un runner con esas etiquetas. El runner se conecta a GitHub (conexión saliente) y pregunta si hay trabajos para él, así que no abrí ningún puerto de entrada.

<img width="1907" height="677" alt="Dev7" src="https://github.com/user-attachments/assets/db196f53-14fc-4291-a52c-2c5a916ca02c" />


## Environment, secretos y variables

Configuré el environment de despliegue con tres secretos (`POSTGRES_PASSWORD`, `GESTOR_CLAVE` y `CONSULTA_CLAVE`) y cinco variables (`POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO` y `APP_URL`). Los valores de los secretos no se pueden volver a leer en GitHub y en los logs aparecen como `***`. Además, la variable de repositorio `DESPLIEGUE = activo` habilita los jobs del runner.

<img width="1417" height="742" alt="Dev8" src="https://github.com/user-attachments/assets/7af7fd27-1173-4015-89f7-11bc3354c343" />

<img width="1032" height="172" alt="Dev9" src="https://github.com/user-attachments/assets/984bfea0-db59-4525-8ef9-4efdc6fdd3f2" />

## La imagen en GHCR

El job "Publicar la imagen en GHCR" sube la imagen a `ghcr.io/carvaa-7/dyas-devsecops` con dos etiquetas: la versión del `pom.xml` (por ejemplo `1.1.0`) y `sha-<commit>`. La etiqueta con el SHA es inmutable: siempre apunta a la misma imagen, por eso el despliegue y la reversión se hacen con ella (y con el digest) y nunca con `latest`.

<img width="1907" height="863" alt="image" src="https://github.com/user-attachments/assets/7660c1d3-64f9-470a-8be1-e53ebd08704e" />


## Una ejecución de despliegue paso a paso

Esta es la corrida de CD #2, que salió del merge del PR #4 (commit `c13804b`).

**1. Verificar la firma de la imagen.** Antes de desplegar, `verificar-firma.sh` comprueba con cosign que la imagen la firmó el workflow `cd.yml` de este repositorio. El log termina con "Firma válida" y la referencia por digest (`@sha256:...`).

<img width="1912" height="826" alt="Dev12" src="https://github.com/user-attachments/assets/a5d3ebd7-d8ba-4963-b5a8-e8cdc67d95d2" />

**2. Desplegar con Docker Compose.** La imagen se despliega por digest. PostgreSQL y la aplicación quedan en estado *healthy*.

**3. Prueba de humo.** Confirma lo esencial: el servicio está sano, responde la versión esperada (`1.0.0+sha.c13804b`), una petición sin credenciales responde 401, y el flujo principal funciona (crear, consultar y cancelar una reserva). Termina con "Prueba de humo superada".

<img width="1902" height="825" alt="Dev13" src="https://github.com/user-attachments/assets/03dc8a58-b85c-49d5-b353-cca307f4a4f2" />

**4. Prueba de carga del SLO.** p95 de 20.25 ms, 0 % de errores. Detalle en [Arquitectura verificada](Arquitectura-verificada).

<img width="1907" height="962" alt="Dev14" src="https://github.com/user-attachments/assets/7b36770c-4cf8-4ef3-bc28-875a4cfc1733" />

**Comprobación en mi máquina:** el sistema responde en `localhost:8090` con la versión desplegada, y `docker ps` muestra los dos contenedores sanos corriendo la imagen `sha-c13804b`.

<img width="1462" height="237" alt="Dev15" src="https://github.com/user-attachments/assets/43cb1b86-48a5-44bc-84b8-de637915a747" />

## Despliegue de una versión con tag (v1.1.0)

Para publicar una versión subí `<version>` a 1.1.0 en el `pom.xml` (PR #9), lo fusioné y creé el tag `v1.1.0`. El merge disparó CD en `main` (corrida #5), y el tag disparó otra corrida (#6) sobre el mismo commit `a18c579`. Ambas terminaron en verde.

<img width="1912" height="862" alt="Dev28" src="https://github.com/user-attachments/assets/c115e3e5-15a9-4d8d-9c96-6ad7b5b97335" />

<img width="1173" height="601" alt="image" src="https://github.com/user-attachments/assets/6c3ba224-4d1e-4255-9e85-ed3d218c7896" />

Y el sistema quedó corriendo la versión nueva:

<img width="1285" height="72" alt="Dev29" src="https://github.com/user-attachments/assets/a29516e3-25c7-46cc-a828-25fa974d7509" />


## Seguridad del runner

El runner ejecuta en mi máquina lo que diga el workflow. Si cualquiera pudiera abrir un Pull Request que cambie `runs-on` a `self-hosted`, podría ejecutar comandos en mi portátil. Para reducir ese riesgo el job de despliegue solo corre en `main`, en los tags y en la reversión manual: en los Pull Request nunca se ejecuta (los PR de los ejercicios no tuvieron job de despliegue). Además, `main` está protegida por el ruleset. Más detalle en la [Reflexión final](Reflexion-final).

