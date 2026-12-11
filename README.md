# Sitio web de Bravo Digital Solutions

Sitio estático (HTML y CSS, sin compilación ni dependencias) que reemplaza al
WordPress con Divi de bravodigitalsolutions.net. Sale de la maqueta aprobada en
Claude ("Bravo Digital Solutions — Rediseño web").

## Páginas

| Archivo | Contenido |
|---|---|
| `index.html` | Home: Bravo Boxes primero, seguridad, para quién trabajamos, servicios, industrias, resumen de desarrollo de software y apps, clientes, nosotros y contacto. |
| `bravo-boxes.html` | Landing de Bravo Boxes (plataforma de optimización con IA, en modalidad SeaS: Service as a Software), con la sección de planes. Sin precios. |
| `appro-erp-y-apps.html` | Landing de APPro ERP y apps. Los planes y los botones de acción llevan a approerp.com. |
| `pt/` | Las mismas tres páginas en portugués de Brasil: `index.html`, `bravo-boxes.html` y `appro-erp-e-apps.html`. |
| `assets/img/` | Imágenes y logos, compartidos por los dos idiomas. |

Cada página tiene en el menú un selector ES / PT que lleva a su versión en el
otro idioma.

Bravo Boxes y APPro ERP van separados a propósito: Boxes no menciona APPro y la
página de APPro no menciona Boxes.

## Ver el sitio en local

Abrir `index.html` en el navegador. No hace falta servidor.

## Publicar

Cualquier hosting de archivos estáticos sirve: se suben los archivos tal cual y
se apunta el dominio. Antes de cambiar el DNS de bravodigitalsolutions.net,
conviene guardar una copia del WordPress actual.

## Pendiente antes de publicar

- **Contacto**: los botones de WhatsApp, demo y LinkedIn apuntan a `#contacto`.
  Falta el número de WhatsApp, el correo o formulario, y los LinkedIn del equipo.
- **Logos de clientes**: confirmar la autorización de cada marca, en especial
  Michelin y Bridgestone. Faltan logos de clientes de Argentina.
- **CRM Michelin**: falta el alcance.
- **Testimonios** de Marsili y Stop and Go: faltan los enlaces.
- **Portugués**: que alguien de Brasil revise los textos.
- **Fuentes**: se cargan desde Google Fonts (Inter y Source Serif 4).

## Datos

Las capturas de Bravo Boxes son de la demo, con datos inventados. No se publican
capturas ni ejemplos con datos reales de clientes, patentes ni empleados de los
talleres.
