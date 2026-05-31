La pregunta central es: **¿de qué se encarga el proveedor y de qué te encargas tú?**

## IaaS, PaaS y SaaS

Imagina que vas a poner un negocio de comida. Tienes 4 opciones:

| Modelo | Analogía | En la nube |
| --- | --- | --- |
| **On-Premise** | Construyes tu propio restaurante desde cero — terreno, ladrillos, cocina, todo | Tú manejas TODO: servidores físicos, red, OS, app |
| **IaaS** | Rentas el local ya construido, pero tú pones la cocina y cocineros | AWS te da VMs/red/storage; tú instalas el OS y la app |
| **PaaS** | Rentas el local con cocina equipada, solo llevas los ingredientes | AWS maneja OS, runtime, middleware; tú solo subes tu código |
| **SaaS** | Vas a un restaurante y solo pides del menú | Usas la app tal cual. Gmail, Notion, etc. |

**¿Por qué importa esto?** Porque define cuánto control tienes vs. cuánto trabajo haces tú.

- **EC2** es IaaS — tú administras el sistema operativo
- **Lambda** es PaaS/Serverless — solo subes código
- **Gmail** es SaaS — ni sabes dónde corre
- En IaaS, el proveedor maneja hasta la Virtualización. En PaaS, hasta el Runtime. En SaaS, todo.

## Modelos de Despliegue

Ahora la pregunta cambia: ya no es _qué_ te da el proveedor, sino **dónde y cómo vive tu infraestructura**.

### 🔒 Nube Privada

Es tuya y solo tuya. Nadie más comparte tus recursos.

Puede vivir **en tus propias instalaciones** (un cuarto de servidores en tu empresa) o **con un proveedor** que te dedica hardware exclusivo.

**Ejemplo real:** Un banco que por regulación no puede tener datos de clientes en servidores compartidos. Monta su propia nube privada.

**Ventajas:** Control total, máxima seguridad, personalizable. **Desventaja:** Carísimo de mantener, pagas aunque no uses nada.

### 🌐 Nube Pública

Es lo que conoces como AWS, Azure, GCP. Los recursos son del proveedor y los **comparte entre miles de clientes** usando virtualización — cada quien ve solo lo suyo, pero el hardware físico lo comparten.

**Ejemplo real:** Tu startup sube su app a EC2. El servidor físico donde corre también está ejecutando la app de otra empresa, pero cada uno está aislado.

**Ventajas:** Pay-as-you-go, escalable al instante, sin mantenimiento. **Desventaja:** Menos control, posibles preocupaciones de compliance.

### 🔀 Nube Híbrida

Combinación de ambas. Lo crítico va en privada, lo variable va en pública.

**Ejemplo real:** Un hospital guarda expedientes médicos en su nube privada por ley, pero su app web de citas corre en AWS porque el tráfico varía mucho.

## Ver también

- [[Modelo Cliente-Servidor]]
- [[Infraestructura Global]]
- [[Responsabilidad Compartida]]
- [[Costos AWS]]
