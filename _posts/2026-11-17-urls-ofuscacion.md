---
layout: post
title: "Las URL y cómo las usan para confundir a los usuarios"
date: "2026-11-17 14:44:36 +0200"
category: seguridad
tags:
- seguridad
- web
- URL
- phishing
imagefeature: "https://live.staticflickr.com/65535/51982584402_1a3cb19f94_z.jpg"
---

<a data-flickr-embed="true" href="https://www.flickr.com/photos/fernand0/51982584402/" title="Cúpula con trampantojos"><img src="https://live.staticflickr.com/65535/51982584402_1a3cb19f94_z.jpg" width="427" height="640" alt="Cúpula con trampantojos"/></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

En [URL Ofuscadas: El Arte de Ocultar Enlaces Maliciosos](https://www.flu-project.com/2025/09/tecnicas-avanzadas-ofuscacion-url.html) encontramos un texto interesante, sobre todo en estos tiempos que parece que el empeño es ocultarnos la web (incluso en los navegadores) y hacer más difícil prestar atención a los detalles que pueden ayudarnos a sospechar si algo va mal.

La idea consiste en ocultar los enlaces de forma que no parezcan maliciosos.

> La ofuscación de enlaces facilita eludir controles de seguridad tradicionales como filtros de correo, motores antimalware o gateways web y reduce la probabilidad de que un analista o usuario final identifique el riesgo en una inspección rápida.

Hay varias formas, entre las que destacan los acortadores: esos sistemas que permiten reducir la longitud de la URL para enviarla, copiarla o incluso escribirla.

>  El problema es que esa misma característica ha sido aprovechada durante años por atacantes para ocultar destinos maliciosos detrás de una apariencia inofensiva.

También se suelen utilizar redirecciones, normalmente a través de dominios legítimos, pero comprometidos. En este caso, la dirección parece normal, pero nos lleva a otra que ya puede serlo o no, y eso sirve para confundir al usuario y a las herramientas que pueda estar utilizando.

> El problema para los equipos de seguridad es evidente. Un sandbox o un filtro de correo puede detectar y bloquear el primer salto, pero pasar por alto el segundo o tercero, que es justo donde espera el payload o la página de phishing.

Otro clásico son los subdominios: vemos el dominio que nos interesa, pero no nos damos cuenta de que está como subdominio de otro que controla el atacante.

> A primera vista, muchos solo leen “login.banco.com” y dan por hecho que están frente al portal de su banco. Sin embargo, el dominio real es “seguro-online[.]xyz”, y todo lo que está antes no es más que un subdominio diseñado para generar confianza.

También se usan de vez en cuando los juegos de caracteres alternativos: algunos contienen caracteres que se parecen a los nuestros, pero que no lo son.

> Este tipo de ofuscación es particularmente peligrosa porque apela directamente a la confianza visual. Los usuarios creen que están en un sitio legítimo, introducen sus credenciales y ni siquiera sospechan del engaño.

Avanzando un poco, nos habla de la codificación de la URL.

> El principio es sencillo: esconder el destino real utilizando representaciones alternativas de texto o direcciones que los navegadores saben interpretar, pero que no resultan evidentes para un ojo humano.

También nos pueden confundir cambiando el *schema* (la primera parte de la URL: http://, https://, ftp://...)

> Ejemplo:

> https://banco.com@malicioso.com/login

> A simple vista, muchos usuarios leen banco.com y asumen que el enlace pertenece al portal legítimo de su banco. Sin embargo, todo lo que aparece antes del @ es tratado como credenciales, y el dominio real al que se conecta el navegador es malicioso.com.

Termina con una prueba de concepto que incluye una ofuscación utilizando algunas de las técnicas.

En cualquier caso, y por si a alguien le parece muy básico lo que decimos, esta lectura me ha recordado el artículo que leí hace algún tiempo, [How Experts Detect Phishing Scam Emails](https://rickwash.com/papers/journal/phishing-experts.html), donde nos recordaban lo complejo que es el tema y las dificultades que tiene estar seguros de que estamos en el sitio correcto, incluso cuando lo estamos.
Para mí fue una lectura muy esclarecedora.
