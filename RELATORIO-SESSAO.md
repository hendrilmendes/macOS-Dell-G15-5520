# Relatório da sessão — macOS no Dell G15 5520 (i5-12500H + RTX 3050 Laptop)

**Período:** 06–07/12/2026
**Objetivo inicial:** fazer macOS funcionar com Iris Xe acelerada + RTX 3050 (NullMoth).
**Objetivo atual:** instalar o Tahoe no mesmo NVMe do Windows (partição separada) e depois ativar aceleração gráfica.

---

## 1. Hardware confirmado

| Item | Valor | Como foi obtido |
|---|---|---|
| CPU | 12th Gen Intel Core i5-12500H (12C/16T) | `Get-CimInstance Win32_Processor` |
| iGPU | Intel Iris Xe `8086:46A6` rev `0x0C`, subsistema `1028:0B64` | PowerShell |
| dGPU | NVIDIA RTX 3050 Laptop `10DE:25E2` rev `A1`, subsistema `1028:0B64` | PowerShell |
| Áudio NVIDIA | `10DE:2291` (HDMI/DP) | PowerShell |
| Wi-Fi | Killer AX1650i / Intel AX201, `8086:51F0` | PowerShell |
| Bluetooth | USB `8087:0026` | PowerShell |
| Ethernet | Realtek RTL8111 | Windows |
| RAM | 2×8 GB DDR5-4800, dual channel | PowerShell |
| Tela | 1920×1080 @120 Hz | Informado pelo usuário |
| BIOS | 1.45.0 (21/09/2026) | PowerShell |
| NVMe | Samsung MZVL2512HCJQ-00BL7, 512 GB, GPT, C: com ~102 GB livres | PowerShell |

### Decisões de BIOS aplicadas
- Secure Boot **off**
- Storage **AHCI** (sem VMD/RAID)
- Above 4G **on**
- Resizable BAR **off** (ajudou a passar do `PCI configuration begin`)
- VT-d **off**
- Hyper-Threading: foi desativado, depois **reativado com sucesso**
- Multiple Atom Cores (E-cores): foi desativado, depois **reativado com sucesso**
- Hybrid Graphics/Advanced Optimus **sempre ON** (o bug da Dell é ao **desativar**)

---

## 2. Drivers e versões investigados

| driver | versão | papel |
|---|---|---|
| WhateverXe | 0.8.6 (patchado, do projeto Legion Y7000P) | iGPU accel, pairado com Graphics 0.4.5 |
| WhateverXe Graphics | 0.4.5 (pkg baixado) | userland Metal/TGL |
| NootedGreen | 1.0.0 (EFI ASUS) | iGPU accel alternativa, precisa instalar stack no macOS |
| NullMoth | 3.2 | RTX 3050 (ID 25E2 na tabela), ainda não instalado |
| CpuTopologyRebuild | da EFI ASUS | topologia híbrida, habilitado |
| AirportItlwm | 2.4.0 Sequoia / build Tahoe separado | Wi-Fi AX201 |
| OpenCore | 1.0.8 (RELEASE e DEBUG) | bootloader |

**CPUID crucial:** o spoof que funcionou tem o byte extra `0x80` no EBX:
```
Cpuid1Data: 55 06 0A 00 00 00 80 00 00 00 00 00 00 00 00 00
Cpuid1Mask: FF FF FF FF 00 00 FF 00 00 00 00 00 00 00 00 00
```

---

## 3. Arquivos criados na pasta de trabalho

```
C:\Users\Hendril\Documents\GitHub\macOS-Dell-G15-5520\
├── EFI\                         EFI base (Legion + ajustes Dell)
├── EFI-TEST-Asus16X\            EFI pronta da ASUS VivoBook 16X (mesmo CPU/iGPU)
├── Instaladores\
│   └── WhateverXe-Graphics-0.4.5.pkg   (95 MB)
├── Recuperacao-Sequoia\com.apple.recovery.boot\
├── Recuperacao-Tahoe\com.apple.recovery.boot\
├── Backups\
│   ├── EFI-D-funcionando-20261207-021014\
│   ├── EFI-base-trabalho-20261207-021042\
│   └── PRE-INSTALACAO-20261207-022140\   (EFI + docs + Tools)
├── Tools\ocvalidate.exe
├── logs\                        logs do OpenCore coletados
├── LEIA-ME-EFI.md
├── PLANO-5520.md
├── SMBIOS.txt
├── usb.json
└── RELATORIO-SESSAO.md          (este arquivo)
```

---

## 4. SMBIOS gerado (macserial)

Modelo atual nas EFIs: **MacBookPro16,2**

| Campo | Valor |
|---|---|
| SystemSerialNumber | `C02DT0GZML7H` |
| MLB | `C02050501CDP8PG8C` (checksum validado) |
| SystemUUID | `B03E9E88-1623-40DE-82E2-2EB1E769EA6A` |
| ROM | `04BF1B2F9CEC` (MAC Ethernet) |

---

## 5. Pen drives (estado atual)

### D: TAHOE — SanDisk Cruzer Blade 4 GB
- Raiz: `com.apple.recovery.boot\` (BaseSystem.dmg 960 MB do Tahoe)
- Raiz: `EFI\` copiado da EFI ASUS, com config ativo do **Tahoe**
- Wi-Fi: `AirportItlwm-Tahoe.kext` ativo (`MinKernel 25.0.0`), marcador `wifi-tahoe`
- Configs extras em `D:\EFI\OC\`:
  - `config-tahoe.plist`
  - `config-accel.plist` → ativa NootedGreen (precisa stack de userland)
  - `config-wex-accel.plist` → ativa WhateverXe + AMFIAnchor (precisa instalar o pkg)
- `ocvalidate`: sem erros

### E: SEQUOIA — SanDisk Cruzer Blade 16 GB
- Raiz: `com.apple.recovery.boot\` (BaseSystem.dmg 884 MB do Sequoia)
- EFI com config do Sequoia (`AirportItlwm` build Sequoia)
- Não estava conectado no final da sessão

> Os dois pen drives juntos fazem o OpenCore mostrar as entradas **SEQUOIA** e **TAHOE**.

---

## 6. Problemas encontrados e como foram resolvidos

| Sintoma | Causa | Correção |
|---|---|---|
| Pendrive não aparecia no picker | `HideAuxiliary=True` | `HideAuxiliary=False` |
| `EXITBS:START` | HT ativo no i5-12500H | HT off na BIOS (depois reativado com CPUID `0x80` + CTR) |
| `YogaSMC.kext` órfão no config | kext Lenovo removido, entrada ficou | entrada removida dos 3 configs |
| `SSDT xh_Dell_` falhava ao carregar | tabela Dell com `RHUB.HSD1` inválido | `ACPI > Delete` por OemTableId `xh_Dell_` |
| `AppleCredentialManager: ready=NO` | SMC/plugins | desativar SMCBattery/Processor/SuperIO/NVMeFix/CpuTscSync no instalador |
| `debugGPIOTigerLakeLP` travava | VoodooI2C da EFI ASUS em plataforma errada | VoodooI2C + plugins desativados |
| `PCI configuration begin` travava | `ResizeAppleGpuBars=-1` | mudado para `0` |
| UI do recovery não aparecia | NootedGreen no caminho de instalação | NootedGreen desativado → recovery entrou ✅ |
| Wi-Fi não funcionava no Tahoe | build do kext é por versão do macOS | build Tahoe separado + `config-tahoe.plist` |

### O que **não** resolveu o travamento do instalador
- Trocar SMBIOS para MacPro7,1
- Remover spoof de CPUID
- Lilu/VirtualSMC DEBUG + `-liludbgall -vsmcdbg`
- OpenCore DEBUG + Target 67
- Sequoia em vez de Tahoe
- Configs mínimos, sem USB map, sem ACPI
- CPUID com bit `0x80` sozinho na EFI base

### O que fez diferença
A **EFI pronta da ASUS VivoBook 16X (i5-12500H/46A6, Tahoe)** — stack NootedGreen + CpuTopologyRebuild + CPUID `0x80`. A partir dela, removendo peças específicas da ASUS, o recovery do Tahoe entrou com **vídeo e Wi-Fi funcionando**, e depois os **cores completos foram reativados com sucesso**.

---

## 7. Estado atual e próximos passos

### Pendente imediato
O usuário não tem segundo SSD. O plano é criar uma partição no mesmo NVMe:

```cmd
diskpart
list disk
select disk 0
select partition 3
shrink desired=70000
create partition primary
format fs=fat32 label=MACOS quick
assign letter=M
exit
```

(rodar como administrador; conferir que Disk 0 é o SAMSUNG de 512 GB; suspender BitLocker se estiver ativo)

### Depois da partição
1. Boot pelo pen drive **D: TAHOE** → OpenCore → **NO NAME**.
2. Utilitário de Disco → **Mostrar Todos os Dispositivos** → apagar a partição **MACOS** (não o disco inteiro) como **APFS**, nome `Macintosh HD`.
3. **Reinstalar macOS Tahoe** → `Macintosh HD`.
4. Pen drive sempre plugado nos reboots.

### Após o macOS instalado (aceleração gráfica)
1. Copiar `Instaladores\WhateverXe-Graphics-0.4.5.pkg` para o macOS.
2. Rodar no Terminal:
   ```
   sudo installer -pkg /Users/SEU_USUARIO/WhateverXe-Graphics-0.4.5.pkg -target /
   ```
3. Reiniciar.
4. No Windows, em `D:\EFI\OC\`:
   - `config.plist` → `config-sem-accel.plist`
   - `config-wex-accel.plist` → `config.plist`
5. Boot no Tahoe → *Informações do Sistema → Gráficos/Displays* → conferir **Iris Xe com Metal**.

### Depois (RTX 3050)
Instalar NullMoth 3.2 via 1401.app dentro do macOS, usando `config-nullmoth.plist` da EFI base (precisa ser portado para a EFI que está funcionando, com SIP/AMFI adequados).

---

## 8. Links de referência

- EFI ASUS VivoBook 16X (i5-12500H): https://github.com/Heitorpoggi/ASUS-VivoBook-16X-Hackintosh-
- Legion Y7000P IAH7 (base original): https://github.com/EarlCharlie/Legion-Y7000P-IAH7-Hackintosh
- WhateverXe: https://github.com/b00t0x/WhateverXe
- WhateverXe Graphics: https://github.com/b00t0x/WhateverXe-Graphics
- NullMoth: https://github.com/nullmoth/nvidia-macos-driver
- 1401: https://github.com/nullmoth/1401
- Bug CoreAnalyticsHub (i7-1260P): https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe/issues/23
- AirportItlwm Sequoia/Tahoe: https://github.com/laobamac/itlwm
- CpuTopologyRebuild: https://github.com/b00t0x/CpuTopologyRebuild
- Guia Dortania: https://dortania.github.io/OpenCore-Install-Guide/
