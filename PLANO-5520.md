# Plano — macOS no Dell G15 5520 (i5-12500H + RTX 3050 Laptop)

> ✅ **EFI montada em `./EFI`** (OpenCore 1.0.8, validada com `ocvalidate`). Instruções de uso em **`LEIA-ME-EFI.md`**. Faltam apenas três passos locais: dump da DSDT, mapa USB e seus códigos SMBIOS.

**Objetivo:** Iris Xe acelerada (tela interna) + RTX 3050 acelerada (Metal/HDMI) via NullMoth.
**Data da pesquisa:** 2026-12-06. Versões citadas são as atuais nessa data.

---

## 1. Mapa real do hardware (confirmado via PowerShell + probe Linux)

| Componente | ID | Driver / status |
|---|---|---|
| CPU | **i5-12500H** (Alder Lake-P, 4P+8E, 12C/16T) — confirmado | suportado; se travar em `EXITBS:START`, desligar HT na BIOS |
| Memória | **2×8 GB DDR5-4800** (dual channel, 16 GB) — confirmado | mantém a iGPU em `46A6`; sem risco de cair para `4626` (single-channel) |
| iGPU Iris Xe 80 EU | `8086:46A6` rev `0x0C`, subsistema `1028:0B64` — **confirmado** | WhateverXe **0.8.6 patchado** + Graphics **0.4.5** ✅ (ID idêntico ao do Legion de referência) |
| dGPU RTX 3050 Laptop 4GB (GA107BM) | `10DE:25E2` rev `A1`, subsistema `1028:0B64` — **confirmado** | NullMoth 3.2 ✅ (`25E2` está na tabela) |
| Áudio HDMI/DP da NVIDIA | `10DE:2291` rev `A1` — confirmado | via `NMXAudio` do NullMoth no Tahoe |
| Tela interna | eDP 1920×1080 (taxa a confirmar) | ligada na iGPU; sem MUX |
| HDMI | ligado na dGPU | só funciona com NullMoth |
| BIOS | **1.45.0** (21/09/2026) — confirmado | DSDT **deve** ser dumpada desta BIOS; não usar DSDT de outro modelo |
| Wi-Fi / BT | Intel AX201 / AX211 | AirportItlwm 2.4.0 + IntelBluetoothFirmware |
| Ethernet | Realtek RTL8111 | RealtekRTL8111 3.0.0 |
| Touchpad | Synaptics I2C (provável `06CB:CE81`) | VoodooI2C, com fallback PS/2 |
| NVMe | — | VMD/RAID → **AHCI** na BIOS |

---

## 2. Fontes e o que aproveitar de cada uma

| Fonte | Uso |
|---|---|
| [EarlCharlie/Legion-Y7000P-IAH7-Hackintosh](https://github.com/EarlCharlie/Legion-Y7000P-IAH7-Hackintosh) | **Base de config mais próxima**: i5-12500H, `46A6`, RTX 3050 Ti, Tahoe 26.7.2, Metal 2 na tela interna. Atenção: EFI com patches locais do WEX 0.8.6 e `-wex-panel-only`. |
| [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) + [Graphics](https://github.com/b00t0x/WhateverXe-Graphics) | Driver da iGPU. A EFI entregue usa **0.8.6 patchado + Graphics 0.4.5** (par que faz o painel eDP de ADL-P funcionar na máquina de referência). Upstream 0.8.7/0.4.6 pode ser testado depois, mas não misture as versões. Requer Tahoe **26.7+**. |
| [nullmoth/nvidia-macos-driver](https://github.com/nullmoth/nvidia-macos-driver) | Driver da RTX. Use **3.2**. Inclui melhorias de RTD3 (#672) e `NVRM_610_BOOST=apps` (#685). |
| [nullmoth/1401](https://github.com/nullmoth/1401) | App Windows que monta o pen drive OpenCore + instalador, e app Mac que instala o driver. |
| [rodgod-rr/Dell-G15-5530-Hackintosh](https://github.com/rodgod-rr/Dell-G15-5530-Hackintosh) | **Não usar o EFI** (é 5530/A78B/RTX 4050; README diz explicitamente que 5520 não serve). Serve como referência de arquitetura iGPU+dGPU, boot-args, `G15Fan`/`G15PM`, AMFI relaxado. |
| [Aniket601/Universal-AlderLake-IrisXe](https://github.com/Aniket601/Universal-AlderLake-IrisXe) | Gerador de EFI Alder Lake com preset Dell; útil como segundo ponto de comparação. |

> **Regra:** o DSDT do 5530 não serve. Faça dump do seu (`sudo cat /sys/firmware/acpi/tables/DSDT > DSDT.aml` via Linux live USB) e aplique apenas `_OSI → XOSI` e, se necessário, remoção de `_S3`.

---

## 3. Ordem de execução (importante: uma coisa por vez)

### Fase A — Instalar macOS Tahoe 26.7.x

1. Backup integral do Windows; reserve o segundo SSD/partição para macOS.
2. App **1401 no Windows** → *Check this PC → Build the Mac setup → Create the macOS stick* (pen drive ≥ 4 GB, apagável).
3. BIOS (o 1401 mostra os passos; confirme):
   - Secure Boot **off**
   - Storage **AHCI** (não RAID/VMD)
   - Above 4G Decoding **on**, CSM **off**
   - VT-d **off** (ou `DisableIoMapper=True`)
   - Hybrid Graphics **on**
   - DVMT Pre-Allocated **96 MB** se a BIOS permitir
   - Se travar em `#[EB|LOG:EXITBS:START]`: **desligue Hyper-Threading** (foi obrigatório no Legion com o mesmo CPU)
4. Boot pelo pen drive (F12) → Disk Utility → apagar **somente** o disco/partição de macOS em APFS → reinstalar macOS.
5. **Substitua os três códigos** (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) por valores próprios (GenSMBIOS), iguais no config de instalação e no de sistema. SMBIOS: `MacBookPro16,1` ou `MacBookPro16,2`.

### Fase B — Fazer a Iris Xe acelerar (antes da RTX)

1. Use o config do Legion Y7000P como referência, mas com **seu DSDT e seu mapa USB** (o 1401 já mapeia portas USB; ou USBToolBox 1.2.0).
2. Na EFI entregue, AMFIAnchor + AMFIAnchorInjector e `WhateverXe.kext` (0.8.6 patchado) já estão presentes. Baixe e instale o pkg **WhateverXe Graphics 0.4.5**; reboot.
3. SIP: `csr-active-config = 03080000` (`0x803`). **Não** use WhateverGreen junto com WhateverXe.
4. Boot-args:
   ```
   -allow3d -disablegfxfirmware -v keepsyms=1
   ```
   Se DVMT estiver em 60 MB, acrescente `-igfxdvmt` e em `DeviceProperties > Add` do iGPU:
   - `framebuffer-patch-enable` = `01000000` (Data)
   - `framebuffer-stolenmem` = `0000C003` (Data)
5. `SSDT-PNLF` + BrightnessKeys para brilho. Wi-Fi: AirportItlwm 2.4.0; BT: IntelBluetoothFirmware + BlueToolFixup.
6. Valide:
   ```
   system_profiler SPDisplaysDataType | head -20
   ioreg -rc IntelAccelerator -d1
   ```
   Esperado: Metal Supported, ~1536 MB VRAM, tela interna com aceleração.
7. Estabilize antes de seguir: desligue sleep (`sudo pmset disablesleep 1`), evite QuickLook de vídeos grandes (reset de GPU relatado no Legion).

### Fase C — Adicionar a RTX 3050 (NullMoth 3.2)

1. Com o macOS já funcionando na iGPU, rode o **1401.app** (do pen drive ou baixe o DMG). Ele ajusta o OpenCore da mídia que bootstrapou o sistema — **mantenha o pen drive plugado**.
2. Configuração esperada pelo NullMoth:
   - `boot-args`: `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0`
   - `csr-active-config`: `<430A0000>` (`0x0A43`)
   - `Misc > Security > SecureBootModel`: `Disabled`
   - `Kernel > Add`: Lilu + AMFIPass; kexts do NullMoth **não** injetar pelo EFI (instalam em `/Library/Extensions`)
   - `Kernel > Block`: `com.apple.iokit.IONDRVSupport` (Strategy `Exclude`)
   - Remover `nv_disable=1`, `-wegnoegpu`, `agdpmod=pikera`
   - BIOS: Above 4G **on**, CSM **off**
3. **Conflito AMFI (ponto crítico):** WhateverXe recomenda AMFI ativo + AMFIAnchor; NullMoth recomenda AMFI relaxado. Comece pelo caminho pragmático do 5530 — `amfi_get_out_of_my_way=1` + AMFIPass-Mod com SIP `0x0A43`. Se quiser AMFI ligado depois, será preciso assinar os componentes do NullMoth com CA própria via AMFIAnchor.
4. Após reboot, aprovar kexts em *Privacy & Security* e rebootar de novo.
5. Valide:
   ```
   kmutil showloaded --list-only | grep nullmoth
   system_profiler SPDisplaysDataType | head -20
   ```
6. Apps na RTX: Finder → *Get Info* → **Prefer External GPU**. HDMI é a saída dela.

### Fase D — Ajustes de energia e estabilidade (só depois de tudo funcionando)

- Em `/Library/GPUBundles/nvmtl/nvrm610.conf`, teste `NVRM_610_BOOST=apps` (novo no 3.2) para o GPU não ficar preso em P0 com o painel ligado. As linhas entre os marcadores do instalador sobrevivem a atualizações.
- Se o RTX não desligar no idle: verifique no seu DSDT o power resource do bridge PCIe (`_PR0/_PR3`, `_OFF/_ON`). A 3.2 melhorou RTD3 (#672), mas pode ser preciso um SSDT que chame `_OFF` quando não houver cliente NVIDIA ativo (mesma estratégia dos projetos do 5530/ASUS TUF).
- **Áudio no Tahoe:** a 3.2 instala o driver `NMXAudio` se houver controlador HD Audio. Não use AppleALC ao mesmo tempo — escolha um dos dois.
- Se HDMI der tela preta com cursor: teste `-nvrmnoflip` e, se houver erros de import de memória, `NVMTL_NO_SURFACE_PAGEOFF=1`, `NVK_CMDPOOL_GPU_UNCACHED=1`, `NVK_SYSMEM_GPU_UNCACHED=1` em `nvrm610.conf` (solução documentada para GA106, issue #130; GA107 pode não precisar).
- Sleep: mantenha desligado no início. FairPlay (Apple TV+/Prime no Safari) não funciona. AV1 HW, não.

---

## 4. Confirmado x pendente

**Já confirmado via PowerShell:**
- RTX 3050 Laptop: `PCI\VEN_10DE&DEV_25E2&SUBSYS_0B641028&REV_A1` → compatível com NullMoth 3.2.
- Iris Xe: `PCI\VEN_8086&DEV_46A6&SUBSYS_0B641028&REV_0C` → compatível com WhateverXe 0.8.6 patchado; **mesmo ID e revisão** do Legion Y7000P IAH7 usado como referência, então não é preciso spoof de `device-id`.
- Controlador de áudio NVIDIA: `VEN_10DE&DEV_2291` (HDMI/DP).
- CPU **i5-12500H** (12C/16T).
- Memória **2×8 GB DDR5-4800**, dual channel → iGPU permanece `46A6` (sem fallback `4626`).
- BIOS **1.45.0** (21/09/2026).
- Tela **1920×1080 @ 120 Hz** — confirmado.
- ✅ **DSDT dumpada e instalada** na EFI: assinatura `DSDT`, 468264 bytes, OEM `DELL`, já referenciada nos três configs. Patches `_OSI → XOSI` e `_S3_ → XS3_` habilitados. A tabela expõe `RTD3/STD3/V0PR–V3PR` com `_PR0/_PR3/_ON/_OFF` e os bridges `PEG0/PEG1/PEG2` com `PEGP` — caminho de energia da RTX presente para a Fase C.

**Ainda pendente (local):**
- ✅ Mapa USB: `usb.json` convertido em `UTBMap.kext` e ativado nos três configs; testar as portas após a instalação.
- ✅ SMBIOS gerado com `macserial` (MacBookPro16,2), MLB validado, ROM = MAC da Ethernet; aplicado nos três configs e registrado em `SMBIOS.txt`.
- Confirmar no BIOS se VMD está ativo; se estiver, desative e deixe **AHCI**. Manter **Hybrid Graphics ON** (o bug documentado pela Dell é ao desativar, não ao ativar).

---

## 5. Links diretos

- WhateverXe: https://github.com/b00t0x/WhateverXe/releases
- WhateverXe Graphics: https://github.com/b00t0x/WhateverXe-Graphics/releases
- NullMoth 3.2: https://github.com/nullmoth/nvidia-macos-driver/releases/tag/v3.2
- 1401 (Windows/Mac): https://github.com/nullmoth/1401/releases
- EFI de referência (Legion Y7000P IAH7): https://github.com/EarlCharlie/Legion-Y7000P-IAH7-Hackintosh
- Guia Dortania: https://dortania.github.io/OpenCore-Install-Guide/
