# limpiar-kernels

Cuenta los kernels instalados en Debian y quita los viejos con sus headers y
dependencias. Nunca toca el kernel que está corriendo y deja uno de respaldo.
Probado en Debian 13 (trixie).

## Cómo usar estos comandos

- Cada bloque es un comando completo: se copia y se pega tal cual.
- `--probar` simula y no cambia nada. Córrelo primero.
- `--si` aplica sin preguntar; es necesario cuando el script va por `curl`, porque
  ahí no hay terminal para confirmar.
- Si no hay `curl`, cambia `curl -fsSL` por `wget -qO-` en el mismo comando.
- Por SSH, si `sudo` te pide contraseña, entra con `ssh -t usuario@equipo`.

## Ver cuántos kernels hay

Lista las versiones instaladas, su tamaño en `/boot` y cuál está en uso.
No borra nada.

```bash
curl -fsSL https://raw.githubusercontent.com/Richiestone18/limpiar-kernels/main/limpiar-kernels.sh | sudo bash -s -- --lista
```

## Simular la limpieza

Muestra qué kernels se quedarían, qué paquetes se purgarían y cuánto espacio se
liberaría. No borra nada.

```bash
curl -fsSL https://raw.githubusercontent.com/Richiestone18/limpiar-kernels/main/limpiar-kernels.sh | sudo bash -s -- --probar
```

## Aplicar sin preguntar

Quita los kernels viejos conservando 2: el que está en uso y uno anterior.
Es el modo para usar por `curl`.

```bash
curl -fsSL https://raw.githubusercontent.com/Richiestone18/limpiar-kernels/main/limpiar-kernels.sh | sudo bash -s -- --si
```

## Aplicar preguntando antes

Solo funciona con el script en disco (no por `curl`). Pide escribir `SI`.

```bash
sudo bash limpiar-kernels.sh
```

## Conservar más kernels

Primero simula con el número que quieras:

```bash
curl -fsSL https://raw.githubusercontent.com/Richiestone18/limpiar-kernels/main/limpiar-kernels.sh | sudo bash -s -- --conservar 3 --probar
```

Si te parece bien, aplica con el mismo número:

```bash
curl -fsSL https://raw.githubusercontent.com/Richiestone18/limpiar-kernels/main/limpiar-kernels.sh | sudo bash -s -- --conservar 3 --si
```

## Instalar como comando

Deja el script en `/usr/local/sbin/limpiar-kernels`.

```bash
curl -fsSL https://raw.githubusercontent.com/Richiestone18/limpiar-kernels/main/install-limpiar-kernels.sh | sudo bash
```

Ya instalado, estos son los comandos:

```bash
sudo limpiar-kernels --lista
```

```bash
sudo limpiar-kernels --probar
```

```bash
sudo limpiar-kernels --si
```

```bash
sudo limpiar-kernels --conservar 3 --probar
```

## Qué conserva y qué borra

Conserva siempre el kernel en uso y los más nuevos hasta llegar a N (`--conservar`,
por defecto 2). De cada versión que sale purga:

- `linux-image-<versión>-<arch>`
- `linux-headers-<versión>-<arch>`
- `linux-headers-<base>-common`

Al final corre `apt-get autoremove --purge` para llevarse `linux-kbuild` y los
compiladores que ya no se necesitan. También marca manual el meta
`linux-image-<arch>` para que sigan llegando kernels nuevos.

## Notas

- Antes de borrar muestra la simulación de apt con los MB que se liberan.
- Después corre `update-grub` y te enseña el espacio libre en `/boot` y en `/`.
- En equipos con kernel propio de la imagen (ARM, kernel compilado a mano) avisa que
  no hay kernels versionados y no toca nada.
- Si tienes módulos de terceros (DKMS), conservar un kernel anterior te salva si el
  nuevo falla.

## Problemas comunes

### `sin terminal para confirmar; vuelve a correrlo con --si`

Es el aviso cuando el script va por `curl`. Agrega `--si` al final.

### `curl: command not found`

Usa `wget`:

```bash
wget -qO- https://raw.githubusercontent.com/Richiestone18/limpiar-kernels/main/limpiar-kernels.sh | sudo bash -s -- --probar
```

### Quiero revisar el script antes de ejecutarlo

```bash
curl -fsSLO https://raw.githubusercontent.com/Richiestone18/limpiar-kernels/main/limpiar-kernels.sh
```
