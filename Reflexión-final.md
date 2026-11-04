# Reflexión final

## 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

Cada uno mira un eslabón distinto:

- **SAST** analiza el código que yo escribí, sin ejecutarlo. Ejemplo en mi proyecto: CodeQL marcó el CSRF desactivado en `SeguridadConfig.java` (H-01). El problema está en una decisión mía de configuración.
- **SCA** analiza las librerías de terceros y sus versiones. Ejemplo: `commons-text 1.9` con CVE-2022-42889. El problema no está en mi código sino en lo que importé, y se arregla subiendo la versión.
- **El escaneo de la imagen** analiza lo que realmente va a correr: el sistema operativo base y todos los `.jar` empaquetados. Ejemplo: en el PR #5 el mismo `commons-text` falló también aquí porque quedó dentro del `.jar` de la imagen. Además, la imagen trae paquetes de Ubuntu que yo no elegí y que Dependabot me ayuda a mantener actualizando la imagen base `eclipse-temurin`.

Ninguno reemplaza a los otros: en el PR #5 el SAST, los secretos y el build estaban en verde y aun así el cambio era peligroso.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque un secreto borrado sigue existiendo en el historial. Lo comprobé en el PR #6: después de eliminar la llave de `application.properties` en un segundo commit, Gitleaks escaneó 12 commits y volvió a encontrarla en el commit `f490b8c`. Cualquiera que clone el repositorio puede recorrer los commits y leerla. Por eso, con un secreto real, el procedimiento correcto es **rotarlo** (invalidarlo y emitir uno nuevo) y no solo borrarlo. Y por eso es un control "a la izquierda": detectarlo en el PR cuesta minutos, mientras que descubrirlo en producción obliga a revisar accesos y cambiar credenciales.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecería?

Las dependencias las elijo yo y puedo actualizarlas cuando quiera, así que pedir cero HIGH o CRITICAL con corrección es razonable. La imagen, en cambio, trae decenas de paquetes del sistema operativo que no controlo, y muchos reportes HIGH no tienen corrección todavía o no son explotables en mi contexto. Si el gate bloqueara por todo eso, el pipeline pasaría en rojo por cosas fuera de mi alcance, y la gente terminaría ignorando o desactivando el control.

En este proyecto lo mantendría en CRITICAL con corrección, pero revisaría el reporte completo (`trivy-imagen.json`, con todas las severidades) de forma periódica y dejaría que Dependabot mantenga fresca la imagen base. Lo endurecería a HIGH cuando el equipo tenga la costumbre de mantener la base actualizada y el ruido sea bajo.

## 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigué?

El runner ejecuta en mi propio computador lo que diga el workflow. Si alguien lograra cambiar un workflow (por ejemplo, un Pull Request que ponga `runs-on: self-hosted`), podría ejecutar comandos en mi máquina, con acceso a Docker y a mis archivos.

Lo mitigué así: el job de despliegue solo corre en `main`, en tags y en la reversión manual, nunca en un Pull Request; `main` está protegida por el ruleset (PR, checks obligatorios y sin force push); los secretos de despliegue están en un environment y no en el código; y el despliegue solo acepta imágenes firmadas por el propio workflow.

Una limitación honesta: mi runner está en mi portátil de uso diario. Lo ideal sería una máquina o VM dedicada al despliegue, para que un problema en el runner no afecte mis archivos personales.

## 5. ¿Qué tendría que cambiar para pasar de despliegue continuo a entrega continua?

En el despliegue continuo cada cambio que pasa el pipeline se despliega solo. En la entrega continua cada cambio queda listo, pero alguien decide cuándo desplegarlo. Para pasar a entrega continua bastaría con agregar **Required reviewers** al environment de despliegue en *Settings → Environments*: cada ejecución del job "Desplegar y verificar" quedaría en espera hasta que una persona autorizada la apruebe. La imagen ya se publicó y se firmó antes, y el despliegue esperaría esa decisión humana. Como trabajo solo, tendría que ser yo mismo el revisor, así que en la práctica el cambio sería de proceso más que de control.

## 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

Evita el de alguien con una credencial del registro que sube su propia imagen con una etiqueta que parece legítima (por ejemplo `sha-manual` o el mismo `sha-` de una versión buena). Esa imagen puede estar limpia de vulnerabilidades conocidas, así que Trivy la aprobaría, pero igual puede contener código malicioso. Lo que la delata es que **no la firmó el workflow `cd.yml` de este repositorio**: `verificar-firma.sh` revisa la identidad de quien firmó, no el contenido, y rechaza el despliegue. Es defensa de la cadena de suministro: el escaneo responde "¿tiene vulnerabilidades conocidas?", y la firma responde "¿la construyó quien debía?".

## Lo que aprendí y cómo lo conecto con el proyecto del curso

- **Los controles deben ser código versionado**, con los mismos scripts en local y en el pipeline. Así el resultado no depende de la máquina de nadie.
- **Cada control mira algo distinto**, y por eso hacen falta los cuatro: un PR puede estar en verde en tres de ellos y fallar el cuarto.
- **Un despliegue no termina cuando el contenedor arranca**, sino cuando pasa la firma, la prueba de humo y el SLO, y existe una forma probada de volver atrás.
- **Las reglas de arquitectura que no se escriben como prueba dependen de la suerte.** Para el Proyecto 3 voy a llevar al menos dos reglas de mi ADR a ArchUnit (o la herramienta equivalente de mi lenguaje) y mi SLO a umbrales de k6.
- **Trabajar solo tiene un costo**: no puedo cumplir la regla de la aprobación de otra persona, y por eso la documenté con honestidad en vez de esconderla.