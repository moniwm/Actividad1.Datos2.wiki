En esta actividad se logró integrar el presente repositorio con Travis CI, Heroku y Sonar Cloud de tal forma que cada vez que se haga un push de un commit se haga un build exitoso en travis y al mismo tiempo se logre hacer un despliegue en Heroku y se analice el código en Sonar Cloud. Para ello, en el repositorio fue necesario crear un archivo .travis.yml el cual se puede observar en la siguiente imagen: https://github.com/moniwm/Actividad1.Datos2/blob/master/images/SS%20travis.yml%20content.png

Como se puede observar en la imagen anterior, el archivo .travis.yml contiene información sobre el lenguaje de programación que se está usando, y los entornos con los que se desea hacer el "building", despliegue y pruebas, así como otros parámetros.

A continuación se muestran imágenes que demuestran el correcto funcionamiento de la integración.

![](https://github.com/moniwm/Actividad1.Datos2/blob/master/images/Travis.png)

![](https://github.com/moniwm/Actividad1.Datos2/blob/master/images/Heroku.png)

![](https://github.com/moniwm/Actividad1.Datos2/blob/master/images/Sonar%20Cloud.png)

En la siguiente imagen se puede observar como se realizó un GET request utilizando el link de deploy de Heroku.

![](https://github.com/moniwm/Actividad1.Datos2/blob/master/images/Postman%20GET-v1.png)

En la siguiente imagen se puede observar como seguidamente se realizó un POST request utilizando el link de deploy de Heroku.

![](https://github.com/moniwm/Actividad1.Datos2/blob/master/images/Postman%20POST.png)

Por último, la siguiente imagen muestra un GET request para comprobar que se realizó correctamente el POST

![](https://github.com/moniwm/Actividad1.Datos2/blob/master/images/Postman%20GET%20-v2.png)

