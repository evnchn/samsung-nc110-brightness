# Samsung NC110 Brightness Fix (Alpine Linux)

The Samsung NC110 netbook's Fn+Up/Down brightness keys don't work in Linux. The embedded controller handles these keys entirely in firmware and sends no ACPI events or scancodes to the OS.

## Fix

Add `acpi_backlight=native` to your kernel parameters. On Alpine Linux:

1. Edit `/etc/update-extlinux.conf` and append `acpi_backlight=native` to `default_kernel_opts`
2. Regenerate the bootloader config:
   ```
   update-extlinux
   ```
3. Reboot

This makes the i915 driver register `/sys/class/backlight/intel_backlight` (max brightness: 12421), enabling software brightness control.

### GUI / CLI control

- **LXQt**: Add the `backlight` plugin to your panel for a system tray brightness slider.
- **CLI**: `lxqt-config-brightness -i` (increase) / `-d` (decrease)
- **Keybindings**: `Shift+Ctrl+F6` (down) / `Shift+Ctrl+F7` (up)

## Proper upstream fix

The real solution is the `samsung-laptop` kernel module, which provides Samsung-specific backlight and hotkey support. It is **not included** in Alpine's `linux-lts` package.

See [Issue #1](../../issues/1) for tracked next steps.

## `acpi_backlight=` options tested

| Value | Result |
|---|---|
| *(none)* | No backlight device registered, Fn keys do nothing |
| `none` | i915 skips backlight registration entirely |
| `native` | **Working** — `intel_backlight` registered, software control works |
| `video` | Not yet tried |

## Files changed on the NC110

- `/etc/update-extlinux.conf` — added `acpi_backlight=native` to `default_kernel_opts`
- `/boot/extlinux.conf` — regenerated via `update-extlinux`
- `~/.config/lxqt/panel.conf` — added `backlight` plugin to panel
