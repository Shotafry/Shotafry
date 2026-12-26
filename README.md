![Bray Lozano, especialista en ciberseguridad](imagenes/banner.svg)

Soy especialista en ciberseguridad en Fonestar Sistemas, con días bastante distintos entre sí. Hay semanas de escanear vulnerabilidades, revisar repositorios y montar controles de SecOps, otras de simular ataques o campañas de phishing, y casi siempre algo de normativa, incidentes o formación a la plantilla.

Empecé de joven, allá por 2011, arreglando ordenadores. De los años de soporte me quedan la costumbre de buscar la causa antes de tocar nada y la de explicar las cosas para que las entienda cualquiera.

<details>
<summary><b>Ver más</b></summary>
<br>

La IA me pilló estudiando, así que aprendí a trabajar en seguridad con ella al lado. Recuerdo pasarme horas con una consulta de KQL para encontrar una sola cosa entre miles de registros. Con agentes que cruzan varias fuentes a la vez es cuestión de minutos, un tiempo que ahora dedico a entender lo que ha salido.

Con las herramientas me ha pasado igual: Talos y Nexo están hechos con agentes, con mis pruebas y controles de seguridad de por medio, cuando antes me habría quedado en un par de scripts. Hoy aporto en áreas que hace unos años habría tenido que dejar en manos de otro.

Uno de mis pasatiempos es desmontar vulnerabilidades famosas. Metabase publicó la suya casi sin detalles, así que reconstruí el ataque con técnicas de diff sobre el parche y muchas inyecciones de prueba, hasta tener una prueba de concepto funcional en varias versiones. Los agentes me quitan las horas más pesadas de ese trabajo, las que antes me dejaban fuera de este tipo de fallos.

</details>

[braylozano.com](https://braylozano.com) - [LinkedIn](https://www.linkedin.com/in/braylozano) - [contacto@braylozano.com](mailto:contacto@braylozano.com)

## Seguridad

<table>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/Shotafry/Talos"><img src="imagenes/talos.svg" alt="Talos"></a><br><b><a href="https://github.com/Shotafry/Talos">Talos</a></b><br>Audita la seguridad de un equipo Linux o Windows con 156 comprobaciones y explica cómo corregir cada fallo.</td>
    <td width="50%" valign="top"><a href="https://github.com/Shotafry/CopyFail-Exploits-CVE-2026-31431"><img src="imagenes/copy-fail.svg" alt="Copy Fail"></a><br><b><a href="https://github.com/Shotafry/CopyFail-Exploits-CVE-2026-31431">Copy Fail</a></b><br>Investigación sobre un fallo del kernel de Linux que da permisos de administrador a cualquier usuario.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/Shotafry/laboratorio-tfm"><img src="imagenes/laboratorio-tfm.svg" alt="Laboratorio TFM"></a><br><b><a href="https://github.com/Shotafry/laboratorio-tfm">Laboratorio TFM</a></b><br>Cinco máquinas en cuatro redes aisladas para practicar ataque y defensa, con Active Directory y Wazuh.</td>
    <td width="50%" valign="top"><img src="imagenes/metabase.svg" alt="Metabase"><br><b>Metabase</b> - Privado<br>Prueba de concepto funcional de una inyección SQL, reconstruida con técnicas de diff y pruebas de inyección. Contrastada en varias versiones.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/Shotafry/keycloak-postgres-realm-import"><img src="imagenes/keycloak.svg" alt="Keycloak"></a><br><b><a href="https://github.com/Shotafry/keycloak-postgres-realm-import">Keycloak</a></b><br>Servidor de identidad con Docker Compose que importa su configuración en el primer arranque.</td>
    <td width="50%" valign="top"><a href="#secops-workflows"><img src="imagenes/secops-workflows.svg" alt="SecOps Workflows"></a><br><b><a href="#secops-workflows">SecOps Workflows</a></b> - Privado<br>Cinco controles de seguridad que revisan cada cambio antes de llegar a producción.</td>
  </tr>
</table>

### SecOps Workflows

Plantillas para GitHub Actions que analizan cada pull request y bloquean solo los fallos nuevos.

| Control | Herramienta | Qué detecta |
| --- | --- | --- |
| Secretos | betterleaks | Claves y contraseñas en cualquier commit del cambio |
| Dependencias | osv-scanner | Librerías con vulnerabilidades conocidas que el código utiliza |
| Código | opengrep, con reglas propias | Inyección SQL, ejecución de órdenes, TLS sin verificar y credenciales escritas en el código |
| Imágenes | Trivy | Vulnerabilidades en las imágenes de contenedor |
| Flujos | zizmor | Acciones sin fijar, permisos excesivos e inyección en GitHub Actions |

## Ecosistema propio

<table>
  <tr>
    <td width="50%" valign="top"><img src="imagenes/nexo.svg" alt="Nexo"><br><b>Nexo</b> - Privado<br>Centro de control de mi homelab en Rust y React. Vigila los servicios, recupera ficheros de las copias, apaga el servidor en orden si se va la luz y avisa por Telegram.</td>
    <td width="50%" valign="top"><img src="imagenes/eter.svg" alt="Éter"><br><b>Éter</b> - Privado<br>Sistema de diseño del que salen mi escritorio Linux, el menú de mis televisiones y mis webs, con las mismas piezas en todos.</td>
  </tr>
</table>

## Webs

<table>
  <tr>
    <td width="50%" valign="top"><a href="https://1mpulso.com"><img src="imagenes/1mpulso.webp" alt="1mpulso"></a><br><b><a href="https://1mpulso.com">1mpulso</a></b><br>Mi estudio de webs, aplicaciones a medida y seguridad para negocios pequeños.</td>
    <td width="50%" valign="top"><a href="https://multiserviciosizhar.com"><img src="imagenes/izhar.webp" alt="Multiservicios Izhar"></a><br><b><a href="https://multiserviciosizhar.com">Multiservicios Izhar</a></b><br>Web de una empresa de reformas de Madrid, hecha con 1mpulso.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/CybESphere"><img src="imagenes/cybesphere.webp" alt="CybESphere"></a><br><b><a href="https://github.com/CybESphere">CybESphere</a></b><br>Plataforma para reunir los eventos de ciberseguridad de España, ahora en pausa. Es un proyecto en equipo en el que me encargué del desarrollo y de la seguridad.</td>
    <td width="50%" valign="top"><a href="https://github.com/Shotafry/fundamentos-web"><img src="imagenes/fundamentos-web.svg" alt="Fundamentos web"></a><br><b><a href="https://github.com/Shotafry/fundamentos-web">Fundamentos web</a></b><br>Las webs con las que aprendí HTML, CSS y JavaScript en 2024, con sus correcciones actuales.</td>
  </tr>
</table>

## Formación

| Formación | Centro | Contenido |
| --- | --- | --- |
| Especialización en Ciberseguridad | UNIR, programa Cantabria Tech Talent | Programa del Gobierno de Cantabria con prácticas en empresa. Entré entre los 68 seleccionados de 765 candidatos |
| Máster de Ciberseguridad | Avalado por la UCAM | Seguridad ofensiva, defensa, análisis forense y cumplimiento. Terminó con el [Laboratorio TFM](https://github.com/Shotafry/laboratorio-tfm) |
| Administración de Sistemas Informáticos en Red | Prometeo by ThePower | Windows Server, Linux, redes, bases de datos, virtualización y copias |

### Certificaciones y cursos

| Tema | Certificaciones y cursos |
| --- | --- |
| Pentesting | eJPTv2 de INE Security, pentesting con agentes de IA de NetSentinel y taller de hacking ético del INCIBE |
| Defensa | Protección contra amenazas y mitigación de incidentes con Microsoft Defender |
| Nube y contenedores | AWS Academy Cloud Foundations, Docker, Kubernetes y DevOps |
| Redes | Cuatro cursos de Cisco Networking Academy, de fundamentos a configuración de equipos |

## Charlas y colaboraciones

Como cibercooperante del INCIBE doy talleres de concienciación en colegios de Cantabria. Si quieres uno para tu centro o asociación, o tienes entre manos un proyecto de seguridad donde pueda ayudar, escríbeme a [contacto@braylozano.com](mailto:contacto@braylozano.com).
