# Monitoreo-con-acelerometro-GPS-y-GMS

## Descripción General
Este proyecto consiste en un sistema de monitoreo que utiliza un sensor MPU9250 para recoger datos de movimiento, un módulo GPS para obtener la ubicación geográfica y un módulo GSM para la comunicación remota. El sistema puede ser utilizado para seguimiento en tiempo real de objetos o personas en movimiento.

## Componentes y Tecnologías
- **Arduino Mega**: Placa base para manejar las conexiones.
- **MPU9250**: Sensor de movimiento que incluye acelerómetro, giroscopio y magnetómetro.
- **TinyGPS**: Librería para manejar la comunicación con el módulo GPS.
- **GSM Module**: Para la comunicación de datos móviles.
- **ArduinoHttpClient**: Librería utilizada para realizar llamadas API HTTP/RESTful.

## Instalación y Uso
- Instalar las librerías requeridas mediante el gestor de librerías de Arduino o descargarlas desde los enlaces proporcionados en el código.
- Conectar los módulos de hardware según el esquemático proporcionado en la sección de comentarios del código.
- Cargar el programa en el Arduino Mega y conectar los módulos GPS y GSM.
- Verificar la configuración y calibración del sensor MPU9250.

## Ejemplos de Uso
- Monitoreo de vehículos en tiempo real para la gestión de flotas.
- Seguimiento de objetos valiosos durante el transporte.
- Uso en aplicaciones de seguridad personal para enviar alertas de ubicación.

## Contribuciones y Desarrollo Futuro
- Mejoras en la eficiencia energética del sistema para prolongar la vida de la batería en aplicaciones portátiles.
- Implementación de funcionalidades adicionales como geocercas y alertas automáticas basadas en condiciones preestablecidas.
- Contribuciones en forma de código, sugerencias de características o documentación son bienvenidas.
"""


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
