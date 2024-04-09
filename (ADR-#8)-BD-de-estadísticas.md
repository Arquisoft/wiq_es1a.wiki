# ADR #8: BD de estadísticas
El proyecto almacenaba los datos de las partidas en la BD de los usuarios y las calculaba en local, pero consideramos este planteamiento ineficiente ante grandes volúmenes de usuarios.

## Decisión
Hemos decidido migrar las estadísticas a una BD aparte y almacenarlas ahí.

## Justificación
Se ha decidido así debido a que lo consideramos mucho más eficiente y no requiere cambiar mucho en el código.

## Estado
Aceptada

## Consecuencias
Se van a almacenar las estadísticas en una BD aparte.