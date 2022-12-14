# Ficheros importantes

## config.service.ts
Ruta: https://github.com/helio-ecosystem/helio-frontend/blob/main/src/app/services/config.service.ts

Este servicio realiza el mapeo de la configuración de la aplicación a través del fichero /assets/config.json.

## settings.service.ts
Ruta: https://github.com/helio-ecosystem/helio-frontend/blob/main/src/app/services/settings.service.ts

Aquí se define la versión de la aplicación y en qué modo se ha arrancado consultando al servicio config.service.ts.

## menu.service.ts
Ruta: https://github.com/helio-ecosystem/helio-frontend/blob/main/src/app/services/menu.service.ts

Este servicio es el responsable de crear las opciones del menú de cada modo de funcionamiento. La idea principal es que al crear una nueva sección, esta se cree su módulo correspondiente y que tenga los atributos ```section``` y ```uri``` para poder utilizarlo en esta parte. Además de las secciones, también inicializa las secciones disponibles para cada modo, de esta forma, si se accede a una sección que no le pertenece, lanzará un error 404.


## routes.ts
Ruta: https://github.com/helio-ecosystem/helio-frontend/blob/main/src/app/routes/routes.ts

Este fichero contiene todas las rutas de la aplicación, y para ello, se gestionan a través de los módulos de cada componente. Si al acceder a una ruta esta no existe, se notifica un error 404.


## Ficheros de despliegue /assets/config.json
Ruta: https://github.com/helio-ecosystem/helio-frontend/blob/main/src/assets/config.json y https://github.com/helio-ecosystem/helio-frontend/blob/main/src/assets/config.template.json

Este fichero es especial, ya que contiene el resultado final de las variables sobreescritas a partir del fichero config.template.json mediante las variables que se definen en el fichero de despliegue .yml. Esto no se puede realizar a través de los ficheros .env que contiene la aplicación debido a que la construcción de la aplicación al generar la imagen de docker se realiza con un perfil y genera todos los ficheros finales, salvo los ficheros que se encuentra en el directorio ```assets```.

# Procedimiento para agregar una nueva sección
1. En el directorio [components](https://github.com/helio-ecosystem/helio-frontend/tree/main/src/app/components) crear el directorio de la nueva sección.
2. Dentro del directorio creado, crear su módulo correspondiente (similar al módulo de otra sección). Este módulo debe tener los atributos ```section``` y ```uri``` y los respectivos ficheros.
3. En el módulo [components.module.ts](https://github.com/helio-ecosystem/helio-frontend/blob/main/src/app/components/components.module.ts) agregar el módulo creado anteriormente.
4. Agregar la ruta de la sección en el fichero [routes.ts](https://github.com/helio-ecosystem/helio-frontend/blob/main/src/app/routes/routes.ts).
5. Agregar la sección al menú que corresponda con el modo de funcionamiento en el fichero [menu.service.ts](https://github.com/helio-ecosystem/helio-frontend/blob/main/src/app/services/menu.service.ts).

Nota: Si esta sección nueva utiliza servicios diferentes a los que ya existen, crearlos en el directorio de [services](https://github.com/helio-ecosystem/helio-frontend/tree/main/src/app/services).

# Despliegue de una nueva versión
Ruta: https://github.com/helio-ecosystem/helio-frontend/blob/main/deployment.sh

Cada vez que se necesite subir una nueva versión se deberá de ejecutar este fichero introduciendo la nueva versión de la aplicación. Será necesario modificar la cuenta de docker hub que toque.
