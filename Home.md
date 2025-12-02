# Welcome to the Proyecto-LPWWW-202502 wiki!

Este proyecto propone una solución que centraliza las tareas de venta, despacho y administración de un establecimiento de sushi, construido particularmente para el negocio *Fukusuke Sushi*.

### Stack tecnológico

Para las tecnologías optamos por
- **React** para el front-end: Como tristemente estamos obligados a usar *javascript* y sus derivados a la hora de trabajar en web, optamos por React al ser una de las herramientas más usadas con el fin correspondiente en proyectos de pequeña y gran escala, tiene mucha documentación e información disponible en internet gracias a la gran comunidad que lo usa y es el framework que nos permitiría pasar a mobile de una forma más ágil en el futuro (React Native).
- **FastAPI** para el back-end: Es una de las herramientas más comunes al escribir servidores back-end y su orientación a construcción de endpoints más su documentación automática de los mismos, nos permitió dejar una base funcional y testeable mucho antes de tener un front-end. Una de las principales preocupaciones era agilizar el desarrollo de la aplicación, por lo que fue imperativo el uso de un framework de *python*, que es el lenguaje más familiar para todos los informáticos de la USM y dada una muy buena experiencia previa usando *FastAPI*, nos decantamos por este framework.
- **PostgreSQL** como base de datos: Una de las bases de datos más comunes, mantenidas y versátiles disponibles. Muy usada para proyectos de pequeña y gran escala. Ya tenemos experiencia con esta base de datos y conocemos las características adicionales que nos podrían servir en caso de querer evolucionar el modelo de datos, como soporte nativo para columnas en formato ```JSON```, soporte para funcionar como base de datos vectorial, etc.
¿Por qué no usar una base de datos no relacional? - Si bien pudimos usar MongoDB para tener más flexibilidad en las primeras etapas de desarrollo, como el modelo de datos es perfectamente representable con tablas clásicas, no vimos la necesidad de usar alguna base de datos con un paradigma distinto.


## Otras Secciones

- **[API Contract](https://github.com/Neichoo/Proyecto-LPWWW-202502/wiki/Api-Contract)**
- **[Diagrama de Clases](https://github.com/Neichoo/Proyecto-LPWWW-202502/wiki/Diagrama-de-Clases)**
- **[Diagrama de Componentes](https://github.com/Neichoo/Proyecto-LPWWW-202502/wiki/Diagrama-de-Componentes)**
- **[Modelo de Negocios](https://github.com/Neichoo/Proyecto-LPWWW-202502/wiki/Modelo-de-Negocios)**
