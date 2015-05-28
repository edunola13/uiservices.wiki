Los Servicios de interfaz de usuario son un conjunto de tecnologías y soluciones que permiten tener componentes de interfaz de usuario centralizados en un único lugar, lo cual permitirá el desarrollo de la interfaz de una manera rápida y fácil y que al mismo tiempo pueda reutilizarse en distintas aplicaciones para ganar grandes tiempos en desarrollo.

Las Interfaces de usuario son por lo general-hechas a mano y carecen de la flexibilidad y la reutilización, lo que consume tiempo y dinero en el desarrollo. 

Definimos componentes (UI) web, como componentes de software, que proporcionan los medios para la interacción persona-ordenador en un navegador. Por lo tanto, el modelo de componentes y la composición subyacente se basa en tecnologías Web, en lugar de un lenguaje de programación.

Se podria decir que ya existen numerosos componentes y modelos de composición para la web. Pero el problema con client-side como con server-side es que todos ellos implementan sus propias interfaces y modelos de comunicación.

Cada UIC contiene al menos una configuración, un contenido y una descripción de la interfaz.

Mediante el uso de servicios para componer una interfaz de usuario basada en la web facilitamos la reutilización, personalización e independencia tecnológica. Hacemos esto mediante la encapsulación de componentes genéricos reutilizables de la interfaz de usuario web (UIC), su implementación distribuida como los llamados Servicios de la interfaz de usuario (UIS) y su sensibilidad al contexto, la invocación dinámica, la configuración y la integración en una interfaz de usuario basada en web homogénea.

Una parte integral del concepto son los servicios de Interfaz de Usuario - Servicios (Web) que proporcionan, componentes de interfaz de usuario configurables genéricos.

Los servicios de la interfaz de usuario son los responsables de la distribución y el suministro independiente de la tecnología de los componentes de la interfaz de usuario. Ellos permiten a los diseñadores de interfaz de usuario desplegar y proporcionar los componentes individuales de interfaz de usuario de una manera muy fácil. Por lo tanto, el desarrollo y diseño de interfaz de usuario puede ser totalmente disociado con la ayuda de los servicios, su combinación resulta en una aplicación compuesta.

Para que los servicios UI se puedan implementar correctamente se necesitan 2 tipos de aplicaciones. Por un lado el servidor UI donde se definirán los componentes, temas y javascripts asociados a un proyecto. Y por otro lado una aplicación cliente que consuma los servicios UI, ya sea mediante una API o mediante servicios web (REST).

Actualmente el proyecto UI Services en su versión 1.0 provee las siguientes aplicaciones:
Servidor UI: Este servidor UI es una aplicacion en la que se van a poder ir agregando distintos proyectos, dentro de cada proyecto se definirán los componentes, temas y javascripts asociados. Una vez definidos los proyectos y sus componentes la aplicacion los pone disponible para que sean consumidos por una aplicacion cliente.
APIs: Las APIs actualmente desarrolladas para Java y PHP son las encargadas de facilitar el uso de los componentes definidos en el Servidor UI. Para lograr esto, por un lado las APIs presentan una interfaz de acceso sencilla a los componentes y por otro lado estas se comunicaran con el servidor para solicitar la definición de los componentes utilizados, ejecutar los mismos e imprimirlos según la configuración actual definida por el usuario.
Builder HTML: El Builder HTML es una aplicacion que permitirá a un usuario armar su propia UI mediante los componentes definidos en el Servidor UI y otras opciones que provee el Builder. Esta aplicación consumirá directamente los componentes mediante servicios web de tipo REST mediante JavaScript.

Servidor UI
Antes de empezar a definir la aplicación/sistema hay que decir que esta desarrollado sobre el lenguaje de programación PHP. El mismo se eligió por 4 razones:
Nos permite una gran libertad en el manejo de variables al tener los tipos de las variables dinámicas.
Una aplicación PHP es muy fácil mantener en un servidor.
Contar con Enola PHP (Framework PHP) el cual facilita mucho el desarrollo de la aplicación.
Contar con Twig (Manejador de plantillas) el cual nos facilita el armado de las vistas.

La aplicación se encuentra desarrollada sobre una versión modificada de Enola PHP. Este framework nos permite una manera fácil de definir controladores que luego puedan representar fácilmente los puntos de acceso al servidor. Además de esto permite definir todo vía archivos JSON. También nos permite definir nuevas librerías que luego son muy fáciles de usar.

Para más información de Enola PHP www.edunola.com.ar/enolaphp

También como se dijo utilizamos Twig que ya viene integrado con Enola PHP por lo que es muy simple de utilizar. Este lo utilizamos para definir los componentes e imprimirlos cuando se le solicita al servidor.

Para el resto de la documentación se considera que usted conoce el framework Enola PHP y el manejador de plantillas Twig.
Proyectos

Ahora yendo de lleno a la aplicacion, ésta permitirá que se agreguen proyectos, luego para cada proyecto definiremos componentes, temas y javaScripts. Estos en conjunto formaran una interfaz de usuario estandarizada y reusable lista para consumir.

Dentro del servidor se pueden desarrollar varios proyectos y entre ellos son totalmente independientes. Por ejemplo, por un lado podemos tener un proyecto de Bootstrap3 y por otro lado uno de Bootstrap2, cada uno definirá sus propios, componentes, temas y javascript.

A la hora de crear un proyecto se debe agregar en el archivo de configuración “projects.json”, en este definiremos cada uno de los proyectos indicando nombre, archivo de configuración propio, ambiente y versión. Además se debe definir qué proyecto actúa como default.

Una vez que el proyecto se agregó, se debe crear el archivo propio de configuración donde se indicarán los componentes, los temas, los javascripts y la carpeta base dentro de la carpeta especifica(componentes, themes y javascripts) dentro view. Para cada componente, tema y javascript definido se indica su propia carpeta dentro de la anterior definida.
Componentes
Los componentes deben encontrarse en la carpeta “view/components/baseProyecto/carpetaPropia” y el nombre debe mapear con el definido en el archivo de configuracion del proyecto.

Los componentes que se definan van a tener 2 capacidades:
Imprimirse: El componente recibirá una configuración y en base a ella armara el componente HTML correspondiente.
Definirse: El componente devuelve su definición para que luego las APIs según las configuraciones del usuario para cada componente sepan cómo transformarlo en un componente HTML.

Los componentes son desarrollados sobre plantillas Twig, ya que twig nos provee varias características que facilitan varias sentidos en el servidor:
En caso de que se le solicite al servidor devolver el componente impreso solo es necesario llamar a la plantilla utilizando Twig pasandole los parametros correctamente.
La herencia de componentes se realiza mediante las características que provee el manejador de plantillas Twig.
Es muy facil de leer y modificar una plantilla Twig.

Los componentes (por defecto) se encuentran desarrollados de una manera tal que permiten la herencia entre ellos facilitando mucho la creación de un componente que tenga características similares a otro ya existente. Uno también puede crear un nuevo componente y definirlo como un componente final.

Por último, los componentes pueden ser estáticos o compuestos. Los estáticos no aceptan otros componentes mientras que los compuestos sí. Para realizar un componentes compuesto lo único que se debe hacer es definir en que lugar de la plantilla se van a agregar hijos mediante una variable, de la siguiente forma:
{{childComponents | raw }}

La capacidad de los componentes de imprimirse y definirse no debe definirse cada vez que uno desarrolla un componente si no que a través de la característica de Components que nos provee Enola PHP, creamos un Component (ui_component) que va a realizar toda esta funcionalidad en base a los parámetros pasados. Este va a recibir el componente que se desea tratar y en base a los demas parametros va a identificar automáticamente si se trata de una definición del componente o si se desea imprimir el mismo en base a valores actuales.

Para imprimir el componente es muy simple, lo único que se hace es llamar directamente mediante Twig al témplate correspondiente del componente con los datos correspondiente y este devolverá el HTML correspondiente.

Para devolver la definición es más complejo. Lo que se hace es recorrer el témplate del componente viendo si este contiene o no un padre y se va armando el “código” para las APIs. Una vez terminado todo el proceso se devuelve el código a las APIs. Desde acá se encargan las APIs.
Estandarización de Componentes
La idea es tener los componentes que realizan la misma funcionalidad en diferentes proyectos se llamen igual, compartan las mismas variables y la misma lógica. Entonces antes de definir un componente nuevo definimos lo que sería nuestro estándar para ese componente y de ahí luego siempre lo creamos con la misma lógica en los diferentes proyectos. Esto es principalmente para que luego en las APIs solo exista un método “input” (por ejemplo) que reciba los mismos parámetros y arme con la misma lógica el componente independientemente del proyecto seteado actualmente. Digamos se abstrae del proyecto actual.

Por ejemplo, si creamos un proyecto Bootstrap2 y dentro de los componentes definimos uno “input” el cual ya existe en Bootstrap3 habría que crearlo con las mismas variables y la misma logica asi esto luego es imperceptible para las APIs. La API va a cargar el componente según el componente según el proyecto actual seteado pero a la hora de armarlo y configurarlo no le importa cual de los 2 este armando.

En caso de armar un nuevo componente que es totalmente nuevo y no tiene asociado ninguno debemos actualizar la API y definir un estándar para el mismo en caso de que otro proyecto desee crearlo.
Temas
Los temas deben encontrarse en la carpeta “view/theme/baseProyecto/carpetaPropia” y el nombre debe mapear con el definido en el archivo de configuración del proyecto.

Dentro de un mismo proyecto uno puede tener varios temas. Tambien se podria tener un tema base y otras que aumenten este mismo de diferentes maneras. Luego uno puede contar con varias aplicaciones y estas pueden usar los mismos componentes pero con un estilo diferente por lo tanto uno puede definir distintos temas. Al definir un tema definimos una plantilla con todas las CSSs correspondiente.

Los temas son definidos en plantillas Twig en el cual se indican los recursos CSSs utilizados.

Los temas solo tendrán la capacidad de imprimirse ya que todo su contenido actualmente debe ser todo estático.
JavaScript
Los javascripts deben encontrarse en la carpeta “view/javascript/baseProyecto/carpetaPropia” y el nombre debe mapear con el definido en el archivo de configuración del proyecto.

Dentro de un mismo proyecto uno puede tener varios JavaScript. Tambien se podria tener un tema base y otras que aumenten este mismo de diferentes maneras. Luego uno puede contar con varias aplicaciones y estas pueden usar los mismos componentes pero con un comportamiento diferente por lo tanto uno puede definir distintos JavaScript. Al definir un JavaScript definimos una plantilla con todas los archivos .js correspondientes.

Los javascripts son definidos en plantillas Twig en el cual se indican los recursos .js utilizados.

Los javascripts solo tendrán la capacidad de imprimirse ya que todo su contenido actualmente debe ser todo estático.
Puntos de Acceso al Servidor
El servidor presenta 5 puntos de acceso (servicios) para que se comuniquen con él. Mediante estos 5 puntos de acceso provee toda la funcionalidad para que se cumpla el término de servicios de interfaz de usuario.
Component Service
Este punto de acceso está disponible en la uri “componente” y responde solo al método POST de HTTP cuando se le envían datos de tipo JSON y su respuesta es de tipo HTML.

Este punto de acceso del servidor imprime un componente con o sin sub componentes en base a datos enviados por el cliente. El formato de los datos JSON debe soportar esta estructura:
{
    "nombre": "componente",
    "configuracion":{
        "var1": "valor",
        "var2": "valor2"
    },
    "datos":{
        "var1": "valor",
        "var2": "valor2"
    }
    "componentes":[
        {
            "nombre": "componente",
            "datos":{
                "var1": "valor",
                "var2": "valor2"
            },
            "componentes":[
                {
                    "nombre": "componente",
                    "datos":{
                        "var1": "valor",
                        "var2": "valor2"
                    },
                }
            ]
        },
        {
            "nombre": "componente",
            "configuracion":{
                "var1": "valor",
                "var2": "valor2"
            }
        }
    ]
}

Para cada componente se define nombre, configuracion, datos y componentes. Dentro de componentes puede ver múltiples iteraciones de componentes. Solo puede haber un componente Raíz. Digamos solo un padre de todos los demás sub-componentes.

Para realizar la impresion del componente con todos sus sub-componentes (si es que tiene) este recorre el archivo JSON de forma PostOrden, digamos primero imprimimos los hijos y luego llamamos a los compuestos para que incluyan a sus hijos. Para cada componente esto se realiza llamando al componente “ui_component” (provisto por el servidor) que es donde el controlador delega el trabajo para cada componente.
ComponentDefinition
Este punto de acceso está disponible en la uri “componenteDefinition” y responde solo al método GET de HTTP y se le deben enviar el nombre del proyecto (opcional, en caso de que no enviarse se usa el por defecto) y el nombre del componente.

El servidor recibe vía REST el pedido de definición de un componente y llamando al correspondiente componente devuelve la Pre-Compilación del mismo. Esto se realiza llamando al componente “ui_component” (provisto por el servidor) que es donde el controlador delega el trabajo para cada componente.
Theme
Este punto de acceso está disponible en la uri “theme” y responde solo al método GET de HTTP y se le deben enviar el nombre del proyecto (opcional, en caso de que no enviarse se usa el por defecto) y el nombre del theme.

El servidor recibe vía REST el pedido de un tema y devuelve el HTML correcto del conjunto de CSSs ejecutando el template con Twig.
JavaScript
Este punto de acceso está disponible en la uri “javascript” y responde solo al método GET de HTTP y se le deben enviar el nombre del proyecto (opcional, en caso de que no enviarse se usa el por defecto) y el nombre del javascript.

El servidor recibe vía REST el pedido de JavaScripts y devuelve el HTML correcto del conjunto de JavaScripts ejecutando el template con Twig.
Server Definition
Este punto de acceso está disponible en la uri “serverDefinition” y responde solo al método GET de HTTP y se le deben enviar para que API (Java o PHP) es la definición del servidor, en caso de que no se indique, por defecto, es para Java.

El servidor recibe via REST el pedido de su definición. Cuando decimos definición del servidor, quiere decir la definición de cada uno de sus proyectos con componentes, temas y javascripts. Por lo tanto, a la hora de devolver su definición el servidor recorre cada uno de sus proyectos y para cada uno de sus proyectos recorre todos los componentes consiguiendo su definición y también consiguiendo la impresion de cada uno de los temas y javascript. Con toda esta información el servidor devuelve un archivo .txt o .properties dependiendo para que API sea el mismo donde por cada línea del archivo se encuentra una definición de un componente, un tema o un javascript con el siguiente formato:
nombreProyecto&tipo&nombre= definicion

Donde tipo es component, theme o javascript y nombre el nombre del componente específico.

Con esta definición las APIs no vana  tener la necesidad de consultar mediante web services los componentes.
