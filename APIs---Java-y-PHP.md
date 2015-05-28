La API es la encargada de facilitar el uso de los componentes definidos en el Servidor UI. 

Para lograr esto, por un lado las APIs presentan una interfaz de acceso sencilla a los componentes y por otro lado estas se comunicaran con el servidor para solicitar la definición de los componentes utilizados, ejecutar los mismos e imprimirlos según la configuración actual definida por el usuario.

La primera vez que se ejecuta el componente el tiempo es lento ya que tiene que acceder al servidor pero luego la definición del componente es almacenada por la API accediendo una sola vez al servidor por cada componente utilizado.

Como el servidor tiene la capacidad de devolver su definición se puede indicar a las APIs que utilicen el archivo que devuelve el servidor con su definición para conseguir la definición de los componentes, los temas y los javaScripts. Esto no solo va a mejorar el tiempo de la carga inicial si no que ya no se va a necesitar mas del servidor, pero hay que tener cuidado de que si el servidor actualiza algo la aplicacion no se va a enterar por lo que debes en cuando seria recomendable actualizar este archivo.

Por defecto, las APIs vienen seteadas con el proyecto Bootstrap3 pero mediante un tag se puede ir cambiando el proyecto actual. Es muy importante el proyecto que mantiene la API ya que cuando se solicite por un componente, tema o javascript se va a consultar para ese proyecto en particular.

Cada API realiza esta implementación de distintas maneras según lo que permite cada lenguaje. La API de Java es un poco superior a PHP en los siguientes aspectos:
Un poco mas eficiente.
Java nos provee una manera simple y rápida de crear Tags mientras que PHP no.
La interfaz de acceso de PHP no es la deseada.

API Java
La API es la encargada de facilitar el uso de los componentes definidos en el Servidor UI. Para lograr esto, por un lado las APIs presentan una interfaz de acceso sencilla a los componentes y por otro lado estas se comunicaran con el servidor para solicitar la definición de los componentes utilizados, ejecutar los mismos e imprimirlos según la configuración actual definida por el usuario. 

Para realizar esto por un lado se cuenta con la clase API UI que es la encargada de comunicarse con el servidor, compilar el componente, interpretarlo y recibir peticiones de los Tags. Y por otro lado, para la interfaz de acceso sencillo se desarrollaron Tags, los tags se encuentran desarrollados para JSP y JSF, en ambos casos, por cada Tag definido se crea una clase que es la encargada de organizar la configuración del componente específico y luego llama a un método de la clase API UI.

Los Tags JSP se encuentran desarrollados al 100% mientras que los Tags JSF todavía se encuentran en desarrollo, estos solo aceptan parámetros que se definan en tiempo de compilación y no variables.

Cuando un Tag solicita a la API UI imprimir el componente, la API UI chequea si el componente del proyecto actual se encuentra en “cache”, en el caso de que no se encuentre en caché, se comunica con el servidor, realiza la compilación del mismo y lo almacena. Luego de esto, consigue el componente compilado y junto a las configuraciones pasadas por el tag se interpreta el componente devolviendo el HTML correspondiente.

API PHP
La API de PHP se desarrolló con la idea de la API de Java. Pero con la gran diferencia de que en PHP no contamos con una manera de realizar Tags por lo que la interfaz de acceso es mediante funciones estáticas de una clase. Luego el proceso es bastante similar a Java. Cada función definida tiene el trabajo de organizar su configuración y llamar a un método de la clase API UI.

La clase API UI es la encargada de comunicarse con el servidor, interpretar el componente y recibir peticiones de las funciones (Tags).

Cuando un Tag solicita a la API UI imprimir el componente, la API UI chequea si el componente del proyecto actual se encuentra en “cache”, en el caso de que no se encuentre en caché, se comunica con el servidor, genera código PHP y almacena el componente. Luego de esto, consigue el componente y junto a las configuraciones pasados por el tag se interpreta el componente devolviendo el HTML correspondiente.

Hay 2 versiones de la API de PHP que son similares con la diferencia en como manejan el almacenamiento de componentes solicitados. Por un lado, la API por defecto genera un archivo .php por cada componente donde se guarda el código PHP generado y luego para imprimir los componentes se hace include de este archivo. Por otro lado, esta la API Eval, esta se llama así porque se usa la función eval que provee PHP, esta tiene la ventaja de que genera un único archivo, en este caso .txt donde se guardan por línea todo el código PHP del componente y a la hora de imprimir el mismo se llama a la función eval parametrizando el código PHP.

Es decision de uno que API usar, particularmente me parece mejor la API Eval ya que es mínimamente más eficiente y genera un único archivo.

Tags Compartidos en Java y PHP
Nota: Los tags que se indiquen como compuestos pueden contener código HTML como otros componentes dentro. En caso de PHP el tag de cierre es similar al tag de apertura agregando “end” al principio, ejemplo “form” y “endForm”. En java se maneja la notación html.
theme
Carga el tema indicado:
name(opcional): Nombre del tema dentro del proyecto. Por defecto “base”.
javaScript
Carga el Javascript indicado:
name(opcional): Nombre del JavaScript dentro del proyecto. Por defecto “base”.
setProyecto
Setea al proyecto a usar. Los componentes que luego se pedirán serán solicitados en base a este:
name(opcional): Nombre del proyecto. Por defecto “bootstrap3”.
columnParsed
tableId
title
units
dateCountdown
id
date
width
height
address
name
address
locality
phone
alertMessage
type
strong(opcional). Por defecto NULL o vacio.
message
badge
href
label
badge
buttonBadge
label
badge
id(opcional)
onClick(opcional)
type(opcional). Por defecto “button”.
style(opcional): Por defecto “primary”.
size(opcional): Por defecto “md”.
blockquote
text
source
fixedFooter (compuesto)
No contiene parametros.
searchForm
label
inputName
button_id
onClick
inputPlaceholder
inputValue(opcional)
iframe
ratio
src
image
alt
src
type(opcional)
jumbotron
title
content
href
label
buttonStyle(opcional). Por defecto “default”.
buttonSize(opcional). Por defecto “md”.
link
id
href
label
button
style(opcional). Por defecto “default”.
size(opcional). Por defecto “md”.
simplePaginator
previous_label
previous_url
previous_disabled
next_label
next_url
next_disabled
progressBar
percentage
striped(opcional). Por defecto FALSE.
simpleFooter(compuesto)
No contiene parametros.
simpleHeader
primary
secondary(opcional)
thumbnail
src(opcional)
alt(opcional)
title
content
href
label
buttonStyle(opcional). Por defecto “default”.
buttonSize(opcional). Por defecto “md”.
title
title
well
content
form (compuesto)
label(opcional)
id(opcional)
method
action
enctype(opcional)
formInline (compuesto)
id(opcional)
method
action
enctype(opcional)
login
method
action
title
userPlaceholder(opcional)
userName
userValue(opcional)
passPlaceholder(opcional)
passName
checkName
checkValue(opcional)
checkLabel
buttonLabel
input
label
type
id(opcional)
name
placeholder(opcional)
value(opcional)
message(opcional)
typeError(opcional)
size(opcional). Por defecto “md”.
inputInline
label
type
id(opcional)
name
placeholder(opcional)
value(opcional)
typeError(opcional)
size(opcional). Por defecto “md”.
inputButton
labelButton
type
id(opcional)
name
placeholder(opcional)
value(opcional)
size(opcional). Por defecto “md”.
onClcik(opcional)
buttonId(opcional)
buttonStyle(opcional). Por defecto “default”.
buttonAfter(opcional). Por defecto TRUE.
textarea
label
id(opcional)
name
rows
placeholder(opcional)
value(opcional)
message(opcional)
typeError(opcional)
size(opcional). Por defecto “md”.
booleanCheckbox
label
id(opcional)
name
value
typeError(opcional).
size(opcional). Por defecto “md”.
checkbox (compuesto)
label
id(opcional)
name
value
inline(opcional). Por defecto FALSE.
typeError(opcional)
size(opcional). Por defecto “md”.
checkboxOption
label
value
radio (compuesto)
label
id(opcional)
name
value
inline(opcional). Por defecto FALSE.
typeError(opcional)
size(opcional). Por defecto “md”.
radioOption
label
value
boxButton (compuesto)
No contiene parametros
button
label
type
id(opcional)
onClick(opcional)
style(opcional). Por defecto “default”.
size(opcional). Por defecto “md”.
dropDownMenu (compuesto)
label
style(opcional). Por defecto “default”.
size(opcional). Por defecto “md”.
right(opcional). Por defecto FALSE.
menuItem
type
disabled (opcional). Por defecto FALSE.
href(opcional)
label(opcional)
navigationBar (compuesto)
href
logo
containerFluid(opcional). Por defecto TRUE.
position(opcional)
inverse(opcional). Por defecto FALSE.
navigationMenu (compuesto)
type
justified(opcional). Por defecto FALSE.
stacked(opcional). Por defecto FALSE.
breadcrumb (compuesto)
No contiene parametros
navBarForm (compuesto)
action
method
inputName
placeholder
inputValue(opcional)
label
navBarLeft (compuesto)
No contiene parametros
navBarRight (compuesto)
No contiene parametros
navItemDropDown (compuesto)
label
right(opcional). Por defecto FALSE.
navItem
state(opcional)
href(opcional)
label
buttonGroup (compuesto)
label
vertical(opcional). Por dfecto FALSE.
size(opcional). Por defecto “md”.
buttonToolbar (compuesto)
No contiene parametros
carousel (compuesto)
No contiene parametros
carouselItem
src
alt
state(opcional)
ulLink (compuesto)
No contiene parametros
liLink
label
href
badge(opcional)
active(opcional). Por defecto FALSE.
ul (compuesto)
No contiene parametros
li
label
badge(opcional)
active(opcional). Por defecto FALSE.
paragraph (compuesto)
lead(opcional)
align(opcional)
em
value
small
value
strong
value
text
value
mediaObject
href
src
alt
title
content
table (compuesto)
No contiene parametros
tableHead (compuesto)
No contiene parametros
tableHeadField (compuesto)
value(opcional)
tableRow (compuesto)
No contiene parametros
tableField (compuesto)
value(opcional)

Tags Propios de Java
select (compuesto)
simple(opcional). Por defecto FALSE.
label
id(opcional)
name
value(opcional)
message(opcional)
typeError(opcional)
size(opcional). Por defecto “md”.
onChange(opcional)
selectMultiple (compuesto)
simple(opcional). Por defecto FALSE.
label
id(opcional)
name
value(opcional)
message(opcional)
typeError(opcional)
size(opcional). Por defecto “md”.
onChange(opcional)
selectFull (compuesto)
simple(opcional). Por defecto FALSE.
label
id(opcional)
name
value(opcional)
message(opcional)
typeError(opcional)
size(opcional). Por defecto “md”.
onChange(opcional)
options
methodLabel
methodValue
defaultLabel(opcional)
defaultValue(opcional)
selectMultipleFull (compuesto)
simple(opcional). Por defecto FALSE.
label
id(opcional)
name
value(opcional)
message(opcional)
typeError(opcional)
size(opcional). Por defecto “md”.
onChange(opcional)
options
methodLabel
methodValue
defaultLabel(opcional)
defaultValue(opcional)
selectOption
label
value
checkboxFull (compuesto)
label
id(opcional)
name
value
inline(opcional). Por defecto FALSE.
typeError(opcional)
size(opcional). Por defecto “md”.
options
methodLabel
methodValue
radioFull (compuesto)
label
id(opcional)
name
value
inline(opcional). Por defecto FALSE.
typeError(opcional)
size(opcional). Por defecto “md”.
options
methodLabel
methodValue
paginator (compuesto)
No contiene parametros
page
label(opcional)
url
state(opcional)
first(opcional). Por defecto FALSE
last(opcional). Por defecto FALSE.
panel
title(opcional)
foot(opcional)
Tags Propios de PHP
select (compuesto)
label
id
name
value
onchange(opcional)
multiple(opcional). Por defecto FALSE.
message(opcional)
typeError(opcional)
size(opcional). Por defecto “md”.
selectSimple (compuesto)
id
name
value
onchange(opcional)
multiple(opcional). Por defecto FALSE.
typeError(opcional)
size(opcional). Por defecto “md”.
selectFull (compuesto)
simple
label
id
name
value
options
varLabel(opcional)
varValue(opcional)
defaultValue(opcional)
defaultLabel(opcional)
onchange(opcional)
multiple(opcional). Por defecto FALSE.
message(opcional)
typeError(opcional)
size(opcional). Por defecto “md”.
selectOption
label
value
checkboxFull (compuesto)
label
id
name
value
options
varLabel(opcional)
varValue(opcional)
inline(opcional). Por defecto FALSE
typeError(opcional)
size(opcional). Por defecto “md”.
radioFull (compuesto)
label
id
name
value
options
varLabel(opcional)
varValue(opcional)
inline(opcional). Por defecto FALSE
typeError(opcional)
size(opcional). Por defecto “md”.
paginator (compuesto)
No contiene parametros
page
label(opcional)
href
state(opcional)
pageFirst
href
state(opcional)
pageLast
href
state(opcional)
panel (compuesto)
En tag de open
title
En tag de cierre
foot
Ejemplos
Aca se van a mostrar unos ejemplos sencillos de las APIs de PHP y Java mostrando los componentes más complicados ya que luego los componentes son más intuitivos.
Java
Para utilizar la API es necesario descargarse un archivo .jar y el archivo .tld. Luego de esto se indica en el web.xml el .tld y el definición del servidor (si se utiliza), luego de esto esta listo para usar los tags en una JSP.

Web.xml:
…
<jsp-config>
    <taglib>
      <taglib-uri>http://www.edunola.com.ar/</taglib-uri>
      <taglib-location>/WEB-INF/taglib.tld</taglib-location>
    </taglib>
  </jsp-config>
 
 <env-entry>
    <env-entry-name>enolaUi/ServerDefinition</env-entry-name>
    <env-entry-type>java.lang.String</env-entry-type>
    <env-entry-value>content/ServerDefinition-2015-04-21.properties</env-entry-value>		
</env-entry>
…

Si no se desea utilizar definición del servidor comentar todo el tag </env-entry>.
Ahora pasamos a la JSP:
<%@page import="org.eclipse.jdt.internal.compiler.ast.InstanceOfExpression"%>
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<%@page import="java.util.*" %>
<%@page import="com.classes.Prueba" %>
<%@taglib prefix="ui" uri="http://www.edunola.com.ar/" %>

<!DOCTYPE html>
<html>
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
	<title>UI Services - Java</title>	
	
	<ui:setProyecto nombre="bootstrap3"/>
	<ui:theme ></ui:theme>	
	<ui:javaScript></ui:javaScript>	
</head>
<body>
	<%
		request.setAttribute("algo", "siu");
		String num= "3";
		String num2= "3";
		Integer num3= 4;
		Integer num4= 2;
		List<String> values= new ArrayList<String>();
		values.add("1");
		values.add("3");
		List<Prueba> pruebas= new ArrayList<Prueba>();
		Prueba prueba1= new Prueba();
		prueba1.setValue("1");prueba1.setLabel("El 1");
		pruebas.add(prueba1);
		Prueba prueba2= new Prueba();
		prueba2.setValue("3");prueba2.setLabel("El 3");
		pruebas.add(prueba2);
		Prueba prueba3= new Prueba();
		prueba3.setValue("2");prueba3.setLabel("El 2");
		pruebas.add(prueba3);
		
	%>
<div class="container">
	<ui:navigationBar href="#" logo="Logo" containerFluid="true" inverse="false">
		<ui:navBarLeft>
			<ui:navItem label="Opcion 1" href="#"  />
			<ui:navItem label="Opcion 2" href="#" state="active"/>
			<ui:navItemDropDown label="Mas Opciones">
				<ui:menuItem type="item" href="#" label="Una Opcion" />
				<ui:menuItem type="label" label="..."></ui:menuItem>
			</ui:navItemDropDown>
		</ui:navBarLeft>
		<ui:navBarForm label="Aceptare" inputName="nombre" action="#" placeholder="Algo" method="POST" />
		<ui:navBarRight>
			<ui:navItem label="Opcion 1" href="#"  />
			<ui:navItem label="Opcion 2" href="#" state="active"/>
		</ui:navBarRight>
	</ui:navigationBar>	
			
	<ui:form label="Esto es un form" action="urls" method="GET" enctype="text/plain">		
		<ui:input name="nombre" id="nombre" label="Nombre:" type="text" value="<%=num2 %>" placeholder="Nombre" message="asas" typeError="error"></ui:input>
				
		<ui:textarea name="descripcion" label="Descripcion:" placeholder="Escriba aqui la descripcion" rows="15" value="<%=num3 %>"></ui:textarea>
		
		<ui:select name="nameSelect" label="Select de un boton" value="<%= num2 %>" id="idSelect" message="Mensaje" size="lg" typeError="error"  onChange="metodo()">
			<ui:selectOption value="<%=num %>" label="opcion1"></ui:selectOption>
			<ui:selectOption value="2" label="opcion2"></ui:selectOption>
			<ui:selectOption value="3" label="opcion3"></ui:selectOption>
		</ui:select>
		
		<ui:selectFull name="opciones2" simple="false" label="Simple Select de un Boton" value="<%=num2%>" message="Mensaje" methodLabel="label" methodValue="value" options="<%=pruebas%>" defaultLabel="Elija una Opcion" defaultValue="0"></ui:selectFull>
		<ui:selectMultipleFull name="opciones2Multiple" label="Multiple Select de un Boton" value="<%=values%>" methodLabel="label" methodValue="value" options="<%=pruebas%>"></ui:selectMultipleFull>
		
		<ui:booleanCheckbox name="bool" label="Ejemplo Boolean" value='<%=num == "3" %>' size="sm" typeError="error" id="idCheckBool"/>
		
		<ui:checkbox name="checkMul" label="Select de Checkbox" value="<%= values %>" inline="<%= true %>" size="lg" typeError="error" id="checkMul">
			<ui:checkboxOption label="Opcion 1" value="1"></ui:checkboxOption>
			<ui:checkboxOption label="Opcion 2" value="2"></ui:checkboxOption>
		</ui:checkbox>
		
		<ui:checkboxFull name="checkMul2" label="Select de Checkbox" value="<%= values %>" inline="<%= true %>" size="lg" typeError="error" id="checkMul2" options="<%=pruebas%>" methodLabel="label" methodValue="value">
		</ui:checkboxFull>
		
		<ui:radio name="radio" label="Radio de Formulario" value="<%=num %>" size="sm" typeError="success">
			<ui:radioOption label="Opcion radio 1" value="<%=num2 %>"></ui:radioOption>
			<ui:radioOption label="Opcion radio 2" value="3"></ui:radioOption>
		</ui:radio>
		
		<ui:radioFull name="radio2" label="Radio de Formulario" value="1" size="sm" typeError="success" options="<%=pruebas%>" methodLabel="label" methodValue="value" id="radio2">
		</ui:radioFull>
		
		<ui:boxButton>
			<ui:button label="Aceptar" type="submit"></ui:button>
			<ui:button label="Borrar Campos" type="reset" style="primary" id="Boton" onClick=""></ui:button>
		</ui:boxButton>
	</ui:form>	
</div>	
</body>
</html>

En el ejemplo se puede ver que lo primero que hacemos es setear el proyecto, no es necesario ya que elegimos bootstrap3 y viene por defecto pero sirve para demostrar como se hace, luego se cargan el tema y el javascript, los bases por defecto. Luego de esto creamos 2 componentes, un navigationBar con Item de navegación dentro y un formulario con los distintos tipos de campos a completar. Para completar los campos de formulario debemos crear una clase como sigue e incluirla en la JSP (se encuentra en el código):
package com.classes;

public class Prueba {
	private String label= "Un Label";
	private String value= "un Value";
	
	public Prueba(){
	}

	public String getLabel() {
		return label;
	}

	public void setLabel(String label) {
		this.label = label;
	}

	public String getValue() {
		return value;
	}

	public void setValue(String value) {
		this.value = value;
	}	
}

Utilizando el autocompletar de un IDE los componentes son muy fáciles de utilizar. Los más complejos son los componentes FULL que son los que arman un conjunto de componentes en un único componente, como por ejemplo checkboxFull, en el cual ademas de los parámetros comunes pasamos una lista de objetos luego se indica de que variable se saca el label y de cual el value y en caso de que sea un array la posicion 0 indica label y la 1 el value. Muy similar es para el caso del radio y select FULL. Los objetos utilizados deben responder a los métodos get y set de cada variable.
PHP
La API viene como una librería que cuenta con 3 archivos (), usted se debe encargar de importar y configurar “uiservices.php”:
<?php
    //$pathThemes= realpath(dirname(__FILE__)) . '/../../source/view/themes/';
    $pathThemes= PATHAPP . '/source/view/themes/';
    //$pathJavaScript= realpath(dirname(__FILE__)) . '/../../source/view/javascript/';
    $pathJavaScript= PATHAPP . '/source/view/javascript/';
    //$pathComponents= realpath(dirname(__FILE__)) . '/../../source/view/components/';
    $pathComponents= PATHAPP . '/source/view/components/';
    //$pathServerDefinition= realpath(dirname(__FILE__)) . '/../../source/content/ServerDefinition-2015-03-12.txt';
    $pathServerDefinition= PATHAPP . '/source/content/ServerDefinition-2015-04-21.txt';
    define('PATH_THEME', $pathThemes);
    define('PATH_JAVASCRIPT', $pathJavaScript);    
    define('PATH_COMPONENT', $pathComponents);
    define('SERVER_DEFINITION', FALSE);
    define('SERVER_DEFINITION_FILE', $pathServerDefinition);
    require 'ApiUi.php';
    require 'Tags.php';
?>

En este archivo como se puede ver se indican 5 cosas: la ubicación de donde se van a guardar los temas, los javascripts, los componentes, donde se encuentra la definición del servidor (si es que hay) y si se utiliza un server definition o no. 
La ubicación del path para componentes, temas y scripts se indican utilizando el framework Enola PHP, en caso de no utilizar utilizar las líneas comentadas y ubicarlas como corresponda.

Una vez hecho esto pasamos al código de ejemplo:
<!DOCTYPE html>
<html lang="es">
<head>
    <title>UI Services - PHP</title>
    <?php Tags::theme();?>
    <?php Tags::javaScript();?>
</head>
<body>
    <?php Tags::setProyecto('bootstrap3'); ?>
    
    <?php Tags::dropDownMenu('Menu Desplegable', 'primary');?>
        <?php Tags::navItem('Opcion 1', 'url1');?>
        <?php Tags::navItem('Opcion 2', 'url2', 'active');?>
        <?php Tags::navItem('Opcion 3', 'url3');?>
    <?php Tags::endDropDownMenu(); ?>
    
    <?php Tags::form('12', 'POST', 'pepe.com', '', 'Label'); ?>
        <?php Tags::input('Un Input', 'idInput', 'nameInput', 'text', 'Valor');?>
        <?php Tags::textarea('TextArea', 'idText', 'nameText', '5', 'Placeholder', '', 'Mensaje de Informacion', 'success', 'lg'); ?>
        <?php Tags::booleanCheckbox('Label', 'idCheck', 'nameCheck', TRUE, 'error', 'md');?>
    
        <?php Tags::checkbox('Check', 'idCheck2', 'nameCheck2', 'value', FALSE, NULL, 'sm');?>
            <?php Tags::checkboxOption('Opcion 1', 'valueOtro');?>
            <?php Tags::checkboxOption('Opcion 2', 'value');?>
        <?php Tags::endCheckbox();?>
    
        <?php Tags::checkbox('Check', 'idCheck2', 'nameCheck2', array('value', 2), FALSE, 'warning');?>
            <?php Tags::checkboxOption('Opcion 1', 'value');?>
            <?php Tags::checkboxOption('Opcion 2', '3');?>
            <?php Tags::checkboxOption('Opcion 3', '2');?>
            <?php Tags::checkboxOption('Opcion 4', 4);?>
        <?php Tags::endCheckbox();?>
    
        <?php Tags::radio('Radio', 'idRadio', 'nameRadio', 'value', TRUE, NULL, 'lg');?>
            <?php Tags::radioOption('Opcion 1', 'value');?>
            <?php Tags::radioOption('Opcion 2', 'otro');?>
            <?php Tags::radioOption('Opcion 3', 'value2');?>
        <?php Tags::endRadio(); ?>
    
        <?php Tags::select('Select', 'idSelect', 'nameSelect', array('value', 3), '', TRUE, 'Mensaje', 'error', 'sm');?>
            <?php Tags::selectOption('Opcion 1', 2)?>
            <?php Tags::selectOption('Opcion 2', 3)?>
            <?php Tags::selectOption('Opcion 3', 'value')?>
        <?php Tags::endSelect();?>

        <?php 
            $var= array();
            $var[]= array('Opcion 1', '1');
            $var[]= array('Opcion 2', '2');
            $var[]= array('Opcion 3', 3);
            class Prueba{
                public $nombre;
                public $id;
                public function __construct($nom, $i) {$this->nombre= $nom; $this->id= $i;}
            }
            
            $varOb1= new Prueba('label 1', '1'); 
            $varOb2= new Prueba('label 2', '2'); 
            $varOb3= new Prueba('label 3', 3);
            $varsObject= array($varOb1, $varOb2, $varOb3);
        ?>
    
        <?php Tags::checkboxFull('Full Check', 'idCheck3', 'nameCheck3', array('1', 2), $var, 0, 1, FALSE, 'error')?>
        <?php Tags::checkboxFull('Full Check - Object', 'idCheck4', 'nameCheck4', array(3, 2), $varsObject, 'nombre', 'id')?>
        <?php Tags::radioFull('Radio Full - Object', 'idRadio2', 'nameRadio2', '2', $varsObject, 'nombre', 'id', FALSE, '', 'sm');?> 
    
        <?php Tags::selectFull(FALSE, 'Select Full', 'idSelect2', 'nameSelect2', array('1', 2), $var, 0,1,'Elija', '0'); ?>
    
        <?php Tags::boxButton() ?>    
            <?php Tags::button('Ingresar', '', 'submit');?>
        <?php Tags::endBoxButton(); ?>
    <?php Tags::endForm();?>
</body>
</html>

En el ejemplo se puede ver que lo primero que hacemos es setear el proyecto, no es necesario ya que elegimos bootstrap3 y viene por defecto pero sirve para demostrar como se hace, luego se cargan el tema y el javascript, los bases por defecto. Luego de esto creamos 2 componentes, un dropDownMenu con Item de navegación dentro y un formulario con los distintos tipos de campos a completar.

Utilizando el autocompletar de un IDE los componentes son muy fáciles de utilizar. Los más complejos son los componentes FULL que son los que arman un conjunto de componentes en un único componente, como por ejemplo checkboxFull, en el cual ademas de los parámetros comunes pasamos un array de objetos o de array y luego se indica en caso de que sea un objeto de que variable se saca el label y de cual el value y en caso de que sea un array la posicion 0 indica label y la 1 el value. Muy similar es para el caso del radio y select FULL.


