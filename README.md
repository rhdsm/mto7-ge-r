# mto7-ge-r

MT-07 라이더 실제 사용 장비 링크 페이지 (GitHub Pages)

- 공개 URL: https://rhdsm.github.io/mto7-ge-r/
- 구성: `index.html` 단일 페이지 (외부 빌드 없음) + `robots.txt` + `sitemap.xml`

## 유지보수 (새 장비 추가)

1. `index.html`에서 `<!-- 장비 NN : ... -->` 주석이 붙은 `<a class="card">…</a>` 블록 하나를 통째로 복사한다.
2. 아이콘(`.ico` 안의 SVG), 번호(`NO.0N · …`), 이름(`.name`), 설명(`.desc`), `href`(쿠팡 파트너스 링크)만 바꾼다.
3. 같은 장비를 JSON-LD `ItemList`의 `itemListElement`에 `position`·`name`·`description`·`url`로 추가한다. (가격·평점은 넣지 않는다)
4. 상단 「실제 사용 장비 N종」과 `GEAR 01–0N` 표기를 맞춘다.
5. 커밋 후 `main`에 푸시하면 GitHub Pages가 자동 반영한다 (보통 1~2분).

## 주의

- 맨 위 쿠팡 파트너스 고지 문구는 절대 바꾸거나 지우지 않는다.
- 개인정보(이메일·전화번호·주소)는 넣지 않는다.
- 장비 URL은 쿠팡 파트너스 링크다 (`rel="sponsored noopener noreferrer"` 유지).
