# BaseInfoDB3
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![SASS](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)  
Aplicación web de gestión destinada a facilitar la comunicación entre una empresa vitivinícola y sus proveedores de uva.



- [Descripción](#descripción)
- [Objetivos del proyecto](#objetivos-del-proyecto)
- [Funcionalidades principales](#funcionalidades-principales)
- [Uso de la aplicación](#uso-de-la-aplicación)
- [Tecnologías utilizadas](#️-tecnologías-utilizadas)
- [Capturas de pantalla](#capturas-de-pantalla)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Autoría](#autoría)


## Descripción
El proyecto consiste en la creación de una aplicación web totalmente funcional, capaz de gestionar la información en tiempo real relativa a los proveedores de uva de una empresa vitivinícola. 

El objetivo de la aplicación es dar servicio a aquellas empresas que no cuentan con un software específico que intercambie información con sus proveedores y proporcionar una vía de comunicación y consulta entre la empresa y sus proveedores sin que estos tengan que desplazarse presencialmente a la empresa para obtener la información. Además, la aplicación permite realizar pequeñas gestiones como la descarga de las facturas e ingresos o consultar la información referente a la campaña da vendimia.


## Objetivos del proyecto

El objetivo principal de la aplicación es desarrollar una plataforma web que facilite la comunicación y el intercambio de información entre una empresa vitivinícola y sus proveedores de uva, centralizando los datos relevantes y permitiendo su consulta de forma ágil y accesible.

Los objetivos específicos del proyecto son:

- **Centralizar la información:** reunir en una única plataforma los datos relacionados con los proveedores, las transacciones económicas y la campaña de vendimia.
- **Facilitar la comunicación:** proporcionar un canal de consulta entre la empresa y sus proveedores, evitando desplazamientos presenciales innecesarios.
- **Garantizar el acceso personalizado:** permitir que cada proveedor consulte exclusivamente la información correspondiente a su cuenta.
- **Mejorar el seguimiento económico:** facilitar la consulta de facturas, ingresos y pagos pendientes.
- **Agilizar la gestión de la vendimia:** ofrecer información actualizada sobre la recogida de uva, incluyendo fechas, cantidades y calidades.
- **Simplificar el acceso a la información:** ofrecer una interfaz intuitiva, accesible desde diferentes dispositivos y adaptada a las necesidades de los usuarios.



## Funcionalidades principales
La aplicación incorpora diferentes funcionalidades orientadas a facilitar la gestión y consulta de la información por parte de los proveedores:

- **Autenticación de usuarios:** sistema de acceso que permite identificar a cada usuario y restringir la consulta de información a los datos asociados a su cuenta.
- **Panel principal de información:** visualización de un resumen de los principales datos económicos y de la información relacionada con la campaña de vendimia.
- **Gestión y consulta económica:** acceso a información sobre facturas, ingresos realizados y pagos pendientes.
- **Descarga de documentación:** consulta y descarga de facturas y documentos relacionados con las operaciones económicas.
- **Visualización de datos mediante gráficos:** representación gráfica y dinámica de la información de los proveedores, facilitando su interpretación y seguimiento.
- **Consulta de la campaña de vendimia:** acceso a los datos relativos a la recogida de uva, incluyendo fechas, cantidades y calidades.
- **Histórico de documentos:** acceso a documentación correspondiente a operaciones y períodos anteriores.



## Uso de la aplicación
La interfaz está diseñada para proporcionar una plataforma intuitiva y accesible que permita a los usuarios gestionar y visualizar la información sobre las transacciones financieras permitiendo realizar un seguimiento de los pagos pendientes y los ingresos realizados por parte da empresa. 

Los principaless aspectos de su funcionamento son:
- Implementar un sistema de autenticación de usuarios donde cada usuario solo pueda acceder a su información.
- Facilitar el rápido acceso a la información clave a los usuarios.
- Mostrar gráficos dinámicos que visualizan los datos de los proveedores en tiempo real.
- Permitir el acceso a la aplicación desde cualquier dispositivo, como un ordenador, tablet o móbil.
- Ofrecer una visión global de los datos consultando un panel principal que muestra los datos económicos de las facturas e ingresos y un resumen de los datos de la cosecha.
- Acceder al histórico de los documentos.
- Visualizar los datos de la recogida de uva incluyendo fechas, cantidades y calidades.



## 🛠️ Tecnologías utilizadas
| Tecnología | Utilización |
|---|---|
| PHP | Desarrollo de la lógica del servidor |
| JavaScript | Funcionalidades e interacción en el cliente |
| jQuery | Simplificación de JavaScript y manipulación del DOM para gestionar eventos, efectos e interacciones dinámicas. |
| HTML5 | Estructura de la aplicación |
| CSS3 | Diseño visual, presentación y estilos de la aplicación. |
| SASS | Organización, reutilización y gestión avanzada de estilos CSS. |
| MySQL	| Gestión, almacenamiento y consulta de la información de la aplicación. |
| AJAX | Intercambio asíncrono de información entre el cliente y el servidor sin necesidad de recargar la página. |
| JSON | Formato de intercambio de información entre el cliente y el servidor. |


## Capturas de pantalla

Las siguientes imágenes se añadirán para mostrar la interfaz y las principales funcionalidades de la aplicación.

### Inicio de sesión
Pantalla de autenticación desde la que los usuarios pueden acceder a la aplicación mediante sus credenciales.

<p align="center">
  <img src="assets/img/Login.png" alt="Pantalla de inicio de sesión de la aplicación" width="800">
</p>
<p align="center">
  <em>Figura 1. Pantalla de inicio de sesión de la aplicación.</em>
</p>


### Dashboard usuarios
Interfaz principal de la aplicación que permitar consultar la situación económica y productiva, visualizar mediante gráficos la evolución anual de las entregas de uva, ingresos, gastos y deudas, así como acceder a las últimas facturas y movimientos económicos.

<p align="center">
  <img src="assets/img/Dashboard_Usuarios.png" alt="Panel principal con información económica y productiva del proveedor" width="800">
</p>
<p align="center">
  <em>Figura 2. Panel principal con información económica y productiva del proveedor.</em>
</p>



### Consulta de documentos
Interfaz que permite consultar y gestionar la documentación económica del proveedor mediante el acceso a sus facturas e ingresos, con posibilidad de filtrar la información por año, consultar registros de ejercicios anteriores y descargar los documentos correspondientes a cada operación.

<p align="center">
  <img src="assets/img/Consultar_documentos.png" alt="Interfaz de consulta de facturas e ingresos del proveedor" width="800">
</p>
<p align="center">
  <em>Figura 3. Interfaz de consulta de facturas e ingresos del proveedor.</em>
</p>

### Vendimia usuarios
Interfaz que permite consultar la información relacionada con la campaña de vendimia, incluyendo las fechas de inicio y finalización, los días asignados, el número de cajas concedidas y la normativa de entrega de uva. Además, facilita la consulta y descarga de albaranes de entrega, así como el acceso a un resumen de la cosecha con los kilos entregados, el grado medio y los datos económicos correspondientes.

<p align="center">
  <img src="assets/img/Vendimia_Usuarios.png" alt="Interfaz de consulta de información y gestión de la campaña de vendimia" width="800">
</p>
<p align="center">
  <em>Figura 4. Interfaz de consulta de información y gestión de la campaña de vendimia.</em>
</p> 



### Dashboard administrador
Interfaz principal que proporciona una visión global de la situación económica y productiva de la bodega. Permite consultar las deudas pendientes con los proveedores y las cantidades que estos adeudan a la empresa, el número de proveedores, los kilos de uva recibidos y la graduación media de la campaña. Además, muestra mediante gráficos la evolución anual de las entregas y deudas, facilita el acceso a las últimas facturas e ingresos y permite consultar el estado económico individual de cada proveedor.


<p align="center">
  <img src="assets/img/Dashboard_Admin.png" alt="Interfaz de consulta de facturas e ingresos del proveedor" width="800">
</p>
<p align="center">
  <em>Figura 5. Interfaz de consulta de facturas e ingresos del proveedor.</em>
</p> 



### Vendimia administrador
Interfaz que permite consultar la normativa de vendimia, gestionar las fechas y asignaciones de recogida de uva de los proveedores, administrar sus albaranes y consultar los resúmenes económicos y productivos de las campañas, tanto del año actual como de ejercicios anteriores.

<p align="center">
  <img src="assets/img/Vendimia_Admin.png" alt="Panel de administración de la campaña de vendimia" width="800">
</p>
<p align="center">
  <em>Figura 6. Panel de administración y gestión de la campaña de vendimia.</em>
</p>


## Instalación y ejecución

### Requisitos de software
Para la implantación de la aplicación web se necesitan los siguientes requisitos de software:
   - Servidor web.
   - Servidor de base de datos.
   - Dominio.
   - APIs externas: 
     - API do INE: permite obtener el nombre de un municipio y la provincia a la que pertenece mediante su código postal.
     - API de OpenStreetMap: permite obtener las coordenadas geográficas de la ubicación de las parcelas para mostrar las en un mapa.

### Instalación y puesta en marcha
Una vez que se cumplen los requisitos de software se realizarán los siguientes pasos para la implantación de la aplicación:
  1. **Creación de la estructura de la base de datos.**   
  Se ejecutará en el servidor de base de datos el script BD.sql ubicado en la carpeta BD del proyecto para crear la estructura necesaria para el funcionamiento de la aplicación.

  1. **Creación de los administradores de la aplicación**  
  A continuación se crearán los usuarios que van a ser los administradores de la aplicación. Para ello es necesario recopilar los seguintes datos de cada uno de ellos: DNI, nome, apellidos y correo electrónico.   
  Unha vez recogidos los datos anteriores se ejecutará el archivo UsuariosAdmin.php localizado en la carpeta controlador que contiene un modelo de código para crear los usuarios. A continuación, por motivos de seguridad se eliminará este archivo.

  1. **Carga de datos de ejemplo.**  
  Si se desea mostrar el funcionamento de la aplicación, se podrá importar en la base de datos el archivo datosExemplo.sql, ubicado en la carpeta BD, que contiene datos de ejemplo. Este paso es opcional y no es necesario para el funcionamiento normal de la aplicación.

  1. **Carga de los archivos de la aplicación**  
  Se cargarán los archivos de la aplicación en la carpeta del dominio configurado en el servidor web.

  1. **Creación de los usuarios de la aplicación**  
  Para dar de alta a los usuarios de la aplicación, los administradores utilizarán el formulario disponible en la sección "Alta usuarios", accesible desde el menú principal de la aplicación. Una vez registrados, se asignará a cada usuario una contraseña por defecto que deberán cambiar al acceder a la aplicación por primera vez mediante el formulario cambiar contraseña disponible en el inicio de la aplicación.

  1. **Acceso a la aplicación**  
  Tanto los usuarios como los administradores podrán acceder a la aplicación a través del dominio web utilizando como credenciales su correo electrónico y su contraseña.

### Acceso a la aplicación con datos de prueba
En el caso de haber cargado los datos de ejemplo en la base de datos, se podrá comprobar el funcionamiento de la aplicación utilizando las siguientes credenciales de prueba:
- **Usuario**:
  - Correo: arancha@daw.es
  - Contraseña: Arancha123.
- **Administrador**:
  - Correo: administrador@baseinfodb3.es
  - Contraseña: Arancha123.


## Autoría
Proyecto desarrollado como parte del Ciclo Superior en Desarrollo de Aplicaciones Web (DAW).

Su realización permitió aplicar y consolidar los conocimientos adquiridos durante la formación, abordando de manera autónoma las distintas fases del desarrollo de una aplicación web: análisis de requisitos, diseño, implementación de funcionalidades, integración de servicios externos y documentación.

<br>

---
*Proyecto académico desarrollado con fines formativos y demostrativos.*