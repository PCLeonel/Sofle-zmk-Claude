# Sofle ZMK — Leonel

Firmware ZMK (v0.3) para Sofle v2 com nice!nano v2, sem fio, 2 knobs e OLED só no lado esquerdo.
O layout foi pensado para **português + inglês** com o sistema em **US-Internacional**.

![Mapa das camadas](keymap-drawer/sofle.svg)

## Polegares

| Esquerda (de fora para dentro) | | | | |
|---|---|---|---|---|
| Win | Alt | **Tab** / segurar = MOUSE | **Esc** / segurar = NUM | **Enter** / segurar = NAV |

| Direita (de dentro para fora) | | | | |
|---|---|---|---|---|
| **Espaço** / segurar = SYM | **Backspace** / segurar = FUN | **Del** / segurar = MÍDIA | AltGr | Win |

Win e Alt ficam nas pontas porque o Menu Iniciar e o menu Alt precisam da tecla sozinha (o home row mod não serve para isso).
Ponta direita = **Win+Shift+S** (recorte de tela).

## Bordas (dedo mínimo)

Sem teclas duplicadas: cada tecla da borda tem uma função que não existe em outro lugar.

| Posição | Tecla |
|---|---|
| Esquerda, 2ª fileira | **Alt+Tab** (volta para a janela anterior) |
| Esquerda, fileira do meio | **Ctrl** comum, para Ctrl+C/V/Z com uma mão enquanto a outra está no mouse |
| Esquerda, embaixo | **ç** (com Shift: Ç) |
| Direita, fileira de números | `=` |
| Direita, 2ª fileira | `-` (hífen) |
| Direita, fileira do meio | `'` (acento agudo / aspas) |
| Direita, embaixo | **Caps Word** |

No modo GAME as bordas voltam a ser Esc, Tab, Shift e Backspace.

Regra geral: segure com um polegar e use a camada com a outra mão. Toque e logo depois segure para **repetir** a tecla (Backspace, Espaço...).

## Camadas

| Camada | Como ativar | Conteúdo |
|---|---|---|
| QWERTY | padrão | Letras + **home row mods**: segurar A/S/D/F = Win/Alt/Ctrl/Shift (espelhado em J/K/L/;) |
| COLEMAK | FUN + `Colemak on/off` | Colemak-DH, para testar no futuro |
| GAME | FUN + `GAME on/off` | QWERTY sem home row mods e sem combos; Espaço no polegar esquerdo |
| NAV | segurar Enter | Setas em I/J/K/L (como no Sofle padrão), Home/End, PgUp/PgDn, Ctrl+Z/X/C/V/Y na esquerda |
| MOUSE | segurar Tab | Cursor em I/J/K/L, cliques nos polegares direitos, **G segurado = modo preciso** |
| NUM | segurar Esc | Teclado numérico na mão direita; `0` e `.` nos polegares; letras A–F na esquerda (IPv6/MAC) |
| SYM | segurar Espaço | Símbolos no mesmo lugar do "lower" do Sofle padrão + `` ` ~ " ' ^ `` literais |
| FUN | segurar Backspace | F1–F12, Bluetooth 0–4, GAME/Colemak, Studio, USB/BT, bootloader |
| MÍDIA | segurar Del | Play/pause, anterior/próxima, volume, brilho |

## Português (US-Internacional)

- Acentos normais: `'` + `e` = é, `` ` `` + `a` = à, `^` + `e` = ê, `~` + `a` = ã
- **ç** tem tecla própria (canto inferior esquerdo).
- **Combos** (duas teclas juntas, nas camadas de digitação):
  - `Z`+`X` → **ã**
  - `,`+`.` → **õ**
  - `M`+`,` → **ão**
- **Caps Word** (canto inferior direito): maiúsculas até o fim da palavra.
- Na camada SYM, `` ` ~ ^ ' " `` saem sozinhos (sem esperar a próxima letra), o que ajuda no terminal e em código.

## Knobs

| Camada | Esquerdo | Direito |
|---|---|---|
| Padrão | Volume (aperto = mudo) | Rolagem vertical (aperto = clique do meio) |
| NAV | Trocar aba (Ctrl+Tab) | Pular palavra |
| MOUSE | Rolagem horizontal | Rolagem vertical |

## Como gravar

1. Em **Actions**, abra o último build verde e baixe `firmware.zip`.
2. **Primeira vez (recomendado):** grave `settings_reset` nas **duas** metades. Conecte o USB, aperte reset 2x, o drive `NICENANO` aparece, arraste o `.uf2`.
3. Grave `sofle_left.uf2` no lado esquerdo e `sofle_right.uf2` no direito.
4. Ligue as duas metades juntas para elas se parearem.
5. No computador, **remova o teclado do Bluetooth e pareie de novo**. Isso é necessário porque o suporte a mouse muda o descritor HID.

## ZMK Studio

Dá para trocar teclas sem recompilar em https://zmk.studio, com o lado esquerdo no USB.
Antes, desbloqueie com FUN + `Studio`.
Depois de alterar algo pelo Studio, mudanças neste `.keymap` só valem após "Restore Stock Settings" no Studio.

## Ajustes finos

Em `config/sofle.keymap`:
- Home row mods disparando sem querer: aumente `require-prior-idle-ms` (150) ou `tapping-term-ms` (280).
- Camada do polegar demorando para ativar: diminua o `tapping-term-ms` de `thl` (200).
- Velocidade do mouse: escala do modo preciso em `&zip_xy_scaler 1 4`.
- Rolagem do knob muito lenta ou rápida: `tap-ms` em `enc_scroll_v` e `enc_scroll_h`.
