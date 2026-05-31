**Access Control List** — es el guardia de seguridad que vigila la frontera de una [[Amazon VPC|subred]] completa. Actúa como un firewall a nivel de subnet.

Tiene una lista de reglas numeradas:
- **Regla 100:** deja pasar el tráfico normal permitido.
- **Regla \* (asterisco):** es la regla de oro de seguridad — si alguien intenta entrar o salir y no está en la lista de permitidos, lo deniega y bloquea.

La diferencia con [[Security Groups]] es el alcance: el ACL protege toda la subnet; los Security Groups protegen instancias individuales. Son dos capas de defensa distintas — un atacante que salte el ACL todavía se topa con el [[Security Groups|Security Group]] de cada servidor.
