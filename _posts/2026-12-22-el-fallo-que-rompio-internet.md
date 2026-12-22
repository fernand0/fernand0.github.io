---
layout: post
title: "Los proyectos de software libre de los que nadie se acuerda hasta que aparecen los problemas"
date: "2026-12-22 14:44:36 +0200"
category: seguridad
tags:
- seguridad
- mantenedores
- gestores
- proyectos
- software libre
imagefeature: "https://live.staticflickr.com/65535/55596791444_da947fca77_z.jpg"
---

<a data-flickr-embed="true" href="https://www.flickr.com/photos/fernand0/55596791444/" title="Colección de figuritas de animales"><img src="https://live.staticflickr.com/65535/55596791444_da947fca77_z.jpg" width="640" height="427" alt="Colección de figuritas de animales"/></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

Cualquiera que venga por aquí de vez en cuando sabe que este no es un sitio de actualidad. En esta ocasión todavía menos, porque traemos un relato de un fallo del que ya se ha hablado mucho, pero con la característica de que hace un buen resumen, ya con algo de perspectiva, varios años después. Se trata de [Inside the breach that broke the internet: The untold story of Log4Shell](https://blog.github.com/open-source/inside-the-breach-that-broke-the-internet-the-untold-story-of-log4shell/). Hablamos de este fallo en [Lo que podemos aprender sobre el fallo de Log4j y la cadena de suministro](/log4j-la-cadena-suministro/) y lo nombramos en [Cuando el desarrollador quiere llamar la atención sobre la cadena de suministro](/dominios-y-responsabilidades/).

Se trata de una entrada en el blog de GitHub donde se cuenta el punto de vista de una de las personas del equipo que mantiene esa aplicación.

> This is the untold story of how one maintainer and the Log4j team navigated a crisis that exposed critical gaps in our digital infrastructure and demonstrated the importance of open source security and sustainability.

Log4j es un conjunto de programas básicos para muchas otras aplicaciones. Sirve para realizar el registro de actividad de estas y se da por supuesto como una pieza que funciona, se utiliza y resuelve el problema.

> Log4j is foundational software. This 20+ year-old Java logging library quietly powers system events in applications worldwide, like user logins and calculation results.

El fallo aparecía en una característica inocente que permitía cargar componentes desde servidores remotos, pero que no hacía las validaciones adecuadas.

> But the library didn’t validate whether JNDI lookup strings were coming from trusted sources.

Un atacante podía introducir una cadena maliciosa en algún formulario y ejecutar código en el sistema objetivo.

> An attacker could input a malicious JNDI string into any application field that gets logged—a username field, a search box, even a Minecraft chat message—and execute remote code on the target system.

Estos proyectos los gestionan muchas veces pequeños grupos de personas que dedican su tiempo libre a la tarea. En casos como este, se convierten en piezas clave de la infraestructura de internet.

> Christian and his team, mostly volunteers, suddenly found themselves responsible for patching a vulnerability affecting half the internet.

Casi siempre, además, cuando se descubre un fallo aparecen nuevos problemas.

> Fixing the initial vulnerability led to the discovery of additional issues ...

Y aparece gente cuyo trabajo depende de ese proyecto que puede tener reacciones tan humanas como protestar airadamente, aunque también aparecen apoyos.

> Meanwhile, the community response was mixed. “On the one hand, you have people who really hate you, and on the other hand, you have people who are really behind you,” Christian explains.

Luego hace un poco de publicidad sobre los proyectos de GitHub relacionados con la seguridad de este tipo de iniciativas, proporciona consejos (parecidos a los que ya hemos visto por aquí en otras ocasiones), y recuerda a la industria que debe tomar medidas para que estos proyectos sean sostenibles y no se conviertan en un problema, para terminar recordando el papel que pueden representar los diferentes agentes y algunas ideas más.

Interesante.
