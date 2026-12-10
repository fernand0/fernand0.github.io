---
layout: post
title: "La gestión de secretos: algunas ideas para empezar"
date: "2026-12-10 14:44:36 +0200"
category: seguridad
tags:
- seguridad
- secretos
- credenciales
imagefeature: "https://live.staticflickr.com/65535/55596791234_c5b955861d_z.jpg"
---

<a data-flickr-embed="true" href="https://www.flickr.com/photos/fernand0/55596791234/" title="Sarcófago periodo romano"><img src="https://live.staticflickr.com/65535/55596791234_c5b955861d_z.jpg" width="640" height="427" alt="Sarcófago periodo romano"/></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

Un tema que me llama la atención desde hace algún tiempo y al que no estoy seguro que todo el mundo esté prestando suficiente atención es la gestión de secretos: [Secrets Management: Keeping API Keys and Credentials Safe](https://dev.to/vanessamadison/secrets-management-keeping-api-keys-and-credentials-safe-140h). Nuestras aplicaciones necesitan contraseñas, credenciales, *tokens*, y muchas veces podemos verlos directamente escritos en el código o, en el mejor de los casos, en ficheros auxiliares asociados a este.

El artículo es un resumen de recomendaciones, que pueden ser de utilidad.

* Usar variables de entorno en lugar de poner los valores en el código.

> 1. Use Environment Variables, Not Hardcoded Values

Sería el mínimo, pero no desde luego el objetivo para tener un sistema seguro.

> Environment variables are the bare minimum, but they're not foolproof.

* No tener los ficheros de entorno en el control de versiones.

>  2. Never Commit .env Files

* Utilizar servicios dedicados de gestión de secretos.

> 3. Use Dedicated Secrets Management Services

Hay varios en la nube:

> Tools like AWS Secrets Manager, HashiCorp Vault, or Azure Key Vault provide encryption, rotation, and audit logging.

* Acordarse de la rotación de secretos.

> 4. Implement Secret Rotation

La gestión incluye cambiarlos de vez en cuando, para limitar el riesgo si esas credenciales llegan a ser comprometidas.

* Hacer seguimiento del acceso a los secretos.

> 5. Monitor Secret Access

Nunca podremos saber qué ha ido mal si no tenemos un registro de quién o qué va teniendo acceso a estos recursos.

> Log every access to secrets. Unusual access patterns (off-hours, multiple services, rapid requests) are red flags.

* Separar los secretos según el entorno.

> 6. Separate Secrets by Environment

No son lo mismo los entornos de producción, desarrollo...

Interesante, al menos para empezar a pensar en estas cosas.

