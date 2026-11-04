# Reversión
Revertir significa volver a desplegar la versión anterior cuando la nueva falla. Como las imágenes son inmutables (`sha-<commit>`), basta con desplegar de nuevo la etiqueta de la versión buena, sin reconstruir nada.

## Cómo está implementada

- **Reversión automática:** si algo falla en el job "Desplegar y verificar" (contenedor no sano, prueba de humo o SLO), `cd.yml` ejecuta `scripts/rollback.sh` y vuelve a la versión anterior.
- **Reversión manual:** *Actions → CD → Run workflow* indicando una etiqueta (por ejemplo `sha-788439c`). El job "Reversión manual" verifica la firma de esa imagen, la despliega y ejecuta la prueba de humo.

Los datos de PostgreSQL no se pierden: la reversión cambia la imagen de la aplicación, no el volumen de la base de datos.

## Evidencia: reversión manual a sha-788439c

Lancé el workflow CD a mano (corrida #4) con la etiqueta `sha-788439c`, la versión de la primera corrida de CD. Solo corrió el job "Reversión manual" (15 s); el resto de jobs se saltó, como debe ser.

> **[SS: Dev26]** Corrida de CD #4 lanzada a mano, con "Reversión manual" en verde.

El detalle del job muestra los tres pasos:

1. **Verificación de la firma:** la identidad esperada es `cd.yml` de este repositorio desde `main` o un tag, y el resultado es "Firma válida" para esa imagen.
2. **Re-despliegue:** `rollback.sh` descarga la imagen por digest y la despliega. En la tabla de contenedores se ve que `reservas-app-1` se recreó hace pocos minutos, mientras `reservas-postgres-1` sigue corriendo desde hace días: la base de datos no se tocó.
3. **Prueba de humo de la versión anterior:** "Prueba de humo superada", con la versión desplegada `1.0.0+sha.788439c`, 401 sin credenciales, y crear, consultar y cancelar reserva en verde.

> **[SS: Dev31]** Job "Reversión manual" con la firma válida, el re-despliegue y la prueba de humo superada.

Y desde el navegador, el sistema responde con la versión anterior:

> **[SS: Dev27]** `localhost:8090/actuator/info` con `1.0.0+sha.788439c`.

Más tarde, el merge del PR #9 desplegó de nuevo la versión nueva (ver la sección de `v1.1.0` en la página [Despliegue](Despliegue)).

## Por qué funciona

- Las etiquetas `sha-<commit>` nunca cambian: siempre son la misma imagen.
- Antes de desplegar, se verifica que la firma sea del pipeline, también al revertir. Así nadie puede colar otra imagen con una etiqueta que parezca legítima.
- La prueba de humo comprueba la **versión** que quedó corriendo, no solo que el contenedor esté vivo.