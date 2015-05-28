En este documento definiremos cada uno de los proyectos que provee actualmente el servidor UI. Para cada proyecto definiremos cada uno de los componentes, temas y javascripts diciendo que es lo que son, lo que hacen y sus distintas configuración.

Antes de empezar con la definición de componentes, una aclaración, muchos datos a completar siempre se repiten entre diferentes componentes, por lo tanto los vamos a definir a continuación:
seccion: En caso de componentes que pueden ser compuestos, la sección indica que parte cargar. Si la cabecera o el pie. Entre los 2 irian todos sus hijos. Opciones: “cabecera”, “pie” o NULL. en el caso de NULL se carga todo
button style: Define el estilo del botón. Las opciones son: default, primary, success, info, danger, warning y link. Por defecto default.
button size: Define el tamaño del botón. Las opciones xs, sm, md, lg. Por defecto md.
type error: Remarca el checkbox con un color en base al error. Las opciones son NULL, warning, error y success.
Bootstrap3
El proyecto Bootstrap 3 provee componentes UI para una interfaz de usuario que para su correcto funcionamiento dependen del CSS y JavaScript de Bootstrap 3.
Para que sea más claro dividiremos los componentes en distintas categorías.
Componentes Estáticos
address
Muestra la dirección de una persona/empresa.

Los datos a completar son:
Nombre
Dirección
Localidad
Teléfono
alert_message
Muestra un mensaje. Este mensaje puede tener distintos fines según su tipo.

Configuración del componente:
Tipo: Indica el tipo de mensaje. Este puede ser: warning, danger, info y success.
Los datos a completar son:
Mensaje: El mensaje a enviar al usuario.
Strong: Se puede remarcar una idea/problema.
badge
Muestra un link con un dato asociado.

Los datos a completar son:
Href: Dirección del link.
Label: Label a mostrar del link.
Badge: Es el dato asociado al link.
blockquote
Muestra un texto y su correspondiente autor.

Los datos a completar son:
Texto: El contenido del texto
Fuente: La fuente del texto.
button_badge
Muestra un botón con un dato asociado. Hereda de button.

Además de los datos de button, los datos a completar son:
Badge: Es el dato asociado al link
form_search
Arma un formulario de búsquedas simple con un input y un botón que contiene la imagen de una lupa.

Los datos a completar son:
label: Label para el título.
input->name: Name del input.
input->placeholder.
value_input.
id: Id del botón.
onclick: Onclick del botón.
iframe
Muestra un iframe.

Los datos a completar son:
ratio: Es la proporción del iframe. Puede ser 4:3 o 16:9.
src: Página a cargar en el iframe.
iimage
Muestra una imagen de tipo responsive que se achica según la necesidad.

Los datos a completar son:
tipo: Es el tipo de imagen que puede ser redondeada, circular o thumbnail. Las opciones se deben poner como img-rounded, img-circle o img-thumbnail.
alt: Es la descripción de la imagen para dispositivos en que no se pueda reproducir la imagen.
src: Dirección de la imagen.
jumbotron
Es un componente para usar en una página principal que de una breve descripción de algo y tener la posibilidad de ver más.

Los datos a completar:
titulo: El titulo del componente.
contenido: Un texto descriptivo de la situación.
href: Dirección de donde hay más información sobre el tema.
label: Label del botón para ver más información.
buttonStyle..
buttonSize.
link
Arma un link que tiene la posibilidad de pintarse como un botón.

Los datos a completar:
href.
id: Id del tag a.
button: Indica si se pinta como un botón o no. Las opciones si o no. Por defecto no.
style: Solo si button si. Indica el estilo del botón.
size: Solo si button si. Indica el tamaño del botón.
paginador_simple
Muestra un paginador con anterior y siguiente.

Los datos a completar son:
previous->state (opcional): si no se completa el estado es normal. Se puede deshabilitar o activar. Las opciones son active o disabled.
previous->href: Dirección anterior.
previous->label: Label del botón de anterior. 
next->state (opcional): si no se completa el estado es normal. Se puede deshabilitar o activar. Las opciones son active o disabled.
next->href: Dirección siguiente.
next->label: Label del botón de siguiente. 
progress_bar
Muestra una barra de progreso.

Los datos a completar son:
Striped (opcional): La barra se pone a rayas. Si no se pone nada es de un único color.
Porcentaje: Es el progreso que se muestra en la barra.
simple_header
Muestra un header simple con titulo principal y texto secundario.

Los datos a completar son:
primario: Es el titulo principal de la página.
secundario (opcional): Es un texto secundario que se muestra al lado del título.
thumbnail
Este es un elemento para mostrar un artículo y un poco de información del mismo con o sin una imagen asociada.

Los datos a completar son: 
alt (opcional): Descripción de la imagen.
src (opcional): Dirección de la imagen.
titulo: Titulo del articulo.
contenido: Descripción simple del articulo.
href: Dirección donde hay más información.
label: Label del link donde hay más información.
buttonStyle: Estilo del botón.
buttonSize: Tamaño del botón.
title
Es un título simple.

Los datos a completar son:
title: Título del componente
well
Es un elemento que tiene texto como en un pozo (hundido).

Los datos a completar son:
contenido: Texto descriptivo.
Componentes Compuestos Generales
button_group
Agrupa un conjunto de botones en una línea. Esta compuesto de componentes button.

Los datos a completar son:
seccion.
vertical: Indica si los botones se arman horizontalmente o verticalmente. Las opciones son sí o no. Por defecto no.
size: Define el tamaño de los botones.
label: Define el aria-label.
button_toolbar
Combina un conjunto de grupo de botones. Está compuesto de componentes button_group.

Los datos a completar son:
seccion.
carousel
Arma un componente que muestra imágenes con una descripción y se van pasando automática o manualmente secuencialmente. Está compuesto de componentes carousel_item.

Los datos a completar son:
seccion.
labelPrevious: El label del botón anterior.
labelNext: El label del botón siguiente.
carousel_item
Arma un componente que contiene la imagen. Debe encontrarse dentro de un carousel.

Los datos a completar son:
seccion.
src: Dirección de la imagen.
alt: Descripción de la imagen.
fixed_footer
Arma la estructura de un pie de página. Dentro de este elemento se pone lo que uno desea.

Los datos a completar son:
seccion.
media object
Es un objeto multimedia. Este objeto dentro de sí puede contener otros objetos multimedia armando una jerarquía.

Los datos a completar son:
seccion.
href: Dirección donde hay más información.
alt: Descripción de la imagen.
src: Dirección de la imagen.
titulo: Título del objeto multimedia.
contenido: Descripción del mismo.
paginador
Muestra un paginador con un conjunto de páginas dinámicas. Este contiene dentro suyo componentes de tipo pagina.

Los datos a completar son:
seccion.
pagina
Elemento que arma una página dentro de un paginador.

Los datos a completar son:
state(opcional): Se puede habilitar o deshabilitar, las opciones son active o disabled. Por defecto es normal.
href: Dirección de la página.
first (opcional): Indica si es el primer elemento. Por defecto no.
last (opcional): Indica si es el último elemento. Por defecto no.
label: El número o descripción de la pagina. Si first o last es true este no se utiliza.
panel
Es un elemento que arma un panel. Esté dentro suyo puede contener cualquier tipo de componente.

Los datos a completar son:
seccion.
titulo (opcional): El título del panel. Por defecto no tiene.
pie (opcional): Es el pie del panel. Por defecto no tiene.
parrafo
Es un elemento que contiene un párrafo. Este está compuesto de otros componentes, los cuales son EM, SMALL, STRONG y TEXT.

Configuración del componente:
Lead (opcional): Destaca un párrafo. Por defecto es normal. La opción es lead.
Align (opcional): Alinea el párrafo. La opción es right, center y left. Por defecto es left. 
em – small - strong - text 
Distintos tipos de texto que pueden ir dentro de un párrafo o no.

Los datos a completar son:
Value: Es el texto a mostrar.
simple_footer
Arma la estructura de un pie de página. Dentro de este elemento se pone lo que uno desea.

Los datos a completar son:
seccion.
ul
Arma una lista de elemento. Estos están compuestos de componentes li.

Los datos a completar son:
tipo: Se indica el tipo de lista. Lista de a o lista normal. Las opciones son lista o lista_a.
li
Son elemento de una lista. Deben ir dentro del componente ul.

Los datos a completar son:
tipo: Indica su tipo, si es un elemento simple o si es un a. Las opciones son lista o lista_a.
active(opcional): Activa el elemento. Por defecto es normal.
label: Es el label del elemento.
badge (opcional): Es el badge del elemento.
href: Dirección del link. Solo si el tipo es lista_a.
Componentes de Formulario
formulario
Es un elemento que arma un formulario. Está compuesto de cualquier tipo de componente, preferentemente los que se encuentren en esta misma categoría.

Los datos a completar son:
seccion.
id: El id del formulario.
method: El método HTTP del método.
action: La dirección a enviar el formulario.
enctype: El tipo de codificación de los datos.
label (opcional): Un encabezado del formulario. Por defecto no.
form_inline
Es un elemento que arma un formulario que se mostrara en linea. Está compuesto de cualquier tipo de componente, preferentemente los que se encuentren en esta misma categoría.

Los datos a completar son:
seccion.
id: El id del formulario.
method: El método HTTP del método.action: La dirección a enviar el formulario.
enctype: El tipo de codificación de los datos.
botonera
Es un elemento que reúne un conjunto de botones. Está compuesto de componentes button.

Los datos a completar son:
seccion.
button
Es un botón de formulario.

Los datos a completar son:
type: El tipo del botón. Las opciones son submit, reset o button.
label: el label del botón.
style: El estilo del botón.
size: El tamaño deñ botón.
id: El id del botón.
onclick: el onclick del botón.
checkbox
Es un checkbox del formulario. Está compuesto de componentes checkbox_option.

Los datos a completar son:
seccion.
label: Label del componente.
size: Tamaño del checkbox.
typeError.
checkbox_option
Son opciones del checkbox.

Los datos a completar son:
id: Id del componente.
inline: Indica si la opción era en línea con las demás o no. Las opciones si o no.
num: Indica el número de opción empezando de 0.
name: Indica el name del campo.
value: El valor de la opción.
checked: Indica si la opción está checkeada o no. Las opciones si o no.
input
Es un componente de tipo input.

Los datos a completar son:
id: Id del input.
type: Indica el tipo de input. Este puede ser text, email, tel, etc.
label: Label del campo.
name: Name del campo.
placeholder (opcional): El placeholder el campo. Por defecto nada.
value (opcional): El valor del campo. Por defecto nada.
size: El tamaño del input.
typeError(opcional): solo funciona cuando la variable message no es null.
messages(opcional): Mensaje de información.
radio
Es un elemento radio de un formulario. Este está compuesto de componentes radio_option.

Los datos a completar son:
seccion.
label: Label del componente.
size: Tamaño del checkbox.
typeError.
radio option
Son opciones del RADIO.

Configuración del componente:
id: Id del componente.
inline: Indica si la opción era en línea con las demás o no. Las opciones si o no.
num: Indica el número de opción empezando de 0.
mame: Indica el name del campo.
value: El valor de la opción.
checked: Indica si la opción está checkeada o no. Las opciones si o no.
select
Es un elemento select de un formulario con label. Está compuesto de componentes select_option.

Los datos a completar son:
seccion.
id: Id del componente.
multiple: indica si es múltiple la selección de opciones. Por defecto no. Las opciones si o no.
label: Label del campo.
name: Name del campo.
size: Tamaño del select.
onchange: Método javascript a ejecutar en evento onchange.
typeError (opcional): Solo funciona cuando la variable message no es null.
message (opcional): Mensaje de informacion.
select_simple
Es un elemento select de un formulario sin label. Está compuesto de componentes select_option.

Los datos a completar son:
seccion.
id: Id del componente.
multiple: indica si es múltiple la selección de opciones. Por defecto no. Las opciones si o no.
name: Name del campo.
size: Tamaño del select.
onchange: Método javascript a ejecutar en evento onchange.
select option
Son opciones del SELECT.

Los datos a completar son:
label: Label de la opción.
checked: Indica si la opción está checkeada o no. Las opciones son si o no.
value: Indica el valor de la opción.
textarea
Es un elemento textarea de un formulario.

Los datos a completar son:
id: Id del componente
label: El label del campo.
name: El name del campo.
placeholder: El placeholder del campo.
rows (opcional): La cantidad de filas del textarea. Por defecto automático.
value: el valor del campo.
size: Tamaño del componente.
typeError (opcional): Solo funciona cuando la variable message no es null.
message (opcional): Mensaje de información.
login
Es un componente estático que arma un simple formulario de login.

Los datos a completar son:
title: El titulo del formulario.
user->placeholder: El placeholder del campo de usuario.
user->name: El name del campo de usuario.
user->value: el value del campo de usuario.
pass->placeholder: El placeholder del campo de contraseña.
pass->name: El name del campo de contraseña.
check->name: El name del checkbox.
check->value: El value del checkbox.
check->label: el label del checkbox.
labelButton: El label del button. 
Componentes de Navegación
breadcrumb
Es un elemento que arma una jerarquía de navegación e indica donde se encuentra actualmente. También conocido como migas de pan. Este se compone de otros componentes, los cuales son nav_item.

Los datos a completar son:
seccion.
drop_down_menu
Es un elemento que arma un menú desplegable con opciones. Está compuesto de un conjunto de opciones que son menu_item.

Los datos a completar son:
seccion
label: el label del menú.
right: Ubica al menú a la derecha dentro del componente que se encuentre. Las opciones son NULL o pull-right.
style: El estilo del menú.
size: El tamaño del botón.
menu_item
Es un componente de un menú desplegable.

Los datos a completar son:
type: El tipo de ítem. Puede ser ítem, ítem_onclick, divider o header.
disabled (opcional): Deshabilita el ítem, por defecto no. Las opciones son si o no. Solo funciona cuando el type es item o item_onclick.
label: Label del ítem. Si es de tipo divider no se utiliza.
href: Dirección del link, solo si es de tipo ítem. Si el tipo es ítem_onclick el href es la función javaScript.
navigation_menu
Es un elemento que arma un menú de navegación. Está compuesto de un conjunto de opciones que son nav_item o nav_item_drop_down.

Configuración del componente:
seccion.
type: El tipo indica si las opciones son de tipo link o botón. Las opciones son tabs o pills.
justified (opcional): Indica si el menú ocupa todo el ancho. Por defecto no. Las opciones son sí o no.
stacked (opcional): Indica si el menú pasa a ser vertical. Por defecto no. Las opciones son sí o no.
nav_item
Es un elemento de navegación.

Los datos a completar son:
state (opcional): Indica el estado. Las opciones son active o disabled. Por defecto normal.
href: Indica la dirección del link. En caso de no utilizar no se arma link.
label: el label del ítem.
nav_item_drop_down
Es un elemento que arma un menú desplegable dentro de un elemento de navegación. Está compuesto de un conjunto de componentes que son menu_item.

Los datos a completar son:
seccion.
label: el label del menú.
state (opcional): Indica el estado. Las opciones son active o disabled. Por defecto normal.
right (opcional): Mueve el componente hacia la derecha, con un float de Bootstrap. Las opciones son NULL o pull-right.
navigation_bar
Es un elemento que arma una barra de navegación. Está compuesto de tres partes opcionales que son nav_bar_left, nav_bar_right y nav_bar_form.

Los datos a completar son:
seccion
logo: El label del bar.
href: La dirección del logo.
position(opcional): Posiciona el nav bar en una determinada ubicación. Las opciones son NULL, navbar-static-top, navbar-fixed-bottom, navbat-fixed-top.
inverse(opcional): Modifica el estilo del nav bar. Las opciones son NULL o navbar-inverse.
nav_bar_left
Es un elemento que arma la parte izquierda del navigation_bat. Está compuesto de nav_item Y nav_item_drop_down.

Los datos a completar son:
seccion.
nav_bar_right
Es un elemento que arma la parte derecha del navigation_bat. Está compuesto de nav_item Y nav_item_drop_down.

Los datos a completar son:
seccion.
nav_bar_form
Es un elemento que arma un simple buscador/formulario en el navigation_bar.

Los datos a completar son:
method: Método de la petición HTTP.
action: Dirección donde se envía el formulario.
input_name: El name del campo.
placeholder: El placeholder del campo.
value_input: El value del campo.
label: el label del botón del formulario.
Componentes de Tabla
table
Es un elemento que arma una tabla html responsive y striped. Puede estar compuesto por un table_head y un conjunto de table_row.

Los datos a completar son:
seccion.
table_head
Es un elemento que arma el header de un table. Está compuesto de table_head_field.

Los datos a completar son:
seccion.
table_head_field
Es una columna de un TABLE HEAD. Este puede contener lo que el usuario desee dentro.

Los datos a completar son:
seccion
value (opcional): Es un texto que se pone en la columna. Por defecto vacío.
table_row
Es un elemento que arma un elemento de una table. Está compuesto de table_field.

Los datos a completar son:
seccion.
table_field
Es una columna de un table_row. Este puede contener lo que el usuario desee adentro.

Los datos a completar son:
seccion
value (opcional): Es un texto que se pone en la columna. Por defecto vacío.
Temas
Se definen varios temas para este proyecto. Por un lado tenemos el tema base de bootstrap el cual incluye 3 archivos css (bootstrap, bootstrap-theme y base) y luego temas modificados que fueron sacados de este sitio web (http://bootswatch.com/) y estos temas incluiran 2 archivos css(nameTema, base).

Listado de temas:
base
cerulean
cosmo
journal
paper
readable
simple
simplex
spacelab
united
yeti
JavaScripts
Se define un único java script, llamado base el cual incluye 2 archivos .js, la versión 1.11.0 de JQuery y bootstrap.min.js.
Tablero
El proyecto Tablero provee componentes UI que sirven para un tablero de control. Actualmente no contiene grandes componentes, son más como un ejemplo de lo que se puede lograr con los mismo.
Componentes Charts
column-parsed
Crea un gráfico de barra el cual lee la informacion de una tabla.

Los datos a completar son:
tableId: El id de la tabla que se desea mapear en el gráfico.
title: Título.
units: El tipo de unidades.
date_countdown
Crea un gráfico en bola que muestra como pasa o como se suma el tiempo en diferentes unidades de tiempo. Segundos, minutos, horas y días.

Los datos a completar son:
id: Id del componente.
date: Fecha que se usa como base para contar cuánto falta o cuanto se paso.
width: ancho.
height: alto.
Temas
Este provee un único tema con un único archivo css. el tema se llama tablero.
JavaScripts
Provee un único javascripts con varios archivos css. Incluye JQuery y luego archivos específicos para los componentes es si.
