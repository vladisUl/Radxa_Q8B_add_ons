[RU](README.ru.md) | **EN**

# Radxa Dragon Q8B — BIOS Manager

Command-line utility for managing the boot device priority of the Radxa Dragon Q8B directly from Linux, without entering UEFI Setup.

Written in C. No additional libraries or services are required.

## Implementation

The utility accesses the platform-specific UEFI variable `BootDevOrder` via `efivarfs`.

Vendor GUID: `882f8c2b-9646-435f-8de5-f208ff80c1bd`

Variable layout — 52 bytes as exposed by efivarfs:

- 4 bytes — UEFI attributes (`0x00000007`);
- 12 little-endian 32-bit entries;
- 6 active boot positions.

Device identifiers:

| ID | Device |
|---:|---|
| 2 | eMMC (not supported by the current validator) |
| 6 | NVMe |
| 7 | Unknown |
| 8 | Unknown |
| 9 | SD |
| 11 | UFS |
| 12 | USB |

## Integrity checks

- Exact vendor GUID, variable size, attributes and layout validation.
- Validation of both original and modified boot orders.
- Full binary backup before writing.
- Verification that the variable has not changed since it was read, immediately before writing.
- Temporary removal and attempted restoration of the immutable flag, if set.
- Byte-for-byte readback verification after writing.
- Automatic rollback attempt if readback differs from the intended value.
- Dry-run support.

Backups are stored in `/var/lib/bios-manager/backups/`.

## Build & install

```bash
git clone https://github.com/vladisUl/Radxa_Q8B_add_ons.git
cd Radxa_Q8B_add_ons/bios_manager

gcc -O2 -Wall -Wextra -Werror bios-manager-q8b-v2.c -o bios-manager

sudo install -m 755 bios-manager /usr/local/sbin/bios-manager
```

## CLI

| Option | Description |
|---|---|
| `-l` | Display the current boot order |
| `-s N DEVICE` | Move the first matching device to position N (1–6) |
| `-n`, `--dry-run` | Preview the result without writing |
| `-y` | Write without interactive confirmation |
| `-h`, `--help` | Show help |

Examples:

```bash
bios-manager -l
bios-manager -s 1 NVMe -n
sudo bios-manager -s 1 NVMe
sudo bios-manager -s 1 SD -y
```

Boot priority is changed by rearranging entries while preserving the relative order of the remaining entries.

Writing the UEFI variable requires root privileges. The new boot order takes effect on the next reboot.

## Platform-specific notes

Two experimentally observed `BootDevOrder` profiles are supported:

- `6, 7, 8, 9, 11, 11` — duplicate UFS entries;
- `6, 7, 8, 9, 11, 12` — UFS and USB.

The order of identifiers within each profile may vary.

If USB is absent, its entry can be restored by replacing the first of the two UFS entries. Identifiers 7 and 8 are preserved; their purpose is unknown.

Although eMMC (ID 2) is present in the device map and CLI, the current validator does not support profiles containing this device.

All other layouts and identifier combinations are rejected.

## Compatibility

Developed for the Radxa Dragon Q8B (Qualcomm SC8280XP).

The utility uses a platform-specific UEFI variable format and is not a general-purpose replacement for `efibootmgr`.

Compatibility with other platforms and other `BootDevOrder` formats has not been verified.
