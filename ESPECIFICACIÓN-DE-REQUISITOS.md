## 1. ESPECIFICACIÓN DE REQUISITOS.
Disponemos de los siguientes requisitos, tomados del cliente, y que procederemos a redactar:

 _**RFS.01.** Debe dar soporte a añadir nuevas canciones y álbumes con sus precios correspondientes para ser compradas tanto individualmente como en el álbum en el que han sido publicadas._

Al servidor podrán añadirse objetos “canción” y objetos “álbum”, donde los últimos se componen de los primeros. Por lo cual, con la compra de un álbum, se compran las x canciones que contenga el álbum. También puede comprarse canciones individuales.
     Entonces, el cliente podrá ver sus canciones, donde aparecerán todas, y según álbumes, donde las anteriores de ordenarán en vistas de contenedores que serán los propios álbumes.

 _**RFS.02.** Debe dar soporte para modificar los metadatos de las canciones, así como el precio._

De una canción los atributos precio y metadatos podrán modificarse.

 _**RFS.03.** Debe dar soporte para eliminar canciones y álbumes._

Podrán eliminarse canciones individualmente y álbumes, lo que implica que todas las canciones que contenga éste se eliminarán individualmente.

 _**RFS.04.** Debe dar soporte para buscar canciones por álbumes, artistas, y/o título._

Habrá 3 tipos de consultas a la base de datos almacenada en el servidor para la búsqueda de canciones: por nombre de álbum (album.nombre), artista(s) (artista.nombre), y título (cancion.titulo) pudiéndose combinar entre ellas.

 _**RFS.05.** Debe dar soporte a la creación de usuarios de forma automática y manual._

Se podrá crear usuarios manualmente por el usuario (mediante un formulario donde rellene sus datos y posteriormente se almacenen en nuestra bdd), o se pueden generar usuarios genéricos que accederán a la aplicación según con los privilegios que tenga dicha plantilla. A mayores privilegios, mayor pago deberá hacer el cliente, al igual que en la generación manual.

 _**RFS.06.** Debe dar soporte a la adquisición de productos (álbumes o canciones) por parte de los usuarios, manteniendo una lista de quién ha comprado qué, y de permitir los pagos a través de cadenas de pago (tipo PayP*l)._

Como ya se habrá mencionado, el usuario dispondrá de un apartado sobre elementos comprados. Para permitir los pagos habrá que conseguir acuerdos con las distintas cadenas de pago. Opciones a discutir en el futuro.

 _**RFS.07.** Debe dar soporte a la eliminación de usuarios._

Los usuarios pueden eliminarse, por tanto, se efectuará el cobro de los servicios que falten por pagar y se liberará de la memoria de nuestro servidor.

 _**RFS.08.** Debe dar soporte al envío de mensajes a los usuarios._

Cada usuario tendrá una bandeja de mensajes. Un usuario escribirá un mensaje a un receptor, y la aplicación se debe encargar de buscar la bandeja de mensajes de dicho receptor y depositarla allí. Esta información se irá eliminando de la memoria con un plazo de 30 días desde la recepción del mensaje.

 _**RFC.01.** Debe permitir gestionar la creación y login de los usuarios._

En la aplicación del cliente lo primero que verá será una ventana de login, que a su vez puede hacer de formulario de registro si aún no está en nuestra bdd. Con ello entrará en la aplicación.

 _**RFC.02.** Debe dar soporte a la adquisición de canciones y/o álbumes, lo que implica gestionar también los pagos correspondientes._

Se podrán comprar canciones y álbumes, lo que implica que se confirme y efectúe el pago de dichos elementos con la información de la cuenta de dicho cliente.

 _**RFC.03.** Debe dar soporte a la reproducción de canciones y álbumes, bien en streaming, bien desde archivos guardados en el dispositivo cuando éste permita almacenamiento._

Las canciones se reproducen en streaming, desde nuestro almacenamiento, por medio de la red. Se enviarán por tcp, sin pérdida de datos, y previendo las canciones que va a escuchar, es decir, el cliente cargará en la memoria temporal de la aplicación entre 2 y 3 canciones, la actual y las siguientes para mejorar el rendimiento. 

 _**RFC.04.** Debe dar soporte al borrado y modificación de las listas de canciones._

Se podrán crear listas de canciones a partir de las compradas, por lo tanto, se podrán introducir en ellas nuevas canciones y eliminar otras, siempre teniendo en cuenta que se trata de eliminar de la lista. El usuario podrá acceder a todas sus canciones estén o no en una lista.

