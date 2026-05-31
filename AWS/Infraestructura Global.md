## Región

Una región es una ubicación física en el mundo donde se agrupan los centros de datos de AWS. Un grupo de centros de datos lógicos dentro de una región se denomina **zona de disponibilidad**.

## Zona de disponibilidad

Una zona de disponibilidad (AZ) es un área zonificada dentro de una región que puede albergar uno o más centros de datos, normalmente tres. Albergan todos los dispositivos de hardware que ofrece AWS.

Están separadas normalmente por una distancia de unos 100 km entre sí para garantizar aislamiento ante fallas físicas.

## Ubicación de borde

Las ubicaciones de borde están conectadas a las regiones de AWS a través de la red global de AWS. Se enlazan con decenas de miles de redes para mejorar la recuperación de origen y acelerar la entrega de contenido de forma dinámica.

Almacenan en caché copias de tu contenido para una entrega más rápida a los usuarios en cualquier ubicación del mundo.

## Cómo minimizan y mitigan errores

- Cuando se almacena un archivo en S3, se copia de forma redundante en todas las zonas de disponibilidad de esa región. Si una deja de funcionar, siguen disponibles las demás copias.
- Se recomienda distribuir los recursos informáticos en varias zonas de disponibilidad para garantizar alta disponibilidad. Si una zona falla, la arquitectura sigue funcionando. En vez de tener un super servidor, se usan varios menos potentes que distribuyen el tráfico — si uno falla, los demás absorben la carga.
- De igual manera con los datos: se pueden tener bases de datos de respaldo en diferentes zonas de disponibilidad.

## Ver también

- [[Modelos de Servicio]]
- [[Responsabilidad Compartida]]
- [[Well-Architected Framework]]
