# Silver Sport · Soporte web para Android

Repositorio auxiliar para la verificación de dominio de la aplicación Android de Silver Sport. No contiene el código fuente completo ni sustituye el repositorio web principal.

## Proyectos relacionados
- [Silver Sport RD](https://silversportrd.com/): sitio público de resultados, noticias y estadísticas deportivas.
- [Repositorio web principal](https://github.com/silveriojmm/silver-sport-web): código y recursos de la plataforma web.

## Arquitectura y lenguajes

Repositorio estático alojado mediante GitHub Pages. Contiene `.nojekyll`, recursos de verificación web en `.well-known/` y un artefacto APK histórico. No necesita compilador ni servidor de aplicaciones. La asociación Android utiliza JSON: un formato estructurado, no un lenguaje de programación. No existe una interfaz HTML/CSS de aplicación que explicar aquí; el CSS de Silver Sport se documenta en el repositorio web.

## Servicios
- **GitHub:** almacena los archivos de asociación y los cambios.
- **GitHub Pages:** publica esos recursos en HTTPS. Para un entorno propio, crear un repositorio estático y habilitar Pages desde Settings utilizando únicamente los archivos de asociación autorizados.
- **Android App Links / Digital Asset Links:** permiten que Android compruebe la asociación del dominio con la aplicación firmada. Consultar [documentación oficial](https://developer.android.com/training/app-links). El identificador y la huella pública de la firma deben corresponder exactamente al APK previsto; conservar los archivos de firma privados.

## Mantenimiento y verificación
1. Conservar la estructura de archivos estáticos; trabajar primero en una copia de pruebas.
2. Validar formato JSON y respuesta HTTP.
3. Comprobar asociación con la identidad de la aplicación y su firma autorizada usando herramientas oficiales Android.
4. Revisar despliegue Pages y comprobar acceso HTTPS a los recursos previstos.

## Estado de distribución
El APK 0.1.4 presente es histórico. No se documenta como la versión corriente ni se recomienda instalarlo sin comprobar el lanzamiento vigente y su firma. La compilación y las pruebas de la app se mantienen separadas. No publicar claves privadas, credenciales, archivos de firma ni datos de usuarios.

**Autor:** José Manuel Martínez Silverio.

## Inventario técnico auditado
Corte público main, commit 2a1f4e5, anterior a esta ampliación. Cuatro archivos: no contiene HTML, CSS, JavaScript ni código fuente Android.

| Archivo o grupo | Tipo | Líneas / función |
|---|---|---|
| README.md (versión anterior) | Markdown | 27; documentación |
| .nojekyll | Control de publicación | 1; publicación estática |
| .well-known/ (archivo de verificación) | JSON | Configuración auxiliar, sin recuento de líneas en esta auditoría |
| SILVER-SPORT-0.1.4.apk | Binario histórico | No aplica: no es código fuente ni versión vigente acreditada |

HTML 0, CSS 0, JavaScript 0. Dos archivos de texto auditados, 28 líneas; JSON excluido para no replicar detalles de asociación. El APK no se abrió ni ejecutó.
