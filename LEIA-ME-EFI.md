# EFI funcional — guia detalhado

Esta EFI é a que está **atualmente em uso**: OpenCore **1.0.8 RELEASE**, configurada para inicializar o macOS Tahoe 26.7.x e carregar o **NullMoth 3.2** na RTX 3050. O boot vem do pen drive, não da partição EFI interna.

---

## 1. Estrutura

```
EFI/
├── BOOT/BOOTX64.EFI              OpenCore (catálogo de boot)
├── BOOT/BOOTIA32.EFI             (presente, não usado)
└── OC/
    ├── OpenCore.efi              1.0.8 RELEASE
    ├── config.plist              config ativa (NullMoth + 120 Hz)
    ├── ACPI/                     tabelas e patches
    ├── Drivers/                  OpenRuntime, OpenCanopy, OpenHfsPlus, ResetNvramEntry
    ├── Kexts/                    ver item 4
    └── Resources/                icons/theme
```

---

## 2. Parâmetros críticos do `config.plist`

### NVRAM → Add (`7C436110-AB2A-4BBB-A880-FE41995C9F82`)

| Chave | Valor | Por quê |
|---|---|---|
| `boot-args` | `-v keepsyms=1 debug=0x100 alcid=11 -vi2c-force-polling wifi-tahoe nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0 nvfbhz=120` | `nvfb/nvaccel` ativam framebuffer e aceleração da NVIDIA; `nvfbhz=120` força o painel a 120 Hz (o EDID prefere 60); os argumentos AMFI são exigidos pelo NullMoth |
| `csr-active-config` | `QwoAAA==` → `43 0A 00 00` (`0x0A43`) | SIP relaxado exigido pelo NullMoth |

As mesmas chaves estão em `NVRAM → Delete`, para serem reescritas a cada boot.

### Booter / UEFI → Quirks

| Chave | Valor |
|---|---|
| `Booter.Quirks.ResizeAppleGpuBars` | `0` |
| `UEFI.Quirks.ResizeGpuBars` | `-1` |
| `UEFI.Output.Resolution` | `Max` |

### Misc → Security

- `SecureBootModel = Disabled` (obrigatório para kexts não assinados pela Apple).

### Kernel → Block

- `com.apple.iokit.IONDRVSupport`, `Strategy = Exclude` — sem isso o framebuffer da firmware rouba o índice 0 do display e o `NVRMFB` não assume.

### PlatformInfo → Generic

- `SystemProductName = MacBookPro16,2`
- `ProcessorType = 3841` (`0x0F01`) — com `RestrictEvents.kext` evita "Unknown" no *Sobre este Mac*
- `SpoofVendor = true`
- Serial, MLB, UUID e ROM são **placeholders** — gere os seus (ver README).

> O nome do processador exibido na interface é o do SMBIOS (`i7-1360P`), não o real (`i5-12500H`). É apenas cosmético; `sysctl -n machdep.cpu.brand_string` mostra o modelo verdadeiro e os 16 threads estão ativos.

---

## 3. Kexts

Ativos no config final:

| Kext | Função |
|---|---|
| Lilu, AMFIPass | base de plugins e AMFI (exigidos pelo NullMoth) |
| WhateverXe, AMFIAnchor, AMFIAnchorInjector | **herdados da tentativa de acelerar a iGPU**; não ativam a Iris Xe nesta máquina, mas são inofensivos |
| CpuTopologyRebuild, CpuTscSync | topologia híbrida 4P+8E |
| AirportItlwm-Tahoe, IntelBluetoothFirmware, IntelBTPatcher, BlueToolFixup | Wi-Fi AX201 e Bluetooth |
| AppleALC, SimpleHDA | áudio interno |
| VirtualSMC (+ Battery/Processor/SuperIO), RestrictEvents | SMC e compatibilidade |
| VoodooPS2Controller (+ plugins) | teclado/touchpad PS/2 |
| RealtekRTL8111, HoRNDIS, NullEthernet, XHCI-unsupported, BrightnessKeys, YogaGMSFix | ethernet, rede USB, USB e teclas de brilho |

Desativados: `WhateverGreen`, `NootedGreen`, `VoodooI2C*`, `NVMeFix`, `USBToolBox/UTBDefault`, `AsusSMC`, `SMCLightSensor`, `DebugEnhancer`. O build Sequoia do AirportItlwm foi removido do projeto — só o build Tahoe permanece.

> **Não injete as kexts do NullMoth pelo EFI.** Elas são instaladas em `/Library/Extensions` e carregadas pelo Auxiliary Kernel Collection. O `install.sh` faz isso; o app 1401 também.

---

## 4. Instalação do NullMoth (resumo)

```bash
curl -L -o nullmoth-nvidia-3.2.tar.gz \
  https://github.com/nullmoth/nvidia-macos-driver/releases/download/v3.2/nullmoth-nvidia-3.2.tar.gz
curl -L -o SHA256SUMS.txt \
  https://github.com/nullmoth/nvidia-macos-driver/releases/download/v3.2/SHA256SUMS.txt
shasum -a 256 -c SHA256SUMS.txt
tar -xzf nullmoth-nvidia-3.2.tar.gz && cd pkgroot
sudo bash ./install.sh
sudo shutdown -r now
```

Após o reboot, aprove as extensões em *Privacidade e Segurança* e reinicie uma segunda vez. O primeiro boot pode demorar cerca de um minuto em `PCI configuration end` — normal.

Para desinstalar: `sudo ./uninstall.sh` (ou use a entrada **1401: Remove NVIDIA driver** no picker, se tiver usado o app 1401).

---

## 5. USB, áudio e display

- **USB:** o mapa `usb.json` está na raiz, mas `USBToolBox/UTBDefault` estão desativados na config final. Teste cada porta; se alguma falhar, rode o USBToolBox no Windows, salve o `usb.json` atualizado e reative `USBToolBox` + `UTBMap`.
- **Áudio:** `layout-id = 11` (AppleALC) e `NMXAudio` do NullMoth carregaram juntos e funcionaram nesta máquina. Se houver conflito, desative um dos dois.
- **Display:** `nvfbhz=120` é o que faz o painel interno subir de 60 para 120 Hz. O log confirma:
  `nvfbhz=120: display 0x200 starts at 1920x1080 @120 Hz (EDID-preferred 60 Hz)`.
  Sem esse argumento o NVRMFB mantém o modo de 60 Hz deixado pela firmware.

---

## 6. Rollback e validação

- Config anterior (sem NullMoth) pode ser recuperada do histórico do Git; em caso de emergência, use o app 1401 → *Remove NVIDIA driver*.
- Valide sempre que editar:
  ```bash
  plutil -lint EFI/OC/config.plist
  ```
  No Windows: `Tools\ocvalidate.exe EFI\OC\config.plist` → `No issues found`.

---

## 7. Limitações conhecidas

- Iris Xe sem aceleração (ver README).
- Sleep/wake com a RTX não validado; `-nvrmnopm` desativa a participação do GPU no power tree se o sistema não acordar.
- FairPlay (Apple TV+/Prime no Safari) e AV1 em hardware não funcionam.
- O SMBIOS `MacBookPro16,2` faz a interface mostrar um i7-1360P; sem efeito prático.
