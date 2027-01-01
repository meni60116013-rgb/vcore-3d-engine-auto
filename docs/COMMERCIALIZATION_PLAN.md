# ARR2611 — Plan de comercialización de VCORE 3D Engine

Estado: propuesta de lanzamiento; no autoriza cobros ni afirma disponibilidad comercial.
Fecha de revisión: 2027-01-01.

## 1. Titularidad comercial

- Titular comercial definido por el usuario: persona física.
- ARR2611 funciona como marca comercial; no se presenta como persona moral ni como entidad fiscal independiente.
- La identidad fiscal, RFC, régimen, domicilio fiscal y obligaciones de la persona titular deben confirmarse directamente con su Constancia de Situación Fiscal y un contador.
- El usuario indicó que no está seguro de su tratamiento fiscal. No asumir que está inscrito o no inscrito ante el SAT hasta verificarlo.
- No publicar datos personales del titular en materiales comerciales sin autorización expresa.

## 2. Producto inicial

VCORE 3D Engine es una aplicación web progresiva para ensamblajes paramétricos sencillos en milímetros.

Capacidades verificadas en el repositorio:
- Geometrías base: tubos circulares, ejes cilíndricos y placas.
- Posición y rotación XYZ.
- Materiales con densidades de referencia y estimación de volumen/masa.
- Árbol de componentes, selección, edición, duplicación y eliminación.
- Guardado local y exportación JSON/STL.
- Restricciones de coincidencia/distancia con solucionador iterativo limitado.
- Revisión aproximada de solapamientos mediante AABB; no es detección exacta de colisiones.
- PWA con caché del shell y módulos Three.js fijados a versión.

## 3. Límites que deben comunicarse al cliente

No presentar el producto como CAD/CAE industrial ni como software de ingeniería certificado.
No incluye actualmente solver CAD completo, detección exacta de interferencias, mallado, FEA, fatiga, simulación térmica, planos técnicos, STEP/IGES ni generación de G-code.
Los cálculos de masa son estimaciones con densidades nominales; no sustituyen datos certificados de materiales.
La primera carga necesita conexión para obtener módulos CDN; la recarga offline está cubierta por pruebas automatizadas, pero no equivale a una instalación totalmente autónoma sin red.

## 4. Modelo comercial recomendado — pendiente de validación

Fase inicial:
- Demo pública gratuita y limitada para adquisición de usuarios.
- Licencia individual/profesional de pago para uso ampliado.
- Licencia empresarial y servicios de implementación solo después de validar demanda y soporte.

No fijar precios ni publicar ofertas hasta medir costos, definir límites de licencia, soporte, actualizaciones y política de reembolso.
No implementar Stripe Connect mientras no exista un marketplace real con vendedores terceros.

## 5. Cobros e impuestos

Estado registrado en la revisión anterior:
- Cuenta Stripe ARK2611 en modo LIVE.
- No se identificaron productos, precios ni enlaces de pago activos en la consulta anterior.
- Stripe Tax figuraba pendiente de completar el domicilio fiscal principal.
- No se habían identificado registros fiscales agregados en Stripe.
- El tratamiento fiscal de la persona física titular sigue sin confirmarse.

Acción bloqueada hasta completar formalización fiscal:
- No crear Payment Links LIVE.
- No activar automatic_tax ni inventar registros fiscales.
- No anunciar que se recauda IVA ni que la facturación está configurada.

Antes de cobrar: revisar la Constancia de Situación Fiscal, confirmar régimen, actividades y obligaciones; validar con un contador el tratamiento de ISR/IVA y CFDI; confirmar domicilio fiscal y revisar la configuración de Stripe Tax. La inscripción fiscal y los registros ante autoridades no los realiza Stripe. Este documento no determina ni sustituye asesoría fiscal.

## 6. Distribución y despliegue

- El repositorio GitHub es la fuente de verdad.
- GitHub Actions valida el código y produce un paquete de fuentes con SHA-256.
- El workflow consultado en el repositorio ejecuta pruebas Node y Chromium, valida manifiestos y empaqueta fuentes.
- La ejecución CI #149 asociada al PR #3 terminó en success el 2026-12-30, antes de esta actualización documental.
- La creación del proyecto Vercel desde el conector fue rechazada con HTTP 403; el despliegue público mediante Vercel no está verificado.
- No publicar una URL de producción hasta comprobar el despliegue y probarlo.

## 7. Puertas de lanzamiento

1. Revisar licencias de dependencias y fijar política de uso comercial.
2. Confirmar titularidad y procedencia de todas las contribuciones.
3. Completar pruebas de navegador y pruebas en Android real; registrar resultados.
4. Añadir una página comercial con capturas auténticas, alcance y límites.
5. Definir precio, moneda, periodicidad, soporte y reembolsos.
6. Resolver situación fiscal y facturación de la persona física titular.
7. Configurar Stripe en modo LIVE únicamente después de superar los pasos anteriores.
8. Probar el flujo de compra, acceso/licencia, cancelación y reembolso antes de anunciar ventas.

## 8. Criterios de evidencia

Cada hito se considera completado solo con evidencia verificable: commit, ejecución CI, URL accesible, prueba reproducible o confirmación del proveedor. Las propuestas no se reportan como implementaciones.

## 9. Propiedad intelectual y dependencias

Hallazgos de la revisión:
- No se encontró un archivo `LICENSE` en la raíz del repositorio.
- No se encontró `package-lock.json`.
- La aplicación carga Three.js desde un CDN fijado a versión; antes de comercializar se debe registrar la licencia de Three.js y de cualquier otra dependencia incorporada, conservar avisos exigidos y revisar los términos de los recursos externos.
- La ausencia de un archivo LICENSE no convierte el repositorio en software de libre uso: por defecto, no concede a terceros una licencia abierta. El titular debe confirmar que posee o controla los derechos sobre todo el código, marcas, recursos y aportaciones antes de otorgar licencias comerciales.
- No agregar una licencia de terceros ni cambiar la visibilidad del repositorio sin decisión expresa del titular.

Puerta obligatoria antes de ventas: confirmar titularidad y procedencia de contribuciones, auditar dependencias y decidir una licencia comercial/EULA propia. No presentar la ausencia de LICENSE como impedimento para que el titular explote derechos que realmente posee; sí es un bloqueo para conceder términos claros a clientes y colaboradores.
