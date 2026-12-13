# Linux Kernel personalizado para MacBook Pro 13" Mid-2012 (A1278)

Compilación automatizada mediante **GitHub Actions** para generar paquetes `.deb` (`linux-image` y `linux-headers`) a partir de la configuración base de **Linux Mint 27** optimizada para hardware **Apple MacBook Pro A1278 (Ivy Bridge)**.

## Estructura del repositorio

```text
a1278-2012-linux-kernel/
├── .github/workflows/build-kernel.yml  # Pipeline de compilación en GitHub Actions
├── config/config-base                  # Configuración base limpia extraída de Linux Mint 27
├── patches/                            # Parches .patch opcionales aplicados antes de compilar
└── README.md                           # Documentación y notas de hardware
```

## Notas de hardware (MacBook Pro A1278 / Ivy Bridge)

* **Wi-Fi Broadcom BCM4331 (`bcmwl-kernel-source`):** Mantener activo `/etc/NetworkManager/conf.d/wifi-rand-mac.conf` con `wifi.scan-rand-mac-address=no` para evitar bloqueos de escaneo en NetworkManager.
* **Arranque con OpenCore Legacy Patcher (OCLP):** El gestor apunta a `\EFI\ubuntu\grubx64.efi`. Reemplazar `BOOTX64.EFI` por `grubx64.efi` evita fallos de validación de *shim* bajo OCLP.
* **Punto de restauración:** Crear siempre un *snapshot* manual en **Timeshift** antes de instalar un kernel nuevo y mantener visible el menú de **GRUB**.

## Instalación y reversión

### Instalar paquetes compilados
Descarga `linux-image-*.deb` y `linux-headers-*.deb` desde **Releases** o **Artifacts** y ejecuta:

```bash
sudo apt install ./linux-image-7.3.8*.deb ./linux-headers-7.3.8*.deb
```

### Desinstalación limpia (si deseas volver al kernel anterior)
Arranca desde el kernel anterior en GRUB y ejecuta:

```bash
sudo apt purge linux-image-7.3.8* linux-headers-7.3.8*
```
