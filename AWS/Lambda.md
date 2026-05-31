Servicio **serverless** de AWS — tú solo pones el código. AWS se encarga de todo lo demás: dar los recursos de cómputo, ejecutar el código, escalarlo si hay mucho tráfico y garantizar que siempre esté disponible. No administras servidores como en [[EC2]].

## Flujo de ejecución

1. **Subir el código** — se escribe en el editor de consola o se sube como archivo ZIP.
2. **Configurar un trigger** — el evento que va a disparar la función.
3. **Espera inactiva** — la función está guardada y apagada, no consume recursos ni genera costo.
4. **Ejecución** — cuando el trigger se activa, Lambda ejecuta el código. Solo pagas por el tiempo de cómputo usado.

## Triggers más comunes

- **Amazon S3:** alguien sube una foto de perfil → Lambda la recorta automáticamente a un tamaño menor y la guarda.
- **API Gateway:** un usuario en el frontend (como una app en [[Vercel]]) hace clic en "Ver mi perfil" → la petición HTTP dispara a Lambda para que consulte la base de datos.
- **DynamoDB:** se registra un usuario nuevo → Lambda le envía un correo de bienvenida automático.
- **Amazon EventBridge:** funciona como un reloj despertador. Ej: *"Ejecuta este código todos los días a las 3:00 AM para generar el reporte de ventas"*.

## Configuración

### Handler
La configuración más importante. AWS Lambda necesita saber por dónde empezar a leer cuando se activa el trigger. Tiene dos partes:
- **Nombre del archivo:** ej. `CreateThumbnail` → el archivo es `CreateThumbnail.py`.
- **Nombre de la función:** ej. `handler` → dentro del archivo existe `def handler(event, context):`.

### Memory y Timeout
- **Memoria (RAM):** no eliges el procesador directamente — solo eliges la RAM. A más memoria, AWS asigna automáticamente más CPU. Con 128 MB será más lenta; con 1024 MB terminará en milisegundos.
- **Timeout:** botón de emergencia. Por defecto son 3 segundos. Si el código entra en un ciclo infinito o se traba, el timeout lo apaga inmediatamente, evitando una factura gigante por accidente.

## Lambda dentro de un [[Amazon VPC]]

Por defecto Lambda corre fuera del VPC — tiene acceso a internet pero no puede llegar a recursos privados como tu base de datos. Para conectarla a una [[Amazon VPC|subnet privada]]:

1. Configurar el VPC al que debe pertenecer.
2. Asignarle una subnet (normalmente privada, para que hable directo con la BD).
3. Asignarle un [[Security Groups|Security Group]] para que los [[EC2|servidores EC2]] del VPC la reconozcan y le permitan el acceso.

## Monitoreo con CloudWatch

### Invocations y Duration — tu factura
- **Invocaciones:** cuántas veces se ejecutó el código. Un pico de 500 invocaciones = 500 personas subieron una foto al mismo tiempo.
- **Duración:** cuánto tardó el código. Si el tiempo máximo salta de 200ms a 2.5s, algo está mal en el código o la base de datos está lenta.

### Error Count — la alarma de incendios
Registra cuando el código falla. Los arquitectos configuran alarmas automáticas: *"Si la tasa de éxito baja del 99%, mándame un SMS urgente"*.

### Throttles y Ejecuciones Concurrentes — el límite de velocidad
- **Ejecuciones concurrentes:** cuántos clones de la función estaban corriendo al mismo segundo.
- **Throttles:** AWS pone un límite de **1,000 ejecuciones simultáneas** por defecto para proteger tu tarjeta. Si entran 1,500 personas al mismo milisegundo, las primeras 1,000 se atienden y las otras 500 reciben un error de throttle. Si ves picos frecuentes, necesitas pedir a AWS que suban tu límite.
