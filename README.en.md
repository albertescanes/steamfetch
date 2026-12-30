[Español](README.md) | English

# steamfetch

`steamfetch` is a minimal system information fetcher inspired by
[neofetch](https://github.com/dylanaraps/neofetch) and [fastfetch](https://github.com/fastfetch-cli/fastfetch).
It shows the SteamOS ASCII logo next to a small set of system data.

It is written in **POSIX sh** and has **no external dependencies**: it only uses
shell builtins and reads directly from `/proc`, `/sys`, `/etc` and environment
variables.

## Preview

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

> Example with colors disabled. In a terminal it is shown in blue and white,
> using the same scheme as fastfetch.

## Features

- POSIX `sh`, zero external commands (builtins only).
- Read-only: does not create or modify files, and uses no temporary files or cache.
- SteamOS ASCII logo and colors faithful to fastfetch.
- `user@host` header with a dashed underline exactly as long as the title.
- Fields: `OS`, `Host`, `Kernel`, `Uptime`, `CPU`, `GPU`, `Memory`, `Battery` and `Shell`.
- `GPU` and `Battery` are optional: they are omitted when there is no data.
- Colors are automatically disabled when stdout is not a TTY or when `NO_COLOR`
  is set.

## Requirements

- A POSIX shell (`/bin/sh`).
- Linux with `/proc`, `/sys` and `/etc` (SteamOS). On other Linux systems it works
  with graceful degradation: fields without a data source are omitted or show
  `unknown`/`0`.

## Installation

```sh
chmod +x steamfetch
# Optional: install it in your PATH
cp steamfetch ~/.local/bin/steamfetch
```

## Usage

```sh
./steamfetch
```

- To disable colors: `NO_COLOR=1 ./steamfetch`.
- Colors are also disabled automatically when stdout is redirected or piped
  (for example, `./steamfetch | cat`).
- It currently accepts no arguments or options.

## Fields and sources

| Field | Source (read-only) |
|---|---|
| Title `user@host` | `$USER`/`$LOGNAME` and `/etc/hostname` (fallback `/proc/sys/kernel/hostname`) |
| Underline | Dashes as long as the title (like fastfetch's separator) |
| `OS` | `/etc/os-release` (`NAME` + `VERSION_ID`/`VERSION`); fallback `/proc/sys/kernel/ostype` |
| `Host` | DMI: `/sys/class/dmi/id/sys_vendor`, `product_name` (fallback `product_family`) and `product_version` |
| `Kernel` | `/proc/sys/kernel/ostype` + `/proc/sys/kernel/osrelease` |
| `Uptime` | `/proc/uptime` |
| `CPU` | `/proc/cpuinfo` (`model name`, `Model` or `Hardware`) |
| `GPU` | `/sys/class/drm/card0/device/uevent` (driver name) |
| `Memory` | `/proc/meminfo` (`MemTotal`, `MemAvailable`) |
| `Battery` | `/sys/class/power_supply/BAT*/capacity` and `status` |
| `Shell` | `$SHELL`; fallback `/etc/passwd` |

`GPU` and `Battery` are omitted when their sources are not found.

## Dependencies and side effects

The script invokes no external commands: it only uses POSIX builtins (`printf`,
`read`, `[`, `set`, `shift` and arithmetic) and input redirections. You can verify
this by running it with an empty `PATH`:

```sh
PATH=/nonexistent /bin/sh ./steamfetch
```

- **Writes nothing**: creates no files or temporary files, uses no cache, and
  modifies no configuration or history.
- **Does not change the terminal**: it only emits ANSI sequences on stdout.
- **Uses no network**.

## Layout: logo, colors and padding

- The logo uses the same markers as fastfetch (`$1` = blue, `$2` = white) and the
  same semantics: bold at the start of each line, blue initial color, and color
  persisting across lines.
- The info column starts at `max_logo_width + 4`. `LOGO_W` is the logo's maximum
  width (35), and `PAD_RIGHT` replicates fastfetch's default `logo.padding.right`
  (4).
- Fields are rendered as `Key: value`, without aligning the values, matching
  fastfetch's default configuration (`keyWidth = 0`, `keyValueSeparator = ": "`).
  The key is bold blue; the colon and value use the default color.

## Customization

- **Add, remove or reorder fields**: edit the "Build info rows" section and the
  `set -- "$@" "$(info_line ...)"` lines. Optional fields are skipped with
  `[ -n "$variable" ] &&`.
- **Colors**: `BOLD`, `B`, `W`, `K` and `R` variables.
- **Padding**: `PAD_RIGHT` variable.
- **Logo**: replace the `LOGO` variable with other ASCII art using the `$1`/`$2`
  markers, and set `LOGO_W` to its maximum visible width.

## Compatibility and limitations

- Intended for SteamOS/Linux; relies on `procfs`, `sysfs` and DMI.
- DMI may be unavailable in containers or virtual machines; in that case `Host`
  falls back to `unknown`.
- The `GPU` name is driver-level, not the exact retail model.
- `Memory` is calculated as `MemTotal - MemAvailable`.
- `Uptime` is shown with day/hour/minute precision.
- It does not show disk usage, date/time, packages or network because doing so
  would need a system call or an external command.

## License

MIT. See [LICENSE](LICENSE).

Copyright (c) 2026 albertescanes

The SteamOS ASCII logo comes from fastfetch (MIT); its full notice is in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Legal notice

This project is not affiliated with Valve Corporation. Steam, SteamOS and the
SteamOS logo are trademarks of Valve Corporation.

## Attribution

- The SteamOS ASCII logo and color scheme come from
  [fastfetch](https://github.com/fastfetch-cli/fastfetch)
  (`src/logo/ascii/s/steamos.txt`), under the MIT license.
  - Copyright (c) 2021-2023 Linus Dierheimer
  - Copyright (c) 2022-2026 Carter Li
- Inspired by [neofetch](https://github.com/dylanaraps/neofetch) and fastfetch.
  No neofetch code is copied; it is only an inspiration.
