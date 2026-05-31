Es el guardia que está en la puerta de un servidor específico (por ejemplo, una instancia de [[EC2]]). Mientras el [[ACL]] protege toda la subnet, el Security Group protege a nivel de instancia individual.

Se puede configurar para que solo acepte conexiones que vengan de un puerto específico (ej. `3306` para MySQL) y únicamente desde el Security Group del servidor web. Si alguien logra saltar el [[ACL]], cuando llegue a tocar la puerta del servidor, el Security Group lo rechaza.

En el contexto de [[Lambda]], se le asigna un Security Group a la función para que los [[EC2|servidores EC2]] dentro del [[Amazon VPC]] la reconozcan y le permitan el acceso.
