# 신식수공업체 · Sinsick Works

[신식수공업체 공식 페이지](https://sinsickworks.com/font/)에서 직접 쓴 문장의 굵기를 바꾸고, [본판 공식 페이지](https://sinsickworks.com/font/bonpan/)에서 같은 글자의 획을 겹쳐 볼 수 있습니다. 두 서체의 원본과 검증값은 이 저장소의 [최신 릴리스](https://github.com/sinsickworks/sinsick-font/releases/latest)에 있습니다.

| 글꼴 | 굵기 | 견본 | 내려받기 |
| --- | --- | --- | --- |
| **신식수공업체 본판** · 공개 시험판 0.107 | Black 900 | [본판 써 보기](https://sinsickworks.github.io/sinsick-font/bonpan/) | [본판 ZIP](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorksBonpan.zip) |
| **신식수공업체** · 1.0 | 고정 3종과 가변 400–900 | [굵기 조절하기](https://sinsickworks.github.io/sinsick-font/) | [1.0 ZIP](https://github.com/sinsickworks/sinsick-font/releases/download/v1.0.0/SinsickWorks.zip) |

## 신식수공업체 본판 · Sinsick Works Bonpan

[![신식수공업체 본판으로 찍은 서체 이름, 바밤 가감, 별 밤 감](bonpan/specimen.png)](https://sinsickworks.github.io/sinsick-font/bonpan/)

**본판**은 신식수공업 로고의 다섯 글자를 그대로 담은 제목용 서체입니다. ‘봉’과 ‘봄’에서는 ㅂ과 ㅗ를 이었습니다. ‘각’과 ‘국’의 받침 ㄱ에는 로고의 ‘식’처럼 작은 틈을 냈습니다.

**0.107에서 달라진 점**　‘밤’의 ㅂ과 받침 ㅁ은 왼쪽 기둥이 나란히 서고, ㅏ와 ㅁ의 오른쪽 기둥도 한 줄에 놓입니다. ‘감’도 ㅏ 바로 아래에 ㅁ의 오른쪽 획을 맞췄습니다. ㅏ·ㅑ·ㅘ가 들어간 1,596자는 글자 폭이 0.1em 넓어졌습니다. 기존 문서에서는 줄바꿈을 확인하세요. ‘별’과 로고 다섯 글자는 그대로입니다. [수정 전후 비교](bonpan/compare-0.107.png)

현대 한글 11,172자, 한자 83자, 자모, 영문, 숫자, 기호 등 총 11,985자를 지원합니다. [본판 ZIP](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorksBonpan.zip)을 풀고 TTF와 OTF 중 한 형식을 설치하세요. 앱에서 **신식수공업체 본판** 또는 **Sinsick Works Bonpan**을 선택하세요. 기존 1.0과 함께 설치할 수 있습니다.

웹에서는 `bonpan/sinsick.css`와 `bonpan/fonts/`를 함께 옮겨 쓰세요.

```html
<link rel="stylesheet" href="/bonpan/sinsick.css">
<h1 class="sinsick-bonpan">신식수공업</h1>
```

[본판 개별 파일과 검증값](https://github.com/sinsickworks/sinsick-font/releases/latest) · [본판 설치 안내](bonpan/README.txt) · [본판 사용 조건](bonpan/LICENSE.txt)

### 최신 본판 가져오기

배포 묶음의 버전과 글꼴 파일의 버전은 따로 관리합니다. `latest`는 두 서체를 함께 담은 최신 공개 묶음을 가리킵니다. 시험용으로만 올린 사전 릴리스는 건너뜁니다.

| 용도 | 고정 주소 |
| --- | --- |
| 본판 ZIP | [SinsickWorksBonpan.zip](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorksBonpan.zip) |
| 서버에서 최신 웹폰트 내려받기 | [SinsickWorksBonpan-Black.woff2](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorksBonpan-Black.woff2) |
| 서버에서 버전과 SHA-256 확인 | [bonpan.json](https://github.com/sinsickworks/sinsick-font/releases/latest/download/bonpan.json) |
| 웹 브라우저에서 버전 확인 | [bonpan/latest.json](https://sinsickworks.github.io/sinsick-font/bonpan/latest.json) |

브라우저에서 직접 불러올 때는 [웹폰트 CSS](https://sinsickworks.github.io/sinsick-font/bonpan/sinsick.css)를 연결하거나 JSON의 `woff2.url`을 사용하세요. URL에 파일별 검증값을 붙여 이전 버전과 구분합니다. GitHub Pages에는 배포와 캐시 갱신 시간이 걸릴 수 있습니다.

서버에서는 `bonpan.json`의 `woff2.sha256`이 바뀌었을 때만 해당 `release` 태그의 `woff2.file`을 받고 크기와 SHA-256을 확인하세요. 특정 판을 계속 사용하려면 [본판 0.107](https://github.com/sinsickworks/sinsick-font/releases/tag/bonpan-v0.107), [본판 0.106](https://github.com/sinsickworks/sinsick-font/releases/tag/bonpan-v0.106), [본판 0.105](https://github.com/sinsickworks/sinsick-font/releases/tag/bonpan-v0.105), [본판 0.104](https://github.com/sinsickworks/sinsick-font/releases/tag/bonpan-v0.104), [본판 0.103](https://github.com/sinsickworks/sinsick-font/releases/tag/bonpan-v0.103)처럼 태그가 고정된 링크를 쓰세요.

## 신식수공업체 1.0 · Sinsick Works

[![신식수공업체 — 같은 문장을 Regular, Bold, Black으로 찍은 글꼴 견본](specimen.png)](https://sinsickworks.github.io/sinsick-font/)

시옷의 평평한 발끝과 납작한 이응을 담은 한글 제목용 글꼴입니다. [신식수공업](https://sinsickworks.com/)이 로고의 글자 모양을 바탕으로 만든 두 번째 작업입니다.

**[1.0 전체 다운로드 · ZIP](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks.zip)** &nbsp; · &nbsp; [내 문장으로 써 보기](https://sinsickworks.github.io/sinsick-font/) &nbsp; · &nbsp; [인쇄용 견본 · PDF](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-Specimen.pdf)

### 다운로드

처음 설치할 때는 [TTF 묶음](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-TTF.zip)을 권합니다. 전체 묶음에는 아래 폰트 11개와 인터넷 연결 없이 열 수 있는 HTML 견본, A4 가로 6쪽짜리 PDF 견본, 사용 조건이 들어 있습니다.

| 파일 | 용도 | 구성 |
| :--- | :--- | :--- |
| [TTF](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-TTF.zip) | 일반 설치 | Regular 400 · Bold 700 · Black 900 |
| [OTF](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-OTF.zip) | 편집과 인쇄 | Regular 400 · Bold 700 · Black 900 |
| [웹폰트](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-Web.zip) | 웹사이트 | WOFF2 고정 3종과 가변 1종, CSS 2종 |
| [가변 폰트](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-Variable.zip) | 굵기를 직접 조절할 때 | TTF와 WOFF2, 가변용 CSS · 400–900 |

[개별 파일](fonts/) · [릴리스 기록](https://github.com/sinsickworks/sinsick-font/releases) · [SHA-256 검증값](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SHA256SUMS.txt)

### 설치

1. ZIP을 풀고 원하는 굵기의 TTF 또는 OTF 파일을 여세요. 같은 굵기는 한 가지 형식만 설치하세요.
2. Windows에서는 **설치**를 누르세요. macOS에서는 **서체 관리자**에서 설치하세요.
3. 쓰던 앱을 다시 열고 **신식수공업체** 또는 **Sinsick Works**를 찾으세요. 앱에 따라 가장 굵은 글꼴이 **신식수공업체 Black**으로 따로 표시됩니다.

가변 폰트를 지원하는 앱에서는 `SinsickWorks-Variable.ttf`를 설치한 뒤 **신식수공업체 가변** 또는 **Sinsick Works Variable**을 선택하세요.

### 웹에서 쓰기

웹폰트 묶음의 CSS와 WOFF2 원본을 사이트의 같은 폴더에 올리세요. 아래 예시는 `/fonts/`에 올린 가변 폰트로 제목을 표시합니다.

```html
<link rel="stylesheet" href="/fonts/SinsickWorks.css">
<style>
  h1 {
    font-family: "Sinsick Works", sans-serif;
    font-weight: 820;
  }
</style>
```

고정 굵기는 [SinsickWorks-Static.css](fonts/SinsickWorks-Static.css)를 연결하고 `font-weight`를 400, 700, 900 중 하나로 지정하세요.

### 글자 구성

현대 한글 11,172자와 자모, 영문과 확장 라틴 문자, 숫자, 문장부호, 통화 기호 등을 포함해 **총 11,902자**를 지원합니다. 한자와 이모지는 시스템의 다른 글꼴로 표시될 수 있습니다.

## 사용 조건

개인과 기업 모두 상업적·비상업적 작업에 무료로 쓸 수 있습니다. 문서와 영상, 포스터, 포장, 로고처럼 글꼴을 사용해 만든 결과물은 판매할 수 있습니다.

**폰트 파일의 수정과 재배포는 [신식수공업](mailto:maker@sinsickworks.com)에 먼저 문의해 허락을 받아 주세요.** 글꼴을 소개할 때는 이 저장소의 링크를 공유해 주세요.

[본판 사용 조건](bonpan/LICENSE.txt) · [1.0 사용 조건](LICENSE.txt) · [maker@sinsickworks.com](mailto:maker@sinsickworks.com)

---

**Sinsick Works Bonpan** matches the five Hangul syllables of the SINSICK WORKS wordmark. [Try the Black weight](https://sinsickworks.github.io/sinsick-font/bonpan/) or [download the latest Bonpan ZIP](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorksBonpan.zip). Free for personal and commercial use. Modification and redistribution of font files require prior permission.

**Sinsick Works** is a Korean display typeface with 11,172 modern Hangul syllables, three static weights and a variable weight axis from 400 to 900. [Download the family](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks.zip) for free personal and commercial use. Please [contact us](mailto:maker@sinsickworks.com) for permission before modifying or redistributing font files.
