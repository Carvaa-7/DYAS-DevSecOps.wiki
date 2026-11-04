# Controles de seguridad

El pipeline tiene cuatro controles de seguridad automáticos. Los dos primeros miran lo que yo escribo y lo que importo, el tercero mira el historial y el cuarto mira lo que realmente va a correr.

| Control | Qué analiza | Herramienta | Hallazgo en mi proyecto |
|---|---|---|---|
| SAST | Mi código fuente, sin ejecutarlo | CodeQL | CSRF desactivado en `SeguridadConfig.java` (H-01, severidad 8.8) |
| SCA | Las librerías de terceros | Trivy (`fs`) y Dependabot | `commons-text 1.9` con CVE-2022-42889 (ejercicio 1) |
| Secretos | El código y todo el historial de Git | Gitleaks | Llave de API en `application.properties` (ejercicio 2) |
| Imagen | El sistema operativo y las librerías dentro de la imagen | Trivy (`image`) | El mismo `.jar` vulnerable, ya empaquetado dentro de la imagen (ejercicio 1) |

Para cada ejercicio trabajé en una rama aparte, abrí el Pull Request, revisé qué job falló y por qué, y lo cerré sin fusionar.

## Ejercicio 1: dependencia con una vulnerabilidad conocida (PR #5)

Agregué `commons-text 1.9` al `pom.xml`. Fallaron **SCA** e **Imagen** (cuatro checks, porque cada uno corre en `pull_request` y en `push`). Los demás controles (build, SAST y secretos) siguieron en verde, porque cada uno mira algo distinto.

El log de SCA muestra una vulnerabilidad CRITICAL, **CVE-2022-42889**, en `org.apache.commons:commons-text` 1.9, con corrección disponible en la 1.10.0 (ejecución remota de código por interpolación de variables). El job de imagen también falló, porque el `.jar` con la librería vulnerable quedó dentro de la imagen.


<img width="1917" height="937" alt="Dev16" src="https://github.com/user-attachments/assets/6197d64c-ac46-4569-97d0-202e3ce8cf96" />

<img width="1912" height="846" alt="Dev17" src="https://github.com/user-attachments/assets/0e77f26c-4949-41ea-aa6e-5773d93eec39" />


## Ejercicio 2: una llave en un archivo de configuración (PR #6)

Agregué una llave de API inventada (`notificaciones.api-key`) en la línea 36 de `src/main/resources/application.properties` y la subí en un commit. Falló **Secretos (Gitleaks)**: regla `generic-api-key`, entropía 3.608459, en el commit `f490b8c`. Gitleaks escaneó 10 commits y encontró 1 secreto.

<img width="1902" height="837" alt="Dev18" src="https://github.com/user-attachments/assets/01f445bf-76d6-4bbf-9de9-10610a017cd3" />

<img width="1910" height="842" alt="Dev19" src="https://github.com/user-attachments/assets/fd6169b8-48ab-4ab5-9490-8c45fdad78ab" />



Después borré la línea en otro commit y subí el cambio al mismo PR. El check **siguió fallando**: Gitleaks ahora escaneó 12 commits y volvió a encontrar el mismo secreto en el commit `f490b8c`. Aunque el archivo ya no tenga la llave, sigue en el historial de Git, y cualquiera que clone el repositorio puede verla.

![Uploading Dev20.png…]()


<img width="1911" height="925" alt="Dev21" src="https://github.com/user-attachments/assets/60ddf91a-6859-42ea-91a4-f8c7851d7da9" />



Con un secreto real, borrar la línea no sirve: hay que **rotarlo** (invalidarlo y generar uno nuevo) y, si hace falta, reescribir el historial.

## Ejercicio 3: regla de arquitectura rota (PR #7)

Este ejercicio está explicado con sus capturas en la página [Arquitectura verificada](Arquitectura-verificada).

## Ejercicio 4: un hallazgo de SAST sin tratar (PR #8)

CodeQL encuentra en el proyecto un hallazgo real, `java/spring-disabled-csrf-protection` (severidad 8.8) en `SeguridadConfig.java:47`, que aparece en la pestaña *Security* de GitHub.

<img width="1505" height="395" alt="Dev5" src="https://github.com/user-attachments/assets/a691ab34-2c39-4d62-88e5-ba99337dbb46" />


Lo traté como **riesgo aceptado (H-01)** y lo registré en `docs/seguridad.md` y en `.github/codeql/excepciones-sast.txt`. La justificación está en el propio código: es una API sin sesiones ni cookies que solo acepta JSON y usa HTTP Basic, así que el ataque de CSRF (que depende de que el navegador envíe cookies automáticamente) no aplica. En GitHub descarté la alerta (*Dismissed*).


<img width="1876" height="870" alt="Dev6" src="https://github.com/user-attachments/assets/6ecd7df6-154d-463b-83a7-179ddad3b41a" />

<!-- PENDIENTE: verifica que al descartar la alerta pusiste la misma justificación de docs/seguridad.md (razón "Won't fix"). -->

Para el ejercicio, en el PR #8 borré de `excepciones-sast.txt` la línea del hallazgo H-01. Sin esa excepción registrada, el hallazgo quedó "sin tratar", y falló **SAST (CodeQL)** mientras los otros 9 checks seguían en verde.

<img width="1910" height="852" alt="Dev25" src="https://github.com/user-attachments/assets/47a14bbb-30aa-44de-a587-45aa695ca0a9" />


## Dependabot

Además de los gates del pipeline, Dependabot revisa las dependencias cada semana y abre Pull Requests de actualización (Spring Boot, imagen base de Java e imagen de Maven). Ver la página [El pipeline](El-pipeline) para las capturas.

## Los PR de los ejercicios quedaron bloqueados

En todos los casos el ruleset de `main` mostró "Merging is blocked", y cerré los PR #5 a #8 sin fusionarlos.

<img width="1895" height="711" alt="image" src="https://github.com/user-attachments/assets/6781d026-2b0b-4314-9702-fbd671559728" />