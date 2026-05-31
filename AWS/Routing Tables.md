Son como un GPS o letrero de direcciones que le dice al tráfico de red hacia dónde dirigirse dependiendo de su destino.

Cada [[Amazon VPC|subnet]] tiene su propia tabla de rutas con reglas:

## Subnet pública
- **Regla local:** si el destino está dentro del [[Amazon VPC]], quédate dentro.
- **Regla de internet:** para ir a cualquier lugar fuera del VPC, usa el [[Amazon VPC|Internet Gateway]] (igw).

## Subnet privada
- **Regla local:** igual que la pública, tráfico interno se resuelve dentro del VPC.
- **Regla NAT:** no hay ruta directa hacia el Internet Gateway. Si necesita salir a internet, tiene que pasar por el [[Amazon VPC|NAT Gateway]].
