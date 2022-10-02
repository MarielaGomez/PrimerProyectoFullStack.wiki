

##  Introducción al desarrollo de la creación del producto de Software **App Salud-Fit**

* Propósito

Por medio de este documento detallamos los requerimientos
que abordará el sistema de administración de clientes y
proveedores de la consultora Tendencias Digitales.

Todos los requerimientos que se presentan a continuación son los
resultados de la recolección de información y procesos que se llevaron a cabo en
la consultora  y definieron el plan de acción para la creación del desarrollo del producto digital de software.

* Ámbito del sistema

El sistema será definido como App Salud Fit- 
Proporcionará un manejo más eficiente sobre la información de los clientes y proveedores con los que trabaja el negocio. En cuanto a los clientes, se tendrá un registro de sus planes y en cuanto a los proveedores se tendrá un registro sobre los servicios que ofrecen.
Por medio del sistema de aplicación se automatizará el proceso de ventas y compras.
El principal beneficio que nos da el desarrollo y la implementación este sistema es acceso a información y almacenada en una base de datos con una estructura de diseño que se ajusta a las necesidades de negocio. También se evitará la duplicación, pérdida, o manipulación no autorizada de la información. El sistema será desarrollado como una aplicación de escritorio y movil, para cumplir con el objetivo de la automatización de las operaciones (compras, ventas, control de clientes y captación de clientes) El desarrollo se lo realizará en tres capas.

* Equipo  involucrado

Gerente General:  Gustavo Ramirez
Responsabilidad: Administra el negocio y toma de las decisiones que afectaran directamente al rendimiento de la empresa

* Equipo Desarrollador

Nombres y Apellidos: 
1. Mattio Bruno Andrés 
2. Becker Joel 
3. Gomez Yesica Mariana
4. Gímenez Diego Fabian
5. Ceballos Elias 
6. Gómez Bárbara
7. Diaz Yandira
8. Reyna Agustin
9. Mariela Gómez - Scrum Master 

* Responsabilidad: Realizar el desarrollo y la implementación del sistema automatizado que permita la administración de clientes y proveedores, así como los procesos de registro, captación de clientes, recolección de datos, suscripción, compra y venta. 


## Definiciones
* ERS. Especificación de requerimientos de software. 
* IEEE. Instituto de Ingeniería Eléctrica y Electrónica. 
SACP. Sistema de Administración de Clientes y Proveedores. 
* SO. Sistema Operativo. 
* RF. Requerimientos funcionales. 
* RNF. Requerimientos No Funcionales 

## Referencias 
Este capítulo se ha desarrollado basándose en el Standard IEEE 830. Este documento es una guía para definir los requerimientos que cumplirá el sistema según las necesidades del emprendimiento. 

## Visión general del documento 
En este capítulo se da a conocer cuál será el funcionamiento del sistema. Se establecerá una explicación de las funcionalidades que el sistema debe cumplir. Se informarán alcances y limitaciones, y definiremos quienes van a interactuar directamente con el sistema. 

## Descripción general 
### Perspectiva del producto:
El sistema se enfocará en la gestión de un gimnasio por parte de los instructores y autogestión por parte de los usuarios, así como también la compra de planes y paquetes mensuales/trimestrales/semestrales. No tendrá interacción o dependencia de otros programas que estén operando en la computadora más que con el navegador por el cual se accede. 

### Funciones del producto 
El sistema facilitará la gestión de:  
* Registro de usuarios. 
* Registro de instructores. 
* Proceso de ventas (planes o mensualidades, suplementos, ropa deportiva, etc). 

### Características de los usuarios. 
El sistema será manejado por los empleados y el dueño del emprendimiento. 

* Gerente (dueño). 
Nivel de educación: Superior.
Experiencia técnica: Baja. 
* Empleados. 
Nivel de educación: Medio / Superior. 
Experiencia técnica: Baja.

El sistema está enfocado a la facilidad de uso tanto para empleados como para el usuario final, por lo que no requieren de un nivel alto de conocimientos de sistemas. De todos modos se coordinará una demostración del funcionamiento. 

### Restricciones. 
Una limitación a considerar es la falta de servidores físicos en el lugar ya que optamos por alojar la base de datos en un servidor virtual, debido a la necesitad de poder acceder al sistema desde cualquier navegador y dispositivo disponible.

YAN
## Requerimientos no funcionales.
  
### RNF1. Lenguaje de programación.
 
La aplicación web se desarrollará con HTML, CSS y en el lenguaje de programación Javascript, con su parte de backend en Python (orientado a objetos).

### RNF2. Base de datos.
 
La aplicación web será desarrollada para que interactúe con un motor de base de datos. Utilizaremos MySQL.
  
### RNF3. Restricciones de funcionamiento.
 
Para el acceso al sistema se contempla tres tipos de usuarios:
 
* El administrador de la aplicación web, que tendrá acceso a todas las funcionalidades.
* Los instructores y profesionales de los centros de entrenamiento, que tendrán acceso a algunas funcionalidades de administración de la aplicación.
* Los usuarios, que sólo tendrán acceso limitado al sistema según las indicaciones del administrador.
 
### RNF4. Requisitos de rendimiento.
 
La aplicación web desarrollada está diseñada para trabajar con varios usuarios simultáneamente.
Se estima que la cantidad de registros en la base de datos llegue a cientos, sin embargo, debido a la posibilidad de expansión de la empresa, la base de datos podría llevar a almacenar miles de registros.
   
### RNF5. Requisitos de diseño.
 
El diseño y desarrollo de esta aplicación será en función del navegador web que se utilice para visualizarla, ya sea desde una computadora o desde un dispositivo móvil o tablet. 

Por parte de la empresa no existen políticas o estándares que limiten el diseño de la aplicación.

### Atributos del sistema.
La aplicación web ejecutará todas sus funciones correctamente, ya que esto está garantizado en la programación de su funcionamiento, por lo tanto todos los registros y procesos se realizarán sin errores.
 
El mantenimiento de la aplicación se le puede realizar en períodos de 6 meses o anualmente para verificar su correcto funcionamiento, y si la empresa lo requiere se adicionará nuevas funcionalidades.
 
Debido a que la aplicación está desarrollada para ser compatible con cualquier navegador web, podrá ser desplegada en cualquier computadora con un navegador web instalado que cumpla con los requisitos mínimos.
 
La seguridad de la aplicación web será controlada por niveles de acceso según los permisos de usuario que han sido definidos por la empresa, por lo tanto al iniciar la aplicación se pedirá que ingrese un usuario y su respectiva contraseña.

Diego ---

## Suposiciones y Dependencias.

Se cuenta con un sistema y herramientas basados en WAMP (Windows, Apache, MySQL y Python), a futuro se pueden sumar herramientas, pero las mencionadas son imprescindibles.

## Requisitos futuros.

El sistema deberá ser diseñado para ser adaptable, escalable,  se debe estar atentos a los cambios y avances de nuevas herramientas que puedan ser implementadas para mejorar el desempeño y alcance del proyecto.
Es imprescindible invertir en nuevas tecnologías y  mejoras para mantenerse a la vanguardia y ser competitivos.


## Interfaz de hardware y software.

Se dispone de equipo destinado para pruebas y funcionamiento del servidor.

Especificaciones:

Intel(R) Core(TM) i3-4130 CPU @ 3.40GHz   3.40 GHz

10,0 GB (9,88 GB utilizable).

dirección ip fija clase A: 190.96.112.66

Acceso por medio de Anydesk

SO: Windows 10 64 bits

Aplicaciones:

Xamp

visual studio code

pyton 3.10.7

funcionando full time.


## Requerimientos funcionales.


RF1. Administrar clientes.

Para cumplir con esta función el sistema debe permitir que se realice
lo siguiente:
Crear Usuario. Mediante un formulario se ingresarán los datos que
corresponden con la información de un nuevo usuario.

Consultar Usuario. Por medio de esta función se podrá ver los
clientes que ya han sido registrados en el sistema y se podrá acceder
a todos o a cada uno según la necesidad del usuario, permitiendo dividir por rangos y niveles.

Modificar cliente. Esta función permite al usuario del sistema
actualizar la información de los clientes registrados.

Eliminar cliente. A través de esta función, el usuario del sistema
podrá eliminar los registros de clientes si así lo requiere.


RF2. Administrar proveedores.

Para llevar a cabo esta función el sistema debe cumplir con lo siguiente: 
_Crear Proveedor: mediate un formulario se ingresarán los datos que corresponden con la información de un nuevo proveedor. 
_Consultar proveedor: por medio de esta función se podrán ver los proveedores con los que trabaja la empresa, que ya han sido registrados en el sistema y se podrá acceder a todos o a cada uno según la necesidad del usuario del sistema.
_Modificar proveedor: esta función permite al usuario del sistema actualizar la información de los proveedores registrados.
_Eliminar proveedor: a través de esta función, el usuario del sistema podrá eliminar los registros de proveedores si así lo requiere.


RF3. Administrar las ventas que se realizan en la empresa.

Para llevar a cabo con esta función se debe considerar que el sistema permita:
_Generar venta: esta función se llevará a cabo cada vez que el usuario del sistema requiera registrar una venta.
_Consultar venta: por medio de esta función el usuario del sistema tiene acceso a todas las ventas que han sido realizadas, en caso de que requiera consultar un registro específico, el usuario ingresará el código correspondiente al registro que quiere encontrar. 


RF4. Administrar las compras que son realizadas por la empresa 

Para lograr esta función, el sistema tiene que: 
_Generar compra: esta función se llevará a cabo cada vez que la empresa realice una compra a sus proveedores.
_Consultar compra: por medio de esta función el usuario del sistema tiene acceso a todas las compras que han sido realizadas por la empresa, en caso de que requiera consultar un registro específico, el usuario ingresará el código correspondiente al registro que quiere encontrar.



