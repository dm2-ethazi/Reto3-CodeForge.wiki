# 9 · Conclusión

## 9.1 Qué hemos aprendido

**Diseño de sistemas**

- A **separar responsabilidades** de verdad: una sola API con todas las reglas hace que tres clientes muy distintos (JavaFX, Kotlin y C#) se mantengan coherentes sin sincronizar nada entre ellos.
- Que **cada dato debe tener un solo dueño**. Duplicar el personaje en dos bases parecía sencillo y el feedback del cliente nos enseñó por qué no lo es.
- A elegir el almacén por el tipo de dato: **objeto-relacional** para hechos que hay que validar y filtrar, **XML nativo** para texto jerárquico, **ficheros por hash** para binarios y **MessagePack** para una caché portable.


**Cada cliente**

- **Escritorio:** JavaFX con FXML, tareas en segundo plano para no bloquear la interfaz, informes con JasperReports, fat JAR para Windows y Linux, accesibilidad por teclado y tres idiomas.
- **Android:** MVVM, Paging 3, CameraX, permisos en el momento de usarlos, subida en streaming, almacenamiento cifrado del token y modo sin conexión verificado.
- **Unity:** Input System, raycast para interactuar, vídeo en Render Texture, peticiones HTTP con `UnityWebRequest` y optimización para GPU integrada.

---

## 9.2 Valoración técnica del proyecto

| Aspecto | Valoración |
|---|---|
| **Arquitectura** | Sólida: una API con capas claras (`routers → servicios → repos`), repositorios intercambiables y clientes sin acceso directo a datos |
| **Persistencia** | Cumple los cinco formatos del pliego (JSON, PostgreSQL objeto-relacional, XML nativo, CSV y binario) con un reparto justificado y sin duplicar datos |
| **Calidad** | 171 pruebas en el backend (84,62 %) y 122 en el escritorio (84,86 %), ambos por encima del 80 % exigido y comprobados en CI; Android con pruebas JVM, instrumentadas, Detekt y Lint |
| **Seguridad** | Roles en el token, contraseñas con Argon2id, secretos fuera de Git y logs sin credenciales. Pendiente: HTTPS obligatorio y gestión de cuentas |
| **Experiencia de usuario** | Tres clientes con la misma paleta, tres idiomas, accesibilidad por teclado y consulta sin conexión |
| **Operación** | Despliegue con un comando, migraciones automáticas, logs con trazabilidad por petición. Pendiente: copias programadas y métricas externas |
| **Puntos débiles** | Android y Unity fuera del CI; algunos límites distintos entre clientes; Unity depende de la red |

**En resumen:** el sistema resuelve el problema planteado —un anuario con datos externos sucios, editado desde varios dispositivos y consultable incluso sin red— con decisiones justificadas y verificables. Las mejoras pendientes ([8.2](8-Problemas-y-mejoras#82-qué-mejoraríamos-con-más-tiempo)) son de ampliación y operación, no de diseño.

---

[Volver al inicio](Home)
