# Procedimiento para edición de sitio web
> Nota: Esta guía fue hecha para explicarle a las personas que aun no tienen mucha experiencia utilizando Github sobre cómo proponer cambios al sitio web.
> Si ya cuentas con experiencia en Github, favor saltarse esta sección y ver la sección de [buenas prácticas](buenas-practicas.md).

Dos formas para editar contenido. Abajo se describe el método para personas que deseen contribuir pero aun no son miembros de este repositorio. Para los miembros del repositorio, se detalla en la página [editando en un branch](editando-en-un-branch.md)


# Realizando un fork
En resumen, se puede contribuir haciendo un **fork** del repositorio, editando y realizando un pull request para proponer los cambios. 

## Creamos el fork
1- Entrando al repositorio [web3ni.github.io](https://github.com/Web3NI/web3ni.github.io) hacemos click en el botón derecho de **Fork**

<kbd>
<img src="images/realizando-fork.png" />
</kbd>

|![Realizando un fork](images/realizando-fork.png)|
|-|




2- Si tenemos más de una cuenta, nos pregunta donde deseamos crear el fork. En este caso, seleccionamos nuestra cuenta personal.

> ![Ubicación del fork](images/ubicacion-fork.png)


## Editamos nuestra copia del sitio web ubicado en nuestro repositorio
3- Una vez realizado el fork, vemos que contamos con una copia del repositorio en nuestra cuenta personal indicado por el mensaje: **forked from: Web3NI/web3ni.github.io** 


> ![Fork listo](images/fork-listo.png)


4- Ahora podemos editar en nuestra copia del sitio web haciendo click en el botón de edición:

> ![Edición Readme.md](images/edicion-readme.png)

> Nota: El contenido del sitio web se encuentra bajo el directorio **/docs**. Como manera de ejemplo, editaremos el archivo **README** el cual no forma parte del sitio web, pero igualmente el procedimiento para editar y publicar cualquier archivo del repositorio es el mismo.

Con esto se nos abre el modo de edición. El contenido lo editamos utilizando [Markdown](https://platzi.com/tutoriales/1650-prework/5836-guia-de-uso-de-markdown-herramienta-de-conversion-de-texto-a-html/) que es una forma sencilla de darle formato a páginas web:

> ![Edición Readme.md](images/edicion-readme-2.png)

## Guardamos los cambios con un commit

5- Una vez que hayamos realizado los cambios, vamos a la parte inferior de la página de edición y vemos que nos da opción para **Commit changes**. 

Aquí es donde **comentamos** sobre los cambios que estamos proponiendo. El mensaje y descripción deben de contener suficiente información para dar a entender los cambios que estamos solicitando realizar.

1. **Mensaje**: Se escribe un mensaje corto sobre los cambios.
2.  **Descripción**: Brindar más información sobre los cambios propuestos. No debe de ser un párrafo grande pero debe de contener suficiente información para dar a entender el cambio propuesto.
3. **Branch**: Dónde estamos sugiriendo el cambio. En este caso y en la mayoría de ediciones pequeñas se estará haciendo commit en el branch **main**. Si estaremos realizando distintos cambios en distintas secciones, es buena práctica trabajarlos en distintos "branches" o ramas. Ver la sección de [buenas prácticas](buenas-practicas.md) para más información.
4. **Commit**: Realizamos el "commit" de los cambios, con esto queda n guardados los cambios realizados.

> ![Realizar commit](images/commit.png)

Con esto hemos realizado cambios a **nuestra copia** del sitio web. Ahora necesitamos enviar estos cambios al **repositorio original** para que queden publicada.

## Proponemos nuestros cambios al repositorio original del sitio web por medio de un pull request
6- Ahora que realizamos cambios en nuestro repositorio que contiene una copia del sitio web, es momento de proponer estos cambios para que sean incorporados en el sitio web principal. 

Para esto realizamos un **pull request**, que es básicamente una solicitud para copiar los cambios de nuestro repositorio personal hacia el repositorio original.

Revisando nuestro repositorio personal vemos ahora que tenemos un cambio nuevo con el mensaje: "this branch is **1 commit ahead of Web3NI:main**". Básicamente esto dice que tenemos un cambio realizado ("commit") en nuestro repositorio que no se encuentra en el repositorio principal.

> ![](images/commit-ahead.png)

Para realizar el **Pull request** hacemos click en **Contribute** y después en **Open pull request**.

> ![Open pull request](images/open-pull-request.png)

7- Cuando abrimos el **pull request** vemos un resumen de los cambios. 

> ![Create pull request](images/create-pull-request.png)

Revisamos que:
1. Estaremos realizando un pull reqest desde nuestro repositorio personal hacia el repositorio original del sitio web de Web3NI.
2. Los commits que estamos proponiendo con nuestros cambios son los correctos.
3. Revisamos los archivos con los cambios y modificaciones que realizamos.

Una vez que todo está correcto:

4. Creamos el pull request como tal

Nos abre para agregar comentarios adicionales si queremos agregar algo adicional como información de los cambios propuestos.

> ![Create pull request](images/create-pull-request-2.png)

## Seguimiento del pull request
8- Con eso queda listo el pull request, a los administradores del sitio web les llega la solicitud del pull request, revisar los cambios realizados, pueden comentar sobre ese pull request por si se requiere mayor aclaración y finalmente aprobar los cambios para incorporarlos en el sitio web.

> ![Pull request listo](images/pull-request-listo.png)
