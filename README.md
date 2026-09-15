# 교육요약 영구 페이지(`s.html`) 호스팅 안내

> **현재 배포 상태(2026-09-15)**: 이 폴더 = git 저장소 `kocorico2/zukonomia`(GitHub Pages, main / root).
> 공개 주소 **`https://kocorico2.github.io/zukonomia/s.html`** — 게임 양 버전 `EDU_SHARE_DEFAULT`에 등록 완료.
> `s.html`을 고친 뒤 재배포: 이 폴더에서 `git add s.html && git commit -m "update" && git push` (1~2분 후 반영).

게임 종료 화면의 **📲 공유 / 폰에 저장** 버튼과 **QR**은 이 폴더의 `s.html`이 인터넷에 올라가 있어야 "영구 링크"가 됩니다. `s.html`은 외부 파일·서버·DB 없이 **URL 파라미터만으로** 요약을 그리므로, 정적 호스팅 어디든 올리면 끝입니다. 게임 PC·리모컨 서버를 꺼도 링크는 계속 살아 있습니다.

## 1. GitHub Pages에 올리기 (무료, 5분)
1. GitHub에서 새 저장소 생성 (예: `zukonomia`, Public).
2. 이 폴더의 `s.html`을 저장소 루트에 업로드(브라우저 업로드 가능).
3. 저장소 **Settings → Pages → Source: Deploy from a branch → main / (root)** 저장.
4. 1~2분 후 주소 확인: `https://<계정>.github.io/zukonomia/s.html`
5. 브라우저에서 아래처럼 열어 요약이 보이면 성공:
   `https://<계정>.github.io/zukonomia/s.html?c=sivbf&d=260915&f=1`

> Netlify Drop / Cloudflare Pages / 카페24 등 어떤 정적 호스팅도 동일. `s.html` 한 파일만 올리면 됩니다.

## 2. 게임에 주소 등록 (둘 중 하나)
- **A. 코드에 고정(배포용, 현재 적용됨)**: `economy_class_arcade.html`·`economy_class_arcade_simple.html` 끝부분 교육요약 스크립트의
  `const EDU_SHARE_DEFAULT='https://kocorico2.github.io/zukonomia/s.html';` — 주소가 바뀌면 이 한 줄(양 파일)만 수정.
- **B. 해당 PC에서만(즉시)**: 게임 화면에서 F12 → Console에
  `localStorage.setItem('edu_share_base','https://<계정>.github.io/zukonomia/s.html')` 입력 후 새로고침.
  (B가 A보다 우선. 지우려면 `localStorage.removeItem('edu_share_base')`)

주소가 비어 있으면 게임은 **QR·영구 링크 부분만 생략**하고, 공유 버튼은 텍스트 요약(키워드+유튜브 링크)만 보냅니다.

## 3. URL 규격 (`s.html`이 읽는 파라미터)
| 파라미터 | 의미 | 예 |
|---|---|---|
| `c` | 개념 코드 1글자 연속(순서 유지). 전체 id를 쉼표로 넣어도 됨 | `sivbf` / `save,invest` |
| `d` | 날짜 YYMMDD(8자리 YYYYMMDD도 허용) | `260915` |
| `v` | `k`=초등 문안(생략 시 성인 전문가 해설) | `k` |
| `f` | `1`=FIRE 달성 배지 | `1` |

코드표: s 저축·복리 / i 인플레이션 / c 합리적 소비 / v 위험·수익 / d 분산 / y 코인 / r 부동산 / n 소득 / k 리스크·보험 / b 부채 / m 거시환경 / t 금리 / p 장기·행동편향 / f FIRE

## 4. 주의
- QR은 **URL 106바이트 이하**일 때만 그려집니다(자체 QR 구현 v5 한계). 파라미터는 최대 25자 정도이므로 **호스팅 주소가 ~80자 이내**면 항상 표시됩니다. 초과 시 QR만 숨고 링크 텍스트·공유 버튼은 그대로 동작합니다.
- `s.html`의 개념 문안·키워드는 게임 파일의 LIB와 **별도 사본**입니다. 게임의 교육요약 문안을 고치면 `s.html`도 다시 생성해 재업로드해야 합니다.
