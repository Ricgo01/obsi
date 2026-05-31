## La escala

| Unidad | Equivale a | Ejemplo de qué cabe |
| --- | --- | --- |
| **Bit** | 0 o 1 | Un interruptor: apagado o encendido |
| **Nibble** | 4 bits | Un dígito hexadecimal (`F` = `1111`) |
| **Byte** | 8 bits | Un carácter de texto (`A`, `3`, `ñ`) |
| **Kilobyte (KB)** | 1,024 bytes | Un mensaje de texto largo |
| **Megabyte (MB)** | 1,024 KB | Una foto de baja calidad |
| **Gigabyte (GB)** | 1,024 MB | Una película en HD |
| **Terabyte (TB)** | 1,024 GB | El disco duro de una laptop |
| **Petabyte (PB)** | 1,024 TB | Los datos de Facebook en un día |
| **Exabyte (EB)** | 1,024 PB | Todo el internet archivado |

## ¿Por qué 1,024 y no 1,000?

Porque las computadoras trabajan en **base 2**. El salto más cercano a 1,000 en potencias de 2 es `2^10 = 1,024`.

## Ejemplos concretos

```
1 bit     → true / false  (¿está el usuario activo?)
1 byte    → 'A'           (un carácter)
4 bytes   → 2,147,483,647 (el int más grande en 32 bits)
36 bytes  → "550e8400-e29b-41d4-a716-446655440000"  (un UUID)
~100 KB   → una página web simple
~3 MB     → una canción en MP3
~8 GB     → un videojuego indie
~100 GB   → un videojuego AAA moderno
~1 TB     → disco duro de laptop promedio
```

## Ver también

- [[UUID]]
