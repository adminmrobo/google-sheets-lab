**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 하루의 구글시트 연구실

구글시트의 원본 → 처리 → 결과를 데이터 테이블로 설명하는 한국어 HTML 교재입니다.
학습 순서: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
목차 1개, 챕터 11개, 학습 항목 67개, 추가 예제 201개를 포함합니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 시작

[전체 목차 열기](index.html)

압축을 푼 폴더의 `index.html`을 엽니다. GitHub Pages의 기본 진입 파일도 소문자 `index.html`입니다. `INDEX.html`로 이름을 바꾸면 기본 진입 경로가 달라질 수 있으므로 사용하지 않습니다.
각 챕터의 실습 코드는 자체 HTML에 포함되어 별도 설치·서버·빌드·CDN이 필요 없습니다. 표지 삽입 후에는 `assets/covers/`도 함께 보관·게시합니다.

## 챕터

| 순서 | 페이지 | 항목 수 | 추가 예제 |
|---|---|---:|---:|
| 1 | [09-01 · 합계에서 조건별 집계까지](section-09-01.html) | 9 | 27 |
| 2 | [09-02 · 순위·반올림과 문자열 다듬기](section-09-02.html) | 9 | 27 |
| 3 | [09-03 · 문자 정리에서 참조·검색까지](section-09-03.html) | 8 | 24 |
| 4 | [09-04 · 날짜 계산과 동적 목록](section-09-04.html) | 8 | 24 |
| 5 | [08-01 · 참조·배열·한 번에 채우기](section-08-01.html) | 5 | 15 |
| 6 | [07-01 · 피벗으로 묶고 근거 확인하기](section-07-01.html) | 4 | 12 |
| 7 | [07-02 · 피벗 표현·그룹·슬라이서](section-07-02.html) | 4 | 12 |
| 8 | [10-01 · 분할·정규식·이미지](section-10-01.html) | 5 | 15 |
| 9 | [10-02 · 작은 차트와 외부 데이터](section-10-02.html) | 6 | 18 |
| 10 | [10-03 · QUERY로 조회·집계·취합](section-10-03.html) | 5 | 15 |
| 11 | [10-04 · 금융 데이터·번역·언어 감지](section-10-04.html) | 4 | 12 |

## GitHub Pages 게시

1. ZIP 자체가 아니라 압축을 푼 **내용**을 저장소 루트에 업로드합니다.
2. 루트에 `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/`, `cover-manifest.json`을 함께 둡니다.
3. 저장소 Settings → Pages에서 업로드한 브랜치와 루트 폴더를 게시 대상으로 선택합니다.
4. GitHub가 제공한 실제 Pages 주소로 접속합니다. 사용자명·저장소명이 제공되지 않아 이 문서에 공개 주소를 임의로 만들지 않았습니다.
5. 파일명 대소문자를 그대로 유지합니다. 모든 내부 링크와 표지 경로는 저장소 하위 경로에서도 쓰도록 상대 경로로 작성했습니다.

GitHub 업로드·게시 작업은 사용자가 직접 진행합니다.

## Genspark 표지 제작 → HTML 삽입

각 표지는 1280×1280, 정사각형 1:1입니다. 목차 1장과 챕터 11장, 총 12장입니다.

1. 별도 프롬프트 묶음의 `references/` 캐릭터 4장을 첨부하고 `prompts/`의 해당 지시문으로 표지를 제작합니다.
2. `cover-index.png`, `cover-09-01.png`처럼 정해진 파일명으로 저장합니다. JPG·WebP도 같은 stem으로 받습니다.
3. 이미지 12장을 ZIP으로 묶어 하루에게 전달합니다. 일부만 먼저 전달해도 해당 페이지부터 반영할 수 있습니다.
4. 하루가 `cover-manifest.json`에 따라 대상 HTML을 확인하고 표지 이미지·alt·width·height를 삽입합니다. WebP 배포본과 원본을 구분하고, 1:1 전체 이미지가 잘리지 않도록 표시합니다.
5. 기존 본문·표·수식·퀴즈를 유지하고 목차·표지 경로·파일 묶음을 갱신합니다. 화면 검수는 사용자 지시에 따라 생략합니다.

현재는 **목차 1장·챕터 11장, 총 12장 표지 삽입 완료** 상태입니다. 사용자 제공 1280×1280 WebP 원본을 재압축하거나 자르지 않고 `assets/covers/`에 배치했습니다. HTML과 assets 폴더를 함께 업로드하세요.
표지 파일명과 HTML의 정확한 대응은 [cover-manifest.json](cover-manifest.json)에 있습니다. 개별 지시문은 `docs/COVER_*.md`에도 있습니다.
이미지에는 제목·글자·숫자·수식·로고를 그리지 않고 제목은 HTML로 표시합니다.

## 실습과 검증

- 추가 예제의 입력은 새 구글시트 A1부터, 출력은 H열부터 사용하는 독립 실습입니다.
- 원본 완성예제 66개의 읽은 값과 실제 링크를 보존했습니다. 원본 표는 앞 14행까지 표시하며 원본 셀 주소·수식은 링크에서 확인합니다.
- 지점명은 A지점·B지점·C지점으로 통일했습니다.
- 신규 201개 중 150개 수식 예제를 실제 구글시트에서 검사했습니다. SPLIT의 숫자 자료형 3건을 교정하고 재검사했습니다.
- 실제 메뉴·나머지 외부 연동 51개는 미검증입니다. 실제 화면 검수는 사용자 요청으로 생략합니다.
- 날짜·난수·주가·번역·웹 데이터 결과는 실행 시점·권한·제공 서비스에 따라 달라집니다. HTML은 설명용 재생 화면이며 구글시트 엔진 자체가 아닙니다.
- 기능·링크·온톨로지 꾸러미 검사 결과와 범위는 [docs/QA.md](docs/QA.md), 실제 수식 검사 기록은 [docs/native-formula-results.csv](docs/native-formula-results.csv)에 있습니다.
- 브라우저 저장소·쿠키를 쓰지 않으며 연습 상태는 새로고침하면 초기화됩니다.

## 구성 파일

| 파일·폴더 | 용도 |
|---|---|
| index.html | GitHub Pages 전체 목차 |
| section-*.html | 11개 학습 챕터 |
| assets/covers/ | 삽입 완료된 12장 표지 이미지 |
| cover-manifest.json | 표지 원본 파일명과 대상 HTML 매핑 |
| docs/COVER_*.md | Genspark용 1280×1280 표지 프롬프트 |
| docs/IMG_*.md | 제공 캐릭터와 이미지 자리 명세 |
| docs/QA.md | 검증 범위 및 제외 항목 |
| KG_00_registry.json | 시리즈 지식 색인 등록부 |

제작: 안상선 (Ahn, Sang-Sun). 캐릭터는 사용자 제공 패키지를 사용했습니다. 배포 라이선스·공개 주소는 게시자가 정할 항목으로 남겼습니다.

---

<a id="en"></a>

# Haru's Google Sheets Lab

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
It contains 1 table of contents, 11 chapters, 67 study items, and 201 extra examples.

## Languages

This series is available as the original Korean edition and 6 foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (and so on) to the end of the address to open that language directly.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Start

[Open full table of contents](index.en.html)

Open `index.html` in the unzipped folder. The default entry file for GitHub Pages is also the lowercase `index.html`. Do not rename it to `INDEX.html`, because the default entry path may change.
The practice code in each chapter is included in its own HTML, so no separate installation, server, build, or CDN is needed. After the covers are inserted, keep and publish `assets/covers/` as well.

## Chapter

| Order | Page | Item count | Extra examples |
|---|---|---:|---:|
| 1 | [09-01 · From totals to conditional aggregation](section-09-01.en.html) | 9 | 27 |
| 2 | [09-02 · Ranking, rounding, and text cleanup](section-09-02.en.html) | 9 | 27 |
| 3 | [09-03 · From text cleanup to references and lookup](section-09-03.en.html) | 8 | 24 |
| 4 | [09-04 · Date calculations and dynamic lists](section-09-04.en.html) | 8 | 24 |
| 5 | [08-01 · References, arrays, and filling in one go](section-08-01.en.html) | 5 | 15 |
| 6 | [07-01 · Grouping with pivots and checking the basis](section-07-01.en.html) | 4 | 12 |
| 7 | [07-02 · Pivot expressions, groups, and slicers](section-07-02.en.html) | 4 | 12 |
| 8 | [10-01 · Splitting, regular expressions, and images](section-10-01.en.html) | 5 | 15 |
| 9 | [10-02 · Small charts and external data](section-10-02.en.html) | 6 | 18 |
| 10 | [10-03 · Querying, aggregating, and combining with QUERY](section-10-03.en.html) | 5 | 15 |
| 11 | [10-04 · Financial data, translation, and language detection](section-10-04.en.html) | 4 | 12 |

## Publishing on GitHub Pages

1. Upload the **contents** of the unzipped folder to the repository root, not the ZIP file itself.
2. Place `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/`, and `cover-manifest.json` together at the root.
3. In the repository Settings → Pages, choose the branch and root folder you uploaded to as the publishing source.
4. Visit the actual Pages address that GitHub provides. Since no username or repository name was provided, no public address was made up in this document.
5. Keep the file name capitalization exactly as is. All internal links and cover paths are written as relative paths so they also work under a repository subpath.

GitHub uploading and publishing are done by you directly.

## Genspark cover creation → HTML insertion

Each cover is 1280×1280, a 1:1 square. There is 1 table of contents cover and 11 chapter covers, 12 in total.

1. Attach the 4 character images in the `references/` folder of the separate prompt bundle, and create each cover with the matching instruction in `prompts/`.
2. Save them under fixed file names such as `cover-index.png` and `cover-09-01.png`. JPG and WebP are accepted with the same stem.
3. Bundle the 12 images into a ZIP and send it to Haru. You can send only some first, and those pages can be updated first.
4. Haru checks the target HTML according to `cover-manifest.json` and inserts the cover image with its alt, width, and height. The WebP distribution copy is kept separate from the originals, and the marking ensures the full 1:1 image is not cropped.
5. Keep the existing text, tables, formulas, and quizzes, and update the table of contents, cover paths, and file bundle. Screen review is skipped per the user's instruction.

The current state is **table of contents 1 cover and chapters 11 covers, 12 covers in total, all inserted**. The user-supplied 1280×1280 WebP originals were placed in `assets/covers/` without recompression or cropping. Upload the HTML and assets folder together.
The exact mapping between cover files and the HTML is in [cover-manifest.json](cover-manifest.json). The individual instructions are also in `docs/COVER_*.md`.
The images do not draw titles, letters, numbers, formulas, or logos; titles are displayed in HTML.

## Practice and verification

- The input for the extra examples starts at A1 of a new Google Sheet, and the output uses column H onward; they are standalone practice exercises.
- The read values and actual links of the 66 original completed examples were preserved. The original table shows only the first 14 rows; check the original cell addresses and formulas through the link.
- Branch names were unified as Branch A, Branch B, and Branch C.
- Of the 201 new items, 150 formula examples were tested in an actual Google Sheet. Three SPLIT numeric type cases were corrected and retested.
- The actual menus and the remaining 51 external integrations are unverified. Actual screen review is skipped per the user's request.
- Results for dates, random numbers, stock prices, translation, and web data depend on the run time, permissions, and the service provided. The HTML is a demonstration replay screen, not the Google Sheets engine itself.
- Results and scope of the checks on features, links, and the ontology bundle are in [docs/QA.md](docs/QA.md), and the record of the actual formula checks is in [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Browser storage and cookies are not used; practice state resets when the page is refreshed.

## Contents

| File / folder | Purpose |
|---|---|
| index.html | Full GitHub Pages table of contents |
| section-*.html | 11 study chapters |
| assets/covers/ | The 12 cover images, with insertion completed |
| cover-manifest.json | Mapping of cover source file names to target HTML |
| docs/COVER_*.md | 1280×1280 cover prompts for Genspark |
| docs/IMG_*.md | Provided characters and image slot specifications |
| docs/QA.md | Verification scope and excluded items |
| KG_00_registry.json | Series knowledge index registry |

Created by Ahn, Sang-Sun (Ahn Sangsun). The characters use the user-provided package. Distribution license and public address are left as items for the publisher to decide.

---

<a id="zh"></a>

# 小夏的 Google 表格实验室

用韩语 HTML 教材，以数据表说明谷歌表格的原始 → 处理 → 结果。
学习顺序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
包含 1 个目录、11 个章节、67 个学习项目、201 个补充示例。

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 开始

[打开完整目录](index.zh.html)

打开解压后文件夹中的 `index.html`。GitHub Pages 的默认入口文件也是小写的 `index.html`。若改名为 `INDEX.html`，默认入口路径可能失效，因此不要使用该名称。
每个章节的实习代码都包含在各自的 HTML 中，无需单独安装、服务器、构建或 CDN。插入封面后，请一并保存和发布 `assets/covers/`。

## 章节

| 顺序 | 页面 | 项目数 | 补充示例 |
|---|---|---:|---:|
| 1 | [09-01 · 从求和到条件汇总](section-09-01.zh.html) | 9 | 27 |
| 2 | [09-02 · 排名、取整与文本整理](section-09-02.zh.html) | 9 | 27 |
| 3 | [09-03 · 文本清理到引用与查找](section-09-03.zh.html) | 8 | 24 |
| 4 | [09-04 · 日期计算与动态列表](section-09-04.zh.html) | 8 | 24 |
| 5 | [08-01 · 引用、数组与一次性填充](section-08-01.zh.html) | 5 | 15 |
| 6 | [07-01 · 用数据透视表分组并核对依据](section-07-01.zh.html) | 4 | 12 |
| 7 | [07-02 · 数据透视表表达、分组与切片器](section-07-02.zh.html) | 4 | 12 |
| 8 | [10-01 · 拆分、正则与图片](section-10-01.zh.html) | 5 | 15 |
| 9 | [10-02 · 迷你图表与外部数据](section-10-02.zh.html) | 6 | 18 |
| 10 | [10-03 · 用 QUERY 查询、汇总与合并](section-10-03.zh.html) | 5 | 15 |
| 11 | [10-04 · 金融数据、翻译与语言检测](section-10-04.zh.html) | 4 | 12 |

## GitHub Pages 发布

1. 上传的是解压后的**内容**，而不是 ZIP 文件本身，请将其上传到仓库根目录。
2. 根目录应同时包含 `index.html`、`section-*.html`、`README.md`、`docs/`、`assets/` 与 `cover-manifest.json`。
3. 在仓库 Settings → Pages 中，选择已上传的分支和根文件夹作为发布目标。
4. 请通过 GitHub 提供的实际 Pages 地址访问。由于未提供用户名和仓库名，本文档未虚构公开地址。
5. 请保持文件名的大小写不变。所有内部链接和封面路径均使用相对路径，因此在仓库子路径下也能正常使用。

GitHub 上传与发布操作由用户自行完成。

## Genspark 封面制作 → 插入 HTML

每张封面为 1280×1280 的正方形（1:1），目录 1 张，章节 11 张，共 12 张。

1. 附上单独提示词包中 `references/` 的 4 张角色图，并使用 `prompts/` 中对应的指令制作封面。
2. 按固定文件名保存，如 `cover-index.png`、`cover-09-01.png`。JPG 与 WebP 也可使用相同的主文件名。
3. 把 12 张图片打包成 ZIP 交给 Haru。即使只先交付一部分，也可以从对应页面开始应用。
4. Haru 按照 `cover-manifest.json` 确认目标 HTML，并插入封面图片·alt·width·height。区分 WebP 发布版和原图，显示时保证 1:1 的完整图片不被裁切。
5. 保留原有正文、表格、公式与测验，并更新目录、封面路径和文件包。按用户指示，略过屏幕检查。

当前状态为**已完成目录 1 张、章节 11 张，共 12 张封面插入**。用户提供的 1280×1280 WebP 原件未经重新压缩或裁剪，已放入 `assets/covers/`。请将 HTML 与 assets 文件夹一并上传。
封面文件名与 HTML 的对应关系见 [cover-manifest.json](cover-manifest.json)。各图的单独指令也在 `docs/COVER_*.md` 中。
图片中不绘制标题、文字、数字、公式或标志，标题以 HTML 形式显示。

## 实习与验证

- 补充示例的输入从新 Google 表格的 A1 开始，输出从 H 列开始，为独立实习。
- 保留了原版完成示例 66 个的读取值与实际链接。原版表格仅显示前 14 行，原始单元格地址与公式请在链接中查看。
- 地点名称统一为 A地点、B地点、C地点。
- 新增 201 个中，已在实际 Google 表格中检验 150 个公式示例。修正了 SPLIT 的 3 处数字类型问题并重新检验。
- 实际菜单及其余 51 个外部连接未经验证。按用户要求，略过实际屏幕检查。
- 日期、随机数、股价、翻译与网页数据的结果会因运行时间、权限和提供的服务而异。HTML 是用于说明的重放画面，并非 Google 表格引擎本身。
- 功能、链接与本体论包的检查结果及范围见 [docs/QA.md](docs/QA.md)，实际公式检验记录见 [docs/native-formula-results.csv](docs/native-formula-results.csv)。
- 不使用浏览器存储或 Cookie，练习状态刷新后会重置。

## 构成文件

| 文件·文件夹 | 用途 |
|---|---|
| index.html | GitHub Pages 完整目录 |
| section-*.html | 11 个学习章节 |
| assets/covers/ | 已插入的 12 张封面图片 |
| cover-manifest.json | 封面原始文件名与目标 HTML 的对应表 |
| docs/COVER_*.md | Genspark 用 1280×1280 封面提示词 |
| docs/IMG_*.md | 所提供角色与图片位置的规范 |
| docs/QA.md | 验证范围及排除项目 |
| KG_00_registry.json | 系列知识索引登记簿 |

制作：Ahn Sangsun (Ahn, Sang-Sun)。角色使用了用户提供的素材包。发布许可证·公开地址留给发布者决定。

---

<a id="ja"></a>

# ハルの Google スプレッドシート研究室

Googleスプレッドシートの原本 → 処理 → 結果をデータテーブルで説明する韓国語HTML教材です。
学習順序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
目次1つ、チャプター11個、学習項目67個、追加例題201個を含みます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部メニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合はその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開きます。
- 言語版ファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 開始

[全体目次を開く](index.ja.html)

解凍したフォルダの`index.html`を開きます。GitHub Pagesの既定の入口ファイルも小文字の`index.html`です。`INDEX.html`に変えると既定の入口パスが変わる可能性があるため使用しません。
各チャプターの実習コードは独自のHTMLに含まれており、別途インストール・サーバー・ビルド・CDNは不要です。表紙の挿入後は`assets/covers/`も一緒に保管・公開します。

## チャプター

| 順序 | ページ | 項目数 | 追加例題 |
|---|---|---:|---:|
| 1 | [09-01 · 合計から条件別集計まで](section-09-01.ja.html) | 9 | 27 |
| 2 | [09-02 · 順位・四捨五入と文字列の整え方](section-09-02.ja.html) | 9 | 27 |
| 3 | [09-03 · 文字の整理から参照・検索まで](section-09-03.ja.html) | 8 | 24 |
| 4 | [09-04 · 日付計算と動的リスト](section-09-04.ja.html) | 8 | 24 |
| 5 | [08-01 · 参照・配列・一括入力](section-08-01.ja.html) | 5 | 15 |
| 6 | [07-01 · ピボットでまとめて根拠を確認](section-07-01.ja.html) | 4 | 12 |
| 7 | [07-02 · ピボットの表現・グループ・スライサー](section-07-02.ja.html) | 4 | 12 |
| 8 | [10-01 · 分割・正規表現・画像](section-10-01.ja.html) | 5 | 15 |
| 9 | [10-02 · 小さなグラフと外部データ](section-10-02.ja.html) | 6 | 18 |
| 10 | [10-03 · QUERYで照会・集計・取りまとめ](section-10-03.ja.html) | 5 | 15 |
| 11 | [10-04 · 金融データ・翻訳・言語判定](section-10-04.ja.html) | 4 | 12 |

## GitHub Pagesへの公開

1. ZIPそのものではなく、解凍した**中身**をリポジトリのルートにアップロードします。
2. ルートに`index.html`、`section-*.html`、`README.md`、`docs/`、`assets/`、`cover-manifest.json`を一緒に置きます。
3. リポジトリのSettings → Pagesで、アップロードしたブランチとルートフォルダを公開対象に選びます。
4. GitHubが発行した実際のPagesアドレスにアクセスします。ユーザー名・リポジトリ名が提供されていないため、この文書では公開アドレスを勝手に作成していません。
5. ファイル名の大文字・小文字はそのまま保ちます。すべての内部リンクと表紙のパスは、リポジトリのサブパスでも使えるように相対パスで書いています。

GitHubへのアップロード・公開作業はユーザーが直接行います。

## Gensparkで表紙を作成 → HTMLへ挿入

各表紙は1280×1280の正方形（1:1）です。目次1枚とチャプター11枚、合計12枚です。

1. 別のプロンプトセットの`references/`にあるキャラクター4枚を添付し、`prompts/`の該当指示文で表紙を作成します。
2. `cover-index.png`、`cover-09-01.png`のように決められたファイル名で保存します。JPG・WebPも同じstemで受け取ります。
3. 画像12枚をZIPにまとめてハルに渡します。一部だけ先に渡しても、そのページから反映できます。
4. ハルが`cover-manifest.json`に従って対象HTMLを確認し、表紙画像・alt・width・heightを挿入します。WebPの配布版と原本を区別し、1:1の全体画像が切れないように表示します。
5. 既存の本文・表・数式・クイズは維持し、目次・表紙のパス・ファイルの束を更新します。画面の検収はユーザーの指示により省略します。

現在は**目次1枚・チャプター11枚、合計12枚の表紙挿入が完了**した状態です。ユーザーが提供した1280×1280のWebP原本を再圧縮も切り抜きもせず、`assets/covers/`に配置しました。HTMLとassetsフォルダを一緒にアップロードしてください。
表紙ファイル名とHTMLの正確な対応は[cover-manifest.json](cover-manifest.json)にあります。個別の指示文は`docs/COVER_*.md`にもあります。
画像には題名・文字・数字・数式・ロゴを描かず、題名はHTMLで表示します。

## 実習と検証

- 追加例題の入力は新しいGoogleシートのA1から、出力はH列から使う独立した実習です。
- 元の完成例題66個の読み取った値と実際のリンクを保存しました。元の表は先頭14行まで表示し、元のセル番地・数式はリンクで確認します。
- 拠点名はA拠点・B拠点・C拠点に統一しました。
- 新規201個のうち150個の数式例題を実際のGoogleシートで検査しました。SPLITの数値型3件を修正し、再検査しました。
- 実際のメニュー・残り外部連携51個は未検証です。実際の画面検収はユーザーの要請により省略します。
- 日付・乱数・株価・翻訳・ウェブデータの結果は、実行時点・権限・提供サービスによって変わります。HTMLは説明用の再生画面であり、Googleシートのエンジンそのものではありません。
- 機能・リンク・オントロジーの束の検査結果と範囲は[docs/QA.md](docs/QA.md)、実際の数式検査記録は[docs/native-formula-results.csv](docs/native-formula-results.csv)にあります。
- ブラウザのストレージ・クッキーは使わず、練習の状態はページを再読み込みすると初期化されます。

## 構成ファイル

| ファイル・フォルダ | 用途 |
|---|---|
| index.html | GitHub Pages全体目次 |
| section-*.html | 11個の学習チャプター |
| assets/covers/ | 挿入が完了した12枚の表紙画像 |
| cover-manifest.json | 表紙の元のファイル名と対象HTMLの対応表 |
| docs/COVER_*.md | Genspark用の1280×1280表紙プロンプト |
| docs/IMG_*.md | 提供キャラクターと画像枠の仕様 |
| docs/QA.md | 検証範囲と対象外項目 |
| KG_00_registry.json | シリーズ知識索引の登録簿 |

制作：安相善（Ahn, Sang-Sun）。キャラクターはユーザー提供のパッケージを使用しました。配布ライセンスと公開アドレスは、公開者が決める項目として残しています。

---

<a id="uz"></a>

# Harunning Google Sheets laboratoriyasi

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
U jadvalda 1 ta mundarija, 11 ta bob, 67 ta o‘quv bandi va 201 ta qo‘shimcha misol bor.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tildagi nashr sifatida ko‘riladi.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki o‘ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys tilidagi sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, u to‘g‘ridan-to‘g‘ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha til to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Boshlash

[To‘liq mundarijani ochish](index.uz.html)

Arxivdan chiqarilgan papkadagi `index.html` faylini oching. GitHub Pages ning standart kirish fayli ham kichik harfli `index.html`. `INDEX.html` deb nomlasangiz, standart kirish manzili o‘zgarishi mumkin, shuning uchun ishlatmang.
Har bir bobning amaliy kodi o‘z HTML faylida joylashgan, alohida o‘rnatish, server, build yoki CDN kerak emas. Muqovalar joylashtirilgandan keyin `assets/covers/` ham birga saqlanadi va joylashtiriladi.

## Bob

| Tartib | Sahifa | Bandlar soni | Qo‘shimcha misollar |
|---|---|---:|---:|
| 1 | [09-01 · Yig‘indidan shartli jamlashgacha](section-09-01.uz.html) | 9 | 27 |
| 2 | [09-02 · Reyting, yaxlitlash va matnni tozalash](section-09-02.uz.html) | 9 | 27 |
| 3 | [09-03 · Matnni tozalashdan havola va qidiruvgacha](section-09-03.uz.html) | 8 | 24 |
| 4 | [09-04 · Sana hisoblari va dinamik ro‘yxat](section-09-04.uz.html) | 8 | 24 |
| 5 | [08-01 · Havolalar, massivlar va bir martada to‘ldirish](section-08-01.uz.html) | 5 | 15 |
| 6 | [07-01 · Pivot bilan guruhlash va asosni tekshirish](section-07-01.uz.html) | 4 | 12 |
| 7 | [07-02 · Pivot ifodalari, guruhlash va slayserlar](section-07-02.uz.html) | 4 | 12 |
| 8 | [10-01 · Bo‘lish, regex va rasmlar](section-10-01.uz.html) | 5 | 15 |
| 9 | [10-02 · Kichik diagrammalar va tashqi ma’lumotlar](section-10-02.uz.html) | 6 | 18 |
| 10 | [10-03 · QUERY bilan so‘rov, jamlash va yig‘ish](section-10-03.uz.html) | 5 | 15 |
| 11 | [10-04 · Moliyaviy ma’lumotlar, tarjima va til aniqlash](section-10-04.uz.html) | 4 | 12 |

## GitHub Pages’ga joylash

1. ZIP faylning o‘zini emas, arxivdan chiqarilgan **mazmunini** repozitoriy ildiziga yuklang.
2. Ildizda `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` va `cover-manifest.json` birga turishi kerak.
3. Repozitoriy Settings → Pages bo‘limida yuklangan tarmoq va ildiz papkasini joylash manbai sifatida tanlang.
4. GitHub bergan haqiqiy Pages manziliga kiring. Foydalanuvchi nomi va repozitoriy nomi berilmagani uchun bu hujjatda ochiq manzil o‘ylab topilmagan.
5. Fayl nomlarining katta-kichik harflari saqlanadi. Barcha ichki havolalar va muqova yo‘llari repozitoriy ichki yo‘lida ham ishlashi uchun nisbiy yo‘l bilan yozilgan.

GitHub’ga yuklash va joylash ishlarini foydalanuvchining o‘zi bajaradi.

## Genspark bilan muqova yaratish → HTML’ga joylash

Har bir muqova 1280×1280, kvadrat 1:1. Mundarija uchun 1 ta va 11 ta bob uchun, jami 12 ta muqova.

1. Alohida prompt to‘plamidagi `references/` dan 4 ta personaj rasmini biriktirib, `prompts/` dagi tegishli ko‘rsatmalar bilan muqova yarating.
2. `cover-index.png`, `cover-09-01.png` kabi belgilangan fayl nomlari bilan saqlang. JPG yoki WebP ham xuddi shu stem bilan qabul qilinadi.
3. 12 ta rasmni ZIP qilib Haruga yuboring. Avval bir qismini yuborsangiz, o‘sha sahifalardan boshlab aks ettirish mumkin.
4. Haru `cover-manifest.json` bo‘yicha tegishli HTML larni tekshiradi va muqova rasmi, alt, width va height ni joylaydi. WebP joylashtirish nusxasi va asl nusxa farqlanadi hamda 1:1 to‘liq rasm kesilmasligi belgilanadi.
5. Mavjud matn, jadval, formula va testlar saqlanadi; mundarija, muqova yo‘llari va fayl to‘plami yangilanadi. Ekran tekshiruvi foydalanuvchi ko‘rsatmasiga ko‘ra o‘tkazib yuboriladi.

Hozircha **mundarija 1 ta, bob 11 ta, jami 12 ta muqova joylashtirilgan** holatda. Foydalanuvchi bergan 1280×1280 WebP asl nusxalari qayta siqilmasdan va kesilmasdan `assets/covers/` ga joylashtirilgan. HTML va assets papkasini birga yuklang.
Muqova fayl nomlari va HTML ga aniq moslik [cover-manifest.json](cover-manifest.json) da. Alohida ko‘rsatmalar `docs/COVER_*.md` da ham bor.
Rasmlarga sarlavha, matn, raqam, formula yoki logotip chizilmagan; sarlavhalar HTML orqali ko‘rsatiladi.

## Amaliyot va tekshiruv

- Qo‘shimcha misollarning kiritish qismi yangi Google Sheets da A1 dan, chiqish qismi H ustunidan boshlanadi va ular mustaqil amaliyotlar.
- Asl tayyor 66 ta misolning o‘qilgan qiymatlari va haqiqiy havolalari saqlangan. Asl jadval birinchi 14 qatorgacha ko‘rsatiladi; asl katak manzillari va formulalar havolada ko‘riladi.
- Hudud nomlari A hudud, B hudud, C hudud shaklida yagona qilingan.
- Yangi 201 ta misolning 150 tasi haqiqiy Google Sheets da formula sifatida tekshirildi. SPLIT ning 3 ta raqamli tur xatosi tuzatilib, qayta tekshirildi.
- Haqiqiy menyular va qolgan 51 ta tashqi integratsiya tekshirilmagan. Ekran tekshiruvi foydalanuvchi so‘rovi bilan o‘tkazib yuborilgan.
- Sana, tasodifiy sonlar, aksiya kurslari, tarjima va veb ma’lumotlari natijalari bajarilish vaqti, ruxsatlar va xizmat turiga qarab farq qilishi mumkin. HTML tushuntirish uchun qayta ijro ko‘rinishi; Google Sheets mexanizmi emas.
- Funksiya, havola va ontologiya to‘plami tekshiruvi natijalari va doirasi [docs/QA.md](docs/QA.md) da, haqiqiy formula tekshiruvi yozuvlari [docs/native-formula-results.csv](docs/native-formula-results.csv) da.
- Brauzer xotirasi yoki cookie ishlatilmaydi; mashq holati sahifa yangilanganda tiklanadi.

## Tarkib fayllari

| Fayl va papka | Vazifasi |
|---|---|
| index.html | GitHub Pages uchun to‘liq mundarija |
| section-*.html | 11 ta o‘quv bobi |
| assets/covers/ | Joylashtirilgan 12 ta muqova rasmi |
| cover-manifest.json | Muqova asl fayl nomlari va maqsad HTML xaritasi |
| docs/COVER_*.md | Genspark uchun 1280×1280 muqova promptlari |
| docs/IMG_*.md | Berilgan personajlar va rasm joylari spetsifikatsiyasi |
| docs/QA.md | Tekshiruv doirasi va istisno qilingan bandlar |
| KG_00_registry.json | Seriya bilimlar indeksi ro‘yxati |

Muallif: Ahn Sangsun (Ahn, Sang-Sun). Qahramonlar foydalanuvchi taqdim etgan paketdan olingan. Tarqatish litsenziyasi va ochiq manzil nashr etuvchi belgilaydigan band sifatida qoldirildi.

---

<a id="ru"></a>

# Лаборатория Google Таблиц Хару

Русскоязычная версия HTML-пособия: исходные данные → обработка → результат в таблицах по Google Таблицам.
Порядок изучения: **РАЗДЕЛ 09 → РАЗДЕЛ 08 → РАЗДЕЛ 07 → РАЗДЕЛ 10**.
Оглавление: 1 раздел, 11 глав, 67 учебных пунктов и 201 дополнительный пример.

## Язык

Эту серию можно читать на корейском оригинале и на 6 языковых версиях.

- Как выбрать: в верхнем меню нажмите поле выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на соответствующем языке. Если открыт адрес языковой версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Начало

[Открыть полное оглавление](index.ru.html)

Откройте `index.html` в распакованной папке. Файл входа по умолчанию для GitHub Pages — `index.html` в нижнем регистре. Не переименовывайте его в `INDEX.html`, так как это может изменить путь входа по умолчанию.
Практический код каждой главы включён в её собственный HTML, поэтому не нужны отдельная установка, сервер, сборка или CDN. После вставки обложек храните и публикуйте также `assets/covers/`.

## Глава

| Порядок | Страница | Число пунктов | Доп. примеры |
|---|---|---:|---:|
| 1 | [09-01 · От суммы до условных итогов](section-09-01.ru.html) | 9 | 27 |
| 2 | [09-02 · Ранги, округление и очистка строк](section-09-02.ru.html) | 9 | 27 |
| 3 | [09-03 · От очистки текста до ссылок и поиска](section-09-03.ru.html) | 8 | 24 |
| 4 | [09-04 · Расчёт дат и динамические списки](section-09-04.ru.html) | 8 | 24 |
| 5 | [08-01 · Ссылки, массивы и заполнение разом](section-08-01.ru.html) | 5 | 15 |
| 6 | [07-01 · Группировка в сводной таблице и проверка источника](section-07-01.ru.html) | 4 | 12 |
| 7 | [07-02 · Представление сводной таблицы, группы и срезы](section-07-02.ru.html) | 4 | 12 |
| 8 | [10-01 · Разделение, регулярные выражения и изображения](section-10-01.ru.html) | 5 | 15 |
| 9 | [10-02 · Мини-диаграммы и внешние данные](section-10-02.ru.html) | 6 | 18 |
| 10 | [10-03 · Запросы, агрегация и сведение с QUERY](section-10-03.ru.html) | 5 | 15 |
| 11 | [10-04 · Финансовые данные, перевод и определение языка](section-10-04.ru.html) | 4 | 12 |

## Публикация на GitHub Pages

1. Загружайте в репозиторий не сам ZIP, а **содержимое** распакованного архива.
2. В корне репозитория должны лежать вместе `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` и `cover-manifest.json`.
3. В Settings → Pages репозитория выберите ветку и корневую папку, которые вы загрузили, как источник публикации.
4. Откройте реальный адрес Pages, который выдал GitHub. Имя пользователя и название репозитория не были предоставлены, поэтому публичный адрес в этом документе не придумывался.
5. Сохраняйте регистр символов в именах файлов. Все внутренние ссылки и пути к обложкам написаны относительными, чтобы работать и в подпути репозитория.

Загрузку на GitHub и публикацию выполняет пользователь самостоятельно.

## Создание обложек в Genspark → вставка в HTML

Каждая обложка имеет размер 1280×1280, квадрат 1:1. Всего 12 изображений: 1 для оглавления и 11 для глав.

1. Прикрепите 4 персонажа из папки `references/` отдельного набора промптов и создайте обложки по инструкциям из `prompts/`.
2. Сохраняйте файлы под заданными именами, например `cover-index.png`, `cover-09-01.png`. Принимаются также JPG и WebP с тем же базовым именем.
3. Упакуйте 12 изображений в ZIP и передайте Хару. Можно передать и часть файлов — соответствующие страницы будут обновлены по мере поступления.
4. Хару проверит целевые HTML по `cover-manifest.json` и вставит изображения обложек с alt, width и height. Различаются версии WebP для публикации и исходники; проверяется, чтобы полное изображение 1:1 не обрезалось.
5. Существующий текст, таблицы, формулы и викторины сохраняются; обновляются оглавление, пути к обложкам и набор файлов. Проверка экрана пропущена по указанию пользователя.

Сейчас вставлены **обложка оглавления и 11 обложек глав — всего 12**. Предоставленные исходные WebP 1280×1280 размещены в `assets/covers/` без пересжатия и обрезки. Загрузите вместе HTML и папку assets.
Точное соответствие имён файлов обложек и HTML указано в [cover-manifest.json](cover-manifest.json). Индивидуальные инструкции также есть в `docs/COVER_*.md`.
На изображениях не нарисованы заголовки, буквы, цифры, формулы и логотипы; заголовки выводятся в HTML.

## Практика и проверка

- Входные данные дополнительных примеров начинаются с ячейки A1 новой таблицы Google Sheets, выходные — с столбца H. Это самостоятельные практические задания.
- Сохранены считанные значения и реальные ссылки 66 исходных готовых примеров. Исходные таблицы показаны до 14-й строки; адреса ячеек и формулы смотрите по ссылкам.
- Названия пунктов унифицированы как пункт A, пункт B и пункт C.
- Из 201 новых примеров 150 формульных проверены в реальном Google Sheets. Исправлены 3 случая с типом числа в SPLIT, после чего проверка повторена.
- Реальные меню и остальные 51 внешнее подключение не проверялись. Проверка экрана пропущена по запросу пользователя.
- Результаты дат, случайных чисел, курсов акций, перевода и веб-данных зависят от времени запуска, прав доступа и предоставляемых сервисов. HTML — это демонстрационный воспроизводящий экран, а не сам движок Google Sheets.
- Результаты проверки функций, ссылок и комплекта онтологии и её объём — в [docs/QA.md](docs/QA.md), записи проверки реальных формул — в [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Браузерное хранилище и cookie не используются; состояние упражнений сбрасывается при обновлении страницы.

## Состав файлов

| Файл / папка | Назначение |
|---|---|
| index.html | Полное оглавление GitHub Pages |
| section-*.html | 11 учебных глав |
| assets/covers/ | Изображения 12 обложек, уже вставленных в HTML |
| cover-manifest.json | Соответствие исходных имён файлов обложек и целевых HTML |
| docs/COVER_*.md | Промпты 1280×1280 для Genspark |
| docs/IMG_*.md | Предоставленные персонажи и спецификация мест под изображения |
| docs/QA.md | Объём проверки и исключённые позиции |
| KG_00_registry.json | Реестр индекса знаний серии |

Автор: Ан Сансун (Ahn, Sang-Sun). Персонажи взяты из предоставленного пакета пользователя. Лицензия распространения и публичный адрес остаются на усмотрение публикующего.

---

<a id="vi"></a>

# Phòng thí nghiệm Google Sheets của Haru

Sách giáo khoa HTML tiếng Hàn giải thích quy trình gốc → xử lý → kết quả của Google Sheets dưới dạng bảng dữ liệu.
Thứ tự học: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
Gồm 1 mục lục, 11 chương, 67 mục học và 201 ví dụ bổ sung.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở trực tiếp bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bắt đầu

[Mở toàn bộ mục lục](index.vi.html)

Mở `index.html` trong thư mục đã giải nén. Tệp vào mặc định của GitHub Pages cũng là `index.html` viết thường. Không đổi tên thành `INDEX.html` vì đường dẫn vào mặc định có thể thay đổi.
Mã thực hành của mỗi chương nằm trong chính HTML của chương đó, không cần cài đặt, máy chủ, bước build hay CDN riêng. Sau khi chèn bìa, hãy lưu và đăng cả `assets/covers/`.

## Chương

| Thứ tự | Trang | Số mục | Ví dụ bổ sung |
|---|---|---:|---:|
| 1 | [09-01 · Từ tổng đến tổng hợp theo điều kiện](section-09-01.vi.html) | 9 | 27 |
| 2 | [09-02 · Xếp hạng, làm tròn và chỉnh chuỗi](section-09-02.vi.html) | 9 | 27 |
| 3 | [09-03 · Từ làm sạch văn bản đến tham chiếu và tìm kiếm](section-09-03.vi.html) | 8 | 24 |
| 4 | [09-04 · Tính ngày và danh sách động](section-09-04.vi.html) | 8 | 24 |
| 5 | [08-01 · Tham chiếu, mảng và điền một lần](section-08-01.vi.html) | 5 | 15 |
| 6 | [07-01 · Nhóm bằng Pivot và kiểm tra căn cứ](section-07-01.vi.html) | 4 | 12 |
| 7 | [07-02 · Biểu diễn Pivot, nhóm và slicer](section-07-02.vi.html) | 4 | 12 |
| 8 | [10-01 · Tách, regex và hình ảnh](section-10-01.vi.html) | 5 | 15 |
| 9 | [10-02 · Biểu đồ nhỏ và dữ liệu bên ngoài](section-10-02.vi.html) | 6 | 18 |
| 10 | [10-03 · Truy vấn, tổng hợp và gộp bằng QUERY](section-10-03.vi.html) | 5 | 15 |
| 11 | [10-04 · Dữ liệu tài chính, dịch và nhận diện ngôn ngữ](section-10-04.vi.html) | 4 | 12 |

## Đăng lên GitHub Pages

1. Hãy tải lên **nội dung** đã giải nén, không phải tệp ZIP, vào thư mục gốc của kho lưu trữ.
2. Ở thư mục gốc đặt cùng nhau `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` và `cover-manifest.json`.
3. Trong Settings → Pages của kho lưu trữ, chọn nhánh đã tải lên và thư mục gốc làm nơi đăng.
4. Truy cập bằng địa chỉ Pages thực tế do GitHub cấp. Vì chưa có tên người dùng và tên kho, tài liệu này không tự tạo địa chỉ công khai.
5. Giữ nguyên chữ hoa/thường của tên tệp. Mọi liên kết nội bộ và đường dẫn bìa đều dùng đường dẫn tương đối để hoạt động ở đường dẫn con của kho.

Việc tải lên và đăng lên GitHub do người dùng tự thực hiện.

## Làm bìa bằng Genspark → chèn vào HTML

Mỗi bìa là 1280×1280, tỉ lệ vuông 1:1. Có 1 bìa mục lục và 11 bìa chương, tổng cộng 12 bìa.

1. Đính kèm 4 ảnh nhân vật trong `references/` của bộ prompt riêng và làm bìa theo chỉ dẫn tương ứng trong `prompts/`.
2. Lưu theo đúng tên tệp đã định như `cover-index.png`, `cover-09-01.png`. Có thể nhận JPG hoặc WebP với cùng phần tên gốc.
3. Nén 12 ảnh bìa thành ZIP và gửi cho Haru. Có thể gửi trước một phần; các trang tương ứng vẫn được cập nhật.
4. Haru kiểm tra HTML đích theo `cover-manifest.json` và chèn ảnh bìa cùng alt, width, height. Phân biệt bản WebP triển khai với bản gốc và đảm bảo ảnh 1:1 không bị cắt.
5. Giữ nguyên nội dung, bảng, công thức và câu đố hiện có; cập nhật mục lục, đường dẫn bìa và bộ tệp. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.

Hiện trạng: **đã chèn xong 12 bìa — 1 mục lục và 11 chương**. Ảnh WebP 1280×1280 do người dùng cung cấp được đặt vào `assets/covers/` mà không nén lại hay cắt. Hãy tải lên cùng HTML và thư mục assets.
Ứng với từng tệp bìa và HTML đích, xem [cover-manifest.json](cover-manifest.json). Chỉ dẫn riêng từng bìa cũng có trong `docs/COVER_*.md`.
Ảnh không vẽ tiêu đề, chữ, số, công thức hay logo; tiêu đề được hiển thị bằng HTML.

## Thực hành và kiểm chứng

- Đầu vào của các ví dụ bổ sung bắt đầu từ A1 của một Google Sheets mới, đầu ra dùng từ cột H; là bài thực hành độc lập.
- Giữ nguyên 66 ví dụ hoàn chỉnh gốc cùng giá trị đã đọc và liên kết thực tế. Bảng gốc hiển thị đến hàng 14; địa chỉ ô và công thức gốc xem qua liên kết.
- Tên điểm được thống nhất thành điểm A, điểm B, điểm C.
- Trong 201 ví dụ mới, đã kiểm tra thực tế 150 ví dụ công thức trên Google Sheets. Đã sửa 3 trường hợp kiểu số của SPLIT và kiểm tra lại.
- Menu thực tế và 51 liên kết dịch vụ ngoài còn lại chưa được kiểm chứng. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.
- Kết quả của ngày tháng, số ngẫu nhiên, giá cổ phiếu, dịch và dữ liệu web thay đổi tùy thời điểm chạy, quyền truy cập và dịch vụ cung cấp. HTML là màn hình minh họa, không phải chính động cơ Google Sheets.
- Kết quả và phạm vi kiểm tra chức năng, liên kết và gói ontology xem tại [docs/QA.md](docs/QA.md); bản ghi kiểm tra công thức thực tế xem tại [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Không dùng bộ nhớ trình duyệt hay cookie; trạng thái luyện tập sẽ đặt lại khi làm mới trang.

## Tệp cấu thành

| Tệp·thư mục | Công dụng |
|---|---|
| index.html | Mục lục toàn bộ GitHub Pages |
| section-*.html | 11 chương học |
| assets/covers/ | Ảnh bìa 12 chương đã chèn xong |
| cover-manifest.json | Ánh xạ tên tệp bìa gốc với HTML đích |
| docs/COVER_*.md | Prompt bìa 1280×1280 cho Genspark |
| docs/IMG_*.md | Ảnh nhân vật được cung cấp và đặc tả vị trí ảnh |
| docs/QA.md | Phạm vi kiểm chứng và các mục loại trừ |
| KG_00_registry.json | Sổ đăng ký chỉ mục tri thức của loạt bài |

Sản xuất: Ahn Sangsun (Ahn, Sang-Sun). Các nhân vật sử dụng gói do người dùng cung cấp. Giấy phép phân phối và địa chỉ công khai được để lại cho người đăng quyết định.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Haru's Google Sheets Lab

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
It contains 1 table of contents, 11 chapters, 67 study items, and 201 extra examples.

## Languages

This series is available as the original Korean edition and 6 foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (and so on) to the end of the address to open that language directly.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Start

[Open full table of contents](index.en.html)

Open `index.html` in the unzipped folder. The default entry file for GitHub Pages is also the lowercase `index.html`. Do not rename it to `INDEX.html`, because the default entry path may change.
The practice code in each chapter is included in its own HTML, so no separate installation, server, build, or CDN is needed. After the covers are inserted, keep and publish `assets/covers/` as well.

## Chapter

| Order | Page | Item count | Extra examples |
|---|---|---:|---:|
| 1 | [09-01 · From totals to conditional aggregation](section-09-01.en.html) | 9 | 27 |
| 2 | [09-02 · Ranking, rounding, and text cleanup](section-09-02.en.html) | 9 | 27 |
| 3 | [09-03 · From text cleanup to references and lookup](section-09-03.en.html) | 8 | 24 |
| 4 | [09-04 · Date calculations and dynamic lists](section-09-04.en.html) | 8 | 24 |
| 5 | [08-01 · References, arrays, and filling in one go](section-08-01.en.html) | 5 | 15 |
| 6 | [07-01 · Grouping with pivots and checking the basis](section-07-01.en.html) | 4 | 12 |
| 7 | [07-02 · Pivot expressions, groups, and slicers](section-07-02.en.html) | 4 | 12 |
| 8 | [10-01 · Splitting, regular expressions, and images](section-10-01.en.html) | 5 | 15 |
| 9 | [10-02 · Small charts and external data](section-10-02.en.html) | 6 | 18 |
| 10 | [10-03 · Querying, aggregating, and combining with QUERY](section-10-03.en.html) | 5 | 15 |
| 11 | [10-04 · Financial data, translation, and language detection](section-10-04.en.html) | 4 | 12 |

## Publishing on GitHub Pages

1. Upload the **contents** of the unzipped folder to the repository root, not the ZIP file itself.
2. Place `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/`, and `cover-manifest.json` together at the root.
3. In the repository Settings → Pages, choose the branch and root folder you uploaded to as the publishing source.
4. Visit the actual Pages address that GitHub provides. Since no username or repository name was provided, no public address was made up in this document.
5. Keep the file name capitalization exactly as is. All internal links and cover paths are written as relative paths so they also work under a repository subpath.

GitHub uploading and publishing are done by you directly.

## Genspark cover creation → HTML insertion

Each cover is 1280×1280, a 1:1 square. There is 1 table of contents cover and 11 chapter covers, 12 in total.

1. Attach the 4 character images in the `references/` folder of the separate prompt bundle, and create each cover with the matching instruction in `prompts/`.
2. Save them under fixed file names such as `cover-index.png` and `cover-09-01.png`. JPG and WebP are accepted with the same stem.
3. Bundle the 12 images into a ZIP and send it to Haru. You can send only some first, and those pages can be updated first.
4. Haru checks the target HTML according to `cover-manifest.json` and inserts the cover image with its alt, width, and height. The WebP distribution copy is kept separate from the originals, and the marking ensures the full 1:1 image is not cropped.
5. Keep the existing text, tables, formulas, and quizzes, and update the table of contents, cover paths, and file bundle. Screen review is skipped per the user's instruction.

The current state is **table of contents 1 cover and chapters 11 covers, 12 covers in total, all inserted**. The user-supplied 1280×1280 WebP originals were placed in `assets/covers/` without recompression or cropping. Upload the HTML and assets folder together.
The exact mapping between cover files and the HTML is in [cover-manifest.json](cover-manifest.json). The individual instructions are also in `docs/COVER_*.md`.
The images do not draw titles, letters, numbers, formulas, or logos; titles are displayed in HTML.

## Practice and verification

- The input for the extra examples starts at A1 of a new Google Sheet, and the output uses column H onward; they are standalone practice exercises.
- The read values and actual links of the 66 original completed examples were preserved. The original table shows only the first 14 rows; check the original cell addresses and formulas through the link.
- Branch names were unified as Branch A, Branch B, and Branch C.
- Of the 201 new items, 150 formula examples were tested in an actual Google Sheet. Three SPLIT numeric type cases were corrected and retested.
- The actual menus and the remaining 51 external integrations are unverified. Actual screen review is skipped per the user's request.
- Results for dates, random numbers, stock prices, translation, and web data depend on the run time, permissions, and the service provided. The HTML is a demonstration replay screen, not the Google Sheets engine itself.
- Results and scope of the checks on features, links, and the ontology bundle are in [docs/QA.md](docs/QA.md), and the record of the actual formula checks is in [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Browser storage and cookies are not used; practice state resets when the page is refreshed.

## Contents

| File / folder | Purpose |
|---|---|
| index.html | Full GitHub Pages table of contents |
| section-*.html | 11 study chapters |
| assets/covers/ | The 12 cover images, with insertion completed |
| cover-manifest.json | Mapping of cover source file names to target HTML |
| docs/COVER_*.md | 1280×1280 cover prompts for Genspark |
| docs/IMG_*.md | Provided characters and image slot specifications |
| docs/QA.md | Verification scope and excluded items |
| KG_00_registry.json | Series knowledge index registry |

Created by Ahn, Sang-Sun (Ahn Sangsun). The characters use the user-provided package. Distribution license and public address are left as items for the publisher to decide.

---

<a id="en"></a>

# Haru's Google Sheets Lab

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
It contains 1 table of contents, 11 chapters, 67 study items, and 201 extra examples.

## Languages

This series is available as the original Korean edition and 6 foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (and so on) to the end of the address to open that language directly.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Start

[Open full table of contents](index.en.html)

Open `index.html` in the unzipped folder. The default entry file for GitHub Pages is also the lowercase `index.html`. Do not rename it to `INDEX.html`, because the default entry path may change.
The practice code in each chapter is included in its own HTML, so no separate installation, server, build, or CDN is needed. After the covers are inserted, keep and publish `assets/covers/` as well.

## Chapter

| Order | Page | Item count | Extra examples |
|---|---|---:|---:|
| 1 | [09-01 · From totals to conditional aggregation](section-09-01.en.html) | 9 | 27 |
| 2 | [09-02 · Ranking, rounding, and text cleanup](section-09-02.en.html) | 9 | 27 |
| 3 | [09-03 · From text cleanup to references and lookup](section-09-03.en.html) | 8 | 24 |
| 4 | [09-04 · Date calculations and dynamic lists](section-09-04.en.html) | 8 | 24 |
| 5 | [08-01 · References, arrays, and filling in one go](section-08-01.en.html) | 5 | 15 |
| 6 | [07-01 · Grouping with pivots and checking the basis](section-07-01.en.html) | 4 | 12 |
| 7 | [07-02 · Pivot expressions, groups, and slicers](section-07-02.en.html) | 4 | 12 |
| 8 | [10-01 · Splitting, regular expressions, and images](section-10-01.en.html) | 5 | 15 |
| 9 | [10-02 · Small charts and external data](section-10-02.en.html) | 6 | 18 |
| 10 | [10-03 · Querying, aggregating, and combining with QUERY](section-10-03.en.html) | 5 | 15 |
| 11 | [10-04 · Financial data, translation, and language detection](section-10-04.en.html) | 4 | 12 |

## Publishing on GitHub Pages

1. Upload the **contents** of the unzipped folder to the repository root, not the ZIP file itself.
2. Place `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/`, and `cover-manifest.json` together at the root.
3. In the repository Settings → Pages, choose the branch and root folder you uploaded to as the publishing source.
4. Visit the actual Pages address that GitHub provides. Since no username or repository name was provided, no public address was made up in this document.
5. Keep the file name capitalization exactly as is. All internal links and cover paths are written as relative paths so they also work under a repository subpath.

GitHub uploading and publishing are done by you directly.

## Genspark cover creation → HTML insertion

Each cover is 1280×1280, a 1:1 square. There is 1 table of contents cover and 11 chapter covers, 12 in total.

1. Attach the 4 character images in the `references/` folder of the separate prompt bundle, and create each cover with the matching instruction in `prompts/`.
2. Save them under fixed file names such as `cover-index.png` and `cover-09-01.png`. JPG and WebP are accepted with the same stem.
3. Bundle the 12 images into a ZIP and send it to Haru. You can send only some first, and those pages can be updated first.
4. Haru checks the target HTML according to `cover-manifest.json` and inserts the cover image with its alt, width, and height. The WebP distribution copy is kept separate from the originals, and the marking ensures the full 1:1 image is not cropped.
5. Keep the existing text, tables, formulas, and quizzes, and update the table of contents, cover paths, and file bundle. Screen review is skipped per the user's instruction.

The current state is **table of contents 1 cover and chapters 11 covers, 12 covers in total, all inserted**. The user-supplied 1280×1280 WebP originals were placed in `assets/covers/` without recompression or cropping. Upload the HTML and assets folder together.
The exact mapping between cover files and the HTML is in [cover-manifest.json](cover-manifest.json). The individual instructions are also in `docs/COVER_*.md`.
The images do not draw titles, letters, numbers, formulas, or logos; titles are displayed in HTML.

## Practice and verification

- The input for the extra examples starts at A1 of a new Google Sheet, and the output uses column H onward; they are standalone practice exercises.
- The read values and actual links of the 66 original completed examples were preserved. The original table shows only the first 14 rows; check the original cell addresses and formulas through the link.
- Branch names were unified as Branch A, Branch B, and Branch C.
- Of the 201 new items, 150 formula examples were tested in an actual Google Sheet. Three SPLIT numeric type cases were corrected and retested.
- The actual menus and the remaining 51 external integrations are unverified. Actual screen review is skipped per the user's request.
- Results for dates, random numbers, stock prices, translation, and web data depend on the run time, permissions, and the service provided. The HTML is a demonstration replay screen, not the Google Sheets engine itself.
- Results and scope of the checks on features, links, and the ontology bundle are in [docs/QA.md](docs/QA.md), and the record of the actual formula checks is in [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Browser storage and cookies are not used; practice state resets when the page is refreshed.

## Contents

| File / folder | Purpose |
|---|---|
| index.html | Full GitHub Pages table of contents |
| section-*.html | 11 study chapters |
| assets/covers/ | The 12 cover images, with insertion completed |
| cover-manifest.json | Mapping of cover source file names to target HTML |
| docs/COVER_*.md | 1280×1280 cover prompts for Genspark |
| docs/IMG_*.md | Provided characters and image slot specifications |
| docs/QA.md | Verification scope and excluded items |
| KG_00_registry.json | Series knowledge index registry |

Created by Ahn, Sang-Sun (Ahn Sangsun). The characters use the user-provided package. Distribution license and public address are left as items for the publisher to decide.

---

<a id="zh"></a>

# 小夏的 Google 表格实验室

用韩语 HTML 教材，以数据表说明谷歌表格的原始 → 处理 → 结果。
学习顺序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
包含 1 个目录、11 个章节、67 个学习项目、201 个补充示例。

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 开始

[打开完整目录](index.zh.html)

打开解压后文件夹中的 `index.html`。GitHub Pages 的默认入口文件也是小写的 `index.html`。若改名为 `INDEX.html`，默认入口路径可能失效，因此不要使用该名称。
每个章节的实习代码都包含在各自的 HTML 中，无需单独安装、服务器、构建或 CDN。插入封面后，请一并保存和发布 `assets/covers/`。

## 章节

| 顺序 | 页面 | 项目数 | 补充示例 |
|---|---|---:|---:|
| 1 | [09-01 · 从求和到条件汇总](section-09-01.zh.html) | 9 | 27 |
| 2 | [09-02 · 排名、取整与文本整理](section-09-02.zh.html) | 9 | 27 |
| 3 | [09-03 · 文本清理到引用与查找](section-09-03.zh.html) | 8 | 24 |
| 4 | [09-04 · 日期计算与动态列表](section-09-04.zh.html) | 8 | 24 |
| 5 | [08-01 · 引用、数组与一次性填充](section-08-01.zh.html) | 5 | 15 |
| 6 | [07-01 · 用数据透视表分组并核对依据](section-07-01.zh.html) | 4 | 12 |
| 7 | [07-02 · 数据透视表表达、分组与切片器](section-07-02.zh.html) | 4 | 12 |
| 8 | [10-01 · 拆分、正则与图片](section-10-01.zh.html) | 5 | 15 |
| 9 | [10-02 · 迷你图表与外部数据](section-10-02.zh.html) | 6 | 18 |
| 10 | [10-03 · 用 QUERY 查询、汇总与合并](section-10-03.zh.html) | 5 | 15 |
| 11 | [10-04 · 金融数据、翻译与语言检测](section-10-04.zh.html) | 4 | 12 |

## GitHub Pages 发布

1. 上传的是解压后的**内容**，而不是 ZIP 文件本身，请将其上传到仓库根目录。
2. 根目录应同时包含 `index.html`、`section-*.html`、`README.md`、`docs/`、`assets/` 与 `cover-manifest.json`。
3. 在仓库 Settings → Pages 中，选择已上传的分支和根文件夹作为发布目标。
4. 请通过 GitHub 提供的实际 Pages 地址访问。由于未提供用户名和仓库名，本文档未虚构公开地址。
5. 请保持文件名的大小写不变。所有内部链接和封面路径均使用相对路径，因此在仓库子路径下也能正常使用。

GitHub 上传与发布操作由用户自行完成。

## Genspark 封面制作 → 插入 HTML

每张封面为 1280×1280 的正方形（1:1），目录 1 张，章节 11 张，共 12 张。

1. 附上单独提示词包中 `references/` 的 4 张角色图，并使用 `prompts/` 中对应的指令制作封面。
2. 按固定文件名保存，如 `cover-index.png`、`cover-09-01.png`。JPG 与 WebP 也可使用相同的主文件名。
3. 把 12 张图片打包成 ZIP 交给 Haru。即使只先交付一部分，也可以从对应页面开始应用。
4. Haru 按照 `cover-manifest.json` 确认目标 HTML，并插入封面图片·alt·width·height。区分 WebP 发布版和原图，显示时保证 1:1 的完整图片不被裁切。
5. 保留原有正文、表格、公式与测验，并更新目录、封面路径和文件包。按用户指示，略过屏幕检查。

当前状态为**已完成目录 1 张、章节 11 张，共 12 张封面插入**。用户提供的 1280×1280 WebP 原件未经重新压缩或裁剪，已放入 `assets/covers/`。请将 HTML 与 assets 文件夹一并上传。
封面文件名与 HTML 的对应关系见 [cover-manifest.json](cover-manifest.json)。各图的单独指令也在 `docs/COVER_*.md` 中。
图片中不绘制标题、文字、数字、公式或标志，标题以 HTML 形式显示。

## 实习与验证

- 补充示例的输入从新 Google 表格的 A1 开始，输出从 H 列开始，为独立实习。
- 保留了原版完成示例 66 个的读取值与实际链接。原版表格仅显示前 14 行，原始单元格地址与公式请在链接中查看。
- 地点名称统一为 A地点、B地点、C地点。
- 新增 201 个中，已在实际 Google 表格中检验 150 个公式示例。修正了 SPLIT 的 3 处数字类型问题并重新检验。
- 实际菜单及其余 51 个外部连接未经验证。按用户要求，略过实际屏幕检查。
- 日期、随机数、股价、翻译与网页数据的结果会因运行时间、权限和提供的服务而异。HTML 是用于说明的重放画面，并非 Google 表格引擎本身。
- 功能、链接与本体论包的检查结果及范围见 [docs/QA.md](docs/QA.md)，实际公式检验记录见 [docs/native-formula-results.csv](docs/native-formula-results.csv)。
- 不使用浏览器存储或 Cookie，练习状态刷新后会重置。

## 构成文件

| 文件·文件夹 | 用途 |
|---|---|
| index.html | GitHub Pages 完整目录 |
| section-*.html | 11 个学习章节 |
| assets/covers/ | 已插入的 12 张封面图片 |
| cover-manifest.json | 封面原始文件名与目标 HTML 的对应表 |
| docs/COVER_*.md | Genspark 用 1280×1280 封面提示词 |
| docs/IMG_*.md | 所提供角色与图片位置的规范 |
| docs/QA.md | 验证范围及排除项目 |
| KG_00_registry.json | 系列知识索引登记簿 |

制作：Ahn Sangsun (Ahn, Sang-Sun)。角色使用了用户提供的素材包。发布许可证·公开地址留给发布者决定。

---

<a id="ja"></a>

# ハルの Google スプレッドシート研究室

Googleスプレッドシートの原本 → 処理 → 結果をデータテーブルで説明する韓国語HTML教材です。
学習順序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
目次1つ、チャプター11個、学習項目67個、追加例題201個を含みます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部メニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合はその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開きます。
- 言語版ファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 開始

[全体目次を開く](index.ja.html)

解凍したフォルダの`index.html`を開きます。GitHub Pagesの既定の入口ファイルも小文字の`index.html`です。`INDEX.html`に変えると既定の入口パスが変わる可能性があるため使用しません。
各チャプターの実習コードは独自のHTMLに含まれており、別途インストール・サーバー・ビルド・CDNは不要です。表紙の挿入後は`assets/covers/`も一緒に保管・公開します。

## チャプター

| 順序 | ページ | 項目数 | 追加例題 |
|---|---|---:|---:|
| 1 | [09-01 · 合計から条件別集計まで](section-09-01.ja.html) | 9 | 27 |
| 2 | [09-02 · 順位・四捨五入と文字列の整え方](section-09-02.ja.html) | 9 | 27 |
| 3 | [09-03 · 文字の整理から参照・検索まで](section-09-03.ja.html) | 8 | 24 |
| 4 | [09-04 · 日付計算と動的リスト](section-09-04.ja.html) | 8 | 24 |
| 5 | [08-01 · 参照・配列・一括入力](section-08-01.ja.html) | 5 | 15 |
| 6 | [07-01 · ピボットでまとめて根拠を確認](section-07-01.ja.html) | 4 | 12 |
| 7 | [07-02 · ピボットの表現・グループ・スライサー](section-07-02.ja.html) | 4 | 12 |
| 8 | [10-01 · 分割・正規表現・画像](section-10-01.ja.html) | 5 | 15 |
| 9 | [10-02 · 小さなグラフと外部データ](section-10-02.ja.html) | 6 | 18 |
| 10 | [10-03 · QUERYで照会・集計・取りまとめ](section-10-03.ja.html) | 5 | 15 |
| 11 | [10-04 · 金融データ・翻訳・言語判定](section-10-04.ja.html) | 4 | 12 |

## GitHub Pagesへの公開

1. ZIPそのものではなく、解凍した**中身**をリポジトリのルートにアップロードします。
2. ルートに`index.html`、`section-*.html`、`README.md`、`docs/`、`assets/`、`cover-manifest.json`を一緒に置きます。
3. リポジトリのSettings → Pagesで、アップロードしたブランチとルートフォルダを公開対象に選びます。
4. GitHubが発行した実際のPagesアドレスにアクセスします。ユーザー名・リポジトリ名が提供されていないため、この文書では公開アドレスを勝手に作成していません。
5. ファイル名の大文字・小文字はそのまま保ちます。すべての内部リンクと表紙のパスは、リポジトリのサブパスでも使えるように相対パスで書いています。

GitHubへのアップロード・公開作業はユーザーが直接行います。

## Gensparkで表紙を作成 → HTMLへ挿入

各表紙は1280×1280の正方形（1:1）です。目次1枚とチャプター11枚、合計12枚です。

1. 別のプロンプトセットの`references/`にあるキャラクター4枚を添付し、`prompts/`の該当指示文で表紙を作成します。
2. `cover-index.png`、`cover-09-01.png`のように決められたファイル名で保存します。JPG・WebPも同じstemで受け取ります。
3. 画像12枚をZIPにまとめてハルに渡します。一部だけ先に渡しても、そのページから反映できます。
4. ハルが`cover-manifest.json`に従って対象HTMLを確認し、表紙画像・alt・width・heightを挿入します。WebPの配布版と原本を区別し、1:1の全体画像が切れないように表示します。
5. 既存の本文・表・数式・クイズは維持し、目次・表紙のパス・ファイルの束を更新します。画面の検収はユーザーの指示により省略します。

現在は**目次1枚・チャプター11枚、合計12枚の表紙挿入が完了**した状態です。ユーザーが提供した1280×1280のWebP原本を再圧縮も切り抜きもせず、`assets/covers/`に配置しました。HTMLとassetsフォルダを一緒にアップロードしてください。
表紙ファイル名とHTMLの正確な対応は[cover-manifest.json](cover-manifest.json)にあります。個別の指示文は`docs/COVER_*.md`にもあります。
画像には題名・文字・数字・数式・ロゴを描かず、題名はHTMLで表示します。

## 実習と検証

- 追加例題の入力は新しいGoogleシートのA1から、出力はH列から使う独立した実習です。
- 元の完成例題66個の読み取った値と実際のリンクを保存しました。元の表は先頭14行まで表示し、元のセル番地・数式はリンクで確認します。
- 拠点名はA拠点・B拠点・C拠点に統一しました。
- 新規201個のうち150個の数式例題を実際のGoogleシートで検査しました。SPLITの数値型3件を修正し、再検査しました。
- 実際のメニュー・残り外部連携51個は未検証です。実際の画面検収はユーザーの要請により省略します。
- 日付・乱数・株価・翻訳・ウェブデータの結果は、実行時点・権限・提供サービスによって変わります。HTMLは説明用の再生画面であり、Googleシートのエンジンそのものではありません。
- 機能・リンク・オントロジーの束の検査結果と範囲は[docs/QA.md](docs/QA.md)、実際の数式検査記録は[docs/native-formula-results.csv](docs/native-formula-results.csv)にあります。
- ブラウザのストレージ・クッキーは使わず、練習の状態はページを再読み込みすると初期化されます。

## 構成ファイル

| ファイル・フォルダ | 用途 |
|---|---|
| index.html | GitHub Pages全体目次 |
| section-*.html | 11個の学習チャプター |
| assets/covers/ | 挿入が完了した12枚の表紙画像 |
| cover-manifest.json | 表紙の元のファイル名と対象HTMLの対応表 |
| docs/COVER_*.md | Genspark用の1280×1280表紙プロンプト |
| docs/IMG_*.md | 提供キャラクターと画像枠の仕様 |
| docs/QA.md | 検証範囲と対象外項目 |
| KG_00_registry.json | シリーズ知識索引の登録簿 |

制作：安相善（Ahn, Sang-Sun）。キャラクターはユーザー提供のパッケージを使用しました。配布ライセンスと公開アドレスは、公開者が決める項目として残しています。

---

<a id="uz"></a>

# Harunning Google Sheets laboratoriyasi

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
U jadvalda 1 ta mundarija, 11 ta bob, 67 ta o‘quv bandi va 201 ta qo‘shimcha misol bor.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tildagi nashr sifatida ko‘riladi.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki o‘ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys tilidagi sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, u to‘g‘ridan-to‘g‘ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha til to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Boshlash

[To‘liq mundarijani ochish](index.uz.html)

Arxivdan chiqarilgan papkadagi `index.html` faylini oching. GitHub Pages ning standart kirish fayli ham kichik harfli `index.html`. `INDEX.html` deb nomlasangiz, standart kirish manzili o‘zgarishi mumkin, shuning uchun ishlatmang.
Har bir bobning amaliy kodi o‘z HTML faylida joylashgan, alohida o‘rnatish, server, build yoki CDN kerak emas. Muqovalar joylashtirilgandan keyin `assets/covers/` ham birga saqlanadi va joylashtiriladi.

## Bob

| Tartib | Sahifa | Bandlar soni | Qo‘shimcha misollar |
|---|---|---:|---:|
| 1 | [09-01 · Yig‘indidan shartli jamlashgacha](section-09-01.uz.html) | 9 | 27 |
| 2 | [09-02 · Reyting, yaxlitlash va matnni tozalash](section-09-02.uz.html) | 9 | 27 |
| 3 | [09-03 · Matnni tozalashdan havola va qidiruvgacha](section-09-03.uz.html) | 8 | 24 |
| 4 | [09-04 · Sana hisoblari va dinamik ro‘yxat](section-09-04.uz.html) | 8 | 24 |
| 5 | [08-01 · Havolalar, massivlar va bir martada to‘ldirish](section-08-01.uz.html) | 5 | 15 |
| 6 | [07-01 · Pivot bilan guruhlash va asosni tekshirish](section-07-01.uz.html) | 4 | 12 |
| 7 | [07-02 · Pivot ifodalari, guruhlash va slayserlar](section-07-02.uz.html) | 4 | 12 |
| 8 | [10-01 · Bo‘lish, regex va rasmlar](section-10-01.uz.html) | 5 | 15 |
| 9 | [10-02 · Kichik diagrammalar va tashqi ma’lumotlar](section-10-02.uz.html) | 6 | 18 |
| 10 | [10-03 · QUERY bilan so‘rov, jamlash va yig‘ish](section-10-03.uz.html) | 5 | 15 |
| 11 | [10-04 · Moliyaviy ma’lumotlar, tarjima va til aniqlash](section-10-04.uz.html) | 4 | 12 |

## GitHub Pages’ga joylash

1. ZIP faylning o‘zini emas, arxivdan chiqarilgan **mazmunini** repozitoriy ildiziga yuklang.
2. Ildizda `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` va `cover-manifest.json` birga turishi kerak.
3. Repozitoriy Settings → Pages bo‘limida yuklangan tarmoq va ildiz papkasini joylash manbai sifatida tanlang.
4. GitHub bergan haqiqiy Pages manziliga kiring. Foydalanuvchi nomi va repozitoriy nomi berilmagani uchun bu hujjatda ochiq manzil o‘ylab topilmagan.
5. Fayl nomlarining katta-kichik harflari saqlanadi. Barcha ichki havolalar va muqova yo‘llari repozitoriy ichki yo‘lida ham ishlashi uchun nisbiy yo‘l bilan yozilgan.

GitHub’ga yuklash va joylash ishlarini foydalanuvchining o‘zi bajaradi.

## Genspark bilan muqova yaratish → HTML’ga joylash

Har bir muqova 1280×1280, kvadrat 1:1. Mundarija uchun 1 ta va 11 ta bob uchun, jami 12 ta muqova.

1. Alohida prompt to‘plamidagi `references/` dan 4 ta personaj rasmini biriktirib, `prompts/` dagi tegishli ko‘rsatmalar bilan muqova yarating.
2. `cover-index.png`, `cover-09-01.png` kabi belgilangan fayl nomlari bilan saqlang. JPG yoki WebP ham xuddi shu stem bilan qabul qilinadi.
3. 12 ta rasmni ZIP qilib Haruga yuboring. Avval bir qismini yuborsangiz, o‘sha sahifalardan boshlab aks ettirish mumkin.
4. Haru `cover-manifest.json` bo‘yicha tegishli HTML larni tekshiradi va muqova rasmi, alt, width va height ni joylaydi. WebP joylashtirish nusxasi va asl nusxa farqlanadi hamda 1:1 to‘liq rasm kesilmasligi belgilanadi.
5. Mavjud matn, jadval, formula va testlar saqlanadi; mundarija, muqova yo‘llari va fayl to‘plami yangilanadi. Ekran tekshiruvi foydalanuvchi ko‘rsatmasiga ko‘ra o‘tkazib yuboriladi.

Hozircha **mundarija 1 ta, bob 11 ta, jami 12 ta muqova joylashtirilgan** holatda. Foydalanuvchi bergan 1280×1280 WebP asl nusxalari qayta siqilmasdan va kesilmasdan `assets/covers/` ga joylashtirilgan. HTML va assets papkasini birga yuklang.
Muqova fayl nomlari va HTML ga aniq moslik [cover-manifest.json](cover-manifest.json) da. Alohida ko‘rsatmalar `docs/COVER_*.md` da ham bor.
Rasmlarga sarlavha, matn, raqam, formula yoki logotip chizilmagan; sarlavhalar HTML orqali ko‘rsatiladi.

## Amaliyot va tekshiruv

- Qo‘shimcha misollarning kiritish qismi yangi Google Sheets da A1 dan, chiqish qismi H ustunidan boshlanadi va ular mustaqil amaliyotlar.
- Asl tayyor 66 ta misolning o‘qilgan qiymatlari va haqiqiy havolalari saqlangan. Asl jadval birinchi 14 qatorgacha ko‘rsatiladi; asl katak manzillari va formulalar havolada ko‘riladi.
- Hudud nomlari A hudud, B hudud, C hudud shaklida yagona qilingan.
- Yangi 201 ta misolning 150 tasi haqiqiy Google Sheets da formula sifatida tekshirildi. SPLIT ning 3 ta raqamli tur xatosi tuzatilib, qayta tekshirildi.
- Haqiqiy menyular va qolgan 51 ta tashqi integratsiya tekshirilmagan. Ekran tekshiruvi foydalanuvchi so‘rovi bilan o‘tkazib yuborilgan.
- Sana, tasodifiy sonlar, aksiya kurslari, tarjima va veb ma’lumotlari natijalari bajarilish vaqti, ruxsatlar va xizmat turiga qarab farq qilishi mumkin. HTML tushuntirish uchun qayta ijro ko‘rinishi; Google Sheets mexanizmi emas.
- Funksiya, havola va ontologiya to‘plami tekshiruvi natijalari va doirasi [docs/QA.md](docs/QA.md) da, haqiqiy formula tekshiruvi yozuvlari [docs/native-formula-results.csv](docs/native-formula-results.csv) da.
- Brauzer xotirasi yoki cookie ishlatilmaydi; mashq holati sahifa yangilanganda tiklanadi.

## Tarkib fayllari

| Fayl va papka | Vazifasi |
|---|---|
| index.html | GitHub Pages uchun to‘liq mundarija |
| section-*.html | 11 ta o‘quv bobi |
| assets/covers/ | Joylashtirilgan 12 ta muqova rasmi |
| cover-manifest.json | Muqova asl fayl nomlari va maqsad HTML xaritasi |
| docs/COVER_*.md | Genspark uchun 1280×1280 muqova promptlari |
| docs/IMG_*.md | Berilgan personajlar va rasm joylari spetsifikatsiyasi |
| docs/QA.md | Tekshiruv doirasi va istisno qilingan bandlar |
| KG_00_registry.json | Seriya bilimlar indeksi ro‘yxati |

Muallif: Ahn Sangsun (Ahn, Sang-Sun). Qahramonlar foydalanuvchi taqdim etgan paketdan olingan. Tarqatish litsenziyasi va ochiq manzil nashr etuvchi belgilaydigan band sifatida qoldirildi.

---

<a id="ru"></a>

# Лаборатория Google Таблиц Хару

Русскоязычная версия HTML-пособия: исходные данные → обработка → результат в таблицах по Google Таблицам.
Порядок изучения: **РАЗДЕЛ 09 → РАЗДЕЛ 08 → РАЗДЕЛ 07 → РАЗДЕЛ 10**.
Оглавление: 1 раздел, 11 глав, 67 учебных пунктов и 201 дополнительный пример.

## Язык

Эту серию можно читать на корейском оригинале и на 6 языковых версиях.

- Как выбрать: в верхнем меню нажмите поле выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на соответствующем языке. Если открыт адрес языковой версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Начало

[Открыть полное оглавление](index.ru.html)

Откройте `index.html` в распакованной папке. Файл входа по умолчанию для GitHub Pages — `index.html` в нижнем регистре. Не переименовывайте его в `INDEX.html`, так как это может изменить путь входа по умолчанию.
Практический код каждой главы включён в её собственный HTML, поэтому не нужны отдельная установка, сервер, сборка или CDN. После вставки обложек храните и публикуйте также `assets/covers/`.

## Глава

| Порядок | Страница | Число пунктов | Доп. примеры |
|---|---|---:|---:|
| 1 | [09-01 · От суммы до условных итогов](section-09-01.ru.html) | 9 | 27 |
| 2 | [09-02 · Ранги, округление и очистка строк](section-09-02.ru.html) | 9 | 27 |
| 3 | [09-03 · От очистки текста до ссылок и поиска](section-09-03.ru.html) | 8 | 24 |
| 4 | [09-04 · Расчёт дат и динамические списки](section-09-04.ru.html) | 8 | 24 |
| 5 | [08-01 · Ссылки, массивы и заполнение разом](section-08-01.ru.html) | 5 | 15 |
| 6 | [07-01 · Группировка в сводной таблице и проверка источника](section-07-01.ru.html) | 4 | 12 |
| 7 | [07-02 · Представление сводной таблицы, группы и срезы](section-07-02.ru.html) | 4 | 12 |
| 8 | [10-01 · Разделение, регулярные выражения и изображения](section-10-01.ru.html) | 5 | 15 |
| 9 | [10-02 · Мини-диаграммы и внешние данные](section-10-02.ru.html) | 6 | 18 |
| 10 | [10-03 · Запросы, агрегация и сведение с QUERY](section-10-03.ru.html) | 5 | 15 |
| 11 | [10-04 · Финансовые данные, перевод и определение языка](section-10-04.ru.html) | 4 | 12 |

## Публикация на GitHub Pages

1. Загружайте в репозиторий не сам ZIP, а **содержимое** распакованного архива.
2. В корне репозитория должны лежать вместе `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` и `cover-manifest.json`.
3. В Settings → Pages репозитория выберите ветку и корневую папку, которые вы загрузили, как источник публикации.
4. Откройте реальный адрес Pages, который выдал GitHub. Имя пользователя и название репозитория не были предоставлены, поэтому публичный адрес в этом документе не придумывался.
5. Сохраняйте регистр символов в именах файлов. Все внутренние ссылки и пути к обложкам написаны относительными, чтобы работать и в подпути репозитория.

Загрузку на GitHub и публикацию выполняет пользователь самостоятельно.

## Создание обложек в Genspark → вставка в HTML

Каждая обложка имеет размер 1280×1280, квадрат 1:1. Всего 12 изображений: 1 для оглавления и 11 для глав.

1. Прикрепите 4 персонажа из папки `references/` отдельного набора промптов и создайте обложки по инструкциям из `prompts/`.
2. Сохраняйте файлы под заданными именами, например `cover-index.png`, `cover-09-01.png`. Принимаются также JPG и WebP с тем же базовым именем.
3. Упакуйте 12 изображений в ZIP и передайте Хару. Можно передать и часть файлов — соответствующие страницы будут обновлены по мере поступления.
4. Хару проверит целевые HTML по `cover-manifest.json` и вставит изображения обложек с alt, width и height. Различаются версии WebP для публикации и исходники; проверяется, чтобы полное изображение 1:1 не обрезалось.
5. Существующий текст, таблицы, формулы и викторины сохраняются; обновляются оглавление, пути к обложкам и набор файлов. Проверка экрана пропущена по указанию пользователя.

Сейчас вставлены **обложка оглавления и 11 обложек глав — всего 12**. Предоставленные исходные WebP 1280×1280 размещены в `assets/covers/` без пересжатия и обрезки. Загрузите вместе HTML и папку assets.
Точное соответствие имён файлов обложек и HTML указано в [cover-manifest.json](cover-manifest.json). Индивидуальные инструкции также есть в `docs/COVER_*.md`.
На изображениях не нарисованы заголовки, буквы, цифры, формулы и логотипы; заголовки выводятся в HTML.

## Практика и проверка

- Входные данные дополнительных примеров начинаются с ячейки A1 новой таблицы Google Sheets, выходные — с столбца H. Это самостоятельные практические задания.
- Сохранены считанные значения и реальные ссылки 66 исходных готовых примеров. Исходные таблицы показаны до 14-й строки; адреса ячеек и формулы смотрите по ссылкам.
- Названия пунктов унифицированы как пункт A, пункт B и пункт C.
- Из 201 новых примеров 150 формульных проверены в реальном Google Sheets. Исправлены 3 случая с типом числа в SPLIT, после чего проверка повторена.
- Реальные меню и остальные 51 внешнее подключение не проверялись. Проверка экрана пропущена по запросу пользователя.
- Результаты дат, случайных чисел, курсов акций, перевода и веб-данных зависят от времени запуска, прав доступа и предоставляемых сервисов. HTML — это демонстрационный воспроизводящий экран, а не сам движок Google Sheets.
- Результаты проверки функций, ссылок и комплекта онтологии и её объём — в [docs/QA.md](docs/QA.md), записи проверки реальных формул — в [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Браузерное хранилище и cookie не используются; состояние упражнений сбрасывается при обновлении страницы.

## Состав файлов

| Файл / папка | Назначение |
|---|---|
| index.html | Полное оглавление GitHub Pages |
| section-*.html | 11 учебных глав |
| assets/covers/ | Изображения 12 обложек, уже вставленных в HTML |
| cover-manifest.json | Соответствие исходных имён файлов обложек и целевых HTML |
| docs/COVER_*.md | Промпты 1280×1280 для Genspark |
| docs/IMG_*.md | Предоставленные персонажи и спецификация мест под изображения |
| docs/QA.md | Объём проверки и исключённые позиции |
| KG_00_registry.json | Реестр индекса знаний серии |

Автор: Ан Сансун (Ahn, Sang-Sun). Персонажи взяты из предоставленного пакета пользователя. Лицензия распространения и публичный адрес остаются на усмотрение публикующего.

---

<a id="vi"></a>

# Phòng thí nghiệm Google Sheets của Haru

Sách giáo khoa HTML tiếng Hàn giải thích quy trình gốc → xử lý → kết quả của Google Sheets dưới dạng bảng dữ liệu.
Thứ tự học: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
Gồm 1 mục lục, 11 chương, 67 mục học và 201 ví dụ bổ sung.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở trực tiếp bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bắt đầu

[Mở toàn bộ mục lục](index.vi.html)

Mở `index.html` trong thư mục đã giải nén. Tệp vào mặc định của GitHub Pages cũng là `index.html` viết thường. Không đổi tên thành `INDEX.html` vì đường dẫn vào mặc định có thể thay đổi.
Mã thực hành của mỗi chương nằm trong chính HTML của chương đó, không cần cài đặt, máy chủ, bước build hay CDN riêng. Sau khi chèn bìa, hãy lưu và đăng cả `assets/covers/`.

## Chương

| Thứ tự | Trang | Số mục | Ví dụ bổ sung |
|---|---|---:|---:|
| 1 | [09-01 · Từ tổng đến tổng hợp theo điều kiện](section-09-01.vi.html) | 9 | 27 |
| 2 | [09-02 · Xếp hạng, làm tròn và chỉnh chuỗi](section-09-02.vi.html) | 9 | 27 |
| 3 | [09-03 · Từ làm sạch văn bản đến tham chiếu và tìm kiếm](section-09-03.vi.html) | 8 | 24 |
| 4 | [09-04 · Tính ngày và danh sách động](section-09-04.vi.html) | 8 | 24 |
| 5 | [08-01 · Tham chiếu, mảng và điền một lần](section-08-01.vi.html) | 5 | 15 |
| 6 | [07-01 · Nhóm bằng Pivot và kiểm tra căn cứ](section-07-01.vi.html) | 4 | 12 |
| 7 | [07-02 · Biểu diễn Pivot, nhóm và slicer](section-07-02.vi.html) | 4 | 12 |
| 8 | [10-01 · Tách, regex và hình ảnh](section-10-01.vi.html) | 5 | 15 |
| 9 | [10-02 · Biểu đồ nhỏ và dữ liệu bên ngoài](section-10-02.vi.html) | 6 | 18 |
| 10 | [10-03 · Truy vấn, tổng hợp và gộp bằng QUERY](section-10-03.vi.html) | 5 | 15 |
| 11 | [10-04 · Dữ liệu tài chính, dịch và nhận diện ngôn ngữ](section-10-04.vi.html) | 4 | 12 |

## Đăng lên GitHub Pages

1. Hãy tải lên **nội dung** đã giải nén, không phải tệp ZIP, vào thư mục gốc của kho lưu trữ.
2. Ở thư mục gốc đặt cùng nhau `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` và `cover-manifest.json`.
3. Trong Settings → Pages của kho lưu trữ, chọn nhánh đã tải lên và thư mục gốc làm nơi đăng.
4. Truy cập bằng địa chỉ Pages thực tế do GitHub cấp. Vì chưa có tên người dùng và tên kho, tài liệu này không tự tạo địa chỉ công khai.
5. Giữ nguyên chữ hoa/thường của tên tệp. Mọi liên kết nội bộ và đường dẫn bìa đều dùng đường dẫn tương đối để hoạt động ở đường dẫn con của kho.

Việc tải lên và đăng lên GitHub do người dùng tự thực hiện.

## Làm bìa bằng Genspark → chèn vào HTML

Mỗi bìa là 1280×1280, tỉ lệ vuông 1:1. Có 1 bìa mục lục và 11 bìa chương, tổng cộng 12 bìa.

1. Đính kèm 4 ảnh nhân vật trong `references/` của bộ prompt riêng và làm bìa theo chỉ dẫn tương ứng trong `prompts/`.
2. Lưu theo đúng tên tệp đã định như `cover-index.png`, `cover-09-01.png`. Có thể nhận JPG hoặc WebP với cùng phần tên gốc.
3. Nén 12 ảnh bìa thành ZIP và gửi cho Haru. Có thể gửi trước một phần; các trang tương ứng vẫn được cập nhật.
4. Haru kiểm tra HTML đích theo `cover-manifest.json` và chèn ảnh bìa cùng alt, width, height. Phân biệt bản WebP triển khai với bản gốc và đảm bảo ảnh 1:1 không bị cắt.
5. Giữ nguyên nội dung, bảng, công thức và câu đố hiện có; cập nhật mục lục, đường dẫn bìa và bộ tệp. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.

Hiện trạng: **đã chèn xong 12 bìa — 1 mục lục và 11 chương**. Ảnh WebP 1280×1280 do người dùng cung cấp được đặt vào `assets/covers/` mà không nén lại hay cắt. Hãy tải lên cùng HTML và thư mục assets.
Ứng với từng tệp bìa và HTML đích, xem [cover-manifest.json](cover-manifest.json). Chỉ dẫn riêng từng bìa cũng có trong `docs/COVER_*.md`.
Ảnh không vẽ tiêu đề, chữ, số, công thức hay logo; tiêu đề được hiển thị bằng HTML.

## Thực hành và kiểm chứng

- Đầu vào của các ví dụ bổ sung bắt đầu từ A1 của một Google Sheets mới, đầu ra dùng từ cột H; là bài thực hành độc lập.
- Giữ nguyên 66 ví dụ hoàn chỉnh gốc cùng giá trị đã đọc và liên kết thực tế. Bảng gốc hiển thị đến hàng 14; địa chỉ ô và công thức gốc xem qua liên kết.
- Tên điểm được thống nhất thành điểm A, điểm B, điểm C.
- Trong 201 ví dụ mới, đã kiểm tra thực tế 150 ví dụ công thức trên Google Sheets. Đã sửa 3 trường hợp kiểu số của SPLIT và kiểm tra lại.
- Menu thực tế và 51 liên kết dịch vụ ngoài còn lại chưa được kiểm chứng. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.
- Kết quả của ngày tháng, số ngẫu nhiên, giá cổ phiếu, dịch và dữ liệu web thay đổi tùy thời điểm chạy, quyền truy cập và dịch vụ cung cấp. HTML là màn hình minh họa, không phải chính động cơ Google Sheets.
- Kết quả và phạm vi kiểm tra chức năng, liên kết và gói ontology xem tại [docs/QA.md](docs/QA.md); bản ghi kiểm tra công thức thực tế xem tại [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Không dùng bộ nhớ trình duyệt hay cookie; trạng thái luyện tập sẽ đặt lại khi làm mới trang.

## Tệp cấu thành

| Tệp·thư mục | Công dụng |
|---|---|
| index.html | Mục lục toàn bộ GitHub Pages |
| section-*.html | 11 chương học |
| assets/covers/ | Ảnh bìa 12 chương đã chèn xong |
| cover-manifest.json | Ánh xạ tên tệp bìa gốc với HTML đích |
| docs/COVER_*.md | Prompt bìa 1280×1280 cho Genspark |
| docs/IMG_*.md | Ảnh nhân vật được cung cấp và đặc tả vị trí ảnh |
| docs/QA.md | Phạm vi kiểm chứng và các mục loại trừ |
| KG_00_registry.json | Sổ đăng ký chỉ mục tri thức của loạt bài |

Sản xuất: Ahn Sangsun (Ahn, Sang-Sun). Các nhân vật sử dụng gói do người dùng cung cấp. Giấy phép phân phối và địa chỉ công khai được để lại cho người đăng quyết định.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 小夏的 Google 表格实验室

用韩语 HTML 教材，以数据表说明谷歌表格的原始 → 处理 → 结果。
学习顺序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
包含 1 个目录、11 个章节、67 个学习项目、201 个补充示例。

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 开始

[打开完整目录](index.zh.html)

打开解压后文件夹中的 `index.html`。GitHub Pages 的默认入口文件也是小写的 `index.html`。若改名为 `INDEX.html`，默认入口路径可能失效，因此不要使用该名称。
每个章节的实习代码都包含在各自的 HTML 中，无需单独安装、服务器、构建或 CDN。插入封面后，请一并保存和发布 `assets/covers/`。

## 章节

| 顺序 | 页面 | 项目数 | 补充示例 |
|---|---|---:|---:|
| 1 | [09-01 · 从求和到条件汇总](section-09-01.zh.html) | 9 | 27 |
| 2 | [09-02 · 排名、取整与文本整理](section-09-02.zh.html) | 9 | 27 |
| 3 | [09-03 · 文本清理到引用与查找](section-09-03.zh.html) | 8 | 24 |
| 4 | [09-04 · 日期计算与动态列表](section-09-04.zh.html) | 8 | 24 |
| 5 | [08-01 · 引用、数组与一次性填充](section-08-01.zh.html) | 5 | 15 |
| 6 | [07-01 · 用数据透视表分组并核对依据](section-07-01.zh.html) | 4 | 12 |
| 7 | [07-02 · 数据透视表表达、分组与切片器](section-07-02.zh.html) | 4 | 12 |
| 8 | [10-01 · 拆分、正则与图片](section-10-01.zh.html) | 5 | 15 |
| 9 | [10-02 · 迷你图表与外部数据](section-10-02.zh.html) | 6 | 18 |
| 10 | [10-03 · 用 QUERY 查询、汇总与合并](section-10-03.zh.html) | 5 | 15 |
| 11 | [10-04 · 金融数据、翻译与语言检测](section-10-04.zh.html) | 4 | 12 |

## GitHub Pages 发布

1. 上传的是解压后的**内容**，而不是 ZIP 文件本身，请将其上传到仓库根目录。
2. 根目录应同时包含 `index.html`、`section-*.html`、`README.md`、`docs/`、`assets/` 与 `cover-manifest.json`。
3. 在仓库 Settings → Pages 中，选择已上传的分支和根文件夹作为发布目标。
4. 请通过 GitHub 提供的实际 Pages 地址访问。由于未提供用户名和仓库名，本文档未虚构公开地址。
5. 请保持文件名的大小写不变。所有内部链接和封面路径均使用相对路径，因此在仓库子路径下也能正常使用。

GitHub 上传与发布操作由用户自行完成。

## Genspark 封面制作 → 插入 HTML

每张封面为 1280×1280 的正方形（1:1），目录 1 张，章节 11 张，共 12 张。

1. 附上单独提示词包中 `references/` 的 4 张角色图，并使用 `prompts/` 中对应的指令制作封面。
2. 按固定文件名保存，如 `cover-index.png`、`cover-09-01.png`。JPG 与 WebP 也可使用相同的主文件名。
3. 把 12 张图片打包成 ZIP 交给 Haru。即使只先交付一部分，也可以从对应页面开始应用。
4. Haru 按照 `cover-manifest.json` 确认目标 HTML，并插入封面图片·alt·width·height。区分 WebP 发布版和原图，显示时保证 1:1 的完整图片不被裁切。
5. 保留原有正文、表格、公式与测验，并更新目录、封面路径和文件包。按用户指示，略过屏幕检查。

当前状态为**已完成目录 1 张、章节 11 张，共 12 张封面插入**。用户提供的 1280×1280 WebP 原件未经重新压缩或裁剪，已放入 `assets/covers/`。请将 HTML 与 assets 文件夹一并上传。
封面文件名与 HTML 的对应关系见 [cover-manifest.json](cover-manifest.json)。各图的单独指令也在 `docs/COVER_*.md` 中。
图片中不绘制标题、文字、数字、公式或标志，标题以 HTML 形式显示。

## 实习与验证

- 补充示例的输入从新 Google 表格的 A1 开始，输出从 H 列开始，为独立实习。
- 保留了原版完成示例 66 个的读取值与实际链接。原版表格仅显示前 14 行，原始单元格地址与公式请在链接中查看。
- 地点名称统一为 A地点、B地点、C地点。
- 新增 201 个中，已在实际 Google 表格中检验 150 个公式示例。修正了 SPLIT 的 3 处数字类型问题并重新检验。
- 实际菜单及其余 51 个外部连接未经验证。按用户要求，略过实际屏幕检查。
- 日期、随机数、股价、翻译与网页数据的结果会因运行时间、权限和提供的服务而异。HTML 是用于说明的重放画面，并非 Google 表格引擎本身。
- 功能、链接与本体论包的检查结果及范围见 [docs/QA.md](docs/QA.md)，实际公式检验记录见 [docs/native-formula-results.csv](docs/native-formula-results.csv)。
- 不使用浏览器存储或 Cookie，练习状态刷新后会重置。

## 构成文件

| 文件·文件夹 | 用途 |
|---|---|
| index.html | GitHub Pages 完整目录 |
| section-*.html | 11 个学习章节 |
| assets/covers/ | 已插入的 12 张封面图片 |
| cover-manifest.json | 封面原始文件名与目标 HTML 的对应表 |
| docs/COVER_*.md | Genspark 用 1280×1280 封面提示词 |
| docs/IMG_*.md | 所提供角色与图片位置的规范 |
| docs/QA.md | 验证范围及排除项目 |
| KG_00_registry.json | 系列知识索引登记簿 |

制作：Ahn Sangsun (Ahn, Sang-Sun)。角色使用了用户提供的素材包。发布许可证·公开地址留给发布者决定。

---

<a id="en"></a>

# Haru's Google Sheets Lab

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
It contains 1 table of contents, 11 chapters, 67 study items, and 201 extra examples.

## Languages

This series is available as the original Korean edition and 6 foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (and so on) to the end of the address to open that language directly.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Start

[Open full table of contents](index.en.html)

Open `index.html` in the unzipped folder. The default entry file for GitHub Pages is also the lowercase `index.html`. Do not rename it to `INDEX.html`, because the default entry path may change.
The practice code in each chapter is included in its own HTML, so no separate installation, server, build, or CDN is needed. After the covers are inserted, keep and publish `assets/covers/` as well.

## Chapter

| Order | Page | Item count | Extra examples |
|---|---|---:|---:|
| 1 | [09-01 · From totals to conditional aggregation](section-09-01.en.html) | 9 | 27 |
| 2 | [09-02 · Ranking, rounding, and text cleanup](section-09-02.en.html) | 9 | 27 |
| 3 | [09-03 · From text cleanup to references and lookup](section-09-03.en.html) | 8 | 24 |
| 4 | [09-04 · Date calculations and dynamic lists](section-09-04.en.html) | 8 | 24 |
| 5 | [08-01 · References, arrays, and filling in one go](section-08-01.en.html) | 5 | 15 |
| 6 | [07-01 · Grouping with pivots and checking the basis](section-07-01.en.html) | 4 | 12 |
| 7 | [07-02 · Pivot expressions, groups, and slicers](section-07-02.en.html) | 4 | 12 |
| 8 | [10-01 · Splitting, regular expressions, and images](section-10-01.en.html) | 5 | 15 |
| 9 | [10-02 · Small charts and external data](section-10-02.en.html) | 6 | 18 |
| 10 | [10-03 · Querying, aggregating, and combining with QUERY](section-10-03.en.html) | 5 | 15 |
| 11 | [10-04 · Financial data, translation, and language detection](section-10-04.en.html) | 4 | 12 |

## Publishing on GitHub Pages

1. Upload the **contents** of the unzipped folder to the repository root, not the ZIP file itself.
2. Place `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/`, and `cover-manifest.json` together at the root.
3. In the repository Settings → Pages, choose the branch and root folder you uploaded to as the publishing source.
4. Visit the actual Pages address that GitHub provides. Since no username or repository name was provided, no public address was made up in this document.
5. Keep the file name capitalization exactly as is. All internal links and cover paths are written as relative paths so they also work under a repository subpath.

GitHub uploading and publishing are done by you directly.

## Genspark cover creation → HTML insertion

Each cover is 1280×1280, a 1:1 square. There is 1 table of contents cover and 11 chapter covers, 12 in total.

1. Attach the 4 character images in the `references/` folder of the separate prompt bundle, and create each cover with the matching instruction in `prompts/`.
2. Save them under fixed file names such as `cover-index.png` and `cover-09-01.png`. JPG and WebP are accepted with the same stem.
3. Bundle the 12 images into a ZIP and send it to Haru. You can send only some first, and those pages can be updated first.
4. Haru checks the target HTML according to `cover-manifest.json` and inserts the cover image with its alt, width, and height. The WebP distribution copy is kept separate from the originals, and the marking ensures the full 1:1 image is not cropped.
5. Keep the existing text, tables, formulas, and quizzes, and update the table of contents, cover paths, and file bundle. Screen review is skipped per the user's instruction.

The current state is **table of contents 1 cover and chapters 11 covers, 12 covers in total, all inserted**. The user-supplied 1280×1280 WebP originals were placed in `assets/covers/` without recompression or cropping. Upload the HTML and assets folder together.
The exact mapping between cover files and the HTML is in [cover-manifest.json](cover-manifest.json). The individual instructions are also in `docs/COVER_*.md`.
The images do not draw titles, letters, numbers, formulas, or logos; titles are displayed in HTML.

## Practice and verification

- The input for the extra examples starts at A1 of a new Google Sheet, and the output uses column H onward; they are standalone practice exercises.
- The read values and actual links of the 66 original completed examples were preserved. The original table shows only the first 14 rows; check the original cell addresses and formulas through the link.
- Branch names were unified as Branch A, Branch B, and Branch C.
- Of the 201 new items, 150 formula examples were tested in an actual Google Sheet. Three SPLIT numeric type cases were corrected and retested.
- The actual menus and the remaining 51 external integrations are unverified. Actual screen review is skipped per the user's request.
- Results for dates, random numbers, stock prices, translation, and web data depend on the run time, permissions, and the service provided. The HTML is a demonstration replay screen, not the Google Sheets engine itself.
- Results and scope of the checks on features, links, and the ontology bundle are in [docs/QA.md](docs/QA.md), and the record of the actual formula checks is in [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Browser storage and cookies are not used; practice state resets when the page is refreshed.

## Contents

| File / folder | Purpose |
|---|---|
| index.html | Full GitHub Pages table of contents |
| section-*.html | 11 study chapters |
| assets/covers/ | The 12 cover images, with insertion completed |
| cover-manifest.json | Mapping of cover source file names to target HTML |
| docs/COVER_*.md | 1280×1280 cover prompts for Genspark |
| docs/IMG_*.md | Provided characters and image slot specifications |
| docs/QA.md | Verification scope and excluded items |
| KG_00_registry.json | Series knowledge index registry |

Created by Ahn, Sang-Sun (Ahn Sangsun). The characters use the user-provided package. Distribution license and public address are left as items for the publisher to decide.

---

<a id="zh"></a>

# 小夏的 Google 表格实验室

用韩语 HTML 教材，以数据表说明谷歌表格的原始 → 处理 → 结果。
学习顺序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
包含 1 个目录、11 个章节、67 个学习项目、201 个补充示例。

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 开始

[打开完整目录](index.zh.html)

打开解压后文件夹中的 `index.html`。GitHub Pages 的默认入口文件也是小写的 `index.html`。若改名为 `INDEX.html`，默认入口路径可能失效，因此不要使用该名称。
每个章节的实习代码都包含在各自的 HTML 中，无需单独安装、服务器、构建或 CDN。插入封面后，请一并保存和发布 `assets/covers/`。

## 章节

| 顺序 | 页面 | 项目数 | 补充示例 |
|---|---|---:|---:|
| 1 | [09-01 · 从求和到条件汇总](section-09-01.zh.html) | 9 | 27 |
| 2 | [09-02 · 排名、取整与文本整理](section-09-02.zh.html) | 9 | 27 |
| 3 | [09-03 · 文本清理到引用与查找](section-09-03.zh.html) | 8 | 24 |
| 4 | [09-04 · 日期计算与动态列表](section-09-04.zh.html) | 8 | 24 |
| 5 | [08-01 · 引用、数组与一次性填充](section-08-01.zh.html) | 5 | 15 |
| 6 | [07-01 · 用数据透视表分组并核对依据](section-07-01.zh.html) | 4 | 12 |
| 7 | [07-02 · 数据透视表表达、分组与切片器](section-07-02.zh.html) | 4 | 12 |
| 8 | [10-01 · 拆分、正则与图片](section-10-01.zh.html) | 5 | 15 |
| 9 | [10-02 · 迷你图表与外部数据](section-10-02.zh.html) | 6 | 18 |
| 10 | [10-03 · 用 QUERY 查询、汇总与合并](section-10-03.zh.html) | 5 | 15 |
| 11 | [10-04 · 金融数据、翻译与语言检测](section-10-04.zh.html) | 4 | 12 |

## GitHub Pages 发布

1. 上传的是解压后的**内容**，而不是 ZIP 文件本身，请将其上传到仓库根目录。
2. 根目录应同时包含 `index.html`、`section-*.html`、`README.md`、`docs/`、`assets/` 与 `cover-manifest.json`。
3. 在仓库 Settings → Pages 中，选择已上传的分支和根文件夹作为发布目标。
4. 请通过 GitHub 提供的实际 Pages 地址访问。由于未提供用户名和仓库名，本文档未虚构公开地址。
5. 请保持文件名的大小写不变。所有内部链接和封面路径均使用相对路径，因此在仓库子路径下也能正常使用。

GitHub 上传与发布操作由用户自行完成。

## Genspark 封面制作 → 插入 HTML

每张封面为 1280×1280 的正方形（1:1），目录 1 张，章节 11 张，共 12 张。

1. 附上单独提示词包中 `references/` 的 4 张角色图，并使用 `prompts/` 中对应的指令制作封面。
2. 按固定文件名保存，如 `cover-index.png`、`cover-09-01.png`。JPG 与 WebP 也可使用相同的主文件名。
3. 把 12 张图片打包成 ZIP 交给 Haru。即使只先交付一部分，也可以从对应页面开始应用。
4. Haru 按照 `cover-manifest.json` 确认目标 HTML，并插入封面图片·alt·width·height。区分 WebP 发布版和原图，显示时保证 1:1 的完整图片不被裁切。
5. 保留原有正文、表格、公式与测验，并更新目录、封面路径和文件包。按用户指示，略过屏幕检查。

当前状态为**已完成目录 1 张、章节 11 张，共 12 张封面插入**。用户提供的 1280×1280 WebP 原件未经重新压缩或裁剪，已放入 `assets/covers/`。请将 HTML 与 assets 文件夹一并上传。
封面文件名与 HTML 的对应关系见 [cover-manifest.json](cover-manifest.json)。各图的单独指令也在 `docs/COVER_*.md` 中。
图片中不绘制标题、文字、数字、公式或标志，标题以 HTML 形式显示。

## 实习与验证

- 补充示例的输入从新 Google 表格的 A1 开始，输出从 H 列开始，为独立实习。
- 保留了原版完成示例 66 个的读取值与实际链接。原版表格仅显示前 14 行，原始单元格地址与公式请在链接中查看。
- 地点名称统一为 A地点、B地点、C地点。
- 新增 201 个中，已在实际 Google 表格中检验 150 个公式示例。修正了 SPLIT 的 3 处数字类型问题并重新检验。
- 实际菜单及其余 51 个外部连接未经验证。按用户要求，略过实际屏幕检查。
- 日期、随机数、股价、翻译与网页数据的结果会因运行时间、权限和提供的服务而异。HTML 是用于说明的重放画面，并非 Google 表格引擎本身。
- 功能、链接与本体论包的检查结果及范围见 [docs/QA.md](docs/QA.md)，实际公式检验记录见 [docs/native-formula-results.csv](docs/native-formula-results.csv)。
- 不使用浏览器存储或 Cookie，练习状态刷新后会重置。

## 构成文件

| 文件·文件夹 | 用途 |
|---|---|
| index.html | GitHub Pages 完整目录 |
| section-*.html | 11 个学习章节 |
| assets/covers/ | 已插入的 12 张封面图片 |
| cover-manifest.json | 封面原始文件名与目标 HTML 的对应表 |
| docs/COVER_*.md | Genspark 用 1280×1280 封面提示词 |
| docs/IMG_*.md | 所提供角色与图片位置的规范 |
| docs/QA.md | 验证范围及排除项目 |
| KG_00_registry.json | 系列知识索引登记簿 |

制作：Ahn Sangsun (Ahn, Sang-Sun)。角色使用了用户提供的素材包。发布许可证·公开地址留给发布者决定。

---

<a id="ja"></a>

# ハルの Google スプレッドシート研究室

Googleスプレッドシートの原本 → 処理 → 結果をデータテーブルで説明する韓国語HTML教材です。
学習順序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
目次1つ、チャプター11個、学習項目67個、追加例題201個を含みます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部メニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合はその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開きます。
- 言語版ファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 開始

[全体目次を開く](index.ja.html)

解凍したフォルダの`index.html`を開きます。GitHub Pagesの既定の入口ファイルも小文字の`index.html`です。`INDEX.html`に変えると既定の入口パスが変わる可能性があるため使用しません。
各チャプターの実習コードは独自のHTMLに含まれており、別途インストール・サーバー・ビルド・CDNは不要です。表紙の挿入後は`assets/covers/`も一緒に保管・公開します。

## チャプター

| 順序 | ページ | 項目数 | 追加例題 |
|---|---|---:|---:|
| 1 | [09-01 · 合計から条件別集計まで](section-09-01.ja.html) | 9 | 27 |
| 2 | [09-02 · 順位・四捨五入と文字列の整え方](section-09-02.ja.html) | 9 | 27 |
| 3 | [09-03 · 文字の整理から参照・検索まで](section-09-03.ja.html) | 8 | 24 |
| 4 | [09-04 · 日付計算と動的リスト](section-09-04.ja.html) | 8 | 24 |
| 5 | [08-01 · 参照・配列・一括入力](section-08-01.ja.html) | 5 | 15 |
| 6 | [07-01 · ピボットでまとめて根拠を確認](section-07-01.ja.html) | 4 | 12 |
| 7 | [07-02 · ピボットの表現・グループ・スライサー](section-07-02.ja.html) | 4 | 12 |
| 8 | [10-01 · 分割・正規表現・画像](section-10-01.ja.html) | 5 | 15 |
| 9 | [10-02 · 小さなグラフと外部データ](section-10-02.ja.html) | 6 | 18 |
| 10 | [10-03 · QUERYで照会・集計・取りまとめ](section-10-03.ja.html) | 5 | 15 |
| 11 | [10-04 · 金融データ・翻訳・言語判定](section-10-04.ja.html) | 4 | 12 |

## GitHub Pagesへの公開

1. ZIPそのものではなく、解凍した**中身**をリポジトリのルートにアップロードします。
2. ルートに`index.html`、`section-*.html`、`README.md`、`docs/`、`assets/`、`cover-manifest.json`を一緒に置きます。
3. リポジトリのSettings → Pagesで、アップロードしたブランチとルートフォルダを公開対象に選びます。
4. GitHubが発行した実際のPagesアドレスにアクセスします。ユーザー名・リポジトリ名が提供されていないため、この文書では公開アドレスを勝手に作成していません。
5. ファイル名の大文字・小文字はそのまま保ちます。すべての内部リンクと表紙のパスは、リポジトリのサブパスでも使えるように相対パスで書いています。

GitHubへのアップロード・公開作業はユーザーが直接行います。

## Gensparkで表紙を作成 → HTMLへ挿入

各表紙は1280×1280の正方形（1:1）です。目次1枚とチャプター11枚、合計12枚です。

1. 別のプロンプトセットの`references/`にあるキャラクター4枚を添付し、`prompts/`の該当指示文で表紙を作成します。
2. `cover-index.png`、`cover-09-01.png`のように決められたファイル名で保存します。JPG・WebPも同じstemで受け取ります。
3. 画像12枚をZIPにまとめてハルに渡します。一部だけ先に渡しても、そのページから反映できます。
4. ハルが`cover-manifest.json`に従って対象HTMLを確認し、表紙画像・alt・width・heightを挿入します。WebPの配布版と原本を区別し、1:1の全体画像が切れないように表示します。
5. 既存の本文・表・数式・クイズは維持し、目次・表紙のパス・ファイルの束を更新します。画面の検収はユーザーの指示により省略します。

現在は**目次1枚・チャプター11枚、合計12枚の表紙挿入が完了**した状態です。ユーザーが提供した1280×1280のWebP原本を再圧縮も切り抜きもせず、`assets/covers/`に配置しました。HTMLとassetsフォルダを一緒にアップロードしてください。
表紙ファイル名とHTMLの正確な対応は[cover-manifest.json](cover-manifest.json)にあります。個別の指示文は`docs/COVER_*.md`にもあります。
画像には題名・文字・数字・数式・ロゴを描かず、題名はHTMLで表示します。

## 実習と検証

- 追加例題の入力は新しいGoogleシートのA1から、出力はH列から使う独立した実習です。
- 元の完成例題66個の読み取った値と実際のリンクを保存しました。元の表は先頭14行まで表示し、元のセル番地・数式はリンクで確認します。
- 拠点名はA拠点・B拠点・C拠点に統一しました。
- 新規201個のうち150個の数式例題を実際のGoogleシートで検査しました。SPLITの数値型3件を修正し、再検査しました。
- 実際のメニュー・残り外部連携51個は未検証です。実際の画面検収はユーザーの要請により省略します。
- 日付・乱数・株価・翻訳・ウェブデータの結果は、実行時点・権限・提供サービスによって変わります。HTMLは説明用の再生画面であり、Googleシートのエンジンそのものではありません。
- 機能・リンク・オントロジーの束の検査結果と範囲は[docs/QA.md](docs/QA.md)、実際の数式検査記録は[docs/native-formula-results.csv](docs/native-formula-results.csv)にあります。
- ブラウザのストレージ・クッキーは使わず、練習の状態はページを再読み込みすると初期化されます。

## 構成ファイル

| ファイル・フォルダ | 用途 |
|---|---|
| index.html | GitHub Pages全体目次 |
| section-*.html | 11個の学習チャプター |
| assets/covers/ | 挿入が完了した12枚の表紙画像 |
| cover-manifest.json | 表紙の元のファイル名と対象HTMLの対応表 |
| docs/COVER_*.md | Genspark用の1280×1280表紙プロンプト |
| docs/IMG_*.md | 提供キャラクターと画像枠の仕様 |
| docs/QA.md | 検証範囲と対象外項目 |
| KG_00_registry.json | シリーズ知識索引の登録簿 |

制作：安相善（Ahn, Sang-Sun）。キャラクターはユーザー提供のパッケージを使用しました。配布ライセンスと公開アドレスは、公開者が決める項目として残しています。

---

<a id="uz"></a>

# Harunning Google Sheets laboratoriyasi

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
U jadvalda 1 ta mundarija, 11 ta bob, 67 ta o‘quv bandi va 201 ta qo‘shimcha misol bor.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tildagi nashr sifatida ko‘riladi.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki o‘ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys tilidagi sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, u to‘g‘ridan-to‘g‘ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha til to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Boshlash

[To‘liq mundarijani ochish](index.uz.html)

Arxivdan chiqarilgan papkadagi `index.html` faylini oching. GitHub Pages ning standart kirish fayli ham kichik harfli `index.html`. `INDEX.html` deb nomlasangiz, standart kirish manzili o‘zgarishi mumkin, shuning uchun ishlatmang.
Har bir bobning amaliy kodi o‘z HTML faylida joylashgan, alohida o‘rnatish, server, build yoki CDN kerak emas. Muqovalar joylashtirilgandan keyin `assets/covers/` ham birga saqlanadi va joylashtiriladi.

## Bob

| Tartib | Sahifa | Bandlar soni | Qo‘shimcha misollar |
|---|---|---:|---:|
| 1 | [09-01 · Yig‘indidan shartli jamlashgacha](section-09-01.uz.html) | 9 | 27 |
| 2 | [09-02 · Reyting, yaxlitlash va matnni tozalash](section-09-02.uz.html) | 9 | 27 |
| 3 | [09-03 · Matnni tozalashdan havola va qidiruvgacha](section-09-03.uz.html) | 8 | 24 |
| 4 | [09-04 · Sana hisoblari va dinamik ro‘yxat](section-09-04.uz.html) | 8 | 24 |
| 5 | [08-01 · Havolalar, massivlar va bir martada to‘ldirish](section-08-01.uz.html) | 5 | 15 |
| 6 | [07-01 · Pivot bilan guruhlash va asosni tekshirish](section-07-01.uz.html) | 4 | 12 |
| 7 | [07-02 · Pivot ifodalari, guruhlash va slayserlar](section-07-02.uz.html) | 4 | 12 |
| 8 | [10-01 · Bo‘lish, regex va rasmlar](section-10-01.uz.html) | 5 | 15 |
| 9 | [10-02 · Kichik diagrammalar va tashqi ma’lumotlar](section-10-02.uz.html) | 6 | 18 |
| 10 | [10-03 · QUERY bilan so‘rov, jamlash va yig‘ish](section-10-03.uz.html) | 5 | 15 |
| 11 | [10-04 · Moliyaviy ma’lumotlar, tarjima va til aniqlash](section-10-04.uz.html) | 4 | 12 |

## GitHub Pages’ga joylash

1. ZIP faylning o‘zini emas, arxivdan chiqarilgan **mazmunini** repozitoriy ildiziga yuklang.
2. Ildizda `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` va `cover-manifest.json` birga turishi kerak.
3. Repozitoriy Settings → Pages bo‘limida yuklangan tarmoq va ildiz papkasini joylash manbai sifatida tanlang.
4. GitHub bergan haqiqiy Pages manziliga kiring. Foydalanuvchi nomi va repozitoriy nomi berilmagani uchun bu hujjatda ochiq manzil o‘ylab topilmagan.
5. Fayl nomlarining katta-kichik harflari saqlanadi. Barcha ichki havolalar va muqova yo‘llari repozitoriy ichki yo‘lida ham ishlashi uchun nisbiy yo‘l bilan yozilgan.

GitHub’ga yuklash va joylash ishlarini foydalanuvchining o‘zi bajaradi.

## Genspark bilan muqova yaratish → HTML’ga joylash

Har bir muqova 1280×1280, kvadrat 1:1. Mundarija uchun 1 ta va 11 ta bob uchun, jami 12 ta muqova.

1. Alohida prompt to‘plamidagi `references/` dan 4 ta personaj rasmini biriktirib, `prompts/` dagi tegishli ko‘rsatmalar bilan muqova yarating.
2. `cover-index.png`, `cover-09-01.png` kabi belgilangan fayl nomlari bilan saqlang. JPG yoki WebP ham xuddi shu stem bilan qabul qilinadi.
3. 12 ta rasmni ZIP qilib Haruga yuboring. Avval bir qismini yuborsangiz, o‘sha sahifalardan boshlab aks ettirish mumkin.
4. Haru `cover-manifest.json` bo‘yicha tegishli HTML larni tekshiradi va muqova rasmi, alt, width va height ni joylaydi. WebP joylashtirish nusxasi va asl nusxa farqlanadi hamda 1:1 to‘liq rasm kesilmasligi belgilanadi.
5. Mavjud matn, jadval, formula va testlar saqlanadi; mundarija, muqova yo‘llari va fayl to‘plami yangilanadi. Ekran tekshiruvi foydalanuvchi ko‘rsatmasiga ko‘ra o‘tkazib yuboriladi.

Hozircha **mundarija 1 ta, bob 11 ta, jami 12 ta muqova joylashtirilgan** holatda. Foydalanuvchi bergan 1280×1280 WebP asl nusxalari qayta siqilmasdan va kesilmasdan `assets/covers/` ga joylashtirilgan. HTML va assets papkasini birga yuklang.
Muqova fayl nomlari va HTML ga aniq moslik [cover-manifest.json](cover-manifest.json) da. Alohida ko‘rsatmalar `docs/COVER_*.md` da ham bor.
Rasmlarga sarlavha, matn, raqam, formula yoki logotip chizilmagan; sarlavhalar HTML orqali ko‘rsatiladi.

## Amaliyot va tekshiruv

- Qo‘shimcha misollarning kiritish qismi yangi Google Sheets da A1 dan, chiqish qismi H ustunidan boshlanadi va ular mustaqil amaliyotlar.
- Asl tayyor 66 ta misolning o‘qilgan qiymatlari va haqiqiy havolalari saqlangan. Asl jadval birinchi 14 qatorgacha ko‘rsatiladi; asl katak manzillari va formulalar havolada ko‘riladi.
- Hudud nomlari A hudud, B hudud, C hudud shaklida yagona qilingan.
- Yangi 201 ta misolning 150 tasi haqiqiy Google Sheets da formula sifatida tekshirildi. SPLIT ning 3 ta raqamli tur xatosi tuzatilib, qayta tekshirildi.
- Haqiqiy menyular va qolgan 51 ta tashqi integratsiya tekshirilmagan. Ekran tekshiruvi foydalanuvchi so‘rovi bilan o‘tkazib yuborilgan.
- Sana, tasodifiy sonlar, aksiya kurslari, tarjima va veb ma’lumotlari natijalari bajarilish vaqti, ruxsatlar va xizmat turiga qarab farq qilishi mumkin. HTML tushuntirish uchun qayta ijro ko‘rinishi; Google Sheets mexanizmi emas.
- Funksiya, havola va ontologiya to‘plami tekshiruvi natijalari va doirasi [docs/QA.md](docs/QA.md) da, haqiqiy formula tekshiruvi yozuvlari [docs/native-formula-results.csv](docs/native-formula-results.csv) da.
- Brauzer xotirasi yoki cookie ishlatilmaydi; mashq holati sahifa yangilanganda tiklanadi.

## Tarkib fayllari

| Fayl va papka | Vazifasi |
|---|---|
| index.html | GitHub Pages uchun to‘liq mundarija |
| section-*.html | 11 ta o‘quv bobi |
| assets/covers/ | Joylashtirilgan 12 ta muqova rasmi |
| cover-manifest.json | Muqova asl fayl nomlari va maqsad HTML xaritasi |
| docs/COVER_*.md | Genspark uchun 1280×1280 muqova promptlari |
| docs/IMG_*.md | Berilgan personajlar va rasm joylari spetsifikatsiyasi |
| docs/QA.md | Tekshiruv doirasi va istisno qilingan bandlar |
| KG_00_registry.json | Seriya bilimlar indeksi ro‘yxati |

Muallif: Ahn Sangsun (Ahn, Sang-Sun). Qahramonlar foydalanuvchi taqdim etgan paketdan olingan. Tarqatish litsenziyasi va ochiq manzil nashr etuvchi belgilaydigan band sifatida qoldirildi.

---

<a id="ru"></a>

# Лаборатория Google Таблиц Хару

Русскоязычная версия HTML-пособия: исходные данные → обработка → результат в таблицах по Google Таблицам.
Порядок изучения: **РАЗДЕЛ 09 → РАЗДЕЛ 08 → РАЗДЕЛ 07 → РАЗДЕЛ 10**.
Оглавление: 1 раздел, 11 глав, 67 учебных пунктов и 201 дополнительный пример.

## Язык

Эту серию можно читать на корейском оригинале и на 6 языковых версиях.

- Как выбрать: в верхнем меню нажмите поле выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на соответствующем языке. Если открыт адрес языковой версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Начало

[Открыть полное оглавление](index.ru.html)

Откройте `index.html` в распакованной папке. Файл входа по умолчанию для GitHub Pages — `index.html` в нижнем регистре. Не переименовывайте его в `INDEX.html`, так как это может изменить путь входа по умолчанию.
Практический код каждой главы включён в её собственный HTML, поэтому не нужны отдельная установка, сервер, сборка или CDN. После вставки обложек храните и публикуйте также `assets/covers/`.

## Глава

| Порядок | Страница | Число пунктов | Доп. примеры |
|---|---|---:|---:|
| 1 | [09-01 · От суммы до условных итогов](section-09-01.ru.html) | 9 | 27 |
| 2 | [09-02 · Ранги, округление и очистка строк](section-09-02.ru.html) | 9 | 27 |
| 3 | [09-03 · От очистки текста до ссылок и поиска](section-09-03.ru.html) | 8 | 24 |
| 4 | [09-04 · Расчёт дат и динамические списки](section-09-04.ru.html) | 8 | 24 |
| 5 | [08-01 · Ссылки, массивы и заполнение разом](section-08-01.ru.html) | 5 | 15 |
| 6 | [07-01 · Группировка в сводной таблице и проверка источника](section-07-01.ru.html) | 4 | 12 |
| 7 | [07-02 · Представление сводной таблицы, группы и срезы](section-07-02.ru.html) | 4 | 12 |
| 8 | [10-01 · Разделение, регулярные выражения и изображения](section-10-01.ru.html) | 5 | 15 |
| 9 | [10-02 · Мини-диаграммы и внешние данные](section-10-02.ru.html) | 6 | 18 |
| 10 | [10-03 · Запросы, агрегация и сведение с QUERY](section-10-03.ru.html) | 5 | 15 |
| 11 | [10-04 · Финансовые данные, перевод и определение языка](section-10-04.ru.html) | 4 | 12 |

## Публикация на GitHub Pages

1. Загружайте в репозиторий не сам ZIP, а **содержимое** распакованного архива.
2. В корне репозитория должны лежать вместе `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` и `cover-manifest.json`.
3. В Settings → Pages репозитория выберите ветку и корневую папку, которые вы загрузили, как источник публикации.
4. Откройте реальный адрес Pages, который выдал GitHub. Имя пользователя и название репозитория не были предоставлены, поэтому публичный адрес в этом документе не придумывался.
5. Сохраняйте регистр символов в именах файлов. Все внутренние ссылки и пути к обложкам написаны относительными, чтобы работать и в подпути репозитория.

Загрузку на GitHub и публикацию выполняет пользователь самостоятельно.

## Создание обложек в Genspark → вставка в HTML

Каждая обложка имеет размер 1280×1280, квадрат 1:1. Всего 12 изображений: 1 для оглавления и 11 для глав.

1. Прикрепите 4 персонажа из папки `references/` отдельного набора промптов и создайте обложки по инструкциям из `prompts/`.
2. Сохраняйте файлы под заданными именами, например `cover-index.png`, `cover-09-01.png`. Принимаются также JPG и WebP с тем же базовым именем.
3. Упакуйте 12 изображений в ZIP и передайте Хару. Можно передать и часть файлов — соответствующие страницы будут обновлены по мере поступления.
4. Хару проверит целевые HTML по `cover-manifest.json` и вставит изображения обложек с alt, width и height. Различаются версии WebP для публикации и исходники; проверяется, чтобы полное изображение 1:1 не обрезалось.
5. Существующий текст, таблицы, формулы и викторины сохраняются; обновляются оглавление, пути к обложкам и набор файлов. Проверка экрана пропущена по указанию пользователя.

Сейчас вставлены **обложка оглавления и 11 обложек глав — всего 12**. Предоставленные исходные WebP 1280×1280 размещены в `assets/covers/` без пересжатия и обрезки. Загрузите вместе HTML и папку assets.
Точное соответствие имён файлов обложек и HTML указано в [cover-manifest.json](cover-manifest.json). Индивидуальные инструкции также есть в `docs/COVER_*.md`.
На изображениях не нарисованы заголовки, буквы, цифры, формулы и логотипы; заголовки выводятся в HTML.

## Практика и проверка

- Входные данные дополнительных примеров начинаются с ячейки A1 новой таблицы Google Sheets, выходные — с столбца H. Это самостоятельные практические задания.
- Сохранены считанные значения и реальные ссылки 66 исходных готовых примеров. Исходные таблицы показаны до 14-й строки; адреса ячеек и формулы смотрите по ссылкам.
- Названия пунктов унифицированы как пункт A, пункт B и пункт C.
- Из 201 новых примеров 150 формульных проверены в реальном Google Sheets. Исправлены 3 случая с типом числа в SPLIT, после чего проверка повторена.
- Реальные меню и остальные 51 внешнее подключение не проверялись. Проверка экрана пропущена по запросу пользователя.
- Результаты дат, случайных чисел, курсов акций, перевода и веб-данных зависят от времени запуска, прав доступа и предоставляемых сервисов. HTML — это демонстрационный воспроизводящий экран, а не сам движок Google Sheets.
- Результаты проверки функций, ссылок и комплекта онтологии и её объём — в [docs/QA.md](docs/QA.md), записи проверки реальных формул — в [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Браузерное хранилище и cookie не используются; состояние упражнений сбрасывается при обновлении страницы.

## Состав файлов

| Файл / папка | Назначение |
|---|---|
| index.html | Полное оглавление GitHub Pages |
| section-*.html | 11 учебных глав |
| assets/covers/ | Изображения 12 обложек, уже вставленных в HTML |
| cover-manifest.json | Соответствие исходных имён файлов обложек и целевых HTML |
| docs/COVER_*.md | Промпты 1280×1280 для Genspark |
| docs/IMG_*.md | Предоставленные персонажи и спецификация мест под изображения |
| docs/QA.md | Объём проверки и исключённые позиции |
| KG_00_registry.json | Реестр индекса знаний серии |

Автор: Ан Сансун (Ahn, Sang-Sun). Персонажи взяты из предоставленного пакета пользователя. Лицензия распространения и публичный адрес остаются на усмотрение публикующего.

---

<a id="vi"></a>

# Phòng thí nghiệm Google Sheets của Haru

Sách giáo khoa HTML tiếng Hàn giải thích quy trình gốc → xử lý → kết quả của Google Sheets dưới dạng bảng dữ liệu.
Thứ tự học: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
Gồm 1 mục lục, 11 chương, 67 mục học và 201 ví dụ bổ sung.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở trực tiếp bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bắt đầu

[Mở toàn bộ mục lục](index.vi.html)

Mở `index.html` trong thư mục đã giải nén. Tệp vào mặc định của GitHub Pages cũng là `index.html` viết thường. Không đổi tên thành `INDEX.html` vì đường dẫn vào mặc định có thể thay đổi.
Mã thực hành của mỗi chương nằm trong chính HTML của chương đó, không cần cài đặt, máy chủ, bước build hay CDN riêng. Sau khi chèn bìa, hãy lưu và đăng cả `assets/covers/`.

## Chương

| Thứ tự | Trang | Số mục | Ví dụ bổ sung |
|---|---|---:|---:|
| 1 | [09-01 · Từ tổng đến tổng hợp theo điều kiện](section-09-01.vi.html) | 9 | 27 |
| 2 | [09-02 · Xếp hạng, làm tròn và chỉnh chuỗi](section-09-02.vi.html) | 9 | 27 |
| 3 | [09-03 · Từ làm sạch văn bản đến tham chiếu và tìm kiếm](section-09-03.vi.html) | 8 | 24 |
| 4 | [09-04 · Tính ngày và danh sách động](section-09-04.vi.html) | 8 | 24 |
| 5 | [08-01 · Tham chiếu, mảng và điền một lần](section-08-01.vi.html) | 5 | 15 |
| 6 | [07-01 · Nhóm bằng Pivot và kiểm tra căn cứ](section-07-01.vi.html) | 4 | 12 |
| 7 | [07-02 · Biểu diễn Pivot, nhóm và slicer](section-07-02.vi.html) | 4 | 12 |
| 8 | [10-01 · Tách, regex và hình ảnh](section-10-01.vi.html) | 5 | 15 |
| 9 | [10-02 · Biểu đồ nhỏ và dữ liệu bên ngoài](section-10-02.vi.html) | 6 | 18 |
| 10 | [10-03 · Truy vấn, tổng hợp và gộp bằng QUERY](section-10-03.vi.html) | 5 | 15 |
| 11 | [10-04 · Dữ liệu tài chính, dịch và nhận diện ngôn ngữ](section-10-04.vi.html) | 4 | 12 |

## Đăng lên GitHub Pages

1. Hãy tải lên **nội dung** đã giải nén, không phải tệp ZIP, vào thư mục gốc của kho lưu trữ.
2. Ở thư mục gốc đặt cùng nhau `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` và `cover-manifest.json`.
3. Trong Settings → Pages của kho lưu trữ, chọn nhánh đã tải lên và thư mục gốc làm nơi đăng.
4. Truy cập bằng địa chỉ Pages thực tế do GitHub cấp. Vì chưa có tên người dùng và tên kho, tài liệu này không tự tạo địa chỉ công khai.
5. Giữ nguyên chữ hoa/thường của tên tệp. Mọi liên kết nội bộ và đường dẫn bìa đều dùng đường dẫn tương đối để hoạt động ở đường dẫn con của kho.

Việc tải lên và đăng lên GitHub do người dùng tự thực hiện.

## Làm bìa bằng Genspark → chèn vào HTML

Mỗi bìa là 1280×1280, tỉ lệ vuông 1:1. Có 1 bìa mục lục và 11 bìa chương, tổng cộng 12 bìa.

1. Đính kèm 4 ảnh nhân vật trong `references/` của bộ prompt riêng và làm bìa theo chỉ dẫn tương ứng trong `prompts/`.
2. Lưu theo đúng tên tệp đã định như `cover-index.png`, `cover-09-01.png`. Có thể nhận JPG hoặc WebP với cùng phần tên gốc.
3. Nén 12 ảnh bìa thành ZIP và gửi cho Haru. Có thể gửi trước một phần; các trang tương ứng vẫn được cập nhật.
4. Haru kiểm tra HTML đích theo `cover-manifest.json` và chèn ảnh bìa cùng alt, width, height. Phân biệt bản WebP triển khai với bản gốc và đảm bảo ảnh 1:1 không bị cắt.
5. Giữ nguyên nội dung, bảng, công thức và câu đố hiện có; cập nhật mục lục, đường dẫn bìa và bộ tệp. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.

Hiện trạng: **đã chèn xong 12 bìa — 1 mục lục và 11 chương**. Ảnh WebP 1280×1280 do người dùng cung cấp được đặt vào `assets/covers/` mà không nén lại hay cắt. Hãy tải lên cùng HTML và thư mục assets.
Ứng với từng tệp bìa và HTML đích, xem [cover-manifest.json](cover-manifest.json). Chỉ dẫn riêng từng bìa cũng có trong `docs/COVER_*.md`.
Ảnh không vẽ tiêu đề, chữ, số, công thức hay logo; tiêu đề được hiển thị bằng HTML.

## Thực hành và kiểm chứng

- Đầu vào của các ví dụ bổ sung bắt đầu từ A1 của một Google Sheets mới, đầu ra dùng từ cột H; là bài thực hành độc lập.
- Giữ nguyên 66 ví dụ hoàn chỉnh gốc cùng giá trị đã đọc và liên kết thực tế. Bảng gốc hiển thị đến hàng 14; địa chỉ ô và công thức gốc xem qua liên kết.
- Tên điểm được thống nhất thành điểm A, điểm B, điểm C.
- Trong 201 ví dụ mới, đã kiểm tra thực tế 150 ví dụ công thức trên Google Sheets. Đã sửa 3 trường hợp kiểu số của SPLIT và kiểm tra lại.
- Menu thực tế và 51 liên kết dịch vụ ngoài còn lại chưa được kiểm chứng. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.
- Kết quả của ngày tháng, số ngẫu nhiên, giá cổ phiếu, dịch và dữ liệu web thay đổi tùy thời điểm chạy, quyền truy cập và dịch vụ cung cấp. HTML là màn hình minh họa, không phải chính động cơ Google Sheets.
- Kết quả và phạm vi kiểm tra chức năng, liên kết và gói ontology xem tại [docs/QA.md](docs/QA.md); bản ghi kiểm tra công thức thực tế xem tại [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Không dùng bộ nhớ trình duyệt hay cookie; trạng thái luyện tập sẽ đặt lại khi làm mới trang.

## Tệp cấu thành

| Tệp·thư mục | Công dụng |
|---|---|
| index.html | Mục lục toàn bộ GitHub Pages |
| section-*.html | 11 chương học |
| assets/covers/ | Ảnh bìa 12 chương đã chèn xong |
| cover-manifest.json | Ánh xạ tên tệp bìa gốc với HTML đích |
| docs/COVER_*.md | Prompt bìa 1280×1280 cho Genspark |
| docs/IMG_*.md | Ảnh nhân vật được cung cấp và đặc tả vị trí ảnh |
| docs/QA.md | Phạm vi kiểm chứng và các mục loại trừ |
| KG_00_registry.json | Sổ đăng ký chỉ mục tri thức của loạt bài |

Sản xuất: Ahn Sangsun (Ahn, Sang-Sun). Các nhân vật sử dụng gói do người dùng cung cấp. Giấy phép phân phối và địa chỉ công khai được để lại cho người đăng quyết định.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ハルの Google スプレッドシート研究室

Googleスプレッドシートの原本 → 処理 → 結果をデータテーブルで説明する韓国語HTML教材です。
学習順序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
目次1つ、チャプター11個、学習項目67個、追加例題201個を含みます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部メニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合はその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開きます。
- 言語版ファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 開始

[全体目次を開く](index.ja.html)

解凍したフォルダの`index.html`を開きます。GitHub Pagesの既定の入口ファイルも小文字の`index.html`です。`INDEX.html`に変えると既定の入口パスが変わる可能性があるため使用しません。
各チャプターの実習コードは独自のHTMLに含まれており、別途インストール・サーバー・ビルド・CDNは不要です。表紙の挿入後は`assets/covers/`も一緒に保管・公開します。

## チャプター

| 順序 | ページ | 項目数 | 追加例題 |
|---|---|---:|---:|
| 1 | [09-01 · 合計から条件別集計まで](section-09-01.ja.html) | 9 | 27 |
| 2 | [09-02 · 順位・四捨五入と文字列の整え方](section-09-02.ja.html) | 9 | 27 |
| 3 | [09-03 · 文字の整理から参照・検索まで](section-09-03.ja.html) | 8 | 24 |
| 4 | [09-04 · 日付計算と動的リスト](section-09-04.ja.html) | 8 | 24 |
| 5 | [08-01 · 参照・配列・一括入力](section-08-01.ja.html) | 5 | 15 |
| 6 | [07-01 · ピボットでまとめて根拠を確認](section-07-01.ja.html) | 4 | 12 |
| 7 | [07-02 · ピボットの表現・グループ・スライサー](section-07-02.ja.html) | 4 | 12 |
| 8 | [10-01 · 分割・正規表現・画像](section-10-01.ja.html) | 5 | 15 |
| 9 | [10-02 · 小さなグラフと外部データ](section-10-02.ja.html) | 6 | 18 |
| 10 | [10-03 · QUERYで照会・集計・取りまとめ](section-10-03.ja.html) | 5 | 15 |
| 11 | [10-04 · 金融データ・翻訳・言語判定](section-10-04.ja.html) | 4 | 12 |

## GitHub Pagesへの公開

1. ZIPそのものではなく、解凍した**中身**をリポジトリのルートにアップロードします。
2. ルートに`index.html`、`section-*.html`、`README.md`、`docs/`、`assets/`、`cover-manifest.json`を一緒に置きます。
3. リポジトリのSettings → Pagesで、アップロードしたブランチとルートフォルダを公開対象に選びます。
4. GitHubが発行した実際のPagesアドレスにアクセスします。ユーザー名・リポジトリ名が提供されていないため、この文書では公開アドレスを勝手に作成していません。
5. ファイル名の大文字・小文字はそのまま保ちます。すべての内部リンクと表紙のパスは、リポジトリのサブパスでも使えるように相対パスで書いています。

GitHubへのアップロード・公開作業はユーザーが直接行います。

## Gensparkで表紙を作成 → HTMLへ挿入

各表紙は1280×1280の正方形（1:1）です。目次1枚とチャプター11枚、合計12枚です。

1. 別のプロンプトセットの`references/`にあるキャラクター4枚を添付し、`prompts/`の該当指示文で表紙を作成します。
2. `cover-index.png`、`cover-09-01.png`のように決められたファイル名で保存します。JPG・WebPも同じstemで受け取ります。
3. 画像12枚をZIPにまとめてハルに渡します。一部だけ先に渡しても、そのページから反映できます。
4. ハルが`cover-manifest.json`に従って対象HTMLを確認し、表紙画像・alt・width・heightを挿入します。WebPの配布版と原本を区別し、1:1の全体画像が切れないように表示します。
5. 既存の本文・表・数式・クイズは維持し、目次・表紙のパス・ファイルの束を更新します。画面の検収はユーザーの指示により省略します。

現在は**目次1枚・チャプター11枚、合計12枚の表紙挿入が完了**した状態です。ユーザーが提供した1280×1280のWebP原本を再圧縮も切り抜きもせず、`assets/covers/`に配置しました。HTMLとassetsフォルダを一緒にアップロードしてください。
表紙ファイル名とHTMLの正確な対応は[cover-manifest.json](cover-manifest.json)にあります。個別の指示文は`docs/COVER_*.md`にもあります。
画像には題名・文字・数字・数式・ロゴを描かず、題名はHTMLで表示します。

## 実習と検証

- 追加例題の入力は新しいGoogleシートのA1から、出力はH列から使う独立した実習です。
- 元の完成例題66個の読み取った値と実際のリンクを保存しました。元の表は先頭14行まで表示し、元のセル番地・数式はリンクで確認します。
- 拠点名はA拠点・B拠点・C拠点に統一しました。
- 新規201個のうち150個の数式例題を実際のGoogleシートで検査しました。SPLITの数値型3件を修正し、再検査しました。
- 実際のメニュー・残り外部連携51個は未検証です。実際の画面検収はユーザーの要請により省略します。
- 日付・乱数・株価・翻訳・ウェブデータの結果は、実行時点・権限・提供サービスによって変わります。HTMLは説明用の再生画面であり、Googleシートのエンジンそのものではありません。
- 機能・リンク・オントロジーの束の検査結果と範囲は[docs/QA.md](docs/QA.md)、実際の数式検査記録は[docs/native-formula-results.csv](docs/native-formula-results.csv)にあります。
- ブラウザのストレージ・クッキーは使わず、練習の状態はページを再読み込みすると初期化されます。

## 構成ファイル

| ファイル・フォルダ | 用途 |
|---|---|
| index.html | GitHub Pages全体目次 |
| section-*.html | 11個の学習チャプター |
| assets/covers/ | 挿入が完了した12枚の表紙画像 |
| cover-manifest.json | 表紙の元のファイル名と対象HTMLの対応表 |
| docs/COVER_*.md | Genspark用の1280×1280表紙プロンプト |
| docs/IMG_*.md | 提供キャラクターと画像枠の仕様 |
| docs/QA.md | 検証範囲と対象外項目 |
| KG_00_registry.json | シリーズ知識索引の登録簿 |

制作：安相善（Ahn, Sang-Sun）。キャラクターはユーザー提供のパッケージを使用しました。配布ライセンスと公開アドレスは、公開者が決める項目として残しています。

---

<a id="en"></a>

# Haru's Google Sheets Lab

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
It contains 1 table of contents, 11 chapters, 67 study items, and 201 extra examples.

## Languages

This series is available as the original Korean edition and 6 foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (and so on) to the end of the address to open that language directly.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Start

[Open full table of contents](index.en.html)

Open `index.html` in the unzipped folder. The default entry file for GitHub Pages is also the lowercase `index.html`. Do not rename it to `INDEX.html`, because the default entry path may change.
The practice code in each chapter is included in its own HTML, so no separate installation, server, build, or CDN is needed. After the covers are inserted, keep and publish `assets/covers/` as well.

## Chapter

| Order | Page | Item count | Extra examples |
|---|---|---:|---:|
| 1 | [09-01 · From totals to conditional aggregation](section-09-01.en.html) | 9 | 27 |
| 2 | [09-02 · Ranking, rounding, and text cleanup](section-09-02.en.html) | 9 | 27 |
| 3 | [09-03 · From text cleanup to references and lookup](section-09-03.en.html) | 8 | 24 |
| 4 | [09-04 · Date calculations and dynamic lists](section-09-04.en.html) | 8 | 24 |
| 5 | [08-01 · References, arrays, and filling in one go](section-08-01.en.html) | 5 | 15 |
| 6 | [07-01 · Grouping with pivots and checking the basis](section-07-01.en.html) | 4 | 12 |
| 7 | [07-02 · Pivot expressions, groups, and slicers](section-07-02.en.html) | 4 | 12 |
| 8 | [10-01 · Splitting, regular expressions, and images](section-10-01.en.html) | 5 | 15 |
| 9 | [10-02 · Small charts and external data](section-10-02.en.html) | 6 | 18 |
| 10 | [10-03 · Querying, aggregating, and combining with QUERY](section-10-03.en.html) | 5 | 15 |
| 11 | [10-04 · Financial data, translation, and language detection](section-10-04.en.html) | 4 | 12 |

## Publishing on GitHub Pages

1. Upload the **contents** of the unzipped folder to the repository root, not the ZIP file itself.
2. Place `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/`, and `cover-manifest.json` together at the root.
3. In the repository Settings → Pages, choose the branch and root folder you uploaded to as the publishing source.
4. Visit the actual Pages address that GitHub provides. Since no username or repository name was provided, no public address was made up in this document.
5. Keep the file name capitalization exactly as is. All internal links and cover paths are written as relative paths so they also work under a repository subpath.

GitHub uploading and publishing are done by you directly.

## Genspark cover creation → HTML insertion

Each cover is 1280×1280, a 1:1 square. There is 1 table of contents cover and 11 chapter covers, 12 in total.

1. Attach the 4 character images in the `references/` folder of the separate prompt bundle, and create each cover with the matching instruction in `prompts/`.
2. Save them under fixed file names such as `cover-index.png` and `cover-09-01.png`. JPG and WebP are accepted with the same stem.
3. Bundle the 12 images into a ZIP and send it to Haru. You can send only some first, and those pages can be updated first.
4. Haru checks the target HTML according to `cover-manifest.json` and inserts the cover image with its alt, width, and height. The WebP distribution copy is kept separate from the originals, and the marking ensures the full 1:1 image is not cropped.
5. Keep the existing text, tables, formulas, and quizzes, and update the table of contents, cover paths, and file bundle. Screen review is skipped per the user's instruction.

The current state is **table of contents 1 cover and chapters 11 covers, 12 covers in total, all inserted**. The user-supplied 1280×1280 WebP originals were placed in `assets/covers/` without recompression or cropping. Upload the HTML and assets folder together.
The exact mapping between cover files and the HTML is in [cover-manifest.json](cover-manifest.json). The individual instructions are also in `docs/COVER_*.md`.
The images do not draw titles, letters, numbers, formulas, or logos; titles are displayed in HTML.

## Practice and verification

- The input for the extra examples starts at A1 of a new Google Sheet, and the output uses column H onward; they are standalone practice exercises.
- The read values and actual links of the 66 original completed examples were preserved. The original table shows only the first 14 rows; check the original cell addresses and formulas through the link.
- Branch names were unified as Branch A, Branch B, and Branch C.
- Of the 201 new items, 150 formula examples were tested in an actual Google Sheet. Three SPLIT numeric type cases were corrected and retested.
- The actual menus and the remaining 51 external integrations are unverified. Actual screen review is skipped per the user's request.
- Results for dates, random numbers, stock prices, translation, and web data depend on the run time, permissions, and the service provided. The HTML is a demonstration replay screen, not the Google Sheets engine itself.
- Results and scope of the checks on features, links, and the ontology bundle are in [docs/QA.md](docs/QA.md), and the record of the actual formula checks is in [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Browser storage and cookies are not used; practice state resets when the page is refreshed.

## Contents

| File / folder | Purpose |
|---|---|
| index.html | Full GitHub Pages table of contents |
| section-*.html | 11 study chapters |
| assets/covers/ | The 12 cover images, with insertion completed |
| cover-manifest.json | Mapping of cover source file names to target HTML |
| docs/COVER_*.md | 1280×1280 cover prompts for Genspark |
| docs/IMG_*.md | Provided characters and image slot specifications |
| docs/QA.md | Verification scope and excluded items |
| KG_00_registry.json | Series knowledge index registry |

Created by Ahn, Sang-Sun (Ahn Sangsun). The characters use the user-provided package. Distribution license and public address are left as items for the publisher to decide.

---

<a id="zh"></a>

# 小夏的 Google 表格实验室

用韩语 HTML 教材，以数据表说明谷歌表格的原始 → 处理 → 结果。
学习顺序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
包含 1 个目录、11 个章节、67 个学习项目、201 个补充示例。

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 开始

[打开完整目录](index.zh.html)

打开解压后文件夹中的 `index.html`。GitHub Pages 的默认入口文件也是小写的 `index.html`。若改名为 `INDEX.html`，默认入口路径可能失效，因此不要使用该名称。
每个章节的实习代码都包含在各自的 HTML 中，无需单独安装、服务器、构建或 CDN。插入封面后，请一并保存和发布 `assets/covers/`。

## 章节

| 顺序 | 页面 | 项目数 | 补充示例 |
|---|---|---:|---:|
| 1 | [09-01 · 从求和到条件汇总](section-09-01.zh.html) | 9 | 27 |
| 2 | [09-02 · 排名、取整与文本整理](section-09-02.zh.html) | 9 | 27 |
| 3 | [09-03 · 文本清理到引用与查找](section-09-03.zh.html) | 8 | 24 |
| 4 | [09-04 · 日期计算与动态列表](section-09-04.zh.html) | 8 | 24 |
| 5 | [08-01 · 引用、数组与一次性填充](section-08-01.zh.html) | 5 | 15 |
| 6 | [07-01 · 用数据透视表分组并核对依据](section-07-01.zh.html) | 4 | 12 |
| 7 | [07-02 · 数据透视表表达、分组与切片器](section-07-02.zh.html) | 4 | 12 |
| 8 | [10-01 · 拆分、正则与图片](section-10-01.zh.html) | 5 | 15 |
| 9 | [10-02 · 迷你图表与外部数据](section-10-02.zh.html) | 6 | 18 |
| 10 | [10-03 · 用 QUERY 查询、汇总与合并](section-10-03.zh.html) | 5 | 15 |
| 11 | [10-04 · 金融数据、翻译与语言检测](section-10-04.zh.html) | 4 | 12 |

## GitHub Pages 发布

1. 上传的是解压后的**内容**，而不是 ZIP 文件本身，请将其上传到仓库根目录。
2. 根目录应同时包含 `index.html`、`section-*.html`、`README.md`、`docs/`、`assets/` 与 `cover-manifest.json`。
3. 在仓库 Settings → Pages 中，选择已上传的分支和根文件夹作为发布目标。
4. 请通过 GitHub 提供的实际 Pages 地址访问。由于未提供用户名和仓库名，本文档未虚构公开地址。
5. 请保持文件名的大小写不变。所有内部链接和封面路径均使用相对路径，因此在仓库子路径下也能正常使用。

GitHub 上传与发布操作由用户自行完成。

## Genspark 封面制作 → 插入 HTML

每张封面为 1280×1280 的正方形（1:1），目录 1 张，章节 11 张，共 12 张。

1. 附上单独提示词包中 `references/` 的 4 张角色图，并使用 `prompts/` 中对应的指令制作封面。
2. 按固定文件名保存，如 `cover-index.png`、`cover-09-01.png`。JPG 与 WebP 也可使用相同的主文件名。
3. 把 12 张图片打包成 ZIP 交给 Haru。即使只先交付一部分，也可以从对应页面开始应用。
4. Haru 按照 `cover-manifest.json` 确认目标 HTML，并插入封面图片·alt·width·height。区分 WebP 发布版和原图，显示时保证 1:1 的完整图片不被裁切。
5. 保留原有正文、表格、公式与测验，并更新目录、封面路径和文件包。按用户指示，略过屏幕检查。

当前状态为**已完成目录 1 张、章节 11 张，共 12 张封面插入**。用户提供的 1280×1280 WebP 原件未经重新压缩或裁剪，已放入 `assets/covers/`。请将 HTML 与 assets 文件夹一并上传。
封面文件名与 HTML 的对应关系见 [cover-manifest.json](cover-manifest.json)。各图的单独指令也在 `docs/COVER_*.md` 中。
图片中不绘制标题、文字、数字、公式或标志，标题以 HTML 形式显示。

## 实习与验证

- 补充示例的输入从新 Google 表格的 A1 开始，输出从 H 列开始，为独立实习。
- 保留了原版完成示例 66 个的读取值与实际链接。原版表格仅显示前 14 行，原始单元格地址与公式请在链接中查看。
- 地点名称统一为 A地点、B地点、C地点。
- 新增 201 个中，已在实际 Google 表格中检验 150 个公式示例。修正了 SPLIT 的 3 处数字类型问题并重新检验。
- 实际菜单及其余 51 个外部连接未经验证。按用户要求，略过实际屏幕检查。
- 日期、随机数、股价、翻译与网页数据的结果会因运行时间、权限和提供的服务而异。HTML 是用于说明的重放画面，并非 Google 表格引擎本身。
- 功能、链接与本体论包的检查结果及范围见 [docs/QA.md](docs/QA.md)，实际公式检验记录见 [docs/native-formula-results.csv](docs/native-formula-results.csv)。
- 不使用浏览器存储或 Cookie，练习状态刷新后会重置。

## 构成文件

| 文件·文件夹 | 用途 |
|---|---|
| index.html | GitHub Pages 完整目录 |
| section-*.html | 11 个学习章节 |
| assets/covers/ | 已插入的 12 张封面图片 |
| cover-manifest.json | 封面原始文件名与目标 HTML 的对应表 |
| docs/COVER_*.md | Genspark 用 1280×1280 封面提示词 |
| docs/IMG_*.md | 所提供角色与图片位置的规范 |
| docs/QA.md | 验证范围及排除项目 |
| KG_00_registry.json | 系列知识索引登记簿 |

制作：Ahn Sangsun (Ahn, Sang-Sun)。角色使用了用户提供的素材包。发布许可证·公开地址留给发布者决定。

---

<a id="ja"></a>

# ハルの Google スプレッドシート研究室

Googleスプレッドシートの原本 → 処理 → 結果をデータテーブルで説明する韓国語HTML教材です。
学習順序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
目次1つ、チャプター11個、学習項目67個、追加例題201個を含みます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部メニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合はその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開きます。
- 言語版ファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 開始

[全体目次を開く](index.ja.html)

解凍したフォルダの`index.html`を開きます。GitHub Pagesの既定の入口ファイルも小文字の`index.html`です。`INDEX.html`に変えると既定の入口パスが変わる可能性があるため使用しません。
各チャプターの実習コードは独自のHTMLに含まれており、別途インストール・サーバー・ビルド・CDNは不要です。表紙の挿入後は`assets/covers/`も一緒に保管・公開します。

## チャプター

| 順序 | ページ | 項目数 | 追加例題 |
|---|---|---:|---:|
| 1 | [09-01 · 合計から条件別集計まで](section-09-01.ja.html) | 9 | 27 |
| 2 | [09-02 · 順位・四捨五入と文字列の整え方](section-09-02.ja.html) | 9 | 27 |
| 3 | [09-03 · 文字の整理から参照・検索まで](section-09-03.ja.html) | 8 | 24 |
| 4 | [09-04 · 日付計算と動的リスト](section-09-04.ja.html) | 8 | 24 |
| 5 | [08-01 · 参照・配列・一括入力](section-08-01.ja.html) | 5 | 15 |
| 6 | [07-01 · ピボットでまとめて根拠を確認](section-07-01.ja.html) | 4 | 12 |
| 7 | [07-02 · ピボットの表現・グループ・スライサー](section-07-02.ja.html) | 4 | 12 |
| 8 | [10-01 · 分割・正規表現・画像](section-10-01.ja.html) | 5 | 15 |
| 9 | [10-02 · 小さなグラフと外部データ](section-10-02.ja.html) | 6 | 18 |
| 10 | [10-03 · QUERYで照会・集計・取りまとめ](section-10-03.ja.html) | 5 | 15 |
| 11 | [10-04 · 金融データ・翻訳・言語判定](section-10-04.ja.html) | 4 | 12 |

## GitHub Pagesへの公開

1. ZIPそのものではなく、解凍した**中身**をリポジトリのルートにアップロードします。
2. ルートに`index.html`、`section-*.html`、`README.md`、`docs/`、`assets/`、`cover-manifest.json`を一緒に置きます。
3. リポジトリのSettings → Pagesで、アップロードしたブランチとルートフォルダを公開対象に選びます。
4. GitHubが発行した実際のPagesアドレスにアクセスします。ユーザー名・リポジトリ名が提供されていないため、この文書では公開アドレスを勝手に作成していません。
5. ファイル名の大文字・小文字はそのまま保ちます。すべての内部リンクと表紙のパスは、リポジトリのサブパスでも使えるように相対パスで書いています。

GitHubへのアップロード・公開作業はユーザーが直接行います。

## Gensparkで表紙を作成 → HTMLへ挿入

各表紙は1280×1280の正方形（1:1）です。目次1枚とチャプター11枚、合計12枚です。

1. 別のプロンプトセットの`references/`にあるキャラクター4枚を添付し、`prompts/`の該当指示文で表紙を作成します。
2. `cover-index.png`、`cover-09-01.png`のように決められたファイル名で保存します。JPG・WebPも同じstemで受け取ります。
3. 画像12枚をZIPにまとめてハルに渡します。一部だけ先に渡しても、そのページから反映できます。
4. ハルが`cover-manifest.json`に従って対象HTMLを確認し、表紙画像・alt・width・heightを挿入します。WebPの配布版と原本を区別し、1:1の全体画像が切れないように表示します。
5. 既存の本文・表・数式・クイズは維持し、目次・表紙のパス・ファイルの束を更新します。画面の検収はユーザーの指示により省略します。

現在は**目次1枚・チャプター11枚、合計12枚の表紙挿入が完了**した状態です。ユーザーが提供した1280×1280のWebP原本を再圧縮も切り抜きもせず、`assets/covers/`に配置しました。HTMLとassetsフォルダを一緒にアップロードしてください。
表紙ファイル名とHTMLの正確な対応は[cover-manifest.json](cover-manifest.json)にあります。個別の指示文は`docs/COVER_*.md`にもあります。
画像には題名・文字・数字・数式・ロゴを描かず、題名はHTMLで表示します。

## 実習と検証

- 追加例題の入力は新しいGoogleシートのA1から、出力はH列から使う独立した実習です。
- 元の完成例題66個の読み取った値と実際のリンクを保存しました。元の表は先頭14行まで表示し、元のセル番地・数式はリンクで確認します。
- 拠点名はA拠点・B拠点・C拠点に統一しました。
- 新規201個のうち150個の数式例題を実際のGoogleシートで検査しました。SPLITの数値型3件を修正し、再検査しました。
- 実際のメニュー・残り外部連携51個は未検証です。実際の画面検収はユーザーの要請により省略します。
- 日付・乱数・株価・翻訳・ウェブデータの結果は、実行時点・権限・提供サービスによって変わります。HTMLは説明用の再生画面であり、Googleシートのエンジンそのものではありません。
- 機能・リンク・オントロジーの束の検査結果と範囲は[docs/QA.md](docs/QA.md)、実際の数式検査記録は[docs/native-formula-results.csv](docs/native-formula-results.csv)にあります。
- ブラウザのストレージ・クッキーは使わず、練習の状態はページを再読み込みすると初期化されます。

## 構成ファイル

| ファイル・フォルダ | 用途 |
|---|---|
| index.html | GitHub Pages全体目次 |
| section-*.html | 11個の学習チャプター |
| assets/covers/ | 挿入が完了した12枚の表紙画像 |
| cover-manifest.json | 表紙の元のファイル名と対象HTMLの対応表 |
| docs/COVER_*.md | Genspark用の1280×1280表紙プロンプト |
| docs/IMG_*.md | 提供キャラクターと画像枠の仕様 |
| docs/QA.md | 検証範囲と対象外項目 |
| KG_00_registry.json | シリーズ知識索引の登録簿 |

制作：安相善（Ahn, Sang-Sun）。キャラクターはユーザー提供のパッケージを使用しました。配布ライセンスと公開アドレスは、公開者が決める項目として残しています。

---

<a id="uz"></a>

# Harunning Google Sheets laboratoriyasi

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
U jadvalda 1 ta mundarija, 11 ta bob, 67 ta o‘quv bandi va 201 ta qo‘shimcha misol bor.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tildagi nashr sifatida ko‘riladi.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki o‘ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys tilidagi sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, u to‘g‘ridan-to‘g‘ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha til to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Boshlash

[To‘liq mundarijani ochish](index.uz.html)

Arxivdan chiqarilgan papkadagi `index.html` faylini oching. GitHub Pages ning standart kirish fayli ham kichik harfli `index.html`. `INDEX.html` deb nomlasangiz, standart kirish manzili o‘zgarishi mumkin, shuning uchun ishlatmang.
Har bir bobning amaliy kodi o‘z HTML faylida joylashgan, alohida o‘rnatish, server, build yoki CDN kerak emas. Muqovalar joylashtirilgandan keyin `assets/covers/` ham birga saqlanadi va joylashtiriladi.

## Bob

| Tartib | Sahifa | Bandlar soni | Qo‘shimcha misollar |
|---|---|---:|---:|
| 1 | [09-01 · Yig‘indidan shartli jamlashgacha](section-09-01.uz.html) | 9 | 27 |
| 2 | [09-02 · Reyting, yaxlitlash va matnni tozalash](section-09-02.uz.html) | 9 | 27 |
| 3 | [09-03 · Matnni tozalashdan havola va qidiruvgacha](section-09-03.uz.html) | 8 | 24 |
| 4 | [09-04 · Sana hisoblari va dinamik ro‘yxat](section-09-04.uz.html) | 8 | 24 |
| 5 | [08-01 · Havolalar, massivlar va bir martada to‘ldirish](section-08-01.uz.html) | 5 | 15 |
| 6 | [07-01 · Pivot bilan guruhlash va asosni tekshirish](section-07-01.uz.html) | 4 | 12 |
| 7 | [07-02 · Pivot ifodalari, guruhlash va slayserlar](section-07-02.uz.html) | 4 | 12 |
| 8 | [10-01 · Bo‘lish, regex va rasmlar](section-10-01.uz.html) | 5 | 15 |
| 9 | [10-02 · Kichik diagrammalar va tashqi ma’lumotlar](section-10-02.uz.html) | 6 | 18 |
| 10 | [10-03 · QUERY bilan so‘rov, jamlash va yig‘ish](section-10-03.uz.html) | 5 | 15 |
| 11 | [10-04 · Moliyaviy ma’lumotlar, tarjima va til aniqlash](section-10-04.uz.html) | 4 | 12 |

## GitHub Pages’ga joylash

1. ZIP faylning o‘zini emas, arxivdan chiqarilgan **mazmunini** repozitoriy ildiziga yuklang.
2. Ildizda `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` va `cover-manifest.json` birga turishi kerak.
3. Repozitoriy Settings → Pages bo‘limida yuklangan tarmoq va ildiz papkasini joylash manbai sifatida tanlang.
4. GitHub bergan haqiqiy Pages manziliga kiring. Foydalanuvchi nomi va repozitoriy nomi berilmagani uchun bu hujjatda ochiq manzil o‘ylab topilmagan.
5. Fayl nomlarining katta-kichik harflari saqlanadi. Barcha ichki havolalar va muqova yo‘llari repozitoriy ichki yo‘lida ham ishlashi uchun nisbiy yo‘l bilan yozilgan.

GitHub’ga yuklash va joylash ishlarini foydalanuvchining o‘zi bajaradi.

## Genspark bilan muqova yaratish → HTML’ga joylash

Har bir muqova 1280×1280, kvadrat 1:1. Mundarija uchun 1 ta va 11 ta bob uchun, jami 12 ta muqova.

1. Alohida prompt to‘plamidagi `references/` dan 4 ta personaj rasmini biriktirib, `prompts/` dagi tegishli ko‘rsatmalar bilan muqova yarating.
2. `cover-index.png`, `cover-09-01.png` kabi belgilangan fayl nomlari bilan saqlang. JPG yoki WebP ham xuddi shu stem bilan qabul qilinadi.
3. 12 ta rasmni ZIP qilib Haruga yuboring. Avval bir qismini yuborsangiz, o‘sha sahifalardan boshlab aks ettirish mumkin.
4. Haru `cover-manifest.json` bo‘yicha tegishli HTML larni tekshiradi va muqova rasmi, alt, width va height ni joylaydi. WebP joylashtirish nusxasi va asl nusxa farqlanadi hamda 1:1 to‘liq rasm kesilmasligi belgilanadi.
5. Mavjud matn, jadval, formula va testlar saqlanadi; mundarija, muqova yo‘llari va fayl to‘plami yangilanadi. Ekran tekshiruvi foydalanuvchi ko‘rsatmasiga ko‘ra o‘tkazib yuboriladi.

Hozircha **mundarija 1 ta, bob 11 ta, jami 12 ta muqova joylashtirilgan** holatda. Foydalanuvchi bergan 1280×1280 WebP asl nusxalari qayta siqilmasdan va kesilmasdan `assets/covers/` ga joylashtirilgan. HTML va assets papkasini birga yuklang.
Muqova fayl nomlari va HTML ga aniq moslik [cover-manifest.json](cover-manifest.json) da. Alohida ko‘rsatmalar `docs/COVER_*.md` da ham bor.
Rasmlarga sarlavha, matn, raqam, formula yoki logotip chizilmagan; sarlavhalar HTML orqali ko‘rsatiladi.

## Amaliyot va tekshiruv

- Qo‘shimcha misollarning kiritish qismi yangi Google Sheets da A1 dan, chiqish qismi H ustunidan boshlanadi va ular mustaqil amaliyotlar.
- Asl tayyor 66 ta misolning o‘qilgan qiymatlari va haqiqiy havolalari saqlangan. Asl jadval birinchi 14 qatorgacha ko‘rsatiladi; asl katak manzillari va formulalar havolada ko‘riladi.
- Hudud nomlari A hudud, B hudud, C hudud shaklida yagona qilingan.
- Yangi 201 ta misolning 150 tasi haqiqiy Google Sheets da formula sifatida tekshirildi. SPLIT ning 3 ta raqamli tur xatosi tuzatilib, qayta tekshirildi.
- Haqiqiy menyular va qolgan 51 ta tashqi integratsiya tekshirilmagan. Ekran tekshiruvi foydalanuvchi so‘rovi bilan o‘tkazib yuborilgan.
- Sana, tasodifiy sonlar, aksiya kurslari, tarjima va veb ma’lumotlari natijalari bajarilish vaqti, ruxsatlar va xizmat turiga qarab farq qilishi mumkin. HTML tushuntirish uchun qayta ijro ko‘rinishi; Google Sheets mexanizmi emas.
- Funksiya, havola va ontologiya to‘plami tekshiruvi natijalari va doirasi [docs/QA.md](docs/QA.md) da, haqiqiy formula tekshiruvi yozuvlari [docs/native-formula-results.csv](docs/native-formula-results.csv) da.
- Brauzer xotirasi yoki cookie ishlatilmaydi; mashq holati sahifa yangilanganda tiklanadi.

## Tarkib fayllari

| Fayl va papka | Vazifasi |
|---|---|
| index.html | GitHub Pages uchun to‘liq mundarija |
| section-*.html | 11 ta o‘quv bobi |
| assets/covers/ | Joylashtirilgan 12 ta muqova rasmi |
| cover-manifest.json | Muqova asl fayl nomlari va maqsad HTML xaritasi |
| docs/COVER_*.md | Genspark uchun 1280×1280 muqova promptlari |
| docs/IMG_*.md | Berilgan personajlar va rasm joylari spetsifikatsiyasi |
| docs/QA.md | Tekshiruv doirasi va istisno qilingan bandlar |
| KG_00_registry.json | Seriya bilimlar indeksi ro‘yxati |

Muallif: Ahn Sangsun (Ahn, Sang-Sun). Qahramonlar foydalanuvchi taqdim etgan paketdan olingan. Tarqatish litsenziyasi va ochiq manzil nashr etuvchi belgilaydigan band sifatida qoldirildi.

---

<a id="ru"></a>

# Лаборатория Google Таблиц Хару

Русскоязычная версия HTML-пособия: исходные данные → обработка → результат в таблицах по Google Таблицам.
Порядок изучения: **РАЗДЕЛ 09 → РАЗДЕЛ 08 → РАЗДЕЛ 07 → РАЗДЕЛ 10**.
Оглавление: 1 раздел, 11 глав, 67 учебных пунктов и 201 дополнительный пример.

## Язык

Эту серию можно читать на корейском оригинале и на 6 языковых версиях.

- Как выбрать: в верхнем меню нажмите поле выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на соответствующем языке. Если открыт адрес языковой версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Начало

[Открыть полное оглавление](index.ru.html)

Откройте `index.html` в распакованной папке. Файл входа по умолчанию для GitHub Pages — `index.html` в нижнем регистре. Не переименовывайте его в `INDEX.html`, так как это может изменить путь входа по умолчанию.
Практический код каждой главы включён в её собственный HTML, поэтому не нужны отдельная установка, сервер, сборка или CDN. После вставки обложек храните и публикуйте также `assets/covers/`.

## Глава

| Порядок | Страница | Число пунктов | Доп. примеры |
|---|---|---:|---:|
| 1 | [09-01 · От суммы до условных итогов](section-09-01.ru.html) | 9 | 27 |
| 2 | [09-02 · Ранги, округление и очистка строк](section-09-02.ru.html) | 9 | 27 |
| 3 | [09-03 · От очистки текста до ссылок и поиска](section-09-03.ru.html) | 8 | 24 |
| 4 | [09-04 · Расчёт дат и динамические списки](section-09-04.ru.html) | 8 | 24 |
| 5 | [08-01 · Ссылки, массивы и заполнение разом](section-08-01.ru.html) | 5 | 15 |
| 6 | [07-01 · Группировка в сводной таблице и проверка источника](section-07-01.ru.html) | 4 | 12 |
| 7 | [07-02 · Представление сводной таблицы, группы и срезы](section-07-02.ru.html) | 4 | 12 |
| 8 | [10-01 · Разделение, регулярные выражения и изображения](section-10-01.ru.html) | 5 | 15 |
| 9 | [10-02 · Мини-диаграммы и внешние данные](section-10-02.ru.html) | 6 | 18 |
| 10 | [10-03 · Запросы, агрегация и сведение с QUERY](section-10-03.ru.html) | 5 | 15 |
| 11 | [10-04 · Финансовые данные, перевод и определение языка](section-10-04.ru.html) | 4 | 12 |

## Публикация на GitHub Pages

1. Загружайте в репозиторий не сам ZIP, а **содержимое** распакованного архива.
2. В корне репозитория должны лежать вместе `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` и `cover-manifest.json`.
3. В Settings → Pages репозитория выберите ветку и корневую папку, которые вы загрузили, как источник публикации.
4. Откройте реальный адрес Pages, который выдал GitHub. Имя пользователя и название репозитория не были предоставлены, поэтому публичный адрес в этом документе не придумывался.
5. Сохраняйте регистр символов в именах файлов. Все внутренние ссылки и пути к обложкам написаны относительными, чтобы работать и в подпути репозитория.

Загрузку на GitHub и публикацию выполняет пользователь самостоятельно.

## Создание обложек в Genspark → вставка в HTML

Каждая обложка имеет размер 1280×1280, квадрат 1:1. Всего 12 изображений: 1 для оглавления и 11 для глав.

1. Прикрепите 4 персонажа из папки `references/` отдельного набора промптов и создайте обложки по инструкциям из `prompts/`.
2. Сохраняйте файлы под заданными именами, например `cover-index.png`, `cover-09-01.png`. Принимаются также JPG и WebP с тем же базовым именем.
3. Упакуйте 12 изображений в ZIP и передайте Хару. Можно передать и часть файлов — соответствующие страницы будут обновлены по мере поступления.
4. Хару проверит целевые HTML по `cover-manifest.json` и вставит изображения обложек с alt, width и height. Различаются версии WebP для публикации и исходники; проверяется, чтобы полное изображение 1:1 не обрезалось.
5. Существующий текст, таблицы, формулы и викторины сохраняются; обновляются оглавление, пути к обложкам и набор файлов. Проверка экрана пропущена по указанию пользователя.

Сейчас вставлены **обложка оглавления и 11 обложек глав — всего 12**. Предоставленные исходные WebP 1280×1280 размещены в `assets/covers/` без пересжатия и обрезки. Загрузите вместе HTML и папку assets.
Точное соответствие имён файлов обложек и HTML указано в [cover-manifest.json](cover-manifest.json). Индивидуальные инструкции также есть в `docs/COVER_*.md`.
На изображениях не нарисованы заголовки, буквы, цифры, формулы и логотипы; заголовки выводятся в HTML.

## Практика и проверка

- Входные данные дополнительных примеров начинаются с ячейки A1 новой таблицы Google Sheets, выходные — с столбца H. Это самостоятельные практические задания.
- Сохранены считанные значения и реальные ссылки 66 исходных готовых примеров. Исходные таблицы показаны до 14-й строки; адреса ячеек и формулы смотрите по ссылкам.
- Названия пунктов унифицированы как пункт A, пункт B и пункт C.
- Из 201 новых примеров 150 формульных проверены в реальном Google Sheets. Исправлены 3 случая с типом числа в SPLIT, после чего проверка повторена.
- Реальные меню и остальные 51 внешнее подключение не проверялись. Проверка экрана пропущена по запросу пользователя.
- Результаты дат, случайных чисел, курсов акций, перевода и веб-данных зависят от времени запуска, прав доступа и предоставляемых сервисов. HTML — это демонстрационный воспроизводящий экран, а не сам движок Google Sheets.
- Результаты проверки функций, ссылок и комплекта онтологии и её объём — в [docs/QA.md](docs/QA.md), записи проверки реальных формул — в [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Браузерное хранилище и cookie не используются; состояние упражнений сбрасывается при обновлении страницы.

## Состав файлов

| Файл / папка | Назначение |
|---|---|
| index.html | Полное оглавление GitHub Pages |
| section-*.html | 11 учебных глав |
| assets/covers/ | Изображения 12 обложек, уже вставленных в HTML |
| cover-manifest.json | Соответствие исходных имён файлов обложек и целевых HTML |
| docs/COVER_*.md | Промпты 1280×1280 для Genspark |
| docs/IMG_*.md | Предоставленные персонажи и спецификация мест под изображения |
| docs/QA.md | Объём проверки и исключённые позиции |
| KG_00_registry.json | Реестр индекса знаний серии |

Автор: Ан Сансун (Ahn, Sang-Sun). Персонажи взяты из предоставленного пакета пользователя. Лицензия распространения и публичный адрес остаются на усмотрение публикующего.

---

<a id="vi"></a>

# Phòng thí nghiệm Google Sheets của Haru

Sách giáo khoa HTML tiếng Hàn giải thích quy trình gốc → xử lý → kết quả của Google Sheets dưới dạng bảng dữ liệu.
Thứ tự học: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
Gồm 1 mục lục, 11 chương, 67 mục học và 201 ví dụ bổ sung.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở trực tiếp bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bắt đầu

[Mở toàn bộ mục lục](index.vi.html)

Mở `index.html` trong thư mục đã giải nén. Tệp vào mặc định của GitHub Pages cũng là `index.html` viết thường. Không đổi tên thành `INDEX.html` vì đường dẫn vào mặc định có thể thay đổi.
Mã thực hành của mỗi chương nằm trong chính HTML của chương đó, không cần cài đặt, máy chủ, bước build hay CDN riêng. Sau khi chèn bìa, hãy lưu và đăng cả `assets/covers/`.

## Chương

| Thứ tự | Trang | Số mục | Ví dụ bổ sung |
|---|---|---:|---:|
| 1 | [09-01 · Từ tổng đến tổng hợp theo điều kiện](section-09-01.vi.html) | 9 | 27 |
| 2 | [09-02 · Xếp hạng, làm tròn và chỉnh chuỗi](section-09-02.vi.html) | 9 | 27 |
| 3 | [09-03 · Từ làm sạch văn bản đến tham chiếu và tìm kiếm](section-09-03.vi.html) | 8 | 24 |
| 4 | [09-04 · Tính ngày và danh sách động](section-09-04.vi.html) | 8 | 24 |
| 5 | [08-01 · Tham chiếu, mảng và điền một lần](section-08-01.vi.html) | 5 | 15 |
| 6 | [07-01 · Nhóm bằng Pivot và kiểm tra căn cứ](section-07-01.vi.html) | 4 | 12 |
| 7 | [07-02 · Biểu diễn Pivot, nhóm và slicer](section-07-02.vi.html) | 4 | 12 |
| 8 | [10-01 · Tách, regex và hình ảnh](section-10-01.vi.html) | 5 | 15 |
| 9 | [10-02 · Biểu đồ nhỏ và dữ liệu bên ngoài](section-10-02.vi.html) | 6 | 18 |
| 10 | [10-03 · Truy vấn, tổng hợp và gộp bằng QUERY](section-10-03.vi.html) | 5 | 15 |
| 11 | [10-04 · Dữ liệu tài chính, dịch và nhận diện ngôn ngữ](section-10-04.vi.html) | 4 | 12 |

## Đăng lên GitHub Pages

1. Hãy tải lên **nội dung** đã giải nén, không phải tệp ZIP, vào thư mục gốc của kho lưu trữ.
2. Ở thư mục gốc đặt cùng nhau `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` và `cover-manifest.json`.
3. Trong Settings → Pages của kho lưu trữ, chọn nhánh đã tải lên và thư mục gốc làm nơi đăng.
4. Truy cập bằng địa chỉ Pages thực tế do GitHub cấp. Vì chưa có tên người dùng và tên kho, tài liệu này không tự tạo địa chỉ công khai.
5. Giữ nguyên chữ hoa/thường của tên tệp. Mọi liên kết nội bộ và đường dẫn bìa đều dùng đường dẫn tương đối để hoạt động ở đường dẫn con của kho.

Việc tải lên và đăng lên GitHub do người dùng tự thực hiện.

## Làm bìa bằng Genspark → chèn vào HTML

Mỗi bìa là 1280×1280, tỉ lệ vuông 1:1. Có 1 bìa mục lục và 11 bìa chương, tổng cộng 12 bìa.

1. Đính kèm 4 ảnh nhân vật trong `references/` của bộ prompt riêng và làm bìa theo chỉ dẫn tương ứng trong `prompts/`.
2. Lưu theo đúng tên tệp đã định như `cover-index.png`, `cover-09-01.png`. Có thể nhận JPG hoặc WebP với cùng phần tên gốc.
3. Nén 12 ảnh bìa thành ZIP và gửi cho Haru. Có thể gửi trước một phần; các trang tương ứng vẫn được cập nhật.
4. Haru kiểm tra HTML đích theo `cover-manifest.json` và chèn ảnh bìa cùng alt, width, height. Phân biệt bản WebP triển khai với bản gốc và đảm bảo ảnh 1:1 không bị cắt.
5. Giữ nguyên nội dung, bảng, công thức và câu đố hiện có; cập nhật mục lục, đường dẫn bìa và bộ tệp. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.

Hiện trạng: **đã chèn xong 12 bìa — 1 mục lục và 11 chương**. Ảnh WebP 1280×1280 do người dùng cung cấp được đặt vào `assets/covers/` mà không nén lại hay cắt. Hãy tải lên cùng HTML và thư mục assets.
Ứng với từng tệp bìa và HTML đích, xem [cover-manifest.json](cover-manifest.json). Chỉ dẫn riêng từng bìa cũng có trong `docs/COVER_*.md`.
Ảnh không vẽ tiêu đề, chữ, số, công thức hay logo; tiêu đề được hiển thị bằng HTML.

## Thực hành và kiểm chứng

- Đầu vào của các ví dụ bổ sung bắt đầu từ A1 của một Google Sheets mới, đầu ra dùng từ cột H; là bài thực hành độc lập.
- Giữ nguyên 66 ví dụ hoàn chỉnh gốc cùng giá trị đã đọc và liên kết thực tế. Bảng gốc hiển thị đến hàng 14; địa chỉ ô và công thức gốc xem qua liên kết.
- Tên điểm được thống nhất thành điểm A, điểm B, điểm C.
- Trong 201 ví dụ mới, đã kiểm tra thực tế 150 ví dụ công thức trên Google Sheets. Đã sửa 3 trường hợp kiểu số của SPLIT và kiểm tra lại.
- Menu thực tế và 51 liên kết dịch vụ ngoài còn lại chưa được kiểm chứng. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.
- Kết quả của ngày tháng, số ngẫu nhiên, giá cổ phiếu, dịch và dữ liệu web thay đổi tùy thời điểm chạy, quyền truy cập và dịch vụ cung cấp. HTML là màn hình minh họa, không phải chính động cơ Google Sheets.
- Kết quả và phạm vi kiểm tra chức năng, liên kết và gói ontology xem tại [docs/QA.md](docs/QA.md); bản ghi kiểm tra công thức thực tế xem tại [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Không dùng bộ nhớ trình duyệt hay cookie; trạng thái luyện tập sẽ đặt lại khi làm mới trang.

## Tệp cấu thành

| Tệp·thư mục | Công dụng |
|---|---|
| index.html | Mục lục toàn bộ GitHub Pages |
| section-*.html | 11 chương học |
| assets/covers/ | Ảnh bìa 12 chương đã chèn xong |
| cover-manifest.json | Ánh xạ tên tệp bìa gốc với HTML đích |
| docs/COVER_*.md | Prompt bìa 1280×1280 cho Genspark |
| docs/IMG_*.md | Ảnh nhân vật được cung cấp và đặc tả vị trí ảnh |
| docs/QA.md | Phạm vi kiểm chứng và các mục loại trừ |
| KG_00_registry.json | Sổ đăng ký chỉ mục tri thức của loạt bài |

Sản xuất: Ahn Sangsun (Ahn, Sang-Sun). Các nhân vật sử dụng gói do người dùng cung cấp. Giấy phép phân phối và địa chỉ công khai được để lại cho người đăng quyết định.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Harunning Google Sheets laboratoriyasi

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
U jadvalda 1 ta mundarija, 11 ta bob, 67 ta o‘quv bandi va 201 ta qo‘shimcha misol bor.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tildagi nashr sifatida ko‘riladi.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki o‘ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys tilidagi sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, u to‘g‘ridan-to‘g‘ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha til to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Boshlash

[To‘liq mundarijani ochish](index.uz.html)

Arxivdan chiqarilgan papkadagi `index.html` faylini oching. GitHub Pages ning standart kirish fayli ham kichik harfli `index.html`. `INDEX.html` deb nomlasangiz, standart kirish manzili o‘zgarishi mumkin, shuning uchun ishlatmang.
Har bir bobning amaliy kodi o‘z HTML faylida joylashgan, alohida o‘rnatish, server, build yoki CDN kerak emas. Muqovalar joylashtirilgandan keyin `assets/covers/` ham birga saqlanadi va joylashtiriladi.

## Bob

| Tartib | Sahifa | Bandlar soni | Qo‘shimcha misollar |
|---|---|---:|---:|
| 1 | [09-01 · Yig‘indidan shartli jamlashgacha](section-09-01.uz.html) | 9 | 27 |
| 2 | [09-02 · Reyting, yaxlitlash va matnni tozalash](section-09-02.uz.html) | 9 | 27 |
| 3 | [09-03 · Matnni tozalashdan havola va qidiruvgacha](section-09-03.uz.html) | 8 | 24 |
| 4 | [09-04 · Sana hisoblari va dinamik ro‘yxat](section-09-04.uz.html) | 8 | 24 |
| 5 | [08-01 · Havolalar, massivlar va bir martada to‘ldirish](section-08-01.uz.html) | 5 | 15 |
| 6 | [07-01 · Pivot bilan guruhlash va asosni tekshirish](section-07-01.uz.html) | 4 | 12 |
| 7 | [07-02 · Pivot ifodalari, guruhlash va slayserlar](section-07-02.uz.html) | 4 | 12 |
| 8 | [10-01 · Bo‘lish, regex va rasmlar](section-10-01.uz.html) | 5 | 15 |
| 9 | [10-02 · Kichik diagrammalar va tashqi ma’lumotlar](section-10-02.uz.html) | 6 | 18 |
| 10 | [10-03 · QUERY bilan so‘rov, jamlash va yig‘ish](section-10-03.uz.html) | 5 | 15 |
| 11 | [10-04 · Moliyaviy ma’lumotlar, tarjima va til aniqlash](section-10-04.uz.html) | 4 | 12 |

## GitHub Pages’ga joylash

1. ZIP faylning o‘zini emas, arxivdan chiqarilgan **mazmunini** repozitoriy ildiziga yuklang.
2. Ildizda `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` va `cover-manifest.json` birga turishi kerak.
3. Repozitoriy Settings → Pages bo‘limida yuklangan tarmoq va ildiz papkasini joylash manbai sifatida tanlang.
4. GitHub bergan haqiqiy Pages manziliga kiring. Foydalanuvchi nomi va repozitoriy nomi berilmagani uchun bu hujjatda ochiq manzil o‘ylab topilmagan.
5. Fayl nomlarining katta-kichik harflari saqlanadi. Barcha ichki havolalar va muqova yo‘llari repozitoriy ichki yo‘lida ham ishlashi uchun nisbiy yo‘l bilan yozilgan.

GitHub’ga yuklash va joylash ishlarini foydalanuvchining o‘zi bajaradi.

## Genspark bilan muqova yaratish → HTML’ga joylash

Har bir muqova 1280×1280, kvadrat 1:1. Mundarija uchun 1 ta va 11 ta bob uchun, jami 12 ta muqova.

1. Alohida prompt to‘plamidagi `references/` dan 4 ta personaj rasmini biriktirib, `prompts/` dagi tegishli ko‘rsatmalar bilan muqova yarating.
2. `cover-index.png`, `cover-09-01.png` kabi belgilangan fayl nomlari bilan saqlang. JPG yoki WebP ham xuddi shu stem bilan qabul qilinadi.
3. 12 ta rasmni ZIP qilib Haruga yuboring. Avval bir qismini yuborsangiz, o‘sha sahifalardan boshlab aks ettirish mumkin.
4. Haru `cover-manifest.json` bo‘yicha tegishli HTML larni tekshiradi va muqova rasmi, alt, width va height ni joylaydi. WebP joylashtirish nusxasi va asl nusxa farqlanadi hamda 1:1 to‘liq rasm kesilmasligi belgilanadi.
5. Mavjud matn, jadval, formula va testlar saqlanadi; mundarija, muqova yo‘llari va fayl to‘plami yangilanadi. Ekran tekshiruvi foydalanuvchi ko‘rsatmasiga ko‘ra o‘tkazib yuboriladi.

Hozircha **mundarija 1 ta, bob 11 ta, jami 12 ta muqova joylashtirilgan** holatda. Foydalanuvchi bergan 1280×1280 WebP asl nusxalari qayta siqilmasdan va kesilmasdan `assets/covers/` ga joylashtirilgan. HTML va assets papkasini birga yuklang.
Muqova fayl nomlari va HTML ga aniq moslik [cover-manifest.json](cover-manifest.json) da. Alohida ko‘rsatmalar `docs/COVER_*.md` da ham bor.
Rasmlarga sarlavha, matn, raqam, formula yoki logotip chizilmagan; sarlavhalar HTML orqali ko‘rsatiladi.

## Amaliyot va tekshiruv

- Qo‘shimcha misollarning kiritish qismi yangi Google Sheets da A1 dan, chiqish qismi H ustunidan boshlanadi va ular mustaqil amaliyotlar.
- Asl tayyor 66 ta misolning o‘qilgan qiymatlari va haqiqiy havolalari saqlangan. Asl jadval birinchi 14 qatorgacha ko‘rsatiladi; asl katak manzillari va formulalar havolada ko‘riladi.
- Hudud nomlari A hudud, B hudud, C hudud shaklida yagona qilingan.
- Yangi 201 ta misolning 150 tasi haqiqiy Google Sheets da formula sifatida tekshirildi. SPLIT ning 3 ta raqamli tur xatosi tuzatilib, qayta tekshirildi.
- Haqiqiy menyular va qolgan 51 ta tashqi integratsiya tekshirilmagan. Ekran tekshiruvi foydalanuvchi so‘rovi bilan o‘tkazib yuborilgan.
- Sana, tasodifiy sonlar, aksiya kurslari, tarjima va veb ma’lumotlari natijalari bajarilish vaqti, ruxsatlar va xizmat turiga qarab farq qilishi mumkin. HTML tushuntirish uchun qayta ijro ko‘rinishi; Google Sheets mexanizmi emas.
- Funksiya, havola va ontologiya to‘plami tekshiruvi natijalari va doirasi [docs/QA.md](docs/QA.md) da, haqiqiy formula tekshiruvi yozuvlari [docs/native-formula-results.csv](docs/native-formula-results.csv) da.
- Brauzer xotirasi yoki cookie ishlatilmaydi; mashq holati sahifa yangilanganda tiklanadi.

## Tarkib fayllari

| Fayl va papka | Vazifasi |
|---|---|
| index.html | GitHub Pages uchun to‘liq mundarija |
| section-*.html | 11 ta o‘quv bobi |
| assets/covers/ | Joylashtirilgan 12 ta muqova rasmi |
| cover-manifest.json | Muqova asl fayl nomlari va maqsad HTML xaritasi |
| docs/COVER_*.md | Genspark uchun 1280×1280 muqova promptlari |
| docs/IMG_*.md | Berilgan personajlar va rasm joylari spetsifikatsiyasi |
| docs/QA.md | Tekshiruv doirasi va istisno qilingan bandlar |
| KG_00_registry.json | Seriya bilimlar indeksi ro‘yxati |

Muallif: Ahn Sangsun (Ahn, Sang-Sun). Qahramonlar foydalanuvchi taqdim etgan paketdan olingan. Tarqatish litsenziyasi va ochiq manzil nashr etuvchi belgilaydigan band sifatida qoldirildi.

---

<a id="en"></a>

# Haru's Google Sheets Lab

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
It contains 1 table of contents, 11 chapters, 67 study items, and 201 extra examples.

## Languages

This series is available as the original Korean edition and 6 foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (and so on) to the end of the address to open that language directly.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Start

[Open full table of contents](index.en.html)

Open `index.html` in the unzipped folder. The default entry file for GitHub Pages is also the lowercase `index.html`. Do not rename it to `INDEX.html`, because the default entry path may change.
The practice code in each chapter is included in its own HTML, so no separate installation, server, build, or CDN is needed. After the covers are inserted, keep and publish `assets/covers/` as well.

## Chapter

| Order | Page | Item count | Extra examples |
|---|---|---:|---:|
| 1 | [09-01 · From totals to conditional aggregation](section-09-01.en.html) | 9 | 27 |
| 2 | [09-02 · Ranking, rounding, and text cleanup](section-09-02.en.html) | 9 | 27 |
| 3 | [09-03 · From text cleanup to references and lookup](section-09-03.en.html) | 8 | 24 |
| 4 | [09-04 · Date calculations and dynamic lists](section-09-04.en.html) | 8 | 24 |
| 5 | [08-01 · References, arrays, and filling in one go](section-08-01.en.html) | 5 | 15 |
| 6 | [07-01 · Grouping with pivots and checking the basis](section-07-01.en.html) | 4 | 12 |
| 7 | [07-02 · Pivot expressions, groups, and slicers](section-07-02.en.html) | 4 | 12 |
| 8 | [10-01 · Splitting, regular expressions, and images](section-10-01.en.html) | 5 | 15 |
| 9 | [10-02 · Small charts and external data](section-10-02.en.html) | 6 | 18 |
| 10 | [10-03 · Querying, aggregating, and combining with QUERY](section-10-03.en.html) | 5 | 15 |
| 11 | [10-04 · Financial data, translation, and language detection](section-10-04.en.html) | 4 | 12 |

## Publishing on GitHub Pages

1. Upload the **contents** of the unzipped folder to the repository root, not the ZIP file itself.
2. Place `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/`, and `cover-manifest.json` together at the root.
3. In the repository Settings → Pages, choose the branch and root folder you uploaded to as the publishing source.
4. Visit the actual Pages address that GitHub provides. Since no username or repository name was provided, no public address was made up in this document.
5. Keep the file name capitalization exactly as is. All internal links and cover paths are written as relative paths so they also work under a repository subpath.

GitHub uploading and publishing are done by you directly.

## Genspark cover creation → HTML insertion

Each cover is 1280×1280, a 1:1 square. There is 1 table of contents cover and 11 chapter covers, 12 in total.

1. Attach the 4 character images in the `references/` folder of the separate prompt bundle, and create each cover with the matching instruction in `prompts/`.
2. Save them under fixed file names such as `cover-index.png` and `cover-09-01.png`. JPG and WebP are accepted with the same stem.
3. Bundle the 12 images into a ZIP and send it to Haru. You can send only some first, and those pages can be updated first.
4. Haru checks the target HTML according to `cover-manifest.json` and inserts the cover image with its alt, width, and height. The WebP distribution copy is kept separate from the originals, and the marking ensures the full 1:1 image is not cropped.
5. Keep the existing text, tables, formulas, and quizzes, and update the table of contents, cover paths, and file bundle. Screen review is skipped per the user's instruction.

The current state is **table of contents 1 cover and chapters 11 covers, 12 covers in total, all inserted**. The user-supplied 1280×1280 WebP originals were placed in `assets/covers/` without recompression or cropping. Upload the HTML and assets folder together.
The exact mapping between cover files and the HTML is in [cover-manifest.json](cover-manifest.json). The individual instructions are also in `docs/COVER_*.md`.
The images do not draw titles, letters, numbers, formulas, or logos; titles are displayed in HTML.

## Practice and verification

- The input for the extra examples starts at A1 of a new Google Sheet, and the output uses column H onward; they are standalone practice exercises.
- The read values and actual links of the 66 original completed examples were preserved. The original table shows only the first 14 rows; check the original cell addresses and formulas through the link.
- Branch names were unified as Branch A, Branch B, and Branch C.
- Of the 201 new items, 150 formula examples were tested in an actual Google Sheet. Three SPLIT numeric type cases were corrected and retested.
- The actual menus and the remaining 51 external integrations are unverified. Actual screen review is skipped per the user's request.
- Results for dates, random numbers, stock prices, translation, and web data depend on the run time, permissions, and the service provided. The HTML is a demonstration replay screen, not the Google Sheets engine itself.
- Results and scope of the checks on features, links, and the ontology bundle are in [docs/QA.md](docs/QA.md), and the record of the actual formula checks is in [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Browser storage and cookies are not used; practice state resets when the page is refreshed.

## Contents

| File / folder | Purpose |
|---|---|
| index.html | Full GitHub Pages table of contents |
| section-*.html | 11 study chapters |
| assets/covers/ | The 12 cover images, with insertion completed |
| cover-manifest.json | Mapping of cover source file names to target HTML |
| docs/COVER_*.md | 1280×1280 cover prompts for Genspark |
| docs/IMG_*.md | Provided characters and image slot specifications |
| docs/QA.md | Verification scope and excluded items |
| KG_00_registry.json | Series knowledge index registry |

Created by Ahn, Sang-Sun (Ahn Sangsun). The characters use the user-provided package. Distribution license and public address are left as items for the publisher to decide.

---

<a id="zh"></a>

# 小夏的 Google 表格实验室

用韩语 HTML 教材，以数据表说明谷歌表格的原始 → 处理 → 结果。
学习顺序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
包含 1 个目录、11 个章节、67 个学习项目、201 个补充示例。

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 开始

[打开完整目录](index.zh.html)

打开解压后文件夹中的 `index.html`。GitHub Pages 的默认入口文件也是小写的 `index.html`。若改名为 `INDEX.html`，默认入口路径可能失效，因此不要使用该名称。
每个章节的实习代码都包含在各自的 HTML 中，无需单独安装、服务器、构建或 CDN。插入封面后，请一并保存和发布 `assets/covers/`。

## 章节

| 顺序 | 页面 | 项目数 | 补充示例 |
|---|---|---:|---:|
| 1 | [09-01 · 从求和到条件汇总](section-09-01.zh.html) | 9 | 27 |
| 2 | [09-02 · 排名、取整与文本整理](section-09-02.zh.html) | 9 | 27 |
| 3 | [09-03 · 文本清理到引用与查找](section-09-03.zh.html) | 8 | 24 |
| 4 | [09-04 · 日期计算与动态列表](section-09-04.zh.html) | 8 | 24 |
| 5 | [08-01 · 引用、数组与一次性填充](section-08-01.zh.html) | 5 | 15 |
| 6 | [07-01 · 用数据透视表分组并核对依据](section-07-01.zh.html) | 4 | 12 |
| 7 | [07-02 · 数据透视表表达、分组与切片器](section-07-02.zh.html) | 4 | 12 |
| 8 | [10-01 · 拆分、正则与图片](section-10-01.zh.html) | 5 | 15 |
| 9 | [10-02 · 迷你图表与外部数据](section-10-02.zh.html) | 6 | 18 |
| 10 | [10-03 · 用 QUERY 查询、汇总与合并](section-10-03.zh.html) | 5 | 15 |
| 11 | [10-04 · 金融数据、翻译与语言检测](section-10-04.zh.html) | 4 | 12 |

## GitHub Pages 发布

1. 上传的是解压后的**内容**，而不是 ZIP 文件本身，请将其上传到仓库根目录。
2. 根目录应同时包含 `index.html`、`section-*.html`、`README.md`、`docs/`、`assets/` 与 `cover-manifest.json`。
3. 在仓库 Settings → Pages 中，选择已上传的分支和根文件夹作为发布目标。
4. 请通过 GitHub 提供的实际 Pages 地址访问。由于未提供用户名和仓库名，本文档未虚构公开地址。
5. 请保持文件名的大小写不变。所有内部链接和封面路径均使用相对路径，因此在仓库子路径下也能正常使用。

GitHub 上传与发布操作由用户自行完成。

## Genspark 封面制作 → 插入 HTML

每张封面为 1280×1280 的正方形（1:1），目录 1 张，章节 11 张，共 12 张。

1. 附上单独提示词包中 `references/` 的 4 张角色图，并使用 `prompts/` 中对应的指令制作封面。
2. 按固定文件名保存，如 `cover-index.png`、`cover-09-01.png`。JPG 与 WebP 也可使用相同的主文件名。
3. 把 12 张图片打包成 ZIP 交给 Haru。即使只先交付一部分，也可以从对应页面开始应用。
4. Haru 按照 `cover-manifest.json` 确认目标 HTML，并插入封面图片·alt·width·height。区分 WebP 发布版和原图，显示时保证 1:1 的完整图片不被裁切。
5. 保留原有正文、表格、公式与测验，并更新目录、封面路径和文件包。按用户指示，略过屏幕检查。

当前状态为**已完成目录 1 张、章节 11 张，共 12 张封面插入**。用户提供的 1280×1280 WebP 原件未经重新压缩或裁剪，已放入 `assets/covers/`。请将 HTML 与 assets 文件夹一并上传。
封面文件名与 HTML 的对应关系见 [cover-manifest.json](cover-manifest.json)。各图的单独指令也在 `docs/COVER_*.md` 中。
图片中不绘制标题、文字、数字、公式或标志，标题以 HTML 形式显示。

## 实习与验证

- 补充示例的输入从新 Google 表格的 A1 开始，输出从 H 列开始，为独立实习。
- 保留了原版完成示例 66 个的读取值与实际链接。原版表格仅显示前 14 行，原始单元格地址与公式请在链接中查看。
- 地点名称统一为 A地点、B地点、C地点。
- 新增 201 个中，已在实际 Google 表格中检验 150 个公式示例。修正了 SPLIT 的 3 处数字类型问题并重新检验。
- 实际菜单及其余 51 个外部连接未经验证。按用户要求，略过实际屏幕检查。
- 日期、随机数、股价、翻译与网页数据的结果会因运行时间、权限和提供的服务而异。HTML 是用于说明的重放画面，并非 Google 表格引擎本身。
- 功能、链接与本体论包的检查结果及范围见 [docs/QA.md](docs/QA.md)，实际公式检验记录见 [docs/native-formula-results.csv](docs/native-formula-results.csv)。
- 不使用浏览器存储或 Cookie，练习状态刷新后会重置。

## 构成文件

| 文件·文件夹 | 用途 |
|---|---|
| index.html | GitHub Pages 完整目录 |
| section-*.html | 11 个学习章节 |
| assets/covers/ | 已插入的 12 张封面图片 |
| cover-manifest.json | 封面原始文件名与目标 HTML 的对应表 |
| docs/COVER_*.md | Genspark 用 1280×1280 封面提示词 |
| docs/IMG_*.md | 所提供角色与图片位置的规范 |
| docs/QA.md | 验证范围及排除项目 |
| KG_00_registry.json | 系列知识索引登记簿 |

制作：Ahn Sangsun (Ahn, Sang-Sun)。角色使用了用户提供的素材包。发布许可证·公开地址留给发布者决定。

---

<a id="ja"></a>

# ハルの Google スプレッドシート研究室

Googleスプレッドシートの原本 → 処理 → 結果をデータテーブルで説明する韓国語HTML教材です。
学習順序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
目次1つ、チャプター11個、学習項目67個、追加例題201個を含みます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部メニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合はその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開きます。
- 言語版ファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 開始

[全体目次を開く](index.ja.html)

解凍したフォルダの`index.html`を開きます。GitHub Pagesの既定の入口ファイルも小文字の`index.html`です。`INDEX.html`に変えると既定の入口パスが変わる可能性があるため使用しません。
各チャプターの実習コードは独自のHTMLに含まれており、別途インストール・サーバー・ビルド・CDNは不要です。表紙の挿入後は`assets/covers/`も一緒に保管・公開します。

## チャプター

| 順序 | ページ | 項目数 | 追加例題 |
|---|---|---:|---:|
| 1 | [09-01 · 合計から条件別集計まで](section-09-01.ja.html) | 9 | 27 |
| 2 | [09-02 · 順位・四捨五入と文字列の整え方](section-09-02.ja.html) | 9 | 27 |
| 3 | [09-03 · 文字の整理から参照・検索まで](section-09-03.ja.html) | 8 | 24 |
| 4 | [09-04 · 日付計算と動的リスト](section-09-04.ja.html) | 8 | 24 |
| 5 | [08-01 · 参照・配列・一括入力](section-08-01.ja.html) | 5 | 15 |
| 6 | [07-01 · ピボットでまとめて根拠を確認](section-07-01.ja.html) | 4 | 12 |
| 7 | [07-02 · ピボットの表現・グループ・スライサー](section-07-02.ja.html) | 4 | 12 |
| 8 | [10-01 · 分割・正規表現・画像](section-10-01.ja.html) | 5 | 15 |
| 9 | [10-02 · 小さなグラフと外部データ](section-10-02.ja.html) | 6 | 18 |
| 10 | [10-03 · QUERYで照会・集計・取りまとめ](section-10-03.ja.html) | 5 | 15 |
| 11 | [10-04 · 金融データ・翻訳・言語判定](section-10-04.ja.html) | 4 | 12 |

## GitHub Pagesへの公開

1. ZIPそのものではなく、解凍した**中身**をリポジトリのルートにアップロードします。
2. ルートに`index.html`、`section-*.html`、`README.md`、`docs/`、`assets/`、`cover-manifest.json`を一緒に置きます。
3. リポジトリのSettings → Pagesで、アップロードしたブランチとルートフォルダを公開対象に選びます。
4. GitHubが発行した実際のPagesアドレスにアクセスします。ユーザー名・リポジトリ名が提供されていないため、この文書では公開アドレスを勝手に作成していません。
5. ファイル名の大文字・小文字はそのまま保ちます。すべての内部リンクと表紙のパスは、リポジトリのサブパスでも使えるように相対パスで書いています。

GitHubへのアップロード・公開作業はユーザーが直接行います。

## Gensparkで表紙を作成 → HTMLへ挿入

各表紙は1280×1280の正方形（1:1）です。目次1枚とチャプター11枚、合計12枚です。

1. 別のプロンプトセットの`references/`にあるキャラクター4枚を添付し、`prompts/`の該当指示文で表紙を作成します。
2. `cover-index.png`、`cover-09-01.png`のように決められたファイル名で保存します。JPG・WebPも同じstemで受け取ります。
3. 画像12枚をZIPにまとめてハルに渡します。一部だけ先に渡しても、そのページから反映できます。
4. ハルが`cover-manifest.json`に従って対象HTMLを確認し、表紙画像・alt・width・heightを挿入します。WebPの配布版と原本を区別し、1:1の全体画像が切れないように表示します。
5. 既存の本文・表・数式・クイズは維持し、目次・表紙のパス・ファイルの束を更新します。画面の検収はユーザーの指示により省略します。

現在は**目次1枚・チャプター11枚、合計12枚の表紙挿入が完了**した状態です。ユーザーが提供した1280×1280のWebP原本を再圧縮も切り抜きもせず、`assets/covers/`に配置しました。HTMLとassetsフォルダを一緒にアップロードしてください。
表紙ファイル名とHTMLの正確な対応は[cover-manifest.json](cover-manifest.json)にあります。個別の指示文は`docs/COVER_*.md`にもあります。
画像には題名・文字・数字・数式・ロゴを描かず、題名はHTMLで表示します。

## 実習と検証

- 追加例題の入力は新しいGoogleシートのA1から、出力はH列から使う独立した実習です。
- 元の完成例題66個の読み取った値と実際のリンクを保存しました。元の表は先頭14行まで表示し、元のセル番地・数式はリンクで確認します。
- 拠点名はA拠点・B拠点・C拠点に統一しました。
- 新規201個のうち150個の数式例題を実際のGoogleシートで検査しました。SPLITの数値型3件を修正し、再検査しました。
- 実際のメニュー・残り外部連携51個は未検証です。実際の画面検収はユーザーの要請により省略します。
- 日付・乱数・株価・翻訳・ウェブデータの結果は、実行時点・権限・提供サービスによって変わります。HTMLは説明用の再生画面であり、Googleシートのエンジンそのものではありません。
- 機能・リンク・オントロジーの束の検査結果と範囲は[docs/QA.md](docs/QA.md)、実際の数式検査記録は[docs/native-formula-results.csv](docs/native-formula-results.csv)にあります。
- ブラウザのストレージ・クッキーは使わず、練習の状態はページを再読み込みすると初期化されます。

## 構成ファイル

| ファイル・フォルダ | 用途 |
|---|---|
| index.html | GitHub Pages全体目次 |
| section-*.html | 11個の学習チャプター |
| assets/covers/ | 挿入が完了した12枚の表紙画像 |
| cover-manifest.json | 表紙の元のファイル名と対象HTMLの対応表 |
| docs/COVER_*.md | Genspark用の1280×1280表紙プロンプト |
| docs/IMG_*.md | 提供キャラクターと画像枠の仕様 |
| docs/QA.md | 検証範囲と対象外項目 |
| KG_00_registry.json | シリーズ知識索引の登録簿 |

制作：安相善（Ahn, Sang-Sun）。キャラクターはユーザー提供のパッケージを使用しました。配布ライセンスと公開アドレスは、公開者が決める項目として残しています。

---

<a id="uz"></a>

# Harunning Google Sheets laboratoriyasi

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
U jadvalda 1 ta mundarija, 11 ta bob, 67 ta o‘quv bandi va 201 ta qo‘shimcha misol bor.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tildagi nashr sifatida ko‘riladi.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki o‘ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys tilidagi sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, u to‘g‘ridan-to‘g‘ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha til to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Boshlash

[To‘liq mundarijani ochish](index.uz.html)

Arxivdan chiqarilgan papkadagi `index.html` faylini oching. GitHub Pages ning standart kirish fayli ham kichik harfli `index.html`. `INDEX.html` deb nomlasangiz, standart kirish manzili o‘zgarishi mumkin, shuning uchun ishlatmang.
Har bir bobning amaliy kodi o‘z HTML faylida joylashgan, alohida o‘rnatish, server, build yoki CDN kerak emas. Muqovalar joylashtirilgandan keyin `assets/covers/` ham birga saqlanadi va joylashtiriladi.

## Bob

| Tartib | Sahifa | Bandlar soni | Qo‘shimcha misollar |
|---|---|---:|---:|
| 1 | [09-01 · Yig‘indidan shartli jamlashgacha](section-09-01.uz.html) | 9 | 27 |
| 2 | [09-02 · Reyting, yaxlitlash va matnni tozalash](section-09-02.uz.html) | 9 | 27 |
| 3 | [09-03 · Matnni tozalashdan havola va qidiruvgacha](section-09-03.uz.html) | 8 | 24 |
| 4 | [09-04 · Sana hisoblari va dinamik ro‘yxat](section-09-04.uz.html) | 8 | 24 |
| 5 | [08-01 · Havolalar, massivlar va bir martada to‘ldirish](section-08-01.uz.html) | 5 | 15 |
| 6 | [07-01 · Pivot bilan guruhlash va asosni tekshirish](section-07-01.uz.html) | 4 | 12 |
| 7 | [07-02 · Pivot ifodalari, guruhlash va slayserlar](section-07-02.uz.html) | 4 | 12 |
| 8 | [10-01 · Bo‘lish, regex va rasmlar](section-10-01.uz.html) | 5 | 15 |
| 9 | [10-02 · Kichik diagrammalar va tashqi ma’lumotlar](section-10-02.uz.html) | 6 | 18 |
| 10 | [10-03 · QUERY bilan so‘rov, jamlash va yig‘ish](section-10-03.uz.html) | 5 | 15 |
| 11 | [10-04 · Moliyaviy ma’lumotlar, tarjima va til aniqlash](section-10-04.uz.html) | 4 | 12 |

## GitHub Pages’ga joylash

1. ZIP faylning o‘zini emas, arxivdan chiqarilgan **mazmunini** repozitoriy ildiziga yuklang.
2. Ildizda `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` va `cover-manifest.json` birga turishi kerak.
3. Repozitoriy Settings → Pages bo‘limida yuklangan tarmoq va ildiz papkasini joylash manbai sifatida tanlang.
4. GitHub bergan haqiqiy Pages manziliga kiring. Foydalanuvchi nomi va repozitoriy nomi berilmagani uchun bu hujjatda ochiq manzil o‘ylab topilmagan.
5. Fayl nomlarining katta-kichik harflari saqlanadi. Barcha ichki havolalar va muqova yo‘llari repozitoriy ichki yo‘lida ham ishlashi uchun nisbiy yo‘l bilan yozilgan.

GitHub’ga yuklash va joylash ishlarini foydalanuvchining o‘zi bajaradi.

## Genspark bilan muqova yaratish → HTML’ga joylash

Har bir muqova 1280×1280, kvadrat 1:1. Mundarija uchun 1 ta va 11 ta bob uchun, jami 12 ta muqova.

1. Alohida prompt to‘plamidagi `references/` dan 4 ta personaj rasmini biriktirib, `prompts/` dagi tegishli ko‘rsatmalar bilan muqova yarating.
2. `cover-index.png`, `cover-09-01.png` kabi belgilangan fayl nomlari bilan saqlang. JPG yoki WebP ham xuddi shu stem bilan qabul qilinadi.
3. 12 ta rasmni ZIP qilib Haruga yuboring. Avval bir qismini yuborsangiz, o‘sha sahifalardan boshlab aks ettirish mumkin.
4. Haru `cover-manifest.json` bo‘yicha tegishli HTML larni tekshiradi va muqova rasmi, alt, width va height ni joylaydi. WebP joylashtirish nusxasi va asl nusxa farqlanadi hamda 1:1 to‘liq rasm kesilmasligi belgilanadi.
5. Mavjud matn, jadval, formula va testlar saqlanadi; mundarija, muqova yo‘llari va fayl to‘plami yangilanadi. Ekran tekshiruvi foydalanuvchi ko‘rsatmasiga ko‘ra o‘tkazib yuboriladi.

Hozircha **mundarija 1 ta, bob 11 ta, jami 12 ta muqova joylashtirilgan** holatda. Foydalanuvchi bergan 1280×1280 WebP asl nusxalari qayta siqilmasdan va kesilmasdan `assets/covers/` ga joylashtirilgan. HTML va assets papkasini birga yuklang.
Muqova fayl nomlari va HTML ga aniq moslik [cover-manifest.json](cover-manifest.json) da. Alohida ko‘rsatmalar `docs/COVER_*.md` da ham bor.
Rasmlarga sarlavha, matn, raqam, formula yoki logotip chizilmagan; sarlavhalar HTML orqali ko‘rsatiladi.

## Amaliyot va tekshiruv

- Qo‘shimcha misollarning kiritish qismi yangi Google Sheets da A1 dan, chiqish qismi H ustunidan boshlanadi va ular mustaqil amaliyotlar.
- Asl tayyor 66 ta misolning o‘qilgan qiymatlari va haqiqiy havolalari saqlangan. Asl jadval birinchi 14 qatorgacha ko‘rsatiladi; asl katak manzillari va formulalar havolada ko‘riladi.
- Hudud nomlari A hudud, B hudud, C hudud shaklida yagona qilingan.
- Yangi 201 ta misolning 150 tasi haqiqiy Google Sheets da formula sifatida tekshirildi. SPLIT ning 3 ta raqamli tur xatosi tuzatilib, qayta tekshirildi.
- Haqiqiy menyular va qolgan 51 ta tashqi integratsiya tekshirilmagan. Ekran tekshiruvi foydalanuvchi so‘rovi bilan o‘tkazib yuborilgan.
- Sana, tasodifiy sonlar, aksiya kurslari, tarjima va veb ma’lumotlari natijalari bajarilish vaqti, ruxsatlar va xizmat turiga qarab farq qilishi mumkin. HTML tushuntirish uchun qayta ijro ko‘rinishi; Google Sheets mexanizmi emas.
- Funksiya, havola va ontologiya to‘plami tekshiruvi natijalari va doirasi [docs/QA.md](docs/QA.md) da, haqiqiy formula tekshiruvi yozuvlari [docs/native-formula-results.csv](docs/native-formula-results.csv) da.
- Brauzer xotirasi yoki cookie ishlatilmaydi; mashq holati sahifa yangilanganda tiklanadi.

## Tarkib fayllari

| Fayl va papka | Vazifasi |
|---|---|
| index.html | GitHub Pages uchun to‘liq mundarija |
| section-*.html | 11 ta o‘quv bobi |
| assets/covers/ | Joylashtirilgan 12 ta muqova rasmi |
| cover-manifest.json | Muqova asl fayl nomlari va maqsad HTML xaritasi |
| docs/COVER_*.md | Genspark uchun 1280×1280 muqova promptlari |
| docs/IMG_*.md | Berilgan personajlar va rasm joylari spetsifikatsiyasi |
| docs/QA.md | Tekshiruv doirasi va istisno qilingan bandlar |
| KG_00_registry.json | Seriya bilimlar indeksi ro‘yxati |

Muallif: Ahn Sangsun (Ahn, Sang-Sun). Qahramonlar foydalanuvchi taqdim etgan paketdan olingan. Tarqatish litsenziyasi va ochiq manzil nashr etuvchi belgilaydigan band sifatida qoldirildi.

---

<a id="ru"></a>

# Лаборатория Google Таблиц Хару

Русскоязычная версия HTML-пособия: исходные данные → обработка → результат в таблицах по Google Таблицам.
Порядок изучения: **РАЗДЕЛ 09 → РАЗДЕЛ 08 → РАЗДЕЛ 07 → РАЗДЕЛ 10**.
Оглавление: 1 раздел, 11 глав, 67 учебных пунктов и 201 дополнительный пример.

## Язык

Эту серию можно читать на корейском оригинале и на 6 языковых версиях.

- Как выбрать: в верхнем меню нажмите поле выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на соответствующем языке. Если открыт адрес языковой версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Начало

[Открыть полное оглавление](index.ru.html)

Откройте `index.html` в распакованной папке. Файл входа по умолчанию для GitHub Pages — `index.html` в нижнем регистре. Не переименовывайте его в `INDEX.html`, так как это может изменить путь входа по умолчанию.
Практический код каждой главы включён в её собственный HTML, поэтому не нужны отдельная установка, сервер, сборка или CDN. После вставки обложек храните и публикуйте также `assets/covers/`.

## Глава

| Порядок | Страница | Число пунктов | Доп. примеры |
|---|---|---:|---:|
| 1 | [09-01 · От суммы до условных итогов](section-09-01.ru.html) | 9 | 27 |
| 2 | [09-02 · Ранги, округление и очистка строк](section-09-02.ru.html) | 9 | 27 |
| 3 | [09-03 · От очистки текста до ссылок и поиска](section-09-03.ru.html) | 8 | 24 |
| 4 | [09-04 · Расчёт дат и динамические списки](section-09-04.ru.html) | 8 | 24 |
| 5 | [08-01 · Ссылки, массивы и заполнение разом](section-08-01.ru.html) | 5 | 15 |
| 6 | [07-01 · Группировка в сводной таблице и проверка источника](section-07-01.ru.html) | 4 | 12 |
| 7 | [07-02 · Представление сводной таблицы, группы и срезы](section-07-02.ru.html) | 4 | 12 |
| 8 | [10-01 · Разделение, регулярные выражения и изображения](section-10-01.ru.html) | 5 | 15 |
| 9 | [10-02 · Мини-диаграммы и внешние данные](section-10-02.ru.html) | 6 | 18 |
| 10 | [10-03 · Запросы, агрегация и сведение с QUERY](section-10-03.ru.html) | 5 | 15 |
| 11 | [10-04 · Финансовые данные, перевод и определение языка](section-10-04.ru.html) | 4 | 12 |

## Публикация на GitHub Pages

1. Загружайте в репозиторий не сам ZIP, а **содержимое** распакованного архива.
2. В корне репозитория должны лежать вместе `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` и `cover-manifest.json`.
3. В Settings → Pages репозитория выберите ветку и корневую папку, которые вы загрузили, как источник публикации.
4. Откройте реальный адрес Pages, который выдал GitHub. Имя пользователя и название репозитория не были предоставлены, поэтому публичный адрес в этом документе не придумывался.
5. Сохраняйте регистр символов в именах файлов. Все внутренние ссылки и пути к обложкам написаны относительными, чтобы работать и в подпути репозитория.

Загрузку на GitHub и публикацию выполняет пользователь самостоятельно.

## Создание обложек в Genspark → вставка в HTML

Каждая обложка имеет размер 1280×1280, квадрат 1:1. Всего 12 изображений: 1 для оглавления и 11 для глав.

1. Прикрепите 4 персонажа из папки `references/` отдельного набора промптов и создайте обложки по инструкциям из `prompts/`.
2. Сохраняйте файлы под заданными именами, например `cover-index.png`, `cover-09-01.png`. Принимаются также JPG и WebP с тем же базовым именем.
3. Упакуйте 12 изображений в ZIP и передайте Хару. Можно передать и часть файлов — соответствующие страницы будут обновлены по мере поступления.
4. Хару проверит целевые HTML по `cover-manifest.json` и вставит изображения обложек с alt, width и height. Различаются версии WebP для публикации и исходники; проверяется, чтобы полное изображение 1:1 не обрезалось.
5. Существующий текст, таблицы, формулы и викторины сохраняются; обновляются оглавление, пути к обложкам и набор файлов. Проверка экрана пропущена по указанию пользователя.

Сейчас вставлены **обложка оглавления и 11 обложек глав — всего 12**. Предоставленные исходные WebP 1280×1280 размещены в `assets/covers/` без пересжатия и обрезки. Загрузите вместе HTML и папку assets.
Точное соответствие имён файлов обложек и HTML указано в [cover-manifest.json](cover-manifest.json). Индивидуальные инструкции также есть в `docs/COVER_*.md`.
На изображениях не нарисованы заголовки, буквы, цифры, формулы и логотипы; заголовки выводятся в HTML.

## Практика и проверка

- Входные данные дополнительных примеров начинаются с ячейки A1 новой таблицы Google Sheets, выходные — с столбца H. Это самостоятельные практические задания.
- Сохранены считанные значения и реальные ссылки 66 исходных готовых примеров. Исходные таблицы показаны до 14-й строки; адреса ячеек и формулы смотрите по ссылкам.
- Названия пунктов унифицированы как пункт A, пункт B и пункт C.
- Из 201 новых примеров 150 формульных проверены в реальном Google Sheets. Исправлены 3 случая с типом числа в SPLIT, после чего проверка повторена.
- Реальные меню и остальные 51 внешнее подключение не проверялись. Проверка экрана пропущена по запросу пользователя.
- Результаты дат, случайных чисел, курсов акций, перевода и веб-данных зависят от времени запуска, прав доступа и предоставляемых сервисов. HTML — это демонстрационный воспроизводящий экран, а не сам движок Google Sheets.
- Результаты проверки функций, ссылок и комплекта онтологии и её объём — в [docs/QA.md](docs/QA.md), записи проверки реальных формул — в [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Браузерное хранилище и cookie не используются; состояние упражнений сбрасывается при обновлении страницы.

## Состав файлов

| Файл / папка | Назначение |
|---|---|
| index.html | Полное оглавление GitHub Pages |
| section-*.html | 11 учебных глав |
| assets/covers/ | Изображения 12 обложек, уже вставленных в HTML |
| cover-manifest.json | Соответствие исходных имён файлов обложек и целевых HTML |
| docs/COVER_*.md | Промпты 1280×1280 для Genspark |
| docs/IMG_*.md | Предоставленные персонажи и спецификация мест под изображения |
| docs/QA.md | Объём проверки и исключённые позиции |
| KG_00_registry.json | Реестр индекса знаний серии |

Автор: Ан Сансун (Ahn, Sang-Sun). Персонажи взяты из предоставленного пакета пользователя. Лицензия распространения и публичный адрес остаются на усмотрение публикующего.

---

<a id="vi"></a>

# Phòng thí nghiệm Google Sheets của Haru

Sách giáo khoa HTML tiếng Hàn giải thích quy trình gốc → xử lý → kết quả của Google Sheets dưới dạng bảng dữ liệu.
Thứ tự học: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
Gồm 1 mục lục, 11 chương, 67 mục học và 201 ví dụ bổ sung.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở trực tiếp bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bắt đầu

[Mở toàn bộ mục lục](index.vi.html)

Mở `index.html` trong thư mục đã giải nén. Tệp vào mặc định của GitHub Pages cũng là `index.html` viết thường. Không đổi tên thành `INDEX.html` vì đường dẫn vào mặc định có thể thay đổi.
Mã thực hành của mỗi chương nằm trong chính HTML của chương đó, không cần cài đặt, máy chủ, bước build hay CDN riêng. Sau khi chèn bìa, hãy lưu và đăng cả `assets/covers/`.

## Chương

| Thứ tự | Trang | Số mục | Ví dụ bổ sung |
|---|---|---:|---:|
| 1 | [09-01 · Từ tổng đến tổng hợp theo điều kiện](section-09-01.vi.html) | 9 | 27 |
| 2 | [09-02 · Xếp hạng, làm tròn và chỉnh chuỗi](section-09-02.vi.html) | 9 | 27 |
| 3 | [09-03 · Từ làm sạch văn bản đến tham chiếu và tìm kiếm](section-09-03.vi.html) | 8 | 24 |
| 4 | [09-04 · Tính ngày và danh sách động](section-09-04.vi.html) | 8 | 24 |
| 5 | [08-01 · Tham chiếu, mảng và điền một lần](section-08-01.vi.html) | 5 | 15 |
| 6 | [07-01 · Nhóm bằng Pivot và kiểm tra căn cứ](section-07-01.vi.html) | 4 | 12 |
| 7 | [07-02 · Biểu diễn Pivot, nhóm và slicer](section-07-02.vi.html) | 4 | 12 |
| 8 | [10-01 · Tách, regex và hình ảnh](section-10-01.vi.html) | 5 | 15 |
| 9 | [10-02 · Biểu đồ nhỏ và dữ liệu bên ngoài](section-10-02.vi.html) | 6 | 18 |
| 10 | [10-03 · Truy vấn, tổng hợp và gộp bằng QUERY](section-10-03.vi.html) | 5 | 15 |
| 11 | [10-04 · Dữ liệu tài chính, dịch và nhận diện ngôn ngữ](section-10-04.vi.html) | 4 | 12 |

## Đăng lên GitHub Pages

1. Hãy tải lên **nội dung** đã giải nén, không phải tệp ZIP, vào thư mục gốc của kho lưu trữ.
2. Ở thư mục gốc đặt cùng nhau `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` và `cover-manifest.json`.
3. Trong Settings → Pages của kho lưu trữ, chọn nhánh đã tải lên và thư mục gốc làm nơi đăng.
4. Truy cập bằng địa chỉ Pages thực tế do GitHub cấp. Vì chưa có tên người dùng và tên kho, tài liệu này không tự tạo địa chỉ công khai.
5. Giữ nguyên chữ hoa/thường của tên tệp. Mọi liên kết nội bộ và đường dẫn bìa đều dùng đường dẫn tương đối để hoạt động ở đường dẫn con của kho.

Việc tải lên và đăng lên GitHub do người dùng tự thực hiện.

## Làm bìa bằng Genspark → chèn vào HTML

Mỗi bìa là 1280×1280, tỉ lệ vuông 1:1. Có 1 bìa mục lục và 11 bìa chương, tổng cộng 12 bìa.

1. Đính kèm 4 ảnh nhân vật trong `references/` của bộ prompt riêng và làm bìa theo chỉ dẫn tương ứng trong `prompts/`.
2. Lưu theo đúng tên tệp đã định như `cover-index.png`, `cover-09-01.png`. Có thể nhận JPG hoặc WebP với cùng phần tên gốc.
3. Nén 12 ảnh bìa thành ZIP và gửi cho Haru. Có thể gửi trước một phần; các trang tương ứng vẫn được cập nhật.
4. Haru kiểm tra HTML đích theo `cover-manifest.json` và chèn ảnh bìa cùng alt, width, height. Phân biệt bản WebP triển khai với bản gốc và đảm bảo ảnh 1:1 không bị cắt.
5. Giữ nguyên nội dung, bảng, công thức và câu đố hiện có; cập nhật mục lục, đường dẫn bìa và bộ tệp. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.

Hiện trạng: **đã chèn xong 12 bìa — 1 mục lục và 11 chương**. Ảnh WebP 1280×1280 do người dùng cung cấp được đặt vào `assets/covers/` mà không nén lại hay cắt. Hãy tải lên cùng HTML và thư mục assets.
Ứng với từng tệp bìa và HTML đích, xem [cover-manifest.json](cover-manifest.json). Chỉ dẫn riêng từng bìa cũng có trong `docs/COVER_*.md`.
Ảnh không vẽ tiêu đề, chữ, số, công thức hay logo; tiêu đề được hiển thị bằng HTML.

## Thực hành và kiểm chứng

- Đầu vào của các ví dụ bổ sung bắt đầu từ A1 của một Google Sheets mới, đầu ra dùng từ cột H; là bài thực hành độc lập.
- Giữ nguyên 66 ví dụ hoàn chỉnh gốc cùng giá trị đã đọc và liên kết thực tế. Bảng gốc hiển thị đến hàng 14; địa chỉ ô và công thức gốc xem qua liên kết.
- Tên điểm được thống nhất thành điểm A, điểm B, điểm C.
- Trong 201 ví dụ mới, đã kiểm tra thực tế 150 ví dụ công thức trên Google Sheets. Đã sửa 3 trường hợp kiểu số của SPLIT và kiểm tra lại.
- Menu thực tế và 51 liên kết dịch vụ ngoài còn lại chưa được kiểm chứng. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.
- Kết quả của ngày tháng, số ngẫu nhiên, giá cổ phiếu, dịch và dữ liệu web thay đổi tùy thời điểm chạy, quyền truy cập và dịch vụ cung cấp. HTML là màn hình minh họa, không phải chính động cơ Google Sheets.
- Kết quả và phạm vi kiểm tra chức năng, liên kết và gói ontology xem tại [docs/QA.md](docs/QA.md); bản ghi kiểm tra công thức thực tế xem tại [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Không dùng bộ nhớ trình duyệt hay cookie; trạng thái luyện tập sẽ đặt lại khi làm mới trang.

## Tệp cấu thành

| Tệp·thư mục | Công dụng |
|---|---|
| index.html | Mục lục toàn bộ GitHub Pages |
| section-*.html | 11 chương học |
| assets/covers/ | Ảnh bìa 12 chương đã chèn xong |
| cover-manifest.json | Ánh xạ tên tệp bìa gốc với HTML đích |
| docs/COVER_*.md | Prompt bìa 1280×1280 cho Genspark |
| docs/IMG_*.md | Ảnh nhân vật được cung cấp và đặc tả vị trí ảnh |
| docs/QA.md | Phạm vi kiểm chứng và các mục loại trừ |
| KG_00_registry.json | Sổ đăng ký chỉ mục tri thức của loạt bài |

Sản xuất: Ahn Sangsun (Ahn, Sang-Sun). Các nhân vật sử dụng gói do người dùng cung cấp. Giấy phép phân phối và địa chỉ công khai được để lại cho người đăng quyết định.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория Google Таблиц Хару

Русскоязычная версия HTML-пособия: исходные данные → обработка → результат в таблицах по Google Таблицам.
Порядок изучения: **РАЗДЕЛ 09 → РАЗДЕЛ 08 → РАЗДЕЛ 07 → РАЗДЕЛ 10**.
Оглавление: 1 раздел, 11 глав, 67 учебных пунктов и 201 дополнительный пример.

## Язык

Эту серию можно читать на корейском оригинале и на 6 языковых версиях.

- Как выбрать: в верхнем меню нажмите поле выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на соответствующем языке. Если открыт адрес языковой версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Начало

[Открыть полное оглавление](index.ru.html)

Откройте `index.html` в распакованной папке. Файл входа по умолчанию для GitHub Pages — `index.html` в нижнем регистре. Не переименовывайте его в `INDEX.html`, так как это может изменить путь входа по умолчанию.
Практический код каждой главы включён в её собственный HTML, поэтому не нужны отдельная установка, сервер, сборка или CDN. После вставки обложек храните и публикуйте также `assets/covers/`.

## Глава

| Порядок | Страница | Число пунктов | Доп. примеры |
|---|---|---:|---:|
| 1 | [09-01 · От суммы до условных итогов](section-09-01.ru.html) | 9 | 27 |
| 2 | [09-02 · Ранги, округление и очистка строк](section-09-02.ru.html) | 9 | 27 |
| 3 | [09-03 · От очистки текста до ссылок и поиска](section-09-03.ru.html) | 8 | 24 |
| 4 | [09-04 · Расчёт дат и динамические списки](section-09-04.ru.html) | 8 | 24 |
| 5 | [08-01 · Ссылки, массивы и заполнение разом](section-08-01.ru.html) | 5 | 15 |
| 6 | [07-01 · Группировка в сводной таблице и проверка источника](section-07-01.ru.html) | 4 | 12 |
| 7 | [07-02 · Представление сводной таблицы, группы и срезы](section-07-02.ru.html) | 4 | 12 |
| 8 | [10-01 · Разделение, регулярные выражения и изображения](section-10-01.ru.html) | 5 | 15 |
| 9 | [10-02 · Мини-диаграммы и внешние данные](section-10-02.ru.html) | 6 | 18 |
| 10 | [10-03 · Запросы, агрегация и сведение с QUERY](section-10-03.ru.html) | 5 | 15 |
| 11 | [10-04 · Финансовые данные, перевод и определение языка](section-10-04.ru.html) | 4 | 12 |

## Публикация на GitHub Pages

1. Загружайте в репозиторий не сам ZIP, а **содержимое** распакованного архива.
2. В корне репозитория должны лежать вместе `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` и `cover-manifest.json`.
3. В Settings → Pages репозитория выберите ветку и корневую папку, которые вы загрузили, как источник публикации.
4. Откройте реальный адрес Pages, который выдал GitHub. Имя пользователя и название репозитория не были предоставлены, поэтому публичный адрес в этом документе не придумывался.
5. Сохраняйте регистр символов в именах файлов. Все внутренние ссылки и пути к обложкам написаны относительными, чтобы работать и в подпути репозитория.

Загрузку на GitHub и публикацию выполняет пользователь самостоятельно.

## Создание обложек в Genspark → вставка в HTML

Каждая обложка имеет размер 1280×1280, квадрат 1:1. Всего 12 изображений: 1 для оглавления и 11 для глав.

1. Прикрепите 4 персонажа из папки `references/` отдельного набора промптов и создайте обложки по инструкциям из `prompts/`.
2. Сохраняйте файлы под заданными именами, например `cover-index.png`, `cover-09-01.png`. Принимаются также JPG и WebP с тем же базовым именем.
3. Упакуйте 12 изображений в ZIP и передайте Хару. Можно передать и часть файлов — соответствующие страницы будут обновлены по мере поступления.
4. Хару проверит целевые HTML по `cover-manifest.json` и вставит изображения обложек с alt, width и height. Различаются версии WebP для публикации и исходники; проверяется, чтобы полное изображение 1:1 не обрезалось.
5. Существующий текст, таблицы, формулы и викторины сохраняются; обновляются оглавление, пути к обложкам и набор файлов. Проверка экрана пропущена по указанию пользователя.

Сейчас вставлены **обложка оглавления и 11 обложек глав — всего 12**. Предоставленные исходные WebP 1280×1280 размещены в `assets/covers/` без пересжатия и обрезки. Загрузите вместе HTML и папку assets.
Точное соответствие имён файлов обложек и HTML указано в [cover-manifest.json](cover-manifest.json). Индивидуальные инструкции также есть в `docs/COVER_*.md`.
На изображениях не нарисованы заголовки, буквы, цифры, формулы и логотипы; заголовки выводятся в HTML.

## Практика и проверка

- Входные данные дополнительных примеров начинаются с ячейки A1 новой таблицы Google Sheets, выходные — с столбца H. Это самостоятельные практические задания.
- Сохранены считанные значения и реальные ссылки 66 исходных готовых примеров. Исходные таблицы показаны до 14-й строки; адреса ячеек и формулы смотрите по ссылкам.
- Названия пунктов унифицированы как пункт A, пункт B и пункт C.
- Из 201 новых примеров 150 формульных проверены в реальном Google Sheets. Исправлены 3 случая с типом числа в SPLIT, после чего проверка повторена.
- Реальные меню и остальные 51 внешнее подключение не проверялись. Проверка экрана пропущена по запросу пользователя.
- Результаты дат, случайных чисел, курсов акций, перевода и веб-данных зависят от времени запуска, прав доступа и предоставляемых сервисов. HTML — это демонстрационный воспроизводящий экран, а не сам движок Google Sheets.
- Результаты проверки функций, ссылок и комплекта онтологии и её объём — в [docs/QA.md](docs/QA.md), записи проверки реальных формул — в [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Браузерное хранилище и cookie не используются; состояние упражнений сбрасывается при обновлении страницы.

## Состав файлов

| Файл / папка | Назначение |
|---|---|
| index.html | Полное оглавление GitHub Pages |
| section-*.html | 11 учебных глав |
| assets/covers/ | Изображения 12 обложек, уже вставленных в HTML |
| cover-manifest.json | Соответствие исходных имён файлов обложек и целевых HTML |
| docs/COVER_*.md | Промпты 1280×1280 для Genspark |
| docs/IMG_*.md | Предоставленные персонажи и спецификация мест под изображения |
| docs/QA.md | Объём проверки и исключённые позиции |
| KG_00_registry.json | Реестр индекса знаний серии |

Автор: Ан Сансун (Ahn, Sang-Sun). Персонажи взяты из предоставленного пакета пользователя. Лицензия распространения и публичный адрес остаются на усмотрение публикующего.

---

<a id="en"></a>

# Haru's Google Sheets Lab

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
It contains 1 table of contents, 11 chapters, 67 study items, and 201 extra examples.

## Languages

This series is available as the original Korean edition and 6 foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (and so on) to the end of the address to open that language directly.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Start

[Open full table of contents](index.en.html)

Open `index.html` in the unzipped folder. The default entry file for GitHub Pages is also the lowercase `index.html`. Do not rename it to `INDEX.html`, because the default entry path may change.
The practice code in each chapter is included in its own HTML, so no separate installation, server, build, or CDN is needed. After the covers are inserted, keep and publish `assets/covers/` as well.

## Chapter

| Order | Page | Item count | Extra examples |
|---|---|---:|---:|
| 1 | [09-01 · From totals to conditional aggregation](section-09-01.en.html) | 9 | 27 |
| 2 | [09-02 · Ranking, rounding, and text cleanup](section-09-02.en.html) | 9 | 27 |
| 3 | [09-03 · From text cleanup to references and lookup](section-09-03.en.html) | 8 | 24 |
| 4 | [09-04 · Date calculations and dynamic lists](section-09-04.en.html) | 8 | 24 |
| 5 | [08-01 · References, arrays, and filling in one go](section-08-01.en.html) | 5 | 15 |
| 6 | [07-01 · Grouping with pivots and checking the basis](section-07-01.en.html) | 4 | 12 |
| 7 | [07-02 · Pivot expressions, groups, and slicers](section-07-02.en.html) | 4 | 12 |
| 8 | [10-01 · Splitting, regular expressions, and images](section-10-01.en.html) | 5 | 15 |
| 9 | [10-02 · Small charts and external data](section-10-02.en.html) | 6 | 18 |
| 10 | [10-03 · Querying, aggregating, and combining with QUERY](section-10-03.en.html) | 5 | 15 |
| 11 | [10-04 · Financial data, translation, and language detection](section-10-04.en.html) | 4 | 12 |

## Publishing on GitHub Pages

1. Upload the **contents** of the unzipped folder to the repository root, not the ZIP file itself.
2. Place `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/`, and `cover-manifest.json` together at the root.
3. In the repository Settings → Pages, choose the branch and root folder you uploaded to as the publishing source.
4. Visit the actual Pages address that GitHub provides. Since no username or repository name was provided, no public address was made up in this document.
5. Keep the file name capitalization exactly as is. All internal links and cover paths are written as relative paths so they also work under a repository subpath.

GitHub uploading and publishing are done by you directly.

## Genspark cover creation → HTML insertion

Each cover is 1280×1280, a 1:1 square. There is 1 table of contents cover and 11 chapter covers, 12 in total.

1. Attach the 4 character images in the `references/` folder of the separate prompt bundle, and create each cover with the matching instruction in `prompts/`.
2. Save them under fixed file names such as `cover-index.png` and `cover-09-01.png`. JPG and WebP are accepted with the same stem.
3. Bundle the 12 images into a ZIP and send it to Haru. You can send only some first, and those pages can be updated first.
4. Haru checks the target HTML according to `cover-manifest.json` and inserts the cover image with its alt, width, and height. The WebP distribution copy is kept separate from the originals, and the marking ensures the full 1:1 image is not cropped.
5. Keep the existing text, tables, formulas, and quizzes, and update the table of contents, cover paths, and file bundle. Screen review is skipped per the user's instruction.

The current state is **table of contents 1 cover and chapters 11 covers, 12 covers in total, all inserted**. The user-supplied 1280×1280 WebP originals were placed in `assets/covers/` without recompression or cropping. Upload the HTML and assets folder together.
The exact mapping between cover files and the HTML is in [cover-manifest.json](cover-manifest.json). The individual instructions are also in `docs/COVER_*.md`.
The images do not draw titles, letters, numbers, formulas, or logos; titles are displayed in HTML.

## Practice and verification

- The input for the extra examples starts at A1 of a new Google Sheet, and the output uses column H onward; they are standalone practice exercises.
- The read values and actual links of the 66 original completed examples were preserved. The original table shows only the first 14 rows; check the original cell addresses and formulas through the link.
- Branch names were unified as Branch A, Branch B, and Branch C.
- Of the 201 new items, 150 formula examples were tested in an actual Google Sheet. Three SPLIT numeric type cases were corrected and retested.
- The actual menus and the remaining 51 external integrations are unverified. Actual screen review is skipped per the user's request.
- Results for dates, random numbers, stock prices, translation, and web data depend on the run time, permissions, and the service provided. The HTML is a demonstration replay screen, not the Google Sheets engine itself.
- Results and scope of the checks on features, links, and the ontology bundle are in [docs/QA.md](docs/QA.md), and the record of the actual formula checks is in [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Browser storage and cookies are not used; practice state resets when the page is refreshed.

## Contents

| File / folder | Purpose |
|---|---|
| index.html | Full GitHub Pages table of contents |
| section-*.html | 11 study chapters |
| assets/covers/ | The 12 cover images, with insertion completed |
| cover-manifest.json | Mapping of cover source file names to target HTML |
| docs/COVER_*.md | 1280×1280 cover prompts for Genspark |
| docs/IMG_*.md | Provided characters and image slot specifications |
| docs/QA.md | Verification scope and excluded items |
| KG_00_registry.json | Series knowledge index registry |

Created by Ahn, Sang-Sun (Ahn Sangsun). The characters use the user-provided package. Distribution license and public address are left as items for the publisher to decide.

---

<a id="zh"></a>

# 小夏的 Google 表格实验室

用韩语 HTML 教材，以数据表说明谷歌表格的原始 → 处理 → 结果。
学习顺序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
包含 1 个目录、11 个章节、67 个学习项目、201 个补充示例。

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 开始

[打开完整目录](index.zh.html)

打开解压后文件夹中的 `index.html`。GitHub Pages 的默认入口文件也是小写的 `index.html`。若改名为 `INDEX.html`，默认入口路径可能失效，因此不要使用该名称。
每个章节的实习代码都包含在各自的 HTML 中，无需单独安装、服务器、构建或 CDN。插入封面后，请一并保存和发布 `assets/covers/`。

## 章节

| 顺序 | 页面 | 项目数 | 补充示例 |
|---|---|---:|---:|
| 1 | [09-01 · 从求和到条件汇总](section-09-01.zh.html) | 9 | 27 |
| 2 | [09-02 · 排名、取整与文本整理](section-09-02.zh.html) | 9 | 27 |
| 3 | [09-03 · 文本清理到引用与查找](section-09-03.zh.html) | 8 | 24 |
| 4 | [09-04 · 日期计算与动态列表](section-09-04.zh.html) | 8 | 24 |
| 5 | [08-01 · 引用、数组与一次性填充](section-08-01.zh.html) | 5 | 15 |
| 6 | [07-01 · 用数据透视表分组并核对依据](section-07-01.zh.html) | 4 | 12 |
| 7 | [07-02 · 数据透视表表达、分组与切片器](section-07-02.zh.html) | 4 | 12 |
| 8 | [10-01 · 拆分、正则与图片](section-10-01.zh.html) | 5 | 15 |
| 9 | [10-02 · 迷你图表与外部数据](section-10-02.zh.html) | 6 | 18 |
| 10 | [10-03 · 用 QUERY 查询、汇总与合并](section-10-03.zh.html) | 5 | 15 |
| 11 | [10-04 · 金融数据、翻译与语言检测](section-10-04.zh.html) | 4 | 12 |

## GitHub Pages 发布

1. 上传的是解压后的**内容**，而不是 ZIP 文件本身，请将其上传到仓库根目录。
2. 根目录应同时包含 `index.html`、`section-*.html`、`README.md`、`docs/`、`assets/` 与 `cover-manifest.json`。
3. 在仓库 Settings → Pages 中，选择已上传的分支和根文件夹作为发布目标。
4. 请通过 GitHub 提供的实际 Pages 地址访问。由于未提供用户名和仓库名，本文档未虚构公开地址。
5. 请保持文件名的大小写不变。所有内部链接和封面路径均使用相对路径，因此在仓库子路径下也能正常使用。

GitHub 上传与发布操作由用户自行完成。

## Genspark 封面制作 → 插入 HTML

每张封面为 1280×1280 的正方形（1:1），目录 1 张，章节 11 张，共 12 张。

1. 附上单独提示词包中 `references/` 的 4 张角色图，并使用 `prompts/` 中对应的指令制作封面。
2. 按固定文件名保存，如 `cover-index.png`、`cover-09-01.png`。JPG 与 WebP 也可使用相同的主文件名。
3. 把 12 张图片打包成 ZIP 交给 Haru。即使只先交付一部分，也可以从对应页面开始应用。
4. Haru 按照 `cover-manifest.json` 确认目标 HTML，并插入封面图片·alt·width·height。区分 WebP 发布版和原图，显示时保证 1:1 的完整图片不被裁切。
5. 保留原有正文、表格、公式与测验，并更新目录、封面路径和文件包。按用户指示，略过屏幕检查。

当前状态为**已完成目录 1 张、章节 11 张，共 12 张封面插入**。用户提供的 1280×1280 WebP 原件未经重新压缩或裁剪，已放入 `assets/covers/`。请将 HTML 与 assets 文件夹一并上传。
封面文件名与 HTML 的对应关系见 [cover-manifest.json](cover-manifest.json)。各图的单独指令也在 `docs/COVER_*.md` 中。
图片中不绘制标题、文字、数字、公式或标志，标题以 HTML 形式显示。

## 实习与验证

- 补充示例的输入从新 Google 表格的 A1 开始，输出从 H 列开始，为独立实习。
- 保留了原版完成示例 66 个的读取值与实际链接。原版表格仅显示前 14 行，原始单元格地址与公式请在链接中查看。
- 地点名称统一为 A地点、B地点、C地点。
- 新增 201 个中，已在实际 Google 表格中检验 150 个公式示例。修正了 SPLIT 的 3 处数字类型问题并重新检验。
- 实际菜单及其余 51 个外部连接未经验证。按用户要求，略过实际屏幕检查。
- 日期、随机数、股价、翻译与网页数据的结果会因运行时间、权限和提供的服务而异。HTML 是用于说明的重放画面，并非 Google 表格引擎本身。
- 功能、链接与本体论包的检查结果及范围见 [docs/QA.md](docs/QA.md)，实际公式检验记录见 [docs/native-formula-results.csv](docs/native-formula-results.csv)。
- 不使用浏览器存储或 Cookie，练习状态刷新后会重置。

## 构成文件

| 文件·文件夹 | 用途 |
|---|---|
| index.html | GitHub Pages 完整目录 |
| section-*.html | 11 个学习章节 |
| assets/covers/ | 已插入的 12 张封面图片 |
| cover-manifest.json | 封面原始文件名与目标 HTML 的对应表 |
| docs/COVER_*.md | Genspark 用 1280×1280 封面提示词 |
| docs/IMG_*.md | 所提供角色与图片位置的规范 |
| docs/QA.md | 验证范围及排除项目 |
| KG_00_registry.json | 系列知识索引登记簿 |

制作：Ahn Sangsun (Ahn, Sang-Sun)。角色使用了用户提供的素材包。发布许可证·公开地址留给发布者决定。

---

<a id="ja"></a>

# ハルの Google スプレッドシート研究室

Googleスプレッドシートの原本 → 処理 → 結果をデータテーブルで説明する韓国語HTML教材です。
学習順序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
目次1つ、チャプター11個、学習項目67個、追加例題201個を含みます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部メニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合はその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開きます。
- 言語版ファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 開始

[全体目次を開く](index.ja.html)

解凍したフォルダの`index.html`を開きます。GitHub Pagesの既定の入口ファイルも小文字の`index.html`です。`INDEX.html`に変えると既定の入口パスが変わる可能性があるため使用しません。
各チャプターの実習コードは独自のHTMLに含まれており、別途インストール・サーバー・ビルド・CDNは不要です。表紙の挿入後は`assets/covers/`も一緒に保管・公開します。

## チャプター

| 順序 | ページ | 項目数 | 追加例題 |
|---|---|---:|---:|
| 1 | [09-01 · 合計から条件別集計まで](section-09-01.ja.html) | 9 | 27 |
| 2 | [09-02 · 順位・四捨五入と文字列の整え方](section-09-02.ja.html) | 9 | 27 |
| 3 | [09-03 · 文字の整理から参照・検索まで](section-09-03.ja.html) | 8 | 24 |
| 4 | [09-04 · 日付計算と動的リスト](section-09-04.ja.html) | 8 | 24 |
| 5 | [08-01 · 参照・配列・一括入力](section-08-01.ja.html) | 5 | 15 |
| 6 | [07-01 · ピボットでまとめて根拠を確認](section-07-01.ja.html) | 4 | 12 |
| 7 | [07-02 · ピボットの表現・グループ・スライサー](section-07-02.ja.html) | 4 | 12 |
| 8 | [10-01 · 分割・正規表現・画像](section-10-01.ja.html) | 5 | 15 |
| 9 | [10-02 · 小さなグラフと外部データ](section-10-02.ja.html) | 6 | 18 |
| 10 | [10-03 · QUERYで照会・集計・取りまとめ](section-10-03.ja.html) | 5 | 15 |
| 11 | [10-04 · 金融データ・翻訳・言語判定](section-10-04.ja.html) | 4 | 12 |

## GitHub Pagesへの公開

1. ZIPそのものではなく、解凍した**中身**をリポジトリのルートにアップロードします。
2. ルートに`index.html`、`section-*.html`、`README.md`、`docs/`、`assets/`、`cover-manifest.json`を一緒に置きます。
3. リポジトリのSettings → Pagesで、アップロードしたブランチとルートフォルダを公開対象に選びます。
4. GitHubが発行した実際のPagesアドレスにアクセスします。ユーザー名・リポジトリ名が提供されていないため、この文書では公開アドレスを勝手に作成していません。
5. ファイル名の大文字・小文字はそのまま保ちます。すべての内部リンクと表紙のパスは、リポジトリのサブパスでも使えるように相対パスで書いています。

GitHubへのアップロード・公開作業はユーザーが直接行います。

## Gensparkで表紙を作成 → HTMLへ挿入

各表紙は1280×1280の正方形（1:1）です。目次1枚とチャプター11枚、合計12枚です。

1. 別のプロンプトセットの`references/`にあるキャラクター4枚を添付し、`prompts/`の該当指示文で表紙を作成します。
2. `cover-index.png`、`cover-09-01.png`のように決められたファイル名で保存します。JPG・WebPも同じstemで受け取ります。
3. 画像12枚をZIPにまとめてハルに渡します。一部だけ先に渡しても、そのページから反映できます。
4. ハルが`cover-manifest.json`に従って対象HTMLを確認し、表紙画像・alt・width・heightを挿入します。WebPの配布版と原本を区別し、1:1の全体画像が切れないように表示します。
5. 既存の本文・表・数式・クイズは維持し、目次・表紙のパス・ファイルの束を更新します。画面の検収はユーザーの指示により省略します。

現在は**目次1枚・チャプター11枚、合計12枚の表紙挿入が完了**した状態です。ユーザーが提供した1280×1280のWebP原本を再圧縮も切り抜きもせず、`assets/covers/`に配置しました。HTMLとassetsフォルダを一緒にアップロードしてください。
表紙ファイル名とHTMLの正確な対応は[cover-manifest.json](cover-manifest.json)にあります。個別の指示文は`docs/COVER_*.md`にもあります。
画像には題名・文字・数字・数式・ロゴを描かず、題名はHTMLで表示します。

## 実習と検証

- 追加例題の入力は新しいGoogleシートのA1から、出力はH列から使う独立した実習です。
- 元の完成例題66個の読み取った値と実際のリンクを保存しました。元の表は先頭14行まで表示し、元のセル番地・数式はリンクで確認します。
- 拠点名はA拠点・B拠点・C拠点に統一しました。
- 新規201個のうち150個の数式例題を実際のGoogleシートで検査しました。SPLITの数値型3件を修正し、再検査しました。
- 実際のメニュー・残り外部連携51個は未検証です。実際の画面検収はユーザーの要請により省略します。
- 日付・乱数・株価・翻訳・ウェブデータの結果は、実行時点・権限・提供サービスによって変わります。HTMLは説明用の再生画面であり、Googleシートのエンジンそのものではありません。
- 機能・リンク・オントロジーの束の検査結果と範囲は[docs/QA.md](docs/QA.md)、実際の数式検査記録は[docs/native-formula-results.csv](docs/native-formula-results.csv)にあります。
- ブラウザのストレージ・クッキーは使わず、練習の状態はページを再読み込みすると初期化されます。

## 構成ファイル

| ファイル・フォルダ | 用途 |
|---|---|
| index.html | GitHub Pages全体目次 |
| section-*.html | 11個の学習チャプター |
| assets/covers/ | 挿入が完了した12枚の表紙画像 |
| cover-manifest.json | 表紙の元のファイル名と対象HTMLの対応表 |
| docs/COVER_*.md | Genspark用の1280×1280表紙プロンプト |
| docs/IMG_*.md | 提供キャラクターと画像枠の仕様 |
| docs/QA.md | 検証範囲と対象外項目 |
| KG_00_registry.json | シリーズ知識索引の登録簿 |

制作：安相善（Ahn, Sang-Sun）。キャラクターはユーザー提供のパッケージを使用しました。配布ライセンスと公開アドレスは、公開者が決める項目として残しています。

---

<a id="uz"></a>

# Harunning Google Sheets laboratoriyasi

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
U jadvalda 1 ta mundarija, 11 ta bob, 67 ta o‘quv bandi va 201 ta qo‘shimcha misol bor.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tildagi nashr sifatida ko‘riladi.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki o‘ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys tilidagi sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, u to‘g‘ridan-to‘g‘ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha til to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Boshlash

[To‘liq mundarijani ochish](index.uz.html)

Arxivdan chiqarilgan papkadagi `index.html` faylini oching. GitHub Pages ning standart kirish fayli ham kichik harfli `index.html`. `INDEX.html` deb nomlasangiz, standart kirish manzili o‘zgarishi mumkin, shuning uchun ishlatmang.
Har bir bobning amaliy kodi o‘z HTML faylida joylashgan, alohida o‘rnatish, server, build yoki CDN kerak emas. Muqovalar joylashtirilgandan keyin `assets/covers/` ham birga saqlanadi va joylashtiriladi.

## Bob

| Tartib | Sahifa | Bandlar soni | Qo‘shimcha misollar |
|---|---|---:|---:|
| 1 | [09-01 · Yig‘indidan shartli jamlashgacha](section-09-01.uz.html) | 9 | 27 |
| 2 | [09-02 · Reyting, yaxlitlash va matnni tozalash](section-09-02.uz.html) | 9 | 27 |
| 3 | [09-03 · Matnni tozalashdan havola va qidiruvgacha](section-09-03.uz.html) | 8 | 24 |
| 4 | [09-04 · Sana hisoblari va dinamik ro‘yxat](section-09-04.uz.html) | 8 | 24 |
| 5 | [08-01 · Havolalar, massivlar va bir martada to‘ldirish](section-08-01.uz.html) | 5 | 15 |
| 6 | [07-01 · Pivot bilan guruhlash va asosni tekshirish](section-07-01.uz.html) | 4 | 12 |
| 7 | [07-02 · Pivot ifodalari, guruhlash va slayserlar](section-07-02.uz.html) | 4 | 12 |
| 8 | [10-01 · Bo‘lish, regex va rasmlar](section-10-01.uz.html) | 5 | 15 |
| 9 | [10-02 · Kichik diagrammalar va tashqi ma’lumotlar](section-10-02.uz.html) | 6 | 18 |
| 10 | [10-03 · QUERY bilan so‘rov, jamlash va yig‘ish](section-10-03.uz.html) | 5 | 15 |
| 11 | [10-04 · Moliyaviy ma’lumotlar, tarjima va til aniqlash](section-10-04.uz.html) | 4 | 12 |

## GitHub Pages’ga joylash

1. ZIP faylning o‘zini emas, arxivdan chiqarilgan **mazmunini** repozitoriy ildiziga yuklang.
2. Ildizda `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` va `cover-manifest.json` birga turishi kerak.
3. Repozitoriy Settings → Pages bo‘limida yuklangan tarmoq va ildiz papkasini joylash manbai sifatida tanlang.
4. GitHub bergan haqiqiy Pages manziliga kiring. Foydalanuvchi nomi va repozitoriy nomi berilmagani uchun bu hujjatda ochiq manzil o‘ylab topilmagan.
5. Fayl nomlarining katta-kichik harflari saqlanadi. Barcha ichki havolalar va muqova yo‘llari repozitoriy ichki yo‘lida ham ishlashi uchun nisbiy yo‘l bilan yozilgan.

GitHub’ga yuklash va joylash ishlarini foydalanuvchining o‘zi bajaradi.

## Genspark bilan muqova yaratish → HTML’ga joylash

Har bir muqova 1280×1280, kvadrat 1:1. Mundarija uchun 1 ta va 11 ta bob uchun, jami 12 ta muqova.

1. Alohida prompt to‘plamidagi `references/` dan 4 ta personaj rasmini biriktirib, `prompts/` dagi tegishli ko‘rsatmalar bilan muqova yarating.
2. `cover-index.png`, `cover-09-01.png` kabi belgilangan fayl nomlari bilan saqlang. JPG yoki WebP ham xuddi shu stem bilan qabul qilinadi.
3. 12 ta rasmni ZIP qilib Haruga yuboring. Avval bir qismini yuborsangiz, o‘sha sahifalardan boshlab aks ettirish mumkin.
4. Haru `cover-manifest.json` bo‘yicha tegishli HTML larni tekshiradi va muqova rasmi, alt, width va height ni joylaydi. WebP joylashtirish nusxasi va asl nusxa farqlanadi hamda 1:1 to‘liq rasm kesilmasligi belgilanadi.
5. Mavjud matn, jadval, formula va testlar saqlanadi; mundarija, muqova yo‘llari va fayl to‘plami yangilanadi. Ekran tekshiruvi foydalanuvchi ko‘rsatmasiga ko‘ra o‘tkazib yuboriladi.

Hozircha **mundarija 1 ta, bob 11 ta, jami 12 ta muqova joylashtirilgan** holatda. Foydalanuvchi bergan 1280×1280 WebP asl nusxalari qayta siqilmasdan va kesilmasdan `assets/covers/` ga joylashtirilgan. HTML va assets papkasini birga yuklang.
Muqova fayl nomlari va HTML ga aniq moslik [cover-manifest.json](cover-manifest.json) da. Alohida ko‘rsatmalar `docs/COVER_*.md` da ham bor.
Rasmlarga sarlavha, matn, raqam, formula yoki logotip chizilmagan; sarlavhalar HTML orqali ko‘rsatiladi.

## Amaliyot va tekshiruv

- Qo‘shimcha misollarning kiritish qismi yangi Google Sheets da A1 dan, chiqish qismi H ustunidan boshlanadi va ular mustaqil amaliyotlar.
- Asl tayyor 66 ta misolning o‘qilgan qiymatlari va haqiqiy havolalari saqlangan. Asl jadval birinchi 14 qatorgacha ko‘rsatiladi; asl katak manzillari va formulalar havolada ko‘riladi.
- Hudud nomlari A hudud, B hudud, C hudud shaklida yagona qilingan.
- Yangi 201 ta misolning 150 tasi haqiqiy Google Sheets da formula sifatida tekshirildi. SPLIT ning 3 ta raqamli tur xatosi tuzatilib, qayta tekshirildi.
- Haqiqiy menyular va qolgan 51 ta tashqi integratsiya tekshirilmagan. Ekran tekshiruvi foydalanuvchi so‘rovi bilan o‘tkazib yuborilgan.
- Sana, tasodifiy sonlar, aksiya kurslari, tarjima va veb ma’lumotlari natijalari bajarilish vaqti, ruxsatlar va xizmat turiga qarab farq qilishi mumkin. HTML tushuntirish uchun qayta ijro ko‘rinishi; Google Sheets mexanizmi emas.
- Funksiya, havola va ontologiya to‘plami tekshiruvi natijalari va doirasi [docs/QA.md](docs/QA.md) da, haqiqiy formula tekshiruvi yozuvlari [docs/native-formula-results.csv](docs/native-formula-results.csv) da.
- Brauzer xotirasi yoki cookie ishlatilmaydi; mashq holati sahifa yangilanganda tiklanadi.

## Tarkib fayllari

| Fayl va papka | Vazifasi |
|---|---|
| index.html | GitHub Pages uchun to‘liq mundarija |
| section-*.html | 11 ta o‘quv bobi |
| assets/covers/ | Joylashtirilgan 12 ta muqova rasmi |
| cover-manifest.json | Muqova asl fayl nomlari va maqsad HTML xaritasi |
| docs/COVER_*.md | Genspark uchun 1280×1280 muqova promptlari |
| docs/IMG_*.md | Berilgan personajlar va rasm joylari spetsifikatsiyasi |
| docs/QA.md | Tekshiruv doirasi va istisno qilingan bandlar |
| KG_00_registry.json | Seriya bilimlar indeksi ro‘yxati |

Muallif: Ahn Sangsun (Ahn, Sang-Sun). Qahramonlar foydalanuvchi taqdim etgan paketdan olingan. Tarqatish litsenziyasi va ochiq manzil nashr etuvchi belgilaydigan band sifatida qoldirildi.

---

<a id="ru"></a>

# Лаборатория Google Таблиц Хару

Русскоязычная версия HTML-пособия: исходные данные → обработка → результат в таблицах по Google Таблицам.
Порядок изучения: **РАЗДЕЛ 09 → РАЗДЕЛ 08 → РАЗДЕЛ 07 → РАЗДЕЛ 10**.
Оглавление: 1 раздел, 11 глав, 67 учебных пунктов и 201 дополнительный пример.

## Язык

Эту серию можно читать на корейском оригинале и на 6 языковых версиях.

- Как выбрать: в верхнем меню нажмите поле выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на соответствующем языке. Если открыт адрес языковой версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Начало

[Открыть полное оглавление](index.ru.html)

Откройте `index.html` в распакованной папке. Файл входа по умолчанию для GitHub Pages — `index.html` в нижнем регистре. Не переименовывайте его в `INDEX.html`, так как это может изменить путь входа по умолчанию.
Практический код каждой главы включён в её собственный HTML, поэтому не нужны отдельная установка, сервер, сборка или CDN. После вставки обложек храните и публикуйте также `assets/covers/`.

## Глава

| Порядок | Страница | Число пунктов | Доп. примеры |
|---|---|---:|---:|
| 1 | [09-01 · От суммы до условных итогов](section-09-01.ru.html) | 9 | 27 |
| 2 | [09-02 · Ранги, округление и очистка строк](section-09-02.ru.html) | 9 | 27 |
| 3 | [09-03 · От очистки текста до ссылок и поиска](section-09-03.ru.html) | 8 | 24 |
| 4 | [09-04 · Расчёт дат и динамические списки](section-09-04.ru.html) | 8 | 24 |
| 5 | [08-01 · Ссылки, массивы и заполнение разом](section-08-01.ru.html) | 5 | 15 |
| 6 | [07-01 · Группировка в сводной таблице и проверка источника](section-07-01.ru.html) | 4 | 12 |
| 7 | [07-02 · Представление сводной таблицы, группы и срезы](section-07-02.ru.html) | 4 | 12 |
| 8 | [10-01 · Разделение, регулярные выражения и изображения](section-10-01.ru.html) | 5 | 15 |
| 9 | [10-02 · Мини-диаграммы и внешние данные](section-10-02.ru.html) | 6 | 18 |
| 10 | [10-03 · Запросы, агрегация и сведение с QUERY](section-10-03.ru.html) | 5 | 15 |
| 11 | [10-04 · Финансовые данные, перевод и определение языка](section-10-04.ru.html) | 4 | 12 |

## Публикация на GitHub Pages

1. Загружайте в репозиторий не сам ZIP, а **содержимое** распакованного архива.
2. В корне репозитория должны лежать вместе `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` и `cover-manifest.json`.
3. В Settings → Pages репозитория выберите ветку и корневую папку, которые вы загрузили, как источник публикации.
4. Откройте реальный адрес Pages, который выдал GitHub. Имя пользователя и название репозитория не были предоставлены, поэтому публичный адрес в этом документе не придумывался.
5. Сохраняйте регистр символов в именах файлов. Все внутренние ссылки и пути к обложкам написаны относительными, чтобы работать и в подпути репозитория.

Загрузку на GitHub и публикацию выполняет пользователь самостоятельно.

## Создание обложек в Genspark → вставка в HTML

Каждая обложка имеет размер 1280×1280, квадрат 1:1. Всего 12 изображений: 1 для оглавления и 11 для глав.

1. Прикрепите 4 персонажа из папки `references/` отдельного набора промптов и создайте обложки по инструкциям из `prompts/`.
2. Сохраняйте файлы под заданными именами, например `cover-index.png`, `cover-09-01.png`. Принимаются также JPG и WebP с тем же базовым именем.
3. Упакуйте 12 изображений в ZIP и передайте Хару. Можно передать и часть файлов — соответствующие страницы будут обновлены по мере поступления.
4. Хару проверит целевые HTML по `cover-manifest.json` и вставит изображения обложек с alt, width и height. Различаются версии WebP для публикации и исходники; проверяется, чтобы полное изображение 1:1 не обрезалось.
5. Существующий текст, таблицы, формулы и викторины сохраняются; обновляются оглавление, пути к обложкам и набор файлов. Проверка экрана пропущена по указанию пользователя.

Сейчас вставлены **обложка оглавления и 11 обложек глав — всего 12**. Предоставленные исходные WebP 1280×1280 размещены в `assets/covers/` без пересжатия и обрезки. Загрузите вместе HTML и папку assets.
Точное соответствие имён файлов обложек и HTML указано в [cover-manifest.json](cover-manifest.json). Индивидуальные инструкции также есть в `docs/COVER_*.md`.
На изображениях не нарисованы заголовки, буквы, цифры, формулы и логотипы; заголовки выводятся в HTML.

## Практика и проверка

- Входные данные дополнительных примеров начинаются с ячейки A1 новой таблицы Google Sheets, выходные — с столбца H. Это самостоятельные практические задания.
- Сохранены считанные значения и реальные ссылки 66 исходных готовых примеров. Исходные таблицы показаны до 14-й строки; адреса ячеек и формулы смотрите по ссылкам.
- Названия пунктов унифицированы как пункт A, пункт B и пункт C.
- Из 201 новых примеров 150 формульных проверены в реальном Google Sheets. Исправлены 3 случая с типом числа в SPLIT, после чего проверка повторена.
- Реальные меню и остальные 51 внешнее подключение не проверялись. Проверка экрана пропущена по запросу пользователя.
- Результаты дат, случайных чисел, курсов акций, перевода и веб-данных зависят от времени запуска, прав доступа и предоставляемых сервисов. HTML — это демонстрационный воспроизводящий экран, а не сам движок Google Sheets.
- Результаты проверки функций, ссылок и комплекта онтологии и её объём — в [docs/QA.md](docs/QA.md), записи проверки реальных формул — в [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Браузерное хранилище и cookie не используются; состояние упражнений сбрасывается при обновлении страницы.

## Состав файлов

| Файл / папка | Назначение |
|---|---|
| index.html | Полное оглавление GitHub Pages |
| section-*.html | 11 учебных глав |
| assets/covers/ | Изображения 12 обложек, уже вставленных в HTML |
| cover-manifest.json | Соответствие исходных имён файлов обложек и целевых HTML |
| docs/COVER_*.md | Промпты 1280×1280 для Genspark |
| docs/IMG_*.md | Предоставленные персонажи и спецификация мест под изображения |
| docs/QA.md | Объём проверки и исключённые позиции |
| KG_00_registry.json | Реестр индекса знаний серии |

Автор: Ан Сансун (Ahn, Sang-Sun). Персонажи взяты из предоставленного пакета пользователя. Лицензия распространения и публичный адрес остаются на усмотрение публикующего.

---

<a id="vi"></a>

# Phòng thí nghiệm Google Sheets của Haru

Sách giáo khoa HTML tiếng Hàn giải thích quy trình gốc → xử lý → kết quả của Google Sheets dưới dạng bảng dữ liệu.
Thứ tự học: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
Gồm 1 mục lục, 11 chương, 67 mục học và 201 ví dụ bổ sung.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở trực tiếp bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bắt đầu

[Mở toàn bộ mục lục](index.vi.html)

Mở `index.html` trong thư mục đã giải nén. Tệp vào mặc định của GitHub Pages cũng là `index.html` viết thường. Không đổi tên thành `INDEX.html` vì đường dẫn vào mặc định có thể thay đổi.
Mã thực hành của mỗi chương nằm trong chính HTML của chương đó, không cần cài đặt, máy chủ, bước build hay CDN riêng. Sau khi chèn bìa, hãy lưu và đăng cả `assets/covers/`.

## Chương

| Thứ tự | Trang | Số mục | Ví dụ bổ sung |
|---|---|---:|---:|
| 1 | [09-01 · Từ tổng đến tổng hợp theo điều kiện](section-09-01.vi.html) | 9 | 27 |
| 2 | [09-02 · Xếp hạng, làm tròn và chỉnh chuỗi](section-09-02.vi.html) | 9 | 27 |
| 3 | [09-03 · Từ làm sạch văn bản đến tham chiếu và tìm kiếm](section-09-03.vi.html) | 8 | 24 |
| 4 | [09-04 · Tính ngày và danh sách động](section-09-04.vi.html) | 8 | 24 |
| 5 | [08-01 · Tham chiếu, mảng và điền một lần](section-08-01.vi.html) | 5 | 15 |
| 6 | [07-01 · Nhóm bằng Pivot và kiểm tra căn cứ](section-07-01.vi.html) | 4 | 12 |
| 7 | [07-02 · Biểu diễn Pivot, nhóm và slicer](section-07-02.vi.html) | 4 | 12 |
| 8 | [10-01 · Tách, regex và hình ảnh](section-10-01.vi.html) | 5 | 15 |
| 9 | [10-02 · Biểu đồ nhỏ và dữ liệu bên ngoài](section-10-02.vi.html) | 6 | 18 |
| 10 | [10-03 · Truy vấn, tổng hợp và gộp bằng QUERY](section-10-03.vi.html) | 5 | 15 |
| 11 | [10-04 · Dữ liệu tài chính, dịch và nhận diện ngôn ngữ](section-10-04.vi.html) | 4 | 12 |

## Đăng lên GitHub Pages

1. Hãy tải lên **nội dung** đã giải nén, không phải tệp ZIP, vào thư mục gốc của kho lưu trữ.
2. Ở thư mục gốc đặt cùng nhau `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` và `cover-manifest.json`.
3. Trong Settings → Pages của kho lưu trữ, chọn nhánh đã tải lên và thư mục gốc làm nơi đăng.
4. Truy cập bằng địa chỉ Pages thực tế do GitHub cấp. Vì chưa có tên người dùng và tên kho, tài liệu này không tự tạo địa chỉ công khai.
5. Giữ nguyên chữ hoa/thường của tên tệp. Mọi liên kết nội bộ và đường dẫn bìa đều dùng đường dẫn tương đối để hoạt động ở đường dẫn con của kho.

Việc tải lên và đăng lên GitHub do người dùng tự thực hiện.

## Làm bìa bằng Genspark → chèn vào HTML

Mỗi bìa là 1280×1280, tỉ lệ vuông 1:1. Có 1 bìa mục lục và 11 bìa chương, tổng cộng 12 bìa.

1. Đính kèm 4 ảnh nhân vật trong `references/` của bộ prompt riêng và làm bìa theo chỉ dẫn tương ứng trong `prompts/`.
2. Lưu theo đúng tên tệp đã định như `cover-index.png`, `cover-09-01.png`. Có thể nhận JPG hoặc WebP với cùng phần tên gốc.
3. Nén 12 ảnh bìa thành ZIP và gửi cho Haru. Có thể gửi trước một phần; các trang tương ứng vẫn được cập nhật.
4. Haru kiểm tra HTML đích theo `cover-manifest.json` và chèn ảnh bìa cùng alt, width, height. Phân biệt bản WebP triển khai với bản gốc và đảm bảo ảnh 1:1 không bị cắt.
5. Giữ nguyên nội dung, bảng, công thức và câu đố hiện có; cập nhật mục lục, đường dẫn bìa và bộ tệp. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.

Hiện trạng: **đã chèn xong 12 bìa — 1 mục lục và 11 chương**. Ảnh WebP 1280×1280 do người dùng cung cấp được đặt vào `assets/covers/` mà không nén lại hay cắt. Hãy tải lên cùng HTML và thư mục assets.
Ứng với từng tệp bìa và HTML đích, xem [cover-manifest.json](cover-manifest.json). Chỉ dẫn riêng từng bìa cũng có trong `docs/COVER_*.md`.
Ảnh không vẽ tiêu đề, chữ, số, công thức hay logo; tiêu đề được hiển thị bằng HTML.

## Thực hành và kiểm chứng

- Đầu vào của các ví dụ bổ sung bắt đầu từ A1 của một Google Sheets mới, đầu ra dùng từ cột H; là bài thực hành độc lập.
- Giữ nguyên 66 ví dụ hoàn chỉnh gốc cùng giá trị đã đọc và liên kết thực tế. Bảng gốc hiển thị đến hàng 14; địa chỉ ô và công thức gốc xem qua liên kết.
- Tên điểm được thống nhất thành điểm A, điểm B, điểm C.
- Trong 201 ví dụ mới, đã kiểm tra thực tế 150 ví dụ công thức trên Google Sheets. Đã sửa 3 trường hợp kiểu số của SPLIT và kiểm tra lại.
- Menu thực tế và 51 liên kết dịch vụ ngoài còn lại chưa được kiểm chứng. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.
- Kết quả của ngày tháng, số ngẫu nhiên, giá cổ phiếu, dịch và dữ liệu web thay đổi tùy thời điểm chạy, quyền truy cập và dịch vụ cung cấp. HTML là màn hình minh họa, không phải chính động cơ Google Sheets.
- Kết quả và phạm vi kiểm tra chức năng, liên kết và gói ontology xem tại [docs/QA.md](docs/QA.md); bản ghi kiểm tra công thức thực tế xem tại [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Không dùng bộ nhớ trình duyệt hay cookie; trạng thái luyện tập sẽ đặt lại khi làm mới trang.

## Tệp cấu thành

| Tệp·thư mục | Công dụng |
|---|---|
| index.html | Mục lục toàn bộ GitHub Pages |
| section-*.html | 11 chương học |
| assets/covers/ | Ảnh bìa 12 chương đã chèn xong |
| cover-manifest.json | Ánh xạ tên tệp bìa gốc với HTML đích |
| docs/COVER_*.md | Prompt bìa 1280×1280 cho Genspark |
| docs/IMG_*.md | Ảnh nhân vật được cung cấp và đặc tả vị trí ảnh |
| docs/QA.md | Phạm vi kiểm chứng và các mục loại trừ |
| KG_00_registry.json | Sổ đăng ký chỉ mục tri thức của loạt bài |

Sản xuất: Ahn Sangsun (Ahn, Sang-Sun). Các nhân vật sử dụng gói do người dùng cung cấp. Giấy phép phân phối và địa chỉ công khai được để lại cho người đăng quyết định.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thí nghiệm Google Sheets của Haru

Sách giáo khoa HTML tiếng Hàn giải thích quy trình gốc → xử lý → kết quả của Google Sheets dưới dạng bảng dữ liệu.
Thứ tự học: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
Gồm 1 mục lục, 11 chương, 67 mục học và 201 ví dụ bổ sung.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở trực tiếp bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bắt đầu

[Mở toàn bộ mục lục](index.vi.html)

Mở `index.html` trong thư mục đã giải nén. Tệp vào mặc định của GitHub Pages cũng là `index.html` viết thường. Không đổi tên thành `INDEX.html` vì đường dẫn vào mặc định có thể thay đổi.
Mã thực hành của mỗi chương nằm trong chính HTML của chương đó, không cần cài đặt, máy chủ, bước build hay CDN riêng. Sau khi chèn bìa, hãy lưu và đăng cả `assets/covers/`.

## Chương

| Thứ tự | Trang | Số mục | Ví dụ bổ sung |
|---|---|---:|---:|
| 1 | [09-01 · Từ tổng đến tổng hợp theo điều kiện](section-09-01.vi.html) | 9 | 27 |
| 2 | [09-02 · Xếp hạng, làm tròn và chỉnh chuỗi](section-09-02.vi.html) | 9 | 27 |
| 3 | [09-03 · Từ làm sạch văn bản đến tham chiếu và tìm kiếm](section-09-03.vi.html) | 8 | 24 |
| 4 | [09-04 · Tính ngày và danh sách động](section-09-04.vi.html) | 8 | 24 |
| 5 | [08-01 · Tham chiếu, mảng và điền một lần](section-08-01.vi.html) | 5 | 15 |
| 6 | [07-01 · Nhóm bằng Pivot và kiểm tra căn cứ](section-07-01.vi.html) | 4 | 12 |
| 7 | [07-02 · Biểu diễn Pivot, nhóm và slicer](section-07-02.vi.html) | 4 | 12 |
| 8 | [10-01 · Tách, regex và hình ảnh](section-10-01.vi.html) | 5 | 15 |
| 9 | [10-02 · Biểu đồ nhỏ và dữ liệu bên ngoài](section-10-02.vi.html) | 6 | 18 |
| 10 | [10-03 · Truy vấn, tổng hợp và gộp bằng QUERY](section-10-03.vi.html) | 5 | 15 |
| 11 | [10-04 · Dữ liệu tài chính, dịch và nhận diện ngôn ngữ](section-10-04.vi.html) | 4 | 12 |

## Đăng lên GitHub Pages

1. Hãy tải lên **nội dung** đã giải nén, không phải tệp ZIP, vào thư mục gốc của kho lưu trữ.
2. Ở thư mục gốc đặt cùng nhau `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` và `cover-manifest.json`.
3. Trong Settings → Pages của kho lưu trữ, chọn nhánh đã tải lên và thư mục gốc làm nơi đăng.
4. Truy cập bằng địa chỉ Pages thực tế do GitHub cấp. Vì chưa có tên người dùng và tên kho, tài liệu này không tự tạo địa chỉ công khai.
5. Giữ nguyên chữ hoa/thường của tên tệp. Mọi liên kết nội bộ và đường dẫn bìa đều dùng đường dẫn tương đối để hoạt động ở đường dẫn con của kho.

Việc tải lên và đăng lên GitHub do người dùng tự thực hiện.

## Làm bìa bằng Genspark → chèn vào HTML

Mỗi bìa là 1280×1280, tỉ lệ vuông 1:1. Có 1 bìa mục lục và 11 bìa chương, tổng cộng 12 bìa.

1. Đính kèm 4 ảnh nhân vật trong `references/` của bộ prompt riêng và làm bìa theo chỉ dẫn tương ứng trong `prompts/`.
2. Lưu theo đúng tên tệp đã định như `cover-index.png`, `cover-09-01.png`. Có thể nhận JPG hoặc WebP với cùng phần tên gốc.
3. Nén 12 ảnh bìa thành ZIP và gửi cho Haru. Có thể gửi trước một phần; các trang tương ứng vẫn được cập nhật.
4. Haru kiểm tra HTML đích theo `cover-manifest.json` và chèn ảnh bìa cùng alt, width, height. Phân biệt bản WebP triển khai với bản gốc và đảm bảo ảnh 1:1 không bị cắt.
5. Giữ nguyên nội dung, bảng, công thức và câu đố hiện có; cập nhật mục lục, đường dẫn bìa và bộ tệp. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.

Hiện trạng: **đã chèn xong 12 bìa — 1 mục lục và 11 chương**. Ảnh WebP 1280×1280 do người dùng cung cấp được đặt vào `assets/covers/` mà không nén lại hay cắt. Hãy tải lên cùng HTML và thư mục assets.
Ứng với từng tệp bìa và HTML đích, xem [cover-manifest.json](cover-manifest.json). Chỉ dẫn riêng từng bìa cũng có trong `docs/COVER_*.md`.
Ảnh không vẽ tiêu đề, chữ, số, công thức hay logo; tiêu đề được hiển thị bằng HTML.

## Thực hành và kiểm chứng

- Đầu vào của các ví dụ bổ sung bắt đầu từ A1 của một Google Sheets mới, đầu ra dùng từ cột H; là bài thực hành độc lập.
- Giữ nguyên 66 ví dụ hoàn chỉnh gốc cùng giá trị đã đọc và liên kết thực tế. Bảng gốc hiển thị đến hàng 14; địa chỉ ô và công thức gốc xem qua liên kết.
- Tên điểm được thống nhất thành điểm A, điểm B, điểm C.
- Trong 201 ví dụ mới, đã kiểm tra thực tế 150 ví dụ công thức trên Google Sheets. Đã sửa 3 trường hợp kiểu số của SPLIT và kiểm tra lại.
- Menu thực tế và 51 liên kết dịch vụ ngoài còn lại chưa được kiểm chứng. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.
- Kết quả của ngày tháng, số ngẫu nhiên, giá cổ phiếu, dịch và dữ liệu web thay đổi tùy thời điểm chạy, quyền truy cập và dịch vụ cung cấp. HTML là màn hình minh họa, không phải chính động cơ Google Sheets.
- Kết quả và phạm vi kiểm tra chức năng, liên kết và gói ontology xem tại [docs/QA.md](docs/QA.md); bản ghi kiểm tra công thức thực tế xem tại [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Không dùng bộ nhớ trình duyệt hay cookie; trạng thái luyện tập sẽ đặt lại khi làm mới trang.

## Tệp cấu thành

| Tệp·thư mục | Công dụng |
|---|---|
| index.html | Mục lục toàn bộ GitHub Pages |
| section-*.html | 11 chương học |
| assets/covers/ | Ảnh bìa 12 chương đã chèn xong |
| cover-manifest.json | Ánh xạ tên tệp bìa gốc với HTML đích |
| docs/COVER_*.md | Prompt bìa 1280×1280 cho Genspark |
| docs/IMG_*.md | Ảnh nhân vật được cung cấp và đặc tả vị trí ảnh |
| docs/QA.md | Phạm vi kiểm chứng và các mục loại trừ |
| KG_00_registry.json | Sổ đăng ký chỉ mục tri thức của loạt bài |

Sản xuất: Ahn Sangsun (Ahn, Sang-Sun). Các nhân vật sử dụng gói do người dùng cung cấp. Giấy phép phân phối và địa chỉ công khai được để lại cho người đăng quyết định.

---

<a id="en"></a>

# Haru's Google Sheets Lab

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
It contains 1 table of contents, 11 chapters, 67 study items, and 201 extra examples.

## Languages

This series is available as the original Korean edition and 6 foreign-language editions.

- How to choose: pick one from the 🌐 language selector in the top menu bar or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated address opens it as is.
- Add `?lang=en` (and so on) to the end of the address to open that language directly.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Start

[Open full table of contents](index.en.html)

Open `index.html` in the unzipped folder. The default entry file for GitHub Pages is also the lowercase `index.html`. Do not rename it to `INDEX.html`, because the default entry path may change.
The practice code in each chapter is included in its own HTML, so no separate installation, server, build, or CDN is needed. After the covers are inserted, keep and publish `assets/covers/` as well.

## Chapter

| Order | Page | Item count | Extra examples |
|---|---|---:|---:|
| 1 | [09-01 · From totals to conditional aggregation](section-09-01.en.html) | 9 | 27 |
| 2 | [09-02 · Ranking, rounding, and text cleanup](section-09-02.en.html) | 9 | 27 |
| 3 | [09-03 · From text cleanup to references and lookup](section-09-03.en.html) | 8 | 24 |
| 4 | [09-04 · Date calculations and dynamic lists](section-09-04.en.html) | 8 | 24 |
| 5 | [08-01 · References, arrays, and filling in one go](section-08-01.en.html) | 5 | 15 |
| 6 | [07-01 · Grouping with pivots and checking the basis](section-07-01.en.html) | 4 | 12 |
| 7 | [07-02 · Pivot expressions, groups, and slicers](section-07-02.en.html) | 4 | 12 |
| 8 | [10-01 · Splitting, regular expressions, and images](section-10-01.en.html) | 5 | 15 |
| 9 | [10-02 · Small charts and external data](section-10-02.en.html) | 6 | 18 |
| 10 | [10-03 · Querying, aggregating, and combining with QUERY](section-10-03.en.html) | 5 | 15 |
| 11 | [10-04 · Financial data, translation, and language detection](section-10-04.en.html) | 4 | 12 |

## Publishing on GitHub Pages

1. Upload the **contents** of the unzipped folder to the repository root, not the ZIP file itself.
2. Place `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/`, and `cover-manifest.json` together at the root.
3. In the repository Settings → Pages, choose the branch and root folder you uploaded to as the publishing source.
4. Visit the actual Pages address that GitHub provides. Since no username or repository name was provided, no public address was made up in this document.
5. Keep the file name capitalization exactly as is. All internal links and cover paths are written as relative paths so they also work under a repository subpath.

GitHub uploading and publishing are done by you directly.

## Genspark cover creation → HTML insertion

Each cover is 1280×1280, a 1:1 square. There is 1 table of contents cover and 11 chapter covers, 12 in total.

1. Attach the 4 character images in the `references/` folder of the separate prompt bundle, and create each cover with the matching instruction in `prompts/`.
2. Save them under fixed file names such as `cover-index.png` and `cover-09-01.png`. JPG and WebP are accepted with the same stem.
3. Bundle the 12 images into a ZIP and send it to Haru. You can send only some first, and those pages can be updated first.
4. Haru checks the target HTML according to `cover-manifest.json` and inserts the cover image with its alt, width, and height. The WebP distribution copy is kept separate from the originals, and the marking ensures the full 1:1 image is not cropped.
5. Keep the existing text, tables, formulas, and quizzes, and update the table of contents, cover paths, and file bundle. Screen review is skipped per the user's instruction.

The current state is **table of contents 1 cover and chapters 11 covers, 12 covers in total, all inserted**. The user-supplied 1280×1280 WebP originals were placed in `assets/covers/` without recompression or cropping. Upload the HTML and assets folder together.
The exact mapping between cover files and the HTML is in [cover-manifest.json](cover-manifest.json). The individual instructions are also in `docs/COVER_*.md`.
The images do not draw titles, letters, numbers, formulas, or logos; titles are displayed in HTML.

## Practice and verification

- The input for the extra examples starts at A1 of a new Google Sheet, and the output uses column H onward; they are standalone practice exercises.
- The read values and actual links of the 66 original completed examples were preserved. The original table shows only the first 14 rows; check the original cell addresses and formulas through the link.
- Branch names were unified as Branch A, Branch B, and Branch C.
- Of the 201 new items, 150 formula examples were tested in an actual Google Sheet. Three SPLIT numeric type cases were corrected and retested.
- The actual menus and the remaining 51 external integrations are unverified. Actual screen review is skipped per the user's request.
- Results for dates, random numbers, stock prices, translation, and web data depend on the run time, permissions, and the service provided. The HTML is a demonstration replay screen, not the Google Sheets engine itself.
- Results and scope of the checks on features, links, and the ontology bundle are in [docs/QA.md](docs/QA.md), and the record of the actual formula checks is in [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Browser storage and cookies are not used; practice state resets when the page is refreshed.

## Contents

| File / folder | Purpose |
|---|---|
| index.html | Full GitHub Pages table of contents |
| section-*.html | 11 study chapters |
| assets/covers/ | The 12 cover images, with insertion completed |
| cover-manifest.json | Mapping of cover source file names to target HTML |
| docs/COVER_*.md | 1280×1280 cover prompts for Genspark |
| docs/IMG_*.md | Provided characters and image slot specifications |
| docs/QA.md | Verification scope and excluded items |
| KG_00_registry.json | Series knowledge index registry |

Created by Ahn, Sang-Sun (Ahn Sangsun). The characters use the user-provided package. Distribution license and public address are left as items for the publisher to decide.

---

<a id="zh"></a>

# 小夏的 Google 表格实验室

用韩语 HTML 教材，以数据表说明谷歌表格的原始 → 处理 → 结果。
学习顺序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
包含 1 个目录、11 个章节、67 个学习项目、201 个补充示例。

## 语言

本系列有韩语原版和 6 个外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，则会切换到对应语言版。通过翻译版地址进入则直接打开。
- 在网址末尾加上 `?lang=en` 等参数，可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 开始

[打开完整目录](index.zh.html)

打开解压后文件夹中的 `index.html`。GitHub Pages 的默认入口文件也是小写的 `index.html`。若改名为 `INDEX.html`，默认入口路径可能失效，因此不要使用该名称。
每个章节的实习代码都包含在各自的 HTML 中，无需单独安装、服务器、构建或 CDN。插入封面后，请一并保存和发布 `assets/covers/`。

## 章节

| 顺序 | 页面 | 项目数 | 补充示例 |
|---|---|---:|---:|
| 1 | [09-01 · 从求和到条件汇总](section-09-01.zh.html) | 9 | 27 |
| 2 | [09-02 · 排名、取整与文本整理](section-09-02.zh.html) | 9 | 27 |
| 3 | [09-03 · 文本清理到引用与查找](section-09-03.zh.html) | 8 | 24 |
| 4 | [09-04 · 日期计算与动态列表](section-09-04.zh.html) | 8 | 24 |
| 5 | [08-01 · 引用、数组与一次性填充](section-08-01.zh.html) | 5 | 15 |
| 6 | [07-01 · 用数据透视表分组并核对依据](section-07-01.zh.html) | 4 | 12 |
| 7 | [07-02 · 数据透视表表达、分组与切片器](section-07-02.zh.html) | 4 | 12 |
| 8 | [10-01 · 拆分、正则与图片](section-10-01.zh.html) | 5 | 15 |
| 9 | [10-02 · 迷你图表与外部数据](section-10-02.zh.html) | 6 | 18 |
| 10 | [10-03 · 用 QUERY 查询、汇总与合并](section-10-03.zh.html) | 5 | 15 |
| 11 | [10-04 · 金融数据、翻译与语言检测](section-10-04.zh.html) | 4 | 12 |

## GitHub Pages 发布

1. 上传的是解压后的**内容**，而不是 ZIP 文件本身，请将其上传到仓库根目录。
2. 根目录应同时包含 `index.html`、`section-*.html`、`README.md`、`docs/`、`assets/` 与 `cover-manifest.json`。
3. 在仓库 Settings → Pages 中，选择已上传的分支和根文件夹作为发布目标。
4. 请通过 GitHub 提供的实际 Pages 地址访问。由于未提供用户名和仓库名，本文档未虚构公开地址。
5. 请保持文件名的大小写不变。所有内部链接和封面路径均使用相对路径，因此在仓库子路径下也能正常使用。

GitHub 上传与发布操作由用户自行完成。

## Genspark 封面制作 → 插入 HTML

每张封面为 1280×1280 的正方形（1:1），目录 1 张，章节 11 张，共 12 张。

1. 附上单独提示词包中 `references/` 的 4 张角色图，并使用 `prompts/` 中对应的指令制作封面。
2. 按固定文件名保存，如 `cover-index.png`、`cover-09-01.png`。JPG 与 WebP 也可使用相同的主文件名。
3. 把 12 张图片打包成 ZIP 交给 Haru。即使只先交付一部分，也可以从对应页面开始应用。
4. Haru 按照 `cover-manifest.json` 确认目标 HTML，并插入封面图片·alt·width·height。区分 WebP 发布版和原图，显示时保证 1:1 的完整图片不被裁切。
5. 保留原有正文、表格、公式与测验，并更新目录、封面路径和文件包。按用户指示，略过屏幕检查。

当前状态为**已完成目录 1 张、章节 11 张，共 12 张封面插入**。用户提供的 1280×1280 WebP 原件未经重新压缩或裁剪，已放入 `assets/covers/`。请将 HTML 与 assets 文件夹一并上传。
封面文件名与 HTML 的对应关系见 [cover-manifest.json](cover-manifest.json)。各图的单独指令也在 `docs/COVER_*.md` 中。
图片中不绘制标题、文字、数字、公式或标志，标题以 HTML 形式显示。

## 实习与验证

- 补充示例的输入从新 Google 表格的 A1 开始，输出从 H 列开始，为独立实习。
- 保留了原版完成示例 66 个的读取值与实际链接。原版表格仅显示前 14 行，原始单元格地址与公式请在链接中查看。
- 地点名称统一为 A地点、B地点、C地点。
- 新增 201 个中，已在实际 Google 表格中检验 150 个公式示例。修正了 SPLIT 的 3 处数字类型问题并重新检验。
- 实际菜单及其余 51 个外部连接未经验证。按用户要求，略过实际屏幕检查。
- 日期、随机数、股价、翻译与网页数据的结果会因运行时间、权限和提供的服务而异。HTML 是用于说明的重放画面，并非 Google 表格引擎本身。
- 功能、链接与本体论包的检查结果及范围见 [docs/QA.md](docs/QA.md)，实际公式检验记录见 [docs/native-formula-results.csv](docs/native-formula-results.csv)。
- 不使用浏览器存储或 Cookie，练习状态刷新后会重置。

## 构成文件

| 文件·文件夹 | 用途 |
|---|---|
| index.html | GitHub Pages 完整目录 |
| section-*.html | 11 个学习章节 |
| assets/covers/ | 已插入的 12 张封面图片 |
| cover-manifest.json | 封面原始文件名与目标 HTML 的对应表 |
| docs/COVER_*.md | Genspark 用 1280×1280 封面提示词 |
| docs/IMG_*.md | 所提供角色与图片位置的规范 |
| docs/QA.md | 验证范围及排除项目 |
| KG_00_registry.json | 系列知识索引登记簿 |

制作：Ahn Sangsun (Ahn, Sang-Sun)。角色使用了用户提供的素材包。发布许可证·公开地址留给发布者决定。

---

<a id="ja"></a>

# ハルの Google スプレッドシート研究室

Googleスプレッドシートの原本 → 処理 → 結果をデータテーブルで説明する韓国語HTML教材です。
学習順序：**SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**。
目次1つ、チャプター11個、学習項目67個、追加例題201個を含みます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部メニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合はその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に`?lang=en`のように付けると、その言語ですぐ開きます。
- 言語版ファイルは`名前.言語コード.html`の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 開始

[全体目次を開く](index.ja.html)

解凍したフォルダの`index.html`を開きます。GitHub Pagesの既定の入口ファイルも小文字の`index.html`です。`INDEX.html`に変えると既定の入口パスが変わる可能性があるため使用しません。
各チャプターの実習コードは独自のHTMLに含まれており、別途インストール・サーバー・ビルド・CDNは不要です。表紙の挿入後は`assets/covers/`も一緒に保管・公開します。

## チャプター

| 順序 | ページ | 項目数 | 追加例題 |
|---|---|---:|---:|
| 1 | [09-01 · 合計から条件別集計まで](section-09-01.ja.html) | 9 | 27 |
| 2 | [09-02 · 順位・四捨五入と文字列の整え方](section-09-02.ja.html) | 9 | 27 |
| 3 | [09-03 · 文字の整理から参照・検索まで](section-09-03.ja.html) | 8 | 24 |
| 4 | [09-04 · 日付計算と動的リスト](section-09-04.ja.html) | 8 | 24 |
| 5 | [08-01 · 参照・配列・一括入力](section-08-01.ja.html) | 5 | 15 |
| 6 | [07-01 · ピボットでまとめて根拠を確認](section-07-01.ja.html) | 4 | 12 |
| 7 | [07-02 · ピボットの表現・グループ・スライサー](section-07-02.ja.html) | 4 | 12 |
| 8 | [10-01 · 分割・正規表現・画像](section-10-01.ja.html) | 5 | 15 |
| 9 | [10-02 · 小さなグラフと外部データ](section-10-02.ja.html) | 6 | 18 |
| 10 | [10-03 · QUERYで照会・集計・取りまとめ](section-10-03.ja.html) | 5 | 15 |
| 11 | [10-04 · 金融データ・翻訳・言語判定](section-10-04.ja.html) | 4 | 12 |

## GitHub Pagesへの公開

1. ZIPそのものではなく、解凍した**中身**をリポジトリのルートにアップロードします。
2. ルートに`index.html`、`section-*.html`、`README.md`、`docs/`、`assets/`、`cover-manifest.json`を一緒に置きます。
3. リポジトリのSettings → Pagesで、アップロードしたブランチとルートフォルダを公開対象に選びます。
4. GitHubが発行した実際のPagesアドレスにアクセスします。ユーザー名・リポジトリ名が提供されていないため、この文書では公開アドレスを勝手に作成していません。
5. ファイル名の大文字・小文字はそのまま保ちます。すべての内部リンクと表紙のパスは、リポジトリのサブパスでも使えるように相対パスで書いています。

GitHubへのアップロード・公開作業はユーザーが直接行います。

## Gensparkで表紙を作成 → HTMLへ挿入

各表紙は1280×1280の正方形（1:1）です。目次1枚とチャプター11枚、合計12枚です。

1. 別のプロンプトセットの`references/`にあるキャラクター4枚を添付し、`prompts/`の該当指示文で表紙を作成します。
2. `cover-index.png`、`cover-09-01.png`のように決められたファイル名で保存します。JPG・WebPも同じstemで受け取ります。
3. 画像12枚をZIPにまとめてハルに渡します。一部だけ先に渡しても、そのページから反映できます。
4. ハルが`cover-manifest.json`に従って対象HTMLを確認し、表紙画像・alt・width・heightを挿入します。WebPの配布版と原本を区別し、1:1の全体画像が切れないように表示します。
5. 既存の本文・表・数式・クイズは維持し、目次・表紙のパス・ファイルの束を更新します。画面の検収はユーザーの指示により省略します。

現在は**目次1枚・チャプター11枚、合計12枚の表紙挿入が完了**した状態です。ユーザーが提供した1280×1280のWebP原本を再圧縮も切り抜きもせず、`assets/covers/`に配置しました。HTMLとassetsフォルダを一緒にアップロードしてください。
表紙ファイル名とHTMLの正確な対応は[cover-manifest.json](cover-manifest.json)にあります。個別の指示文は`docs/COVER_*.md`にもあります。
画像には題名・文字・数字・数式・ロゴを描かず、題名はHTMLで表示します。

## 実習と検証

- 追加例題の入力は新しいGoogleシートのA1から、出力はH列から使う独立した実習です。
- 元の完成例題66個の読み取った値と実際のリンクを保存しました。元の表は先頭14行まで表示し、元のセル番地・数式はリンクで確認します。
- 拠点名はA拠点・B拠点・C拠点に統一しました。
- 新規201個のうち150個の数式例題を実際のGoogleシートで検査しました。SPLITの数値型3件を修正し、再検査しました。
- 実際のメニュー・残り外部連携51個は未検証です。実際の画面検収はユーザーの要請により省略します。
- 日付・乱数・株価・翻訳・ウェブデータの結果は、実行時点・権限・提供サービスによって変わります。HTMLは説明用の再生画面であり、Googleシートのエンジンそのものではありません。
- 機能・リンク・オントロジーの束の検査結果と範囲は[docs/QA.md](docs/QA.md)、実際の数式検査記録は[docs/native-formula-results.csv](docs/native-formula-results.csv)にあります。
- ブラウザのストレージ・クッキーは使わず、練習の状態はページを再読み込みすると初期化されます。

## 構成ファイル

| ファイル・フォルダ | 用途 |
|---|---|
| index.html | GitHub Pages全体目次 |
| section-*.html | 11個の学習チャプター |
| assets/covers/ | 挿入が完了した12枚の表紙画像 |
| cover-manifest.json | 表紙の元のファイル名と対象HTMLの対応表 |
| docs/COVER_*.md | Genspark用の1280×1280表紙プロンプト |
| docs/IMG_*.md | 提供キャラクターと画像枠の仕様 |
| docs/QA.md | 検証範囲と対象外項目 |
| KG_00_registry.json | シリーズ知識索引の登録簿 |

制作：安相善（Ahn, Sang-Sun）。キャラクターはユーザー提供のパッケージを使用しました。配布ライセンスと公開アドレスは、公開者が決める項目として残しています。

---

<a id="uz"></a>

# Harunning Google Sheets laboratoriyasi

A Korean HTML textbook that explains Google Sheets source → processing → results as data tables.
Learning order: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
U jadvalda 1 ta mundarija, 11 ta bob, 67 ta o‘quv bandi va 201 ta qo‘shimcha misol bor.

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tildagi nashr sifatida ko‘riladi.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxatidan yoki o‘ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys tilidagi sahifaga birinchi marta kirganingizda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi nashrga o‘tiladi. Tarjima manzili orqali kirsangiz, u to‘g‘ridan-to‘g‘ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha til to‘g‘ridan-to‘g‘ri ochiladi.
- Til nashri fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ko‘rish](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Boshlash

[To‘liq mundarijani ochish](index.uz.html)

Arxivdan chiqarilgan papkadagi `index.html` faylini oching. GitHub Pages ning standart kirish fayli ham kichik harfli `index.html`. `INDEX.html` deb nomlasangiz, standart kirish manzili o‘zgarishi mumkin, shuning uchun ishlatmang.
Har bir bobning amaliy kodi o‘z HTML faylida joylashgan, alohida o‘rnatish, server, build yoki CDN kerak emas. Muqovalar joylashtirilgandan keyin `assets/covers/` ham birga saqlanadi va joylashtiriladi.

## Bob

| Tartib | Sahifa | Bandlar soni | Qo‘shimcha misollar |
|---|---|---:|---:|
| 1 | [09-01 · Yig‘indidan shartli jamlashgacha](section-09-01.uz.html) | 9 | 27 |
| 2 | [09-02 · Reyting, yaxlitlash va matnni tozalash](section-09-02.uz.html) | 9 | 27 |
| 3 | [09-03 · Matnni tozalashdan havola va qidiruvgacha](section-09-03.uz.html) | 8 | 24 |
| 4 | [09-04 · Sana hisoblari va dinamik ro‘yxat](section-09-04.uz.html) | 8 | 24 |
| 5 | [08-01 · Havolalar, massivlar va bir martada to‘ldirish](section-08-01.uz.html) | 5 | 15 |
| 6 | [07-01 · Pivot bilan guruhlash va asosni tekshirish](section-07-01.uz.html) | 4 | 12 |
| 7 | [07-02 · Pivot ifodalari, guruhlash va slayserlar](section-07-02.uz.html) | 4 | 12 |
| 8 | [10-01 · Bo‘lish, regex va rasmlar](section-10-01.uz.html) | 5 | 15 |
| 9 | [10-02 · Kichik diagrammalar va tashqi ma’lumotlar](section-10-02.uz.html) | 6 | 18 |
| 10 | [10-03 · QUERY bilan so‘rov, jamlash va yig‘ish](section-10-03.uz.html) | 5 | 15 |
| 11 | [10-04 · Moliyaviy ma’lumotlar, tarjima va til aniqlash](section-10-04.uz.html) | 4 | 12 |

## GitHub Pages’ga joylash

1. ZIP faylning o‘zini emas, arxivdan chiqarilgan **mazmunini** repozitoriy ildiziga yuklang.
2. Ildizda `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` va `cover-manifest.json` birga turishi kerak.
3. Repozitoriy Settings → Pages bo‘limida yuklangan tarmoq va ildiz papkasini joylash manbai sifatida tanlang.
4. GitHub bergan haqiqiy Pages manziliga kiring. Foydalanuvchi nomi va repozitoriy nomi berilmagani uchun bu hujjatda ochiq manzil o‘ylab topilmagan.
5. Fayl nomlarining katta-kichik harflari saqlanadi. Barcha ichki havolalar va muqova yo‘llari repozitoriy ichki yo‘lida ham ishlashi uchun nisbiy yo‘l bilan yozilgan.

GitHub’ga yuklash va joylash ishlarini foydalanuvchining o‘zi bajaradi.

## Genspark bilan muqova yaratish → HTML’ga joylash

Har bir muqova 1280×1280, kvadrat 1:1. Mundarija uchun 1 ta va 11 ta bob uchun, jami 12 ta muqova.

1. Alohida prompt to‘plamidagi `references/` dan 4 ta personaj rasmini biriktirib, `prompts/` dagi tegishli ko‘rsatmalar bilan muqova yarating.
2. `cover-index.png`, `cover-09-01.png` kabi belgilangan fayl nomlari bilan saqlang. JPG yoki WebP ham xuddi shu stem bilan qabul qilinadi.
3. 12 ta rasmni ZIP qilib Haruga yuboring. Avval bir qismini yuborsangiz, o‘sha sahifalardan boshlab aks ettirish mumkin.
4. Haru `cover-manifest.json` bo‘yicha tegishli HTML larni tekshiradi va muqova rasmi, alt, width va height ni joylaydi. WebP joylashtirish nusxasi va asl nusxa farqlanadi hamda 1:1 to‘liq rasm kesilmasligi belgilanadi.
5. Mavjud matn, jadval, formula va testlar saqlanadi; mundarija, muqova yo‘llari va fayl to‘plami yangilanadi. Ekran tekshiruvi foydalanuvchi ko‘rsatmasiga ko‘ra o‘tkazib yuboriladi.

Hozircha **mundarija 1 ta, bob 11 ta, jami 12 ta muqova joylashtirilgan** holatda. Foydalanuvchi bergan 1280×1280 WebP asl nusxalari qayta siqilmasdan va kesilmasdan `assets/covers/` ga joylashtirilgan. HTML va assets papkasini birga yuklang.
Muqova fayl nomlari va HTML ga aniq moslik [cover-manifest.json](cover-manifest.json) da. Alohida ko‘rsatmalar `docs/COVER_*.md` da ham bor.
Rasmlarga sarlavha, matn, raqam, formula yoki logotip chizilmagan; sarlavhalar HTML orqali ko‘rsatiladi.

## Amaliyot va tekshiruv

- Qo‘shimcha misollarning kiritish qismi yangi Google Sheets da A1 dan, chiqish qismi H ustunidan boshlanadi va ular mustaqil amaliyotlar.
- Asl tayyor 66 ta misolning o‘qilgan qiymatlari va haqiqiy havolalari saqlangan. Asl jadval birinchi 14 qatorgacha ko‘rsatiladi; asl katak manzillari va formulalar havolada ko‘riladi.
- Hudud nomlari A hudud, B hudud, C hudud shaklida yagona qilingan.
- Yangi 201 ta misolning 150 tasi haqiqiy Google Sheets da formula sifatida tekshirildi. SPLIT ning 3 ta raqamli tur xatosi tuzatilib, qayta tekshirildi.
- Haqiqiy menyular va qolgan 51 ta tashqi integratsiya tekshirilmagan. Ekran tekshiruvi foydalanuvchi so‘rovi bilan o‘tkazib yuborilgan.
- Sana, tasodifiy sonlar, aksiya kurslari, tarjima va veb ma’lumotlari natijalari bajarilish vaqti, ruxsatlar va xizmat turiga qarab farq qilishi mumkin. HTML tushuntirish uchun qayta ijro ko‘rinishi; Google Sheets mexanizmi emas.
- Funksiya, havola va ontologiya to‘plami tekshiruvi natijalari va doirasi [docs/QA.md](docs/QA.md) da, haqiqiy formula tekshiruvi yozuvlari [docs/native-formula-results.csv](docs/native-formula-results.csv) da.
- Brauzer xotirasi yoki cookie ishlatilmaydi; mashq holati sahifa yangilanganda tiklanadi.

## Tarkib fayllari

| Fayl va papka | Vazifasi |
|---|---|
| index.html | GitHub Pages uchun to‘liq mundarija |
| section-*.html | 11 ta o‘quv bobi |
| assets/covers/ | Joylashtirilgan 12 ta muqova rasmi |
| cover-manifest.json | Muqova asl fayl nomlari va maqsad HTML xaritasi |
| docs/COVER_*.md | Genspark uchun 1280×1280 muqova promptlari |
| docs/IMG_*.md | Berilgan personajlar va rasm joylari spetsifikatsiyasi |
| docs/QA.md | Tekshiruv doirasi va istisno qilingan bandlar |
| KG_00_registry.json | Seriya bilimlar indeksi ro‘yxati |

Muallif: Ahn Sangsun (Ahn, Sang-Sun). Qahramonlar foydalanuvchi taqdim etgan paketdan olingan. Tarqatish litsenziyasi va ochiq manzil nashr etuvchi belgilaydigan band sifatida qoldirildi.

---

<a id="ru"></a>

# Лаборатория Google Таблиц Хару

Русскоязычная версия HTML-пособия: исходные данные → обработка → результат в таблицах по Google Таблицам.
Порядок изучения: **РАЗДЕЛ 09 → РАЗДЕЛ 08 → РАЗДЕЛ 07 → РАЗДЕЛ 10**.
Оглавление: 1 раздел, 11 глав, 67 учебных пунктов и 201 дополнительный пример.

## Язык

Эту серию можно читать на корейском оригинале и на 6 языковых версиях.

- Как выбрать: в верхнем меню нажмите поле выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на соответствующем языке. Если открыт адрес языковой версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Начало

[Открыть полное оглавление](index.ru.html)

Откройте `index.html` в распакованной папке. Файл входа по умолчанию для GitHub Pages — `index.html` в нижнем регистре. Не переименовывайте его в `INDEX.html`, так как это может изменить путь входа по умолчанию.
Практический код каждой главы включён в её собственный HTML, поэтому не нужны отдельная установка, сервер, сборка или CDN. После вставки обложек храните и публикуйте также `assets/covers/`.

## Глава

| Порядок | Страница | Число пунктов | Доп. примеры |
|---|---|---:|---:|
| 1 | [09-01 · От суммы до условных итогов](section-09-01.ru.html) | 9 | 27 |
| 2 | [09-02 · Ранги, округление и очистка строк](section-09-02.ru.html) | 9 | 27 |
| 3 | [09-03 · От очистки текста до ссылок и поиска](section-09-03.ru.html) | 8 | 24 |
| 4 | [09-04 · Расчёт дат и динамические списки](section-09-04.ru.html) | 8 | 24 |
| 5 | [08-01 · Ссылки, массивы и заполнение разом](section-08-01.ru.html) | 5 | 15 |
| 6 | [07-01 · Группировка в сводной таблице и проверка источника](section-07-01.ru.html) | 4 | 12 |
| 7 | [07-02 · Представление сводной таблицы, группы и срезы](section-07-02.ru.html) | 4 | 12 |
| 8 | [10-01 · Разделение, регулярные выражения и изображения](section-10-01.ru.html) | 5 | 15 |
| 9 | [10-02 · Мини-диаграммы и внешние данные](section-10-02.ru.html) | 6 | 18 |
| 10 | [10-03 · Запросы, агрегация и сведение с QUERY](section-10-03.ru.html) | 5 | 15 |
| 11 | [10-04 · Финансовые данные, перевод и определение языка](section-10-04.ru.html) | 4 | 12 |

## Публикация на GitHub Pages

1. Загружайте в репозиторий не сам ZIP, а **содержимое** распакованного архива.
2. В корне репозитория должны лежать вместе `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` и `cover-manifest.json`.
3. В Settings → Pages репозитория выберите ветку и корневую папку, которые вы загрузили, как источник публикации.
4. Откройте реальный адрес Pages, который выдал GitHub. Имя пользователя и название репозитория не были предоставлены, поэтому публичный адрес в этом документе не придумывался.
5. Сохраняйте регистр символов в именах файлов. Все внутренние ссылки и пути к обложкам написаны относительными, чтобы работать и в подпути репозитория.

Загрузку на GitHub и публикацию выполняет пользователь самостоятельно.

## Создание обложек в Genspark → вставка в HTML

Каждая обложка имеет размер 1280×1280, квадрат 1:1. Всего 12 изображений: 1 для оглавления и 11 для глав.

1. Прикрепите 4 персонажа из папки `references/` отдельного набора промптов и создайте обложки по инструкциям из `prompts/`.
2. Сохраняйте файлы под заданными именами, например `cover-index.png`, `cover-09-01.png`. Принимаются также JPG и WebP с тем же базовым именем.
3. Упакуйте 12 изображений в ZIP и передайте Хару. Можно передать и часть файлов — соответствующие страницы будут обновлены по мере поступления.
4. Хару проверит целевые HTML по `cover-manifest.json` и вставит изображения обложек с alt, width и height. Различаются версии WebP для публикации и исходники; проверяется, чтобы полное изображение 1:1 не обрезалось.
5. Существующий текст, таблицы, формулы и викторины сохраняются; обновляются оглавление, пути к обложкам и набор файлов. Проверка экрана пропущена по указанию пользователя.

Сейчас вставлены **обложка оглавления и 11 обложек глав — всего 12**. Предоставленные исходные WebP 1280×1280 размещены в `assets/covers/` без пересжатия и обрезки. Загрузите вместе HTML и папку assets.
Точное соответствие имён файлов обложек и HTML указано в [cover-manifest.json](cover-manifest.json). Индивидуальные инструкции также есть в `docs/COVER_*.md`.
На изображениях не нарисованы заголовки, буквы, цифры, формулы и логотипы; заголовки выводятся в HTML.

## Практика и проверка

- Входные данные дополнительных примеров начинаются с ячейки A1 новой таблицы Google Sheets, выходные — с столбца H. Это самостоятельные практические задания.
- Сохранены считанные значения и реальные ссылки 66 исходных готовых примеров. Исходные таблицы показаны до 14-й строки; адреса ячеек и формулы смотрите по ссылкам.
- Названия пунктов унифицированы как пункт A, пункт B и пункт C.
- Из 201 новых примеров 150 формульных проверены в реальном Google Sheets. Исправлены 3 случая с типом числа в SPLIT, после чего проверка повторена.
- Реальные меню и остальные 51 внешнее подключение не проверялись. Проверка экрана пропущена по запросу пользователя.
- Результаты дат, случайных чисел, курсов акций, перевода и веб-данных зависят от времени запуска, прав доступа и предоставляемых сервисов. HTML — это демонстрационный воспроизводящий экран, а не сам движок Google Sheets.
- Результаты проверки функций, ссылок и комплекта онтологии и её объём — в [docs/QA.md](docs/QA.md), записи проверки реальных формул — в [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Браузерное хранилище и cookie не используются; состояние упражнений сбрасывается при обновлении страницы.

## Состав файлов

| Файл / папка | Назначение |
|---|---|
| index.html | Полное оглавление GitHub Pages |
| section-*.html | 11 учебных глав |
| assets/covers/ | Изображения 12 обложек, уже вставленных в HTML |
| cover-manifest.json | Соответствие исходных имён файлов обложек и целевых HTML |
| docs/COVER_*.md | Промпты 1280×1280 для Genspark |
| docs/IMG_*.md | Предоставленные персонажи и спецификация мест под изображения |
| docs/QA.md | Объём проверки и исключённые позиции |
| KG_00_registry.json | Реестр индекса знаний серии |

Автор: Ан Сансун (Ahn, Sang-Sun). Персонажи взяты из предоставленного пакета пользователя. Лицензия распространения и публичный адрес остаются на усмотрение публикующего.

---

<a id="vi"></a>

# Phòng thí nghiệm Google Sheets của Haru

Sách giáo khoa HTML tiếng Hàn giải thích quy trình gốc → xử lý → kết quả của Google Sheets dưới dạng bảng dữ liệu.
Thứ tự học: **SECTION 09 → SECTION 08 → SECTION 07 → SECTION 10**.
Gồm 1 mục lục, 11 chương, 67 mục học và 201 ví dụ bổ sung.

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở trực tiếp bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/google-sheets-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bắt đầu

[Mở toàn bộ mục lục](index.vi.html)

Mở `index.html` trong thư mục đã giải nén. Tệp vào mặc định của GitHub Pages cũng là `index.html` viết thường. Không đổi tên thành `INDEX.html` vì đường dẫn vào mặc định có thể thay đổi.
Mã thực hành của mỗi chương nằm trong chính HTML của chương đó, không cần cài đặt, máy chủ, bước build hay CDN riêng. Sau khi chèn bìa, hãy lưu và đăng cả `assets/covers/`.

## Chương

| Thứ tự | Trang | Số mục | Ví dụ bổ sung |
|---|---|---:|---:|
| 1 | [09-01 · Từ tổng đến tổng hợp theo điều kiện](section-09-01.vi.html) | 9 | 27 |
| 2 | [09-02 · Xếp hạng, làm tròn và chỉnh chuỗi](section-09-02.vi.html) | 9 | 27 |
| 3 | [09-03 · Từ làm sạch văn bản đến tham chiếu và tìm kiếm](section-09-03.vi.html) | 8 | 24 |
| 4 | [09-04 · Tính ngày và danh sách động](section-09-04.vi.html) | 8 | 24 |
| 5 | [08-01 · Tham chiếu, mảng và điền một lần](section-08-01.vi.html) | 5 | 15 |
| 6 | [07-01 · Nhóm bằng Pivot và kiểm tra căn cứ](section-07-01.vi.html) | 4 | 12 |
| 7 | [07-02 · Biểu diễn Pivot, nhóm và slicer](section-07-02.vi.html) | 4 | 12 |
| 8 | [10-01 · Tách, regex và hình ảnh](section-10-01.vi.html) | 5 | 15 |
| 9 | [10-02 · Biểu đồ nhỏ và dữ liệu bên ngoài](section-10-02.vi.html) | 6 | 18 |
| 10 | [10-03 · Truy vấn, tổng hợp và gộp bằng QUERY](section-10-03.vi.html) | 5 | 15 |
| 11 | [10-04 · Dữ liệu tài chính, dịch và nhận diện ngôn ngữ](section-10-04.vi.html) | 4 | 12 |

## Đăng lên GitHub Pages

1. Hãy tải lên **nội dung** đã giải nén, không phải tệp ZIP, vào thư mục gốc của kho lưu trữ.
2. Ở thư mục gốc đặt cùng nhau `index.html`, `section-*.html`, `README.md`, `docs/`, `assets/` và `cover-manifest.json`.
3. Trong Settings → Pages của kho lưu trữ, chọn nhánh đã tải lên và thư mục gốc làm nơi đăng.
4. Truy cập bằng địa chỉ Pages thực tế do GitHub cấp. Vì chưa có tên người dùng và tên kho, tài liệu này không tự tạo địa chỉ công khai.
5. Giữ nguyên chữ hoa/thường của tên tệp. Mọi liên kết nội bộ và đường dẫn bìa đều dùng đường dẫn tương đối để hoạt động ở đường dẫn con của kho.

Việc tải lên và đăng lên GitHub do người dùng tự thực hiện.

## Làm bìa bằng Genspark → chèn vào HTML

Mỗi bìa là 1280×1280, tỉ lệ vuông 1:1. Có 1 bìa mục lục và 11 bìa chương, tổng cộng 12 bìa.

1. Đính kèm 4 ảnh nhân vật trong `references/` của bộ prompt riêng và làm bìa theo chỉ dẫn tương ứng trong `prompts/`.
2. Lưu theo đúng tên tệp đã định như `cover-index.png`, `cover-09-01.png`. Có thể nhận JPG hoặc WebP với cùng phần tên gốc.
3. Nén 12 ảnh bìa thành ZIP và gửi cho Haru. Có thể gửi trước một phần; các trang tương ứng vẫn được cập nhật.
4. Haru kiểm tra HTML đích theo `cover-manifest.json` và chèn ảnh bìa cùng alt, width, height. Phân biệt bản WebP triển khai với bản gốc và đảm bảo ảnh 1:1 không bị cắt.
5. Giữ nguyên nội dung, bảng, công thức và câu đố hiện có; cập nhật mục lục, đường dẫn bìa và bộ tệp. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.

Hiện trạng: **đã chèn xong 12 bìa — 1 mục lục và 11 chương**. Ảnh WebP 1280×1280 do người dùng cung cấp được đặt vào `assets/covers/` mà không nén lại hay cắt. Hãy tải lên cùng HTML và thư mục assets.
Ứng với từng tệp bìa và HTML đích, xem [cover-manifest.json](cover-manifest.json). Chỉ dẫn riêng từng bìa cũng có trong `docs/COVER_*.md`.
Ảnh không vẽ tiêu đề, chữ, số, công thức hay logo; tiêu đề được hiển thị bằng HTML.

## Thực hành và kiểm chứng

- Đầu vào của các ví dụ bổ sung bắt đầu từ A1 của một Google Sheets mới, đầu ra dùng từ cột H; là bài thực hành độc lập.
- Giữ nguyên 66 ví dụ hoàn chỉnh gốc cùng giá trị đã đọc và liên kết thực tế. Bảng gốc hiển thị đến hàng 14; địa chỉ ô và công thức gốc xem qua liên kết.
- Tên điểm được thống nhất thành điểm A, điểm B, điểm C.
- Trong 201 ví dụ mới, đã kiểm tra thực tế 150 ví dụ công thức trên Google Sheets. Đã sửa 3 trường hợp kiểu số của SPLIT và kiểm tra lại.
- Menu thực tế và 51 liên kết dịch vụ ngoài còn lại chưa được kiểm chứng. Việc kiểm tra bằng mắt được bỏ qua theo yêu cầu người dùng.
- Kết quả của ngày tháng, số ngẫu nhiên, giá cổ phiếu, dịch và dữ liệu web thay đổi tùy thời điểm chạy, quyền truy cập và dịch vụ cung cấp. HTML là màn hình minh họa, không phải chính động cơ Google Sheets.
- Kết quả và phạm vi kiểm tra chức năng, liên kết và gói ontology xem tại [docs/QA.md](docs/QA.md); bản ghi kiểm tra công thức thực tế xem tại [docs/native-formula-results.csv](docs/native-formula-results.csv).
- Không dùng bộ nhớ trình duyệt hay cookie; trạng thái luyện tập sẽ đặt lại khi làm mới trang.

## Tệp cấu thành

| Tệp·thư mục | Công dụng |
|---|---|
| index.html | Mục lục toàn bộ GitHub Pages |
| section-*.html | 11 chương học |
| assets/covers/ | Ảnh bìa 12 chương đã chèn xong |
| cover-manifest.json | Ánh xạ tên tệp bìa gốc với HTML đích |
| docs/COVER_*.md | Prompt bìa 1280×1280 cho Genspark |
| docs/IMG_*.md | Ảnh nhân vật được cung cấp và đặc tả vị trí ảnh |
| docs/QA.md | Phạm vi kiểm chứng và các mục loại trừ |
| KG_00_registry.json | Sổ đăng ký chỉ mục tri thức của loạt bài |

Sản xuất: Ahn Sangsun (Ahn, Sang-Sun). Các nhân vật sử dụng gói do người dùng cung cấp. Giấy phép phân phối và địa chỉ công khai được để lại cho người đăng quyết định.
