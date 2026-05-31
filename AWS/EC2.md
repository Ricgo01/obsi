Amazon Elastic Compute Cloud — el servidor virtual de AWS. Es [[Modelos de Servicio|IaaS]]: tú administras el sistema operativo y lo que corre encima.

## Componentes al crear una instancia

### AMI — Amazon Machine Image
La plantilla que define cómo vendrá configurado el EC2. Contiene el sistema operativo y los programas preinstalados.

- **AMI de catálogo:** AWS proporciona el molde listo. Puedes elegir Ubuntu, Debian, Amazon Linux, etc.
- **AMI personalizada:** cuando ya tienes tu instancia configurada a tu gusto y quieres replicarla, le tomas un *snapshot* para guardar ese estado como nueva AMI.

### Tipo de instancia
Define el hardware en el que corre tu instancia: cuánta CPU y cuánta RAM. Hay tipos optimizados para cómputo, memoria, almacenamiento o uso general.

### Key Pairs
Las llaves para acceder a la instancia por SSH.
- **Clave pública:** se queda en AWS y se instala automáticamente en la instancia.
- **Clave privada:** es un archivo `.pem` que se descarga una sola vez al crearla. Si la pierdes, no hay recuperación.

## Protección contra terminación
Impide que la instancia se detenga o elimine por accidente. Se activa como una bandera en la configuración de la instancia.

## Seguridad en EC2
Las instancias EC2 viven dentro de un [[Amazon VPC]] y están protegidas en dos capas: el [[ACL]] a nivel de subnet y el [[Security Groups|Security Group]] a nivel de instancia.

Una alternativa serverless a EC2 es [[Lambda]], donde no administras el servidor en absoluto.
