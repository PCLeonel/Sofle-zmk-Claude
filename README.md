# ⌨️ Sofle ZMK do Leonel: manual completo

Firmware **ZMK v0.3** para o **Sofle v2** com **nice!nano v2**, sem fio, **2 knobs** e **OLED só no lado esquerdo**.
O layout foi feito para **português + inglês**, com o sistema operacional em **US-Internacional**.

> 💡 **Perdido?** Comece pela seção [Como faço…?](#-como-faço). Ela responde as dúvidas mais comuns em uma linha.

---

## 📑 Índice

1. [Como faço…? (consulta rápida)](#-como-faço)
2. [Os 5 conceitos que você precisa entender](#-os-5-conceitos-que-você-precisa-entender)
3. [Visão geral: polegares e camadas](#-visão-geral-polegares-e-camadas)
4. [Camadas em detalhe](#-camadas-em-detalhe)
   - [QWERTY (base)](#1-qwerty--camada-base) · [NAV](#2-nav--setas-e-edição) · [MOUSE](#3-mouse--controlar-o-cursor) · [NUM](#4-num--teclado-numérico) · [SYM](#5-sym--símbolos) · [FUN](#6-fun--f1f12-bluetooth-e-sistema) · [MÍDIA](#7-mídia) · [GAME](#8-game--modo-jogo) · [COLEMAK](#9-colemak--layout-alternativo)
5. [Português: acentos, ç, ã e companhia](#-português-acentos-ç-ã-e-companhia)
6. [Knobs](#-knobs)
7. [OLED](#-oled)
8. [Bluetooth e USB](#-bluetooth-e-usb)
9. [Como gravar o firmware](#-como-gravar-o-firmware)
10. [Como alterar o layout](#-como-alterar-o-layout)
11. [Ajustes finos (tempos e velocidades)](#-ajustes-finos-tempos-e-velocidades)
12. [Problemas comuns e soluções](#-problemas-comuns-e-soluções)
13. [Dicas de adaptação](#-dicas-de-adaptação)
14. [Estrutura do repositório](#-estrutura-do-repositório)

Mapa visual de todas as camadas (gerado automaticamente):

![Mapa das camadas](keymap-drawer/sofle.svg)

---

## ❓ Como faço…?

"Segurar X" significa manter a tecla X apertada enquanto aperta a outra.

### Digitação
| Quero… | Faça |
|---|---|
| Escrever **ç** / **Ç** | Tecla `ç` (canto inferior esquerdo) / com Shift |
| Escrever **ã** | `Z` + `X` juntas (combo) |
| Escrever **õ** | `,` + `.` juntas (combo) |
| Escrever **ão** | `M` + `,` juntas (combo) |
| Escrever **é á í ó ú** | `'` e depois a vogal |
| Escrever **ê â ô** | `Shift`+`6` (`^`) e depois a vogal |
| Escrever **à** | `` ` `` (canto superior esquerdo) e depois `a` |
| Uma **aspa simples ou dupla** sozinha | Segurar **Espaço** + `R` (`'`) ou + `E` (`"`), ou digitar `'` e depois **Espaço** |
| **Maiúscula** | Segurar `F` (Shift) com uma letra da mão direita, ou `J` (Shift) com uma letra da esquerda |
| UMA_PALAVRA_EM_MAIÚSCULAS | **Caps Word** (canto inferior direito). Desliga sozinho no espaço |
| **Hífen** `-` / **igual** `=` | Borda direita, 2ª fileira / borda direita, fileira dos números |
| **Repetir** Backspace/Espaço segurando | Toque e, logo em seguida, segure |

### Navegação e edição
| Quero… | Faça |
|---|---|
| **Setas** | Segurar **Enter** + `I` `J` `K` `L` (↑ ← ↓ →) |
| **Home / End** | Segurar **Enter** + `U` / `O` |
| **PgUp / PgDn** | Segurar **Enter** + `Y` / `H` |
| **Selecionar texto** | Segurar **Enter** + segurar `F` (Shift) + setas |
| **Pular palavra** | Segurar **Enter** + `M` / `.` |
| **Copiar / Colar / Recortar / Desfazer / Refazer** | Segurar **Enter** + `C` / `V` / `X` / `Z` / `B`, ou **Ctrl** (borda esquerda, fileira do meio) + letra |
| **Esc** | Tocar **Esc** (polegar esquerdo, 2ª tecla de dentro para fora) |
| **Tab** | Tocar **Tab** (polegar esquerdo, 3ª tecla de dentro para fora) |
| **Del** | Tocar **Del** (polegar direito, 3ª tecla de dentro para fora) |
| **Alternar para a janela anterior** | **Alt+Tab** (borda esquerda, 2ª fileira) |
| **Recorte de tela** (Win+Shift+S) | Ponta do polegar direito |
| **Abrir o Menu Iniciar** | Ponta do polegar esquerdo (Win) |

### Números e símbolos
| Quero… | Faça |
|---|---|
| Digitar **um IP** (192.168.0.1) | Segurar **Esc** + teclado numérico da mão direita (`.` e `0` nos polegares direitos) |
| **IPv6 / MAC** (letras a–f + números) | Segurar **Esc**: as letras continuam na mão esquerda |
| Símbolos `! @ # $ % ^ & * ( )` | Segurar **Espaço** + fileira do meio |
| `{ } [ ] < > _ | \ = + -` | Segurar **Espaço** + fileira de baixo / bordas |
| F1–F12 | Segurar **Backspace** + mão esquerda |

### Mouse
| Quero… | Faça |
|---|---|
| **Mover o cursor** | Segurar **Tab** + `I` `J` `K` `L` |
| **Clique esquerdo / direito / meio** | Segurar **Tab** + 1ª / 2ª / 3ª tecla do polegar direito |
| **Cursor lento, preciso** | Segurar **Tab** + segurar `G` |
| **Rolar a página** | Girar o **knob direito** (ou segurar **Tab** + `P` / `;`) |
| **Voltar / Avançar** no navegador | Segurar **Tab** + `U` / `O` |

### Sistema
| Quero… | Faça |
|---|---|
| **Volume** | Girar o **knob esquerdo** (apertar = mudo) |
| **Play/Pause, próxima música** | Segurar **Del** + `C` / `F` |
| **Trocar de computador (Bluetooth)** | Segurar **Backspace** + `1` … `5` (perfis 0–4) |
| **Esquecer o pareamento do perfil atual** | Segurar **Backspace** + `` ` `` (BT Clr) |
| **Ligar/desligar modo GAME** | Segurar **Backspace** + `Y` |
| **Ligar/desligar Colemak** | Segurar **Backspace** + `U` |
| **Liberar o ZMK Studio** | Segurar **Backspace** + `I` |
| **Entrar no modo de gravação** | Segurar **Backspace** + `=` (Boot), ou apertar o reset 2x |

---

## 🧠 Os 5 conceitos que você precisa entender

### 1. Tocar × segurar (hold-tap)
Muitas teclas fazem **duas coisas**:
- **Tocou e soltou rápido** → a tecla normal (ex.: Enter)
- **Segurou e apertou outra tecla junto** → a segunda função (ex.: liga a camada NAV)

O teclado decide sozinho. Você não precisa esperar: basta segurar e usar.

### 2. Camadas
É como o **Shift**, só que em vez de transformar `a` em `A`, ele transforma o teclado inteiro.
Enquanto você segura uma tecla de camada (ex.: **Enter**), as teclas mudam de função (ex.: `IJKL` viram setas).
Soltou, tudo volta ao normal.

> **Regra de ouro:** o polegar de **um lado** segura a camada e a **outra mão** usa a camada.
> - Polegar **esquerdo** segura → você usa a mão **direita** (setas, mouse, números)
> - Polegar **direito** segura → você usa a mão **esquerda** (símbolos, F1–F12, mídia)

O OLED mostra qual camada está ativa.

### 3. Home row mods (modificadores na fileira do meio)
As teclas onde seus dedos descansam viram **modificadores quando seguradas**:

```
Mão esquerda:  A = Win   S = Alt   D = Ctrl   F = Shift
Mão direita:   J = Shift K = Ctrl  L = Alt    ; = Win
```

Mnemônico: **"WACS"** do mínimo para o indicador, espelhado nas duas mãos.

> ⚠️ **Regra importante:** use o modificador da **mão oposta** à tecla.
> - `Ctrl+C` → segure **K** (Ctrl direito) e toque `C`
> - `Ctrl+L` → segure **D** (Ctrl esquerdo) e toque `L`
> - `Shift+A` (A maiúsculo) → segure **J** e toque `A`
>
> Na **mesma mão** o teclado entende que você está digitando, não fazendo atalho. Isso evita disparos acidentais.
> Se precisar mesmo usar a mesma mão, segure o modificador por um instante (~0,3 s) antes.
> Para Ctrl com uma mão só (com a outra no mouse), use o **Ctrl da borda esquerda**.

A configuração é a "timeless" (urob): se você está digitando rápido, ela **sempre** escolhe a letra.

### 4. Combos
Apertar **duas teclas vizinhas ao mesmo tempo** gera outra coisa.
Elas precisam ser apertadas juntas (em até 40 ms). Digitando normalmente, uma depois da outra, não disparam.

| Combo | Resultado |
|---|---|
| `Z` + `X` | ã |
| `,` + `.` | õ |
| `M` + `,` | ão |

Combos não funcionam no modo GAME.

### 5. Teclas mortas (US-Internacional)
No layout US-Internacional, `'` `"` `` ` `` `~` `^` **esperam a próxima tecla** para formar o acento:
- `'` + `e` = **é**
- `'` + `t` = **'t** (não existe acento, sai os dois)
- `'` + **Espaço** = **'** sozinho

Por isso existe a camada **SYM** com versões "literais" desses símbolos, que saem na hora (útil no terminal e em código).

---

## 🗺️ Visão geral: polegares e camadas

Os polegares fazem a maior parte do trabalho. O **Enter** e o **Espaço** ficaram no mesmo lugar do Sofle padrão.

```
       POLEGAR ESQUERDO                               POLEGAR DIREITO
 (ponta)                       (centro)        (centro)                       (ponta)
  Win    Alt    Tab     Esc     Enter           Espaço   Bksp    Del    AltGr  Recorte
                MOUSE   NUM     NAV             SYM      FUN     MÍDIA
               (tocar = tecla · segurar = camada)
```

| Camada | Segure | Use a mão | Para quê |
|---|---|---|---|
| **NAV** | Enter (polegar esq.) | direita | setas, Home/End, PgUp/PgDn, copiar/colar |
| **MOUSE** | Tab (polegar esq.) | direita | mover o cursor, clicar, rolar |
| **NUM** | Esc (polegar esq.) | direita | teclado numérico, IPs |
| **SYM** | Espaço (polegar dir.) | esquerda | símbolos de programação |
| **FUN** | Backspace (polegar dir.) | esquerda | F1–F12, Bluetooth, GAME/Colemak |
| **MÍDIA** | Del (polegar dir.) | esquerda | música, volume, brilho |
| **GAME** | liga/desliga (FUN + `Y`) | — | jogar sem home row mods |
| **COLEMAK** | liga/desliga (FUN + `U`) | — | testar o layout Colemak-DH |

---

## 🧩 Camadas em detalhe

Legenda dos diagramas:
- `▽` = transparente (usa o que estiver na camada de baixo, normalmente a base)
- `●` / `segure` = a tecla que você está segurando para ativar a camada
- `◉` = knobs (apertar)
- célula vazia = não faz nada
- Na base, a linha de baixo de uma tecla indica o que ela faz **quando segurada**

### 1. QWERTY · camada base

```
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  `   |  1   |  2   |  3   |  4   |  5   |          |  6   |  7   |  8   |  9   |  0   |  =   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|AltTab|  Q   |  W   |  E   |  R   |  T   |          |  Y   |  U   |  I   |  O   |  P   |  -   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
| Ctrl |  A   |  S   |  D   |  F   |  G   |          |  H   |  J   |  K   |  L   |  ;   |  '   |
|      | Win  | Alt  | Ctrl |Shift |      |          |      |Shift | Ctrl | Alt  | Win  |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ç   |  Z   |  X   |  C   |  V   |  B   |  ◉     ◉ |  N   |  M   |  ,   |  .   |  /   |CapsW |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
       +------+------+------+------+------+          +------+------+------+------+------+
       | Win  | Alt  | Tab  | Esc  |Enter |          |Espaço| Bksp | Del  |AltGr |Recort|
       |      |      |▸MOUSE| ▸NUM | ▸NAV |          | ▸SYM | ▸FUN |▸MÍDIA|      |      |
       +------+------+------+------+------+          +------+------+------+------+------+
```

**Bordas (dedo mínimo):** cada uma tem uma função única, sem duplicar nada:

| Posição | Tecla | Por quê |
|---|---|---|
| Esquerda, 2ª fileira | **Alt+Tab** | volta para a janela anterior com um toque |
| Esquerda, fileira do meio | **Ctrl** | Ctrl+C/V/Z com uma mão só, com a outra no mouse |
| Esquerda, embaixo | **ç** | tecla própria (com Shift = Ç) |
| Direita, fileira dos números | **=** | |
| Direita, 2ª fileira | **-** | hífen: e-mail, fazê-lo, `--opção` |
| Direita, fileira do meio | **'** | acento agudo / aspas |
| Direita, embaixo | **Caps Word** | MAIÚSCULAS até o fim da palavra |

**Pontas dos polegares:**
- **Win / Alt** (esquerda): para usar sozinhos (Menu Iniciar, menu Alt) e para jogos. Home row mods não servem para isso.
- **AltGr** (direita): o Alt direito do US-Internacional, que gera caracteres especiais (AltGr+`,` = ç, AltGr+`5` = €…).
- **Recorte** (direita): Win+Shift+S, a ferramenta de recorte de tela do Windows.

**Knobs (apertar):** esquerdo = mudo, direito = clique do meio do mouse.

### 2. NAV · setas e edição
**Segure Enter** (polegar esquerdo, o de dentro).

```
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |      |      |      |      |      |          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |      |      |      |      |      |          | PgUp | Home |  ↑   | End  | Ins  |PrtSc |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      | Win  | Alt  | Ctrl |Shift |      |          | PgDn |  ←   |  ↓   |  →   | Del  |CapsW |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |Desfaz|Recort|Copiar|Colar |Refaz |          |      |◂Palav|      |Palav▸|      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
       +------+------+------+------+------+          +------+------+------+------+------+
       |  ▽   |  ▽   |  ▽   |  ▽   |  ●   |          |Espaço| Bksp | Del  |  ▽   |  ▽   |
       |      |      |      |      |segure|          |      |      |      |      |      |
       +------+------+------+------+------+          +------+------+------+------+------+
```

- Setas no mesmo lugar do Sofle padrão (**I J K L** como um "T" invertido).
- A mão esquerda fica com **modificadores puros** (sem home row mod): segure Shift (`F`) para **selecionar**, Ctrl (`D`) para pular palavra etc.
- Fileira de baixo à esquerda: **Desfazer, Recortar, Copiar, Colar, Refazer** (Ctrl+Z/X/C/V/Y), nas mesmas letras do atalho.
- `M` / `.` = pular palavra para a esquerda ou direita.
- Knobs nesta camada: esquerdo **troca de aba** (Ctrl+Tab), direito **pula palavra**.

### 3. MOUSE · controlar o cursor
**Segure Tab** (polegar esquerdo, 3ª tecla de dentro para fora).

```
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |      |      |      |      |      |          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |      |      |      |      |      |          |      |Voltar|Mous↑ |Avanç |Rola↑ |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      | Win  | Alt  | Ctrl |Shift |Lento |          |      |Mous← |Mous↓ |Mous→ |Rola↓ |      |
|      |      |      |      |      |segure|          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |      |      |      |      |      |          |      |Rola← |      |Rola→ |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
       +------+------+------+------+------+          +------+------+------+------+------+
       |  ▽   |  ▽   |  ●   |  ▽   |  ▽   |          |Clique|Clique|Clique|  ▽   |  ▽   |
       |      |      |segure|      |      |          | esq  | dir  | meio |      |      |
       +------+------+------+------+------+          +------+------+------+------+------+
```

- **Mover:** `I J K L`, as mesmas posições das setas. O cursor **acelera** quanto mais tempo você segura.
- **Clicar:** polegar direito: 1ª tecla = esquerdo, 2ª = direito, 3ª = meio. Para **duplo clique**, toque duas vezes.
- **Arrastar:** segure o clique esquerdo e mova com `IJKL`.
- **Modo preciso:** segure também o `G`. O cursor fica **4x mais lento**, bom para acertar botões pequenos.
- **Rolar:** knob direito (vertical), knob esquerdo (horizontal), ou `P`/`;` e `M`/`.`.
- **Voltar/Avançar** do navegador: `U` / `O`.
- Shift/Ctrl+clique: segure o modificador na mão esquerda (`F`, `D`…) e clique com o polegar direito.

> Precisa ter pareado o Bluetooth **depois** de gravar este firmware (ver [Problemas comuns](#-problemas-comuns-e-soluções)).

### 4. NUM · teclado numérico
**Segure Esc** (polegar esquerdo, 2ª tecla de dentro para fora).

```
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |  *   |  7   |  8   |  9   |  -   | Bksp |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |  /   |  4   |  5   |  6   |  +   |  :   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |  =   |  1   |  2   |  3   |  .   |Enter |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
       +------+------+------+------+------+          +------+------+------+------+------+
       |  ▽   |  ▽   |  ▽   |  ●   |  ▽   |          |  0   |  .   |  ,   |  ▽   |  ▽   |
       |      |      |      |segure|      |          |      |      |      |      |      |
       +------+------+------+------+------+          +------+------+------+------+------+
```

- Igual a um teclado numérico: **7 8 9 / 4 5 6 / 1 2 3** na mão direita.
- **0** e **.** nos polegares direitos. Para digitar `192.168.0.1` você não tira as mãos do lugar.
- `:` na borda (portas e IPv6), `/` para máscara CIDR (`/24`), `-` e `+`.
- A mão esquerda **continua com as letras**: para **IPv6 e endereço MAC** (`a-f` + números) basta manter o Esc segurado.

### 5. SYM · símbolos
**Segure Espaço** (polegar direito, o de dentro).

```
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |      |      |      |      |      |          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |  `   |  ~   |  "   |  '   |  ?   |          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  _   |  !   |  @   |  #   |  $   |  %   |          |  ^   |  &   |  *   |  (   |  )   |  |   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  <   |  =   |  -   |  +   |  {   |  }   |          |  [   |  ]   |  ;   |  :   |  \   |  >   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
       +------+------+------+------+------+          +------+------+------+------+------+
       |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |  ●   |  ▽   |  ▽   |  ▽   |  ▽   |
       |      |      |      |      |      |          |segure|      |      |      |      |
       +------+------+------+------+------+          +------+------+------+------+------+
```

- Fileira do meio: `! @ # $ %` e `^ & * ( )`, **os mesmos lugares** da camada "lower" do Sofle padrão (e a ordem do Shift+número).
- Fileira de baixo: `= - + { }` e `[ ] ; : \`.
- Bordas: `_` `|` `<` `>`.
- Fileira de cima: `` ` ~ " ' `` **literais**, que saem na hora, sem esperar a próxima letra. São os que você quer no terminal: `~/`, `` `cmd` ``, `"texto"`.
- O `^` daqui também é literal.

### 6. FUN · F1–F12, Bluetooth e sistema
**Segure Backspace** (polegar direito, 2ª tecla de dentro para fora).

```
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|BT Clr| BT 0 | BT 1 | BT 2 | BT 3 | BT 4 |          |      |      |      |      |Reset | Boot |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |  F7  |  F8  |  F9  | F12  |      |          | GAME |Colemk|Studio| USB  |  BT  |      |
|      |      |      |      |      |      |          |on/off|on/off|      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |  F4  |  F5  |  F6  | F11  |      |          |      |Shift | Ctrl | Alt  | Win  |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |  F1  |  F2  |  F3  | F10  |      |          |PrtSc |ScrLk |Pause | Ins  | Caps |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
       +------+------+------+------+------+          +------+------+------+------+------+
       |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |  ▽   |  ●   |  ▽   |  ▽   |  ▽   |
       |      |      |      |      |      |          |      |segure|      |      |      |
       +------+------+------+------+------+          +------+------+------+------+------+
```

- **F1–F12 na mão esquerda**, arrumados como um teclado numérico (F1 F2 F3 embaixo, F10 F11 F12 na coluna do indicador).
- **Alt+F4:** segure **Backspace**, segure `L` (Alt nesta camada) e toque `A` (que aqui é o F4).
- **Bluetooth:** `1`–`5` = perfis 0–4 (um por computador/celular). `` ` `` = **BT Clr** (esquece o pareamento do perfil **atual**).
- **USB / BT:** escolhe para onde as teclas vão quando o cabo está conectado.
- **GAME on/off**, **Colemak on/off:** ligam e desligam essas camadas (o OLED mostra).
- **Studio:** libera o ZMK Studio para editar pelo navegador.
- **Reset** reinicia o teclado. **Boot** entra no modo de gravação (aparece o drive `NICENANO`).
- Mão direita: modificadores puros (para F-teclas com Ctrl/Alt/Shift).

### 7. MÍDIA
**Segure Del** (polegar direito, 3ª tecla de dentro para fora).

```
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |      |      |      |      |      |          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |      |Brilh-|Brilh+|      |      |          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |◂◂ Ant|Vol - |Vol + |Próx▸▸|      |          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|      |      | Mudo | Play | Stop |      |          |      |      |      |      |      |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
       +------+------+------+------+------+          +------+------+------+------+------+
       |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |  ▽   |  ▽   |  ●   |  ▽   |  ▽   |
       |      |      |      |      |      |          |      |      |segure|      |      |
       +------+------+------+------+------+          +------+------+------+------+------+
```

Anterior, volume −/+, próxima, mudo, play/pause, stop e brilho da tela.

### 8. GAME · modo jogo
**Liga e desliga:** segure **Backspace** e toque `Y`. O OLED mostra **GAME**.

```
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
| Esc  |  Q   |  W   |  E   |  R   |  T   |          |  Y   |  U   |  I   |  O   |  P   | Bksp |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
| Tab  |  A   |  S   |  D   |  F   |  G   |          |  H   |  J   |  K   |  L   |  ;   |  '   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|Shift |  Z   |  X   |  C   |  V   |  B   |          |  N   |  M   |  ,   |  .   |  /   |Shift |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
       +------+------+------+------+------+          +------+------+------+------+------+
       | Ctrl | Alt  | Esc  |Enter |Espaço|          |  ▽   | Bksp |  ▽   |  ▽   |  ▽   |
       |      |      |      |      |      |          |      | ▸FUN |      |      |      |
       +------+------+------+------+------+          +------+------+------+------+------+
```

- **Sem home row mods e sem combos:** segurar `A`, `S`, `D` em jogos funciona normalmente.
- **Esc, Tab, Shift e Backspace** voltam para as bordas, como num teclado comum.
- **Espaço no polegar esquerdo** (a mão direita está no mouse), além de Ctrl, Alt, Esc e Enter.
- O **Backspace** do polegar direito continua segurável (FUN), para você conseguir **sair** do modo GAME.

### 9. COLEMAK · layout alternativo
**Liga e desliga:** segure **Backspace** e toque `U`. O OLED mostra **COLEMAK**.

```
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ▽   |  Q   |  W   |  F   |  P   |  B   |          |  J   |  L   |  U   |  Y   |  ;   |  ▽   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ▽   |  A   |  R   |  S   |  T   |  G   |          |  M   |  N   |  E   |  I   |  O   |  ▽   |
|      | Win  | Alt  | Ctrl |Shift |      |          |      |Shift | Ctrl | Alt  | Win  |      |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
|  ▽   |  Z   |  X   |  C   |  D   |  V   |          |  K   |  H   |  ,   |  .   |  /   |  ▽   |
+------+------+------+------+------+------+          +------+------+------+------+------+------+
       +------+------+------+------+------+          +------+------+------+------+------+
       |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |          |  ▽   |  ▽   |  ▽   |  ▽   |  ▽   |
       +------+------+------+------+------+          +------+------+------+------+------+
```

- Colemak-DH: as letras mais usadas ficam na fileira do meio. Todo o resto (polegares, camadas, bordas) fica **igual**.
- Os home row mods continuam nas mesmas **posições** (A R S T / N E I O).
- Os combos são por **posição**: `ã` continua nas duas teclas de baixo à esquerda etc.
- Para treinar: [monkeytype.com](https://monkeytype.com) (escolha o layout colemak_dh) ou [keybr.com](https://www.keybr.com).
- Os atalhos Ctrl+C/V/X/Z mudam de lugar no Colemak, **mas** na camada **NAV** eles ficam fixos.

---

## 🇧🇷 Português: acentos, ç, ã e companhia

Configure o sistema operacional em **US-Internacional**:
- **Windows:** Configurações → Hora e idioma → Idioma → Teclado: "Estados Unidos-Internacional"
- **Linux:** "English (US, intl., with dead keys)"

| Para escrever | Faça | Observação |
|---|---|---|
| á é í ó ú | `'` + vogal | |
| Á É … | `'` + Shift + vogal | |
| â ê ô | `^` (Shift+`6`) + vogal | Shift pelo `F` (mão oposta ao 6) |
| à | `` ` `` + `a` | `` ` `` fica no canto superior esquerdo |
| ã | combo `Z`+`X` | ou `~` (Shift+`` ` ``, usando o `J`) + `a` |
| õ | combo `,`+`.` | |
| ão | combo `M`+`,` | |
| ç / Ç | tecla `ç` (canto inferior esquerdo) / + Shift | também AltGr + `,` |
| ü | `"` (Shift+`'`) + `u` | raro |
| ' sozinho | `'` + Espaço, ou SYM + `R` | |
| " sozinho | `"` + Espaço, ou SYM + `E` | |
| ~ sozinho | SYM + `W` | ótimo para `~/` |
| ` sozinho | SYM + `Q` | |
| ^ sozinho | SYM + `H` | |

**Maiúsculas acentuadas com combos:** segure Shift (`F` ou `J`) e faça o combo: `Shift` + `Z`+`X` = **Ã**.
Com o **Caps Word** ligado, `AÇÃO` sai inteiro em maiúsculas.

---

## 🎛️ Knobs

| Camada | Knob esquerdo (girar) | Knob direito (girar) |
|---|---|---|
| Base / outras | **Volume** −/+ | **Rolagem** vertical |
| NAV (segurando Enter) | **Trocar aba** (Ctrl+Tab / Ctrl+Shift+Tab) | **Pular palavra** |
| MOUSE (segurando Tab) | **Rolagem horizontal** | **Rolagem vertical** |

| Apertar | Ação |
|---|---|
| Knob esquerdo | Mudo |
| Knob direito | Clique do meio (abrir link em nova aba, fechar aba) |

---

## 🖥️ OLED

Só no **lado esquerdo** (o direito quebrou e está desativado no firmware, o que também economiza bateria).
Mostra:
- **Camada ativa** (QWERTY, NAV, GAME, COLEMAK…)
- **Bateria**
- **Perfil Bluetooth** em uso / USB

A tela apaga junto com o teclado quando ele entra em repouso.

---

## 📶 Bluetooth e USB

- **5 perfis** (0 a 4): cada um pode ficar pareado com um aparelho diferente.
- **Trocar de aparelho:** segure **Backspace** + `1`…`5`.
- **Parear um aparelho novo:** escolha um perfil livre e procure "Sofle" no Bluetooth do aparelho.
- **Perfil com problema:** segure **Backspace** + `` ` `` (BT Clr) para esquecer o pareamento **desse perfil**. Depois remova o teclado do Bluetooth do computador e pareie de novo.
- **USB e BT ao mesmo tempo:** com o cabo conectado, as teclas vão para o USB. Para forçar o Bluetooth: **Backspace** + `O` (USB) / `P` (BT).
- **As duas metades** se conectam sozinhas. O lado **esquerdo** é o principal e fala com o computador. O direito fala só com o esquerdo.
- **Repouso:** depois de **30 min** sem uso o teclado dorme. Aperte qualquer tecla para acordar (pode levar 1–2 s para reconectar).

---

## 🔥 Como gravar o firmware

### Onde pegar o firmware
1. A cada alteração enviada ao GitHub, o **GitHub Actions** compila sozinho (~3 a 5 min).
2. Vá em **Actions**, abra o build mais recente com ✅ e baixe **firmware.zip** em "Artifacts".
3. Dentro do zip:
   - `sofle_left.uf2`: lado **esquerdo**
   - `sofle_right.uf2`: lado **direito**
   - `settings_reset-…uf2`: **apaga** pareamentos e configurações salvas

### Gravar (cada metade, uma de cada vez)
1. Conecte a metade no computador pelo **USB**.
2. Aperte o **botão de reset 2 vezes rápido** (ou FUN + `=`, o Boot).
3. Aparece um drive chamado **NICENANO**.
4. **Arraste** o `.uf2` correspondente para esse drive.
5. O drive some sozinho: a gravação terminou.

### Quando gravar o `settings_reset` antes?
Grave o `settings_reset` nas **duas** metades e, em seguida, o firmware normal, quando:
- for a **primeira vez** com este firmware (veio de outra configuração);
- as metades **não se conectam** entre si;
- o Bluetooth está **bagunçado**.

Depois do reset: ligue as **duas metades juntas** para se encontrarem e **pareie de novo** no computador (remova o "Sofle" antigo antes).

### Alterações do dia a dia
Mudou só o keymap? Basta gravar `sofle_left.uf2` e `sofle_right.uf2`. Não precisa do reset.
Se a mudança for **só** em teclas, gravar apenas o lado **esquerdo** já resolve, porque o keymap fica no lado principal.

---

## ✏️ Como alterar o layout

Existem dois caminhos.

### Caminho A: editar o arquivo (recomendado)
1. No GitHub, abra **`config/sofle.keymap`** e clique no lápis ✏️.
2. Altere, clique em **Commit changes**.
3. Espere o Actions compilar e grave (ver acima).

**Como ler o keymap:**

| Escrito no arquivo | Significa |
|---|---|
| `&kp A` | aperta a tecla A |
| `&kp LC(C)` | Ctrl+C (`LC`=Ctrl, `LS`=Shift, `LA`=Alt, `LG`=Win, `RA`=AltGr) |
| `&hml LCTRL D` | tocar = D, segurar = Ctrl (home row mod mão esquerda; `&hmr` = mão direita) |
| `&thl NAV RET` | tocar = Enter, segurar = camada NAV (polegares) |
| `&mo SYM` | enquanto segurar, ativa a camada SYM |
| `&tog GAME` | liga/desliga a camada GAME |
| `&trans` | transparente: usa a camada de baixo |
| `&none` | não faz nada |
| `&mmv MOVE_UP` | move o mouse para cima |
| `&mkp LCLK` | clique esquerdo |
| `&bt BT_SEL 0` | perfil Bluetooth 0 |
| `&caps_word` | Caps Word |

Lista de todas as teclas: <https://zmk.dev/docs/keymaps/list-of-keycodes>

**Posição de cada tecla** (usada nos combos e no keymap):
```
 0  1  2  3  4  5                     6  7  8  9 10 11
12 13 14 15 16 17                    18 19 20 21 22 23
24 25 26 27 28 29                    30 31 32 33 34 35
36 37 38 39 40 41 (42)          (43) 44 45 46 47 48 49
      50 51 52 53 54              55 56 57 58 59
42 = apertar knob esquerdo · 43 = apertar knob direito
```

**Exemplo: criar um combo** (`J`+`K` = Esc), dentro de `combos { … }`:
```dts
combo_esc {
    timeout-ms = <40>;
    key-positions = <31 32>;
    bindings = <&kp ESC>;
    layers = <QWERTY COLEMAK>;
};
```

### Caminho B: ZMK Studio (pelo navegador, sem compilar)
1. Conecte o **lado esquerdo** por **USB**.
2. Abra <https://zmk.studio> (Chrome/Edge) ou o app em <https://zmk.studio/download>.
3. No teclado: segure **Backspace** + `I` (**Studio**) para desbloquear.
4. Troque as teclas e clique em salvar.

> ⚠️ **Atenção:** depois de salvar algo pelo Studio, **alterações no arquivo `.keymap` são ignoradas**, até você clicar em **"Restore Stock Settings"** no Studio.
> Use o Studio para **testar**. Quando gostar, passe a mudança para o arquivo e dê "Restore Stock Settings".
> O Studio **não** edita combos, macros, knobs nem tempos. Esses são só pelo arquivo.

### Atualizar o mapa visual
O SVG em `keymap-drawer/` é gerado com o [keymap-drawer](https://github.com/caksoylar/keymap-drawer):
```bash
pip install keymap-drawer
keymap -c keymap-drawer/config.yaml parse -z config/sofle.keymap > keymap-drawer/sofle.yaml
keymap -c keymap-drawer/config.yaml draw keymap-drawer/sofle.yaml > keymap-drawer/sofle.svg
```

---

## 🎚️ Ajustes finos (tempos e velocidades)

Tudo em **`config/sofle.keymap`**:

| Problema | O que mudar | Onde | Valor atual |
|---|---|---|---|
| Sai Ctrl/Shift/Alt **sem querer** ao digitar | aumentar `require-prior-idle-ms` | `hml` e `hmr` | 150 |
| Sai **letra** quando eu queria o modificador | diminuir `tapping-term-ms` | `hml` e `hmr` | 280 |
| Camada do polegar (NAV, SYM…) ativa **sem querer** | aumentar `tapping-term-ms` | `thl` | 200 |
| Camada do polegar **demora** a ativar | diminuir `tapping-term-ms` | `thl` | 200 |
| **Repetir** Backspace/Espaço segurando não funciona | aumentar `quick-tap-ms` | `thl` | 175 |
| Combos (ã, õ, ão) disparando **sem querer** | diminuir `timeout-ms` | cada combo | 40 |
| Combos **difíceis** de acertar | aumentar `timeout-ms` | cada combo | 40 |
| Modo preciso do mouse muito lento ou rápido | mudar o divisor em `&zip_xy_scaler 1 4` | topo do arquivo | 1/4 |
| Rolagem do knob fraca ou forte | mudar `tap-ms` | `enc_scroll_v` / `enc_scroll_h` | 30 |
| Teclado dormindo cedo ou tarde | `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT` (ms) | `config/sofle.conf` | 1800000 (30 min) |

Faça **uma mudança por vez** e use uns dias antes de mudar de novo.

---

## 🛠️ Problemas comuns e soluções

| Sintoma | Causa provável | Solução |
|---|---|---|
| **Mouse pelo teclado não funciona** | o computador guardou o "formato" antigo do teclado | Remova o Sofle do Bluetooth do computador e pareie de novo |
| **Lado direito não digita** | as metades não estão conectadas | Ligue as duas. Se não resolver: `settings_reset` nas duas + regravar |
| **Teclado não aparece no Bluetooth** | perfil ocupado/bagunçado | Backspace + outro número (perfil livre), ou Backspace + `` ` `` (BT Clr) |
| **Teclas estranhas / tudo errado** | preso no **GAME** ou **COLEMAK** | Olhe o OLED. Backspace + `Y` (GAME) ou `U` (Colemak) para desligar |
| **Uma letra vira atalho** (ex.: sai Ctrl+S) | home row mod disparou | Digite sem "descansar" o dedo na tecla. Se acontecer sempre, veja [Ajustes finos](#-ajustes-finos-tempos-e-velocidades) |
| **Atalho com a mesma mão não sai** | proteção dos home row mods | Use o modificador da **outra mão**, o **Ctrl da borda**, ou segure o mod ~0,3 s antes |
| **Aspas/acento "somem"** ou saem junto com a letra | tecla morta do US-Internacional | Aperte **Espaço** depois, ou use os literais da camada **SYM** |
| **Sai ć em vez de ç** (Linux) | `'`+`c` no Linux | Use a tecla `ç` (ela usa AltGr+`,`) |
| **Alterei o keymap e nada mudou** | ZMK Studio sobrescrevendo | No Studio: "Restore Stock Settings" |
| **Build do Actions falhou ❌** | erro de digitação no keymap | Abra o build com erro e veja a mensagem (normalmente aponta a linha). Confira `<` `>` e `;` |
| **Drive NICENANO não aparece** | não entrou no modo de gravação | Aperte o reset **2x rápido**; troque o cabo (alguns só carregam) |
| **Bateria acabando rápido** | — | O lado direito não tem tela. No esquerdo, o OLED gasta. Confira se ele está dormindo após 30 min |

---

## 🌱 Dicas de adaptação

1. **Os primeiros 3 dias são os piores.** Vai parecer lento. É normal.
2. **Não volte para a borda.** Esc e Backspace agora são nos polegares. Insista: em ~10 dias vira hábito.
3. **Home row mods:** digite com toques **leves e rápidos**. Quem "descansa" o dedo na tecla dispara modificadores.
4. **Lembre a regra:** modificador da **mão oposta** à tecla.
5. **Uma camada por vez:** primeira semana NAV (setas), depois SYM, depois MOUSE.
6. **Imprima o mapa** (`keymap-drawer/sofle.svg`) e deixe perto do monitor.
7. **Ajuste com calma:** anote o que incomoda por uma semana e ajuste tudo junto.
8. **Colemak, só quando o resto estiver natural.** Treine 15 min por dia no monkeytype antes de ligar no dia a dia.

---

## 📁 Estrutura do repositório

```
.
├── build.yaml                 # o que o GitHub compila (esquerdo c/ OLED+Studio, direito, reset)
├── config/
│   ├── sofle.keymap           # ⭐ O LAYOUT: camadas, combos, macros, knobs, tempos
│   ├── sofle.conf             # configurações: knobs, mouse, sono, bateria, alcance BT
│   └── west.yml               # versão do ZMK usada (v0.3)
├── keymap-drawer/
│   ├── sofle.svg              # mapa visual das camadas
│   ├── sofle.yaml             # dados do mapa (gerado)
│   └── config.yaml            # nomes amigáveis usados no mapa
└── .github/workflows/build.yml  # compila automaticamente a cada alteração
```

**Detalhes técnicos:**
- ZMK **v0.3** (fixado, para não quebrar com atualizações). Para atualizar, mude `revision` em `config/west.yml` e o `@v0.3` em `.github/workflows/build.yml`.
- Lado **esquerdo** = central: OLED (`CONFIG_ZMK_DISPLAY`) + ZMK Studio (`studio-rpc-usb-uart`), configurados no `build.yaml`.
- Lado **direito** = periférico, sem OLED.
- Mouse: `CONFIG_ZMK_POINTING=y`. Bateria do lado direito repassada ao computador (`BATTERY_LEVEL_PROXY`).
