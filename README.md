# OffsetKey ZMK firmware

[English](#english) · [简体中文](#zh-cn) · [日本語](#ja) · [Deutsch](#de) · [Français](#fr) · [Español](#es) · [Português (Brasil)](#pt-br) · [한국어](#ko) · [Italiano](#it) · [Русский](#ru) · [Polski](#pl)

## English

OffsetKey is a split QWERTY keyboard. This ZMK configuration targets the Eyelash Nano controller on both halves. The right half connects to the host over USB or Bluetooth. The stock configuration supports a right-side PMW3610 trackball, a left-side volume encoder, and RGB underglow.

[Default keymap](#default-keymap) · [Four-layer diagram](#keymap-diagram) · [Firmware and editors](#firmware-and-editors)

## Default keymap

The stock keymap has four layers. Key names in the quick-start table refer to their positions on the QWERTY base layer. Hold a layer key while using the other key, then release it to return to the base layer.

[Layer 0](#layer-0) · [Layer 1](#layer-1) · [Layer 2](#layer-2) · [Layer 3](#layer-3) · [Diagram](#keymap-diagram)

### Quick start

| To do this | Press or hold |
| --- | --- |
| Use `F1`–`F12` | Hold the left `layer1` key and tap a top-row key from `1` through `=`. |
| Type `1`–`6` with the right hand | Hold `layer1`. Tap `J`, `K` or `L` for `1`, `2` or `3`, and `U`, `I` or `O` for `4`, `5` or `6`. |
| Choose USB or Bluetooth output | Hold the right `layer2` key and tap `Y` for USB or `U` for Bluetooth. |
| Select a Bluetooth profile | Hold `layer2` and tap `N`, `M`, `,`, `.` or `/` for profiles 1–5 respectively. |
| Scroll with the trackball | Hold `layer2` and move the right trackball. |
| Adjust volume | Turn the left encoder clockwise to raise the volume or counterclockwise to lower it. |

### Layer 0

The base layer is active at power-on. It provides QWERTY typing, a number row, arrow keys, mouse buttons and RGB on/off keys. The right trackball moves the pointer.

### Layer 1

Hold the bottom-row key on the left between `Left Alt` and `Space`. This layer provides `F1`–`F12`, navigation keys including `Home`, `End`, `Page Up` and `Page Down`, and a right-hand cluster for digits `1`–`6`.

### Layer 2

Hold the bottom-row key on the right between `Right Alt` and `Right Ctrl`. This layer provides `F1`–`F12`, USB/Bluetooth output selection, five Bluetooth profiles, RGB controls, and trackball scrolling.

### Layer 3

All key positions are transparent by default. To use this layer, assign its keys and set a layer activation key on another layer in your keymap editor.

### Keymap diagram

The four panels show `layer0` through `layer3` in order. A center label shows the key action, and a small symbol above it shows the shifted character where applicable. A two-way arrow means the key falls through to the next active lower layer. A circled minus means the key is disabled. Highlighted keys on a layer indicate which key to hold, and the blue callout marks the bootloader combo.

**Diagram correction** · On `layer0`, the key immediately to the right of `;` is `'`, or `"` with Shift on US QWERTY. The SVG labels that position `.`.

[![OffsetKey default keymap showing layers 0–3, including the QWERTY base layer and both layer keys](keymap-drawer/offsetkey.svg)](keymap-drawer/offsetkey.svg)

[Open the full-size SVG](keymap-drawer/offsetkey.svg) · [View the source keymap](config/offsetkey.keymap)

### Combos

Press the physical `Esc` and `-` keys together to put the right controller into its bootloader. This combo works from any layer.

### Macros

The stock keymap ships without any preassigned macros.

## Firmware and editors

1. Open [Build ZMK firmware for main][firmware], choose a successful run, and download its `firmware` artifact.
2. Flash `offsetkey_left` onto the left half and `offsetkey_right` onto the right half. The `settings_reset` build clears stored settings and is used to recover split pairing. For a reset, apply it to both halves before reflashing the matching left and right firmware.
3. To edit the keymap, connect the **right half** with a USB data cable and open [DYA Studio][dya] or [ZMK Studio][zmk]. If the keyboard is also connected over Bluetooth, hold `layer2` and tap `Y` to select USB output.

[DYA Studio desktop downloads for Windows and Apple Silicon macOS][dya-desktop] · [ZMK split pairing recovery guide][reset-guide]

<a name="zh-cn"></a>

## 简体中文

OffsetKey 是一款分体 QWERTY 键盘。本仓库提供左右两半 Eyelash Nano 主控的 ZMK 固件，右半边作为主手，通过 USB 或蓝牙连接电脑。默认配置支持右侧 PMW3610 轨迹球、左侧音量旋钮和 RGB 底灯。改键时，用 USB 数据线连接右半边，再打开 [DYA Studio][dya] 或 [ZMK Studio][zmk]。

默认有 4 层。**第 0 层**是 QWERTY 基础层。按住左半边底排 `左 Alt` 与 `空格` 之间的键进入**第 1 层**，可使用 F1–F12、导航键和右手数字键。按住右半边底排 `右 Alt` 与 `右 Ctrl` 之间的键进入**第 2 层**，可切换 USB 或蓝牙输出、选择 5 个蓝牙配置、调整 RGB，并用右侧轨迹球滚动。**第 3 层**默认全部透传，可以自行分配按键与切层键。

图中第 0 层分号 `;` 右边的键标成了 `.`。在美式 QWERTY 下，这个位置轻按输出 `'`，配合 Shift 输出 `"`。

[默认键位图（4 层）](#keymap-diagram) · [下载 main 固件][firmware] · [DYA Studio 桌面版][dya-desktop]

<a name="ja"></a>

## 日本語

OffsetKey は分割型の QWERTY キーボードです。このリポジトリでは、左右の Eyelash Nano 用の ZMK ファームウェアを提供します。右側が親機で、USB または Bluetooth でホストに接続します。右側の PMW3610 トラックボール、左側の音量ノブ、RGB アンダーグローに対応しています。キー配置を編集するときは、右側を USB データケーブルで接続し、[DYA Studio][dya] または [ZMK Studio][zmk] を開いてください。

標準のキー配置は 4 レイヤーです。**レイヤー 0** は QWERTY です。左側の下段にある `左 Alt` と `Space` の間のキーを押しながら、**レイヤー 1** の F1–F12、ナビゲーションキー、右手側の数字キーを使えます。右側の下段にある `右 Alt` と `右 Ctrl` の間のキーを押している間は、**レイヤー 2** の USB／Bluetooth 出力、5 つの Bluetooth プロファイル、RGB 操作、トラックボールでのスクロールが使えます。**レイヤー 3** は全キーが透過で、キー割り当てと切り替えキーを追加して使えます。

[4 レイヤーのキー配置図](#keymap-diagram) · [main のファームウェア][firmware] · [DYA Studio デスクトップ版][dya-desktop]

<a name="de"></a>

## Deutsch

OffsetKey ist eine geteilte QWERTY-Tastatur. Diese ZMK-Konfiguration ist für Eyelash-Nano-Controller auf beiden Hälften ausgelegt. Die rechte Hälfte ist die Zentrale und verbindet sich per USB oder Bluetooth mit dem Computer. Die Standardkonfiguration unterstützt rechts einen PMW3610-Trackball, links einen Lautstärkeregler und eine RGB-Unterbodenbeleuchtung. Schließe zum Bearbeiten die rechte Hälfte per USB-Datenkabel an und öffne [DYA Studio][dya] oder [ZMK Studio][zmk].

Die Standardbelegung hat vier Ebenen. **Ebene 0** ist QWERTY. Halte unten links die Taste zwischen `linker Alt-Taste` und `Leertaste` für **Ebene 1** mit F1–F12, Navigationstasten und Ziffern für die rechte Hand. Halte unten rechts die Taste zwischen `rechter Alt-Taste` und `rechter Strg-Taste` für **Ebene 2**. Dort findest du die USB- und Bluetooth-Auswahl, fünf Bluetooth-Profile, RGB-Steuerung und Scrollen per Trackball. **Ebene 3** ist vollständig transparent. Du kannst eigene Tasten und eine Ebenentaste zuweisen.

[Tastaturbelegung für alle vier Ebenen](#keymap-diagram) · [Firmware für main][firmware] · [DYA Studio für den Desktop][dya-desktop]

<a name="fr"></a>

## Français

OffsetKey est un clavier QWERTY scindé. Cette configuration ZMK utilise un contrôleur Eyelash Nano sur chaque moitié. La moitié droite sert de centrale et se connecte à l’ordinateur en USB ou en Bluetooth. La configuration prend en charge le trackball PMW3610 à droite, la molette de volume à gauche et l’éclairage RGB sous le clavier. Pour modifier le clavier, branchez la moitié droite avec un câble USB de données et ouvrez [DYA Studio][dya] ou [ZMK Studio][zmk].

La disposition par défaut compte quatre couches. La **couche 0** est la base QWERTY. Maintenez la touche en bas à gauche, entre `Alt gauche` et `Espace`, pour utiliser la **couche 1** avec F1–F12, la navigation et des chiffres à droite. Maintenez la touche en bas à droite, entre `Alt droit` et `Ctrl droit`, pour utiliser la **couche 2** et accéder aux sorties USB et Bluetooth, à cinq profils Bluetooth, aux commandes RGB et au défilement avec le trackball. La **couche 3** est entièrement transparente et peut être personnalisée en lui attribuant des touches et une touche d’activation.

[Schéma des quatre couches](#keymap-diagram) · [Firmware de la branche main][firmware] · [DYA Studio pour ordinateur][dya-desktop]

<a name="es"></a>

## Español

OffsetKey es un teclado dividido con disposición QWERTY. Esta configuración de ZMK utiliza controladores Eyelash Nano en ambas mitades. La mitad derecha actúa como unidad central y se conecta al ordenador mediante USB o Bluetooth. La configuración admite una bola de seguimiento PMW3610 a la derecha, una rueda de volumen a la izquierda e iluminación RGB inferior. Para cambiar la asignación de teclas, conecta la mitad derecha con un cable USB de datos y abre [DYA Studio][dya] o [ZMK Studio][zmk].

La distribución predeterminada tiene cuatro capas. La **capa 0** es QWERTY. Mantén pulsada la tecla de la fila inferior izquierda entre `Alt izquierdo` y `Espacio` para acceder a la **capa 1**, con F1–F12, teclas de navegación y números para la mano derecha. Mantén pulsada la tecla de la fila inferior derecha entre `Alt derecho` y `Ctrl derecho` para acceder a la **capa 2**, con selección de salida USB o Bluetooth, cinco perfiles Bluetooth, controles RGB y desplazamiento con la bola. La **capa 3** es transparente y admite asignaciones propias y una tecla de activación personalizada.

[Diagrama de las cuatro capas](#keymap-diagram) · [Firmware de main][firmware] · [DYA Studio para escritorio][dya-desktop]

<a name="pt-br"></a>

## Português (Brasil)

O OffsetKey é um teclado dividido com layout QWERTY. Esta configuração do ZMK usa controladores Eyelash Nano nos dois lados. O lado direito é a unidade central e se conecta ao computador via USB ou Bluetooth. A configuração inclui suporte ao trackball PMW3610 à direita, ao botão giratório de volume à esquerda e à iluminação RGB inferior. Para remapear as teclas, conecte o lado direito com um cabo USB de dados e abra o [DYA Studio][dya] ou o [ZMK Studio][zmk].

O mapa padrão tem quatro camadas. A **camada 0** é QWERTY. Segure a tecla da fileira inferior esquerda entre `Alt esquerdo` e `Espaço` para usar a **camada 1**, com F1–F12, navegação e teclas numéricas à direita. Segure a tecla da fileira inferior direita entre `Alt direito` e `Ctrl direito` para usar a **camada 2**, com seleção de saída USB ou Bluetooth, cinco perfis Bluetooth, controles RGB e rolagem com o trackball. A **camada 3** é transparente e pode ser usada depois que você definir as funções e uma tecla de ativação.

[Diagrama das quatro camadas](#keymap-diagram) · [Firmware da branch main][firmware] · [DYA Studio para desktop][dya-desktop]

<a name="ko"></a>

## 한국어

OffsetKey는 분리형 QWERTY 키보드입니다. 이 ZMK 구성은 양쪽 모두 Eyelash Nano 컨트롤러를 사용합니다. 오른쪽이 중앙 장치이며 USB 또는 Bluetooth로 컴퓨터에 연결됩니다. 오른쪽 PMW3610 트랙볼, 왼쪽 볼륨 노브, 하단 RGB 조명을 지원합니다. 키 배치를 바꾸려면 오른쪽을 USB 데이터 케이블로 연결한 뒤 [DYA Studio][dya] 또는 [ZMK Studio][zmk]를 여세요.

기본 키맵에는 네 개의 레이어가 있습니다. **레이어 0**은 QWERTY입니다. 왼쪽 하단에서 `왼쪽 Alt`와 `Space` 사이의 키를 누르고 있으면 **레이어 1**의 F1–F12, 탐색 키, 오른손 숫자 키를 사용할 수 있습니다. 오른쪽 하단에서 `오른쪽 Alt`와 `오른쪽 Ctrl` 사이의 키를 누르고 있으면 **레이어 2**의 USB/Bluetooth 출력 선택, Bluetooth 프로필 5개, RGB 제어, 트랙볼 스크롤을 사용할 수 있습니다. **레이어 3**의 모든 키는 아래 레이어의 동작을 따르며, 원하는 키와 레이어 활성화 키를 직접 지정할 수 있습니다.

[4개 레이어의 키맵 그림](#keymap-diagram) · [main 펌웨어][firmware] · [DYA Studio 데스크톱 버전][dya-desktop]

<a name="it"></a>

## Italiano

OffsetKey è una tastiera divisa con layout QWERTY. Questa configurazione ZMK utilizza controller Eyelash Nano su entrambe le metà. La metà destra funge da unità centrale e si collega al computer tramite USB o Bluetooth. Sono supportati il trackball PMW3610 a destra, la manopola del volume a sinistra e l’illuminazione RGB inferiore. Per rimappare i tasti, collega la metà destra con un cavo USB dati e apri [DYA Studio][dya] o [ZMK Studio][zmk].

La mappa predefinita ha quattro livelli. Il **livello 0** è QWERTY. Tieni premuto il tasto in basso a sinistra tra `Alt sinistro` e `Spazio` per usare il **livello 1**, che comprende F1–F12, i tasti di navigazione e i numeri per la mano destra. Tieni premuto il tasto in basso a destra tra `Alt destro` e `Ctrl destro` per usare il **livello 2**, con selezione dell’uscita USB o Bluetooth, cinque profili Bluetooth, controlli RGB e scorrimento con il trackball. Il **livello 3** è trasparente e puoi assegnargli tasti e un tasto di attivazione.

[Schema dei quattro livelli](#keymap-diagram) · [Firmware del ramo main][firmware] · [DYA Studio per desktop][dya-desktop]

<a name="ru"></a>

## Русский

OffsetKey — раздельная клавиатура с раскладкой QWERTY. Эта конфигурация ZMK рассчитана на контроллеры Eyelash Nano в обеих половинах. Правая половина выполняет роль центрального устройства и подключается к компьютеру по USB или Bluetooth. Поддерживаются трекбол PMW3610 справа, регулятор громкости слева и нижняя RGB-подсветка. Чтобы переназначить клавиши, подключите правую половину USB-кабелем с передачей данных и откройте [DYA Studio][dya] или [ZMK Studio][zmk].

В стандартной раскладке четыре слоя. **Слой 0** — QWERTY. Удерживайте клавишу нижнего ряда слева между `левым Alt` и `пробелом`, чтобы использовать **слой 1** с F1–F12, навигацией и цифрами под правой рукой. Удерживайте клавишу нижнего ряда справа между `правым Alt` и `правым Ctrl`, чтобы использовать **слой 2** с выбором вывода по USB или Bluetooth, пятью профилями Bluetooth, управлением RGB и прокруткой с помощью трекбола. **Слой 3** полностью прозрачен. Чтобы его использовать, назначьте действия и клавишу активации слоя.

[Схема четырёх слоёв](#keymap-diagram) · [Прошивка ветки main][firmware] · [Настольная версия DYA Studio][dya-desktop]

<a name="pl"></a>

## Polski

OffsetKey to dzielona klawiatura z układem QWERTY. Ta konfiguracja ZMK jest przeznaczona dla kontrolerów Eyelash Nano w obu połówkach. Prawa połowa pełni funkcję jednostki centralnej i łączy się z komputerem przez USB lub Bluetooth. Konfiguracja obsługuje trackball PMW3610 po prawej stronie, pokrętło głośności po lewej oraz podświetlenie RGB od spodu. Aby zmienić przypisania klawiszy, podłącz prawą połowę kablem USB do transmisji danych i otwórz [DYA Studio][dya] lub [ZMK Studio][zmk].

Domyślny układ ma cztery warstwy. **Warstwa 0** to QWERTY. Przytrzymaj klawisz w dolnym rzędzie po lewej, pomiędzy `lewym Alt` a `spacją`, aby korzystać z **warstwy 1**, która zawiera F1–F12, klawisze nawigacyjne i cyfry dla prawej ręki. Przytrzymaj klawisz w dolnym rzędzie po prawej, pomiędzy `prawym Alt` a `prawym Ctrl`, aby korzystać z **warstwy 2**, która udostępnia wybór wyjścia USB lub Bluetooth, pięć profili Bluetooth, sterowanie RGB i przewijanie trackballem. **Warstwa 3** jest w całości przezroczysta. Możesz przypisać jej klawisze i własny klawisz aktywacji.

[Schemat czterech warstw](#keymap-diagram) · [Firmware z gałęzi main][firmware] · [Aplikacja DYA Studio][dya-desktop]

[firmware]: https://github.com/PandaKBLab/zmk-config-offsetkey/actions/workflows/build.yml?query=branch%3Amain
[dya]: https://studio.dya.cormoran.works/
[dya-desktop]: https://github.com/cormoran/dya-studio/releases
[zmk]: https://zmk.studio/
[reset-guide]: https://zmk.dev/docs/troubleshooting/connection-issues#split-keyboard-parts-unable-to-pair
