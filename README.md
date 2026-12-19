<div align="center">
  <img src="./screenshots/app-icon.png" width="80" height="80" alt="QuickLight Screenshot" />
  <h1>轻量截图翻译 · QuickLight Screenshot</h1>
  <p><strong>Mac 截图、标注、桌面贴图、OCR 文字识别、截图翻译、长截图与录屏工具 / Mac Screenshot, OCR, Translation & Screen Recording</strong></p>
  <p>
    <a href="https://www.qlmf.com/qlscreenshot/">官方网站 (中文)</a> ·
    <a href="https://www.qlmf.com/qlscreenshot/en/">Official Website (EN)</a> ·
    <a href="https://github.com/qlmac/QuickLightScreenshot/releases/latest">下载最新版 / Latest Release</a> ·
    <a href="https://www.qlmf.com/qlscreenshot/help/">使用帮助 / Help</a> ·
    <a href="https://www.qlmf.com/qlscreenshot/faq/">常见问题 / FAQ</a>
  </p>
  <p><code>macOS 14.0+ · Apple Silicon & Intel Universal · Apple Notarized · 9 Languages</code></p>
  <p>
    <a href="#lang-zh-hans">简体中文</a> ·
    <a href="#lang-en">English</a> ·
    <a href="#lang-zh-hant">繁體中文</a> ·
    <a href="#lang-ja">日本語</a> ·
    <a href="#lang-ko">한국어</a> ·
    <a href="#lang-de">Deutsch</a> ·
    <a href="#lang-es">Español</a> ·
    <a href="#lang-fr">Français</a> ·
    <a href="#lang-pt-br">Português (Brasil)</a>
  </p>
</div>

---

<a id="lang-zh-hans"></a>

## 简体中文 — 轻量截图翻译（QuickLight Screenshot）

**轻量截图翻译（QuickLight Screenshot）** 把日常截图、丰富标注、桌面参考贴图、屏幕拾色、OCR 文字识别、分段对照翻译、滚动长截图以及录屏录音整合在一套轻快的工作流中，常用操作一步交付。

### 核心功能与产品亮点

- **多种截图与标注方式**：支持自由区域、固定比例、窗口、全屏、延时截图与上次选区重截；提供箭头、曲线箭头、图形、画笔、序号、局部放大、背景虚化与最多 50 套标注模板。
- **桌面贴图与 sRGB 拾色器**：将参考图钉在桌面随时缩放、裁剪与调透明度；屏幕拾色器支持方向键逐像素微调并输出与浏览器一致的 sRGB 色值。
- **OCR 文字识别与截图翻译**：内置离线系统 OCR 并支持接入自有外部 OCR 与大语言模型翻译接口，实现段落对照翻译。
- **滚动长截图、录屏与录音剪辑**：支持滚动拼接长图、录屏实时标注、系统音与麦克风分轨录制，并支持简易音视频剪辑与 GIF 导出。
- **独立编辑器与可复改工程**：在独立编辑器中继续调整方向、裁剪、调色与图层，支持导出 PNG/JPEG/HEIC 或保存为 `.qlshot` 可编辑工程。
- **本机历史记录与隐私遮挡提醒**：截图历史仅存于本机并可按天数与空间上限自动清理；导出前自动提示检测到的疑似二维码、手机号与证件号，辅助人工复核遮挡。

### 版本说明与系统要求

- **系统要求**：macOS 14.0（Sonoma）及以上，支持 Apple Silicon 与 Intel Mac（Universal 通用安装包），支持 9 种界面语言。
- **授权与版本**：官网直装版推广期三年内免费使用（免注册在本机一键激活 VIP）；同时提供 Mac App Store 版本。外部 OCR 与翻译模型接口按需由用户自行配置。
- **签名与隐私**：官方直装包均经 Apple Developer ID 签名并通过苹果公证（Notarization），数据默认在本机处理。

### 真实使用截图

#### 截图编辑标注、离线 OCR 识别与基础设置总览

![截图编辑标注、离线 OCR 识别与基础设置总览](./screenshots/01-overview.png)

#### 独立编辑器：精细旋转、裁剪与图层复改

![独立编辑器：精细旋转、裁剪与图层复改](./screenshots/02-editor.png)

#### 像素级屏幕拾色器（sRGB 一致色值）

![像素级屏幕拾色器（sRGB 一致色值）](./screenshots/03-color-picker.png)

#### 本机截图历史管理（支持按天数与空间上限清理）

![本机截图历史管理（支持按天数与空间上限清理）](./screenshots/04-history.png)

#### 本机翻译与自有大模型/OCR 接口灵活配置

![本机翻译与自有大模型/OCR 接口灵活配置](./screenshots/05-translation-settings.png)

### 官方安装包、校验与自动升级说明

本仓库是 **轻量截图翻译（QuickLight Screenshot）** 的官方 macOS 直装安装包与 Sparkle 自动升级分发源（仅包含发布说明、安装包资产与 `appcast.xml`，不包含应用源代码）。镜像仓库：[Gitee](https://gitee.com/qlmac/QuickLightScreenshot)。

- 最新安装包下载：[Releases](https://github.com/qlmac/QuickLightScreenshot/releases/latest)
- Sparkle 自动更新清单：[`appcast.xml`](https://raw.githubusercontent.com/qlmac/QuickLightScreenshot/main/appcast.xml)
- 下载后可在终端校验哈希与 Apple 官方签名：

```bash
shasum -a 256 <下载的安装包.dmg>
codesign --verify --deep --strict --verbose=2 "/Applications/轻量截图.app"
spctl -a -vv "/Applications/轻量截图.app"
```

---

<a id="lang-en"></a>

## English — QuickLight Screenshot

**QuickLight Screenshot** combines precision screenshots, rich annotations, desktop pin overlays, sRGB color picking, OCR text recognition, translation, scrolling capture, and screen/audio recording in a single lightweight Mac app.

### Key Features & Highlights

- **Flexible Capture & Annotations**: Capture regions, fixed ratios, windows, full screens, delayed shots, or repeat the last area; annotate with straight/curved arrows, callouts, numbering, magnifier, blur, and up to 50 reusable templates.
- **Desktop Pins & Pixel Color Picker**: Pin reference screenshots on screen with zoom, crop, and opacity controls; pick pixel-accurate sRGB colors with arrow-key nudging.
- **OCR & Screenshot Translation**: Run offline macOS Vision OCR out of the box or connect your own OCR and LLM translation providers for side-by-side translation.
- **Scrolling Capture & Screen/Audio Recording**: Stitch long scrolling pages, record screens with live annotations, capture microphone and system audio, and trim clips or export GIFs.
- **Standalone Editor & Editable Projects**: Fine-tune rotation, cropping, color adjustments, and layers in the standalone editor; export PNG/JPEG/HEIC or save `.qlshot` project files.
- **Local History & Privacy Check**: Keep searchable local capture history with retention/storage limits, plus on-device detection alerts for QR codes, phone numbers, and ID numbers before sharing.

### System Requirements & Licensing

- **Requirements**: macOS 14.0 (Sonoma) or later. Universal binary for Apple Silicon and Intel Macs, available in 9 languages.
- **Editions & Licensing**: Direct download edition includes a 3-year promotional VIP license (one-click local activation, no account required). Also available on the Mac App Store. Optional third-party OCR/LLM APIs are configured by the user.
- **Security & Privacy**: Signed with an Apple Developer ID certificate and notarized by Apple. Processing stays on your Mac by default.

### Screenshots

| Feature | Preview |
| :--- | :---: |
| **Annotation Editor, Offline OCR & Preferences Overview** | <img src="./screenshots/01-overview.png" width="460" alt="Annotation Editor, Offline OCR & Preferences Overview" /> |
| **Standalone Editor: Rotation, Cropping & Layer Editing** | <img src="./screenshots/02-editor.png" width="460" alt="Standalone Editor: Rotation, Cropping & Layer Editing" /> |
| **Pixel-Accurate sRGB Screen Color Picker** | <img src="./screenshots/03-color-picker.png" width="460" alt="Pixel-Accurate sRGB Screen Color Picker" /> |
| **Local Screenshot History with Retention & Size Limits** | <img src="./screenshots/04-history.png" width="460" alt="Local Screenshot History with Retention & Size Limits" /> |
| **macOS Translation & Bring-Your-Own LLM / OCR API Settings** | <img src="./screenshots/05-translation-settings.png" width="460" alt="macOS Translation & Bring-Your-Own LLM / OCR API Settings" /> |

### Releases, Verification & Auto-Updates

This repository hosts official macOS direct-download releases and the Sparkle `appcast.xml` feed for **QuickLight Screenshot** (binary distribution only; source code is not included). Mirror: [Gitee](https://gitee.com/qlmac/QuickLightScreenshot).

- Latest installer: [Releases](https://github.com/qlmac/QuickLightScreenshot/releases/latest) · [Website](https://www.qlmf.com/qlscreenshot/en/) · [Help](https://www.qlmf.com/qlscreenshot/help/) · [FAQ](https://www.qlmf.com/qlscreenshot/faq/)
- Sparkle update feed: [`appcast.xml`](https://raw.githubusercontent.com/qlmac/QuickLightScreenshot/main/appcast.xml)

---

<a id="lang-zh-hant"></a>

## 繁體中文

**輕量截圖翻譯（QuickLight Screenshot）** — 整合截圖、標註、桌面貼圖、OCR 文字辨識、截圖翻譯、捲動長截圖與錄屏錄音的原生 Mac 工具。

- 支援區域、固定比例、視窗、延時截圖，提供箭頭、序號、局部放大、模糊與最多 50 組標註範本。
- 可將截圖釘選於桌面作為參考，並內建像素級 sRGB 螢幕取色器。
- 內建離線系統 OCR，並可自行設定外部 OCR 與大型語言模型翻譯介面。
- 支援捲動長截圖、錄屏即時標註、麥克風與系統音錄製及 GIF 匯出。
- 支援 `.qlshot` 可續改工程檔、本機歷史記錄管理與匯出前本機隱私遮擋提醒。

支援 macOS 14.0 以上（Apple Silicon 與 Intel 通用，經 Apple 公證） · [官方網站](https://www.qlmf.com/qlscreenshot/) · [下載最新版](https://github.com/qlmac/QuickLightScreenshot/releases/latest)

---

<a id="lang-ja"></a>

## 日本語

**QuickLight Screenshot（軽量スクショ翻訳）** — スクリーンショット、注釈、画面ピン留め、OCR 文字認識、翻訳、スクロール撮影、画面録画をまとめた軽量 Mac ツールです。

- 範囲・ウィンドウ・比率指定・遅延撮影に対応し、矢印・番号・拡大鏡・ぼかしや最大 50 個の注釈テンプレートを利用できます。
- スクリーンショットをデスクトップにピン留め表示でき、ピクセル単位で微調整できる sRGB カラーピッカーも搭載。
- オフラインの macOS OCR に加え、独自の外部 OCR・LLM 翻訳 API を設定して対訳翻訳が可能です。
- 縦長ページのスクロール撮影、注釈付き画面録画、音声録音、簡単なトリミングや GIF 書き出しに対応。
- 再編集できる `.qlshot` プロジェクト保存、ローカル履歴管理、書き出し前のプライバシー検出アラートを備えています。

対応環境：macOS 14.0 以降（Apple Silicon / Intel ユニバーサル、Apple 公証済み） · [公式サイト](https://www.qlmf.com/qlscreenshot/en/) · [最新版をダウンロード](https://github.com/qlmac/QuickLightScreenshot/releases/latest)

---

<a id="lang-ko"></a>

## 한국어

**QuickLight Screenshot** — 스크린샷, 주석, 화면 고정 핀, OCR 텍스트 인식, 번역, 스크롤 캡처 및 화면 녹화를 하나로 묶은 Mac 캡처 도구입니다.

- 영역·창·고정 비율·지연 캡처와 화살표, 번호, 돋보기, 블러 및 최대 50개의 주석 템플릿을 지원합니다.
- 캡처 이미지를 바탕화면에 핀으로 고정하고 픽셀 단위 sRGB 색상 추출기를 사용할 수 있습니다.
- 오프라인 macOS OCR과 사용자 지정 외부 OCR·LLM 번역 API 연동을 지원합니다.
- 스크롤 긴 캡처, 실시간 주석 화면 녹화, 시스템 소리 및 마이크 녹음, GIF 내보내기를 제공합니다.
- 재편집 가능한 `.qlshot` 프로젝트 저장, 로컬 캡처 기록 관리, 내보내기 전 개인정보 마스킹 알림을 지원합니다.

시스템 요구 사항: macOS 14.0 이상 (Apple Silicon 및 Intel 유니버설, Apple 공증 완료) · [공식 웹사이트](https://www.qlmf.com/qlscreenshot/en/) · [최신 버전 다운로드](https://github.com/qlmac/QuickLightScreenshot/releases/latest)

---

<a id="lang-de"></a>

## Deutsch

**QuickLight Screenshot** — Schlankes macOS-Werkzeug für Screenshots, Anmerkungen, angepinnte Referenzen, OCR, Übersetzung, Scroll-Aufnahmen und Bildschirmvideo.

- Flexible Aufnahme (Bereich, Fenster, festes Verhältnis, Verzögerung) mit Pfeilen, Nummern, Lupe, Unschärfe und bis zu 50 Vorlagen.
- Screenshots direkt auf dem Desktop anpinnen und pixelgenaue sRGB-Farben aufnehmen.
- Integrierte Offline-OCR unter macOS sowie optionale Anbindung eigener OCR- und LLM-Übersetzungs-APIs.
- Scroll-Screenshots langer Seiten, Bildschirm- und Audioaufnahme mit Live-Annotationen sowie GIF-Export.
- Bearbeitbare `.qlshot`-Projekte, lokaler Verlauf und Datenschutz-Prüfung auf QR-Codes oder Telefonnummern vor dem Teilen.

Erfordert macOS 14.0 oder neuer (Universal für Apple Silicon & Intel, von Apple notarisiert) · [Offizielle Website](https://www.qlmf.com/qlscreenshot/en/) · [Neueste Version](https://github.com/qlmac/QuickLightScreenshot/releases/latest)

---

<a id="lang-es"></a>

## Español

**QuickLight Screenshot** — Herramienta nativa para Mac que reúne capturas, anotaciones, pines en escritorio, OCR, traducción, captura con desplazamiento y grabación.

- Captura regiones, ventanas, proporciones fijas o con temporizador, y anota con flechas, numeración, lupa, desenfoque y hasta 50 plantillas.
- Fija capturas flotantes en el escritorio y obtén colores sRGB con precisión de píxel.
- Incluye OCR local sin conexión y soporte para configurar tus propias API de OCR y traducción con IA.
- Captura páginas largas con desplazamiento, graba pantalla y audio con anotaciones en vivo y exporta a GIF.
- Guarda proyectos editables `.qlshot`, gestiona el historial local y recibe avisos de privacidad antes de exportar.

Requiere macOS 14.0 o posterior (Universal Apple Silicon e Intel, notarizado por Apple) · [Sitio oficial](https://www.qlmf.com/qlscreenshot/en/) · [Última versión](https://github.com/qlmac/QuickLightScreenshot/releases/latest)

---

<a id="lang-fr"></a>

## Français

**QuickLight Screenshot** — Application Mac légère réunissant capture d'écran, annotations, épinglage sur le bureau, OCR, traduction, capture défilante et enregistrement.

- Capture de zone, fenêtre, ratio fixe ou retardée avec flèches, numérotation, loupe, flou et jusqu'à 50 modèles d'annotation.
- Épinglez vos captures de référence à l'écran et prélevez des couleurs sRGB au pixel près.
- OCR hors ligne intégré sur macOS et connexion optionnelle à vos propres API OCR et LLM de traduction.
- Capture longue par défilement, enregistrement d'écran et audio avec annotations en direct, montage simple et export GIF.
- Projets modifiables `.qlshot`, historique local maîtrisé et vérification de confidentialité avant partage.

Nécessite macOS 14.0 ou ultérieur (Universel Apple Silicon et Intel, notarié par Apple) · [Site officiel](https://www.qlmf.com/qlscreenshot/en/) · [Dernière version](https://github.com/qlmac/QuickLightScreenshot/releases/latest)

---

<a id="lang-pt-br"></a>

## Português (Brasil)

**QuickLight Screenshot** — Aplicativo leve para Mac que une capturas de tela, anotações, fixação na área de trabalho, OCR, tradução, captura longa e gravação.

- Capture áreas, janelas, proporções fixas ou com atraso, com setas, numeração, lupa, desfoque e até 50 modelos de anotação.
- Fixe referências na tela e capture cores sRGB com ajuste pixel a pixel.
- OCR offline nativo do macOS e integração opcional com suas próprias APIs de OCR e tradução por IA.
- Captura com rolagem, gravação de tela com anotações ao vivo, gravação de áudio e exportação em GIF.
- Salve projetos editáveis `.qlshot`, gerencie o histórico local e revise alertas de privacidade antes de exportar.

Requer macOS 14.0 ou superior (Universal Apple Silicon e Intel, autenticado pela Apple) · [Site oficial](https://www.qlmf.com/qlscreenshot/en/) · [Versão mais recente](https://github.com/qlmac/QuickLightScreenshot/releases/latest)

---

<div align="center">
  <sub>© QuickLight Mac (qlmf.com) · <a href="https://www.qlmf.com/qlscreenshot/">中文官网</a> · <a href="https://www.qlmf.com/qlscreenshot/en/">English</a> · <a href="https://www.qlmf.com/qlscreenshot/help/">Help</a> · <a href="https://www.qlmf.com/qlscreenshot/faq/">FAQ</a></sub>
</div>
