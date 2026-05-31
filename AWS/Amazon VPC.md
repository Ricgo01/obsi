**Virtual Private Cloud** — es como un muro privado que se construye alrededor de tus instancias en AWS. Por defecto es una caja cerrada sin conexión a internet.

## Componentes clave

### Internet Gateway
La "puerta" hacia el exterior. Si quieres que los clientes accedan a tu instancia desde internet, tienes que instalarle un Internet Gateway al VPC.

### Subnet pública
Zona dentro del VPC que sí tiene conexión con el Internet Gateway. Aquí se ponen los recursos que necesitan dar la cara al público: el servidor web, el frontend o una instancia EC2.

### Subnet privada
Zona separada dentro del mismo muro, pero **sin ruta hacia internet**. Aquí se guarda lo más valioso — por ejemplo, la base de datos con contraseñas e información sensible.

### Gateway
Punto de salida de la red privada hacia la pública. Conecta dos mundos diferentes.

### NAT Gateway
Resuelve el problema de que una subnet privada a veces necesita salir a internet (por ejemplo, para conectarse a una API externa).

**NAT = Network Address Translation.** Solo sirve para iniciar conexiones desde adentro hacia afuera. Permite que los recursos privados salgan a pedir algo a internet, pero **rechaza y bloquea absolutamente cualquier petición que venga de afuera hacia adentro**.

## Resumen visual

```
VPC
├── Subnet pública  (con Internet Gateway) → EC2, frontend
└── Subnet privada  (sin ruta a internet)  → Base de datos
         └── NAT Gateway → puede salir a internet, pero nadie puede entrar
```

## Ver también

- [[Infraestructura Global]]
- [[Responsabilidad Compartida]]
- [[Vercel]]
