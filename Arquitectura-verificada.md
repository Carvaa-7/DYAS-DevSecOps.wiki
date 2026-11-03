La arquitectura del servicio es hexagonal (puertos y adaptadores) y está documentada en `docs/adr/ADR-001-arquitectura-hexagonal.md`. En vez de confiar en que alguien la respete, el pipeline la verifica con pruebas automáticas. A este tipo de prueba se le llama función de aptitud: no revisa la lógica de negocio sino una propiedad de la arquitectura.

## Las reglas de ArchUnit

`ArquitecturaTest.java` tiene 4 reglas. Si se viola cualquiera, falla el job "Build, pruebas, cobertura y arquitectura".

| Regla | Qué verifica |
|---|---|
| `dominioNoDependeDeCapasExternas` | El dominio no usa `aplicacion`, `adaptadores` ni `configuracion` |
| `dominioNoDependeDeFrameworks` | El dominio no usa Spring, JPA, Hibernate, Bean Validation ni Jackson |
| `aplicacionSoloDependeDelDominioYDeSusPuertos` | La aplicación solo usa el dominio, sus puertos y `java.*` |
| `adaptadoresAisladosEntreSi` | Los adaptadores dependen hacia adentro y no se conocen entre sí |

## Ejecución en rojo (Ejercicio 3)

En la rama `ejercicio-3-arquitectura` abrí el PR #7. Cambié, en `Reserva.java`, la validación de `registradaPor` por `StringUtils.hasText` de Spring. El código compila y las pruebas de negocio pasan, pero el dominio quedó dependiendo de Spring.

El job de build falló. El log indica que se violó la regla `dominioNoDependeDeFrameworks`: el método `Reserva.nueva(...)` llama a `org.springframework.util.StringUtils.hasText` en `Reserva.java`. Como el job de build falló, el job de imagen se saltó.


<img width="1692" height="760" alt="Dev22" src="https://github.com/user-attachments/assets/b35e59ec-5291-4ddc-9c5b-786165eef68e" />

<img width="1912" height="942" alt="Dev23" src="https://github.com/user-attachments/assets/044ec135-653f-4504-aa98-980471fbde34" />



## Recuperación

Para corregirlo hice un `git revert` del commit del ejercicio y lo subí a la misma rama. El PR volvió a quedar con los 11 checks en verde.

<img width="1902" height="937" alt="Dev24" src="https://github.com/user-attachments/assets/275ddb01-6b62-4bc8-bddd-36591b7608d1" />


Cerré el PR sin fusionarlo.

## El SLO con k6

El SLO se escribe como umbrales en `perf/slo.js`: el 95 % de las peticiones responde en menos de 500 ms y menos del 1 % falla. La prueba genera 20 iteraciones por segundo durante 30 segundos contra el sistema ya desplegado, y corre dentro del job "Desplegar y verificar". Si un umbral no se cumple, k6 termina con código 99 y el pipeline falla.

En mi despliegue el resultado fue:

- p95 = 20.25 ms (el umbral es 500 ms).
- 0.00 % de peticiones fallidas (el umbral es 1 %).
- 836 de 836 verificaciones exitosas.

<img width="1907" height="962" alt="Dev14" src="https://github.com/user-attachments/assets/db69a627-c82e-4d79-8187-1ae0e46959b9" />
