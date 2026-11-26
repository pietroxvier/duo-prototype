# CairoShell / Duo UI — Design Language (reconstruído do export Unity)

Fonte de verdade: `C:\Fortz\recover\assets\project\ExportedProject\Assets`.
Nada aqui foi inventado. Onde o dado não existe no export, está marcado **não determinado**.

> **Nota técnica importante:** este export (AssetRipper-style) preservou a hierarquia de
> GameObjects e os `RectTransform` (âncoras, tamanhos, posições), mas **removeu os campos
> serializados dos componentes** `UnityEngine.UI.Image` e `TextMeshProUGUI` (m_Color, m_Sprite,
> m_FontAsset, m_text ficaram vazios). Portanto **cores de tint e atribuição de fonte por
> elemento não são recuperáveis do YAML**. A paleta abaixo foi extraída de **pixels reais dos
> PNGs** e de **nomes de sprite com hex** (ex.: `back alert (EB7F00)`), que são dados reais do
> export. A fonte foi inferida pelos **arquivos de fonte enviados + TMP SDF assets presentes**.

---

## 1. Fontes

### Arquivos enviados (`Assets\Font\` e `Assets\Resources\fonts\`)
| Arquivo | GUID (meta) | Tipo |
|---|---|---|
| LilitaOne-Regular.ttf | `92d3b024358250f428c2ecf192ba8f79` | display arredondada "cartoon" |
| LilitaOne Russian.ttf | `ea88de608bf55944c8c03047108f5b20` | variante cirílica |
| Orbitron Black/Bold/Medium/Light.otf | `848d0c9a…` / `03da9f1c…` / `0b10db2e…` | techy (HUD/números) |
| jost-semibold.ttf | `522444e471a4dbc44abdb172972cfc6e` | sans geométrica (corpo/UI) |
| AdventPro-Regular.ttf | `a27ad132d1532f44ea6f48b62ffcdab3` | sans condensada |
| FRESHMAN.ttf (Resources\fonts) | `113b60357a8d45040aaf5643c4819379` | display |
| Arial Bold.ttf / LiberationSans.ttf | `58ddb846…` / `69046468…` | fallback |

### TMP Font Assets realmente gerados (evidência de uso)
- `MonoBehaviour\LilitaOne-Regular Outline_Extended ASCII_120 SDF.asset` (GUID `1d8ca83e…`)
  → **fonte de TÍTULO/display**, com contorno (Outline). É o asset SDF mais "arrumado" do projeto.
- `Resources\jost-semibold SDF Atlas.png` (+ material) → **fonte de CORPO/UI**.
- `MonoBehaviour\LiberationSans SDF.asset` / `Arial SDF.asset` → fallback padrão do TMP.

### Escolha para o protótipo
- **Título / botões / destaques:** `LilitaOne-Regular` (display, com contorno escuro). Arquivo local sugerido: `LilitaOne-Regular.ttf`.
- **Corpo / labels / nicknames:** `jost-semibold` (UI limpa). Arquivo: `jost-semibold.ttf`.
- **Números/HUD (opcional):** `Orbitron` (Bold/Medium).

> **Atribuição exata por elemento (qual Text usa qual SDF): NÃO DETERMINADO** — os componentes
> `TextMeshProUGUI` foram exportados sem campos (shells vazios) e os `.cs` são stubs. A dupla
> LilitaOne (título) + jost-semibold (corpo) é a inferência mais forte pelos assets SDF presentes.

---

## 2. Paleta (HEX) — extraída de pixels reais dos PNGs + nomes de sprite

| Papel | HEX | Origem (real) |
|---|---|---|
| Fundo do lobby | `#AAB9EF` (lavanda/azul claro) | `Texture2D\Background.png` (pixel dominante) |
| Painel (navy) | `#112A5B` | `Frame_BasicFrame_Square02.png` |
| Fundo de linha (row) | `#002B55` (alt `#003265`) | `Frame_ListFrame06.png` |
| Linha clara (alt) | `#FFFFFF` / `#BFF2F2` | `Frame_ListFrame02_s.png` |
| Texto primário (sobre escuro) | `#FFFFFF` | sprites de ícone/texto brancos |
| Texto secundário | `#BFF2F2` / `#9EAFEF` | tons claros do atlas/row |
| Texto sobre botão claro | `#0D0C11` (quase preto) | contorno/sombra dos botões |
| **CTA primário (verde)** | `#50D500` (sombra `#0D0C11`, tom escuro `#017E50`) | `Btn_MainButton_Green.png` |
| **CTA secundário (roxo)** | `#B833E4` (escuro `#5E1CA9`) | `Btn_MainButton_Purple.png` |
| Laranja de destaque | `#EB7F00` | sprite `back alert (EB7F00)` |
| Ouro/amarelo | `#FFD60A` / `#FFC609` / `#FFB508` | `icon player mark.png`, sprite `border (80op_ FFD60A)` |
| Azul de acento | `#1DB1FF` / `#21A5E7` | `Frame_ListFrame07_s.png`, `arrow_down.png` |
| Vermelho (badge/erro) | `#E5240A` / `#C60A0B` | `Icon_ImageIcon_Badge_Best.png` |
| Preto translúcido (overlay) | `#000000` @40% | sprite `back button (black_ 40op)` |
| Cinza escuro | `#2C2C2C` | sprite `back choose mode random mode 2C2C2C` |

**Cores de estado** (deduzidas dos nomes de prefab/anim; valores exatos não determináveis):
- Normal = verde `#50D500`; Hover/Highlight = verde mais claro; Pressed = `#017E50`;
  Disabled/Inactive = cinza (`GreyButton`/`InactiveButton`); Online = verde, Offline = cinza,
  Playing = destaque (status view `ChatUserStatusViewObjectMiddle`).

---

## 3. Sprites copiados → `C:\Fortz\recover\duo_ui_prototype\web\assets\`

| Arquivo local | Origem no export |
|---|---|
| `panel_bg.png` | `Texture2D\Frame_BasicFrame_Square02.png` (painel navy 9-slice 44×44) |
| `row_bg.png` | `Texture2D\Frame_ListFrame06.png` (linha navy 128×93) |
| `row_bg_light.png` | `Texture2D\Frame_ListFrame02_s.png` (linha clara 64×64) |
| `btn_primary.png` | `Texture2D\Btn_MainButton_Green.png` (verde 9-slice 55×145) |
| `btn_secondary.png` | `Texture2D\Btn_MainButton_Purple.png` (roxo 9-slice 55×145) |
| `btn_icon.png` | `Texture2D\Btn_OtherButton_Square08.png` (quadrado 42×42) |
| `arrow_back.png` | `Texture2D\icon_back_triangle_left.png` (triângulo branco 47×64) |
| `avatar_placeholder.png` | `Texture2D\icon player mark.png` (ouro 64×64) |
| `badge.png` | `Texture2D\Icon_ImageIcon_Badge_Best.png` (vermelho 101×108) |
| `bg_lobby.png` | `Texture2D\Background.png` (fundo lavanda 1024×512) |
| `icon_add_friend.png` | recorte do atlas `Texture2D\sactx-0-1024x1024-Crunch-UI Sprite Atlas-04f15c23.png`, sprite `icon plus add group` (rect 560,750,72,72) |
| `icon_friends.png` | recorte do mesmo atlas, sprite `icon friends` (rect 395,387,104,88) |
| `icon_add_to_group.png` | recorte do mesmo atlas, sprite `icon add to group` (rect 702,911,49,48) |

13 PNGs. (Crops do atlas: coordenada Y do Unity = bottom-left → convertida para top-left.)

---

## 4. Métricas de layout (reais, dos `RectTransform`)

**Canvas / referência:** `CanvasScaler` existe mas `m_ReferenceResolution`/`m_UiScaleMode`
foram removidos → **resolução de referência NÃO DETERMINADA**. (UI do jogo é landscape, 19:9-ish;
os tamanhos abaixo são em unidades de canvas.)

**Lobby (`Resources\ui\windows\WindowLobby.prefab`):**
- `BattleButton` (botão Play principal): **648×196**, âncora `(0,0)` bottom-left, pos `(0,0)`.
- `PlayGamesbutton`: 96×96, âncora top-right `(1,1)`, pos `(-370, -114)`.
- Elementos de status do jogador: `PlayerLevel`/`PlayerName`/`PlayerId` (50×54, 0×76).

**Lista de amigos (`Resources\ui\windows\WindowFriends.prefab`, `Template_Friend`):**
- Linha (row): **1068×116**, âncora top-center `(0.5,1)`, pivot `(0.5,1)`, pos `(0,-18)`.
- Área do nickname (`Label_Nickname`): ~**480×71**.
- Contêiner de botões (`Buttons` / `Add_To_Group` + `Info_Button`): **494×90**.
- Ícone de status: 30×30; avatar/level: 50×54 (variações 50×50 / 90×90 no HUD).
- `Add_To_Group` e `Info_Button` têm `ButtonBackground` + `Text` + `Icon` (botão com rótulo+ícone).

---

## 5. Princípios do estilo (5)

1. **Painéis navy escuros, cantos arredondados** — fundo `#112A5B`/`#002B55` com molduras 9-slice
   (`Frame_BasicFrame_*`, `Frame_ListFrame*`). Nada de fundo branco chapado.
2. **CTA verde vibrante com contorno escuro** — botões principais `#50D500` com borda/sombra
   `#0D0C11` (estilo "cartoon/console"). Secundários em roxo `#B833E4`.
3. **Tipografia display arredondada (LilitaOne) para títulos/botões + sans limpa (jost) para corpo**;
   títulos com **contorno (Outline SDF)** para legibilidade sobre fundos claros.
4. **Acentos quentes para urgência/estado** — laranja `#EB7F00`, ouro `#FFD60A`, vermelho `#E5240A`
   (badges, alertas, "add to group"). Azul `#1DB1FF` para info/links.
5. **Ícones brancos sobre superfícies escuras** (friends, add, party chat são silhuetas brancas),
   sombras sutis e overlays pretos translúcidos (`black 40op`) para profundidade; micro-animações de
   escala em botões (`ButtonScale`, `Pressed`/`Highlighted`).