# EFI para Dell G15 5520 — LEIA ANTES DE USAR

EFI OpenCore **1.0.8** montada a partir do EFI do projeto
[Legion Y7000P IAH7](https://github.com/EarlCharlie/Legion-Y7000P-IAH7-Hackintosh), que usa o **mesmo CPU e iGPU** do seu G15 5520 (i5-12500H + Iris Xe `46A6` rev `0x0C`). Tudo que era específico do Lenovo foi removido. Os três `config.plist` passaram no `ocvalidate` sem erros.

---

## O que está incluído

```
EFI/
├── BOOT/BOOTx64.efi              (OpenCore 1.0.8 oficial)
└── OC/
    ├── OpenCore.efi              (1.0.8 oficial)
    ├── config.plist              → Fase B: sistema com iGPU acelerada (padrão)
    ├── config-install.plist      → Fase A: instalador do macOS
    ├── config-nullmoth.plist     → Fase C: iGPU + RTX 3050 (NullMoth)
    ├── ACPI/                     (DSDT da sua BIOS 1.45.0 + 7 SSDTs genéricos)
    ├── Drivers/                  (OpenRuntime, OpenCanopy, OpenHfsPlus, ResetNvramEntry)
    ├── Kexts/                    (ver abaixo)
    └── Resources/
Tools/ocvalidate.exe              (validador 1.0.8)
PLANO-5520.md                     (plano detalhado da pesquisa)
```

**Kexts:** Lilu, WhateverXe **0.8.6 com patches locais** (necessários para acender o painel eDP em ADL-P), AMFIAnchor + AMFIAnchorInjector, VirtualSMC (+ Battery/Processor/SuperIO), AppleALC, SimpleHDA, AirportItlwm 2.4.0, IntelBluetoothFirmware + IntelBTPatcher + BlueToolFixup, RealtekRTL8111, BrightnessKeys, CpuTscSync, NVMeFix, VoodooPS2Controller, USBToolBox + UTBMap, XHCI-unsupported, WhateverGreen 1.7.1 (**somente no config de instalação**).

> **Importante:** esta EFI usa o par **WhateverXe 0.8.6 (patchado) + WhateverXe Graphics 0.4.5**. Não substitua por 0.8.7/0.4.6 sem testar: o upstream ainda marca eDP em Alder Lake-H/P como "implementado, mas não testado em hardware", e o binário patchado é o que faz a tela interna funcionar na máquina de referência.

---

## Os três configs

| Arquivo | Fase | SIP (`csr-active-config`) | boot-args (resumo) |
|---|---|---|---|
| `config-install.plist` | Instalar macOS | `03080000` (`0x803`) | `-wegnoegpu -igfxdvmt` (WhateverGreen, sem WhateverXe) |
| `config.plist` | Sistema, só iGPU | `03080000` (`0x803`) | `-allow3d -disablegfxfirmware -igfxdvmt -wex-panel-only` |
| `config-nullmoth.plist` | Sistema, iGPU + RTX | `430A0000` (`0x0A43`) | os anteriores + `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0` |

Para trocar, na raiz `EFI/OC` renomeie: por exemplo, para instalar, renomeie `config.plist` → `config-system.plist` e `config-install.plist` → `config.plist`. Depois de instalado, reverta. Na Fase C, use `config-nullmoth.plist` como `config.plist`.

Todos os três já têm `boot-args` e `csr-active-config` em `NVRAM → Delete`, para que os valores sejam reescritos a cada boot (evita o problema de "ignored, exists" com NVRAM velho).

---

## Obrigatório fazer antes do primeiro boot

1. ✅ **DSDT conferida e instalada.** `EFI/OC/ACPI/DSDT.aml` tem assinatura `DSDT`, tamanho 468264 bytes e OEM `DELL` (BIOS 1.45.0). Ela **já está referenciada como primeira entrada em `ACPI → Add` nos três configs**. Patches habilitados: `_OSI → XOSI` (para devices/brightness) e `_S3_ → XS3_` (o firmware não tem S3 utilizável). Só re-dump se você trocar de BIOS.
   - Para referência futura: a DSDT expõe recursos de energia `RTD3`/`STD3`/`V0PR`–`V3PR` com `_PR0/_PR3/_ON/_OFF`, e os bridges `PEG0`/`PEG1`/`PEG2` com `PEGP`. Isso é o que o NullMoth precisa para desligar a RTX no idle — bom sinal para a Fase C.

2. ✅ **Mapa de USB convertido e ativado.** O `usb.json` que você salvou na raiz foi convertido com a lógica oficial do USBToolBox para `EFI/OC/Kexts/UTBMap.kext`, e `USBToolBox.kext` + `UTBMap.kext` foram **ativados nos três configs**. O mapa cobre:
   - `TXHC`: SS01 = porta 2 (USB-C, conector 9).
   - `XHCI`: HS01–HS03 (portas 1/3/4), HS04 = webcam interna, HS05 = USB-C, HS06 = Bluetooth interno; SS01–SS03 (portas 13/15/16). `port-count` = 16.
   - Ainda assim, **teste cada porta depois de instalar**. Se alguma não funcionar, rode o USBToolBox no Windows com um dispositivo plugged nela, salve o `usb.json` atualizado e me mande para eu reconverter.

3. ✅ **Três códigos (SMBIOS) gerados e aplicados.** Gerados com `macserial` do OpenCorePkg 1.0.8 para `MacBookPro16,2`, com MLB de checksum validado, e `ROM` = MAC da Ethernet Realtek do seu notebook. Valores em **`SMBIOS.txt`** e nos três configs:
   - `SystemSerialNumber`: `C02DT0GZML7H`
   - `MLB`: `C02050501CDP8PG8C`
   - `SystemUUID`: `B03E9E88-1623-40DE-82E2-2EB1E769EA6A`
   - `ROM`: `04BF1B2F9CEC`
   Não compartilhe esses valores publicamente.

4. **Áudio.** `layout-id` atual = **13** (Dell ALC256, primeira tentativa). Se não sair som, teste **21** e depois **11**, alterando `PciRoot(0x0)/Pci(0x1f,0x3)` → `layout-id` em cada config.

5. **Touchpad.** VoodooI2C está desativado; o touchpad tenta PS/2 primeiro. Para I2C, reative as entradas `VoodooI2C*` e adicione `VoodooI2CHID.kext`.

---

## Sequência de uso

**Fase A — instalar**
- BIOS: Secure Boot off, AHCI (sem VMD/RAID), Above 4G on, CSM off, VT-d off, **Hybrid Graphics/Advanced Optimus ON**. Deixe HT ligado primeiro; se travar em `EXITBS:START`, desligue HT.
  - ⚠️ **Não desative** o Hybrid Graphics para "forçar" a RTX: há relato de G15 5520 que ficou sem POST e sem acesso à BIOS após desativar essa opção, e a Dell documenta um bug de Modern Standby nesse cenário (corrigido no BIOS 1.3.0; você está em 1.45.0). O bug é ao **desativar**, não ao ativar. Manter ligado é exatamente o que esta EFI espera (painel interno na iGPU, RTX disponível via NullMoth).
- Use `config-install.plist` como `config.plist` no pen drive e instale o Tahoe **26.7+** no segundo SSD.
- Alternativamente, o app [1401 for Windows](https://github.com/nullmoth/1401/releases) monta o pen drive e já aplica os ajustes de BAR/USB; depois copie esta EFI por cima.

**Fase B — iGPU acelerada**
- Volte para `config.plist` (o de sistema).
- Instale **WhateverXe Graphics 0.4.5** e reboot.
- Confirme: `system_profiler SPDisplaysDataType` → Metal supported, ~1536 MB; `ioreg -rc IntelAccelerator -d1`.

**Fase C — RTX 3050**
- Com o macOS já estável, rode o **1401.app** (mantenha o pen drive plugado). Ele instala o **NullMoth 3.2** em `/Library/Extensions` — **não** injete kexts do NullMoth pelo EFI.
- Troque para `config-nullmoth.plist` como `config.plist` e reboot. Aprove kexts em Privacy & Security e reboot de novo.
- Apps na RTX: Finder → Get Info → *Prefer External GPU*. HDMI é a saída da RTX.
- Se o GPU ficar acordado no idle, adicione `NVRM_610_BOOST=apps` em `/Library/GPUBundles/nvmtl/nvrm610.conf`.
- Se o áudio interno conflitar (NullMoth 3.2 instala `NMXAudio` no Tahoe), remova um dos dois drivers de áudio — AppleALC/SimpleHDA **ou** NMXAudio.

---

## Limitações conhecidas

- Sleep/wake: desligue no início (`sudo pmset disablesleep 1`).
- FairPlay (Apple TV+/Prime no Safari) não funciona; AV1 HW, não.
- HDMI/USB-C na iGPU não funcionam neste stack — use a RTX para monitor externo.
- QuickLook de vídeos grandes pode disparar reset de GPU no driver da iGPU.
- A tela interna é **120 Hz**; o caminho iGPU cuida disso. Na RTX, `nvfbhz=120` só se você ligar um monitor externo nela.

---

## Validação

Sempre que editar um config:

```powershell
cd EFI\OC
..\..\Tools\ocvalidate.exe config.plist
```

Deve terminar com `No issues found`.
