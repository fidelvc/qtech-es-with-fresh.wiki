# El proyecto

Este proyecto está orientado como una página de empresa, inicialmente a ofrecer servicios y productos, la idea es ofrecer una resumen de los productos y servicios y facilitar a los clientes potenciales a entender cómo trabajamos. 

El primer objetivo sería, desplegar una página estática completa, incluyendo las páginas e información para las páginas de inicio, servicios, productos, contacto, entre otros. Durante esta fase también evaluaremos el comportamiento de "deno deploy" y su plataforma. 

## Entorno y herramientas de desarrollo

La página ya está desplegada en [https://qtech-es.deno.dev/](https://qtech-es.deno.dev/). 
El proyecto está desarrollado con [Deno fresh](https://fresh.deno.dev/docs/introduction) y el proyecto está disponible en github, este es el link del proyecto [qtech-es en github](https://github.com/fidelvc/qtech-es-with-fresh)

### Instalación

1. Instala Deno y dentro del proyecto bastará con ejecutar ``deno task start`` para ver el preview en un servidor local.
2. El proyecto ya se ha desplegado, pero el proceso incial fue. Primero ``deno task build``, este prepara el archivo main.ts y después, ``deployctl deploy``, para usar este comando se debe instalar deno deploy. Habiendo tenido la cuenta en Deno bastó con confirmar el proceso. 
3. Según la configuración del proyecto en deno deploy, los cambios se actualizan mediante el push sobre el branch main. 

