# macOS no Dell G15 5520 (i5-12500H + RTX 3050 Laptop)

EFI OpenCore **1.0.8** + **NullMoth 3.2** para rodar **macOS Tahoe 26.7.x** no Dell G15 5520, com a RTX 3050 Laptop acelerada (Metal) e o painel interno a 120 Hz.

> **Estado verificado em 07/12/2026:** macOS Tahoe 26.7.3 (25G342), RTX 3050 `10DE:25E2` com 4 GB e **Metal 4**, tela interna 1920×1080 **@120 Hz**, áudio, Wi-Fi e Bluetooth funcionando.

---

## O que funciona

| Item | Status | Observação |
|---|---|---|
| Boot do macOS Tahoe | ✅ | OpenCore 1.0.8 no pen drive; macOS instalado no mesmo NVMe do Windows |
| RTX 3050 Laptop (`25E2`) | ✅ | NullMoth 3.2, 4 GB VRAM, **Metal 4** |
| Tela interna | ✅ | 1920×1080 **@120 Hz** via `nvfbhz=120` |
| Wi-Fi / Bluetooth | ✅ | Killer AX201 (`8086:51F0`) via AirportItlwm-Tahoe + IntelBluetoothFirmware |
| Ethernet / USB / áudio | ✅ | Realtek RTL8111, USB genérico, AppleALC + SimpleHDA + NMXAudio |
| Teclado / touchpad | ✅ | VoodooPS2 (PS/2) |
| Iris Xe (`8086:46A6`) | ❌ | Sem aceleração — ver [por que](#por-que-a-iris-xe-não-ativa) |
| Sleep / wake | ⚠️ | Não validado com a RTX; se o GPU não voltar, use `-nvrmnopm` |

### Por que a Iris Xe não ativa

O WhateverXe carrega os kexts, mas o preflight falha: o `N97NativeBootConnector` reporta `bootDDI = 0xFFFFFFFF`, ou seja, **não há pipe de vídeo Intel ativo no boot**. Com o Hybrid Graphics / Advanced Optimus ligado, o painel é treinado pela NVIDIA e a iGPU acorda sem pipe. Esse é um caso conhecido de eDP interno em Alder Lake-P (issue #14 do WhateverXe), marcado upstream como "implementado, mas não testado em hardware". Desativar o Hybrid Graphics na Dell G15 5520 pode deixar a máquina sem POST — **não tente**.

---

## Hardware

| Componente | Valor |
|---|---|
| CPU | 12th Gen Intel Core i5-12500H (4P+8E, 12C/16T) |
| iGPU | Intel Iris Xe `8086:46A6` rev `0x0C`, subsistema `1028:0B64` |
| dGPU | NVIDIA RTX 3050 Laptop `10DE:25E2` rev `A1`, subsistema `1028:0B64` |
| RAM | 2×8 GB DDR5-4800 dual channel |
| Tela | 1920×1080 @120 Hz, eDP interna |
| Wi-Fi | Killer AX201 / Intel AX201 `8086:51F0` |
| Bluetooth | USB `8087:0026` |
| NVMe | Samsung MZVL2512HCJQ 512 GB, GPT |
| BIOS | 1.45.0 |

> No *Sobre este Mac* o processador aparece como **i7-1360P**. É cosmético: vem do SMBIOS `MacBookPro16,2` + `ProcessorType=3841`. O kernel vê o CPU real — confirme com `sysctl -n machdep.cpu.brand_string`.

---

## ⚠️ Antes de publicar / usar

Os arquivos deste repositório têm **identificadores fictícios**. Gere os seus antes de instalar:

- `SystemSerialNumber`: `C02XXXXXXXXX`
- `MLB`: `MLB00000000000000`
- `SystemUUID`: `00000000-0000-0000-0000-000000000000`
- `ROM`: `001122334455`

Use `macserial` do [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) e troque os quatro campos em `EFI/OC/config.plist` (`PlatformInfo → Generic`). **Nunca** suba serial, MLB, UUID ou MAC reais para o GitHub.

---

## Como usar

1. **BIOS:** Secure Boot off · AHCI (sem VMD/RAID) · Above 4G on · CSM off · VT-d off · Resizable BAR off · **Hybrid Graphics/Advanced Optimus ON**.
2. Copie a pasta `EFI/` para a raiz de um pen drive FAT32 (pasta `EFI/` na raiz, ao lado de `boot`).
3. Boot pelo pen drive (F12 → UEFI: <nome do pen drive>) → instale o macOS Tahoe 26.7.x no disco/partição de destino.
4. Após instalar o macOS, instale o driver da RTX:
   - Baixe `nullmoth-nvidia-3.2.tar.gz` em [nvidia-macos-driver releases](https://github.com/nullmoth/nvidia-macos-driver/releases/tag/v3.2) e verifique com `shasum -a 256 -c SHA256SUMS.txt`.
   - `sudo bash ./install.sh` (ou use o app `1401-Mac-3.2.dmg`, que ajusta o OpenCore automaticamente).
   - Reinicie, aprove as extensões em *Ajustes do Sistema → Privacidade e Segurança*, reinicie de novo.
5. O `config.plist` deste repositório **já contém** os ajustes necessários para o NullMoth. Se usar o app 1401, ele altera o config do pen drive; mantenha o pen drive plugado em todos os reboots.

Detalhes de cada chave do config em **[LEIA-ME-EFI.md](LEIA-ME-EFI.md)**. O histórico completo da investigação está em **[RELATORIO-SESSAO.md](RELATORIO-SESSAO.md)** e **[PLANO-5520.md](PLANO-5520.md)**.

---

## Estrutura

```
.
├── EFI/                  EFI funcional (OpenCore 1.0.8, config NullMoth @120 Hz)
│   ├── BOOT/
│   └── OC/
│       ├── config.plist
│       ├── ACPI/  Drivers/  Kexts/  Resources/
│       └── OpenCore.efi
├── Tools/ocvalidate.exe  validador de config (Windows)
├── usb.json              mapa de portas USB (USBToolBox)
├── README.md
├── LEIA-ME-EFI.md
├── RELATORIO-SESSAO.md
└── PLANO-5520.md
```

---

## Validação

```bash
plutil -lint EFI/OC/config.plist
system_profiler SPDisplaysDataType | head -25
kmutil showloaded --list-only | grep -i nullmoth
```

No Windows: `Tools\ocvalidate.exe EFI\OC\config.plist` → `No issues found`.

---

## Créditos

- [NullMoth](https://github.com/nullmoth/nvidia-macos-driver) e [1401](https://github.com/nullmoth/1401)
- [WhateverXe](https://github.com/b00t0x/WhateverXe) — tentativa documentada para a iGPU
- [EFI ASUS VivoBook 16X](https://github.com/Heitorpoggi/ASUS-VivoBook-16X-Hackintosh-) — base do EFI funcional
- [Legion Y7000P IAH7](https://github.com/EarlCharlie/Legion-Y7000P-IAH7-Hackintosh) — base original da pesquisa
- [Guia Dortania](https://dortania.github.io/OpenCore-Install-Guide/)
