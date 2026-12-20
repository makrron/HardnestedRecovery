# HardnestedRecovery

Herramienta en C para recuperar claves **MIFARE Classic** (Crypto-1) a partir de desafíos de autenticación (*nonces* cifrados) recolectados mediante el ataque **Hardnested** (Meijer & Verdult, 2015), basado en la implementación de Proxmark3.

Está pensada especialmente para procesar archivos `.nested.log` capturados desde **Flipper Zero** (por ejemplo, con la app NFC y soporte de recolección de nonces como en [flipperzero-firmware PR #3822](https://github.com/flipperdevices/flipperzero-firmware/pull/3822)) aprovechando todos los núcleos de la CPU del ordenador.

---

## Características

- **Procesamiento automático por lote:** lee un archivo `.nested.log`, agrupa los *nonces* por `UID`, `Sector` y `Tipo de clave (A/B)` y lanza el ataque sobre cada objetivo de forma secuencial.
- **Fuerza bruta *bitsliced* multihilo:** utiliza todos los núcleos disponibles del sistema (`num_CPUs()`).
- **Tablas precalculadas comprimidas con LZMA:** aplica las propiedades *Sum* (`Sum(a0)`, `Sum(a8)`) y *bitflip* para reducir el espacio de búsqueda antes de la fase de fuerza bruta.
- **Compilación autocontenida:** genera un único binario estático `hardnested_main`.

---

## Requisitos

En Debian / Ubuntu y derivados:

```bash
sudo apt update
sudo apt install -y build-essential liblzma-dev
```

---

## Compilación

Para compilar el ejecutable `hardnested_main`:

```bash
make
```

Para limpiar los artefactos de compilación (`.o`, `.d` y el binario):

```bash
make clean
```

---

## Uso

### 1. Obtener el archivo `.nested.log`

1. En tu **Flipper Zero**, lee la tarjeta MIFARE Classic con la aplicación **NFC** para recolectar los *nonces* del ataque Hardnested.
2. Descarga el archivo `/ext/nfc/.nested.log` a tu ordenador usando **qFlipper** o la **Flipper Mobile App**.

### 2. Recuperar las claves

Ejecuta `hardnested_main` pasando la ruta al archivo de *nonces*:

```bash
./hardnested_main .nested.log
```

El programa mostrará el progreso en tiempo real (benchmark de claves/s, número de *nonces* cargados, espacio de estados estimado y tiempo aproximado) e imprimirá cada clave encontrada con el formato:

```text
Key found for UID: aabbccdd, Sector: 1, Key type: A: a0a1a2a3a4a5
```

### 3. Ejemplo de salida

```text
$ ./hardnested_main .nested.log
[=] Hardnested attack starting...
[=] ---------+---------+---------------------------------------------------------+-----------------+-------
[=]          |         |                                                         | Expected to brute force
[=]  Time    | #nonces | Activity                                                | #states         | time
[=] ---------+---------+---------------------------------------------------------+-----------------+-------
[=]        0 |       0 | Start using 16 threads                                  |                 |
[=]        0 |       0 | Brute force benchmark: 304 million (2^28.2) keys/s      | 140737488355328 |    5d
[=]        0 |       0 | Using 235 precalculated bitflip state tables            | 140737488355328 |    5d
[=]       26 |     256 | Loading nonces from file                                |       641827520 |    2s
[=]       42 |     512 | Loading nonces from file                                |       216530400 |    1s
[=]       51 |     768 | Loading nonces from file                                |       216530400 |    1s
[=]       54 |    1024 | Loading nonces from file                                |       216530400 |    1s
[=]       60 |    1051 | Apply Sum property. Sum(a0) = 120                       |        32340672 |    0s
[=]       60 |    1051 | (Ignoring Sum(a8) properties)                           |        32340672 |    0s
[=]       63 |    1051 | Brute force phase completed.  Key found: A0A1A2A3A4A5   |               0 |    0s
Key found for UID: aabbccdd, Sector: 1, Key type: A: a0a1a2a3a4a5
```

### 4. Usar las claves en Flipper Zero

1. Copia cada clave recuperada (12 dígitos hexadecimales por línea) en el diccionario de usuario de tu Flipper Zero:
   `/ext/nfc/assets/mf_classic_dict_user.nfc`
2. Vuelve a leer la tarjeta desde la aplicación **NFC** para volcar todos los sectores.

---

## Estructura del proyecto

- `hardnested_main.c`: punto de entrada CLI; analiza `.nested.log`, filtra líneas `dist`, extrae los *nonces* por `(UID, Sector, Key A/B)` en un archivo temporal (`temp_nonces.txt`) y llama a `mfnestedhard()`.
- `cmdhfmfhard.c` / `cmdhfmfhard.h`: lógica principal del ataque Hardnested (carga de *nonces*, tablas *bitflip*, propiedades `Sum(a0)` y `Sum(a8)` y generación de candidatos).
- `hardnested/`: núcleo *bitsliced* de fuerza bruta (`hardnested_bf_core.c`), coordinación de hilos (`hardnested_bruteforce.c`), operaciones sobre bitarrays (`hardnested_bitarray_core.c`) y tablas comprimidas (`tables.c`).
- `crapto1.c`, `crypto1.c`, `parity.h`: implementación de Crypto-1 y cálculo de paridad.
- `pm3/`: utilidades portadas de Proxmark3 (logging, temporización y utilidades POSIX).

---

## Correcciones y mejoras recientes

- **Fix de `segmentation fault` (*stack-buffer-overflow*) en `hardnested/hardnested_bf_core.c`:** `bucket_size` tenía tamaño fijo en pila (`16384` bloques = `2^20` estados pares con `MAX_BITSLICES=64`), lo que provocaba un desbordamiento cuando un sector entraba por `(Ignoring Sum(a8) properties)` con más de `2^20` estados pares. Ahora se reserva dinámicamente según el número real de bloques y se protegen listas vacías.
- **Fix de desbordamiento en `buckets[128]` (`hardnested/hardnested_bruteforce.c`):** cuando `Sum(a0) = 128` y `Sum(a8) = 128` pueden generarse hasta `17 × 17 = 289` *buckets*; ahora `buckets` se dimensiona dinámicamente.
- **Fix de desbordamiento potencial en `add_matching_states` (`cmdhfmfhard.c`):** la reserva de memoria para la lista de estados se calcula a partir de `count_states(cands_bitarray) + 1` en lugar de un límite fijo de `1 << 20`.
- **Corrección de `part_sum_count` y paralelización de `add_bitflip_candidates` (`cmdhfmfhard.c`):** se corrige la acumulación indebida (`+=` → `=`), se cierran los descriptores de archivo al finalizar `simulate_acquire_nonces`, y se dividen los estados en múltiples *buckets* para que la rama `(Ignoring Sum(a8) properties)` aproveche todos los hilos de CPU.

---

## Créditos y licencia

- Basado en [noproto/HardnestedRecovery](https://github.com/noproto/HardnestedRecovery) y el código Hardnested de **Proxmark3** (Carlo Meijer, Roel Verdult, piwi, aczid y colaboradores).
- Distribuido bajo la licencia indicada en [LICENSE.md](LICENSE.md).
