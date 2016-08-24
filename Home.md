# **Curso Spring 2016**

## introduccion a Spring
* procesamiento de una consulta en spring
* configuracion basica
* definir el controlador y asociarlo a una url

leer parametros Http(campos de formularios)
mostrar la vista
procesamiento de un formulario
la vista con los taglibs de tymeleaft
validar datos
los mensajes de error

## creacion de servicios
## definir los modelos
## conectar con la base de datos
## pasar datos a la vista



# **PASOS PARA CREAR EL PROYECTO:**

Crear el proyecto con el nombre Cursospring
copiar las librerias en la carpeta lib ubicada en WebContent > WEB-INF
crear los siguientes paquetes en la carpeta src:
* controladores
* servicios
* modelos
* configuraciones
crear las siguientes carpetas en WebContent:
* vistas
* css
* js
* img
* fonts
crear el archivo index.html en la carpeta vistas

En el paquete configuraciones crear las siguientes clases:
* Webxml extends WebMvcConfigurationSupport:
`@Configuration`
`@ComponentScan( {"controladores","servicios"} )`
* Dispacher extends AbstractAnnotationConfigDispatcherServletInitializer
implementar los metodos necesarios

En el paquete controladores crear la clase Principal:
`@Controller`
`@RequestMapping`


Configurar los mapeos de la vista:
* En la clase Webxml @Bean
>> ViewResolver 
>> ThymeleafViewResolver
>> SpringTemplateEngine
>> SpringTemplateEngine
>> TemplateResolver
>> ServletContextTemplateResolver

**[Libros de ayuda](https://drive.google.com/open?id=0B_CUZTeGcWwEd3ZXbGFXQkNyVXM)**