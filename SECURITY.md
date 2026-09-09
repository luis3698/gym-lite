# Política de seguridad

## Versiones soportadas

GymManager Lite se distribuye como un único instalador (`GymManagerLite-Setup.exe`)
sin versiones paralelas mantenidas: solo se da soporte y se corrigen
vulnerabilidades sobre la **última versión publicada**. Si encuentras un
problema, confirma primero que ocurre con la versión más reciente del
instalador antes de reportarlo.

## Alcance

Este software maneja información sensible en el equipo donde se instala:
datos personales de clientes, información financiera (caja, transacciones,
recibos) y, si el módulo de control de acceso está activo, descriptores
faciales para el reconocimiento biométrico. También incluye un sistema de
licenciamiento contra Firebase. Cualquier hallazgo relacionado con:

- fuga o acceso indebido a datos de clientes o de caja,
- bypass de autenticación o de control de roles dentro de la aplicación,
- manipulación del cache de licencia o de la validación contra Firebase,
- inyección SQL, XSS, o cualquier vulnerabilidad de la lista OWASP Top 10,

se considera un reporte de seguridad válido.

## Cómo reportar una vulnerabilidad

**No abras un issue público** para vulnerabilidades de seguridad. En su
lugar, escribe directamente a **luisgerardomancilla3698@gmail.com** con:

- una descripción del problema y su impacto potencial,
- los pasos para reproducirlo (o una prueba de concepto),
- la versión del instalador afectada.

Se confirmará la recepción en un plazo razonable y, una vez validado el
reporte, se trabajará en una corrección antes de hacer cualquier divulgación
pública. Se agradece —y se dará crédito, si el reportante lo desea— a quien
reporte responsablemente antes de divulgar el problema por otro medio.
