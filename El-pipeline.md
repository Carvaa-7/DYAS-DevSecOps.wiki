

Este repositorio tiene tres workflows en `.github/workflows/`: `ci.yml` (integración continua), `cd.yml` (despliegue continuo) y `dora.yml` (métricas DORA). La idea central es que **cada control vive en el código del repositorio** (`pom.xml`, `perf/slo.js` y la carpeta `scripts/`) y no en la configuración de GitHub. Por eso un script que falla en mi computador también falla en el pipeline: el resultado es el mismo en los dos lados.

## ci.yml: integración continua

Corre en cada push a una rama distinta de `main` y en cada Pull Request hacia `main`. Tiene cinco jobs independientes. Cada uno puede detener el pipeline por su cuenta y cada uno es un check obligatorio en el ruleset de `main`. En los PR cada job aparece dos veces (`pull_request` y `push`) porque el workflow se dispara por los dos eventos.

| Job | Qué hace | Detiene el pipeline cuando... |
|---|---|---|
| Build, pruebas, cobertura y arquitectura | Compila, corre las 4 reglas de ArchUnit y después `mvn verify` (pruebas unitarias, pruebas de integración con PostgreSQL real vía Testcontainers y cobertura con JaCoCo) | No compila, falla una prueba, se rompe una regla de arquitectura o la cobertura de líneas del paquete `dominio` baja de 80 % |
| SAST (CodeQL) | Analiza mi código fuente sin ejecutarlo y aplica el umbral con `scripts/umbral-sast.sh` | Hay un hallazgo de severidad 7.0 o más que no está tratado en `docs/seguridad.md` |
| SCA (dependencias con Trivy) | Revisa las librerías de terceros que declara el `pom.xml` | Hay una vulnerabilidad HIGH o CRITICAL que ya tiene versión corregida |
| Secretos (Gitleaks) | Revisa el código y **todo el historial** de Git (`fetch-depth: 0`) | Aparece un solo secreto en cualquier commit |
| Imagen Docker y escaneo (Trivy) | Valida el `docker-compose.yml`, construye la imagen, la escanea y genera el SBOM | Hay una vulnerabilidad CRITICAL con corrección dentro de la imagen |

## Los umbrales y por qué existen

| Etapa | Umbral | Por qué |
|---|---|---|
| Reglas de arquitectura | Se viola una de las 4 reglas de ArchUnit | La arquitectura hexagonal solo se mantiene si algo la verifica en cada cambio |
| Cobertura del dominio | Menos de 80 % de líneas (el enunciado exige 70 %) | El dominio concentra las reglas de negocio, así que ahí la cobertura sí importa |
| SAST | Severidad 7.0 o más sin tratar | Alto o crítico no se acepta sin una decisión escrita |
| SCA | HIGH o CRITICAL con corrección | Si ya existe la versión corregida, no hay excusa para no actualizar |
| Secretos | Uno solo | Un secreto expuesto obliga a rotarlo, sin importar cuántos haya |
| Imagen | CRITICAL con corrección | La imagen incluye paquetes del sistema operativo que no elijo yo, así que el umbral es menos estricto |
| Firma de la imagen | No la firmó `cd.yml` de este repositorio | Solo se despliega lo que construyó el propio pipeline |
| Despliegue | Contenedor no sano, prueba de humo fallida, p95 de 500 ms o más, o 1 % o más de errores | Un despliegue no termina cuando el contenedor arranca, sino cuando verifica que funciona |

## cd.yml: despliegue continuo

Corre en cada push a `main` y en cada tag `vX.Y.Z`, y también se puede lanzar a mano con *Run workflow*. Primero llama a `ci.yml` completo; si algo de CI falla, no se publica ni se despliega nada. Después:

1. **Publicar la imagen en GHCR:** construye la imagen, genera el SBOM y la publica en GitHub Container Registry con dos etiquetas, la versión y `sha-<commit>`. Luego firma el digest de la imagen con cosign (firma sin llaves, usando la identidad del workflow). Es el único job con permisos de escritura de paquetes.
2. **Desplegar y verificar:** corre en mi runner autohospedado. Verifica la firma, despliega con Docker Compose usando el digest, ejecuta la prueba de humo y la prueba de carga del SLO con k6. Si algo falla, ejecuta la reversión automática.
3. **Reversión manual:** se lanza con *Run workflow* indicando una etiqueta. Verifica la firma de esa imagen, la despliega y corre la prueba de humo.

<img width="1912" height="862" alt="Dev28" src="https://github.com/user-attachments/assets/eb6b503a-0039-4017-855d-09d99ba6dd7a" />

El workflow guarda sus reportes como artefactos de la corrida. La corrida #5 generó siete: `reporte-imagen`, `reporte-sast`, `reporte-sca`, `reporte-secretos`, `reporte-slo`, `reportes-pruebas` y `sbom-imagen`. El `reporte-slo` es el que usa k6 para dejar constancia de los umbrales del SLO.

<img width="1540" height="531" alt="image" src="https://github.com/user-attachments/assets/9d9ae309-8a9f-4d5e-8df3-724cafc8eb12" />

## dora.yml: métricas DORA

Calcula frecuencia de despliegue, tiempo de espera de los cambios, tasa de fallos y tiempo de restauración a partir del historial de `cd.yml`. Corre cada lunes o a mano y solo lee, no despliega. Los resultados están en la página [Despliegue](Despliegue).

## Protección de main

El ruleset `proteger-main` está activo, apunta a la rama por defecto y la lista de bypass está vacía. Exige un Pull Request con 1 aprobación, los 5 checks de CI en verde y bloquea los force push.
<img width="1885" height="852" alt="Dev2" src="https://github.com/user-attachments/assets/35c11cf9-f884-42e1-8922-346036f4d456" />
<img width="1917" height="951" alt="Dev3" src="https://github.com/user-attachments/assets/ea115705-2c34-4f7e-b04a-cb5f97b61d69" />
<img width="1917" height="840" alt="Dev4" src="https://github.com/user-attachments/assets/0b693d13-215c-4770-bb7d-744b0f089c6c" />



Con el ruleset activo, un PR no se puede fusionar si no cumple. Así se ve un PR con todos los checks en verde, pero bloqueado por falta de aprobación:


<img width="972" height="640" alt="Dev10" src="https://github.com/user-attachments/assets/86eb809a-e00e-4999-999b-bb5e170e8534" />


**Nota honesta:** trabajé solo en este taller, y GitHub no deja aprobar el propio Pull Request. Por eso los PR #4 y #9 los fusioné con los 11 checks en verde pero sin la aprobación de otra persona. En un equipo, esa aprobación la daría otro integrante. Los PR de los ejercicios (#5 a #8) sí quedaron bloqueados y los cerré sin fusionar.

<img width="1342" height="612" alt="image" src="https://github.com/user-attachments/assets/f82862aa-ee76-4fb3-ba0a-e4a9afeee6da" />

## Dependabot

`.github/dependabot.yml` configura actualizaciones semanales de Maven, Docker, Docker Compose y GitHub Actions. Ya abrió Pull Requests: subir Spring Boot de 4.1.1 a 4.1.2, y las imágenes base de `eclipse-temurin` y `maven`. Cada uno de esos PR pasó por el mismo CI.

<img width="1351" height="847" alt="dev1" src="https://github.com/user-attachments/assets/e5bae80b-fb61-491d-84ee-0fdd09c441e4" />

<img width="856" height="332" alt="image" src="https://github.com/user-attachments/assets/590f43b4-020e-41d2-9d77-2dfd20e21e15" />