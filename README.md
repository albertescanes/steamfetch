Español | [English](README.en.md)

# steamfetch

`steamfetch` es un fetcher minimalista de información del sistema, inspirado en
[neofetch](https://github.com/dylanaraps/neofetch) y [fastfetch](https://github.com/fastfetch-cli/fastfetch).
Muestra el logo ASCII de SteamOS junto a un conjunto reducido de datos del sistema.

Está escrito en **sh POSIX** y **no tiene dependencias externas**: solo usa
builtins del shell y lecturas directas de `/proc`, `/sys`, `/etc` y variables de
entorno.

## Vista previa

```text
              .,,,,.                   deck@steamdeck
        .,'onNMMMMMNNnn',.             --------------
     .'oNMANKMMMMMMMMMMMNNn'.          OS: SteamOS 3.9.10
   .'ANMMMMMMMXKNNWWWPFFWNNMNn.        Host: LENOVO 83L3 (Legion Go S 8ARP1)
  ;NNMMMMMMMMMMNWW'' ,.., 'WMMM,       Kernel: Linux 7.2.15-valve-stable3.9-3-1-neptune-72-g113d0e79f3b2
 ;NMMMMV+##+VNWWW' .+;'':+, 'WMW,      Uptime: 14h 5m
,VNNWP+######+WW,  +:    :+, +MMM,     CPU: AMD Ryzen Z2 Go
'+#############,   +.    ,+' +NMMM     GPU: AMD Radeon Graphics
  '*#########*'     '*,,*' .+NMMMM.    Memory: 8.5 GiB / 14.9 GiB
     `'*###*'          ,.,;###+WNM,    Battery: 79% (Discharging)
         .,;;,      .;##########+W     Shell: bash
,',.         ';  ,+##############'
 '###+. :,. .,; ,###############'
  '####.. `'' .,###############'
    '#####+++################'
      '*##################*'
         ''*##########*''
              ''''''
```

> Ejemplo con colores desactivados. En una terminal se muestra en azul y
> blanco, con el mismo esquema que fastfetch.

## Características

- POSIX `sh`, cero comandos externos (solo builtins).
- Solo lectura: no crea ni modifica ficheros, no usa temporales ni caché.
- Logo ASCII de SteamOS y colores fieles a fastfetch.
- Cabecera `usuario@host` con subrayado de guiones de la longitud exacta del título.
- Campos: `OS`, `Host`, `Kernel`, `Uptime`, `CPU`, `GPU`, `Memory`, `Battery` y `Shell`.
- `GPU` y `Battery` son opcionales: se omiten si no hay datos.
- Los colores se desactivan automáticamente si la salida no es una TTY o si
  `NO_COLOR` está definido.

## Requisitos

- Un shell POSIX (`/bin/sh`).
- Linux con `/proc`, `/sys` y `/etc` (SteamOS). En otros sistemas Linux funciona
  con degradación: los campos sin fuente se omiten o muestran `unknown`/`0`.

## Instalación

```sh
chmod +x steamfetch
# Opcional: instalarlo en el PATH
cp steamfetch ~/.local/bin/steamfetch
```

## Uso

```sh
./steamfetch
```

- Para desactivar los colores: `NO_COLOR=1 ./steamfetch`.
- Los colores también se desactivan solos si la salida se redirige o se canaliza
  (por ejemplo, `./steamfetch | cat`).
- No acepta argumentos ni opciones actualmente.

## Campos y fuentes

| Campo | Origen (solo lectura) |
|---|---|
| Título `usuario@host` | `$USER`/`$LOGNAME` y `/etc/hostname` (fallback `/proc/sys/kernel/hostname`) |
| Subrayado | Guiones de la longitud del título (como el separador de fastfetch) |
| `OS` | `/etc/os-release` (`NAME` + `VERSION_ID`/`VERSION`); si falta, `/proc/sys/kernel/ostype` |
| `Host` | DMI: `/sys/class/dmi/id/sys_vendor`, `product_name` (fallback `product_family`) y `product_version` |
| `Kernel` | `/proc/sys/kernel/ostype` + `/proc/sys/kernel/osrelease` |
| `Uptime` | `/proc/uptime` |
| `CPU` | `/proc/cpuinfo` (`model name`, `Model` o `Hardware`) |
| `GPU` | `/sys/class/drm/card0/device/uevent` (nombre del driver) |
| `Memory` | `/proc/meminfo` (`MemTotal`, `MemAvailable`) |
| `Battery` | `/sys/class/power_supply/BAT*/capacity` y `status` |
| `Shell` | `$SHELL`; si falta, `/etc/passwd` |

`GPU` y `Battery` se omiten si no se encuentran sus fuentes.

## Dependencias y efectos secundarios

El script no invoca comandos externos: usa únicamente builtins POSIX (`printf`,
`read`, `[`, `set`, `shift` y aritmética) y redirecciones de lectura. Puedes
verificarlo ejecutándolo con un `PATH` vacío:

```sh
PATH=/nonexistent /bin/sh ./steamfetch
```

- **No escribe nada**: no crea ficheros ni temporales, no usa caché y no modifica
  configuración ni historial.
- **No modifica el terminal**: solo emite secuencias ANSI por stdout.
- **No usa red**.

## Diseño: logo, colores y sangría

- El logo usa los mismos marcadores que fastfetch (`$1` = azul, `$2` = blanco) y
  su misma semántica: negrita al inicio de cada línea, color inicial azul y color
  persistente entre líneas.
- La columna de información empieza en `ancho_máximo_del_logo + 4`. `LOGO_W` es
  el ancho máximo del logo (35) y `PAD_RIGHT` replica el `logo.padding.right` por
  defecto de fastfetch (4).
- Los campos se muestran como `Clave: valor`, sin alinear los valores, igual que
  la configuración por defecto de fastfetch (`keyWidth = 0`,
  `keyValueSeparator = ": "`). La clave va en azul negrita; los dos puntos y el
  valor, en el color por defecto.

## Personalización

- **Añadir, quitar o reordenar campos**: edita la sección «Build info rows» y las
  líneas `set -- "$@" "$(info_line ...)"`. Los campos opcionales se omiten con
  `[ -n "$variable" ] &&`.
- **Colores**: variables `BOLD`, `B`, `W`, `K` y `R`.
- **Sangría**: variable `PAD_RIGHT`.
- **Logo**: sustituye la variable `LOGO` por otro arte ASCII que use los
  marcadores `$1`/`$2` y ajusta `LOGO_W` a su ancho máximo visible.

## Compatibilidad y limitaciones

- Pensado para SteamOS/Linux; depende de `procfs`, `sysfs` y DMI.
- En contenedores o máquinas virtuales puede faltar DMI; en ese caso `Host` cae a
  `unknown`.
- El nombre de `GPU` es a nivel de driver, no el modelo comercial exacto.
- `Memory` se calcula como `MemTotal - MemAvailable`.
- `Uptime` se muestra con precisión de días/horas/minutos.
- No muestra uso de disco, fecha/hora, paquetes ni red porque haría falta una
  llamada al sistema o un comando externo.

## Licencia

MIT. Consulta [LICENSE](LICENSE).

Copyright (c) 2026 albertescanes

El logo ASCII de SteamOS proviene de fastfetch (MIT); su aviso completo está en
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Aviso legal

Este proyecto no está afiliado a Valve Corporation. Steam, SteamOS y el logo de
SteamOS son marcas registradas de Valve Corporation.

## Atribución

- El logo ASCII de SteamOS y su esquema de colores proceden de
  [fastfetch](https://github.com/fastfetch-cli/fastfetch)
  (`src/logo/ascii/s/steamos.txt`), bajo licencia MIT.
  - Copyright (c) 2021-2023 Linus Dierheimer
  - Copyright (c) 2022-2026 Carter Li
- Inspirado en [neofetch](https://github.com/dylanaraps/neofetch) y fastfetch.
  No se copia código de neofetch; es solo una inspiración.
