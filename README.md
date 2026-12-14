# 신식수공업체 · Sinsick Works

[![신식수공업체 — 같은 문장을 Regular, Bold, Black으로 찍은 글꼴 견본](specimen.png)](https://sinsickworks.github.io/sinsick-font/)

시옷의 평평한 발끝과 납작한 이응을 담은 한글 제목용 글꼴입니다. [신식수공업](https://sinsickworks.com/)이 로고의 글자 모양을 바탕으로 만든 두 번째 작업입니다.

**[전체 다운로드 · ZIP](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks.zip)** &nbsp; · &nbsp; [내 문장으로 써 보기](https://sinsickworks.github.io/sinsick-font/) &nbsp; · &nbsp; [인쇄용 견본 · PDF](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-Specimen.pdf)

## 다운로드

처음 설치할 때는 [TTF 묶음](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-TTF.zip)을 권합니다. 전체 묶음에는 아래 폰트 11개와 인터넷 연결 없이 열 수 있는 HTML 견본, A4 가로 6쪽짜리 PDF 견본, 사용 조건이 들어 있습니다.

| 파일 | 용도 | 구성 |
| :--- | :--- | :--- |
| [TTF](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-TTF.zip) | 일반 설치 | Regular 400 · Bold 700 · Black 900 |
| [OTF](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-OTF.zip) | 편집과 인쇄 | Regular 400 · Bold 700 · Black 900 |
| [웹폰트](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-Web.zip) | 웹사이트 | WOFF2 고정 3종과 가변 1종, CSS 2종 |
| [가변 폰트](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks-Variable.zip) | 굵기를 직접 조절할 때 | TTF와 WOFF2, 가변용 CSS · 400–900 |

[개별 파일](fonts/) · [릴리스 기록](https://github.com/sinsickworks/sinsick-font/releases) · [SHA-256 검증값](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SHA256SUMS.txt)

## 설치

1. ZIP을 풀고 원하는 굵기의 TTF 또는 OTF 파일을 여세요. 같은 굵기는 한 가지 형식만 설치하세요.
2. Windows에서는 **설치**를 누르세요. macOS에서는 **서체 관리자**에서 설치하세요.
3. 쓰던 앱을 다시 열고 **신식수공업체** 또는 **Sinsick Works**를 찾으세요. 앱에 따라 가장 굵은 글꼴이 **신식수공업체 Black**으로 따로 표시됩니다.

가변 폰트를 지원하는 앱에서는 `SinsickWorks-Variable.ttf`를 설치한 뒤 **신식수공업체 가변** 또는 **Sinsick Works Variable**을 선택하세요.

## 웹에서 쓰기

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

## 글자 구성

현대 한글 11,172자와 자모, 영문과 확장 라틴 문자, 숫자, 문장부호, 통화 기호 등을 포함해 **총 11,902자**를 지원합니다. 한자와 이모지는 시스템의 다른 글꼴로 표시될 수 있습니다.

## 사용 조건

개인과 기업 모두 상업적·비상업적 작업에 무료로 쓸 수 있습니다. 문서와 영상, 포스터, 포장, 로고처럼 글꼴을 사용해 만든 결과물은 판매할 수 있습니다.

**폰트 파일의 수정과 재배포는 [신식수공업](mailto:maker@sinsickworks.com)에 먼저 문의해 허락을 받아 주세요.** 글꼴을 소개할 때는 이 저장소의 링크를 공유해 주세요.

[사용 조건 전문 · 한국어 및 English](LICENSE.txt) · [maker@sinsickworks.com](mailto:maker@sinsickworks.com)

---

**Sinsick Works** is a Korean display typeface with 11,172 modern Hangul syllables, three static weights and a variable weight axis from 400 to 900. [Download the family](https://github.com/sinsickworks/sinsick-font/releases/latest/download/SinsickWorks.zip) for free personal and commercial use. Please [contact us](mailto:maker@sinsickworks.com) for permission before modifying or redistributing font files.
