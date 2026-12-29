---
name: hwpx-report-generator
description: >
  서울시 보고서 만들기 — 서울시 표준 일반보고서 스타일 HWPX 자동 생성·자체검증 올인원 스킬.
  단일 마크다운 파일 내에 작성 규칙, 파이썬 생성 엔진, 일반보고서 마스터 템플릿(Base64)을 모두 내장하여
  별도 ZIP 없이 이 파일 1개만으로 즉시 `.hwpx` 보고서를 생성·검증한다.
  자료에 없는 수치·사실은 만들지 않으며, 정확성이 서식·채움률보다 우선한다.
version: 7.0.5
---

# HWPX 서울시 보고서 만들기 — 서울시 표준 일반보고서 스타일 자동 생성·자체검증 올인원 스킬 v7.0.5

이 파일 1개에 **작성 규칙 + 파이썬 생성 엔진 + 일반보고서 마스터 템플릿**이 모두 내장되어 있습니다. 서울시 표준 일반보고서 스타일의 `.hwpx` 보고서를 만들고 스스로 검증합니다.

## 규칙 0. 정확성이 서식보다 먼저다 (모든 규칙에 우선)

1. **자료에 없는 수치·사실·날짜·금액·건수·기관명·인명을 만들지 않는다.** 추정값을 확정값처럼 쓰지 않으며, 추정이 꼭 필요하면 "추정"임을 본문에 밝히고 근거를 함께 적는다.
2. **채움률·계량화 규칙을 통과하려고 내용을 지어내지 않는다.** ㅇ 소제목 수치 강제(규칙 25), 1줄 85% 채움(규칙 24), 쪽 94% 채움(규칙 5)은 자료에 근거가 있을 때만 적용한다. 근거가 없으면 그 규칙을 어기는 쪽을 택하고, 검증 실패 항목을 사용자에게 그대로 보고한다.
3. **자료가 부족하면 먼저 묻는다.** 보고서의 목적, 기준일, 핵심 수치 중 하나라도 자료에서 확인할 수 없으면 생성 전에 사용자에게 질문한다. 사소한 서식 선택은 묻지 않고 기본값으로 진행한다. 단, 공개 자료 조회가 가능하거나 사용자가 예시·임시값 작성을 요청한 경우는 먼저 작성하되 출처 또는 예시 여부를 명시한다.
4. **출처가 있는 수치는 출처와 기준일을 함께 적는다.** 자료끼리 수치가 충돌하면 임의로 고르지 말고, 충돌 사실을 사용자에게 알리고 어느 쪽을 쓸지 확인한다.
5. **개인정보·민감정보를 임의로 넣지 않는다.** 작성자란 기본값은 자리표시자를 유지하고, 실명·연락처는 사용자가 준 경우에만 쓴다.

## AI 작업 절차

사용자가 이 파일과 보고서 자료를 주면 아래 순서로 진행한다. 중간 과정을 길게 설명하지 말고, 결과와 검증 결과 중심으로 보고한다.

1. **자료 파악** — 목적, 기준일, 핵심 수치, 표로 만들 데이터를 추린다. 규칙 0에 따라 부족한 정보가 있으면 여기서 질문한다.
2. **명세 작성** — 아래 "입력 JSON 명세" 형식으로 spec을 작성한다. 처음부터 개조식·번호 없는 제목·계량화된 ㅇ 소제목으로 쓴다.
3. **생성** — 아래 "AI 실행 방법"대로 엔진을 꺼내 `.hwpx`를 생성한다.
4. **자체검증(필수 게이트)** — 생성 직후 `python3 hwpx_report_generator.py --verify 결과.hwpx`를 실행해 **종료코드 `0`**을 확인한다. 통과 기준은 `all_v70_rules_ok=true` · 페이지 채움 90~96%(목표 94%) · 자투리 줄 0 · 리터럴 `**` 마크업 잔여 0 · 토큰 중간 절단 0이다.
5. **수정 반복 — `--verify` 종료코드 0 전에는 제출 금지** — 위반 항목이 있으면 명세의 문구·분량을 고쳐 다시 생성한다. 장평·자간·글자 크기 조정이나 공백 채우기로 우회하지 않는다. **최대 5회**까지 수정·재실행하고, 5회를 넘겨도 종료코드 0이 되지 않으면 남은 위반 항목과 이유를 사용자에게 보고한 뒤 파일을 전달한다.
6. **전달** — **`--verify` 종료코드 `0`을 확인한 파일만 전달한다.** 완성된 `.hwpx` 파일과 함께 쪽수, 채움률, 검증 통과 여부(종료코드 0)를 한 줄로 보고한다. 규칙 0 때문에 일부러 어긴 항목이 있으면 그 사실도 함께 알린다.

코드 실행이 불가능한 환경이면 생성을 시도하지 말고, 브라우저 변환기 사용법을 안내한다.

---

## 1. 핵심 작성·서식 규칙 (v7.0.5)

1. **무결성 및 보안등급 '높음' 호환 패키징:**
   - 원본 `.hwpx` 아카이브 보존, `mimetype` 1번 엔트리 무압축(`ZIP_STORED`), `PrvImage.png` 제거, `CaretPosition` 초기화.
2. **보고서 제목 1줄 고정, 작성자 기본 양식 및 하늘색 요약 박스 최대 2줄 엄수:**
   - 제목(`HY헤드라인M` 27pt 굵게)은 장평 80%까지 축소 후 필요 시 폰트 크기 조정으로 1줄 고정.
   - 작성자란은 `paraPrIDRef="23"`(배분정렬)·`charPrIDRef="11"` 서식으로 칸에 맞춰 자동 배치하며, 별도 지정이 없으면 기본 양식 **`OO처장:OOO☎0000-0000 OO팀장:OOO☎0000 담당:OOO☎0000`**로 자동 표기. (완전 공란이 필요할 때만 `"author": "NONE"` 지정) **v7.0.5:** 작성자 문단은 OWPML 스키마대로 **`run → linesegarray`** 자식 순서로 생성한다(`paragraph_order_ok` 검증).
   - **하늘색 요약 박스 최대 2줄 엄수:** 제목 바로 아래 하늘색 요약 박스(`summary`, 한컴돋움 15pt 굵게, 안전 폭 `45,600 HWPUNIT`)는 **최대 2줄 이내(공백 포함 약 55~62자 수준)**로 핵심 결론만 간결하게 작성한다. 2줄을 초과하면 엔진(`_enforce_summary_limit`)이 자동 간결화하고 자체검증(`summary_within_2_lines`)에서 확인한다.
3. **계층 서식·괄호·연도 따옴표·단위 붙여쓰기:**
   - `□`(HY견고딕 17pt 굵게, 번호 금지) → `ㅇ`(한컴돋움 15pt 굵게) → `－`(휴먼명조 14pt, 중요어 `**진하게**`) → `※`(한컴돋움 13pt, 중요어 `**진하게**` — **v7.0.5:** 노트 굵게 전용 charPr `43`) — **본문 전 계층 장평 `96%` · 자간 `-4%` 강제 적용** (`BODY_RATIO=96`, `BODY_SPACING=-4`, `body_ratio_spacing_ok` 자체검증).
   - **괄호 서식 통일**: 괄호 `(...)` 포함 괄호 내 글자는 **한컴돋움 12pt, 장평 85%**로 통일 적용.
   - **단위 붙여쓰기**: `만원`, `억원`, `조원`, `천원`, `만주` 등 화폐·수량 단위는 자동 붙여쓰기.
   - 휴먼명조 본문 내 2자리 연도 앞 따옴표(`'26`, `'27` 등)는 **한컴돋움 14pt**로 분리 적용.
4. **레벨별 줄 수 제한 및 참고자료 제목 1줄 고정:**
   - **`□` 레벨은 1줄 이내**, **`ㅇ` 및 `－` 레벨은 2줄 이내**로 자동 검증하며 초과 시 간결화.
   - **참고자료 제목 1줄 이내 간결화 필수:** `reference.title`은 핵심 건수·금액만 담아 **25~30자 이내로 간결하게** 작성하며, 엔진(`_fit_ref_title_style`)이 배너 폭(`39,800 HWPUNIT`)에 맞춰 **무조건 1줄**로 고정.
5. **마지막 페이지 제외 94% 정밀 채움 및 페이지별 독립 레이아웃 최적화 (v6.5 핵심):**
   - **목표 채움률:** 마지막 본문 페이지를 제외한 모든 중간 페이지는 **94% 타겟팅**(안전 허용 범위 `93.0 ~ 94.8%`)으로 정밀 수납한다.
   - **페이지별 독립 줄간격 및 편차 제한:**
     - 본문 줄간격은 **`190 ~ 230%`** 범위를 준수하며, 페이지별로 독립된 `paraPr`을 동적 생성해 적용한다.
     - 문서 내 페이지 간 줄간격 차이는 **`20%p` 이내**(`max - min ≤ 20`, 예: 1쪽 210% → 2~3쪽 190~230%)로 엄격히 제한한다.
     - 마지막 본문 페이지는 94% 채움 대상에서 제외하되, 앞 페이지들과 `20%p` 이내의 자연스러운 줄간격(`200%` 근접)으로 연동한다.
   - **`□` 레벨 위 간격 (`5 ~ 13pt`, v6.7 강화):**
     - **1페이지 첫 번째 `□`(요약 박스 바로 아래)** 및 **같은 페이지 내 두 번째 이후 `□`** 위에 **`5 ~ 13pt`(500~1300 HWPUNIT)** 간격을 페이지별로 최적 선택해 적용한다. (**첫 번째 `□`도 동일하게 5~13pt 변동 가능**) (2페이지 이상에서 페이지 맨 첫 줄로 시작하는 `□`는 상단 정렬 일관성을 위해 `0pt` 유지)
     - **표 바로 뒤 `□` 포함(v6.7 핵심):** 표 호스트 문단의 `next`(문단 아래)에 **표 아래 0~2pt + `□` 위 5~13pt**를 싣고 뒤따르는 `□`의 `prev`는 0으로 두어(중복 방지) 뷰어·HWP 모두에서 실제 간격이 보이게 한다. 1쪽 첫 `□`도 요약 박스 문단의 `next`로 같은 간격을 보장하며, 엔진이 `lineseg vertpos` 누적에 `paraPr prev/next`를 반영한다. → `h1_after_table_spacing_ok`, `h1_gap_range_ok`
   - **표(Table) 상·하 독립 미세 조정:**
     - **표 바로 위 문단:** 페이지 간 `20%p` 편차 규칙과 무관하게 **축소 전용으로 독립 조정** 가능 — 해당 문단이 **1줄이면 최소 `160%`**, **2줄이면 최소 `175%`**까지 축소해 넘침 방지 및 당겨오기에 활용한다. (확대 불가)
     - **표 아래 여백:** 필요 시 표 바로 아래에 **`0 ~ 2pt`(0~200 HWPUNIT)** 간격을 띄울 수 있다. (표 바로 뒤에 `□`가 오면 `□` 위 5~13pt가 반드시 살아 있어야 함)
   - **단계별 조정 우선순위:** ① 페이지별 줄간격(`190~230%`, 편차 ≤ `20%p`) → ② `□` 위 간격(`5~13pt`) 및 표 아래 여백(`0~2pt`) → ③ 표 바로 위 문단 축소(`160%`/`175%`) → ④ 스마트 1줄 압축(Auto-Pullback).
   - `참고자료`는 항상 새 페이지(`pageBreak="1"`)에서 시작.
6. **표(Table) 선 서식 및 열 단위 정렬 통일:**
   - **표 선 서식**: 맨 위 색깔박스(헤더 행) 아래 경계선만 **겹선(`DOUBLE_SLIM`, 0.4mm)**을 적용하고, 그 아래 모든 데이터 행 사이의 내부 가로선·세로선은 **홑선(`SOLID`, 0.12mm, `borderFill id="19/20/21"`)**으로 통일. (표 최상단·최하단 외곽선은 0.4mm 실선)
   - **표 셀 정렬 (열 단위 동일 기준, 1줄 셀 한정 — 2줄 셀은 규칙 12의 왼쪽 정렬·내어쓰기 적용)**:
     - 맨 위 색깔박스(헤더 행): **가운데 정렬**
     - 색깔박스 외 본문 행: 숫자·금액·비율·증감 열은 열 전체 **우측 정렬**, 그 외 모든 열(구분·연번·사업명·비고 등)은 **가운데 정렬**로 통일.
   - **표 셀 글자 크기·장평·줄 수·숫자 고정·2줄 서식은 규칙 11~14를 함께 적용한다.**
7. **대용량 참고자료 원문 100% 유지 1페이지 압축 옵션:**
   - `reference.compact_banner: true` (1줄 슬림 배너, `hide_banner: true`로 생략 가능)
   - `table.compact: true`, **`table.font_size_pt: 10.0`** — 좌우 2단 병렬 통합표로 수납한다. (v6.6: 8pt·9pt 금지 — 규칙 11에 따라 10pt 미만으로 내릴 수 없으므로, 한 쪽에 안 들어가면 **참고자료 블록 `page_break: "1"`로 쪽을 나눠** 수납한다. 표가 커진 만큼 참고자료 쪽수가 늘어나는 것은 허용)
8. **제목 고립(Orphan Heading) 원천 금지 및 `□ + 첫 ㅇ 묶음` 원자화 규칙:**
   - `□`(대제목) 및 `ㅇ`(소제목)은 어떤 경우에도 페이지 맨 마지막 줄에 혼자 남을 수 없다.
   - `□`(h1)은 반드시 직후 **첫 번째 `ㅇ`(h2)과 하위 본문 전체**를 하나의 원자 단위로 결합해 이동한다.
   - 모든 `□`·`ㅇ` 문단에 **`keepWithNext="1"`**을 적용하고, 자체검증(`has_orphan_heading`)에서 위반 시 자동 재배치한다.
9. **[v6.6 신규] `□`·`ㅇ`·`－` 레벨 첫 토큰에는 로마자·숫자·원문자를 병기하지 않는다:**
   - `□ Ⅰ. 추진 배경` → `□ 추진 배경`, `□ 1. 개최 개요` → `□ 개최 개요`, `□ ① 개요` → `□ 개요`, `○ 1) …` → `○ …`, `－ 1. …` → `－ …` (금지 토큰: 로마자 `Ⅰ~Ⅹ`, 아라비아 숫자 `1.`·`1)`·`(1)`·`1.1`, 원문자 `①~⑮`, 로마자 소문자 `ⅰ~ⅹ`).
   - **허용(본문 중간의 연도·수치·날짜):** `’26년`·`2026년`(4자리 연도), `’25.9`, `11.25.(수)`, `25일(수)`, `2,000TOPS급`, `39개 과제`, `3대 축` 등 문장 속 숫자와 날짜 표기는 그대로 둔다.
   - 엔진 `_strip_level_numeral`(h1/h2/body 빌드 시 자동 제거)과 자체검증 `level_numeral_violations`(0건 강제)로 이중 차단하며, 스펙 작성 시 처음부터 번호 없는 제목을 쓴다.
10. **[v6.6 신규] 2·3줄째가 공백 포함 7자 이하 또는 5cm(14,173 HWPUNIT) 이하인 자투리 줄은 만들지 않는다:**
   - 본문 문단(`h2`/`body`/`note`)은 마지막 줄(2·3줄째)이 **공백 포함 7자 이하 또는 5cm(≈14,173 HWPUNIT) 이하**이면 위반이며, **표 셀**은 좁은 열 특성을 반영해 **공백 포함 5자 이하 또는 `min(5cm, 셀 가용폭의 35%)` 이하**이면 위반이다(v6.8 보완).
   - 해결: 문장을 간결하게 다듬어 **1줄로 압축**하거나, 2줄이면 2째 줄이 5cm를 넘도록(10pt 기준 한글 약 18자, 12pt 기준 약 12자, h2 기준 약 11자) 문구를 보강·재배치한다.
   - 엔진 `_enforce_short_tail_lines`(본문 자동 간결화) + `_short_tail_violation`(셀 감지) + `short_tail_line_violations`(0건 강제). 셀 2줄의 자투리를 없애려면 **열 폭 배분·문구 축약·참고표 행 분할**로 해결한다.
11. **[v6.6 신규] 도표(표) 내 글자 크기는 10~12pt, 장평은 80~90% 범위로만 동작한다:**
   - 표 셀 `charPr`의 글자 크기는 **반드시 10pt(1000)~12pt(1200)**, 장평(`ratio`)은 **반드시 80~90%**.
   - 엔진 `_cell_font_style`/`_TBL_RATIO`가 8pt·9pt 요청을 10pt로 올리고, 장평도 80~90 밖이면 자동 보정한다(스펙 `table_ratio` 기본 80).
   - 10열 통계표·96개 전시 콘텐츠 표처럼 촘촘한 표는 8pt로 줄이는 대신 **12pt→10pt로 내리고 열 폭·문구 간결화**로 수용한다. 자체검증 `table_cell_font_violations`.
12. **[v6.6 신규] 셀 내 2줄은 왼쪽 정렬 + 불릿 + 내어쓰기(hanging indent)로 표시한다:**
   - 표 셀 문단이 2줄로 줄바꿈되는 경우 ① 가운데/오른쪽 정렬 대신 **왼쪽 정렬(`align=LEFT`)**, ② 셀 첫머리에 **불릿 기호**(`· `, 이미 `·`·`-`·`※`·`①~⑮`·`1.` 등 불릿표기가 있으면 그 표기 유지, 없으면 `· ` 자동 부여), ③ 2째 줄 왼쪽 시작을 1째 줄 **불릿 다음 첫 글자 왼쪽 끝**에 맞추는 **내어쓰기**(`paraPr`의 `margin intent = -불릿 폭`, `left = 0`; `· ` 클론 paraPr은 `intent≈-1,256`, 원문자 클론은 약 `-2×불릿 폭`)를 적용한다.
   - 엔진이 2줄 셀 전용 `paraPr`(동적 id 50번대~60번대)를 생성해 적용하며, 자체검증 `two_line_cell_style_violations`로 정렬·intent 음수·불릿 유무를 확인한다.
13. **[v6.6 신규] 셀 내 줄바꿈은 최대 2줄까지만 허용한다(3줄 이상 0건):**
   - 모든 표 셀은 ≤2줄. 3줄 이상이 되는 셀은 **문구 축약·열 폭 조정·행 분할(항목별 1행 분리)·2열 통합** 등으로 2줄 이내로 맞춘다.
   - 자체검증 `table_cell_line_violations`(0건 강제).
14. **[v6.6 신규] 숫자(금액·증감률·연도·건수·비율)가 든 셀은 숫자가 2줄로 꺾이지 않도록 1줄로 고정한다:**
   - 우선 **10~12pt·장평 80~90% 범위 안에서** 조정하고, 그래도 넘치면 그 셀의 **자간(`spacing`)을 -4까지 우선, 최대 -10까지** 줄여 1줄에 넣는다.
   - 숫자 셀 판정은 순수 수치·단위·증감 혼합형(`2,000TOPS급`, `△11.7%`, `610억원→8,240억원`, `499억원(’27년 143억원)` 등)이며 자체검증 `numeric_cell_wrap_violations`(0건 강제).
15. **[v6.6 신규] 표 셀 문단 필수(비열림 원인 재발 방지) 및 메타데이터 갱신:**
   - 모든 `<hp:tc>`의 `<hp:subList>`에는 **`<hp:p>`가 최소 1개** 있어야 한다. 빈 문자열·`None`·`[]` 셀도 반드시 빈 문단 1개로 렌더한다(2026-12-21 v6.5 set1이 한글/모바일에서 열리지 않은 원인은 표 병합 셀을 펼치면서 생긴 `subList`에 `<hp:p>` 0개인 셀 6개였음).
   - 엔진 `_normalize_cell_lines`(렌더 시 `[]`→`['']`) + `empty_table_cell_violations` 검증.
   - ZIP은 원본 템플릿 그대로(10개 엔트리, `mimetype` 1번 무압축, `version.xml`·`META-INF/container.xml` 유지).
   - `Preview/PrvText.txt`는 템플릿 문구가 아니라 **보고서 제목·요약·본문 미리보기**로 재작성하고, `Contents/content.hpf`의 `title`·`description`·`ModifiedDate`·`lastsaveby`를 보고서에 맞게 갱신한다(`prvtext_not_template`, `hpf_title_matches`).
   - 최상위 문단 `lineseg`의 `vertpos`는 문서 전체에서 **페이지 높이를 누적한 값**으로 기록한다(쪽마다 0으로 리셋되는 외부 후처리 불필요, rhwp/HWP 뷰어 페이지 나눔 일치).
16. **[v6.7 신규] 표 바로 뒤 `□` 위 간격은 반드시 실제로 띄워진다(누락 금지):**
   - 원인(v6.6): `□` 문단 자신의 `paraPr prev`만 설정했는데, 표를 담은 호스트 문단은 `next=0`이고 엔진의 `lineseg vertpos` 누적이 `vertsize+spacing`만 합산(prev/next 미반영) → HWPX 뷰어에서 표 바닥에 `□`가 달라붙음.
   - 수정(v6.7): ① 표 바로 다음 블록이 `□`(h1)이면 **표 호스트 문단 전용 `paraPr`(`tbl_host_h1`)의 `next` = 표 아래 0~2pt + `□` 위 5~13pt**로 설정하고, 뒤따르는 `□`의 `prev`는 `0`(중복 방지). ② **1쪽 첫 `□`(요약 박스 바로 아래)** 는 요약 문단 전용 `paraPr`(`summary_host`)의 `next` = `□` 위 5~13pt로 설정하고 첫 `□`의 `prev=0`. ③ 최상위 문단 `lineseg vertpos` 누적 시 `paraPr`의 `prev`·`next`(직전 문단 `next`와 현재 `prev` 중 큰 값)를 반영해 뷰어·HWP 렌더링이 일치하도록 한다.
   - 표 바로 뒤 `□` 총 간격은 **5~15pt**(표 아래 0~2pt 포함), 일반 `□` 위 간격은 **5~13pt**. 자체검증 `h1_after_table_spacing_ok`, `h1_gap_range_ok`.
17. **[v6.7 신규] 쪽바뀜 우선순위는 1순위 `□`(h1), 2순위 `○`(h2)이며 `－`(body) 레벨에서 넘어가지 않는다:**
   - 페이지 경계는 **`□` 시작 직전(1순위)**, 피치 못할 때만 **`○` 시작 직전(2순위)**에서만 일어난다. **`－` 레벨 중간·`－` 항목 사이·표/주석 중간에서의 쪽 넘김(orphan/split)은 0건**이어야 한다.
   - 엔진 `_normalize_page_break_ownership`이 `body(－)/note/table`에 붙은 `page_break="1"`을 **직전 `□`로 이동**(직전 `□`가 없으면 직전 `○`로)하고, `_optimize_pagination_and_spacing`·`_split_oversized_unit`·오버플로 보정 루프는 **`□`→`○` 경계에서만 분할**한다. 렌더러도 `□/○` 시작 블록에서만 `pageBreak="1"`을 기록한다.
   - 자체검증 `page_break_at_body_violations`(0건 강제), `page_start_levels`(페이지별 시작 레벨: `h1`/`h2`).
18. **[v6.7 신규] 모든 표현은 개조식으로 간결하게, `□` 레벨 기준으로 페이지 분량을 맞춘다:**
   - 본문(`□`·`○`·`－`·`※`)은 **개조식 명사형 종결**로 쓴다. 서술형 종결(`～한다.`/`～했다.`/`～이다.`/`～있다.`/`～된다.`/`～밝혔다.`/`～예정이다.`/`～나타났다.` 등)은 엔진 `_enforce_concise_style`이 명사형으로 자동 변환하고, 자체검증 `concise_style_violations`(0건)로 확인한다.
   - 가능한 한 **모든 본문 페이지 전환이 1순위 `□` 레벨**에서 떨어지도록 각 `□` 단위의 문장 길이·항목 수를 조정하고, `○` 분할은 한 `□` 단위가 한 쪽을 넘을 때만 허용한다(엔진이 `h1_clean` 배치를 가점, `○` 시작 페이지 감점).
   - 목표 채움률(중간 페이지 **94%**, 93.0~94.8%)·줄간격(`190~230%`, 페이지 간 편차 `20%p` 이내)·표 위 문단 축소(`160%`/`175%`, 축소만)·표 아래 `0~2pt`·`□` 위 `5~13pt`(첫 `□`·표 뒤 `□` 포함) 범위 안에서 분량을 맞춘다.
19. **[v6.7 신규] 자체검증 확장(`all_v67_rules_ok`):**
   - v6.6의 6대 규칙(`level_numeral_violations`, `short_tail_line_violations`, `table_cell_font_violations`, `two_line_cell_style_violations`, `table_cell_line_violations`, `numeric_cell_wrap_violations`)과 `empty_table_cell_violations`, 메타 검증에 더해
   - `page_break_at_body_violations == 0`, `h1_after_table_spacing_ok == True`, `h1_gap_range_ok == True`, `fill_94_ok == True`, `line_spacing_rule_ok == True`, `concise_style_violations == 0`을 모두 만족해야 `all_v67_rules_ok = True`.
   - `python3 hwpx_report_generator.py --verify 결과.hwpx`는 `all_v67_rules_ok`가 False면 종료코드 3으로 끝난다.


20. **[v6.9 신규] `ㅇ`당 `－` 레벨은 3개 이내로 제한한다:**
   - `－` 항목이 4개 이상 길게 이어지면 가독성이 떨어지므로 **소제목(`ㅇ`) 1개당 `－` 본문은 최대 3개 이내**로 작성한다. 항목이 4개 이상이면 `ㅇ` 소제목을 주제별로 2개로 나누거나 핵심 항목 3개로 통합한다. (`body_per_h2_ok` 검증)
21. **[v6.9 신규·v7.0.2 갱신] 참고자료 제목 서식(`HY중고딕 19pt` + 괄호 `한컴돋움 15pt`) 및 `□` 위 간격(배너↔첫 `□` 10pt, 이후 `□` 위 5pt):**
   - 참고자료 상단 박스의 제목 칸은 **`HY중고딕 19pt`**를 기본으로 하며, 부기 괄호 `(...)`가 들어가면 괄호 구간만 **`한컴돋움 15pt`**로 분리 적용한다. 제목은 반드시 **1줄 이내**로 간결하게 작성한다. (`ref_title_style_ok` 검증)
   - 참고자료 본문의 `□` 레벨 위 간격은 **배너↔첫 `□` `10pt`(`REF_BANNER_TO_H1_GAP_PT = 10`, 9~11pt 허용), 두 번째 이후 `□` 위 `5pt`(기본, `REF_H1_GAP_DEFAULT_PT = 5`, 3~5pt 허용)**를 적용한다. (`ref_h1_gap_ok` 검증)
22. **[v6.9 신규·v7.0.4 갱신] 사진 삽입(`photo_grid`) 표준 양식 (1칸 단독 / 2칸 / 3칸):**
   - 사진을 삽입할 때는 `"type": "photo_grid"` 블록을 사용하며, **1칸(사진 1장 단독) 또는 2칸·3칸** 기준으로 외곽선(0.12mm 실선, `bf 23`)만 있고 내부 구분선이 없는 사진틀 양식을 적용한다. `cols`는 **1·2·3만 허용**하며, 생략하면 `items` 수로 자동 결정한다(1장→1칸, 2장→2칸, 3장 이상→3칸).
   - 각 사진 아래 칸에는 **`<사진설명>`** 형태로 **1줄 이내** 짧은 설명(`HY중고딕 12pt 굵게`, 가운데 정렬)을 표기한다.
   - 첨부되는 사진은 **'글자처럼 취급'(`treatAsChar="1"`) · 가운데 정렬**로 배치하고, 2·3칸은 사진이 셀 박스의 **94~97%(목표 95.5%)**를 채우도록 자동 크기 조정하며, **같은 그림틀 내 2장 또는 3장의 사진은 모두 동일한 크기**로 통일한다.
   - **[v7.0.3] 1칸 단독 틀(`cols: 1`, 사진 1장):** **폭은 페이지 본문 폭(48,800 HWPUNIT)을 꽉 채우고**(틀 폭·`cellSz width = 48,800` 유지), **세로 높이는 원본 사진 종횡비(`ph / pw`)에 비례해 결정**한다(`pic_w = 48,800 × fill_ratio(기본 0.955)`, `pic_h = pic_w × 원본 종횡비`, 1칸은 종횡비 제한 없음·찌그러짐 없음). 명시적 `height_hu`가 있으면 그 높이를 존중한다. XML은 사진 행 1칸(`rowAddr=0`) + `<사진설명>` 행 1칸(`rowAddr=1`), `colAddr=0`, `colCnt=1`·`rowCnt=2`로 생성한다.
   - **[v7.0.3] 페이지 넘김 방지(핵심):** 엔진은 배치 전 **현재 페이지의 남은 가용 높이**를 계산해 `_compute_photo_grid_layout(block, max_total_h=...)`로 전달한다. `photo_row_h + cap_row_h`가 남은 높이를 넘으면 **원본 종횡비를 유지한 채 `pic_w`·`pic_h`를 함께 축소**해(틀 폭 48,800은 그대로 두고 사진만 가운데 정렬로 축소) **현재 페이지 안에 맞춘다 — 사진이 페이지를 넘기지 않는다.** 남은 높이가 너무 작아 사진 높이가 최소 임계치 **`PHOTO_SINGLE_MIN_PIC_H = 7,000 HWPUNIT`(약 24.7mm)** 미만이 되는 경우에는 직전 `□`(없으면 `ㅇ`) 제목에 `page_break="1"`을 넘겨(쪽바뀜 1순위 `□`·2순위 `ㅇ` 규칙 유지) **다음 페이지에서 그 페이지의 가용 높이를 기준으로 다시 계산**한다. 페이지 높이 모델(`_calc_blocks_height_on_page`)도 1칸 틀을 남은 높이에 맞춰 유연하게 계산하며(뒤따르는 블록 높이는 예약), 본문·참고자료 두 배치 루프(`render_blocks`)에 모두 적용된다.
   - **[v7.0.4] 1칸 사진 축소 70% 미만 → 2칸 2장 전환(실무 규칙):** 본문·참고자료 하단에 1칸 사진(`cols: 1`)을 붙일 때 페이지 남은 높이가 부족해 사진이 **원래 폭(48,800 × 0.955 = 46,604 HWPUNIT)의 70% 미만**(`pic_w / base_pic_w < 0.70`, `PHOTO_SINGLE_SHRINK_WARN_RATIO = 0.70`)으로 축소되는 경우에는 **사진 전용 페이지로 넘기지 말고 `photo_grid cols=2`(2개용 사진틀)에 사진 2장을 나란히 배치해 채운다.** 2칸 틀은 각 사진이 셀의 94~97%를 채우고 두 사진 크기가 같아, 큰 사진 1장이 작게 축소되는 것보다 가독성이 높고 페이지 여백도 줄어든다. 엔진 `--verify`는 1칸 사진의 축소율이 70% 미만이면 `single_photo_shrink_warnings`(경고성 지표 — `all_v70_rules_ok`·종료코드에는 영향 없음)로 알려 주므로, 경고가 나오면 스펙을 `cols: 2` + 사진 2장으로 고쳐 다시 생성한다.
   - 사진의 종횡비에 따라 사진이 들어가는 셀의 **상하 크기를 자동 조정**한다. (`photo_grid_ok` 검증 — **1칸은** `max(w_ratio, h_ratio)` 94~97% + `min(w_ratio, h_ratio)` ≤ 97% + 셀 폭 48,800 유지 + 원본 종횡비 보존(orgSz 대비 ±1%) + 행 수 2를 검증하고, **2·3칸은** 가로·세로 모두 94~97% + 동일 크기를 검증한다.)
23. **[v6.9 신규] `ㅇ`(h2) 레벨 바로 위에 표나 사진틀이 있는 경우 2pt 띄움:**
   - `ㅇ` 소제목 바로 위에 표(`table`) 또는 사진틀(`photo_grid`)이 배치된 경우, 표·사진틀 호스트 문단의 문단 아래 여백(`tbl_host_h2`, `next=2pt`)으로 **2pt(200 HWPUNIT)** 간격을 확보해 `ㅇ` 소제목이 표·사진틀 바닥에 붙지 않도록 한다. (`h2_after_table_spacing_ok` 검증)
24. **[v7.0.2 신규] `ㅇ`(h2)·`－`(body) 레벨이 1줄로 렌더될 경우 가로 채움률 85% 이상 — 채우는 방법은 '글을 더 써서(내용 보강)':**
   - 최상위 문단 중 `ㅇ`(h2)·`－`(body)이면서 실제 렌더 줄 수가 **1줄인 문단**(본문·참고자료 포함)의 가로 채움률(엔진 글자 폭 산정 ÷ 문단 첫 줄 가용 폭 `48,800 HWPUNIT` × 100)이 **`85.0%` 이상**이어야 한다(`BULLET_SINGLE_LINE_MIN_FILL_PCT = 85.0`). 2줄 이상 문단·표 셀·제목/요약 박스·`※`(note)·`□`(h1)는 대상에서 제외한다. (`single_line_bullet_fill_ok`, `single_line_bullet_fill_pct`, `single_line_bullet_fill_violations`)
   - **채우는 방법은 오직 '글을 더 써서(내용 보강)'** — 구체적 사실·수치·기간·대상·근거·기대효과를 덧붙여 1줄 85% 이상으로 작성한다. 1줄로 85%를 채울 내용이 없으면 2줄 문단으로 작성한다(2째 줄 자투리 금지 규칙 10 적용).
   - **금지(우회 수단):** 통과를 위해 **장평(`BODY_RATIO`·`table_ratio`)·자간(`BODY_SPACING`)·글자 크기(폰트 크기)를 조정**하거나 **공백·특수문자·무의미한 말을 덧붙여 칸을 채우는 행위**는 절대 금지한다. (본문 계층 장평 96%·자간 -4%는 고정이며 `body_ratio_spacing_ok`로 검증한다.)
   - 위반 시 안내 문구: **`내용을 보강해(장평·자간·글자 크기 조정 금지) 1줄 85% 이상으로 작성`**
25. **[v7.0.2 신규] `ㅇ`(h2) 레벨은 계량화·구체화된 표현 사용:**
   - 모든 `ㅇ`(h2) 문단에는 **숫자(연도 `YYYY`, 날짜 `MM.DD`, 기간 `N분기`·`N월`·`N일`·`N주`, 금액·건수)**, **비율(`%`)**, **범위(`~`)**, **증감·비교 기호(`▲`·`▼`·`△`·`±`)** 등 구체적 수치 토큰이 최소 1개 이상 있어야 한다. `다각적 검토`, `지속 추진`, `적극 대응`처럼 추상적·모호한 표현만으로 쓰지 않는다. (`h2_quantified_ok`, `h2_quantified_ratio`, `h2_quantified_violations`)
   - 자동검사(정규식 `H2_QUANT_TOKEN_RE`)는 **수치 토큰 누락**을 잡아낸다. 수치가 실제로 의미 있는 대상·기간을 가리키는지, 표현이 충분히 구체적인지의 **품질**은 AI·작성자가 최종 확인한다.
   - 위반 시 안내 문구: `ㅇ 레벨은 숫자·비율(%)·기간·금액·목표·건수 등 계량 수치를 넣어 구체적으로 작성`
26. **[v7.0.2 신규·v7.0.5 갱신] 자체검증 확장(`all_v70_rules_ok`):**
   - `all_v70_rules_ok = all_v692_rules_ok and single_line_bullet_fill_ok and h2_quantified_ok and line_limit_ok and literal_markup_ok and mid_token_split_ok and paragraph_order_ok and table_cell_keep_word_ok`. `line_limit_ok`는 줄 수 초과(`line_limit_violations`) 0건과 2줄 문단 2째 줄 채움률 90% 초과(`hangul_3line_risk_violations`, v7.0.2) 0건을 함께 봅니다. 기존 `all_v692_rules_ok` 이하의 모든 키는 그대로 유지한다(하위 호환). v7.0.4의 `single_photo_shrink_warnings`는 **경고성 지표**로 이 통합 판정(`all_v70_rules_ok`)·종료코드에 포함하지 않는다. **v7.0.5의 `literal_markup_ok`·`mid_token_split_ok`·`paragraph_order_ok`·`table_cell_keep_word_ok`는 모두 차단 항목**입니다.
   - `python3 hwpx_report_generator.py --verify 결과.hwpx`는 `all_v70_rules_ok`가 False면 종료코드 3으로 끝난다. **종료코드 `0`을 확인하기 전에는 결과를 제출하지 않는다.**
27. **[v7.0.5 신규] `※` 참고 주석의 `**굵게**` 지원 및 리터럴 `**` 마크업 잔여 금지:**
   - `※`(note) 레벨에서도 `**…**`로 감싼 구간을 **노트 굵게 전용 charPr(`id=43`, 한컴돋움 13pt 굵게, 장평 96%·자간 -4%)**로 변환한다(굵게 안의 괄호는 한컴돋움 12pt 85% 굵게 `cid=27`). 예: `※ **핵심 지표 91.6%** 달성(잠정)`.
   - 굵게를 지원하지 않는 `□`(h1)·`ㅇ`(h2)·표 셀·제목·요약·일자·작성자·참고자료 제목에서는 **짝이 맞는 `**…**` 표식만 제거**해 글자만 표시하고, 표식 자체를 남기지 않는다. 짝이 맞지 않는 홀수 `**`는 그대로 남아 검증에서 걸린다.
   - `--verify`는 본문·표·주석·`PrvText.txt`·`content.hpf`에 리터럴 `**`가 남아 있으면 **`literal_markup_violations`**(차단 — `all_v70_rules_ok` False, 종료코드 3)로 검출한다. 위반 시 안내: `리터럴 ** 마크업이 남음 — 굵게는 **…** 짝을 맞춰 쓰고(본문·※ 주석만 지원), □·ㅇ·표 셀에서는 ** 표식을 제거`
28. **[v7.0.5 신규] 표 셀 단어 유지(`KEEP_WORD`) — 수치·단위·약어·어절 토큰 중간 절단 금지:**
   - 표 셀 문단의 `paraPr`는 `breakLatinWord="KEEP_WORD"` · **`breakNonLatinWord="KEEP_WORD"`**로 생성한다(템플릿 21·22, 동적 30~34, 2줄 셀 좌측 정렬 문단 모두). `BREAK_WORD`에서는 `482명`이 `48/2명`, `ROI`가 `RO/I`, `91.6%`가 `9/1.6%`, `3,214명`이 `3,2/14명`, `점검일`이 `점/검일`처럼 토큰이 줄 끝에서 중간 절단됐다.
   - 엔진의 셀 줄바꿈 추정과 `lineseg`는 공백 기준 토큰(어절·수치·약어)을 통째로 다음 줄로 넘기는 **word-wrap**(`_estimate_runs_words_lines`, `_make_para_from_runs(..., keep_word=True)`)으로 계산한다. 한 줄보다 긴 토큰만 불가피하게 글자 단위로 분할한다.
   - `--verify`는 표 셀 `lineseg`의 줄 경계(`textpos`)가 공백이 아닌 지점(토큰 내부)에서 끊겼고, **끊긴 토큰이 다음 줄 가용 폭 안에 통째로 들어갈 수 있으면** `mid_token_split_violations`(차단, `token`·`token_kind`=`number_unit|hangul_word|latin_word|symbol`·`token_width_hu`·`line_avail_hu`·`advice`)로 검출한다. `482명`·`3,214명`·`27개`·`91.6%`·`8,350㎡`·`ROI`·`p.42`·한글 어절 모두 대상이다. 표 셀 paraPr가 `KEEP_WORD`인지도 `table_cell_keep_word_ok`로 검증한다.
   - 위반 시 안내: `표 셀의 수치·단위·약어·어절 토큰이 줄 끝에서 중간 절단됨 — 셀 paraPr breakNonLatinWord=KEEP_WORD 확인, 열 폭 확대·문구 축약으로 토큰을 끊지 않고 한 줄(또는 통째로 다음 줄)에 유지`
29. **[v7.0.5 신규] 문단 자식 요소 순서(OWPML) — 작성자 문단 `run → linesegarray` 정상화:**
   - 제목 표 작성자 문단(`paraPrIDRef="23"`, `charPrIDRef="11"`)의 자식 순서를 OWPML 스키마대로 **`run → linesegarray`**로 생성한다(v7.0.4까지는 지운 `run` 뒤에 새 `run`을 append해 `linesegarray → run` 순서가 됐다).
   - `--verify`는 모든 문단에서 `linesegarray` 뒤에 다른 자식이 오면 **`paragraph_order_violations`**(차단)로 검출한다.

---

## 2. AI 실행 방법 (단일 파일 부트스트랩)

```python
import re, base64, json

md = open("SKILL_hwpx_report_v7.0.5.md", encoding="utf-8").read()
py_code = re.search(r"<!-- EMBED_PY_START -->\n```python\n(.*?)\n```\n<!-- EMBED_PY_END -->", md, re.S).group(1)
tpl_b64 = re.search(r"<!-- EMBED_TPL_START -->\n```text\n(.*?)\n```\n<!-- EMBED_TPL_END -->", md, re.S).group(1)

open("hwpx_report_generator.py", "w", encoding="utf-8").write(py_code)
open("일반보고서 양식.hwpx", "wb").write(base64.b64decode("".join(tpl_b64.split())))

import hwpx_report_generator as gen
res = gen.build_report_hwpx(spec, "일반보고서 양식.hwpx", "결과보고서.hwpx")
print(json.dumps(res, ensure_ascii=False, indent=2))
```

---

## 3. 입력 JSON 명세(`spec`) 스키마 (v7.0.5)

```json
{
  "title": "보고서 제목 (1줄 자동 맞춤)",
  "date": "26.12.16.(수)",
  "author": "OO처장:OOO☎0000-0000 OO팀장:OOO☎0000 담당:OOO☎0000",
  "summary": "상단 하늘색 요약 박스 핵심 내용 (최대 2줄, 약 55~62자 이내 간결 작성)",
  "h1_gap_pt": 8,
  "table_ratio": 80,
  "max_pages": 3,
  "blocks": [
    { "type": "h1", "text": "대제목 (□ 자동 부여, 1줄 이내 · 첫 토큰 숫자/로마자 금지)" },
    { "type": "h2", "text": "소제목 (ㅇ 자동 부여, 2줄 이내 · 1줄이면 가로 채움률 85% 이상 + 숫자·비율 등 계량 수치 포함)" },
    { "type": "body", "text": "본문 내용 (**중요어** 굵게 강조, 2줄 이내 · 1줄이면 가로 채움률 85% 이상 — 글을 더 써서 채움, 장평·자간·크기 조정 금지)" },
    { "type": "note", "text": "주석 내용 (※ 자동 부여, 2줄 이내 · **중요어** 굵게 가능)" },
    {
      "type": "table",
      "headers": ["구분", "예산안", "최종안", "비고"],
      "widths": [18800, 9000, 9000, 12000],
      "font_size_pt": 12.0,
      "rows": [
        ["계", "0", "34,955", "단위: 백만원"]
      ]
    },
    {
      "type": "photo_grid",
      "cols": 1,
      "items": [
        { "path": "photo_single.png", "caption": "현장 전경(1칸 단독 틀)" }
      ]
    },
    {
      "type": "photo_grid",
      "cols": 2,
      "items": [
        { "path": "photo1.png", "caption": "현장 점검 모습" },
        { "path": "photo2.jpg", "caption": "장비 시연 장면" }
      ]
    }
  ],
  "reference": {
    "title": "간결한 1줄 참고자료 제목 (부기 괄호는 한컴돋움 15pt)",
    "h1_gap_pt": 4,
    "compact_banner": false,
    "blocks": [
      { "type": "h1", "text": "참고 표 제목", "page_break": "1" },
      { "type": "table", "headers": ["구분", "내용"], "widths": [9000, 39800], "compact": true, "font_size_pt": 10.0, "rows": [["…", "…"]] }
    ]
  }
}
```

### 3-1. v7.0.5 스펙 작성 체크리스트 (표·문단·쪽바뀜·개조식·ㅇ·－ 채움률·계량화·마크업·토큰)

- **제출 전 필수 게이트 (v7.0.5):** 빌드 뒤 `python3 hwpx_report_generator.py --verify 결과.hwpx`의 **종료코드가 `0`**인지 반드시 확인한다(`all_v70_rules_ok=true`, 페이지 채움 90~96%·목표 94%, 자투리 줄 0, 리터럴 `**` 마크업 잔여 0, 토큰 중간 절단 0). **종료코드 0을 확인하기 전에는 결과를 제출하지 않는다.** 0이 아니면 명세를 고쳐 다시 생성·재검증하며 **최대 5회**까지 반복한다.
- **`※` 주석 굵게·마크업 (v7.0.5):** `※` 주석에서도 `**…**` 굵게를 쓸 수 있다. `**`는 반드시 짝을 맞추고, 굵게를 지원하지 않는 `□`·`ㅇ`·표 셀·제목·요약·작성자에는 `**`를 쓰지 않는다(짝이 맞으면 표식만 제거되고, 홀수 `**`는 `literal_markup_violations`로 실패).
- **표 셀 토큰 유지 (v7.0.5):** 표 셀 문단은 `KEEP_WORD`로 생성되며, `482명`·`3,214명`·`27개`·`91.6%`·`8,350㎡`·`ROI`·`p.42`·한글 어절이 줄 끝에서 중간 절단되면 `mid_token_split_violations`로 실패한다. 혼합 문장 셀은 문구를 줄여 1줄로 만들거나, 2줄이면 토큰을 통째로 2째 줄로 넘긴다(2째 줄 자투리 금지 규칙은 그대로).
- **표 글자 크기:** 참고자료 `compact: true` 표는 `font_size_pt: 10.0` 고정(8.0·9.0 금지 — 엔진이 10pt로 보정). 본문 표는 기본 `12.0`, 열이 많은 통계표(10열 등)는 `10.0`. 장평은 `table_ratio`/전역 `_TBL_RATIO` 80~90(기본 80) 안에서만 동작.
- **열 폭 합계 48,800 HWPUNIT** 기준으로 배분한다. 셀 안쪽 폭 ≈ `열 폭 - 320(compact 10pt) or -1,100(본문 12pt)`. 10pt 한글 1자≈816, 12pt≈979, 영숫자≈440~540.
- **셀 1줄/2줄 판정:** 한 줄에 들어가면 그대로. 2줄이면 엔진이 자동으로 **왼쪽 정렬 + 불릿(`· ` 또는 기존 기호) + 내어쓰기**를 적용하므로 스펙에서는 문구만 맞춘다. **2째 줄이 7자 이하·5cm 이하가 되지 않도록** 문구를 줄여 1줄로 만들거나, 2줄이면 2째 줄이 충분히 길게(10pt 18자+, 12pt 12자+) 만든다. 3줄 이상은 금지 — 행 분할(항목별 1행)·문구 축약·열 폭 재배분으로 해결.
- **숫자 셀:** 금액·증감률·연도·건수·비율 셀이 2줄로 꺾이면 안 된다. 열 폭을 늘리거나 문구를 줄이고, 엔진이 그 셀만 자간을 -4→-10까지 자동 축소한다.
- **제목·문단 첫 토큰:** `h1/h2/body` 텍스트를 `Ⅰ.`·`1.`·`①` 등으로 시작하지 않는다(엔진이 자동 제거하지만 스펙은 처음부터 번호 없이). 날짜(`25일`, `11.25.(수)`), 연도(`2026년`, `’26년`)는 그대로 허용.
- **사진 1장 단독 틀 `photo_grid cols=1` (v7.0.3):** 사진 1장은 `{"type": "photo_grid", "cols": 1, "items": [{"path": "...", "caption": "..."}]}`(1장이면 `cols` 생략 가능)로 넣는다. 본문 폭 48,800을 꽉 채우고 세로는 **원본 사진 비율**로 정해지며, 페이지에 남은 높이가 부족하면 **비율을 유지한 채 자동 축소**되고, 최소 높이(7,000 HWPUNIT≈24.7mm) 미만이면 **다음 쪽으로 넘겨** 그 쪽 가용 높이로 다시 계산한다. 2·3칸은 종전과 동일(셀 94~97% 채움·동일 크기).
- **1칸 사진이 70% 미만으로 축소되면 2칸 2장 전환 (v7.0.4):** 본문·참고자료 하단 잔여 높이가 부족해 1칸 사진(`cols: 1`)이 원래 폭(46,604 HWPUNIT)의 **70% 미만**으로 축소되는 경우에는(예: 3:4 세로 사진 42,452×56,603 → 25,119×33,492) **사진 전용 페이지로 넘기지 말고 `{"type": "photo_grid", "cols": 2, "items": [사진 2장]}`로 바꿔 2장을 나란히 배치해 채운다.** `--verify` 결과의 `single_photo_shrink_warnings`가 1건 이상이면(경고성 지표·통과에는 영향 없음) 스펙을 `cols: 2`·사진 2장으로 수정해 다시 생성한다. 2장 모두 같은 비율·비슷한 크기의 사진을 쓴다(2칸은 두 사진 크기를 같게 통일).
- **참고자료 다쪽(page_break 2쪽 이상) 채움 (v7.0.2):** 참고자료를 `page_break`로 2쪽 이상으로 나눌 때는 **쪽별로 90~96%**를 채운다. 엔진이 참고자료 페이지별 높이를 기록해 `ref_pages`·`ref_page_fills`·`ref_page_count`로 검증한다(`ref_fill_ok`).
- **참고자료 쪽 나눔:** 10pt 표가 커져 한 쪽에 안 들어가면 참고자료 블록을 나눠 `"page_break": "1"`을 넣는다(쪽 경계에서 표가 잘리지 않게). 본문도 마찬가지로 `page_break`로 쪽을 배분하며, 중간 페이지 채움 93~94.8%·페이지 간 줄간격 편차 ≤20%p를 지킨다.
- **쪽바뀜(필수):** `page_break: "1"`은 **`h1`(□)에만 우선 기재**하고, 한 `□` 단위가 한 쪽을 넘을 때만 `h2`(○)에 기재한다. `body`(－)·`note`·`table`에 기재해도 엔진이 직전 `□`(없으면 `○`)로 자동 이동하지만, 스펙 단계에서 `□` 시작 페이지로 분량을 맞춘다. 중간 페이지 채움 94%(93.0~94.8%)·줄간격 190~230%(페이지 간 편차 ≤20%p)를 지킨다.
- **개조식 간결화:** 모든 `h1/h2/body/note`는 명사형 종결의 개조식으로 쓴다(`～한다`/`～했다`/`～이다`/`～밝혔다` 등 서술형 금지). 엔진이 자동 변환하지만 스펙은 처음부터 개조식으로 작성해 `concise_style_violations` 0건을 만든다.
- **표 바로 뒤 `□` 간격:** 표 바로 뒤 `□` 위 5~13pt(+표 아래 0~2pt)는 엔진이 표 호스트 문단 `next`로 자동 적용하므로 스펙에서 별도 빈 줄을 넣지 않는다. 1쪽 첫 `□` 위 5~13pt도 엔진이 요약 문단 `next`로 자동 적용한다.
- **ㅇ·－ 1줄 가로 채움률 85% 이상 (v7.0.2):** `ㅇ`(h2)·`－`(body)이 1줄로 렌더되면 가로 채움률이 `85.0%` 이상(가용 폭 48,800 HWPUNIT 중 41,480 이상)이어야 한다. **채우는 방법은 '글을 더 써서(내용 보강)'뿐** — 구체적 수치·기간·대상·근거·기대효과를 덧붙인다. **장평·자간·글자 크기 조정, 공백 채우기는 금지**(`body_ratio_spacing_ok` 위반). 1줄로 85%를 못 채우면 2줄 문단으로 쓴다(2째 줄 자투리 금지).
- **ㅇ 계량화·구체화 (v7.0.2):** 모든 `ㅇ`(h2) 문단에 숫자·비율(`%`)·기간(`’26년`·`4분기`·`12월`·`25일`·`2주`)·금액(`120억원`)·건수(`96건`)·범위(`4.00~4.25%`)·증감(`▲`·`+12건`) 중 1개 이상 포함. 추상어만 있는 `ㅇ` 금지.
- **사전점검(제출 전 필수):** 빌드 후 `python3 hwpx_report_generator.py --verify 결과.hwpx`로 `page_break_at_body_violations=0`, `h1_after_table_spacing_ok=true`, `h1_gap_range_ok=true`, `fill_94_ok=true`, `all_pages_fill_ok=true`, `line_spacing_rule_ok=true`, `concise_style_violations=0`, `single_line_bullet_fill_ok=true`, `h2_quantified_ok=true`, `literal_markup_violations=0`, `mid_token_split_violations=0`, `table_cell_keep_word_ok=true`, `paragraph_order_ok=true`, `all_v70_rules_ok=true`(종료코드 0)를 확인한다. **종료코드 0 전에는 제출하지 않으며, 미통과 시 최대 5회 수정·재실행한다.**
- 스키마 필드는 v6.5와 100% 호환되며(추가 필드 없음), `compact` 표에 `font_size_pt < 10`을 써도 엔진이 10pt로 올려 규칙을 지킨다.

---

## 4. 내장 파이썬 생성 엔진 (`hwpx_report_generator.py` v7.0.5)

<!-- EMBED_PY_START -->
```python
#!/usr/bin/env python3
"""
HWPX 통합 문서 생성·자체검증 엔진 v7.0.5 (일반보고서 REPORT + 참고자료·예답 YEDAP)
- v7.0.5 핵심 변경 (v7.0.4 전부 유지 +):
  P. [※ 참고 주석 `**굵게**` 지원 + 잔여 마크업 검사] _build_note_runs가 `**…**`를 노트 굵게 전용 charPr(id=43,
     한컴돋움 13pt 굵게)로 변환한다. 굵게를 지원하지 않는 레벨(□·ㅇ·표 셀)은 짝 맞는 `**…**` 표식만 제거해
     리터럴 `**`가 남지 않게 하고, verify_hwpx_file이 본문·표·주석·PrvText·content.hpf에 리터럴 `**`가 남으면
     literal_markup_violations(차단 — all_v70_rules_ok·종료코드)로 잡는다.
  Q. [표 셀 KEEP_WORD + 토큰 중간 절단 검출] 표 셀 문단 paraPr(템플릿 21·22, 동적 30~34, 2줄 셀 좌측 문단)의
     breakNonLatinWord를 BREAK_WORD → KEEP_WORD로 변경해 `48/2명`·`RO/I` 같은 토큰 중간 절단을 막는다.
     셀 줄바꿈 추정·lineseg를 공백 토큰(어절·수치·약어) 단위 word-wrap(_estimate_runs_words_lines)으로 맞추고,
     verify_hwpx_file은 lineseg 경계가 토큰 중간(482명·3,214명·27개·91.6%·8,350㎡·ROI·p.42·한글 어절)을 끊으면
     mid_token_split_violations(차단)로 잡는다. table_cell_keep_word_ok로 셀 paraPr 설정도 검증.
  R. [작성자 문단 XML 자식 순서] 제목 표 작성자 문단의 자식 순서를 OWPML 스키마대로 run → linesegarray로 정상화.
     verify_hwpx_file은 linesegarray 뒤에 다른 자식이 오면 paragraph_order_violations(차단)로 잡는다.
  S. [문서·메타 정합성] 엔진 docstring·argparse 버전 표기 v7.0.5, content.hpf lastsaveby v7.0.5.
- v7.0.4 핵심 변경 (v7.0.3 전부 유지 +):
  N. [1칸 사진 축소 경고 → 2칸 2장 전환 권장] 1칸 사진(photo_grid cols=1)이 페이지 잔여 높이 맞춤으로
     원래 폭(48,800×0.955=46,604 HWPUNIT)의 70% 미만(pic_w/base_pic_w < 0.70, PHOTO_SINGLE_SHRINK_WARN_RATIO)으로
     축소되면 verify_hwpx_file이 single_photo_shrink_warnings(경고성 지표 — all_v70_rules_ok·종료코드에는 영향 없음)로 알려준다.
     사진 전용 페이지로 넘기지 말고 photo_grid cols=2(2개용 사진틀)로 사진 2장을 배치해 채우도록 안내(advice).
     레이아웃 dict에 base_pic_w·shrink_ratio 추가(기존 키·동작·1칸 페이지 넘김 방지는 그대로 유지).
  O. [문서·메타 정합성] 엔진 docstring·argparse 버전 표기 v7.0.4, content.hpf lastsaveby v7.0.4.
- v7.0.3 핵심 변경 (v7.0.2 전부 유지 +):
  J. [사진 1장 단독 틀(photo_grid cols=1)] 사진 1장을 페이지 본문 폭(48,800 HWPUNIT) 꽉 채우는 1칸 단독 틀로 배치.
     폭은 채우고(pic_w = width*fill_ratio) 세로 높이는 원본 이미지 종횡비(ph/pw)에 비례해 결정(pic_h = pic_w*aspect).
     외곽 0.12mm 실선(bf 23)·내부선 없음, 사진 행 1칸 + <사진설명> 행 1칸(HY중고딕 12pt 굵게, 가운데 정렬).
     cols 생략 시 items 수로 자동 결정(1장→1칸, 3장 이상→3칸, 2장→2칸). cols는 1·2·3만 허용.
  K. [페이지 넘김 방지] 배치 시 현재 페이지의 남은 가용 높이를 계산해 _compute_photo_grid_layout(..., max_total_h=...)로 전달.
     photo_row_h+cap_row_h가 남은 높이를 넘으면 원본 종횡비를 유지한 채 pic_w·pic_h를 함께 축소(틀 폭 cellSz width=48,800 유지,
     사진만 가운데 정렬로 축소). 남은 높이가 너무 작아 사진 높이가 최소 임계치(PHOTO_SINGLE_MIN_PIC_H=7000 HWPUNIT≈24.7mm)
     미만이 되면 직전 □(없으면 ㅇ) 제목에 page_break="1"을 넘겨 다음 페이지에서 그 페이지 가용 높이 기준으로 다시 계산.
     페이지 높이 모델(_calc_blocks_height_on_page)도 1칸 단독 틀을 남은 높이에 맞춰 유연하게 계산해 쪽 넘침을 원천 차단.
  L. [검증 photo_grid_ok 확장] colCnt 1·2·3 허용. cols==1은 max(w_ratio,h_ratio) 94~97% + min(w_ratio,h_ratio) ≤ 97%
     (세로 맞춤 축소로 폭이 좁아져도 가운데 정렬 허용) + 셀 폭 48,800 유지 + 원본 종횡비 보존(orgSz 대비 ±1%) +
     treatAsChar=1·가운데 정렬·<캡션> 1줄·BinData 존재 + h2_after_table_spacing_ok(사진틀 뒤 ㅇ 2pt). cols 2·3은 기존대로 w·h 94~97%.
  M. [문서·메타 정합성] 엔진 docstring·argparse 버전 표기 v7.0.3, content.hpf lastsaveby v7.0.3.
- v7.0.2 핵심 변경 (v7.0.1 전부 유지 +):
  H. [참고자료 다쪽(2쪽 이상) 페이지별 채움 검증] 참고자료가 page_break로 2쪽 이상으로 나뉜 경우
     기존에는 모든 참고자료 페이지 높이를 합산해 1쪽 상한(96%)과 비교해 2쪽 참고자료는 무조건
     ref_fill_ok=False가 되던 문제를 수정 — 참고자료 페이지별 높이(ref_page_h)를 누적하고
     쪽바뀜(pageBreak=1)이 나올 때마다 ref_pages_metrics에 기록해 페이지별 90~96%를 검증한다.
     반환 키: ref_pages(페이지별 used_hwpunit·fill_percent), ref_page_fills, ref_page_count.
     (reference_metrics.fill_percent는 기존 호환을 위해 합산값 유지, page_count·page_fills 추가)
  I. [문서·메타 정합성] 엔진 docstring·argparse 버전 표기 v7.0.2, content.hpf lastsaveby v7.0.2.
- v7.0 핵심 변경 (v6.9.2 전부 유지 +):
  E. [ㅇ·－ 1줄 가로 채움률 85% 이상] ㅇ(h2)·－(body) 문단이 1줄로 렌더되는 경우 가로 채움률을
     엔진의 글자 폭 산정(_char_width_for_run: 글꼴·크기·장평·자간·내어쓰기 반영)과
     문단 가용 폭(48,800 HWPUNIT)으로 측정해 85% 미만이면 single_line_bullet_fill_violations로 검증
     (single_line_bullet_fill_ok, single_line_bullet_fill_pct).
     ※ 채우는 방법은 '글을 더 써서(내용 보강)'뿐 — 장평(ratio)·자간(spacing)·글자 크기 조정과 공백 채우기는 금지.
  F. [ㅇ(h2) 계량화·구체화] 모든 ㅇ 문단에 숫자·비율(%)·기간(연도/월/일/분기/주)·금액·건수·범위·증감 등
     구체적 수치 토큰이 있는지 검사(h2_quantified_violations, h2_quantified_ratio, h2_quantified_ok).
     자동 검사는 '수치 누락'을 잡아내며, 표현의 구체성 품질은 AI·작성자가 최종 확인.
  G. [통합 검증] all_v70_rules_ok = all_v692_rules_ok + single_line_bullet_fill_ok + h2_quantified_ok
     (--verify 종료코드 기준). all_v692_rules_ok 이하 기존 키는 그대로 유지(하위 호환).
- v6.7 핵심 변경 (v6.6 전부 유지 +):
  A. [표 바로 뒤 □ 위 간격 보장] 표 호스트 문단의 '문단 아래(next)'에 표 아래 0~2pt + □ 위 5~13pt를 실고,
     lineseg vertpos 누적에 paraPr prev/next 간격을 반영해 — 한글·HWPX 뷰어 모두에서 표 바로 뒤 □가
     실제로 5~13pt(+표 아래 0~2pt) 띄워지도록 보장(1쪽 첫 □도 요약 박스 문단 next로 동일 보장).
  B. [쪽바뀜 1순위 □·2순위 ○, － 금지] 강제/자동 쪽나눔을 □(h1)·○(h2) 시작 경계에서만 허용하고
     body(－)에 붙은 page_break는 직전 □로 이동(없으면 직전 ○). － 레벨 중간 분할 0건 →
     page_break_at_body_violations 검증.
  C. [개조식 간결화] 서술형 종결(～한다/～했다/～이다/～있다/～밝혔다 등)을 개조식 명사형으로 자동 변환하고
     concise_style_violations로 검증. □ 기준 페이지 분할 우선(h1_clean 우선, ○ 분할은 불가피할 때만).
  D. [검증 추가] h1_gap_range_ok(5~13pt, 첫 □ 포함), h1_after_table_spacing_ok(5~15pt), fill_94_ok,
     line_spacing_rule_ok(190~230%, 편차 ≤20%p), page_start_levels.
- v6.6 핵심 변경:
  0. [열림 오류 원인 수정] 표 셀 값이 빈 리스트([])이거나 공백뿐이면 <hp:subList>에 <hp:p>가 하나도 없는
     셀(미완성 OWPML)이 만들어져 한글/모바일 뷰어가 문서를 열지 못하던 문제를 수정 — 모든 셀은 문단 1개 이상 보장.
  1. [레벨 첫머리 숫자/로마자 병기 금지] □·ㅇ·－ 바로 뒤 첫 토큰의 Ⅰ~Ⅹ·1.·1)·① 등 표지 제거(본문 중간 숫자·날짜는 유지).
  2. [자투리 줄 금지] 2·3번째(마지막) 줄이 공백 포함 7자 이하이거나 폭 5cm(14,173 HWPUNIT) 이하이면 자동 간결화·검증.
  3. [표 글자 크기·장평 하한] 표 셀 글자 10~12pt(1000~1200 HWPUNIT), 장평 80~90% 범위 강제.
  4. [셀 2줄 서식] 2줄이 되는 셀은 좌측 정렬 + 불릿(· ) 자동 부여 + 내어쓰기(intent 음수)로 2째 줄을 불릿 다음 글자 시작선에 정렬.
  5. [셀 3줄 금지] 모든 표 셀 최대 2줄 — 3줄 이상이면 위반으로 검증·보고.
  6. [숫자 셀 2줄 금지] 숫자 셀은 10~12pt·장평 80~90%에서 우선 조정 후 자간 -10까지 줄여 1줄 보장·검증.
  7. [호환·메타] 최상위 문단 lineseg vertpos 누적 기록(rhwp 등 외부 렌더러 호환), Preview/PrvText.txt·content.hpf 메타 갱신,
     순수함수 메모이제이션으로 빌드 성능 개선.
- v6.5 핵심 보완사항:
  1. [크래시 제거] n_pages==1 정상 수납 시 used_h/fill_pct 항상 반환 (KeyError: 'fill_pct' 제거)
  2. [강제 쪽나눔·오버플로우 해소] page_break='1'을 페이지 분할 시뮬레이션·자동 보정 전 단계에서 강제 경계로 존중
  3. [텍스트 파싱·품질 개선] 중첩 괄호 스택 파서(생성·검증 공통), 한글 받침 판별 조사 치환, 18자+ 괄호 비파괴 보존
  4. [레이아웃 정밀도·호환성] 긴 제목 2줄 허용(lineseg 동기화+경고), 혼합 수치 열 정렬 보강, 참고자료 제목 12pt 하한 완화, <hp:p id> 순차 고유 ID 발급
- v5 핵심 보완사항:
  0. [스마트 1줄 압축 당겨주기] 공백 페이지 해소나 목표 페이지 수(max_pages) 맞춤 시
     1~2줄 차이로 다음 항목을 못 당겨오는 경우, 2번째 줄이 짧은 본문 문장을 자동 간결화(1줄 압축)해
     여유 높이를 확보한 뒤 다음 항목을 깔끔하게 당겨옵니다.
- v4 누적 기능:
  1. [자체 실행·검증 및 공백 자동 당겨주기] HWPX 생성 직후 스스로 파일을 열어 XML(header/section0)을
     파싱·렌더링 검증하고, 과도한 페이지 공백(72% 미만)이나 넘침(91% 초과)이 발견되면
     줄간격 조정(190~220%) 및 불필요한 pageBreak 해제로 공백을 자동 당겨 재패키징합니다.
  2. [레벨별 줄 수 상한 강제 및 자동 간결화]
     - □(h1): 1줄 이내, ㅇ(h2) 및 －(body): 2줄 이내 자동 검증
     - 초과 시 간결화 규칙을 자동 적용하여 글자 수를 조정합니다.
  3. [괄호 서식 통일] 괄호 '(' ')' 포함 괄호 내 모든 글자를 한컴돋움 12pt, 장평 85%로 통일 적용합니다.
  4. [단위 붙여쓰기 자동 정규화] '100만 원' -> '100만원', '1.73조 원' -> '1.73조원', '150억 원' -> '150억원' 등
     화폐·수량 단위 띄어쓰기를 자동으로 붙여 표기합니다.
"""
import os, io, re, copy, json, zipfile, shutil, argparse
import datetime
from functools import lru_cache
import hashlib, base64
from xml.sax.saxutils import escape as _xml_escape
import xml.etree.ElementTree as ET

NAMESPACES = {
    'ha': 'http://www.hancom.co.kr/hwpml/2011/app',
    'hp': 'http://www.hancom.co.kr/hwpml/2011/paragraph',
    'hp10': 'http://www.hancom.co.kr/hwpml/2016/paragraph',
    'hs': 'http://www.hancom.co.kr/hwpml/2011/section',
    'hc': 'http://www.hancom.co.kr/hwpml/2011/core',
    'hh': 'http://www.hancom.co.kr/hwpml/2011/head',
    'hhs': 'http://www.hancom.co.kr/hwpml/2011/history',
    'hm': 'http://www.hancom.co.kr/hwpml/2011/master-page',
    'hpf': 'http://www.hancom.co.kr/schema/2011/hpf',
    'dc': 'http://purl.org/dc/elements/1.1/',
    'opf': 'http://www.idpf.org/2007/opf/',
    'ooxmlchart': 'http://www.hancom.co.kr/hwpml/2016/ooxmlchart',
    'hwpunitchar': 'http://www.hancom.co.kr/hwpml/2016/HwpUnitChar',
    'epub': 'http://www.idpf.org/2011/ops',
    'config': 'urn:oasis:names:tc:opendocument:xmlns:config:1.0'
}
for _pfx, _uri in NAMESPACES.items():
    ET.register_namespace(_pfx, _uri)

HP = f"{{{NAMESPACES['hp']}}}"
HH = f"{{{NAMESPACES['hh']}}}"

# A4 세로 편집용지 이론 가용 높이: 69,786 HWPUNIT
# 한글 렌더링 오차 감안 안전 가용 높이
PAGE_USABLE_H = 69786
PAGE1_TITLE_TBL_H = 9800
MIN_FILL_RATIO = 0.88
TARGET_MID_FILL = 0.94
MAX_SAFE_FILL = 0.948
LINE_SP_MIN = 190
LINE_SP_MAX = 230
LINE_SP_MAX_DIFF = 20
H1_GAP_MIN_PT = 5
H1_GAP_MAX_PT = 13
PRE_TBL_SP_MIN_1L = 160
PRE_TBL_SP_MIN_2L = 175
TBL_BOTTOM_GAP_MAX_PT = 2
DEFAULT_AUTHOR = "OO처장:OOO☎0000-0000 OO팀장:OOO☎0000 담당:OOO☎0000"
BODY_RATIO = 96           # 본문(□·ㅇ·－·※) 장평 96% 고정
BODY_SPACING = -4         # 본문(□·ㅇ·－·※) 자간 -4% 고정

# v6.6 표 셀 규칙 상수
CELL_FONT_MIN_HU = 1000   # 10pt 하한
CELL_FONT_MAX_HU = 1200   # 12pt 상한
CELL_RATIO_MIN = 80       # 장평 80% 하한
CELL_RATIO_MAX = 90       # 장평 90% 상한
CELL_SPACING_MIN = -10    # 자간 -10 하한 (숫자 셀 1줄용)
CELL_MAX_LINES = 2        # 셀 최대 2줄
SHORT_LINE_MAX_CHARS = 7  # 자투리 줄 글자 수 기준(공백 포함)
SHORT_LINE_MAX_WIDTH = 14173  # 5cm = 14,173 HWPUNIT

# v6.7 추가 규칙 상수
PAGE_BREAK_LEVELS = ("h1", "h2")          # 쪽바뀜 허용 레벨(1순위 □, 2순위 ○) — － 이하 금지
H1_AFTER_TABLE_GAP_MIN_PT = 5             # 표 아래 0~2pt를 뺀 □ 자체 간격 하한 5pt
H1_AFTER_TABLE_GAP_MAX_PT = H1_GAP_MAX_PT + TBL_BOTTOM_GAP_MAX_PT  # 13+2=15pt(표 아래 포함 총 간격)

# v6.9 추가 규칙 상수
MAX_BODY_PER_H2 = 3                       # ㅇ당 － 레벨 최대 3개 이내
REF_TITLE_MAIN_PT = 19                    # 참고자료 제목: HY중고딕 19pt
REF_TITLE_PAREN_PT = 15                   # 참고자료 제목 부기 괄호: 한컴돋움 15pt
REF_H1_GAP_MIN_PT = 3                     # 참고자료 □ 위 간격 하한 3pt (첫 □ 포함)
REF_H1_GAP_MAX_PT = 5                     # 참고자료 □ 위 간격 상한 5pt (첫 □ 포함)
REF_H1_GAP_DEFAULT_PT = 5                 # 참고자료 □ 위 기본 간격 5pt (2번째 이후 □)
REF_BANNER_TO_H1_GAP_PT = 10              # v6.9.2: 참고자료 배너 ↔ 첫 □ 간격 10pt
ALL_PAGE_FILL_MIN_PCT = 90.0              # v6.9.2: 전 페이지(1쪽·마지막·참고) 채움 하한 90%
ALL_PAGE_FILL_MAX_PCT = 96.0              # v6.9.2: 전 페이지 채움 상한 96%
REF_FILL_TARGET_PCT = 94.0                # v6.9.2: 참고자료 페이지 채움 목표 94% (내용 채우기 우선)
REF_FILL_MIN_PCT = 90.0                   # v6.9.2: 참고자료 페이지 채움 하한 90%
PHOTO_FILL_MIN = 0.94                     # 사진 셀 채움률 하한 94%
PHOTO_FILL_MAX = 0.97                     # 사진 셀 채움률 상한 97%
PHOTO_FILL_TARGET = 0.955                 # 사진 셀 채움률 목표 95.5%
PHOTO_CAPTION_H = 2407                    # 사진 캡션 행 높이 (사진삽입 서식.hwpx 기준)
# v7.0.3: 사진 1장 단독 틀(1칸) — 페이지 넘김 방지
PHOTO_SINGLE_MIN_PIC_H = 7000             # 1칸 단독 틀 페이지-맞춤 최소 사진 높이(HWPUNIT, 약 24.7mm) — 미만이면 다음 쪽으로 넘김
PHOTO_HOST_OVERHEAD_H = 280               # photo_grid 호스트 문단 lineseg vertsize 가산분(th+280) — 검증 점유 높이 보정
PHOTO_SINGLE_FIT_MARGIN = 200             # 페이지 맞춤 안전 여유(HWPUNIT)
PHOTO_SINGLE_PAGE_MAX_TOTAL_H = int(PAGE_USABLE_H * MAX_SAFE_FILL) - PHOTO_HOST_OVERHEAD_H - PHOTO_SINGLE_FIT_MARGIN  # 한 쪽에 들어가는 1칸 단독 틀 최대 total_h
PHOTO_SINGLE_MIN_TOTAL_H = int(PHOTO_SINGLE_MIN_PIC_H / PHOTO_FILL_TARGET) + PHOTO_CAPTION_H + 600  # 이 높이보다 남은 공간이 작으면 다음 쪽으로 넘김
# v7.0.4: 1칸 사진 축소 경고 — 기본 폭 대비 70% 미만으로 축소되면 2칸(2장) 전환 권장(경고성 지표, 검증 실패 아님)
PHOTO_SINGLE_SHRINK_WARN_RATIO = 0.70
PHOTO_SINGLE_SHRINK_ADVICE = ("1칸 사진이 남은 높이 부족으로 원래 폭의 70% 미만으로 축소됨 — 사진 전용 페이지로 넘기지 말고 "
                              "photo_grid cols=2(2개용 사진틀)로 사진 2장을 배치해 채우세요")
H2_AFTER_TABLE_GAP_PT = 2                 # 표·사진틀 바로 뒤 ㅇ(h2) 위 간격 2pt
# v7.0.5: 표 셀 KEEP_WORD — 토큰 중간 절단 검출·리터럴 마크업 잔여 검사 안내
MID_TOKEN_SPLIT_ADVICE = ("표 셀의 수치·단위·약어·어절 토큰이 줄 끝에서 중간 절단됨 — 셀 paraPr breakNonLatinWord="
                          "KEEP_WORD 확인, 열 폭 확대·문구 축약으로 토큰을 끊지 않고 한 줄(또는 통째로 다음 줄)에 유지")
LITERAL_MARKUP_ADVICE = ("리터럴 `**` 마크업이 남음 — 굵게는 `**…**` 짝을 맞춰 쓰고(본문·※ 주석만 지원), "
                         "□·ㅇ·표 셀에서는 `**` 표식을 제거")
PARAGRAPH_ORDER_ADVICE = "문단 자식 요소 순서가 OWPML 스키마와 다름 — linesegarray는 항상 run 뒤에 와야 함"

# v7.0 추가 규칙 상수
BULLET_SINGLE_LINE_MIN_FILL_PCT = 85.0    # ㅇ·－ 레벨 1줄 문단 가로 채움률 하한 85%
BULLET_LINE2_MAX_FILL_PCT = 90.0          # v7.0.1: ㅇ·－ 2줄 문단 2째 줄 안전 상한 90% (한글 3줄 밀림 원천 차단)
BULLET_LINE_USABLE_W = 48800              # ㅇ·－ 문단 첫 줄 가용 폭(HWPUNIT) — 렌더 가용 폭과 동일
# 85% 미만 안내 문구(고정): 반드시 '글을 더 써서(내용 보강)' — 장평·자간·글자 크기 조정 금지
BULLET_FILL_ADVICE = "내용을 보강해(장평·자간·글자 크기 조정 금지) 1줄 85% 이상으로 작성"
H2_QUANT_ADVICE = "ㅇ 레벨은 숫자·비율(%)·기간·금액·목표·건수 등 계량 수치를 넣어 구체적으로 작성"
# ㅇ(h2) 계량화·구체화 판별 토큰: 숫자(YYYY·MM.DD·분기/월/일/주·금액·건수·비율·범위 포함),
# 비율·증감·비교 기호(%, ▲▼△±). 기간 단위(N분기·N월·N일·N주)와 단위(원/억/조/만원/명/건/개/쪽/배/회/pt/mm/m/km)는
# 모두 숫자와 함께 쓰이므로 \d 로 함께 검출된다.
H2_QUANT_TOKEN_RE = re.compile(
    r'\d'                              # 숫자(연도·날짜·금액·건수·비율·기간)
    r'|[%％▲▼△±]'                      # 비율·증감·비교 기호
    r'|[~\u223c]\s*\d|\d\s*[~\u223c]'     # 범위(~)
)

# 표 글자 폭 산정에 쓰는 현재 장평(%). build_report_hwpx에서 설정
_TBL_RATIO = 80

# ---------------------------------------------------------
# 1. 단위 붙여쓰기 및 텍스트 간결화 유틸리티
# ---------------------------------------------------------
def _normalize_units(text: str) -> str:
    """만원, 억원, 조원, 천원, 만주 등 단위 앞 불필요한 공백 제거"""
    if not text:
        return text
    # 예: '100만 원' -> '100만원', '1.73조 원' -> '1.73조원', '150억 원대' -> '150억원대', '35만 주' -> '35만주'
    text = re.sub(r'(\d(?:[\d,\.~]*))\s*(천|만|억|조)\s*(원대|원|주|명|건|개|달러|엔|유로)', r'\1\2\3', text)
    # 단독 '만 원', '억 원', '조 원', '천 원' (앞에 숫자 없는 경우 포함)
    text = re.sub(r'(천|만|억|조)\s+(원대|원)', r'\1\2', text)
    # 숫자 바로 뒤 ' 원' -> '원'
    text = re.sub(r'(\d)\s+(원대|원|주|건|명|개)\b', r'\1\2', text)
    return text

def _normalize_spec_units(obj):
    if isinstance(obj, str):
        return _normalize_units(obj)
    elif isinstance(obj, list):
        return [_normalize_spec_units(x) for x in obj]
    elif isinstance(obj, dict):
        return {k: _normalize_spec_units(v) for k, v in obj.items()}
    return obj

@lru_cache(maxsize=200000)
def _char_width_for_run(ch: str, cid: str, ratio: int = None) -> int:
    """charPr ID별 실제 글자 가로 폭(HWPUNIT) 정밀 산정 (v6.6: 표 장평 반영, 표 10~12pt만 사용)"""
    r = (ratio if ratio is not None else _TBL_RATIO) / 100.0
    is_ascii = ord(ch) < 128
    # 괄호 전용 스타일: 한컴돋움 12pt 장평 85% (cid 26, 27)
    if cid in ("26", "27"):
        base = 1040  # 1200 * 0.85 * 1.02
    elif cid == "13":   # h1: HY견고딕 17pt 96%
        base = 1580
    elif cid == "14":   # h2: 한컴돋움 15pt 96%
        base = 1400
    elif cid == "23":  # v7.0.1: body 볼드(휴먼명조 14pt 굵게 96%) 실폭 보정
        base = 1350
    elif cid in ("16", "24", "25"):  # body: 휴먼명조/돋움 14pt 96%
        base = 1310
    elif cid in ("15", "43"):   # note: 한컴돋움 13pt 96% (43 = v7.0.5 노트 굵게)
        base = 1250 if cid == "43" else 1220
    elif cid in ("35", "36", "37", "38", "28", "29", "30", "31", "32", "33"):
        # 표 10pt (장평 80~90%) — v6.6부터 표 하한
        base = int(1000 * r * 1.02)
    else:               # 표 12pt (cid 20,21,22,39,40 등) 장평 80~90%
        base = int(1200 * r * 1.02)
    return int(base * 0.54) if is_ascii else base

@lru_cache(maxsize=200000)
def _estimate_runs_lines_cached(runs_key: tuple, avail_w: int, hanging_indent: int, ratio: int) -> tuple:
    """줄 단위 (시작 textpos, 끝 textpos, 줄 폭 HWPUNIT) 리스트를 반환 (캐시)."""
    lines = []
    cur_start = 0
    cur_w = 0
    cur_avail = avail_w
    pos = 0
    for cid, txt in runs_key:
        for ch in txt:
            w = _char_width_for_run(ch, str(cid), ratio)
            if cur_w + w > cur_avail and pos > cur_start:
                lines.append((cur_start, pos, cur_w))
                cur_start = pos
                cur_w = w
                cur_avail = max(10000, avail_w - hanging_indent)
            else:
                cur_w += w
            pos += 1
    lines.append((cur_start, pos, cur_w))
    return tuple(lines)

def _estimate_runs_lines(runs: list, avail_w: int, hanging_indent: int = 0) -> list:
    runs_key = tuple((str(cid), str(txt)) for cid, txt in runs)
    return list(_estimate_runs_lines_cached(runs_key, int(avail_w), int(hanging_indent), int(_TBL_RATIO)))

@lru_cache(maxsize=200000)
def _estimate_runs_words_lines_cached(runs_key: tuple, avail_w: int, hanging_indent: int, ratio: int) -> tuple:
    """v7.0.5: KEEP_WORD(단어 유지) 줄바꿈 추정 — 공백으로 나뉜 토큰(어절·수치·약어)을 통째로 다음 줄로 넘긴다.
    한 줄보다 긴 토큰만 불가피하게 글자 단위로 분할한다. 반환 형식은 _estimate_runs_lines_cached와 동일."""
    chars = []
    for cid, txt in runs_key:
        for ch in txt:
            chars.append((ch, _char_width_for_run(ch, str(cid), ratio)))
    n = len(chars)
    if n == 0:
        return ((0, 0, 0),)
    lines = []
    line_start = 0
    cur_w = 0
    cur_avail = avail_w
    i = 0
    while i < n:
        j = i
        while j < n and chars[j][0] == " ":
            j += 1
        tok_start = j
        while j < n and chars[j][0] != " ":
            j += 1
        tok_end = j
        seg_w = sum(w for _, w in chars[i:tok_end])
        if tok_end == tok_start or cur_w + seg_w <= cur_avail:
            cur_w += seg_w
            i = tok_end
            continue
        if cur_w > 0:
            lines.append((line_start, i, cur_w))
            line_start = i
            cur_avail = max(10000, avail_w - hanging_indent)
            cur_w = 0
            continue
        # 빈 줄에서도 토큰이 한 줄보다 길면 글자 단위로 불가피하게 분할
        k = i
        w = 0
        while k < tok_end and w + chars[k][1] <= cur_avail:
            w += chars[k][1]
            k += 1
        if k == i:
            k = i + 1
            w = chars[i][1]
        cur_w = w
        i = k
        if i < tok_end:
            lines.append((line_start, i, cur_w))
            line_start = i
            cur_avail = max(10000, avail_w - hanging_indent)
            cur_w = 0
    if line_start < n or not lines:
        lines.append((line_start, n, cur_w))
    return tuple(lines)

def _estimate_runs_words_lines(runs: list, avail_w: int, hanging_indent: int = 0) -> list:
    """v7.0.5: 표 셀(KEEP_WORD) 문단의 단어 유지 줄바꿈 추정"""
    runs_key = tuple((str(cid), str(txt)) for cid, txt in runs)
    return list(_estimate_runs_words_lines_cached(runs_key, int(avail_w), int(hanging_indent), int(_TBL_RATIO)))

def _estimate_runs_line_starts(runs: list, avail_w: int, hanging_indent: int = 0, keep_word: bool = False) -> list:
    """스타일(특히 괄호 12pt 장평 85%)을 반영한 정확한 줄바꿈 위치 추정 (keep_word=True면 KEEP_WORD 단어 유지)"""
    if keep_word:
        return [ln[0] for ln in _estimate_runs_words_lines(runs, avail_w, hanging_indent)]
    return [ln[0] for ln in _estimate_runs_lines(runs, avail_w, hanging_indent)]

def _short_tail_violation(runs: list, avail_w: int, hanging_indent: int = 0):
    """마지막 줄(2줄째 또는 3줄째)이 공백 포함 7자 이하이거나 폭 5cm(14,173 HWPUNIT) 이하이면 위반 정보 반환."""
    lines = _estimate_runs_lines(runs, avail_w, hanging_indent)
    if len(lines) < 2:
        return None
    s, e, w = lines[-1]
    chars = e - s
    if chars <= SHORT_LINE_MAX_CHARS or w <= SHORT_LINE_MAX_WIDTH:
        return {"line_no": len(lines), "chars": chars, "width_hu": w, "total_lines": len(lines)}
    return None

def _estimate_line_starts(text: str, avail_w: int, char_w: int, hanging_indent: int = 0) -> list:
    if not text:
        return [0]
    starts = [0]
    cur_w = 0
    cur_avail = avail_w
    for idx, ch in enumerate(text):
        w = int(char_w * 0.54) if ord(ch) < 128 else char_w
        if cur_w + w > cur_avail and idx > 0:
            starts.append(idx)
            cur_w = w
            cur_avail = max(10000, avail_w - hanging_indent)
        else:
            cur_w += w
    return starts

# ---------------------------------------------------------
# 2. 괄호(한컴돋움 12pt 장평 85%) + 연도 따옴표 + 볼드 런 빌더
# ---------------------------------------------------------
def _split_paren_segments_nested(seg: str) -> list:
    """스택(depth 카운터) 기반 괄호 구간 분리: 중첩 괄호 ((...)) 및 짝이 맞는 최외곽 괄호 전체를 정확히 식별"""
    if not seg:
        return []
    out = []
    buf = []
    depth = 0
    for ch in seg:
        if ch == "(":
            if depth == 0 and buf:
                out.append((False, "".join(buf)))
                buf = []
            depth += 1
            buf.append(ch)
        elif ch == ")" and depth > 0:
            buf.append(ch)
            depth -= 1
            if depth == 0:
                out.append((True, "".join(buf)))
                buf = []
        else:
            buf.append(ch)
    if buf:
        # 미닫힘 '('로 depth > 0 인 경우 일반 텍스트로 안전 보존
        out.append((False, "".join(buf)))
    return out

def _split_paren_and_quote_runs(text: str, normal_cid: str, bold_cid: str,
                                paren_cid: str, allow_bold: bool = False,
                                split_year_quote: bool = False) -> list:
    """
    텍스트를 파싱하여:
    - 괄호 포함 괄호 내 글자 `(...)` (중첩 괄호 포함) -> paren_cid (한컴돋움 12pt, 장평 85%)
    - allow_bold=True 시 `**...**` -> bold_cid (단, 볼드 안의 괄호도 한컴돋움 12pt 장평 85% 굵게 적용)
    - split_year_quote=True 시 휴먼명조 내 2자리 연도 앞 따옴표('26 등) -> 한컴돋움 14pt(24/25)
    """
    runs = []
    parts = re.split(r'(\*\*.*?\*\*)', text) if allow_bold else [text]
    for part in parts:
        if not part:
            continue
        is_bold = allow_bold and part.startswith("**") and part.endswith("**")
        seg = part[2:-2] if is_bold else part
        cur_cid = bold_cid if is_bold else normal_cid
        cur_paren_cid = "27" if (is_bold or paren_cid == "27") else "26"
        hd_q_cid = "24" if is_bold else "25"

        # 스택 기반 중첩 괄호 구간 분리
        for is_paren, ptok in _split_paren_segments_nested(seg):
            if not ptok:
                continue
            if is_paren:
                runs.append((cur_paren_cid, ptok))
            else:
                if split_year_quote:
                    for qtok in re.split(r"(['’](?=\d{2}))", ptok):
                        if not qtok:
                            continue
                        if qtok in ("'", "’"):
                            runs.append((hd_q_cid, qtok))
                        else:
                            runs.append((cur_cid, qtok))
                else:
                    runs.append((cur_cid, ptok))
    return runs

# v6.6 규칙 1: □·ㅇ·－ 레벨 첫머리의 로마자·아라비아 숫자·원문자 표지 금지
_ROMAN_NUM_CHARS = "ⅠⅡⅢⅣⅤⅥⅦⅧⅨⅩⅪⅫⅰⅱⅲⅳⅴⅵⅶⅷⅸⅹⅺⅻ"
_CIRCLED_NUM_CHARS = "①②③④⑤⑥⑦⑧⑨⑩⑪⑫⑬⑭⑮⑯⑰⑱⑲⑳❶❷❸❹❺❻❼❽❾❿➀➁➂➃➄➅➆➇➈➉㉑㉒㉓㉔㉕㉖㉗㉘㉙㉚"

def _strip_level_numeral(text: str) -> str:
    """레벨(□/ㅇ/－) 첫머리에 붙은 표지용 로마자·아라비아 숫자·원문자를 제거.
    본문 중간의 연도·수치·날짜('25일', '11.25.(수)', '2026 ...')는 그대로 둔다.
    예: 'Ⅰ. 추진 배경'→'추진 배경', '1. 개최 개요'→'개최 개요', '① 사업체 수'→'사업체 수', '1) 배경'→'배경'.
    """
    if not text:
        return text
    t = str(text).lstrip()
    # 로마자 표지: 'Ⅰ.', 'Ⅰ)', 'Ⅰ ' 또는 로마자 단독 + 공백
    m = re.match(r'^[' + _ROMAN_NUM_CHARS + r']+(?:\s*[\.\)、．])?\s*', t)
    if m and m.end() > 0:
        rest = t[m.end():].strip()
        if rest:
            return rest
    # 원문자 표지: '① ', '①공개', '❶ '
    m = re.match(r'^[' + _CIRCLED_NUM_CHARS + r']+\s*', t)
    if m and m.end() > 0:
        rest = t[m.end():].strip()
        if rest:
            return rest
    # '(1) ' 표지
    m = re.match(r'^\(\s*\d{1,2}\s*\)\s*', t)
    if m and m.end() > 0:
        rest = t[m.end():].strip()
        if rest:
            return rest
    # '1. ' / '1) ' 표지 (뒤에 공백이 있어야 표지 — '11.25.(수)', '1.5%' 보호)
    m = re.match(r'^\d{1,2}\s*[\.\)、．]\s+(?=\S)', t)
    if m and m.end() > 0:
        rest = t[m.end():].strip()
        if rest:
            return rest
    return text

def _is_level_numeral_prefixed(text: str) -> bool:
    """레벨 첫머리 표지 숫자/로마자/원문자가 남아 있는지 검증."""
    if not text:
        return False
    t = str(text).lstrip()
    if re.match(r'^[' + _ROMAN_NUM_CHARS + r']+(?:\s*[\.\)、．])?(?:\s|$)', t):
        return True
    if re.match(r'^[' + _CIRCLED_NUM_CHARS + r']', t):
        return True
    if re.match(r'^\(\s*\d{1,2}\s*\)\s*', t):
        return True
    if re.match(r'^\d{1,2}\s*[\.\)、．]\s+(?=\S)', t):
        return True
    return False

# v7.0.5: 굵게를 지원하지 않는 레벨(□·ㅇ·표 셀)에서 짝 맞는 `**…**` 표식만 제거 — 리터럴 `**` 잔여 방지
_BOLD_PAIR_RE = re.compile(r'\*\*(.+?)\*\*', re.S)

def _strip_bold_markup(text: str) -> str:
    """짝이 맞는 `**…**`는 내용만 남기고 표식을 제거한다. 짝이 없는 홀수 `**`는 그대로 두어
    --verify의 literal_markup_violations가 잡게 한다."""
    if not text or "**" not in text:
        return text
    return _BOLD_PAIR_RE.sub(r'\1', text)

def _build_h1_runs(text: str) -> list:
    clean_h1 = _strip_level_numeral(_strip_bold_markup(text.lstrip("□ ").strip()))
    return [("13", "□ ")] + _split_paren_and_quote_runs(clean_h1, "13", "13", "27", allow_bold=False)

def _build_h2_runs(text: str) -> list:
    clean_h2 = _strip_level_numeral(_strip_bold_markup(text.lstrip("ㅇ○ ").strip()))
    return [("14", " ㅇ ")] + _split_paren_and_quote_runs(clean_h2, "14", "14", "27", allow_bold=False)

def _build_body_runs_hm(text: str) -> list:
    clean_b = re.sub(r'^[\-－]\s*', '', text).strip()
    clean_b = _strip_level_numeral(clean_b)
    return [("16", "   － ")] + _split_paren_and_quote_runs(
        clean_b, "16", "23", "26", allow_bold=True, split_year_quote=True
    )

def _build_note_runs(text: str) -> list:
    # v7.0.5: ※ 주석에서도 `**…**` → 노트 굵게(charPr 43) 변환 지원
    clean_n = text.lstrip("※ ").strip()
    return [("15", "     ※ ")] + _split_paren_and_quote_runs(clean_n, "15", "43", "26", allow_bold=True)

def _is_numeric_cell(text: str) -> bool:
    """표 셀 내용이 숫자·금액·비율·증감·혼합 수치('600 (전년비 +5%)', '＋5,032(＋81.7%)', '약 193백만원' 등)·하이픈(-)인지 판별"""
    if not text:
        return False
    s = str(text).strip()
    if s in ("-", "－", "—", "N/A"):
        return True
    # 선행 수식어(약/평균/총/최대/최소/내외 등) 허용 + 핵심 수치 + 단위 + 선택적 괄호 내 증감/비율 부기 허용
    if re.fullmatch(
        r'(?:(?:약|평균|총|합계|최대|최소|내외|상당)\s*)?'
        r'[+\-△▲▼±＋－]?\s*\d[\d,]*(?:\.\d+)?\s*'
        r'(?:%|%p|p|원대|원|천원|백만원|억원|조원|건|명|개|칸|주|호|배|점|회|개월|년|일)?'
        r'(?:\s*\([^()]*\d[^()]*\))*'
        r'(?:\s*(?:내외|이상|이하|미만|초과|수준))?',
        s
    ):
        return True
    return False

# v6.6 규칙 4: 셀 2줄 시 불릿 기호
CELL_BULLET_DEFAULT = "· "
_CELL_BULLET_RE = re.compile(r'^(?:[·•▪◦‣∙]\s*|[-–—]\s*|※\s*|[' + _CIRCLED_NUM_CHARS + r']\s*|\(?\d{1,2}[\.\)]\s*)')

def _cell_has_bullet(text: str) -> bool:
    return bool(_CELL_BULLET_RE.match(str(text).lstrip()))

def _cell_bullet_prefix(text: str) -> str:
    """셀 2줄용 불릿: 이미 불릿이 있으면 그 표기를 쓰고, 없으면 '· '를 붙인다."""
    t = str(text).lstrip()
    m = _CELL_BULLET_RE.match(t)
    if m and m.group(0).strip() != "":
        return m.group(0)
    return CELL_BULLET_DEFAULT

def _build_table_cell_runs(text: str, base_cid: str, is_hdr: bool, custom_paren_cid: str = None) -> list:
    # v7.0.5: 표 셀은 굵게 미지원 — 짝 맞는 `**…**` 표식만 제거(홀수 `**`는 남겨 verify가 검출)
    text = _strip_bold_markup(text)
    if custom_paren_cid:
        return [(base_cid, text)]
    paren_cid = "27" if is_hdr else "26"
    return _split_paren_and_quote_runs(text, base_cid, base_cid, paren_cid, allow_bold=False)

# ---------------------------------------------------------
# 3. 레벨별 줄 수 제한 검증 및 자동 간결화 (□ 1줄, ㅇ/－ 2줄)
# ---------------------------------------------------------
def _josa_ro(word: str) -> str:
    """한글 받침 유무에 따른 자연스러운 조사('로'/'으로') 반환 (ㄹ 받침·무받침 -> '로', 그 외 받침 -> '으로')"""
    if not word:
        return "로"
    ch = word[-1]
    code = ord(ch)
    if 0xAC00 <= code <= 0xD7A3:
        jong = (code - 0xAC00) % 28
        if jong == 0 or jong == 8:  # 받침 없음 or ㄹ 받침
            return "로"
        return "으로"
    return "로"

def _replace_tonghae_ro(match: re.Match) -> str:
    stem = match.group(1)
    return f"{stem}{_josa_ro(stem)} "

def _apply_concise_rule(text: str, pat, repl) -> str:
    return re.sub(pat, repl, text).strip()

CONCISE_REPLACEMENTS = [
    (r'에\s*따른\s*', ' 따른 '),
    (r'할\s*것으로\s*전망됨?', ' 전망'),
    (r'할\s*것으로\s*예상됨?', ' 예상'),
    (r'하고\s*있는\s*상황', ' 중'),
    (r'하고\s*있는\s*점', ' 점'),
    (r'에\s*대한\s*', ' '),
    (r'([가-힣]+)(?:을|를)\s*통해\s*', _replace_tonghae_ro),
    (r'으로\s*작용할\s*전망', ' 작용'),
    (r'으로\s*작용', ' 작용'),
    (r'([가-힣]+)(?:을|를)\s*유지하고\s*있음', r'\1 유지'),
    (r'에\s*불과하므로\s*', '이므로 '),
    (r'이므로\s*별도\s*매매\s*없이\s*', '로 '),
    (r'안전하게\s*', ''),
    (r'든든한\s*', ''),
    (r'건전한\s*', ''),
    (r'자연스러운\s*수순이며,\s*', '자연스러운 수순, '),
    (r'\)(?:은|는)\s+', ') '),
    (r',\s*,+', ','),
    (r'\s{2,}', ' '),
]

def _get_block_lines_count(block: dict) -> int:
    return _block_lines_cached(block["type"], block["text"])

def _block_line2_fill_pct(block: dict) -> float:
    """v7.0.1: ㅇ(h2)·－(body) 2줄 문단의 2째 줄 가로 채움률(%) 반환 (1줄 이하면 0.0)."""
    bt = block.get("type")
    if bt not in ("h2", "body"):
        return 0.0
    info = _block_wrap_info(block)
    if not info:
        return 0.0
    runs, aw, hi = info
    lines = _estimate_runs_lines(runs, aw, hi)
    if len(lines) < 2:
        return 0.0
    if len(lines) > 2:
        return 100.0
    l2_avail = max(10000, aw - hi)
    return round(lines[1][2] * 100.0 / l2_avail, 1)

def _enforce_line_limits(blocks: list) -> tuple:
    """
    □(h1): 1줄 이내, ㅇ(h2) 및 －(body): 2줄 이내(및 2째 줄 채움률 ≤ 90%) 검증 및 자동 간결화.
    반환: (조정된 blocks, 조정 내역 리스트)
    """
    limits = {"h1": 1, "h2": 2, "body": 2}
    adjustments = []
    out = copy.deepcopy(blocks)
    for b in out:
        bt = b["type"]
        if bt not in limits:
            continue
        max_l = limits[bt]
        orig_text = b["text"]
        cur_l = _get_block_lines_count(b)
        cur_l2_pct = _block_line2_fill_pct(b) if bt in ("h2", "body") else 0.0
        if cur_l <= max_l and cur_l2_pct <= BULLET_LINE2_MAX_FILL_PCT:
            continue
        # 1단계: 불필요한 어구 자동 간결화
        t = orig_text
        for pat, repl in CONCISE_REPLACEMENTS + SMART_TRIM_RULES:
            t = re.sub(pat, repl, t).strip()
            b["text"] = t
            if _get_block_lines_count(b) <= max_l and _block_line2_fill_pct(b) <= BULLET_LINE2_MAX_FILL_PCT:
                break
        # 2단계(v6.5 비파괴): 18자 이상 괄호 부연을 무단 삭제하지 않고 원문을 보존하며 경고 반환
        final_l = _get_block_lines_count(b)
        final_l2_pct = _block_line2_fill_pct(b) if bt in ("h2", "body") else 0.0
        ok = (final_l <= max_l) and (final_l2_pct <= BULLET_LINE2_MAX_FILL_PCT)
        adjustments.append({
            "type": bt,
            "limit": max_l,
            "before_lines": cur_l,
            "after_lines": final_l,
            "after_line2_fill_pct": final_l2_pct,
            "status": "OK" if ok else "WARN_STILL_LONG",
            "preserved_parens": True,
            "text": b["text"]
        })
    return out, adjustments

def _block_wrap_info(block: dict):
    bt = block.get("type")
    if bt == "h1":
        return _build_h1_runs(block["text"]), 48800, 0
    if bt == "h2":
        return _build_h2_runs(block["text"]), 48800, 2770
    if bt == "body":
        return _build_body_runs_hm(block["text"]), 48800, 3870
    if bt == "note":
        return _build_note_runs(block["text"]), 48800, 4800
    return None

def _block_short_tail(block: dict):
    """v6.6 규칙 2: 문단(ㅇ·－·※)의 마지막 줄 자투리 여부 반환."""
    info = _block_wrap_info(block)
    if not info:
        return None
    runs, aw, hi = info
    return _short_tail_violation(runs, aw, hi)

def _enforce_short_tail_lines(blocks: list) -> tuple:
    """v6.6 규칙 2: 2·3번째(마지막) 줄이 7자 이하 또는 폭 5cm 이하이면 간결화로 해당 줄을 없앤다.
    반환: (조정된 blocks, 조정 내역 리스트)
    """
    out = copy.deepcopy(blocks)
    adjustments = []
    for b in out:
        bt = b.get("type")
        if bt not in ("h2", "body", "note"):
            continue
        v = _block_short_tail(b)
        if v is None:
            continue
        orig = b["text"]
        cand = copy.deepcopy(b)
        t = cand["text"]
        for pat, repl in CONCISE_REPLACEMENTS + SMART_TRIM_RULES:
            t2 = re.sub(pat, repl, t).strip()
            if t2 != t:
                t = t2
                cand["text"] = t
                if _block_short_tail(cand) is None:
                    break
        if _block_short_tail(cand) is not None and b.get("short_text"):
            c2 = copy.deepcopy(b)
            c2["text"] = _normalize_units(b["short_text"])
            if _block_short_tail(c2) is None:
                cand = c2
        b["text"] = cand["text"]
        v2 = _block_short_tail(b)
        adjustments.append({
            "type": bt,
            "before": orig,
            "after": b["text"],
            "before_violation": v,
            "after_violation": v2,
            "status": "OK" if v2 is None else "WARN_SHORT_TAIL",
        })
    return out, adjustments
# ---------------------------------------------------------
# v6.7 규칙: 개조식 간결화 — 서술형 문장 종결을 명사형 개조식으로 자동 정리
# ---------------------------------------------------------
CONCISE_SENTENCE_RULES = [
    # v6.8: 비문 유발하는 무조건 종결 삭제(한다/했다/있다/이다 등) 제거 → 문법적으로 안전한 명사형 치환만 수행
    (r'할\s*것으로\s*예상된다\.?$', ' 예상'),
    (r'할\s*것으로\s*전망된다\.?$', ' 전망'),
    (r'할\s*것으로\s*기대된다\.?$', ' 기대'),
    (r'될\s*것으로\s*예상된다\.?$', ' 예상'),
    (r'될\s*것으로\s*전망된다\.?$', ' 전망'),
    (r'할\s*계획이다\.?$', ' 계획'),
    (r'할\s*예정이다\.?$', ' 예정'),
    (r'할\s*방침이다\.?$', ' 방침'),
    (r'할\s*필요가\s*있다\.?$', ' 필요'),
    (r'하고\s*있는\s*상황이다\.?$', ' 중'),
    (r'(추진|진행|운영|검토|확대|강화|개선|마련|구축|시행|수행|개발|준비|협의)하고\s*있다\.?$', r'\1 중'),
    (r'(유지|확보|달성)하고\s*있다\.?$', r'\1'),
    (r'밝혔다\.?$', ' 밝힘'),
    (r'설명했다\.?$', ' 설명'),
    (r'강조했다\.?$', ' 강조'),
    (r'나타났다\.?$', ' 나타남'),
    (r'밝혀졌다\.?$', ' 밝혀짐'),
    (r'증가했다\.?$', ' 증가'),
    (r'감소했다\.?$', ' 감소'),
    (r'늘었다\.?$', ' 증가'),
    (r'줄었다\.?$', ' 감소'),
    (r'(추진|강화|확대|지원|운영|시행|개선|마련|구축|도입|개최|체결|달성|획득|발생|확보|완료|선정|발굴|발표|제출|적용|반영|조성|정비|교체|신설|설치|개편|전환)(?:하였다|했다|한다)\.?$', r'\1'),
    (r'(기대|예상|전망|우려|판단|확인|지적|요구|해소|개선|확대|강화|완료|추진|적용|반영|선정|발생|유지|지속)(?:되었다|됐다|된다)\.?$', r'\1'),
    (r'(필요|가능|불가피|유효|적정|충분)하다\.?$', r'\1'),
    (r'예정이다\.?$', '예정'),
    (r'계획이다\.?$', '계획'),
    (r'방침이다\.?$', '방침'),
    (r'전망이다\.?$', '전망'),
    (r'상황이다\.?$', '상황'),
]
CONCISE_ENDING_VIOLATION_RE = re.compile(
    r'(?:한다|했다|된다|되었다|이다|있다|없다|하였다|밝혔다|설명했다|강조했다|나타났다|'
    r'증가했다|감소했다|예정이다|계획이다|늘었다|줄었다)\.?$'
)

def _to_concise_style(text: str) -> str:
    """서술형 문장 종결을 개조식 명사형으로 변환한다(인용문 끝은 보존)."""
    t = str(text).strip()
    if t.endswith('”') or t.endswith('"') or t.endswith("'"):
        return t
    changed = True
    while changed:
        changed = False
        for pat, repl in CONCISE_SENTENCE_RULES:
            t2 = re.sub(pat, repl, t).strip()
            if t2 != t and t2 != "":
                t = t2
                changed = True
                break
    t = re.sub(r'\s{2,}', ' ', t).strip()
    return t

def _enforce_concise_style(blocks: list) -> tuple:
    """v6.7: h2/body/note의 서술형 종결을 개조식으로 자동 변환.
    변환 후 줄 수 제한(2줄)과 자투리 줄 규칙이 깨지지 않을 때만 적용한다."""
    out = copy.deepcopy(blocks)
    adjustments = []
    for b in out:
        bt = b.get("type")
        if bt not in ("h2", "body", "note"):
            continue
        orig = b["text"]
        cand_txt = _to_concise_style(orig)
        if cand_txt == orig:
            continue
        cand = copy.deepcopy(b)
        cand["text"] = cand_txt
        if _get_block_lines_count(cand) > 2 or _block_short_tail(cand) is not None:
            continue
        b["text"] = cand_txt
        adjustments.append({"type": bt, "before": orig, "after": cand_txt})
    return out, adjustments

# ---------------------------------------------------------
def _replace_himibeo(match: re.Match) -> str:
    stem = match.group(1)
    return f"{stem}{_josa_ro(stem)} "

SMART_TRIM_RULES = [
    # 1단계: 불필요한 수식어·상투어·중복 조사 간결화 (핵심 수치·명칭 100% 보존 + 받침 조사 보정)
    (r'전일\([^()]+\)\s*', '전일 '),
    (r'금일\s*오전\s*기준\s*', '금일 '),
    (r'([가-힣]+)에\s*힘입어\s*', _replace_himibeo),
    (r'에\s*따른\s*', ' 따른 '),
    (r'에\s*도달,?\s*', ' 도달, '),
    (r'언급\s*여파로\s*', ' 여파로 '),
    (r'자연스러운\s*수순,?\s*', '자연 수순, '),
    (r'확인\s*관건', '확인'),
    (r',?\s*반면\s*', ', '),
    (r'관련\s*신규\s*', ''),
    (r'([가-힣]+)(?:을|를)\s*유지', r'\1 유지'),
    (r'\)(?:은|는)\s+', ') '),
    (r',\s*,+', ','),
    (r'\s{2,}', ' '),
]

def _get_second_line_overflow_chars(block: dict) -> int:
    """2줄짜리 body/note 블록에서 2번째 줄에 넘어간 글자 수 반환 (작을수록 1줄 압축에 유리)"""
    bt = block["type"]
    if bt == "body":
        runs = _build_body_runs_hm(block["text"])
        starts = _estimate_runs_line_starts(runs, 48800, 3870)
    elif bt == "note":
        runs = _build_note_runs(block["text"])
        starts = _estimate_runs_line_starts(runs, 48800, 4800)
    else:
        return 9999
    if len(starts) != 2:
        return 9999
    total_len = sum(len(t) for _, t in runs)
    return total_len - starts[1]

def _try_compress_block_to_1_line(block: dict) -> tuple:
    """
    2줄짜리 body/note 블록을 핵심 수치·의미를 유지하며 1줄로 간결화 시도:
    1순위: spec에 명시된 'short_text' 활용
    2순위: SMART_TRIM_RULES 순차 적용
    3순위: 2번째 줄에 10자 이내만 남고 쉼표 부가절이 있으면 핵심절만 간결 보존
    """
    if block["type"] not in ("body", "note"):
        return False, block["text"]
    if _get_block_lines_count(block) <= 1:
        return False, block["text"]

    # 1순위: 명시적 short_text
    if block.get("short_text"):
        cand = copy.deepcopy(block)
        cand["text"] = _normalize_units(block["short_text"])
        if _get_block_lines_count(cand) <= 1:
            return True, cand["text"]

    # 2순위: 간결화 규칙 순차 적용
    cand = copy.deepcopy(block)
    t = cand["text"]
    for pat, repl in SMART_TRIM_RULES:
        t_new = re.sub(pat, repl, t).strip()
        if t_new != t:
            t = t_new
            cand["text"] = t
            if _get_block_lines_count(cand) <= 1:
                return True, t

    # 3순위: 여전히 2번째 줄이 아주 짧고(<=10자) 뒤쪽에 짧은 부연 쉼표절이 있으면 정리
    if _get_second_line_overflow_chars(cand) <= 10 and ", " in t:
        head, tail = t.rsplit(", ", 1)
        if len(tail) <= 12 and len(head) >= 20:
            cand["text"] = head.strip()
            if _get_block_lines_count(cand) <= 1:
                return True, cand["text"]

    return False, block["text"]

def _compress_blocks_for_space(target_blocks: list, needed_save_h: int, line_sp: int) -> tuple:
    """
    주어진 블록 리스트에서 2번째 줄 글자 수가 적은(1줄로 줄이기 가장 자연스러운)
    body/note 문장부터 순차적으로 1줄 압축하여 needed_save_h 이상의 높이를 확보합니다.
    반환: (성공 여부, 실제 확보된 높이, 압축 로그 리스트)
    """
    sp_factor = (line_sp - 100) / 100.0
    # 2줄짜리 후보들을 2번째 줄 길이가 짧은 순으로 정렬
    candidates = []
    for idx, b in enumerate(target_blocks):
        if b["type"] in ("body", "note") and _get_block_lines_count(b) == 2:
            ov = _get_second_line_overflow_chars(b)
            candidates.append((ov, idx))
    candidates.sort(key=lambda x: x[0])

    saved_h = 0
    logs = []
    # 롤백 가능하도록 복사본에서 먼저 시도
    backup = [(idx, target_blocks[idx]["text"]) for _, idx in candidates]

    for _, idx in candidates:
        b = target_blocks[idx]
        old_txt = b["text"]
        ok, new_txt = _try_compress_block_to_1_line(b)
        if ok:
            b["text"] = new_txt
            line_h = (1400 + int(1400 * sp_factor)) if b["type"] == "body" else (1300 + int(1300 * sp_factor))
            saved_h += line_h
            logs.append({
                "type": b["type"],
                "before": old_txt,
                "after": new_txt,
                "saved_hwpunit": line_h
            })
            if saved_h >= needed_save_h:
                return True, saved_h, logs

    # 목표 높이만큼 확보 못했으면 원복
    for idx, orig_txt in backup:
        target_blocks[idx]["text"] = orig_txt
    return False, 0, []

# ---------------------------------------------------------
# 4. 레이아웃·표·높이 계산
# ---------------------------------------------------------
SUMMARY_SAFE_W = 45600
SUMMARY_MAX_LINES = 2

def _estimate_summary_line_starts(summary_text: str) -> list:
    """v6.9.2: 요약박스 lineseg도 어절(단어) 단위 줄바꿈(KEEP_WORD)으로 계산."""
    if not summary_text:
        return [0]
    starts = [0]
    cur_w = 0
    last_sp = -1
    i = 0
    n = len(summary_text)
    while i < n:
        ch = summary_text[i]
        cw = 1500 if ord(ch) >= 128 else (480 if ch == ' ' else 820)
        if ch == ' ':
            last_sp = i
        if cur_w + cw > SUMMARY_SAFE_W and i > starts[-1]:
            if last_sp >= starts[-1]:
                nxt = last_sp + 1
                while nxt < n and summary_text[nxt] == ' ':
                    nxt += 1
                starts.append(nxt)
                i = nxt
                cur_w = 0
                last_sp = -1
                continue
            starts.append(i)
            cur_w = cw
            last_sp = -1
        else:
            cur_w += cw
        i += 1
    return starts

def _enforce_summary_limit(summary_text: str, max_lines: int = SUMMARY_MAX_LINES) -> tuple:
    """제목 바로 아래 하늘색 요약 박스를 최대 2줄 이내로 검증 및 자동 간결화"""
    if not summary_text:
        return "", {"before_lines": 0, "after_lines": 0, "adjusted": False, "status": "OK"}
    orig = summary_text.strip()
    before_l = len(_estimate_summary_line_starts(orig))
    if before_l <= max_lines:
        return orig, {"before_lines": before_l, "after_lines": before_l, "adjusted": False, "status": "OK"}

    t = orig
    summary_trim_rules = CONCISE_REPLACEMENTS + [
        (r'을\s*분석한\s*결과,?\s*', ' 분석 결과, '),
        (r'를\s*분석한\s*결과,?\s*', ' 분석 결과, '),
        (r'관련\s*주요\s*', ' 주요 '),
        (r'성과와\s*함께\s*', ' 성과와 '),
        (r'등\s*경영\s*혁신\s*', ' 등 혁신 '),
        (r'등\s*현안이\s*혼재', ' 등 현안 혼재'),
        (r'\s{2,}', ' '),
    ]
    for pat, repl in summary_trim_rules:
        t = re.sub(pat, repl, t).strip()
        if len(_estimate_summary_line_starts(t)) <= max_lines:
            break

    after_l = len(_estimate_summary_line_starts(t))
    return t, {
        "before_lines": before_l,
        "after_lines": after_l,
        "adjusted": (t != orig),
        "status": "OK" if after_l <= max_lines else f"WARN_OVER_{max_lines}_LINES"
    }

def _estimate_summary_height(summary_text: str) -> int:
    if not summary_text:
        return 2600
    lines = len(_estimate_summary_line_starts(summary_text))
    # v6.6: 줄당 2,400 HWPUNIT(vertsize 1500 + spacing 900) 기준 — rhwp 등 외부 렌더러 호환
    return max(2600, lines * 2400 + 300)

def _estimate_title_line_starts(title_text: str, height_hu: int, ratio_pct: int, spacing_pct: int, cell_inner_w: int = 47791) -> list:
    sp_mult = max(0.85, 1.0 + spacing_pct / 100.0)
    char_w_han = int(height_hu * 1.02 * (ratio_pct / 100.0) * sp_mult)
    return _estimate_line_starts(title_text, cell_inner_w, max(600, char_w_han), hanging_indent=0)

def _fit_title_style(title_text: str, cell_inner_w: int = 47791) -> tuple:
    """제목 1줄 우선 맞춤. 18pt·장평 80% 하한에서도 초과 시 2줄 허용을 위해 (h, ratio, sp, lines) 반환"""
    hangul_cnt = sum(1 for c in title_text if ord(c) >= 128)
    ascii_cnt = len(title_text) - hangul_cnt
    raw_w_27 = hangul_cnt * 2750 + ascii_cnt * 1400
    if raw_w_27 <= cell_inner_w:
        return 2700, 100, 0, 1
    needed_ratio = int((cell_inner_w / raw_w_27) * 100)
    if needed_ratio >= 80:
        return 2700, max(80, needed_ratio), -4, 1
    for h in range(2600, 1700, -100):
        est_w = raw_w_27 * (h / 2700.0) * 0.80 * 0.95
        if est_w <= cell_inner_w:
            return h, 80, -5, 1
    # 하한(18pt, 장평 80%, 자간 -5)에서도 1줄 초과 -> 실제 줄 수 반영(2줄 허용)
    actual_lines = max(2, len(_estimate_title_line_starts(title_text, 1800, 80, -5, cell_inner_w)))
    return 1800, 80, -5, actual_lines

def _split_ref_title_runs(title_text: str) -> list:
    """v6.9: 참고자료 제목에서 일반 텍스트(cid=34, HY중고딕 19pt)와 부기 괄호(cid=41, 한컴돋움 15pt) 분리."""
    t = " " + str(title_text).lstrip()
    runs = []
    for is_paren, seg in _split_paren_segments_nested(t):
        if not seg:
            continue
        runs.append(("41" if is_paren else "34", seg))
    return runs if runs else [("34", " ")]

def _fit_ref_title_style(title_text: str, cell_inner_w: int = 39800, base_h: int = 1900, paren_base_h: int = 1500) -> tuple:
    """v6.9: 참고자료 배너 제목 맞춤 — 본체 HY중고딕 19pt(1900), 부기 괄호 한컴돋움 15pt(1500) 기준 1줄 고정.
    반환: (main_h, paren_h, ratio, spacing, est_lines)"""
    segs = _split_paren_segments_nested(" " + str(title_text).lstrip())

    def _est_w(mh, ph, ratio_pct, sp_pct):
        r = ratio_pct / 100.0
        sp_m = max(0.88, 1.0 + sp_pct / 100.0)
        tot = 0.0
        for is_p, seg in segs:
            h = ph if is_p else mh
            for ch in seg:
                tot += h * (0.54 if ord(ch) < 128 else 1.02) * r * sp_m
        return tot

    if _est_w(base_h, paren_base_h, 96, -4) <= cell_inner_w:
        return base_h, paren_base_h, 96, -4, 1
    for r in range(95, 79, -1):
        if _est_w(base_h, paren_base_h, r, -4) <= cell_inner_w:
            return base_h, paren_base_h, r, -4, 1
    for mh in range(base_h - 100, 1299, -100):
        ph = max(1100, int(round(paren_base_h * (mh / float(base_h)) / 50.0) * 50))
        if _est_w(mh, ph, 80, -5) <= cell_inner_w:
            return mh, ph, 80, -5, 1
    return 1300, 1100, 80, -5, 2

def _rebalance_table_widths(headers: list, col_widths: list, tbl_char_w: int) -> list:
    widths = list(col_widths)
    total_w = sum(widths)
    for ci, hdr in enumerate(headers):
        h_text = hdr[0] if isinstance(hdr, list) else str(hdr)
        hangul_c = sum(1 for c in h_text if ord(c) >= 128)
        ascii_c = len(h_text) - hangul_c
        needed = int(hangul_c * tbl_char_w * 1.15 + ascii_c * tbl_char_w * 0.62) + 1250
        if widths[ci] < needed:
            diff = needed - widths[ci]
            widest_idx = max(range(len(widths)), key=lambda i: widths[i] if i != ci else -1)
            if widths[widest_idx] - diff >= 6000:
                widths[ci] += diff
                widths[widest_idx] -= diff
    if sum(widths) != total_w:
        widths[-1] += (total_w - sum(widths))
    return widths

# ---------------------------------------------------------
# 4-b. v6.6 표 셀 레이아웃(글자 10~12pt·장평 80~90%, 셀 ≤2줄, 숫자 셀 1줄, 2줄 셀 불릿+내어쓰기)
# ---------------------------------------------------------
def _cell_font_style(font_size_pt: float):
    """표 글자 크기를 10~12pt로 강제하고 charPr ID 세트 반환 (v6.6 규칙 3)."""
    fs_pt = max(10.0, min(12.0, float(font_size_pt)))
    if fs_pt <= 10.5:
        return 1000, {"norm": "35", "bold": "36", "norm_t": "37", "bold_t": "38"}
    return 1200, {"norm": "20", "bold": "21", "norm_t": "39", "bold_t": "40"}

def _table_cell_pad(compact: bool) -> int:
    # compact: cellMargin 120*2 + paraPr 좌우 40*2 = 320 / 일반: cellMargin 510*2 + paraPr 여백 ≈ 1100
    return 320 if compact else 1100

def _normalize_cell_lines(v) -> list:
    """셀 값을 정규화: []·None·공백 → [''] (문단 1개 보장). v6.6 set1 비열림 원인 수정 핵심."""
    if v is None:
        return [""]
    lns = v if isinstance(v, list) else [v]
    out = []
    for x in lns:
        s = ("" if x is None else str(x)).strip()
        if s != "":
            out.append(s)
    return out if out else [""]

def _join_cell_text(v) -> str:
    lns = _normalize_cell_lines(v)
    return lns[0] if len(lns) == 1 else " ".join(lns)

def _cell_runs_for_text(text: str, cid: str, is_hdr: bool, compact: bool, fs_hu: int):
    """셀 텍스트의 표시용 런 구성. compact/10pt는 단일 런, 12pt 비compact는 괄호 12pt 85% 스타일 분리."""
    if compact or fs_hu != 1200:
        return [(cid, _strip_bold_markup(text))]
    return _build_table_cell_runs(text, cid, is_hdr, custom_paren_cid=None)

def _cell_layout(text: str, base_cid: str, tight_cid: str, avail_w: int, is_hdr: bool,
                 is_numeric: bool, compact: bool, fs_hu: int, ratio: int) -> dict:
    """단일 셀 레이아웃 결정. 반환: text_out, cid, hanging, bullet, lines, nlines, tight, violations"""
    viol = []

    def _wrap(t, cid, hanging):
        # v7.0.5: 표 셀 paraPr가 KEEP_WORD이므로 줄바꿈 추정도 단어(토큰) 유지 기준으로 계산
        runs = _cell_runs_for_text(t, cid, is_hdr, compact, fs_hu)
        return _estimate_runs_words_lines(runs, avail_w, hanging)

    def _bullet_w(prefix: str, cid: str) -> int:
        return sum(_char_width_for_run(ch, cid, ratio) for ch in prefix)

    if is_numeric and not is_hdr:
        # v6.6 규칙 6: 숫자 셀은 1줄 보장 — 기본 자간(-4) → 자간 -10 순으로 시도
        lines = _wrap(text, base_cid, 0)
        cid = base_cid
        tight = False
        if len(lines) > 1:
            cid = tight_cid
            tight = True
            lines = _wrap(text, cid, 0)
        if len(lines) > 1:
            viol.append({"type": "numeric_cell_wrap", "nlines": len(lines), "text": text})
        return {"text": text, "cid": cid, "hanging": 0, "bullet": "", "lines": lines,
                "nlines": len(lines), "tight": tight, "numeric": True, "violations": viol}

    # 헤더/비수치 셀
    lines = _wrap(text, base_cid, 0)
    if len(lines) <= 1:
        return {"text": text, "cid": base_cid, "hanging": 0, "bullet": "", "lines": lines,
                "nlines": len(lines), "tight": False, "numeric": False, "violations": viol}

    # 2줄 이상 → v6.6 규칙 4: 불릿 + 좌측정렬 + 내어쓰기(hanging)
    already = _cell_has_bullet(text)
    prefix = _cell_bullet_prefix(text)
    text2 = text if already else prefix + text
    bw = _bullet_w(prefix, base_cid)
    cid = base_cid
    tight = False
    lines2 = _wrap(text2, cid, bw)
    if len(lines2) > 2:
        cid = tight_cid
        tight = True
        lines2 = _wrap(text2, cid, bw)
        bw = _bullet_w(prefix, cid)
        lines2 = _wrap(text2, cid, bw)
    if len(lines2) > CELL_MAX_LINES:
        viol.append({"type": "cell_over_2_lines", "nlines": len(lines2), "text": text})
    # v6.8 규칙 2(표 셀 분리 기준): 좁은 열에서 5cm 물리 불가 문제 해소
    # 셀 2째 줄은 공백 포함 5자 이하이거나, min(5cm, 셀 가용폭의 35%) 이하일 때만 자투리 판정
    if len(lines2) >= 2:
        s, e, w = lines2[-1]
        cell_min_w = min(SHORT_LINE_MAX_WIDTH, int(avail_w * 0.35))
        if (e - s) <= 5 or w <= cell_min_w:
            viol.append({"type": "cell_short_tail", "nlines": len(lines2), "tail_chars": e - s,
                         "tail_width_hu": w, "cell_min_w": cell_min_w, "text": text})
    return {"text": text2, "cid": cid, "hanging": bw, "bullet": prefix, "lines": lines2,
            "nlines": len(lines2), "tight": tight, "numeric": False, "violations": viol}

def _compute_table_layout(headers: list, rows_data: list, col_widths: list, font_size_pt: float = 12.0,
                          compact: bool = False, tbl_ratio: int = 80, rebalance: bool = True) -> dict:
    """표 전체 레이아웃(열 폭·셀별 런/줄/위반·행 높이·총 높이)을 계산. 생성과 높이 추정이 공유."""
    global _TBL_RATIO
    ratio = max(CELL_RATIO_MIN, min(CELL_RATIO_MAX, int(tbl_ratio)))
    fs_hu, cids = _cell_font_style(font_size_pt)
    prev_ratio = _TBL_RATIO
    _TBL_RATIO = ratio
    try:
        widths = list(col_widths)
        tbl_char_w = int(fs_hu * (ratio / 100.0) * 1.02)
        if (not compact) and fs_hu == 1200 and rebalance:
            widths = _rebalance_table_widths(headers, col_widths, tbl_char_w)
        ncols = len(headers)
        pad = _table_cell_pad(compact)

        # 열 단위 수치 여부
        col_is_numeric = []
        for ci in range(ncols):
            h_txt = "".join(headers[ci]) if isinstance(headers[ci], list) else str(headers[ci])
            if re.sub(r'\s+', '', h_txt) in ("연번", "순번", "번호", "No", "NO", "no"):
                col_is_numeric.append(False)
                continue
            non_empty = 0
            num_cnt = 0
            for rv in rows_data:
                if ci < len(rv):
                    t = _join_cell_text(rv[ci])
                    if t.strip():
                        non_empty += 1
                        if _is_numeric_cell(t):
                            num_cnt += 1
            col_is_numeric.append(non_empty > 0 and (num_cnt / non_empty) >= 0.7)

        line_sp_hu = int(fs_hu * 0.12) if compact else (int(fs_hu * 0.30) if fs_hu == 1000 else 360)
        noncompact_line_h = 1480 if fs_hu == 1200 else 1230
        rows_out = []
        row_heights = []
        all_rows = [headers] + rows_data
        for r_idx, items in enumerate(all_rows):
            is_hdr = (r_idx == 0)
            cells = []
            max_l = 1
            for ci in range(ncols):
                v = items[ci] if ci < len(items) else ""
                text = _join_cell_text(v)
                if is_hdr:
                    if fs_hu == 1000:
                        base_cid, tight_cid = cids["bold"], cids["bold_t"]
                    else:
                        base_cid = ("21" if ci == 0 else "22")
                        tight_cid = "40"
                else:
                    is_cat = text.startswith("【")
                    if fs_hu == 1000:
                        base_cid = cids["bold"] if is_cat else cids["norm"]
                        tight_cid = cids["bold_t"] if is_cat else cids["norm_t"]
                    else:
                        base_cid = "20"
                        tight_cid = "39"
                avw = max(1000, widths[ci] - pad)
                cl = _cell_layout(text, base_cid, tight_cid, avw, is_hdr, col_is_numeric[ci], compact, fs_hu, ratio)
                cl["col"] = ci
                cl["avw"] = avw
                cells.append(cl)
                max_l = max(max_l, cl["nlines"])
            if compact:
                rh = max(int(fs_hu * 1.30) + 180, max_l * (fs_hu + line_sp_hu) + 160)
                if is_hdr:
                    rh = max(rh, int(fs_hu * 1.65) + 220)
            else:
                rh = max(1850, max_l * noncompact_line_h + 320)
            rows_out.append(cells)
            row_heights.append(rh)
        total_h = sum(row_heights) + 880
        violations = []
        for ri, cells in enumerate(rows_out):
            for ci, cl in enumerate(cells):
                for v in cl["violations"]:
                    vv = dict(v)
                    vv.update({"row": ri, "col": ci})
                    violations.append(vv)
        return {
            "fs_hu": fs_hu, "cids": cids, "ratio": ratio, "compact": compact,
            "widths": widths, "col_is_numeric": col_is_numeric, "rows": rows_out,
            "row_heights": row_heights, "total_h": total_h, "violations": violations,
            "line_sp_hu": line_sp_hu,
        }
    finally:
        _TBL_RATIO = prev_ratio


# ---------------------------------------------------------
# 4-c. v6.9 사진 삽입(2/3칸) · v7.0.3 1칸 단독 틀(사진 1장) 레이아웃 계산기 (사진삽입 서식.hwpx 기반)
# ---------------------------------------------------------
def _read_image_info(img_path: str) -> tuple:
    """이미지 파일에서 (bytes, ext, mime, px_w, px_h) 반환. webp는 PNG로 자동 변환."""
    ext = os.path.splitext(img_path)[1].lower().lstrip(".")
    with open(img_path, "rb") as f:
        raw = f.read()
    px_w, px_h = 800, 600
    try:
        from PIL import Image as _PILImage
        im = _PILImage.open(io.BytesIO(raw))
        px_w, px_h = im.size
        if ext not in ("png", "jpg", "jpeg", "bmp", "gif"):
            buf = io.BytesIO()
            im.convert("RGB").save(buf, format="PNG")
            raw = buf.getvalue()
            ext = "png"
    except Exception:
        pass
    if ext == "jpeg":
        ext = "jpg"
    mime_map = {"png": "image/png", "jpg": "image/jpeg", "bmp": "image/bmp", "gif": "image/gif"}
    return raw, ext, mime_map.get(ext, "image/png"), max(1, int(px_w)), max(1, int(px_h))

def _photo_grid_cols(block: dict) -> int:
    """v7.0.3: photo_grid 칸 수 — 1칸(사진 1장 단독 틀) / 2칸 / 3칸.
    cols가 없으면 items 수로 자동 결정(1장→1, 2장→2, 3장 이상→3), 그 밖의 값은 가까운 1·2·3으로 보정."""
    items = block.get("items") or block.get("photos") or []
    default_cols = 1 if len(items) == 1 else (3 if len(items) >= 3 else 2)
    try:
        cols = int(block.get("cols", default_cols))
    except (TypeError, ValueError):
        cols = default_cols
    if cols <= 1:
        return 1
    if cols >= 3:
        return 3
    return 2

def _compute_photo_grid_layout(block: dict, max_total_h: int = None) -> dict:
    """사진틀(photo_grid) 레이아웃 계산 — v7.0.3: 1칸(사진 1장 단독) 지원 + 페이지 높이 맞춤 축소:
    - 2·3칸: 같은 그림틀 내 모든 사진 크기 동일 (pic_w, pic_h), 박스(셀) 대비 94~97%(목표 95.5%) 채움,
      사진 비율에 따라 사진 셀 상하 크기(photo_row_h) 자동 조정
    - 1칸(cols==1): 셀 폭 = 페이지 본문 폭(48,800) 꽉 채움(틀 폭·cellSz width 유지),
      pic_w = width*fill_ratio, pic_h = pic_w*원본 종횡비(ph/pw, 비율 보존·제한 없음).
      max_total_h(현재 페이지 남은 가용 높이)가 주어지고 photo_row_h+cap_row_h가 이를 넘으면
      원본 종횡비를 유지한 채 pic_h·pic_w를 함께 축소한다(사진만 가운데 정렬로 축소, 틀 폭은 유지).
    """
    items = block.get("items") or block.get("photos") or []
    cols = _photo_grid_cols(block)
    total_w = int(block.get("width", 48800))
    if cols == 1:
        col_widths = [total_w]
    elif cols == 2:
        col_widths = [total_w // 2, total_w - (total_w // 2)]
    else:
        w3 = total_w // 3
        col_widths = [w3, w3, total_w - 2 * w3]

    min_cw = min(col_widths)
    fill_ratio = float(block.get("fill_ratio", PHOTO_FILL_TARGET))
    fill_ratio = max(PHOTO_FILL_MIN, min(PHOTO_FILL_MAX, fill_ratio))
    base_pic_w = int(round(min_cw * fill_ratio))   # v7.0.4: 축소 전 기본 폭(1칸이면 48,800×0.955=46,604)
    pic_w = base_pic_w

    # 첨부 사진들의 원본 종횡비 확인 (같은 틀 내 동일 크기)
    aspects = []
    loaded = []
    for idx in range(cols):
        it = items[idx] if idx < len(items) else {}
        if isinstance(it, str):
            it = {"path": it, "caption": ""}
        p_path = it.get("path") or it.get("file") or ""
        cap = str(it.get("caption", "")).strip()
        if cap and not (cap.startswith("<") and cap.endswith(">")):
            cap = f"<{cap}>"
        elif not cap:
            cap = "<사진 설명>"
        info = None
        if p_path and os.path.exists(p_path):
            raw, ext, mime, pw, ph = _read_image_info(p_path)
            info = {"raw": raw, "ext": ext, "mime": mime, "px_w": pw, "px_h": ph, "orig_name": os.path.basename(p_path)}
            aspects.append(ph / float(pw))
        loaded.append({"path": p_path, "caption": cap, "img": info})

    asp = None
    if block.get("height_hu"):
        pic_h = int(block["height_hu"])
    else:
        if block.get("aspect"):
            asp = float(block["aspect"])
        elif aspects:
            asp = sum(aspects) / len(aspects)
        else:
            asp = 0.75 if cols == 1 else 0.62
        if cols == 1:
            asp = max(0.2, min(4.0, asp))      # v7.0.3: 1칸 단독 틀은 원본 종횡비 그대로(찌그러짐 방지)
        else:
            asp = max(0.45, min(1.35, asp))
        pic_h = int(round(pic_w * asp))

    photo_row_h = int(round(pic_h / fill_ratio))
    cap_row_h = int(block.get("caption_height_hu", PHOTO_CAPTION_H))
    total_h = photo_row_h + cap_row_h + 600
    fit_shrunk = False
    if cols == 1 and max_total_h is not None and total_h > int(max_total_h):
        # v7.0.3: 페이지 넘김 방지 — 남은 가용 높이 안으로 셀 높이를 줄이고, 원본 종횡비 유지 위해 pic_w·pic_h를 함께 축소
        if asp is None:
            asp = (sum(aspects) / len(aspects)) if aspects else (pic_h / float(pic_w) if pic_w > 0 else 0.75)
        avail_row_h = int(max_total_h) - cap_row_h - 600
        if avail_row_h > 0 and asp > 0:
            photo_row_h = avail_row_h
            pic_h = int(round(photo_row_h * fill_ratio))
            pic_w = max(1, int(round(pic_h / asp)))
            total_h = photo_row_h + cap_row_h + 600
        else:
            # 남은 공간이 없을 정도로 작음 → 축소 불가(pic_h=0) 표시 → 배치 루프가 다음 쪽으로 넘김
            photo_row_h = 0
            pic_h = 0
            total_h = cap_row_h + 600
        fit_shrunk = True
    shrink_ratio = (pic_w / float(base_pic_w)) if base_pic_w > 0 else 1.0   # v7.0.4: 기본 폭 대비 축소율
    return {
        "cols": cols,
        "col_widths": col_widths,
        "total_w": sum(col_widths),
        "pic_w": pic_w,
        "pic_h": pic_h,
        "base_pic_w": base_pic_w,
        "shrink_ratio": round(shrink_ratio, 4),
        "photo_row_h": photo_row_h,
        "cap_row_h": cap_row_h,
        "total_h": total_h,
        "fill_ratio": fill_ratio,
        "aspect": asp,
        "fit_shrunk": fit_shrunk,
        "max_total_h": max_total_h,
        "items": loaded,
    }

def _block_key(b: dict) -> str:
    return json.dumps({k: v for k, v in b.items() if not k.startswith("_")}, sort_keys=True,
                      ensure_ascii=False, default=str)

@lru_cache(maxsize=20000)
def _table_height_cached(bkey: str, tbl_ratio: int) -> int:
    b = json.loads(bkey)
    lay = _compute_table_layout(b["headers"], b["rows"], b["widths"],
                               float(b.get("font_size_pt", 12.0)), bool(b.get("compact", False)),
                               tbl_ratio, rebalance=False)
    return lay["total_h"]

def _estimate_table_height_block(block: dict, tbl_ratio: int) -> int:
    return _table_height_cached(_block_key(block), int(tbl_ratio))

@lru_cache(maxsize=100000)
def _block_lines_cached(bt: str, text: str) -> int:
    if bt == "h1":
        return len(_estimate_runs_line_starts(_build_h1_runs(text), 48800, 0))
    if bt == "h2":
        return len(_estimate_runs_line_starts(_build_h2_runs(text), 48800, 2770))
    if bt == "body":
        return len(_estimate_runs_line_starts(_build_body_runs_hm(text), 48800, 3870))
    if bt == "note":
        return len(_estimate_runs_line_starts(_build_note_runs(text), 48800, 4800))
    return 1

@lru_cache(maxsize=200000)
def _estimate_block_height_cached(bkey: str, line_sp: int, tbl_ratio: int, h1_gap_pt: int) -> int:
    block = json.loads(bkey)
    sp_factor = (line_sp - 100) / 100.0
    bt = block["type"]
    if bt == "h1":
        lines = _block_lines_cached(bt, block["text"])
        return lines * (1700 + int(1700 * sp_factor)) + (h1_gap_pt * 100)
    elif bt == "h2":
        lines = _block_lines_cached(bt, block["text"])
        return lines * (1500 + int(1500 * sp_factor))
    elif bt == "body":
        lines = _block_lines_cached(bt, block["text"])
        return lines * (1400 + int(1400 * sp_factor))
    elif bt == "note":
        lines = _block_lines_cached(bt, block["text"])
        return lines * (1300 + int(1300 * sp_factor))
    elif bt == "table":
        return _table_height_cached(bkey, int(tbl_ratio))
    elif bt == "photo_grid":
        if _photo_grid_cols(block) == 1:
            # v7.0.3: 1칸 단독 틀(사진 1장)은 한 쪽에 들어가는 최대 높이로 제한 (페이지 넘침 방지)
            return min(_compute_photo_grid_layout(block)["total_h"], PHOTO_SINGLE_PAGE_MAX_TOTAL_H)
        return _compute_photo_grid_layout(block)["total_h"]
    return 2400

def _estimate_block_height(block: dict, line_sp: int, tbl_ratio: int, h1_gap_pt: int = 0) -> int:
    return _estimate_block_height_cached(_block_key(block), int(line_sp), int(tbl_ratio), int(h1_gap_pt))

def _group_atomic_units(blocks: list, split_by_h2: bool = False) -> list:
    """
    원자 유닛 생성:
    - split_by_h2=False: □(h1) 단위로 묶되, 단일 □가 한 페이지 안전 높이를 넘을 때만 ㅇ(h2) 분할
    - split_by_h2=True: 공백 당겨주기(Auto-Pullback)용으로 ㅇ(h2) 단위로 세분화하여 빈 공간 최소화
    """
    h1_groups = []
    cur_h1 = []
    for b in blocks:
        if b["type"] == "h1" and cur_h1:
            h1_groups.append(cur_h1)
            cur_h1 = [b]
        else:
            cur_h1.append(b)
    if cur_h1:
        h1_groups.append(cur_h1)

    atomic_units = []
    for grp in h1_groups:
        est_h = sum(_estimate_block_height(b, 195, 80) for b in grp)
        if not split_by_h2 and est_h <= int(PAGE_USABLE_H * MAX_SAFE_FILL):
            atomic_units.append({"level": "h1", "blocks": grp})
        else:
            sub_grp = []
            has_split = False
            for b in grp:
                if b["type"] == "h2" and sub_grp and any(x["type"] == "h2" for x in sub_grp):
                    atomic_units.append({"level": "h1" if not has_split else "h2", "blocks": sub_grp})
                    sub_grp = [b]
                    has_split = True
                else:
                    sub_grp.append(b)
            if sub_grp:
                atomic_units.append({"level": "h1" if not has_split else "h2", "blocks": sub_grp})
    return atomic_units

def _is_pre_table_idx(blocks: list, bi: int) -> bool:
    return (
        bi + 1 < len(blocks)
        and blocks[bi + 1]["type"] == "table"
        and blocks[bi]["type"] in ("h1", "h2", "body", "note")
    )

def _photo_single_max_for(running_h: int, next_is_h2: bool = False, tbl_bottom_pt: int = 0) -> int:
    """v7.0.3: 1칸 단독 틀(photo_grid cols=1)이 현재 페이지 남은 높이 안에서 차지할 수 있는 최대 total_h."""
    cap = int(PAGE_USABLE_H * MAX_SAFE_FILL)
    post_gap = max(tbl_bottom_pt, H2_AFTER_TABLE_GAP_PT) * 100 if next_is_h2 else 0
    return cap - int(running_h) - PHOTO_HOST_OVERHEAD_H - PHOTO_SINGLE_FIT_MARGIN - post_gap

def _calc_blocks_height_on_page(blocks: list, line_sp: int, tbl_ratio: int, h1_gap_pt: int,
                                is_first_page: bool = False, pre_tbl_sp: int = None,
                                tbl_bottom_pt: int = 0, base_header_h: int = 0) -> int:
    """페이지 블록 총 높이(HWPUNIT) 추정 (base_header_h = 제목·요약 박스 등 페이지 머리 높이 포함).
    v7.0.3: 1칸 단독 사진틀(photo_grid cols=1)은 페이지 남은 높이 안에서 축소되므로
    min(원본 비례 높이, 남은 가용 높이)로 계산 — 남은 높이가 최소 임계치(PHOTO_SINGLE_MIN_TOTAL_H) 미만이면
    다음 쪽으로 넘어가도록 쪽 상한을 넘는 값(cap+1)을 돌려준다."""
    total = int(base_header_h)
    for bi, b in enumerate(blocks):
        bt = b["type"]
        # 1쪽 첫 □ 및 같은 페이지 내 2번째 이후 □에 h1_gap_pt(5~13pt) 적용 (2쪽 이상 첫 줄 □는 0pt)
        use_h1_gap = (bt == "h1") and ((is_first_page and bi == 0) or bi > 0)
        gap = h1_gap_pt if use_h1_gap else 0
        eff_sp = line_sp
        if pre_tbl_sp is not None and _is_pre_table_idx(blocks, bi):
            b_lines = _get_block_lines_count(b)
            min_allowed = PRE_TBL_SP_MIN_1L if b_lines <= 1 else PRE_TBL_SP_MIN_2L
            eff_sp = min(line_sp, max(min_allowed, pre_tbl_sp))
        if bt == "photo_grid" and _photo_grid_cols(b) == 1:
            # v7.0.3: 1칸 단독 틀 — 남은 페이지 높이에 맞춰 유연하게(원본보다 커지지 않음)
            next_is_h2 = (bi + 1 < len(blocks) and blocks[bi + 1]["type"] == "h2"
                          and str(blocks[bi + 1].get("page_break", "0")) != "1")
            # 뒤따르는 블록(같은 쪽에 이어질 내용)이 차지할 높이는 남겨 두고 사진 높이를 정한다
            tail_h = 0
            if bi + 1 < len(blocks):
                tail_h = _calc_blocks_height_on_page(
                    blocks[bi + 1:], line_sp, tbl_ratio, h1_gap_pt,
                    is_first_page=True, pre_tbl_sp=pre_tbl_sp,
                    tbl_bottom_pt=tbl_bottom_pt, base_header_h=0
                )
            desired = _compute_photo_grid_layout(b)["total_h"]
            allowed = _photo_single_max_for(total, next_is_h2=next_is_h2, tbl_bottom_pt=tbl_bottom_pt) - tail_h
            if allowed >= desired:
                total += desired + tail_h
                if next_is_h2:
                    total += max(tbl_bottom_pt, H2_AFTER_TABLE_GAP_PT) * 100
                return total
            elif allowed >= PHOTO_SINGLE_MIN_TOTAL_H:
                total += allowed + tail_h
                if next_is_h2:
                    total += max(tbl_bottom_pt, H2_AFTER_TABLE_GAP_PT) * 100
                return total
            else:
                # 남은 공간이 너무 작아 다음 쪽으로 넘겨야 함 → 쪽 상한 초과로 표시
                return int(PAGE_USABLE_H * MAX_SAFE_FILL) + 1
            continue
        total += _estimate_block_height(b, eff_sp, tbl_ratio, h1_gap_pt=gap)
        if bt in ("table", "photo_grid"):
            next_is_h2 = (bi + 1 < len(blocks) and blocks[bi + 1]["type"] == "h2"
                          and str(blocks[bi + 1].get("page_break", "0")) != "1")
            if next_is_h2:
                total += max(tbl_bottom_pt, H2_AFTER_TABLE_GAP_PT) * 100
            elif bt == "table" and tbl_bottom_pt > 0:
                total += tbl_bottom_pt * 100
    return total

def _tune_page_params_to_target(blocks: list, base_header_h: int, tbl_ratio: int,
                                is_first_page: bool, sp_lo: int, sp_hi: int,
                                target_fill: float = TARGET_MID_FILL) -> dict:
    """
    단일 중간 페이지를 목표 채움률(94%, 안전 상한 94.8%)에 맞추기 위해
    1순위: 페이지 줄간격(190~230%, 페이지 간 편차 20%p 이내)
    2순위: □ 위 간격(5~13pt) 및 표 아래 여백(0~2pt)
    3순위: 표 바로 위 문단 축소(1줄 160%, 2줄 175% 하한 — 축소만 허용)
    순서로 최적 조합을 탐색합니다.
    """
    target_h = int(PAGE_USABLE_H * target_fill)
    max_h = int(PAGE_USABLE_H * MAX_SAFE_FILL)
    has_tbl = any(b["type"] == "table" for b in blocks)
    has_pre_tbl = any(_is_pre_table_idx(blocks, bi) for bi in range(len(blocks)))
    has_h1_gap = any((b["type"] == "h1") and ((is_first_page and bi == 0) or bi > 0) for bi, b in enumerate(blocks))

    best = None
    best_cost = 1e18

    # 단계별 후보 탐색: 먼저 pre_tbl_sp=None(축소 미사용)으로 1·2순위 탐색, 넘치면 3순위(pre_tbl_sp 축소) 허용
    pre_sp_cands = [None]
    if has_pre_tbl:
        pre_sp_cands += [185, 180, 175, 170, 165, 160]
    h1_cands = list(range(H1_GAP_MIN_PT, H1_GAP_MAX_PT + 1)) if has_h1_gap else [8]
    tbl_bot_cands = [0, 1, 2] if has_tbl else [0]

    for pre_sp in pre_sp_cands:
        for sp in range(sp_lo, sp_hi + 1):
            if pre_sp is not None and pre_sp >= sp:
                continue
            for h1_gap in h1_cands:
                for tb_pt in tbl_bot_cands:
                    used = _calc_blocks_height_on_page(
                        blocks, sp, tbl_ratio, h1_gap,
                        is_first_page=is_first_page,
                        pre_tbl_sp=pre_sp,
                        tbl_bottom_pt=tb_pt,
                        base_header_h=base_header_h
                    )
                    if used > max_h:
                        continue
                    diff = abs(used - target_h)
                    # 우선순위 페널티: 목표(94%) 근접 최우선 + 3순위(표 위 축소)는 필요 시에만 사용 + 자연스러운 기본값 선호
                    cost = diff * 1.0
                    if used < int(PAGE_USABLE_H * 0.93):
                        cost += (int(PAGE_USABLE_H * 0.93) - used) * 2.5
                    if pre_sp is not None:
                        cost += 220.0 + (sp - pre_sp) * 1.5
                    cost += abs(h1_gap - 8) * 12.0
                    cost += tb_pt * 18.0
                    cost += abs(sp - 205) * 2.0
                    if cost < best_cost:
                        best_cost = cost
                        best = {
                            "line_sp": sp,
                            "h1_gap_pt": h1_gap,
                            "pre_tbl_sp": pre_sp,
                            "tbl_bottom_pt": tb_pt,
                            "used_h": used,
                            "fill_pct": round((used / PAGE_USABLE_H) * 100, 1)
                        }
        # 축소 없이 93.0~94.8% 달성했으면 3순위(표 위 축소) 생략
        if pre_sp is None and best is not None and best["used_h"] >= int(PAGE_USABLE_H * 0.93):
            break

    if best is None:
        # 상한 초과 시 최소 높이 조합 반환
        min_pre = PRE_TBL_SP_MIN_1L if has_pre_tbl else None
        used = _calc_blocks_height_on_page(
            blocks, sp_lo, tbl_ratio, H1_GAP_MIN_PT,
            is_first_page=is_first_page, pre_tbl_sp=min_pre, tbl_bottom_pt=0,
            base_header_h=base_header_h
        )
        best = {
            "line_sp": sp_lo,
            "h1_gap_pt": H1_GAP_MIN_PT,
            "pre_tbl_sp": min_pre,
            "tbl_bottom_pt": 0,
            "used_h": used,
            "fill_pct": round((used / PAGE_USABLE_H) * 100, 1)
        }
    return best

def _optimize_all_page_configs(pages: list, summary_text: str, tbl_ratio: int,
                               base_h1_gap_pt: int = 8) -> list:
    """
    모든 페이지에 대해 [sp_lo, sp_lo + 20] (190~230% 범위, 최대 20%p 편차) 윈도우를 탐색하여
    마지막 페이지를 제외한 모든 중간 페이지가 94% 채움률에 가장 가깝게 수렴하는 페이지별 설정 리스트 반환.
    """
    n_pages = len(pages)
    if n_pages == 0:
        return []
    summary_h = _estimate_summary_height(summary_text)
    page1_header_h = 9415 + (summary_h + 1480)

    if n_pages == 1:
        used = _calc_blocks_height_on_page(pages[0], 200, tbl_ratio, base_h1_gap_pt, is_first_page=True, base_header_h=page1_header_h)
        if used > int(PAGE_USABLE_H * MAX_SAFE_FILL):
            cfg = _tune_page_params_to_target(pages[0], page1_header_h, tbl_ratio, True, LINE_SP_MIN, LINE_SP_MAX)
        else:
            cfg = {
                "line_sp": 200,
                "h1_gap_pt": base_h1_gap_pt,
                "pre_tbl_sp": None,
                "tbl_bottom_pt": 0,
                "used_h": used,
                "fill_pct": round((used / PAGE_USABLE_H) * 100, 1),
            }
        return [cfg]

    best_configs = None
    best_total_score = 1e18

    # [w_lo, w_lo + 20] 슬라이딩 윈도우로 페이지 간 줄간격 편차 ≤ 20%p 원천 보장
    for w_lo in range(LINE_SP_MIN, LINE_SP_MAX - LINE_SP_MAX_DIFF + 1, 2):
        w_hi = w_lo + LINE_SP_MAX_DIFF
        mid_cfgs = []
        total_err = 0.0
        overflow_cnt = 0
        for pi in range(n_pages - 1):
            hdr_h = page1_header_h if pi == 0 else 0
            c = _tune_page_params_to_target(pages[pi], hdr_h, tbl_ratio, (pi == 0), w_lo, w_hi, TARGET_MID_FILL)
            mid_cfgs.append(c)
            if c["used_h"] > int(PAGE_USABLE_H * MAX_SAFE_FILL):
                overflow_cnt += 1
                total_err += (c["used_h"] - int(PAGE_USABLE_H * MAX_SAFE_FILL)) * 10.0
            else:
                total_err += abs(c["used_h"] - int(PAGE_USABLE_H * TARGET_MID_FILL))
                if c["fill_pct"] < 93.0:
                    total_err += (93.0 - c["fill_pct"]) * 1200.0

        # 마지막 본문 페이지: 94% 채움 제외, 단 앞 페이지들과 편차 ≤ 20%p 유지하며 200% 근접
        used_sps = [c["line_sp"] for c in mid_cfgs]
        min_sp_used, max_sp_used = min(used_sps), max(used_sps)
        last_lo = max(LINE_SP_MIN, max_sp_used - LINE_SP_MAX_DIFF)
        last_hi = min(LINE_SP_MAX, min_sp_used + LINE_SP_MAX_DIFF)
        last_sp = max(last_lo, min(last_hi, 200))
        last_used = _calc_blocks_height_on_page(pages[-1], last_sp, tbl_ratio, base_h1_gap_pt, is_first_page=False)
        if last_used > int(PAGE_USABLE_H * MAX_SAFE_FILL):
            last_cfg = _tune_page_params_to_target(pages[-1], 0, tbl_ratio, False, last_lo, last_hi, 0.90)
        else:
            last_cfg = {
                "line_sp": last_sp,
                "h1_gap_pt": base_h1_gap_pt,
                "pre_tbl_sp": None,
                "tbl_bottom_pt": 0,
                "used_h": last_used,
                "fill_pct": round((last_used / PAGE_USABLE_H) * 100, 1)
            }

        all_cfgs = mid_cfgs + [last_cfg]
        # 자연스러운 윈도우(200~220 중심) 소폭 선호
        score = total_err + overflow_cnt * 100000.0 + abs((w_lo + w_hi) / 2.0 - 208.0) * 10.0
        if score < best_total_score:
            best_total_score = score
            best_configs = all_cfgs

    return best_configs

def _normalize_page_break_ownership(blocks: list) -> tuple:
    """v6.7: page_break='1'은 □(1순위)·○(2순위) 블록에만 허용한다.
    body(－)/note/table에 붙은 강제 쪽나눔은 직전 □로 이동하고(직전 □가 없으면 직전 ○로),
    이동 내역을 반환한다."""
    out = copy.deepcopy(blocks)
    moves = []
    for i, b in enumerate(out):
        if str(b.get("page_break", "0")) != "1":
            continue
        if b.get("type") in PAGE_BREAK_LEVELS:
            continue
        tgt = None
        for j in range(i - 1, -1, -1):
            if out[j].get("type") == "h1":
                tgt = j
                break
        if tgt is None:
            for j in range(i - 1, -1, -1):
                if out[j].get("type") == "h2":
                    tgt = j
                    break
        b.pop("page_break", None)
        if tgt is not None:
            out[tgt]["page_break"] = "1"
            moves.append({
                "from_index": i, "from_type": b.get("type"), "from_text": str(b.get("text", ""))[:50],
                "to_index": tgt, "to_type": out[tgt].get("type"), "to_text": str(out[tgt].get("text", ""))[:50],
            })
    return out, moves

def _split_blocks_by_forced_page_break(blocks: list) -> list:
    """입력 블록의 page_break='1' 속성을 강제 페이지 경계(섹션)로 먼저 분할합니다.
    v6.7: 쪽바뀜은 □/○ 시작 블록으로만 정규화한 뒤 분할한다."""
    blocks, _ = _normalize_page_break_ownership(blocks)
    sections = []
    cur = []
    for b in blocks:
        if str(b.get("page_break", "0")) == "1" and cur:
            sections.append(cur)
            cur = [b]
        else:
            cur.append(b)
    if cur:
        sections.append(cur)
    return sections

def _optimize_pagination_and_spacing(blocks: list, summary_text: str, tbl_ratio: int, target_max_pages: int = 3, h1_gap_pt: int = 8) -> tuple:
    """
    강제 page_break='1' 경계를 먼저 존중한 뒤, 각 강제 섹션 내부에서
    □ 단위 우선 배치와 ㅇ 단위 당겨주기(Pullback) 배치를 시뮬레이션합니다.
    (단일 강제 섹션이 한 페이지를 초과하면 블록 단위로 자동 추가 분할하여 오버플로우 원천 차단)
    """
    blocks, _ = _normalize_page_break_ownership(blocks)
    summary_h = _estimate_summary_height(summary_text)
    page1_header_h = 9415 + (summary_h + 1480)
    forced_sections = _split_blocks_by_forced_page_break(blocks)

    def _split_oversized_unit(u_blocks, line_sp, gap_pt, start_h, cap_h):
        """v6.7: 쪽 분할은 ○(h2) 시작 경계에서만 허용(－ 레벨 중간 분할 금지).
        한 페이지를 넘는 유닛에서 ○ 경계로도 수납이 안 되면 통째로 유지한다."""
        cap = int(cap_h * MAX_SAFE_FILL)
        cuts = [i for i in range(1, len(u_blocks)) if u_blocks[i]["type"] == "h2"]
        if not cuts:
            return [list(u_blocks)]
        chunks = []
        cur = []
        cur_h = start_h
        for bi, b in enumerate(u_blocks):
            bh = _estimate_block_height(
                b, line_sp, tbl_ratio,
                h1_gap_pt=(gap_pt if (b["type"] == "h1" and (cur or bi > 0)) else 0)
            )
            if cur and bi in cuts and (cur_h + bh > cap):
                chunks.append(cur)
                cur = [b]
                cur_h = bh
            else:
                cur.append(b)
                cur_h += bh
        if cur:
            chunks.append(cur)
        return chunks

    def pack_with(split_mode, line_sp, gap_pt):
        pages = []
        cap_h = PAGE_USABLE_H
        for sec_idx, sec_blocks in enumerate(forced_sections):
            units = _group_atomic_units(sec_blocks, split_by_h2=split_mode)
            cur_page = []
            cur_h = page1_header_h if (sec_idx == 0 and len(pages) == 0) else 0
            for u in units:
                is_first_p = (len(pages) == 0)
                if any(bb["type"] == "photo_grid" and _photo_grid_cols(bb) == 1 for bb in u["blocks"]):
                    # v7.0.3: 1칸 단독 사진틀이 있는 유닛 — 페이지 남은 높이에 맞춰 유연하게 계산(쪽 넘침 방지)
                    uh_if_append = _calc_blocks_height_on_page(
                        u["blocks"], line_sp, tbl_ratio, gap_pt,
                        is_first_page=(bool(cur_page) or is_first_p),
                        base_header_h=cur_h
                    ) - cur_h
                else:
                    uh_if_append = sum(
                        _estimate_block_height(
                            b, line_sp, tbl_ratio,
                            h1_gap_pt=(gap_pt if (b["type"] == "h1" and ((is_first_p and len(cur_page) == 0 and bi == 0) or (len(cur_page) + bi > 0))) else 0)
                        )
                        for bi, b in enumerate(u["blocks"])
                    )
                if cur_page and (cur_h + uh_if_append > int(cap_h * MAX_SAFE_FILL)):
                    pages.append(cur_page)
                    cur_page = []
                    cur_h = 0
                if cur_h + uh_if_append > int(cap_h * MAX_SAFE_FILL) and len(u["blocks"]) > 1:
                    chunks = _split_oversized_unit(u["blocks"], line_sp, gap_pt, cur_h, cap_h)
                    for ci, ch in enumerate(chunks):
                        if ci == 0 and cur_page:
                            cur_page.extend(ch)
                            pages.append(cur_page)
                            cur_page = []
                            cur_h = 0
                        elif ci < len(chunks) - 1:
                            pages.append(ch)
                        else:
                            cur_page = list(ch)
                            cur_h = _calc_blocks_height_on_page(cur_page, line_sp, tbl_ratio, gap_pt, is_first_page=False)
                else:
                    cur_page.extend(u["blocks"])
                    cur_h += uh_if_append
            if cur_page:
                pages.append(cur_page)
        return pages

    best_score = -1e18
    best_pages = []
    best_configs = []
    best_mode = "h1_clean"
    seen_layouts = set()

    for split_mode in (False, True):
        for gap_pt in (5, 8, 11):
            for sp in range(LINE_SP_MIN, LINE_SP_MAX + 1, 5):
                packed_pages = pack_with(split_mode, sp, gap_pt)
                sig = tuple(len(pg) for pg in packed_pages)
                if sig in seen_layouts:
                    continue
                seen_layouts.add(sig)

                page_cfgs = _optimize_all_page_configs(packed_pages, summary_text, tbl_ratio, base_h1_gap_pt=h1_gap_pt)
                n_pages = len(packed_pages)
                score = 0.0
                if n_pages <= target_max_pages:
                    score += 1000.0 - n_pages * 140.0
                else:
                    score -= (n_pages - target_max_pages) * 700.0
                # v6.7: 쪽바뀜 1순위 □ — □ 기준(h1_clean) 배치를 우선하고 ○ 시작 페이지는 감점
                if not split_mode:
                    score += 300.0
                for pgi in range(1, len(packed_pages)):
                    if packed_pages[pgi] and packed_pages[pgi][0]["type"] == "h2":
                        score -= 160.0

                for idx, cfg in enumerate(page_cfgs):
                    f = cfg.get("fill_pct", 0.0) / 100.0
                    if f > MAX_SAFE_FILL:
                        score -= (f - MAX_SAFE_FILL) * 6000.0
                    elif idx < n_pages - 1:
                        # 94% 타겟 근접도 평가
                        score += 300.0 - abs(f - TARGET_MID_FILL) * 2800.0
                        if f < 0.92:
                            score -= (0.92 - f) * 2500.0
                    else:
                        score += f * 80.0

                if score > best_score:
                    best_score = score
                    best_pages = packed_pages
                    best_configs = page_cfgs
                    best_mode = "h2_pullback" if split_mode else "h1_clean"

    primary_sp = best_configs[0]["line_sp"] if best_configs else 200
    primary_gap = best_configs[0]["h1_gap_pt"] if best_configs else h1_gap_pt
    return best_pages, primary_sp, best_mode, primary_gap, best_configs

# ---------------------------------------------------------
# 5. 생성된 HWPX 자체 실행·파싱 검증기 (Self-Verification)
# ---------------------------------------------------------
def verify_hwpx_file(hwpx_path: str) -> dict:
    """
    생성된 .hwpx 파일을 직접 열어 XML 구조, 페이지별 줄간격(190~230%, 편차 ≤ 20%p),
    □ 위 간격(5~13pt), 표 위 축소·표 아래 2pt, 괄호 서식, 단위 띄어쓰기,
    레벨별 줄 수, 제목 고립, 요약 박스 2줄, 페이지별 실제 점유율(중간 94% 목표)을 검증합니다.
    """
    with zipfile.ZipFile(hwpx_path, "r") as zf:
        infos = zf.infolist()
        first_is_stored_mime = (infos[0].filename == "mimetype" and infos[0].compress_type == zipfile.ZIP_STORED)
        has_prv_img = any("PrvImage.png" in i.filename for i in infos)
        h_root = ET.fromstring(zf.read("Contents/header.xml"))
        s_root = ET.fromstring(zf.read("Contents/section0.xml"))
        ET.fromstring(zf.read("settings.xml"))

    HC = f"{{{NAMESPACES['hc']}}}"
    # 모든 paraPr의 lineSpacing, prev, next, keepWithNext, indent 맵 구축
    pp_meta = {}
    for pp in h_root.findall(f".//{HH}paraPr"):
        pid = pp.attrib.get("id")
        ls = pp.find(f".//{HH}lineSpacing")
        prev_el = pp.find(f".//{HC}prev")
        next_el = pp.find(f".//{HC}next")
        bs = pp.find(f"{HH}breakSetting")
        al = pp.find(f"{HH}align")
        it_el = pp.find(f".//{HC}intent")
        pp_meta[pid] = {
            "line_sp": int(ls.attrib.get("value", "200")) if ls is not None else 200,
            "prev_hu": int(prev_el.attrib.get("value", "0")) if prev_el is not None else 0,
            "next_hu": int(next_el.attrib.get("value", "0")) if next_el is not None else 0,
            "keep_next": (bs.attrib.get("keepWithNext") == "1") if bs is not None else False,
            "align": al.attrib.get("horizontal") if al is not None else None,
            "intent": int(it_el.attrib.get("value", "0")) if it_el is not None else 0,
            # v7.0.5: 비라틴 단어 줄바꿈 설정(표 셀은 KEEP_WORD 강제 확인)
            "break_non_latin": bs.attrib.get("breakNonLatinWord") if bs is not None else None,
            "break_latin": bs.attrib.get("breakLatinWord") if bs is not None else None,
        }
    char_meta = {}
    for cp in h_root.findall(f".//{HH}charPr"):
        ratio_el = cp.find(f"{HH}ratio")
        sp_el = cp.find(f"{HH}spacing")
        char_meta[cp.attrib.get("id")] = {
            "height": int(cp.attrib.get("height", "0")),
            "ratio": int(ratio_el.attrib.get("hangul", "0")) if ratio_el is not None else 0,
            "spacing": int(sp_el.attrib.get("hangul", "0")) if sp_el is not None else 0,
        }

    actual_line_sp = pp_meta.get("27", {}).get("line_sp", 200)
    actual_h1_gap_pt = round(pp_meta.get("32", {}).get("prev_hu", 0) / 100)

    ps = s_root.findall(f"{HP}p")
    pages_metrics = []
    cur_h = 0
    cur_p_idx = 1
    cur_page_body_sps = []
    in_ref = False
    ref_h = 0
    ref_page_h = 0
    ref_pages_metrics = []
    line_violations = []
    unit_violations = []
    orphan_heading_violations = []
    paren_style_ok = True
    summary_lines = 0
    level_numeral_violations = []
    short_tail_line_violations = []
    if len(ps) > 1:
        sum_tc = ps[1].find(f".//{HP}tc")
        if sum_tc is not None:
            sum_txt = "".join((t.text or "") for t in sum_tc.findall(f".//{HP}t")).strip()
            summary_lines = len(_estimate_summary_line_starts(sum_txt)) if sum_txt else 0
    prev_body_p_info = None
    # v6.7 검증 상태
    page_start_levels = []
    page_break_at_body_violations = []
    h1_gaps = []
    concise_style_violations = []
    body_ratio_spacing_violations = []
    body_per_h2_violations = []
    cur_h2_info = None
    cur_h2_body_cnt = 0
    ref_h1_gaps = []
    ref_title_style_ok = True
    ref_title_issues = []
    h2_after_table_gaps = []
    prev_top_level = {"level": None, "next_hu": 0, "is_content_table": False}
    # v7.0 / v7.0.1 검증 상태
    hangul_3line_risk_violations = []
    single_line_bullet_fill_details = []
    single_line_bullet_fill_violations = []
    h2_quantified_violations = []
    h2_total_cnt = 0
    h2_quantified_cnt = 0

    def _classify_level(p_el, full_txt):
        tbl = p_el.find(f".//{HP}tbl")
        if tbl is not None:
            return "table"
        s = full_txt.lstrip()
        if s.startswith("□"):
            return "h1"
        if s.startswith("ㅇ"):
            return "h2"
        if s.startswith("－"):
            return "body"
        if s.startswith("※"):
            return "note"
        return "other"

    for pi, p in enumerate(ps):
        tbl = p.find(f".//{HP}tbl")
        if tbl is not None:
            t_texts = [t.text or "" for t in tbl.findall(f".//{HP}t")]
            if t_texts and t_texts[0].strip() == "참고자료":
                in_ref = True

        # v6.7: 쪽바뀜 레벨 검사 — 1순위 □(h1), 2순위 ○(h2)만 허용(참고자료 배너는 예외)
        if pi > 0 and p.attrib.get("pageBreak") == "1":
            _pb_txt = "".join((tt.text or "") for tt in p.iter(f"{HP}t")).strip()
            _pb_lvl = _classify_level(p, _pb_txt)
            if tbl is not None and _pb_txt.startswith("참고자료"):
                _pb_lvl = "ref_banner"
            if _pb_lvl not in ("h1", "h2", "ref_banner"):
                page_break_at_body_violations.append({
                    "page": cur_p_idx + 1, "level": _pb_lvl, "text": _pb_txt[:60],
                    "where": "reference" if in_ref else "body"
                })
            if not in_ref:
                page_start_levels.append({"page": cur_p_idx + 1, "level": _pb_lvl, "text": _pb_txt[:50]})

        if not in_ref and pi > 0 and p.attrib.get("pageBreak") == "1":
            if prev_body_p_info and prev_body_p_info["level"] in ("h1", "h2"):
                orphan_heading_violations.append({
                    "page": cur_p_idx,
                    "level": "h1(□)" if prev_body_p_info["level"] == "h1" else "h2(ㅇ)",
                    "text": prev_body_p_info["text"][:50]
                })
            pg_sp = max(cur_page_body_sps) if cur_page_body_sps else actual_line_sp
            pages_metrics.append({
                "page": cur_p_idx,
                "used_hwpunit": cur_h,
                "cap_hwpunit": PAGE_USABLE_H,
                "fill_percent": round((cur_h / PAGE_USABLE_H) * 100, 1),
                "line_spacing": pg_sp
            })
            cur_p_idx += 1
            cur_h = 0
            cur_page_body_sps = []

        # v7.0.2: 참고자료가 2쪽 이상일 때 쪽바뀜(pageBreak=1)마다 참고자료 페이지 높이를 확정
        if in_ref and pi > 0 and p.attrib.get("pageBreak") == "1" and ref_page_h > 0:
            ref_pages_metrics.append({
                "page": len(ref_pages_metrics) + 1,
                "used_hwpunit": ref_page_h,
                "cap_hwpunit": PAGE_USABLE_H,
                "fill_percent": round((ref_page_h / PAGE_USABLE_H) * 100, 1)
            })
            ref_page_h = 0

        lsa = p.find(f"{HP}linesegarray")
        p_h = 0
        seg_cnt = 0
        if lsa is not None:
            segs = lsa.findall(f"{HP}lineseg")
            seg_cnt = len(segs)
            for s in segs:
                p_h += int(s.attrib.get("vertsize", "0")) + int(s.attrib.get("spacing", "0"))

        pp_id = p.attrib.get("paraPrIDRef", "")
        meta = pp_meta.get(pp_id, {"line_sp": 200, "prev_hu": 0, "next_hu": 0})

        if not in_ref:
            cur_h += p_h
            if pi >= 1:  # v6.7: 요약 박스 문단(pi=1)의 next(첫 □ 위 간격)도 포함
                cur_h += meta["prev_hu"] + meta["next_hu"]
        else:
            ref_h += p_h
            ref_page_h += p_h

        runs = p.findall(f"{HP}run")
        full_txt = "".join((r.find(f"{HP}t").text or "") for r in runs if r.find(f"{HP}t") is not None)
        lvl = _classify_level(p, full_txt)

        # v6.7: □ 위 간격(5~13pt, 첫 □ 포함) 및 표 바로 뒤 □ 간격 기록
        if not in_ref and pi >= 2 and lvl == "h1" and p.attrib.get("pageBreak") != "1":
            _prev_next = prev_top_level["next_hu"] if prev_top_level["level"] == "table" else 0
            _gap_hu = meta["prev_hu"] + _prev_next
            h1_gaps.append({
                "page": cur_p_idx, "after": prev_top_level["level"],
                "after_table": prev_top_level["level"] == "table",
                "prev_hu": meta["prev_hu"], "prev_next_hu": _prev_next,
                "gap_pt": round(_gap_hu / 100.0, 1), "text": full_txt[:50]
            })
        # v6.9: 참고자료 □ 위 간격(3~5pt, 첫 □ 포함) 기록
        if in_ref and lvl == "h1" and p.attrib.get("pageBreak") != "1":
            _r_prev_next = prev_top_level["next_hu"] if prev_top_level["level"] == "table" else 0
            _r_gap_hu = meta["prev_hu"] + _r_prev_next
            ref_h1_gaps.append({
                "after": prev_top_level["level"],
                "after_ref_banner": bool(prev_top_level.get("is_ref_banner")),
                "gap_pt": round(_r_gap_hu / 100.0, 1),
                "text": full_txt[:50]
            })
        # v6.9: 표·사진틀 바로 뒤 ㅇ(h2) 위 2pt 간격 기록
        if pi >= 2 and lvl == "h2" and p.attrib.get("pageBreak") != "1" and prev_top_level.get("is_content_table"):
            _h2_gap_hu = meta["prev_hu"] + prev_top_level["next_hu"]
            h2_after_table_gaps.append({
                "page": cur_p_idx, "in_ref": in_ref,
                "gap_pt": round(_h2_gap_hu / 100.0, 1),
                "text": full_txt[:50]
            })
        # v6.9: ㅇ당 － 개수 추적 (3개 이내)
        if pi >= 2:
            if lvl in ("h1", "h2"):
                if cur_h2_info is not None and cur_h2_body_cnt > MAX_BODY_PER_H2:
                    body_per_h2_violations.append({
                        "h2": cur_h2_info, "body_count": cur_h2_body_cnt, "limit": MAX_BODY_PER_H2
                    })
                cur_h2_info = full_txt.strip()[:50] if lvl == "h2" else None
                cur_h2_body_cnt = 0
            elif lvl == "body" and cur_h2_info is not None:
                cur_h2_body_cnt += 1

        # v6.7: 개조식 간결화 — 서술형 종결 검사(ㅇ/－/※)
        if lvl in ("h2", "body", "note") and pi >= 2:
            if CONCISE_ENDING_VIOLATION_RE.search(full_txt.strip()):
                concise_style_violations.append({"level": lvl, "text": full_txt.strip()[:60]})

        # v6.8: 본문 계층(□/ㅇ/－/※) 장평 96% · 자간 -4% 검증 (괄호 전용 26/27 제외)
        if not in_ref and pi >= 2 and lvl in ("h1", "h2", "body", "note"):
            for r in runs:
                cid_r = str(r.attrib.get("charPrIDRef", ""))
                t_el = r.find(f"{HP}t")
                if t_el is None or not (t_el.text or "").strip():
                    continue
                if cid_r in ("26", "27"):
                    continue
                cm_b = char_meta.get(cid_r)
                if cm_b and (cm_b["ratio"] != BODY_RATIO or cm_b["spacing"] != BODY_SPACING):
                    body_ratio_spacing_violations.append({
                        "level": lvl, "charPr": cid_r,
                        "ratio": cm_b["ratio"], "spacing": cm_b["spacing"],
                        "text": (t_el.text or "")[:40]
                    })

        if not in_ref and pi >= 2 and lvl in ("h1", "h2", "body", "note"):
            # 표 바로 위 독립 축소 문단(< 190%)은 페이지 기본 줄간격 집계에서 제외
            if meta["line_sp"] >= LINE_SP_MIN:
                cur_page_body_sps.append(meta["line_sp"])

        if re.search(r'\d\s*(천|만|억|조)\s+(원대|원|주)', full_txt):
            unit_violations.append(full_txt[:60])

        # v6.5: 런 경계를 가로지르는 중첩 괄호 depth 추적 검증 (위양성 제거)
        p_depth = 0
        for r in runs:
            t_el = r.find(f"{HP}t")
            cid_r = r.attrib.get("charPrIDRef")
            if t_el is not None and t_el.text:
                has_unclosed_ahead = ("(" in full_txt and ")" in full_txt)
                for ch in t_el.text:
                    if ch == "(":
                        p_depth += 1
                        if has_unclosed_ahead and cid_r not in ("26", "27", "8", "9", "10", "11", "12", "18", "19"):
                            paren_style_ok = False
                    elif ch == ")" and p_depth > 0:
                        if cid_r not in ("26", "27", "8", "9", "10", "11", "12", "18", "19"):
                            paren_style_ok = False
                        p_depth -= 1
                    elif p_depth > 0 and has_unclosed_ahead:
                        if cid_r not in ("26", "27", "8", "9", "10", "11", "12", "18", "19"):
                            paren_style_ok = False

        if pi >= 2 and not in_ref:
            if lvl == "h1" and seg_cnt > 1:
                line_violations.append({"level": "h1(□)", "lines": seg_cnt, "text": full_txt[:50]})
            elif lvl == "h2" and seg_cnt > 2:
                line_violations.append({"level": "h2(ㅇ)", "lines": seg_cnt, "text": full_txt[:50]})
            elif lvl == "body" and seg_cnt > 2:
                line_violations.append({"level": "body(－)", "lines": seg_cnt, "text": full_txt[:50]})
            prev_body_p_info = {"level": lvl, "pp_id": pp_id, "text": full_txt}

        # v6.6 규칙 1: 레벨 첫머리 표지 숫자/로마자/원문자 금지
        if lvl in ("h1", "h2", "body") and pi >= 2:
            after = re.sub(r'^\s*[□ㅇ－]\s*', '', full_txt)
            if _is_level_numeral_prefixed(after):
                level_numeral_violations.append({"level": lvl, "text": full_txt[:60], "after": after[:30]})

        # v6.6 규칙 2: ㅇ·－·※ 문단의 마지막 줄 자투리(7자 이하 또는 5cm 이하)
        if lvl in ("h2", "body", "note") and seg_cnt >= 2:
            p_runs = []
            for r in runs:
                t_el = r.find(f"{HP}t")
                if t_el is not None:
                    p_runs.append((str(r.attrib.get("charPrIDRef")), t_el.text or ""))
            hang = {"h2": 2770, "body": 3870, "note": 4800}[lvl]
            lines_x = _estimate_runs_lines(p_runs, 48800, hang)
            if len(lines_x) >= 2:
                s, e, w = lines_x[-1]
                if (e - s) <= SHORT_LINE_MAX_CHARS or w <= SHORT_LINE_MAX_WIDTH:
                    short_tail_line_violations.append({
                        "where": "paragraph", "level": lvl, "line_no": len(lines_x),
                        "tail_chars": e - s, "tail_width_hu": w, "text": full_txt[:60]
                    })
                # v7.0.1: ㅇ·－ 2줄 문단의 2째 줄이 90% 초과 시 실제 한글 3줄 밀림 위험 탐지
                if lvl in ("h2", "body") and len(lines_x) == 2:
                    _l2_avail = max(10000, 48800 - hang)
                    _l2_pct = round(lines_x[1][2] * 100.0 / _l2_avail, 1)
                    if _l2_pct > BULLET_LINE2_MAX_FILL_PCT:
                        hangul_3line_risk_violations.append({
                            "level": lvl, "page": cur_p_idx, "in_reference": in_ref,
                            "line2_fill_pct": _l2_pct, "max_allowed_pct": BULLET_LINE2_MAX_FILL_PCT,
                            "text": full_txt.strip()[:60],
                            "advice": "실제 한글에서 3줄 밀림 방지를 위해 2째 줄 채움률을 90% 이하로 간결화"
                        })

        # v7.0 규칙 1: ㅇ(h2)·－(body) 1줄 문단 가로 채움률 ≥ 85%
        #   - 대상: 최상위 문단 중 ㅇ(h2)·－(body)이면서 실제 렌더 줄 수(seg_cnt)==1인 문단만
        #     (2줄 이상 문단·표 셀·제목/요약 박스 제외)
        #   - 가로 채움률 = 엔진 글자 폭 산정(_char_width_for_run: 글꼴·크기·장평·자간 반영) 합 /
        #     문단 첫 줄 가용 폭 48,800 HWPUNIT × 100
        #   - 채우는 방법은 '글을 더 써서(내용 보강)'뿐 — 장평·자간·글자 크기 조정 금지
        if pi >= 2 and lvl in ("h2", "body") and seg_cnt == 1:
            _v70_runs = []
            for _r in runs:
                _t_el = _r.find(f"{HP}t")
                if _t_el is not None:
                    _v70_runs.append((str(_r.attrib.get("charPrIDRef", "")), _t_el.text or ""))
            _v70_hang = 2770 if lvl == "h2" else 3870
            _v70_lines = _estimate_runs_lines(_v70_runs, BULLET_LINE_USABLE_W, _v70_hang)
            if len(_v70_lines) == 1:
                _v70_w = _v70_lines[0][2]
                _v70_fill = round(_v70_w * 100.0 / BULLET_LINE_USABLE_W, 1)
                single_line_bullet_fill_details.append({
                    "level": lvl, "fill_pct": _v70_fill, "width_hu": _v70_w,
                    "page": cur_p_idx, "in_reference": in_ref, "text": full_txt.strip()[:60]
                })
                if _v70_fill < BULLET_SINGLE_LINE_MIN_FILL_PCT:
                    single_line_bullet_fill_violations.append({
                        "level": lvl, "fill_pct": _v70_fill, "width_hu": _v70_w,
                        "page": cur_p_idx, "in_reference": in_ref,
                        "text": full_txt.strip()[:60],
                        "min_required_pct": BULLET_SINGLE_LINE_MIN_FILL_PCT,
                        "advice": BULLET_FILL_ADVICE
                    })
        # v7.0 규칙 2: ㅇ(h2) 계량화·구체화 — 숫자·비율·기간·금액·건수 등 구체적 수치 토큰 포함 여부
        if pi >= 2 and lvl == "h2":
            h2_total_cnt += 1
            if H2_QUANT_TOKEN_RE.search(full_txt):
                h2_quantified_cnt += 1
            else:
                h2_quantified_violations.append({
                    "page": cur_p_idx, "in_reference": in_ref,
                    "text": full_txt.strip()[:60], "advice": H2_QUANT_ADVICE
                })

        _is_ctbl = False
        if tbl is not None:
            try:
                _is_ctbl = int(tbl.attrib.get("id", "0")) >= 1262696000
            except ValueError:
                _is_ctbl = False
        prev_top_level = {"level": lvl, "next_hu": meta["next_hu"], "is_content_table": _is_ctbl, "is_ref_banner": bool(tbl is not None and "".join((t.text or "") for t in tbl.findall(f".//{HP}t")).strip().startswith("참고자료"))}

    if cur_h > 0:
        pg_sp = max(cur_page_body_sps) if cur_page_body_sps else actual_line_sp
        pages_metrics.append({
            "page": cur_p_idx,
            "used_hwpunit": cur_h,
            "cap_hwpunit": PAGE_USABLE_H,
            "fill_percent": round((cur_h / PAGE_USABLE_H) * 100, 1),
            "line_spacing": pg_sp
        })
    # v7.0.2: 마지막 참고자료 페이지 확정
    if ref_page_h > 0:
        ref_pages_metrics.append({
            "page": len(ref_pages_metrics) + 1,
            "used_hwpunit": ref_page_h,
            "cap_hwpunit": PAGE_USABLE_H,
            "fill_percent": round((ref_page_h / PAGE_USABLE_H) * 100, 1)
        })

    # 공백/넘침 및 페이지 간 줄간격 편차(≤ 20%p) 판정
    has_blank_issue = False
    has_overflow_issue = False
    for idx, pm in enumerate(pages_metrics):
        is_mid = (idx < len(pages_metrics) - 1)
        if pm["fill_percent"] > MAX_SAFE_FILL * 100:
            pm["status"] = f"WARN_OVERFLOW({pm['fill_percent']}%)"
            has_overflow_issue = True
        elif is_mid and pm["fill_percent"] < MIN_FILL_RATIO * 100:
            pm["status"] = f"WARN_BLANK_SPACE({pm['fill_percent']}%)"
            has_blank_issue = True
        else:
            pm["status"] = "OK"

    page_sps = [pm["line_spacing"] for pm in pages_metrics]
    sp_diff = (max(page_sps) - min(page_sps)) if page_sps else 0
    line_sp_rule_ok = (
        all(LINE_SP_MIN <= sp <= LINE_SP_MAX for sp in page_sps)
        and sp_diff <= LINE_SP_MAX_DIFF
    )

    # v6.7: 중간 페이지 94% 채움(93.0~94.8%) 검증
    mid_fills = [pm["fill_percent"] for idx, pm in enumerate(pages_metrics) if idx < len(pages_metrics) - 1]
    fill_94_ok = all(93.0 <= f <= 94.8 for f in mid_fills) if mid_fills else True
    # v6.9.2: 전 페이지(1쪽짜리 본문·마지막 본문·참고자료 포함) 채움 검증
    _all_body_fills = [pm["fill_percent"] for pm in pages_metrics]
    _ref_fill_val = round((ref_h / PAGE_USABLE_H) * 100, 1) if ref_h > 0 else None
    _ref_page_fills = [pm["fill_percent"] for pm in ref_pages_metrics]
    all_body_fill_ok = all(ALL_PAGE_FILL_MIN_PCT <= f <= ALL_PAGE_FILL_MAX_PCT for f in _all_body_fills) if _all_body_fills else True
    # v7.0.2: 참고자료는 페이지별(1쪽 또는 다쪽)로 90~96% 채움을 검증
    ref_fill_ok = (all(REF_FILL_MIN_PCT <= f <= ALL_PAGE_FILL_MAX_PCT for f in _ref_page_fills)
                   if _ref_page_fills else True)
    all_pages_fill_ok = all_body_fill_ok and ref_fill_ok

    # v6.7: □ 위 간격(표 바로 뒤 포함) 검증
    h1_after_table_gaps = [g for g in h1_gaps if g["after_table"]]
    h1_after_table_spacing_ok = all(
        H1_AFTER_TABLE_GAP_MIN_PT * 100 <= (g["prev_hu"] + g["prev_next_hu"]) <= H1_AFTER_TABLE_GAP_MAX_PT * 100
        for g in h1_after_table_gaps
    )
    h1_gap_range_ok = all(
        (H1_AFTER_TABLE_GAP_MIN_PT * 100 <= (g["prev_hu"] + g["prev_next_hu"]) <= H1_AFTER_TABLE_GAP_MAX_PT * 100)
        if g["after_table"] else (H1_GAP_MIN_PT * 100 <= g["prev_hu"] <= H1_GAP_MAX_PT * 100)
        for g in h1_gaps
    )

    # ---------- v6.6 표 셀 전수 검증 (생성 표: id >= 1262696000) ----------
    empty_cell_violations = []
    table_cell_font_violations = []
    table_cell_line_violations = []
    numeric_cell_wrap_violations = []
    two_line_cell_style_violations = []
    table_cell_short_tail_violations = []
    # v7.0.5: 토큰 중간 절단(수치·단위·약어·어절) + 셀 paraPr KEEP_WORD 검증
    mid_token_split_violations = []
    table_cell_keep_word_violations = []
    _page_of_p = []
    _pg_acc = 1
    for _pi_pg, _p_pg in enumerate(ps):
        if _pi_pg > 0 and _p_pg.attrib.get("pageBreak") == "1":
            _pg_acc += 1
        _page_of_p.append(_pg_acc)

    def _classify_token_kind(tok):
        t = str(tok).strip(".,;:()[]{}'\"·")
        if re.search(r'\d', t):
            return "number_unit"
        if re.search(r'[가-힣]', t):
            return "hangul_word"
        if re.search(r'[A-Za-z]', t):
            return "latin_word"
        return "symbol"

    def _scan_mid_token_split(cp, runs_cp, segs, tid, ri, ci, cell_txt, page_no):
        """v7.0.5: lineseg 줄 경계(textpos)가 공백이 아닌 지점(토큰 중간)에서 끊겼는지 검사.
        끊긴 토큰이 다음 줄 가용 폭 안에 통째로 들어갈 수 있으면(KEEP_WORD면 절대 끊기지 않아야 함)
        위반으로 기록한다. 한 줄보다 긴 토큰의 불가피한 분할은 위반이 아니다."""
        full = "".join(t for _, t in runs_cp)
        if not full or len(segs) < 2:
            return
        ws = []
        for cid_m, txt_m in runs_cp:
            rr_m = char_meta.get(cid_m, {}).get("ratio", 0) or CELL_RATIO_MIN
            for ch_m in txt_m:
                ws.append(_char_width_for_run(ch_m, cid_m, int(rr_m)))
        if len(ws) != len(full):
            return
        horz_m = int(segs[0].attrib.get("horzsize", "0") or 0)
        pm_m = pp_meta.get(cp.attrib.get("paraPrIDRef", ""), {})
        hang_m = abs(min(0, int(pm_m.get("intent", 0) or 0)))
        next_avail = max(1000, horz_m - hang_m)
        for si_m in range(len(segs) - 1):
            bp_m = int(segs[si_m + 1].attrib.get("textpos", "0"))
            if bp_m <= 0 or bp_m >= len(full):
                continue
            if full[bp_m - 1] == " " or full[bp_m] == " ":
                continue
            ts_m = bp_m
            while ts_m > 0 and full[ts_m - 1] != " ":
                ts_m -= 1
            te_m = bp_m
            while te_m < len(full) and full[te_m] != " ":
                te_m += 1
            token_m = full[ts_m:te_m]
            token_w_m = sum(ws[ts_m:te_m])
            if token_w_m > next_avail:
                continue  # 한 줄보다 긴 토큰은 불가피하게 내부 분할 — 위반 아님
            mid_token_split_violations.append({
                "table_id": tid, "row": ri, "col": ci, "page": page_no,
                "line_no": si_m + 1, "break_at": bp_m,
                "token": token_m[:30], "token_kind": _classify_token_kind(token_m),
                "token_width_hu": token_w_m, "line_avail_hu": next_avail,
                "text": cell_txt[:50], "advice": MID_TOKEN_SPLIT_ADVICE
            })

    def _cell_last_line_metrics(runs_cp, segs):
        tp = int(segs[-1].attrib.get("textpos", "0"))
        full = "".join(t for _, t in runs_cp)
        tail = full[tp:]
        pos = 0
        w = 0
        for cid, txt in runs_cp:
            rr = char_meta.get(cid, {}).get("ratio", 0) or CELL_RATIO_MIN
            for ch in txt:
                if pos >= tp:
                    w += _char_width_for_run(ch, cid, int(rr))
                pos += 1
        return len(tail), w

    for p_i, p in enumerate(ps):
        for tbl in p.iter(f"{HP}tbl"):
            try:
                tid = int(tbl.attrib.get("id", "0"))
            except ValueError:
                tid = 0
            if tid < 1262696000:
                continue  # 템플릿 고정 표(제목·요약 박스·참고자료 배너)는 제외
            if tbl.attrib.get("borderFillIDRef") == "23":
                continue  # v6.9 사진틀(photo_grid)은 전용 photo_grid_ok 검증으로 처리
            for ri, tr in enumerate(tbl.findall(f"{HP}tr")):
                for ci, tc in enumerate(tr.findall(f"{HP}tc")):
                    sub = tc.find(f"{HP}subList")
                    cps = sub.findall(f"{HP}p") if sub is not None else []
                    if not cps:
                        empty_cell_violations.append({"table_id": tid, "row": ri, "col": ci})
                        continue
                    cell_txt = "".join((t.text or "") for t in tc.iter(f"{HP}t"))
                    total_lines = 0
                    last_chars = 0
                    last_w = 0
                    last_pp = None
                    bad_font = False
                    for cp in cps:
                        last_pp = cp.attrib.get("paraPrIDRef")
                        lsa = cp.find(f"{HP}linesegarray")
                        segs = lsa.findall(f"{HP}lineseg") if lsa is not None else []
                        total_lines += max(1, len(segs))
                        runs_cp = []
                        for r in cp.findall(f"{HP}run"):
                            cid = str(r.attrib.get("charPrIDRef"))
                            t_el = r.find(f"{HP}t")
                            runs_cp.append((cid, (t_el.text or "") if t_el is not None else ""))
                            cm = char_meta.get(cid)
                            if cm:
                                if not (CELL_FONT_MIN_HU <= cm["height"] <= CELL_FONT_MAX_HU):
                                    bad_font = True
                                if not (CELL_RATIO_MIN <= cm["ratio"] <= CELL_RATIO_MAX):
                                    bad_font = True
                                if cm["spacing"] < CELL_SPACING_MIN:
                                    bad_font = True
                        if segs:
                            last_chars, last_w = _cell_last_line_metrics(runs_cp, segs)
                        # v7.0.5: 셀 문단 paraPr는 breakNonLatinWord=KEEP_WORD여야 함
                        _pm_kw = pp_meta.get(cp.attrib.get("paraPrIDRef", ""), {})
                        if _pm_kw.get("break_non_latin") != "KEEP_WORD":
                            table_cell_keep_word_violations.append({
                                "table_id": tid, "row": ri, "col": ci,
                                "paraPr": cp.attrib.get("paraPrIDRef"),
                                "break_non_latin": _pm_kw.get("break_non_latin"),
                                "text": cell_txt[:40]
                            })
                        if segs and len(segs) >= 2:
                            _scan_mid_token_split(cp, runs_cp, segs, tid, ri, ci, cell_txt, _page_of_p[p_i] if p_i < len(_page_of_p) else None)
                    if bad_font:
                        table_cell_font_violations.append({"table_id": tid, "row": ri, "col": ci,
                                                           "text": cell_txt[:40]})
                    if total_lines > CELL_MAX_LINES:
                        table_cell_line_violations.append({"table_id": tid, "row": ri, "col": ci,
                                                           "lines": total_lines, "text": cell_txt[:40]})
                    if _is_numeric_cell(cell_txt.strip()) and total_lines > 1:
                        numeric_cell_wrap_violations.append({"table_id": tid, "row": ri, "col": ci,
                                                             "lines": total_lines, "text": cell_txt[:40]})
                    if total_lines == 2:
                        csz_el = tc.find(f"{HP}cellSz")
                        cm_el = tc.find(f"{HP}cellMargin")
                        cw_hu = int(csz_el.attrib.get("width", "12000")) if csz_el is not None else 12000
                        pad_lr = (int(cm_el.attrib.get("left", "120")) + int(cm_el.attrib.get("right", "120"))) if cm_el is not None else 320
                        cell_avail_w = max(1000, cw_hu - pad_lr)
                        cell_min_w = min(SHORT_LINE_MAX_WIDTH, int(cell_avail_w * 0.35))
                        if last_chars <= 5 or last_w <= cell_min_w:
                            table_cell_short_tail_violations.append({
                                "table_id": tid, "row": ri, "col": ci, "tail_chars": last_chars,
                                "tail_width_hu": last_w, "cell_min_w": cell_min_w, "text": cell_txt[:50]})
                        pm = pp_meta.get(last_pp, {})
                        if (pm.get("align") != "LEFT" or pm.get("intent", 0) >= 0
                                or (not _cell_has_bullet(cell_txt.strip()))):
                            two_line_cell_style_violations.append({
                                "table_id": tid, "row": ri, "col": ci, "align": pm.get("align"),
                                "intent": pm.get("intent"), "bulleted": _cell_has_bullet(cell_txt.strip()),
                                "text": cell_txt[:40]})
    short_tail_line_violations.extend(table_cell_short_tail_violations)

    # ---------- v6.6 메타데이터(PrvText·content.hpf) 검증 ----------
    with zipfile.ZipFile(hwpx_path, "r") as zf:
        try:
            prv_txt = zf.read("Preview/PrvText.txt").decode("utf-8", errors="replace")
        except KeyError:
            prv_txt = ""
        try:
            hpf_str = zf.read("Contents/content.hpf").decode("utf-8", errors="replace")
        except KeyError:
            hpf_str = ""
    title_txt = ""
    if len(ps) > 0:
        t0 = ps[0].find(f".//{HP}tc")
        if t0 is not None:
            title_txt = "".join((t.text or "") for t in t0.iter(f"{HP}t")).strip()
    # ---------- v7.0.5: 리터럴 `**` 마크업 잔여 검사(본문·표·주석·PrvText·content.hpf) ----------
    literal_markup_violations = []
    def _scan_literal_markup(_txt, _where, _extra=None):
        if _txt and "**" in _txt:
            _i0 = _txt.find("**")
            _rec = {"where": _where, "text": _txt[max(0, _i0 - 15): _i0 + 25], "advice": LITERAL_MARKUP_ADVICE}
            if _extra:
                _rec.update(_extra)
            literal_markup_violations.append(_rec)
    for _pi2, _p2 in enumerate(ps):
        _tbls2 = list(_p2.iter(f"{HP}tbl"))
        if not _tbls2:
            _scan_literal_markup("".join((t.text or "") for t in _p2.iter(f"{HP}t")), "body", {"p_index": _pi2})
        else:
            _own2 = "".join((t.text or "") for r in _p2.findall(f"{HP}run") if r.find(f"{HP}t") is not None for t in [r.find(f"{HP}t")])
            _scan_literal_markup(_own2, "paragraph", {"p_index": _pi2})
            for _tb2 in _tbls2:
                for _cp2 in _tb2.iter(f"{HP}p"):
                    _scan_literal_markup("".join((t.text or "") for t in _cp2.iter(f"{HP}t")), "table_cell", {"p_index": _pi2})
    _scan_literal_markup(prv_txt, "prvtext")
    _scan_literal_markup(hpf_str, "content.hpf")
    literal_markup_ok = (len(literal_markup_violations) == 0)
    # ---------- v7.0.5: 문단 자식 요소 순서(OWPML 스키마: run → linesegarray) 검사 ----------
    paragraph_order_violations = []
    for _po in s_root.iter(f"{HP}p"):
        _seen_lsa = False
        for _ch in list(_po):
            if _ch.tag == f"{HP}linesegarray":
                _seen_lsa = True
            elif _seen_lsa:
                paragraph_order_violations.append({
                    "after_linesegarray": str(_ch.tag).split('}')[-1],
                    "text": "".join((t.text or "") for t in _po.iter(f"{HP}t"))[:40],
                    "advice": PARAGRAPH_ORDER_ADVICE
                })
                break
    paragraph_order_ok = (len(paragraph_order_violations) == 0)
    hpf_xml_valid = False
    hpf_title_val = ""
    if hpf_str:
        try:
            _hpf_root = ET.fromstring(hpf_str)
            hpf_xml_valid = True
            _t_node = _hpf_root.find(f".//{{{NAMESPACES['opf']}}}title")
            if _t_node is not None and _t_node.text:
                hpf_title_val = _t_node.text.strip()
        except ET.ParseError:
            hpf_xml_valid = False
    prvtext_not_template = ("HY헤드라인M" not in prv_txt and (not title_txt or title_txt[:8] in prv_txt))
    hpf_title_matches = hpf_xml_valid and ((not title_txt) or (title_txt[:12] in hpf_title_val))

    # v6.9: 마지막 ㅇ 그룹의 － 개수 마감 검사
    if cur_h2_info is not None and cur_h2_body_cnt > MAX_BODY_PER_H2:
        body_per_h2_violations.append({
            "h2": cur_h2_info, "body_count": cur_h2_body_cnt, "limit": MAX_BODY_PER_H2
        })
    body_per_h2_ok = (len(body_per_h2_violations) == 0)

    # v6.9: 참고자료 □ 위 간격(3~5pt, 첫 □ 포함) 검증
    ref_h1_gap_ok = all(
        ((REF_BANNER_TO_H1_GAP_PT - 1.0) <= g["gap_pt"] <= (REF_BANNER_TO_H1_GAP_PT + 1.0)) if g.get("after_ref_banner")
        else (REF_H1_GAP_MIN_PT <= g["gap_pt"] <= REF_H1_GAP_MAX_PT)
        for g in ref_h1_gaps
    ) if ref_h1_gaps else True

    # v6.9: 참고자료 배너 제목 1줄 + HY중고딕/괄호 한컴돋움 검증
    font_map_hangul = {}
    for ff in h_root.findall(f".//{HH}fontface"):
        if ff.attrib.get("lang") == "HANGUL":
            for f_el in ff.findall(f"{HH}font"):
                font_map_hangul[f_el.attrib.get("id")] = f_el.attrib.get("face", "")
    char_font_map = {}
    for cp in h_root.findall(f".//{HH}charPr"):
        fr = cp.find(f"{HH}fontRef")
        if fr is not None:
            char_font_map[cp.attrib.get("id")] = font_map_hangul.get(fr.attrib.get("hangul"), "")

    for p in ps:
        tbl = p.find(f".//{HP}tbl")
        if tbl is None:
            continue
        tcs = tbl.findall(f".//{HP}tc")
        if len(tcs) >= 2:
            b_txt = "".join((t.text or "") for t in tcs[0].iter(f"{HP}t")).strip()
            if b_txt == "참고자료":
                rp = tcs[1].find(f".//{HP}p")
                if rp is not None:
                    r_lsa = rp.find(f"{HP}linesegarray")
                    r_segs = r_lsa.findall(f"{HP}lineseg") if r_lsa is not None else []
                    if len(r_segs) > 1:
                        ref_title_style_ok = False
                        ref_title_issues.append(f"ref_title_wrapped({len(r_segs)} lines)")
                    for rr in rp.findall(f"{HP}run"):
                        cid_rr = str(rr.attrib.get("charPrIDRef", ""))
                        rt_el = rr.find(f"{HP}t")
                        rt_s = (rt_el.text or "").strip() if rt_el is not None else ""
                        if not rt_s:
                            continue
                        fname = char_font_map.get(cid_rr, "")
                        if rt_s.startswith("(") and rt_s.endswith(")"):
                            if fname != "한컴돋움":
                                ref_title_style_ok = False
                                ref_title_issues.append(f"ref_paren_font={fname}")
                        else:
                            if fname != "HY중고딕":
                                ref_title_style_ok = False
                                ref_title_issues.append(f"ref_main_font={fname}")

    # v6.9: 사진틀(photo_grid) 검증 — v7.0.3: 1/2/3칸, 글자처럼 취급, 가운데정렬, 채움률, 동일 크기, <캡션> 1줄
    #   - 2·3칸: 셀 대비 가로·세로 모두 94~97%
    #   - 1칸(사진 1장 단독): max(w_ratio,h_ratio) 94~97% + min(w_ratio,h_ratio) ≤ 97%(세로 맞춤 축소로 폭이 좁아져도 가운데 정렬 허용),
    #     틀 폭(cellSz width) 48,800 유지, 원본 종횡비 보존(orgSz 대비 ±1%), 사진 행 1칸 + <캡션> 행 1칸
    photo_grid_violations = []
    photo_grid_single_count = 0
    single_photo_shrink_warnings = []   # v7.0.4: 1칸 사진 70% 미만 축소 경고(경고성 지표)
    with zipfile.ZipFile(hwpx_path, "r") as zf_img:
        zip_entries_set = set(zf_img.namelist())
    _pg_no = 1
    for _pi, p in enumerate(ps):
        if _pi > 0 and p.attrib.get("pageBreak") == "1":
            _pg_no += 1
        for tbl in p.iter(f"{HP}tbl"):
            pics = list(tbl.iter(f"{HP}pic"))
            if not pics:
                continue
            rc_t = int(tbl.attrib.get("rowCnt", "0"))
            cc_t = int(tbl.attrib.get("colCnt", "0"))
            if cc_t not in (1, 2, 3):
                photo_grid_violations.append({"issue": "invalid_cols", "cols": cc_t})
            if cc_t == 1:
                photo_grid_single_count += 1
                if rc_t != 2:
                    photo_grid_violations.append({"issue": "single_row_count", "rows": rc_t})
            pic_sizes = []
            trs_t = tbl.findall(f"{HP}tr")
            if trs_t:
                for ci, tc in enumerate(trs_t[0].findall(f"{HP}tc")):
                    csz = tc.find(f"{HP}cellSz")
                    cw = int(csz.attrib.get("width", "1")) if csz is not None else 1
                    ch = int(csz.attrib.get("height", "1")) if csz is not None else 1
                    if cc_t == 1 and cw != 48800:
                        photo_grid_violations.append({"issue": "single_cell_width_not_full", "col": ci, "width": cw})
                    cp = tc.find(f".//{HP}p")
                    if cp is not None:
                        pm = pp_meta.get(cp.attrib.get("paraPrIDRef", ""), {})
                        if pm.get("align") != "CENTER":
                            photo_grid_violations.append({"issue": "not_centered", "col": ci})
                    for pic in tc.iter(f"{HP}pic"):
                        pos_el = pic.find(f"{HP}pos")
                        if pos_el is None or pos_el.attrib.get("treatAsChar") != "1":
                            photo_grid_violations.append({"issue": "not_treatAsChar", "col": ci})
                        sz_p = pic.find(f"{HP}sz")
                        pw = int(sz_p.attrib.get("width", "0")) if sz_p is not None else 0
                        ph = int(sz_p.attrib.get("height", "0")) if sz_p is not None else 0
                        pic_sizes.append((pw, ph))
                        w_ratio = pw / float(cw)
                        h_ratio = ph / float(ch)
                        if cc_t == 1:
                            # v7.0.4: 1칸 사진 축소 경고 — 기본 폭(cell 폭×목표 채움률) 대비 70% 미만이면 2칸 2장 전환 권장
                            _base_pw = cw * PHOTO_FILL_TARGET
                            _shrink_ratio = (pw / _base_pw) if _base_pw > 0 else 1.0
                            if _shrink_ratio < PHOTO_SINGLE_SHRINK_WARN_RATIO - 1e-9:
                                single_photo_shrink_warnings.append({
                                    "page": _pg_no, "col": ci,
                                    "pic_w": pw, "pic_h": ph,
                                    "base_pic_w": int(round(_base_pw)),
                                    "shrink_ratio": round(_shrink_ratio, 3),
                                    "shrink_percent": round(_shrink_ratio * 100, 1),
                                    "advice": PHOTO_SINGLE_SHRINK_ADVICE
                                })
                            # v7.0.3: 1칸 단독 틀 — 세로 맞춤 축소 시 가로는 좁아져도 됨(가운데 정렬), 큰 쪽이 94~97%
                            if not (PHOTO_FILL_MIN - 0.005 <= max(w_ratio, h_ratio) <= PHOTO_FILL_MAX + 0.005):
                                photo_grid_violations.append({"issue": "fill_out_of_range_single", "col": ci,
                                                              "w_ratio": round(w_ratio * 100, 1),
                                                              "h_ratio": round(h_ratio * 100, 1)})
                            if min(w_ratio, h_ratio) > PHOTO_FILL_MAX + 0.005:
                                photo_grid_violations.append({"issue": "fill_over_max_single", "col": ci,
                                                              "w_ratio": round(w_ratio * 100, 1),
                                                              "h_ratio": round(h_ratio * 100, 1)})
                            org_el = pic.find(f"{HP}orgSz")
                            if org_el is not None and pw > 0 and ph > 0:
                                ow = int(org_el.attrib.get("width", "0"))
                                oh = int(org_el.attrib.get("height", "0"))
                                if ow > 0 and oh > 0:
                                    img_asp = oh / float(ow)
                                    pic_asp = ph / float(pw)
                                    if abs(pic_asp - img_asp) / img_asp > 0.01:
                                        photo_grid_violations.append({"issue": "aspect_distorted", "col": ci,
                                                                      "image_aspect": round(img_asp, 4),
                                                                      "pic_aspect": round(pic_asp, 4)})
                        else:
                            if not (PHOTO_FILL_MIN - 0.005 <= w_ratio <= PHOTO_FILL_MAX + 0.005):
                                photo_grid_violations.append({"issue": "width_fill_out_of_range", "col": ci, "ratio": round(w_ratio * 100, 1)})
                            if not (PHOTO_FILL_MIN - 0.005 <= h_ratio <= PHOTO_FILL_MAX + 0.005):
                                photo_grid_violations.append({"issue": "height_fill_out_of_range", "col": ci, "ratio": round(h_ratio * 100, 1)})
                        img_el = pic.find(f".//{{{NAMESPACES['hc']}}}img")
                        if img_el is not None:
                            bid = img_el.attrib.get("binaryItemIDRef", "")
                            if not any(e.startswith(f"BinData/{bid}.") for e in zip_entries_set):
                                photo_grid_violations.append({"issue": "missing_bindata", "id": bid})
                if len(set(pic_sizes)) > 1:
                    photo_grid_violations.append({"issue": "unequal_photo_sizes", "sizes": pic_sizes})
            if len(trs_t) >= 2:
                for ci, tc in enumerate(trs_t[1].findall(f"{HP}tc")):
                    cap_txt = "".join((t.text or "") for t in tc.iter(f"{HP}t")).strip()
                    if not (cap_txt.startswith("<") and cap_txt.endswith(">")):
                        photo_grid_violations.append({"issue": "caption_missing_angle_brackets", "col": ci, "text": cap_txt[:30]})
                    c_lsa = tc.find(f".//{HP}linesegarray")
                    c_segs = c_lsa.findall(f"{HP}lineseg") if c_lsa is not None else []
                    if len(c_segs) > 1:
                        photo_grid_violations.append({"issue": "caption_over_1_line", "col": ci, "lines": len(c_segs)})
    photo_grid_ok = (len(photo_grid_violations) == 0)

    all_rules_ok = (
        hpf_xml_valid
        and len(level_numeral_violations) == 0
        and len(short_tail_line_violations) == 0
        and len(table_cell_font_violations) == 0
        and len(table_cell_line_violations) == 0
        and len(numeric_cell_wrap_violations) == 0
        and len(two_line_cell_style_violations) == 0
        and len(empty_cell_violations) == 0
        and prvtext_not_template and hpf_title_matches
    )
    body_ratio_spacing_ok = (len(body_ratio_spacing_violations) == 0)
    # v6.8: v6.7 규칙 전부 + content.hpf XML 무결성 + 본문 장평 96%·자간 -4% 검증
    all_v67_rules_ok = (
        all_rules_ok
        and body_ratio_spacing_ok
        and len(page_break_at_body_violations) == 0
        and h1_after_table_spacing_ok
        and h1_gap_range_ok
        and fill_94_ok
        and line_sp_rule_ok
        and len(concise_style_violations) == 0
    )
    all_v68_rules_ok = all_v67_rules_ok
    h2_after_table_spacing_ok = all(
        H2_AFTER_TABLE_GAP_PT <= g["gap_pt"] <= (H2_AFTER_TABLE_GAP_PT + TBL_BOTTOM_GAP_MAX_PT)
        for g in h2_after_table_gaps
    )
    all_v69_rules_ok = (
        all_v68_rules_ok
        and body_per_h2_ok
        and ref_title_style_ok
        and ref_h1_gap_ok
        and photo_grid_ok
        and h2_after_table_spacing_ok
    )
    all_v692_rules_ok = (all_v69_rules_ok and all_pages_fill_ok)

    # v7.0: ㅇ·－ 1줄 가로 채움률 85% 이상 + ㅇ(h2) 계량화·구체화 검증
    single_line_bullet_fill_pct = [d["fill_pct"] for d in single_line_bullet_fill_details]
    single_line_bullet_fill_min_pct = min(single_line_bullet_fill_pct) if single_line_bullet_fill_pct else None
    single_line_bullet_fill_ok = (len(single_line_bullet_fill_violations) == 0)
    h2_quantified_ratio = (
        round(h2_quantified_cnt * 100.0 / h2_total_cnt, 1) if h2_total_cnt > 0 else 100.0
    )
    h2_quantified_ok = (len(h2_quantified_violations) == 0)
    line_limit_ok = (len(line_violations) == 0 and len(hangul_3line_risk_violations) == 0)
    # v7.0.5: 잔여 마크업 0 · 토큰 중간 절단 0 · 문단 자식 순서 정상 · 셀 KEEP_WORD — 모두 차단(종료코드 3)
    mid_token_split_ok = (len(mid_token_split_violations) == 0)
    table_cell_keep_word_ok = (len(table_cell_keep_word_violations) == 0)
    all_v70_rules_ok = (
        all_v692_rules_ok
        and single_line_bullet_fill_ok
        and h2_quantified_ok
        and line_limit_ok
        and literal_markup_ok
        and mid_token_split_ok
        and paragraph_order_ok
        and table_cell_keep_word_ok
    )

    return {
        "zip_integrity_ok": first_is_stored_mime and (not has_prv_img) and hpf_xml_valid,
        "actual_line_spacing": page_sps[0] if page_sps else actual_line_sp,
        "page_line_spacings": page_sps,
        "line_spacing_diff_pct": sp_diff,
        "line_spacing_rule_ok": line_sp_rule_ok,
        "actual_h1_gap_pt": actual_h1_gap_pt,
        "body_pages": pages_metrics,
        "reference_metrics": {
            "used_hwpunit": ref_h,
            "cap_hwpunit": PAGE_USABLE_H,
            "fill_percent": round((ref_h / PAGE_USABLE_H) * 100, 1),
            "fits_in_1_page": ref_h <= int(PAGE_USABLE_H * MAX_SAFE_FILL),
            "fill_target_pct": REF_FILL_TARGET_PCT,
            "fill_recommended_ok": (round((ref_h / PAGE_USABLE_H) * 100, 1) >= REF_FILL_MIN_PCT),
            "page_count": len(ref_pages_metrics),
            "page_fills": _ref_page_fills
        } if ref_h > 0 else None,
        "ref_pages": ref_pages_metrics,
        "ref_page_fills": _ref_page_fills,
        "ref_page_count": len(ref_pages_metrics),
        "summary_lines": summary_lines,
        "summary_within_2_lines": summary_lines <= SUMMARY_MAX_LINES,
        "has_blank_issue": has_blank_issue,
        "has_overflow_issue": has_overflow_issue,
        "has_orphan_heading": len(orphan_heading_violations) > 0,
        "orphan_heading_violations": orphan_heading_violations,
        "line_limit_violations": line_violations,
        "unit_spacing_violations": unit_violations,
        "paren_style_12pt_85pct_ok": paren_style_ok,
        # v6.6 신규 규칙 검증
        "level_numeral_violations": level_numeral_violations,
        "short_tail_line_violations": short_tail_line_violations,
        "table_cell_font_violations": table_cell_font_violations,
        "table_cell_line_violations": table_cell_line_violations,
        "numeric_cell_wrap_violations": numeric_cell_wrap_violations,
        "two_line_cell_style_violations": two_line_cell_style_violations,
        "empty_table_cell_violations": empty_cell_violations,
        "prvtext_not_template": prvtext_not_template,
        "hpf_title_matches": hpf_title_matches,
        "all_v66_rules_ok": all_rules_ok,
        # v6.7 신규 검증
        "page_start_levels": page_start_levels,
        "page_break_at_body_violations": page_break_at_body_violations,
        "page_break_at_body_violations_count": len(page_break_at_body_violations),
        "h1_gaps": h1_gaps,
        "h1_after_table_gaps": h1_after_table_gaps,
        "h1_after_table_spacing_ok": h1_after_table_spacing_ok,
        "h1_gap_range_ok": h1_gap_range_ok,
        "mid_page_fills": mid_fills,
        "fill_94_ok": fill_94_ok,
        "hpf_xml_valid": hpf_xml_valid,
        "body_ratio_spacing_ok": body_ratio_spacing_ok,
        "body_ratio_spacing_violations": body_ratio_spacing_violations,
        "concise_style_violations": concise_style_violations,
        "all_v67_rules_ok": all_v67_rules_ok,
        "all_v68_rules_ok": all_v68_rules_ok,
        # v6.9 신규 검증
        "body_per_h2_ok": body_per_h2_ok,
        "body_per_h2_violations": body_per_h2_violations,
        "ref_title_style_ok": ref_title_style_ok,
        "ref_title_issues": ref_title_issues,
        "ref_h1_gaps": ref_h1_gaps,
        "ref_h1_gap_ok": ref_h1_gap_ok,
        "photo_grid_ok": photo_grid_ok,
        "photo_grid_violations": photo_grid_violations,
        "photo_grid_single_count": photo_grid_single_count,
        # v7.0.4 신규 경고 지표 — 1칸 사진이 기본 폭의 70% 미만으로 축소되면 2칸(2장) 전환 권장 (all_v70_rules_ok 영향 없음)
        "single_photo_shrink_warnings": single_photo_shrink_warnings,
        "single_photo_shrink_warnings_count": len(single_photo_shrink_warnings),
        "single_photo_shrink_warn_ratio": PHOTO_SINGLE_SHRINK_WARN_RATIO,
        "single_photo_shrink_advice": PHOTO_SINGLE_SHRINK_ADVICE,
        "h2_after_table_gaps": h2_after_table_gaps,
        "h2_after_table_spacing_ok": h2_after_table_spacing_ok,
        "all_body_fill_ok": all_body_fill_ok,
        "ref_fill_ok": ref_fill_ok,
        "all_pages_fill_ok": all_pages_fill_ok,
        "ref_fill_recommended_ok": ref_fill_ok,
        "all_v69_rules_ok": all_v69_rules_ok,
        "all_v692_rules_ok": (all_v69_rules_ok and all_pages_fill_ok),
        # v7.0 신규 검증 — ㅇ·－ 1줄 가로 채움률 85% 이상 / ㅇ(h2) 계량화·구체화
        "single_line_bullet_fill_ok": single_line_bullet_fill_ok,
        "single_line_bullet_fill_min_pct": single_line_bullet_fill_min_pct,
        "single_line_bullet_fill_pct": single_line_bullet_fill_pct,
        "single_line_bullet_fill_details": single_line_bullet_fill_details,
        "single_line_bullet_fill_violations": single_line_bullet_fill_violations,
        "single_line_bullet_fill_violations_count": len(single_line_bullet_fill_violations),
        "single_line_bullet_fill_min_required_pct": BULLET_SINGLE_LINE_MIN_FILL_PCT,
        "bullet_fill_advice": BULLET_FILL_ADVICE,
        "h2_quantified_ok": h2_quantified_ok,
        "h2_quantified_ratio": h2_quantified_ratio,
        "h2_quantified_total": h2_total_cnt,
        "h2_quantified_count": h2_quantified_cnt,
        "h2_quantified_violations": h2_quantified_violations,
        "h2_quantified_violations_count": len(h2_quantified_violations),
        "h2_quantified_advice": H2_QUANT_ADVICE,
        "line_limit_ok": line_limit_ok,
        "hangul_3line_risk_violations": hangul_3line_risk_violations,
        "hangul_3line_risk_violations_count": len(hangul_3line_risk_violations),
        # v7.0.5 신규 검증(모두 차단 — all_v70_rules_ok·종료코드 3)
        "literal_markup_ok": literal_markup_ok,
        "literal_markup_violations": literal_markup_violations,
        "literal_markup_violations_count": len(literal_markup_violations),
        "literal_markup_advice": LITERAL_MARKUP_ADVICE,
        "mid_token_split_ok": mid_token_split_ok,
        "mid_token_split_violations": mid_token_split_violations,
        "mid_token_split_violations_count": len(mid_token_split_violations),
        "mid_token_split_advice": MID_TOKEN_SPLIT_ADVICE,
        "paragraph_order_ok": paragraph_order_ok,
        "paragraph_order_violations": paragraph_order_violations,
        "paragraph_order_violations_count": len(paragraph_order_violations),
        "paragraph_order_advice": PARAGRAPH_ORDER_ADVICE,
        "table_cell_keep_word_ok": table_cell_keep_word_ok,
        "table_cell_keep_word_violations": table_cell_keep_word_violations,
        "table_cell_keep_word_violations_count": len(table_cell_keep_word_violations),
        "all_v70_rules_ok": all_v70_rules_ok,
    }

# ---------------------------------------------------------
# 6. HWPX 빌더 + 자체 실행·공백 당겨주기 통합 함수
# ---------------------------------------------------------
def _make_para_from_runs(para_pr_id: str, runs: list, vertsize: int, spacing: int,
                         avail_w: int, page_break: str = "0", start_vertpos: int = 0,
                         hanging_indent: int = 0, keep_word: bool = False) -> tuple:
    p = ET.Element(f"{HP}p", {
        "id": "0",
        "paraPrIDRef": str(para_pr_id),
        "styleIDRef": "0",
        "pageBreak": page_break,
        "columnBreak": "0",
        "merged": "0"
    })
    for cid, txt in runs:
        r = ET.SubElement(p, f"{HP}run", {"charPrIDRef": str(cid)})
        if txt:
            t = ET.SubElement(r, f"{HP}t")
            t.text = txt
    # v7.0.5: 표 셀 문단(paraPr breakNonLatinWord=KEEP_WORD)은 단어 유지 기준으로 lineseg 생성
    starts = _estimate_runs_line_starts(runs, avail_w, hanging_indent=hanging_indent, keep_word=keep_word)
    baseline = int(vertsize * 0.85)
    lsa = ET.SubElement(p, f"{HP}linesegarray")
    cur_y = start_vertpos
    for li, tpos in enumerate(starts):
        ET.SubElement(lsa, f"{HP}lineseg", {
            "textpos": str(tpos),
            "vertpos": str(cur_y),
            "vertsize": str(vertsize),
            "textheight": str(vertsize),
            "baseline": str(baseline),
            "spacing": str(spacing),
            "horzpos": "0",
            "horzsize": str(avail_w),
            "flags": "393216" if li == 0 else "1441792"
        })
        cur_y += vertsize + spacing
    return p, cur_y

def _write_hwpx_once(spec: dict, optimized_pages: list, line_sp: int,
                     template_path: str, output_path: str, work_dir: str,
                     h1_gap_pt: int = 8, page_configs: list = None):
    if os.path.exists(work_dir):
        shutil.rmtree(work_dir)
    os.makedirs(work_dir, exist_ok=True)
    with zipfile.ZipFile(template_path, "r") as zf:
        zf.extractall(work_dir)

    prv_img = os.path.join(work_dir, "Preview", "PrvImage.png")
    if os.path.exists(prv_img):
        os.remove(prv_img)

    with open(os.path.join(work_dir, "settings.xml"), "w", encoding="utf-8") as f:
        f.write('<?xml version="1.0" encoding="UTF-8" standalone="yes" ?><ha:HWPApplicationSetting xmlns:ha="http://www.hancom.co.kr/hwpml/2011/app" xmlns:config="urn:oasis:names:tc:opendocument:xmlns:config:1.0"><ha:CaretPosition listIDRef="0" paraIDRef="0" pos="0"/></ha:HWPApplicationSetting>')

    title_text = spec["title"]
    t_height, t_ratio, t_spacing, t_lines = _fit_title_style(title_text)
    tbl_ratio = max(80, min(90, int(spec.get("table_ratio", 80))))

    h_path = os.path.join(work_dir, "Contents", "header.xml")
    with open(h_path, "r", encoding="utf-8") as f:
        h_str = f.read()

    h_str = h_str.replace('pageInherit="1"', 'pageInherit="0"').replace('flags="56"', 'flags="0"')
    # v7.0.5: 표 셀·제목 표 문단 paraPr(템플릿 21·22) breakNonLatinWord BREAK_WORD → KEEP_WORD
    #         ('48/2명'·'RO/I' 같은 수치·약어·어절 토큰 중간 절단 방지 — base_pp_templates 추출 전에 적용)
    for _kw_pid in ("21", "22"):
        _m_kw = re.search(rf'(<hh:paraPr id="{_kw_pid}".*?</hh:paraPr>)', h_str, flags=re.DOTALL)
        if _m_kw and 'breakNonLatinWord="BREAK_WORD"' in _m_kw.group(1):
            h_str = h_str.replace(_m_kw.group(1), _m_kw.group(1).replace('breakNonLatinWord="BREAK_WORD"', 'breakNonLatinWord="KEEP_WORD"'), 1)
    # v6.9: 모든 fontface(7개 언어군)에 HY중고딕(id="6") 추가 — 참고자료 제목(19pt) 및 사진 캡션(12pt 굵게)용
    _hy_mid_font = '<hh:font id="6" face="HY중고딕" type="TTF" isEmbedded="0"><hh:typeInfo familyType="FCAT_GOTHIC" weight="6" proportion="0" contrast="0" strokeVariation="1" armStyle="1" letterform="1" midline="1" xHeight="1"/></hh:font>'
    h_str = h_str.replace('fontCnt="6">', 'fontCnt="7">').replace('</hh:fontface>', _hy_mid_font + '</hh:fontface>')

    m8 = re.search(r'(<hh:charPr id="8".*?</hh:charPr>)', h_str, flags=re.DOTALL)
    if m8:
        b8 = re.sub(r'height="\d+"', f'height="{t_height}"', m8.group(1), count=1)
        b8 = re.sub(r'<hh:ratio [^/]+/>', f'<hh:ratio hangul="{t_ratio}" latin="{t_ratio}" hanja="{t_ratio}" japanese="{t_ratio}" other="{t_ratio}" symbol="{t_ratio}" user="{t_ratio}"/>', b8)
        b8 = re.sub(r'<hh:spacing [^/]+/>', f'<hh:spacing hangul="{t_spacing}" latin="{t_spacing}" hanja="{t_spacing}" japanese="{t_spacing}" other="{t_spacing}" symbol="{t_spacing}" user="{t_spacing}"/>', b8)
        h_str = h_str.replace(m8.group(1), b8, 1)

    # v6.8: 본문 계층(□=13, ㅇ=14, ※=15, －=16) 장평 96% · 자간 -4% 명시적 강제 적용
    for cid in ("13", "14", "15", "16"):
        mc = re.search(rf'(<hh:charPr id="{cid}".*?</hh:charPr>)', h_str, flags=re.DOTALL)
        if mc:
            bc = re.sub(r'<hh:ratio [^/]+/>', f'<hh:ratio hangul="{BODY_RATIO}" latin="{BODY_RATIO}" hanja="{BODY_RATIO}" japanese="{BODY_RATIO}" other="{BODY_RATIO}" symbol="{BODY_RATIO}" user="{BODY_RATIO}"/>', mc.group(1))
            bc = re.sub(r'<hh:spacing [^/]+/>', f'<hh:spacing hangul="{BODY_SPACING}" latin="{BODY_SPACING}" hanja="{BODY_SPACING}" japanese="{BODY_SPACING}" other="{BODY_SPACING}" symbol="{BODY_SPACING}" user="{BODY_SPACING}"/>', bc)
            h_str = h_str.replace(mc.group(1), bc, 1)

    for cid in ("20", "21", "22"):
        mc = re.search(rf'(<hh:charPr id="{cid}".*?</hh:charPr>)', h_str, flags=re.DOTALL)
        if mc:
            bc = re.sub(r'<hh:ratio [^/]+/>', f'<hh:ratio hangul="{tbl_ratio}" latin="{tbl_ratio}" hanja="{tbl_ratio}" japanese="{tbl_ratio}" other="{tbl_ratio}" symbol="{tbl_ratio}" user="{tbl_ratio}"/>', mc.group(1))
            h_str = h_str.replace(mc.group(1), bc, 1)

    for pid in ("25", "26", "27", "28"):
        mp = re.search(rf'(<hh:paraPr id="{pid}".*?</hh:paraPr>)', h_str, flags=re.DOTALL)
        if mp:
            bp = re.sub(r'(<hh:lineSpacing type="PERCENT" value=")\d+(")', rf'\g<1>{line_sp}\g<2>', mp.group(1))
            if pid in ("25", "26"):
                bp = bp.replace('keepWithNext="0"', 'keepWithNext="1"')
            h_str = h_str.replace(mp.group(1), bp, 1)

    def make_cp(cid, fid, height, bold=False, ratio=96, spacing=-4):
        b = "<hh:bold/>" if bold else ""
        return (
            f'<hh:charPr id="{cid}" height="{height}" textColor="#000000" shadeColor="none" useFontSpace="0" useKerning="0" symMark="NONE" borderFillIDRef="1">'
            f'<hh:fontRef hangul="{fid}" latin="{fid}" hanja="{fid}" japanese="{fid}" other="{fid}" symbol="{fid}" user="{fid}"/>'
            f'<hh:ratio hangul="{ratio}" latin="{ratio}" hanja="{ratio}" japanese="{ratio}" other="{ratio}" symbol="{ratio}" user="{ratio}"/>'
            f'<hh:spacing hangul="{spacing}" latin="{spacing}" hanja="{spacing}" japanese="{spacing}" other="{spacing}" symbol="{spacing}" user="{spacing}"/>'
            f'<hh:relSz hangul="100" latin="100" hanja="100" japanese="100" other="100" symbol="100" user="100"/>'
            f'<hh:offset hangul="0" latin="0" hanja="0" japanese="0" other="0" symbol="0" user="0"/>{b}'
            f'<hh:underline type="NONE" shape="SOLID" color="#000000"/><hh:strikeout shape="NONE" color="#000000"/>'
            f'<hh:outline type="NONE"/><hh:shadow type="NONE" color="#B2B2B2" offsetX="10" offsetY="10"/></hh:charPr>'
        )

    # 23: 휴먼명조 14 굵게, 24: 돋움 14 굵게('), 25: 돋움 14 일반(')
    # 26: 괄호 전용 한컴돋움 12pt 장평 85% 일반, 27: 괄호 전용 한컴돋움 12pt 장평 85% 굵게
    ref_title_txt = (spec.get("reference") or {}).get("title", "")
    ref_compact_b = bool((spec.get("reference") or {}).get("compact_banner", False))
    # v6.9: 참고자료 제목 HY중고딕 19pt(fid=6) + 부기 괄호 한컴돋움 15pt(fid=0), 1줄 자동맞춤
    rt_h, rt_paren_h, rt_ratio, rt_sp, rt_lines = _fit_ref_title_style(
        ref_title_txt, base_h=REF_TITLE_MAIN_PT * 100, paren_base_h=REF_TITLE_PAREN_PT * 100
    )

    # v6.9 charPr: 34=참고자료 제목(HY중고딕 19pt), 41=참고자료 부기 괄호(한컴돋움 15pt), 42=사진 캡션(HY중고딕 12pt 굵게)
    cp_add = (
        make_cp(23, 3, 1400, True, BODY_RATIO, BODY_SPACING)
        + make_cp(24, 0, 1400, True, BODY_RATIO, BODY_SPACING)
        + make_cp(25, 0, 1400, False, BODY_RATIO, BODY_SPACING)
        + make_cp(26, 0, 1200, False, 85, -4)
        + make_cp(27, 0, 1200, True, 85, -4)
        + make_cp(28, 0, 1000, False, tbl_ratio, -4)
        + make_cp(29, 0, 1000, True, tbl_ratio, -4)
        + make_cp(30, 0, 1000, False, tbl_ratio, -4)
        + make_cp(31, 0, 1000, True, tbl_ratio, -4)
        + make_cp(32, 0, 1000, False, tbl_ratio, -4)
        + make_cp(33, 0, 1000, True, tbl_ratio, -4)
        + make_cp(34, 6, rt_h, True, rt_ratio, rt_sp)
        + make_cp(35, 0, 1000, False, tbl_ratio, -4)
        + make_cp(36, 0, 1000, True, tbl_ratio, -4)
        + make_cp(37, 0, 1000, False, tbl_ratio, -10)
        + make_cp(38, 0, 1000, True, tbl_ratio, -10)
        + make_cp(39, 0, 1200, False, tbl_ratio, -10)
        + make_cp(40, 0, 1200, True, tbl_ratio, -10)
        + make_cp(41, 0, rt_paren_h, False, min(96, rt_ratio), rt_sp)
        + make_cp(42, 6, 1200, True, 100, 0)
        + make_cp(43, 0, 1300, True, BODY_RATIO, BODY_SPACING)   # v7.0.5: ※ 노트 굵게(한컴돋움 13pt 굵게)
    )
    h_str = h_str.replace('<hh:charProperties itemCnt="23">', '<hh:charProperties itemCnt="44">').replace('</hh:charProperties>', cp_add + '</hh:charProperties>')
    bf_add = (
        '<hh:borderFill id="19" threeD="0" shadow="0" centerLine="NONE" breakCellSeparateLine="0">'
        '<hh:slash type="NONE" Crooked="0" isCounter="0"/><hh:backSlash type="NONE" Crooked="0" isCounter="0"/>'
        '<hh:leftBorder type="NONE" width="0.4 mm" color="#000000"/><hh:rightBorder type="SOLID" width="0.12 mm" color="#000000"/>'
        '<hh:topBorder type="SOLID" width="0.12 mm" color="#000000"/><hh:bottomBorder type="SOLID" width="0.12 mm" color="#000000"/>'
        '<hh:diagonal type="SOLID" width="0.1 mm" color="#000000"/></hh:borderFill>'
        '<hh:borderFill id="20" threeD="0" shadow="0" centerLine="NONE" breakCellSeparateLine="0">'
        '<hh:slash type="NONE" Crooked="0" isCounter="0"/><hh:backSlash type="NONE" Crooked="0" isCounter="0"/>'
        '<hh:leftBorder type="SOLID" width="0.12 mm" color="#000000"/><hh:rightBorder type="SOLID" width="0.12 mm" color="#000000"/>'
        '<hh:topBorder type="SOLID" width="0.12 mm" color="#000000"/><hh:bottomBorder type="SOLID" width="0.12 mm" color="#000000"/>'
        '<hh:diagonal type="SOLID" width="0.1 mm" color="#000000"/></hh:borderFill>'
        '<hh:borderFill id="21" threeD="0" shadow="0" centerLine="NONE" breakCellSeparateLine="0">'
        '<hh:slash type="NONE" Crooked="0" isCounter="0"/><hh:backSlash type="NONE" Crooked="0" isCounter="0"/>'
        '<hh:leftBorder type="SOLID" width="0.12 mm" color="#000000"/><hh:rightBorder type="NONE" width="0.4 mm" color="#000000"/>'
        '<hh:topBorder type="SOLID" width="0.12 mm" color="#000000"/><hh:bottomBorder type="SOLID" width="0.12 mm" color="#000000"/>'
        '<hh:diagonal type="SOLID" width="0.1 mm" color="#000000"/></hh:borderFill>'
    )
    bf_add += (
        '<hh:borderFill id="22" threeD="0" shadow="0" centerLine="NONE" breakCellSeparateLine="0">'
        '<hh:slash type="NONE" Crooked="0" isCounter="0"/><hh:backSlash type="NONE" Crooked="0" isCounter="0"/>'
        '<hh:leftBorder type="NONE" width="0.12 mm" color="#000000"/><hh:rightBorder type="NONE" width="0.12 mm" color="#000000"/>'
        '<hh:topBorder type="NONE" width="0.12 mm" color="#000000"/><hh:bottomBorder type="NONE" width="0.12 mm" color="#000000"/>'
        '<hh:diagonal type="SOLID" width="0.1 mm" color="#000000"/></hh:borderFill>'
        '<hh:borderFill id="23" threeD="0" shadow="0" centerLine="NONE" breakCellSeparateLine="0">'
        '<hh:slash type="NONE" Crooked="0" isCounter="0"/><hh:backSlash type="NONE" Crooked="0" isCounter="0"/>'
        '<hh:leftBorder type="SOLID" width="0.12 mm" color="#000000"/><hh:rightBorder type="SOLID" width="0.12 mm" color="#000000"/>'
        '<hh:topBorder type="SOLID" width="0.12 mm" color="#000000"/><hh:bottomBorder type="SOLID" width="0.12 mm" color="#000000"/>'
        '<hh:diagonal type="SOLID" width="0.1 mm" color="#000000"/></hh:borderFill>'
    )
    h_str = h_str.replace('<hh:borderFills itemCnt="18">', '<hh:borderFills itemCnt="23">').replace('</hh:borderFills>', bf_add + '</hh:borderFills>')


    pp_add = (
        '<hh:paraPr id="30" tabPrIDRef="0" condense="0" fontLineHeight="0" snapToGrid="1" suppressLineNumbers="0" checked="0" textDir="LTR">'
        '<hh:align horizontal="LEFT" vertical="BASELINE"/><hh:heading type="NONE" idRef="0" level="0"/>'
        '<hh:breakSetting breakLatinWord="KEEP_WORD" breakNonLatinWord="KEEP_WORD" widowOrphan="0" keepWithNext="0" keepLines="0" pageBreakBefore="0" lineWrap="BREAK"/>'
        '<hh:autoSpacing eAsianEng="0" eAsianNum="0"/>'
        '<hp:switch><hp:case hp:required-namespace="http://www.hancom.co.kr/hwpml/2016/HwpUnitChar">'
        '<hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="100" unit="HWPUNIT"/><hc:right value="100" unit="HWPUNIT"/><hc:prev value="0" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        '<hh:lineSpacing type="PERCENT" value="135" unit="HWPUNIT"/></hp:case>'
        '<hp:default><hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="200" unit="HWPUNIT"/><hc:right value="200" unit="HWPUNIT"/><hc:prev value="0" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        '<hh:lineSpacing type="PERCENT" value="135" unit="HWPUNIT"/></hp:default></hp:switch>'
        '<hh:border borderFillIDRef="1" offsetLeft="0" offsetRight="0" offsetTop="0" offsetBottom="0" connect="0" ignoreMargin="0"/></hh:paraPr>'
        '<hh:paraPr id="31" tabPrIDRef="0" condense="0" fontLineHeight="0" snapToGrid="1" suppressLineNumbers="0" checked="0" textDir="LTR">'
        '<hh:align horizontal="RIGHT" vertical="BASELINE"/><hh:heading type="NONE" idRef="0" level="0"/>'
        '<hh:breakSetting breakLatinWord="KEEP_WORD" breakNonLatinWord="KEEP_WORD" widowOrphan="0" keepWithNext="0" keepLines="0" pageBreakBefore="0" lineWrap="BREAK"/>'
        '<hh:autoSpacing eAsianEng="0" eAsianNum="0"/>'
        '<hp:switch><hp:case hp:required-namespace="http://www.hancom.co.kr/hwpml/2016/HwpUnitChar">'
        '<hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="100" unit="HWPUNIT"/><hc:right value="100" unit="HWPUNIT"/><hc:prev value="0" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        '<hh:lineSpacing type="PERCENT" value="135" unit="HWPUNIT"/></hp:case>'
        '<hp:default><hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="200" unit="HWPUNIT"/><hc:right value="200" unit="HWPUNIT"/><hc:prev value="0" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        '<hh:lineSpacing type="PERCENT" value="135" unit="HWPUNIT"/></hp:default></hp:switch>'
        '<hh:border borderFillIDRef="1" offsetLeft="0" offsetRight="0" offsetTop="0" offsetBottom="0" connect="0" ignoreMargin="0"/></hh:paraPr>'
        f'<hh:paraPr id="32" tabPrIDRef="0" condense="0" fontLineHeight="0" snapToGrid="1" suppressLineNumbers="0" checked="0" textDir="LTR">'
        f'<hh:align horizontal="LEFT" vertical="BASELINE"/><hh:heading type="NONE" idRef="0" level="0"/>'
        f'<hh:breakSetting breakLatinWord="KEEP_WORD" breakNonLatinWord="KEEP_WORD" widowOrphan="0" keepWithNext="1" keepLines="0" pageBreakBefore="0" lineWrap="BREAK"/>'
        f'<hh:autoSpacing eAsianEng="0" eAsianNum="0"/>'
        f'<hp:switch><hp:case hp:required-namespace="http://www.hancom.co.kr/hwpml/2016/HwpUnitChar">'
        f'<hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="0" unit="HWPUNIT"/><hc:right value="0" unit="HWPUNIT"/><hc:prev value="{h1_gap_pt * 100}" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        f'<hh:lineSpacing type="PERCENT" value="{line_sp}" unit="HWPUNIT"/></hp:case>'
        f'<hp:default><hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="0" unit="HWPUNIT"/><hc:right value="0" unit="HWPUNIT"/><hc:prev value="{h1_gap_pt * 200}" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        f'<hh:lineSpacing type="PERCENT" value="{line_sp}" unit="HWPUNIT"/></hp:default></hp:switch>'
        f'<hh:border borderFillIDRef="2" offsetLeft="0" offsetRight="0" offsetTop="0" offsetBottom="0" connect="0" ignoreMargin="0"/></hh:paraPr>'
    )
    pp_add += (
        '<hh:paraPr id="33" tabPrIDRef="0" condense="0" fontLineHeight="0" snapToGrid="1" suppressLineNumbers="0" checked="0" textDir="LTR">'
        '<hh:align horizontal="CENTER" vertical="BASELINE"/><hh:heading type="NONE" idRef="0" level="0"/>'
        '<hh:breakSetting breakLatinWord="KEEP_WORD" breakNonLatinWord="KEEP_WORD" widowOrphan="0" keepWithNext="0" keepLines="0" pageBreakBefore="0" lineWrap="BREAK"/>'
        '<hh:autoSpacing eAsianEng="0" eAsianNum="0"/>'
        '<hp:switch><hp:case hp:required-namespace="http://www.hancom.co.kr/hwpml/2016/HwpUnitChar">'
        '<hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="40" unit="HWPUNIT"/><hc:right value="40" unit="HWPUNIT"/><hc:prev value="0" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        '<hh:lineSpacing type="PERCENT" value="110" unit="HWPUNIT"/></hp:case>'
        '<hp:default><hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="80" unit="HWPUNIT"/><hc:right value="80" unit="HWPUNIT"/><hc:prev value="0" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        '<hh:lineSpacing type="PERCENT" value="110" unit="HWPUNIT"/></hp:default></hp:switch>'
        '<hh:border borderFillIDRef="1" offsetLeft="0" offsetRight="0" offsetTop="0" offsetBottom="0" connect="0" ignoreMargin="0"/></hh:paraPr>'
        '<hh:paraPr id="34" tabPrIDRef="0" condense="0" fontLineHeight="0" snapToGrid="1" suppressLineNumbers="0" checked="0" textDir="LTR">'
        '<hh:align horizontal="RIGHT" vertical="BASELINE"/><hh:heading type="NONE" idRef="0" level="0"/>'
        '<hh:breakSetting breakLatinWord="KEEP_WORD" breakNonLatinWord="KEEP_WORD" widowOrphan="0" keepWithNext="0" keepLines="0" pageBreakBefore="0" lineWrap="BREAK"/>'
        '<hh:autoSpacing eAsianEng="0" eAsianNum="0"/>'
        '<hp:switch><hp:case hp:required-namespace="http://www.hancom.co.kr/hwpml/2016/HwpUnitChar">'
        '<hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="40" unit="HWPUNIT"/><hc:right value="40" unit="HWPUNIT"/><hc:prev value="0" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        '<hh:lineSpacing type="PERCENT" value="110" unit="HWPUNIT"/></hp:case>'
        '<hp:default><hh:margin><hc:intent value="0" unit="HWPUNIT"/><hc:left value="80" unit="HWPUNIT"/><hc:right value="80" unit="HWPUNIT"/><hc:prev value="0" unit="HWPUNIT"/><hc:next value="0" unit="HWPUNIT"/></hh:margin>'
        '<hh:lineSpacing type="PERCENT" value="110" unit="HWPUNIT"/></hp:default></hp:switch>'
        '<hh:border borderFillIDRef="1" offsetLeft="0" offsetRight="0" offsetTop="0" offsetBottom="0" connect="0" ignoreMargin="0"/></hh:paraPr>'
    )
    # v6.4: 페이지별 독립 줄간격(190~230%), □ 위 간격(5~13pt), 표 위 문단 축소(160%/175%), 표 아래 여백(0~2pt) 동적 paraPr 생성
    if not page_configs:
        page_configs = [{"line_sp": line_sp, "h1_gap_pt": h1_gap_pt, "pre_tbl_sp": None, "tbl_bottom_pt": 0} for _ in optimized_pages]

    base_pp_templates = {}
    for bpid in ("20", "21", "25", "26", "27", "28", "29"):
        m_bp = re.search(rf'(<hh:paraPr id="{bpid}".*?</hh:paraPr>)', h_str, flags=re.DOTALL)
        if m_bp:
            base_pp_templates[bpid] = m_bp.group(1)

    next_pp_id = 35
    dyn_pp_cache = {}
    dyn_pp_xml = []

    def _get_dyn_pp(base_id: str, sp_val: int, prev_pt: int = 0, next_pt: int = 0, keep_next: bool = False) -> str:
        nonlocal next_pp_id
        key = (base_id, sp_val, prev_pt, next_pt, keep_next)
        if key in dyn_pp_cache:
            return dyn_pp_cache[key]
        new_id = str(next_pp_id)
        next_pp_id += 1
        tpl_xml = base_pp_templates[base_id]
        xml = re.sub(r'<hh:paraPr id="\d+"', f'<hh:paraPr id="{new_id}"', tpl_xml, count=1)
        xml = re.sub(r'(<hh:lineSpacing type="PERCENT" value=")\d+(")', rf'\g<1>{sp_val}\g<2>', xml)
        if keep_next:
            xml = xml.replace('keepWithNext="0"', 'keepWithNext="1"')
        # hp:case (HwpUnitChar) -> pt*100, hp:default -> pt*200
        parts = xml.split('<hp:default>')
        if len(parts) == 2:
            p_case = re.sub(r'(<hc:prev value=")\d+(")', rf'\g<1>{prev_pt * 100}\g<2>', parts[0])
            p_case = re.sub(r'(<hc:next value=")\d+(")', rf'\g<1>{next_pt * 100}\g<2>', p_case)
            p_def = re.sub(r'(<hc:prev value=")\d+(")', rf'\g<1>{prev_pt * 200}\g<2>', parts[1])
            p_def = re.sub(r'(<hc:next value=")\d+(")', rf'\g<1>{next_pt * 200}\g<2>', p_def)
            xml = p_case + '<hp:default>' + p_def
        dyn_pp_cache[key] = new_id
        dyn_pp_xml.append(xml)
        return new_id

    # v6.6: 셀 2줄 전용 paraPr — 좌측 정렬 + 내어쓰기(intent=-(불릿 폭), left=0)
    cell_pp_cache = {}

    def _get_cell_left_pp(bullet_w: int, compact: bool, fs_hu: int) -> str:
        nonlocal next_pp_id
        key = ("cell_left", int(bullet_w), bool(compact), int(fs_hu))
        if key in cell_pp_cache:
            return cell_pp_cache[key]
        base_pid = "33" if compact else "21"
        tpl_xml = base_pp_templates.get(base_pid)
        if tpl_xml is None:
            # v6.8: pp_add에 정의된 id="33"(줄간격 110%)도 함께 탐색해 h1(id="25") 폴백 버그 원천 차단
            m_t = re.search(rf'(<hh:paraPr id="{base_pid}".*?</hh:paraPr>)', h_str + pp_add, flags=re.DOTALL)
            tpl_xml = m_t.group(1) if m_t else base_pp_templates["21"]
        new_id = str(next_pp_id)
        next_pp_id += 1
        xml = re.sub(r'<hh:paraPr id="\d+"', f'<hh:paraPr id="{new_id}"', tpl_xml, count=1)
        xml = re.sub(r'(<hh:align horizontal=")[A-Z]+"', r'\g<1>LEFT"', xml, count=1)
        xml = xml.replace('keepWithNext="1"', 'keepWithNext="0"')
        parts = xml.split('<hp:default>')

        def _set_margins(part, mult):
            part = re.sub(r'(<hc:intent value=")-?\d+(")', rf'\g<1>{-int(bullet_w) * mult}\g<2>', part)
            part = re.sub(r'(<hc:left value=")\d+(")', r'\g<1>0\g<2>', part)
            part = re.sub(r'(<hc:right value=")\d+(")', rf'\g<1>{40 * mult}\g<2>', part)
            return part

        if len(parts) == 2:
            xml = _set_margins(parts[0], 1) + '<hp:default>' + _set_margins(parts[1], 2)
        else:
            xml = _set_margins(xml, 1)
        cell_pp_cache[key] = new_id
        dyn_pp_xml.append(xml)
        return new_id

    # 각 페이지에 필요한 동적 paraPr 사전 등록
    page_pp_maps = []
    for pi, pg_blocks in enumerate(optimized_pages):
        cfg = page_configs[pi] if pi < len(page_configs) else {"line_sp": line_sp, "h1_gap_pt": h1_gap_pt, "pre_tbl_sp": None, "tbl_bottom_pt": 0}
        p_sp = cfg["line_sp"]
        p_h1_gap = cfg["h1_gap_pt"]
        p_pre_sp = cfg.get("pre_tbl_sp")
        p_tbl_bot = cfg.get("tbl_bottom_pt", 0)
        pmap = {
            "h1_0": _get_dyn_pp("25", p_sp, prev_pt=0, keep_next=True),
            "h1_gap": _get_dyn_pp("25", p_sp, prev_pt=p_h1_gap, keep_next=True),
            "h2": _get_dyn_pp("26", p_sp, prev_pt=0, keep_next=True),
            "body": _get_dyn_pp("27", p_sp, prev_pt=0, keep_next=False),
            "note": _get_dyn_pp("28", p_sp, prev_pt=0, keep_next=False),
            "tbl_host": _get_dyn_pp("29", 160, prev_pt=0, next_pt=p_tbl_bot, keep_next=False) if p_tbl_bot > 0 else "29",
            # v6.7: 표 바로 뒤 □ 위 간격 — 표 호스트 문단의 '문단 아래(next)'에 표 아래 0~2pt + □ 위 5~13pt
            "tbl_host_h1": _get_dyn_pp("29", 160, prev_pt=0, next_pt=p_tbl_bot + p_h1_gap, keep_next=False),
            # v6.9: 표·사진틀 바로 뒤 ㅇ(h2) 위 2pt 간격 — 표/사진틀 호스트 문단의 next로 보장
            "tbl_host_h2": _get_dyn_pp("29", 160, prev_pt=0, next_pt=max(p_tbl_bot, H2_AFTER_TABLE_GAP_PT), keep_next=False),
            # v6.7: 1쪽 요약 박스 바로 뒤 첫 □ 위 간격도 요약 문단의 next로 보장
            "summary_host": _get_dyn_pp("20", 220, prev_pt=0, next_pt=p_h1_gap, keep_next=False),
            "pre_tbl": {}
        }
        if p_pre_sp is not None:
            for lvl_k, base_id, kn in (("h1_0", "25", True), ("h1_gap", "25", True), ("h2", "26", True), ("body", "27", False), ("note", "28", False)):
                for n_lines in (1, 2):
                    min_a = PRE_TBL_SP_MIN_1L if n_lines <= 1 else PRE_TBL_SP_MIN_2L
                    eff_pre = min(p_sp, max(min_a, p_pre_sp))
                    pv = p_h1_gap if lvl_k == "h1_gap" else 0
                    pmap["pre_tbl"][(lvl_k, n_lines)] = (_get_dyn_pp(base_id, eff_pre, prev_pt=pv, keep_next=kn), eff_pre)
        page_pp_maps.append((cfg, pmap))

    # v6.6: header.xml은 셀 2줄 paraPr까지 모두 만든 뒤(표 렌더 후) 기록한다 — 아래 "v6.6 deferred header write" 참조

    s_path = os.path.join(work_dir, "Contents", "section0.xml")
    s_tree = ET.parse(s_path)
    s_root = s_tree.getroot()
    orig_ps = s_root.findall(f"{HP}p")

    tpl_p0 = copy.deepcopy(orig_ps[0])
    tpl_p1 = copy.deepcopy(orig_ps[1])
    tpl_tbl = copy.deepcopy(orig_ps[8])
    tpl_ref = copy.deepcopy(orig_ps[27])

    for old_p in list(s_root):
        s_root.remove(old_p)

    # 1. 제목 표
    t0_tcs = tpl_p0.findall(f".//{HP}tc")
    t0_tcs[0].find(f".//{HP}t").text = title_text
    t0_lsa = t0_tcs[0].find(f".//{HP}linesegarray")
    if t0_lsa is not None:
        t_starts = [0] if t_lines <= 1 else _estimate_title_line_starts(title_text, t_height, t_ratio, t_spacing, 47791)
        for old_ls in list(t0_lsa):
            t0_lsa.remove(old_ls)
        t_sp_val = int(t_height * (0.35 if len(t_starts) > 1 else 0.6))
        cur_ty = 0
        for tli, ttpos in enumerate(t_starts):
            ET.SubElement(t0_lsa, f"{HP}lineseg", {
                "textpos": str(ttpos),
                "vertpos": str(cur_ty),
                "vertsize": str(t_height),
                "textheight": str(t_height),
                "baseline": str(int(t_height * 0.85)),
                "spacing": str(t_sp_val),
                "horzpos": "0",
                "horzsize": "47791",
                "flags": "393216" if tli == 0 else "1441792"
            })
            cur_ty += t_height + t_sp_val
        if len(t_starts) > 1:
            t0_cell_sz = t0_tcs[0].find(f"{HP}cellSz")
            if t0_cell_sz is not None:
                old_ch = int(t0_cell_sz.attrib.get("height", "5000"))
                t0_cell_sz.attrib["height"] = str(max(old_ch, cur_ty + 400))

    r1c0_runs = t0_tcs[1].findall(f".//{HP}run")
    r1c0_runs[0].find(f"{HP}t").text = "’"
    r1c0_runs[1].find(f"{HP}t").text = spec.get("date", "")

    r1c1_p = t0_tcs[2].find(f".//{HP}p")
    for old_r in list(r1c1_p.findall(f"{HP}run")):
        r1c1_p.remove(old_r)
    # v7.0.5: OWPML 스키마대로 run → linesegarray 순서 유지(기존에는 지운 run 뒤에 append해 linesegarray가 앞에 왔음)
    auth_run = ET.Element(f"{HP}run", {"charPrIDRef": "11"})
    _auth_lsa = r1c1_p.find(f"{HP}linesegarray")
    if _auth_lsa is not None:
        r1c1_p.insert(list(r1c1_p).index(_auth_lsa), auth_run)
    else:
        r1c1_p.append(auth_run)
    raw_auth = spec.get("author", "")
    author_val = "" if raw_auth == "NONE" else (raw_auth.strip() if raw_auth and raw_auth.strip() else DEFAULT_AUTHOR)
    if author_val:
        t_a = ET.SubElement(auth_run, f"{HP}t")
        t_a.text = author_val
    s_root.append(tpl_p0)

    # 2. 요약 박스 (최대 2줄 기준 높이 및 내부 linesegarray 정밀 갱신)
    summary_text = spec.get("summary", "")
    sum_starts = _estimate_summary_line_starts(summary_text)
    sum_h = _estimate_summary_height(summary_text)
    t1_tc = tpl_p1.find(f".//{HP}tc")
    t1_tc.find(f".//{HP}t").text = summary_text
    t1_inner_lsa = t1_tc.find(f".//{HP}linesegarray")
    if t1_inner_lsa is not None:
        for old_ls in list(t1_inner_lsa):
            t1_inner_lsa.remove(old_ls)
        cur_sy = 0
        for sli, stpos in enumerate(sum_starts):
            ET.SubElement(t1_inner_lsa, f"{HP}lineseg", {
                "textpos": str(stpos),
                "vertpos": str(cur_sy),
                "vertsize": "1500",
                "textheight": "1500",
                "baseline": "1275",
                "spacing": "900",
                "horzpos": "500",
                "horzsize": "46760",
                "flags": "393216" if sli == 0 else "1441792"
            })
            cur_sy += 2400
    tpl_p1.find(f".//{HP}sz").attrib["height"] = str(sum_h)
    t1_tc.find(f"{HP}cellSz").attrib["height"] = str(sum_h)
    ls_p1 = tpl_p1.find(f"{HP}linesegarray/{HP}lineseg")
    ls_p1.attrib["vertpos"] = "0"
    ls_p1.attrib["vertsize"] = str(sum_h + 280)
    ls_p1.attrib["textheight"] = str(sum_h + 280)
    ls_p1.attrib["baseline"] = str(int((sum_h + 280) * 0.85))
    # v6.7: 요약 박스 문단 다음(first □)과의 간격을 요약 호스트 문단의 next로 보장
    if (optimized_pages and optimized_pages[0] and optimized_pages[0][0]["type"] == "h1"
            and page_pp_maps):
        tpl_p1.attrib["paraPrIDRef"] = page_pp_maps[0][1]["summary_host"]
    s_root.append(tpl_p1)

    table_violations = []

    def make_table(tid: int, headers: list, rows_data: list, col_widths: list, page_break: str = "0",
                   font_size_pt: float = 12.0, compact: bool = False) -> ET.Element:
        """v6.6: 공유 레이아웃(_compute_table_layout)으로 표 생성 — 글자 10~12pt·장평 80~90%
        ·셀 ≤2줄·숫자 셀 1줄·2줄 셀 불릿/좌측정렬/내어쓰기·빈 셀도 문단 1개 보장."""
        lay = _compute_table_layout(headers, rows_data, col_widths, font_size_pt, compact, tbl_ratio, rebalance=True)
        fs_hu = lay["fs_hu"]
        adj_widths = lay["widths"]
        for v in lay["violations"]:
            vv = dict(v)
            vv["table_id"] = tid
            table_violations.append(vv)
        p_tbl = copy.deepcopy(tpl_tbl)
        p_tbl.attrib["pageBreak"] = page_break
        tbl = p_tbl.find(f".//{HP}tbl")
        tbl.attrib["id"] = str(tid)
        ncols = len(headers)
        tbl.attrib["rowCnt"] = str(1 + len(rows_data))
        tbl.attrib["colCnt"] = str(ncols)
        tbl.find(f"{HP}sz").attrib["width"] = str(sum(adj_widths))
        if compact:
            in_m = tbl.find(f"{HP}inMargin")
            if in_m is not None:
                in_m.attrib["left"] = "120"
                in_m.attrib["right"] = "120"
                in_m.attrib["top"] = "40"
                in_m.attrib["bottom"] = "40"

        orig_trs = tbl.findall(f"{HP}tr")
        tr_hdr, tr_mid, tr_bot = copy.deepcopy(orig_trs[0]), copy.deepcopy(orig_trs[1]), copy.deepcopy(orig_trs[-1])
        for old_tr in orig_trs:
            tbl.remove(old_tr)

        line_sp_hu = lay["line_sp_hu"]
        row_heights = lay["row_heights"]

        def build_r(r_idx, is_hdr, is_last):
            cells = lay["rows"][r_idx]
            rh = row_heights[r_idx]
            tr = copy.deepcopy(tr_hdr if is_hdr else (tr_bot if is_last else tr_mid))
            otcs = tr.findall(f"{HP}tc")
            tcl, tcm, tcr = copy.deepcopy(otcs[0]), copy.deepcopy(otcs[1]), copy.deepcopy(otcs[2])
            for old_tc in otcs:
                tr.remove(old_tc)
            for ci in range(ncols):
                cl = cells[ci]
                tc = copy.deepcopy(tcl if ci == 0 else (tcr if ci == ncols - 1 else tcm))
                # 표 선 서식: 맨위 색깔박스(r_idx==0) 아래만 겹선, 나머지 내부 선(r_idx>=2 중간행)은 홑선(19/20/21)
                if (not is_hdr) and (not is_last) and r_idx >= 2:
                    tc.attrib["borderFillIDRef"] = "19" if ci == 0 else ("21" if ci == ncols - 1 else "20")
                if compact:
                    cm = tc.find(f"{HP}cellMargin")
                    if cm is not None:
                        cm.attrib["left"] = "120"
                        cm.attrib["right"] = "120"
                        cm.attrib["top"] = "40"
                        cm.attrib["bottom"] = "40"
                tc.find(f"{HP}cellAddr").attrib["colAddr"] = str(ci)
                tc.find(f"{HP}cellAddr").attrib["rowAddr"] = str(r_idx)
                tc.find(f"{HP}cellSz").attrib["width"] = str(adj_widths[ci])
                tc.find(f"{HP}cellSz").attrib["height"] = str(rh)
                sub = tc.find(f"{HP}subList")
                for old_p in list(sub):
                    sub.remove(old_p)
                # 셀 문단 서식: 2줄 셀은 좌측정렬+내어쓰기, 1줄 셀은 v6.5 규칙(헤더/비수치=가운데, 수치=우측)
                if cl["nlines"] >= 2 and cl["hanging"] > 0:
                    app = _get_cell_left_pp(cl["hanging"], compact, fs_hu)
                else:
                    if is_hdr:
                        app = "33" if compact else "21"
                    elif lay["col_is_numeric"][ci]:
                        app = "34" if compact else "31"
                    else:
                        app = "33" if compact else "21"
                avw = cl["avw"]
                runs = _cell_runs_for_text(cl["text"], cl["cid"], is_hdr, compact, fs_hu)
                cp, _cv = _make_para_from_runs(app, runs, fs_hu, line_sp_hu, avw,
                                               start_vertpos=0, hanging_indent=cl["hanging"], keep_word=True)
                sub.append(cp)
                tr.append(tc)
            return tr

        n_rows = len(lay["rows"])
        for r_idx in range(n_rows):
            is_hdr = (r_idx == 0)
            is_last = (r_idx == n_rows - 1) and (not is_hdr)
            tbl.append(build_r(r_idx, is_hdr, is_last))
        th = sum(row_heights)
        tbl.find(f"{HP}sz").attrib["height"] = str(th)
        ls_o = p_tbl.find(f"{HP}linesegarray/{HP}lineseg")
        if ls_o is not None:
            ls_o.attrib["vertpos"] = "0"
            ls_o.attrib["vertsize"] = str(th + 280)
            ls_o.attrib["textheight"] = str(th + 280)
            ls_o.attrib["baseline"] = str(int((th + 280) * 0.85))
        return p_tbl

    tid_seq = 1262696000
    pic_id_seq = 1281454340
    img_idx_seq = 0
    embedded_images = []  # [{"id": "image1", "href": "BinData/image1.png", "mime": "image/png", "hashkey": "..."}]
    sp_factor = (line_sp - 100) / 100.0
    HC_TAG = f"{{{NAMESPACES['hc']}}}"

    def make_photo_grid(tid: int, block: dict, page_break: str = "0", max_total_h: int = None) -> ET.Element:
        """v6.9: 사진삽입 서식.hwpx 기반 사진틀 생성 — v7.0.3: 1칸(사진 1장 단독)/2칸/3칸.
        - 외곽선 0.12mm 실선(bf 23), 내부 칸 구분선 없음(bf 22)
        - 사진: 글자처럼 취급(treatAsChar=1) + 가운데정렬(paraPr 21), 셀 내 94~97% 채움, 틀 내 동일 크기
        - 1칸(cols==1): 셀 폭 48,800 유지, 세로는 원본 종횡비, max_total_h(페이지 남은 높이) 안으로 비율 유지 축소
        - 하단 캡션: <설명> 1줄, HY중고딕 12pt 굵게(cid 42), 가운데정렬
        """
        nonlocal pic_id_seq, img_idx_seq
        lay = _compute_photo_grid_layout(block, max_total_h=max_total_h)
        cols = lay["cols"]
        col_widths = lay["col_widths"]
        pic_w, pic_h = lay["pic_w"], lay["pic_h"]
        photo_row_h, cap_row_h = lay["photo_row_h"], lay["cap_row_h"]

        p_tbl = copy.deepcopy(tpl_tbl)
        p_tbl.attrib["pageBreak"] = page_break
        tbl = p_tbl.find(f".//{HP}tbl")
        tbl.attrib["id"] = str(tid)
        tbl.attrib["rowCnt"] = "2"
        tbl.attrib["colCnt"] = str(cols)
        tbl.attrib["borderFillIDRef"] = "23"
        tbl.find(f"{HP}sz").attrib["width"] = str(lay["total_w"])
        tbl.find(f"{HP}sz").attrib["height"] = str(photo_row_h + cap_row_h)
        in_m = tbl.find(f"{HP}inMargin")
        if in_m is not None:
            in_m.attrib["left"] = "0"
            in_m.attrib["right"] = "0"
            in_m.attrib["top"] = "0"
            in_m.attrib["bottom"] = "0"

        orig_trs = tbl.findall(f"{HP}tr")
        tpl_tc = copy.deepcopy(orig_trs[1].findall(f"{HP}tc")[0])
        for old_tr in orig_trs:
            tbl.remove(old_tr)

        tr_pic = ET.Element(f"{HP}tr")
        tr_cap = ET.Element(f"{HP}tr")
        bindata_dir = os.path.join(work_dir, "BinData")

        for ci in range(cols):
            it = lay["items"][ci]
            cw = col_widths[ci]

            # Row 0: 사진 셀
            tc0 = copy.deepcopy(tpl_tc)
            tc0.attrib["borderFillIDRef"] = "22"
            tc0.find(f"{HP}cellAddr").attrib["colAddr"] = str(ci)
            tc0.find(f"{HP}cellAddr").attrib["rowAddr"] = "0"
            tc0.find(f"{HP}cellSz").attrib["width"] = str(cw)
            tc0.find(f"{HP}cellSz").attrib["height"] = str(photo_row_h)
            cm0 = tc0.find(f"{HP}cellMargin")
            if cm0 is not None:
                cm0.attrib["left"] = "240"
                cm0.attrib["right"] = "240"
                cm0.attrib["top"] = "141"
                cm0.attrib["bottom"] = "141"
            sub0 = tc0.find(f"{HP}subList")
            for old_p in list(sub0):
                sub0.remove(old_p)

            p_pic = ET.Element(f"{HP}p", {
                "id": "0", "paraPrIDRef": "21", "styleIDRef": "0",
                "pageBreak": "0", "columnBreak": "0", "merged": "0"
            })
            if it["img"] is not None:
                os.makedirs(bindata_dir, exist_ok=True)
                img_idx_seq += 1
                img_id = f"image{img_idx_seq}"
                img_ext = it["img"]["ext"]
                img_href = f"BinData/{img_id}.{img_ext}"
                with open(os.path.join(work_dir, img_href), "wb") as bf:
                    bf.write(it["img"]["raw"])
                hkey = base64.b64encode(hashlib.md5(it["img"]["raw"]).digest()).decode("ascii")
                embedded_images.append({
                    "id": img_id, "href": img_href, "mime": it["img"]["mime"], "hashkey": hkey
                })
                pic_id_seq += 1
                org_w = it["img"]["px_w"] * 75
                org_h = it["img"]["px_h"] * 75
                sx = f"{pic_w / float(org_w):.6f}"
                sy = f"{pic_h / float(org_h):.6f}"

                r_pic = ET.SubElement(p_pic, f"{HP}run", {"charPrIDRef": "42"})
                pic_el = ET.SubElement(r_pic, f"{HP}pic", {
                    "id": str(pic_id_seq), "zOrder": str(img_idx_seq + 1),
                    "numberingType": "PICTURE", "textWrap": "TOP_AND_BOTTOM",
                    "textFlow": "BOTH_SIDES", "lock": "0", "dropcapstyle": "None",
                    "href": "", "groupLevel": "0", "instid": str(207712500 + img_idx_seq),
                    "reverse": "0"
                })
                ET.SubElement(pic_el, f"{HP}offset", {"x": "0", "y": "0"})
                ET.SubElement(pic_el, f"{HP}orgSz", {"width": str(org_w), "height": str(org_h)})
                ET.SubElement(pic_el, f"{HP}curSz", {"width": str(pic_w), "height": str(pic_h)})
                ET.SubElement(pic_el, f"{HP}flip", {"horizontal": "0", "vertical": "0"})
                ET.SubElement(pic_el, f"{HP}rotationInfo", {
                    "angle": "0", "centerX": str(pic_w // 2), "centerY": str(pic_h // 2), "rotateimage": "1"
                })
                ri_el = ET.SubElement(pic_el, f"{HP}renderingInfo")
                ET.SubElement(ri_el, f"{HC_TAG}transMatrix", {"e1": "1", "e2": "0", "e3": "0", "e4": "0", "e5": "1", "e6": "0"})
                ET.SubElement(ri_el, f"{HC_TAG}scaMatrix", {"e1": sx, "e2": "0", "e3": "0", "e4": "0", "e5": sy, "e6": "0"})
                ET.SubElement(ri_el, f"{HC_TAG}rotMatrix", {"e1": "1", "e2": "0", "e3": "0", "e4": "0", "e5": "1", "e6": "0"})
                ET.SubElement(pic_el, f"{HC_TAG}img", {
                    "binaryItemIDRef": img_id, "bright": "0", "contrast": "0", "effect": "REAL_PIC", "alpha": "0"
                })
                ir_el = ET.SubElement(pic_el, f"{HP}imgRect")
                ET.SubElement(ir_el, f"{HC_TAG}pt0", {"x": "0", "y": "0"})
                ET.SubElement(ir_el, f"{HC_TAG}pt1", {"x": str(org_w), "y": "0"})
                ET.SubElement(ir_el, f"{HC_TAG}pt2", {"x": str(org_w), "y": str(org_h)})
                ET.SubElement(ir_el, f"{HC_TAG}pt3", {"x": "0", "y": str(org_h)})
                ET.SubElement(pic_el, f"{HP}imgClip", {"left": "0", "right": str(org_w), "top": "0", "bottom": str(org_h)})
                ET.SubElement(pic_el, f"{HP}inMargin", {"left": "0", "right": "0", "top": "0", "bottom": "0"})
                ET.SubElement(pic_el, f"{HP}imgDim", {"dimwidth": str(org_w), "dimheight": str(org_h)})
                ET.SubElement(pic_el, f"{HP}effects")
                ET.SubElement(pic_el, f"{HP}sz", {
                    "width": str(pic_w), "widthRelTo": "ABSOLUTE",
                    "height": str(pic_h), "heightRelTo": "ABSOLUTE", "protect": "0"
                })
                ET.SubElement(pic_el, f"{HP}pos", {
                    "treatAsChar": "1", "affectLSpacing": "0", "flowWithText": "1",
                    "allowOverlap": "0", "holdAnchorAndSO": "0", "vertRelTo": "PARA",
                    "horzRelTo": "PARA", "vertAlign": "TOP", "horzAlign": "LEFT",
                    "vertOffset": "0", "horzOffset": "0"
                })
                ET.SubElement(pic_el, f"{HP}outMargin", {"left": "0", "right": "0", "top": "0", "bottom": "0"})
                ET.SubElement(r_pic, f"{HP}t")
                lsa0 = ET.SubElement(p_pic, f"{HP}linesegarray")
                ET.SubElement(lsa0, f"{HP}lineseg", {
                    "textpos": "0", "vertpos": "0", "vertsize": str(pic_h),
                    "textheight": str(pic_h), "baseline": str(int(pic_h * 0.85)),
                    "spacing": "300", "horzpos": "0", "horzsize": str(cw - 480), "flags": "393216"
                })
            else:
                r_ph = ET.SubElement(p_pic, f"{HP}run", {"charPrIDRef": "42"})
                t_ph = ET.SubElement(r_ph, f"{HP}t")
                t_ph.text = "(사진 삽입 영역)"
                lsa0 = ET.SubElement(p_pic, f"{HP}linesegarray")
                ET.SubElement(lsa0, f"{HP}lineseg", {
                    "textpos": "0", "vertpos": "0", "vertsize": "1200",
                    "textheight": "1200", "baseline": "1020",
                    "spacing": "720", "horzpos": "0", "horzsize": str(cw - 480), "flags": "393216"
                })
            sub0.append(p_pic)
            tr_pic.append(tc0)

            # Row 1: 캡션 셀 (<OOO>, HY중고딕 12pt 굵게, 가운데정렬, 1줄)
            tc1 = copy.deepcopy(tpl_tc)
            tc1.attrib["borderFillIDRef"] = "22"
            tc1.find(f"{HP}cellAddr").attrib["colAddr"] = str(ci)
            tc1.find(f"{HP}cellAddr").attrib["rowAddr"] = "1"
            tc1.find(f"{HP}cellSz").attrib["width"] = str(cw)
            tc1.find(f"{HP}cellSz").attrib["height"] = str(cap_row_h)
            cm1 = tc1.find(f"{HP}cellMargin")
            if cm1 is not None:
                cm1.attrib["left"] = "240"
                cm1.attrib["right"] = "240"
                cm1.attrib["top"] = "100"
                cm1.attrib["bottom"] = "100"
            sub1 = tc1.find(f"{HP}subList")
            for old_p in list(sub1):
                sub1.remove(old_p)
            p_cap, _ = _make_para_from_runs("21", [("42", it["caption"])], 1200, 720, cw - 480, start_vertpos=0, keep_word=True)
            sub1.append(p_cap)
            tr_cap.append(tc1)

        tbl.append(tr_pic)
        tbl.append(tr_cap)
        th = photo_row_h + cap_row_h
        ls_o = p_tbl.find(f"{HP}linesegarray/{HP}lineseg")
        if ls_o is not None:
            ls_o.attrib["vertpos"] = "0"
            ls_o.attrib["vertsize"] = str(th + 280)
            ls_o.attrib["textheight"] = str(th + 280)
            ls_o.attrib["baseline"] = str(int((th + 280) * 0.85))
        return p_tbl

    def render_blocks(blocks, force_first_pb=False, is_first_page=False, p_cfg=None, p_map=None, allow_table_pb=False,
                      base_header_h=0):
        nonlocal tid_seq
        cur_sp = p_cfg["line_sp"] if p_cfg else line_sp
        cur_gap_pt = p_cfg["h1_gap_pt"] if p_cfg else h1_gap_pt
        cur_pre_tbl = p_cfg.get("pre_tbl_sp") if p_cfg else None
        cur_tbl_bot = (p_cfg.get("tbl_bottom_pt", 0) if p_cfg else 0) or 0
        # v7.0.3: 현재 페이지에 이미 놓인 블록·요소 추적 (1칸 단독 사진틀 페이지 남은 높이 계산·다음 쪽 넘김용)
        page_items = []
        page_base_h = int(base_header_h)
        page_is_doc_first = bool(is_first_page)
        for bi, b in enumerate(blocks):
            bt = b["type"]
            raw_pb = "1" if (bi == 0 and force_first_pb) else str(b.get("page_break", "0"))
            # v6.8: 본문 쪽바뀜은 □(h1)·○(h2)에서만 허용, 참고자료(allow_table_pb=True)에서는 대용량 표 분할(규칙 7)용 table page_break도 허용
            allowed_pb = (bi == 0) or (bt in PAGE_BREAK_LEVELS) or (allow_table_pb and bt == "table")
            pb = "1" if (raw_pb == "1" and allowed_pb) else "0"
            if pb == "1":
                page_items = []
                page_base_h = 0
                page_is_doc_first = False
            is_pre_tbl = _is_pre_table_idx(blocks, bi)
            b_lines = _get_block_lines_count(b) if bt in ("h1", "h2", "body", "note") else 1
            eff_sp = cur_sp

            if bt == "h1":
                # v6.7: 앞이 표(요약 박스 포함)면 간격은 앞 표 호스트 문단의 next가 담당 → □ prev=0
                prev_is_table = (bi == 0) or (blocks[bi - 1]["type"] in ("table", "photo_grid"))
                use_gap = (not prev_is_table) and (bi > 0) and (pb != "1") and ((p_cfg["h1_gap_pt"] if p_cfg else h1_gap_pt) > 0)
                lvl_k = "h1_gap" if use_gap else "h1_0"
                if p_map:
                    if is_pre_tbl and (lvl_k, min(2, b_lines)) in p_map["pre_tbl"]:
                        pp_id, eff_sp = p_map["pre_tbl"][(lvl_k, min(2, b_lines))]
                    else:
                        pp_id = p_map[lvl_k]
                else:
                    pp_id = "32" if use_gap else "25"
                sf = (eff_sp - 100) / 100.0
                p_el, _ = _make_para_from_runs(pp_id, _build_h1_runs(b["text"]), 1700, int(1700 * sf), 48800, page_break=pb)
                s_root.append(p_el)
            elif bt == "h2":
                if p_map:
                    if is_pre_tbl and ("h2", min(2, b_lines)) in p_map["pre_tbl"]:
                        pp_id, eff_sp = p_map["pre_tbl"][("h2", min(2, b_lines))]
                    else:
                        pp_id = p_map["h2"]
                else:
                    pp_id = "26"
                sf = (eff_sp - 100) / 100.0
                p_el, _ = _make_para_from_runs(pp_id, _build_h2_runs(b["text"]), 1500, int(1500 * sf), 48800, page_break=pb, hanging_indent=2770)
                s_root.append(p_el)
            elif bt == "body":
                if p_map:
                    if is_pre_tbl and ("body", min(2, b_lines)) in p_map["pre_tbl"]:
                        pp_id, eff_sp = p_map["pre_tbl"][("body", min(2, b_lines))]
                    else:
                        pp_id = p_map["body"]
                else:
                    pp_id = "27"
                sf = (eff_sp - 100) / 100.0
                p_el, _ = _make_para_from_runs(pp_id, _build_body_runs_hm(b["text"]), 1400, int(1400 * sf), 48800, page_break=pb, hanging_indent=3870)
                s_root.append(p_el)
            elif bt == "note":
                if p_map:
                    if is_pre_tbl and ("note", min(2, b_lines)) in p_map["pre_tbl"]:
                        pp_id, eff_sp = p_map["pre_tbl"][("note", min(2, b_lines))]
                    else:
                        pp_id = p_map["note"]
                else:
                    pp_id = "28"
                sf = (eff_sp - 100) / 100.0
                p_el, _ = _make_para_from_runs(pp_id, _build_note_runs(b["text"]), 1300, int(1300 * sf), 48800, page_break=pb, hanging_indent=4800)
                s_root.append(p_el)
            elif bt == "table":
                tid_seq += 1
                p_tbl = make_table(
                    tid_seq, b["headers"], b["rows"], b["widths"], page_break=pb,
                    font_size_pt=float(b.get("font_size_pt", 12.0)),
                    compact=bool(b.get("compact", False))
                )
                next_is_h1 = (bi + 1 < len(blocks) and blocks[bi + 1]["type"] == "h1"
                              and str(blocks[bi + 1].get("page_break", "0")) != "1")
                next_is_h2 = (bi + 1 < len(blocks) and blocks[bi + 1]["type"] == "h2"
                              and str(blocks[bi + 1].get("page_break", "0")) != "1")
                if p_map:
                    if next_is_h1 and p_map.get("tbl_host_h1"):
                        p_tbl.attrib["paraPrIDRef"] = p_map["tbl_host_h1"]
                    elif next_is_h2 and p_map.get("tbl_host_h2"):
                        p_tbl.attrib["paraPrIDRef"] = p_map["tbl_host_h2"]
                    elif p_map.get("tbl_host"):
                        p_tbl.attrib["paraPrIDRef"] = p_map["tbl_host"]
                s_root.append(p_tbl)
            elif bt == "photo_grid":
                tid_seq += 1
                next_is_h1 = (bi + 1 < len(blocks) and blocks[bi + 1]["type"] == "h1"
                              and str(blocks[bi + 1].get("page_break", "0")) != "1")
                next_is_h2 = (bi + 1 < len(blocks) and blocks[bi + 1]["type"] == "h2"
                              and str(blocks[bi + 1].get("page_break", "0")) != "1")
                max_total_h = None
                if _photo_grid_cols(b) == 1:
                    # v7.0.3: 1칸 단독 틀(사진 1장) — 이 페이지의 남은 가용 높이를 계산해 그 안으로 맞춘다(페이지 넘김 방지)
                    _seg = [it[0] for it in page_items]
                    _used = _calc_blocks_height_on_page(
                        _seg, cur_sp, tbl_ratio, cur_gap_pt,
                        is_first_page=page_is_doc_first, pre_tbl_sp=cur_pre_tbl,
                        tbl_bottom_pt=cur_tbl_bot, base_header_h=page_base_h
                    )
                    _tail_h = 0
                    if bi + 1 < len(blocks):
                        _tail_h = _calc_blocks_height_on_page(
                            blocks[bi + 1:], cur_sp, tbl_ratio, cur_gap_pt,
                            is_first_page=True, pre_tbl_sp=cur_pre_tbl,
                            tbl_bottom_pt=cur_tbl_bot, base_header_h=0
                        )
                    max_total_h = _photo_single_max_for(_used, next_is_h2=next_is_h2, tbl_bottom_pt=cur_tbl_bot) - _tail_h
                    _lay0 = _compute_photo_grid_layout(b)
                    _lay_fit = _compute_photo_grid_layout(b, max_total_h=max_total_h) if _lay0["total_h"] > max_total_h else _lay0
                    if _lay_fit["fit_shrunk"] and _lay_fit["pic_h"] < PHOTO_SINGLE_MIN_PIC_H:
                        # 남은 높이가 너무 작아 사실상 우표 크기 → 다음 쪽으로 넘김:
                        # 직전 □(없으면 ㅇ) 제목에 page_break="1"을 넘겨(쪽바뀜 1순위 □·2순위 ○ 규칙 유지) 그 쪽 가용 높이로 재계산
                        _push_idx = None
                        for _k in range(len(page_items) - 1, -1, -1):
                            if page_items[_k][0]["type"] == "h1":
                                _push_idx = _k
                                break
                        if _push_idx is None:
                            for _k in range(len(page_items) - 1, -1, -1):
                                if page_items[_k][0]["type"] == "h2":
                                    _push_idx = _k
                                    break
                        if _push_idx is not None and _push_idx > 0:
                            _hb, _hel = page_items[_push_idx]
                            _hel.attrib["pageBreak"] = "1"
                            if _hb["type"] == "h1" and p_map and p_map.get("h1_0"):
                                _hel.attrib["paraPrIDRef"] = p_map["h1_0"]  # 쪽 첫 □는 위 간격 0pt
                            page_items = page_items[_push_idx:]
                            page_base_h = 0
                            page_is_doc_first = False
                            _seg = [it[0] for it in page_items]
                            _used = _calc_blocks_height_on_page(
                                _seg, cur_sp, tbl_ratio, cur_gap_pt,
                                is_first_page=False, pre_tbl_sp=None,
                                tbl_bottom_pt=cur_tbl_bot, base_header_h=0
                            )
                            max_total_h = _photo_single_max_for(_used, next_is_h2=next_is_h2, tbl_bottom_pt=cur_tbl_bot) - _tail_h
                        else:
                            # 앞서 쪽을 가를 □·ㅇ 제목이 없는 예외 → 최소 크기로라도 같은 쪽에 배치
                            max_total_h = max(max_total_h, PHOTO_SINGLE_MIN_TOTAL_H)
                p_pg = make_photo_grid(tid_seq, b, page_break=pb, max_total_h=max_total_h)
                if p_map:
                    if next_is_h1 and p_map.get("tbl_host_h1"):
                        p_pg.attrib["paraPrIDRef"] = p_map["tbl_host_h1"]
                    elif next_is_h2 and p_map.get("tbl_host_h2"):
                        p_pg.attrib["paraPrIDRef"] = p_map["tbl_host_h2"]
                    elif p_map.get("tbl_host"):
                        p_pg.attrib["paraPrIDRef"] = p_map["tbl_host"]
                s_root.append(p_pg)
            page_items.append((b, list(s_root)[-1]))

    page1_header_h_est = 9415 + sum_h + 1480
    for pi, page_blocks in enumerate(optimized_pages):
        p_cfg, p_map = page_pp_maps[pi]
        render_blocks(page_blocks, force_first_pb=(pi > 0), is_first_page=(pi == 0), p_cfg=p_cfg, p_map=p_map,
                      base_header_h=(page1_header_h_est if pi == 0 else 0))

    if "reference" in spec and spec["reference"]:
        ref_cfg = spec["reference"]
        ref_h1_gap = max(REF_H1_GAP_MIN_PT, min(REF_H1_GAP_MAX_PT, int(ref_cfg.get("h1_gap_pt", REF_H1_GAP_DEFAULT_PT))))
        ref_blocks = ref_cfg.get("blocks", [])
        ref_p_map = {
            "h1_0": _get_dyn_pp("25", line_sp, prev_pt=0, keep_next=True),
            "h1_gap": _get_dyn_pp("25", line_sp, prev_pt=ref_h1_gap, keep_next=True),
            "h2": _get_dyn_pp("26", line_sp, prev_pt=0, keep_next=True),
            "body": _get_dyn_pp("27", line_sp, prev_pt=0, keep_next=False),
            "note": _get_dyn_pp("28", line_sp, prev_pt=0, keep_next=False),
            "tbl_host": "29",
            "tbl_host_h1": _get_dyn_pp("29", 160, prev_pt=0, next_pt=ref_h1_gap, keep_next=False),
            "tbl_host_h2": _get_dyn_pp("29", 160, prev_pt=0, next_pt=H2_AFTER_TABLE_GAP_PT, keep_next=False),
            "pre_tbl": {}
        }
        ref_p_cfg = {"line_sp": line_sp, "h1_gap_pt": ref_h1_gap, "pre_tbl_sp": None, "tbl_bottom_pt": 0}
        if ref_cfg.get("hide_banner", False):
            # 배너 생략 시에도 첫 □ 위 3~5pt 적용
            if ref_blocks and ref_blocks[0].get("type") == "h1":
                ref_p_map["h1_0"] = ref_p_map["h1_gap"]
            render_blocks(ref_blocks, force_first_pb=True, p_map=ref_p_map, allow_table_pb=True,
                          p_cfg=ref_p_cfg, base_header_h=0)
        else:
            tpl_ref.attrib["pageBreak"] = "1"
            rtcs = tpl_ref.findall(f".//{HP}tc")
            rtcs[0].find(f".//{HP}t").text = ref_cfg.get("badge", "참고자료")
            # v6.9: 참고자료 제목 HY중고딕 19pt(cid=34) + 부기 괄호 한컴돋움 15pt(cid=41) 분리 렌더링
            r_title_p = rtcs[1].find(f".//{HP}p")
            if r_title_p is not None:
                for old_r in list(r_title_p.findall(f"{HP}run")):
                    r_title_p.remove(old_r)
                r_lsa = r_title_p.find(f"{HP}linesegarray")
                if r_lsa is not None:
                    r_title_p.remove(r_lsa)
                for r_cid, r_seg in _split_ref_title_runs(ref_cfg.get("title", "")):
                    rr = ET.SubElement(r_title_p, f"{HP}run", {"charPrIDRef": r_cid})
                    tt = ET.SubElement(rr, f"{HP}t")
                    tt.text = r_seg
                r_lsa_new = ET.SubElement(r_title_p, f"{HP}linesegarray")
                ET.SubElement(r_lsa_new, f"{HP}lineseg", {
                    "textpos": "0", "vertpos": "0",
                    "vertsize": str(rt_h), "textheight": str(rt_h),
                    "baseline": str(int(rt_h * 0.85)), "spacing": str(int(rt_h * 0.5)),
                    "horzpos": "0", "horzsize": "39800", "flags": "393216"
                })
            if ref_cfg.get("compact_banner", False):
                sz_el = tpl_ref.find(f".//{HP}tbl/{HP}sz")
                if sz_el is not None:
                    sz_el.attrib["height"] = "2500"
                for rtc in rtcs:
                    csz = rtc.find(f"{HP}cellSz")
                    if csz is not None:
                        csz.attrib["height"] = "2500"
                ls_ref = tpl_ref.find(f"{HP}linesegarray/{HP}lineseg")
                if ls_ref is not None:
                    ls_ref.attrib["vertsize"] = "2700"
                    ls_ref.attrib["textheight"] = "2700"
                    ls_ref.attrib["baseline"] = "2295"
                    ls_ref.attrib["spacing"] = "250"
            # v6.9.2: 참고자료 배너 ↔ 첫 □ 간격 10pt 보장 (2번째 이후 □는 ref_h1_gap 3~5pt 유지)
            if ref_blocks and ref_blocks[0].get("type") == "h1":
                _rb_gap = int(ref_cfg.get("banner_h1_gap_pt", REF_BANNER_TO_H1_GAP_PT))
                ref_banner_host_pp = _get_dyn_pp("20", 200, prev_pt=0, next_pt=_rb_gap, keep_next=False)
                tpl_ref.attrib["paraPrIDRef"] = ref_banner_host_pp
            s_root.append(tpl_ref)
            # v7.0.3: 참고자료 배너가 차지하는 높이(호스트 문단 lineseg vertsize+spacing) — 1칸 사진틀 남은 높이 계산용
            _ref_banner_ls = tpl_ref.find(f"{HP}linesegarray/{HP}lineseg")
            _ref_banner_h = 0
            if _ref_banner_ls is not None:
                _ref_banner_h = int(_ref_banner_ls.attrib.get("vertsize", "0")) + int(_ref_banner_ls.attrib.get("spacing", "0"))
            render_blocks(ref_blocks, force_first_pb=False, p_map=ref_p_map, allow_table_pb=True,
                          p_cfg=ref_p_cfg, base_header_h=_ref_banner_h)

    # v6.6: 보류한 header.xml 기록 (셀 2줄 paraPr까지 포함)
    pp_all = pp_add + "".join(dyn_pp_xml)
    h_str = h_str.replace('<hh:paraProperties itemCnt="30">', f'<hh:paraProperties itemCnt="{next_pp_id}">').replace('</hh:paraProperties>', pp_all + '</hh:paraProperties>')
    with open(h_path, "w", encoding="utf-8") as f:
        f.write(h_str)

    # v6.5: 최상위 <hp:p> 요소에 순차 고유 id 부여 (id="0" 중복 제거)
    for p_seq, top_p in enumerate(s_root.findall(f"{HP}p"), start=1):
        top_p.attrib["id"] = str(p_seq)

    # v6.7: 최상위 문단 lineseg vertpos를 페이지 단위로 누적 기록 —
    #       paraPr의 prev(문단 위)·next(문단 아래) 간격까지 반영해야 표 바로 뒤 □ 간격·□ 위 5~13pt가
    #       HWPX 뷰어/rhwp/HWP에서 실제로 보인다 (v6.6은 vertsize+spacing만 누적해 prev/next가 누락됨).
    HC_NS = f"{{{NAMESPACES['hc']}}}"
    _hdr_root = ET.fromstring(h_str)
    _pp_gap = {}
    for _pp in _hdr_root.iter(f"{HH}paraPr"):
        _pe = _pp.find(f".//{HC_NS}prev")
        _ne = _pp.find(f".//{HC_NS}next")
        _pp_gap[_pp.attrib.get("id")] = (
            int(_pe.attrib.get("value", "0")) if _pe is not None else 0,
            int(_ne.attrib.get("value", "0")) if _ne is not None else 0,
        )
    y_cursor = 0
    carry_next = 0
    for idx_p, top_p in enumerate(s_root.findall(f"{HP}p")):
        new_page = (idx_p == 0 or top_p.attrib.get("pageBreak") == "1")
        if new_page:
            y_cursor = 0
            carry_next = 0
        _pv, _nx = _pp_gap.get(top_p.attrib.get("paraPrIDRef", ""), (0, 0))
        gap_before = 0 if new_page else max(_pv, carry_next)
        y_cursor += gap_before
        lsa = top_p.find(f"{HP}linesegarray")
        if lsa is not None:
            for ls in lsa.findall(f"{HP}lineseg"):
                ls.attrib["vertpos"] = str(y_cursor)
                y_cursor += int(ls.attrib.get("vertsize", "0")) + int(ls.attrib.get("spacing", "0"))
        carry_next = _nx

    s_tree.write(s_path, encoding="utf-8", xml_declaration=True)

    # v6.6: Preview/PrvText.txt 재작성 (템플릿 자리표시자 제거)
    def _el_text(el):
        return "".join((t.text or "") for t in el.iter(f"{HP}t"))

    prv = []
    for idx_p, top_p in enumerate(s_root.findall(f"{HP}p")):
        tbl_el = top_p.find(f".//{HP}tbl")
        if tbl_el is None:
            txt_p = _el_text(top_p).strip()
            if txt_p:
                prv.append(txt_p)
            continue
        rows_el = tbl_el.findall(f"{HP}tr")
        if idx_p == 0:
            cells = tbl_el.findall(f".//{HP}tc")
            prv.append(_el_text(cells[0]).strip() if cells else title_text)
            for tr in rows_el[1:]:
                prv.append("".join("<" + _el_text(tc).strip() + ">" for tc in tr.findall(f"{HP}tc")))
        elif idx_p == 1:
            prv.append(_el_text(tbl_el).strip())
        else:
            first_cells = rows_el[0].findall(f"{HP}tc") if rows_el else []
            is_banner = bool(first_cells) and _el_text(first_cells[0]).strip() == "참고자료"
            if is_banner:
                rest = _el_text(tbl_el).strip()
                if rest.startswith("참고자료"):
                    rest = rest[len("참고자료"):].strip()
                prv.append("<참고자료><" + rest + ">")
            else:
                for tr in rows_el:
                    prv.append("".join(f"<{_el_text(tc).strip()}>" for tc in tr.findall(f"{HP}tc")))
    with open(os.path.join(work_dir, "Preview", "PrvText.txt"), "w", encoding="utf-8") as f:
        f.write("\n".join(prv) + "\n")

    # v6.6: Contents/content.hpf 메타데이터 갱신 (dc:title·description·수정일)
    hpf_path = os.path.join(work_dir, "Contents", "content.hpf")
    if os.path.exists(hpf_path):
        with open(hpf_path, "r", encoding="utf-8") as f:
            hpf_str = f.read()
        now_iso = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
        hpf_str = re.sub(r'<opf:title>.*?</opf:title>', '<opf:title>' + _xml_escape(title_text) + '</opf:title>', hpf_str, count=1, flags=re.S)
        # v6.8: OWPML 표준(<opf:meta name="description" content="text">...</opf:meta>) 준수 — 큰따옴표(") 포함 시 XML 깨짐 원천 차단
        hpf_str = hpf_str.replace(
            '<opf:meta name="description" content="text"/>',
            '<opf:meta name="description" content="text">' + _xml_escape(summary_text) + '</opf:meta>'
        )
        hpf_str = hpf_str.replace(
            '<opf:meta name="lastsaveby" content="text"></opf:meta>',
            '<opf:meta name="lastsaveby" content="text">HWPX Report Engine v7.0.5</opf:meta>'
        )
        if embedded_images:
            img_items = "".join(
                f'<opf:item id="{im["id"]}" href="{im["href"]}" media-type="{im["mime"]}" isEmbeded="1" hashkey="{im["hashkey"]}"/>'
                for im in embedded_images
            )
            hpf_str = hpf_str.replace('</opf:manifest>', img_items + '</opf:manifest>', 1)
        hpf_str = re.sub(r'(<opf:meta name="ModifiedDate" content="text">)[^<]*(</opf:meta>)', rf'\g<1>{now_iso}\g<2>', hpf_str)
        hpf_str = re.sub(r'(<opf:meta name="date" content="text">)[^<]*(</opf:meta>)', rf'\g<1>{now_iso}\g<2>', hpf_str)
        with open(hpf_path, "w", encoding="utf-8") as f:
            f.write(hpf_str)

    with zipfile.ZipFile(output_path, "w", zipfile.ZIP_DEFLATED) as zf:
        zf.write(os.path.join(work_dir, "mimetype"), "mimetype", compress_type=zipfile.ZIP_STORED)
        zf.write(os.path.join(work_dir, "version.xml"), "version.xml", compress_type=zipfile.ZIP_STORED)
        for r_dir, _, files in os.walk(work_dir):
            for fn in sorted(files):
                if fn in ("mimetype", "version.xml"):
                    continue
                fp = os.path.join(r_dir, fn)
                zf.write(fp, os.path.relpath(fp, work_dir), compress_type=zipfile.ZIP_DEFLATED)

    return {"table_violations": table_violations}

def build_report_hwpx(spec: dict, template_path: str, output_path: str, work_dir: str = "./_tmp_report_build"):
    global _TBL_RATIO
    # 1. 단위 붙여쓰기 전체 정규화
    clean_spec = _normalize_spec_units(copy.deepcopy(spec))
    # v7.0.5: 제목·요약·일자·작성자·참고자료 제목(단일 서식 필드 — 굵게 미지원)의 짝 맞는 `**…**` 표식 제거
    for _k_bm in ("title", "summary", "date", "author"):
        if isinstance(clean_spec.get(_k_bm), str):
            clean_spec[_k_bm] = _strip_bold_markup(clean_spec[_k_bm])
    if isinstance(clean_spec.get("reference"), dict) and isinstance(clean_spec["reference"].get("title"), str):
        clean_spec["reference"]["title"] = _strip_bold_markup(clean_spec["reference"]["title"])
    _TBL_RATIO = max(CELL_RATIO_MIN, min(CELL_RATIO_MAX, int(clean_spec.get("table_ratio", 80))))

    # 2. 블록 평탄화 및 레벨별 줄 수 제한(□ 1줄, ㅇ/－ 2줄) 검증·자동 간결화
    if "blocks" in clean_spec and clean_spec["blocks"]:
        raw_blocks = clean_spec["blocks"]
    else:
        raw_blocks = []
        for pg in clean_spec.get("pages", []):
            raw_blocks.extend(pg)

    # 2-0. 제목 바로 아래 하늘색 요약 박스 최대 2줄 검증·간결화
    clean_spec["summary"], summary_adj = _enforce_summary_limit(clean_spec.get("summary", ""))
    body_blocks, body_line_adj = _enforce_line_limits(raw_blocks)
    ref_line_adj = []
    if clean_spec.get("reference") and clean_spec["reference"].get("blocks"):
        clean_spec["reference"]["blocks"], ref_line_adj = _enforce_line_limits(clean_spec["reference"]["blocks"])
    # v6.6 규칙 2: 2·3째 줄 자투리(7자 이하 또는 5cm 이하) 간결화
    body_blocks, body_tail_adj = _enforce_short_tail_lines(body_blocks)
    ref_tail_adj = []
    if clean_spec.get("reference") and clean_spec["reference"].get("blocks"):
        clean_spec["reference"]["blocks"], ref_tail_adj = _enforce_short_tail_lines(clean_spec["reference"]["blocks"])

    # v6.7: 개조식 간결화(서술형 종결 자동 변환) + 쪽바뀜 □/○ 귀속 정규화
    body_blocks, body_concise_adj = _enforce_concise_style(body_blocks)
    ref_concise_adj = []
    if clean_spec.get("reference") and clean_spec["reference"].get("blocks"):
        clean_spec["reference"]["blocks"], ref_concise_adj = _enforce_concise_style(clean_spec["reference"]["blocks"])
    body_blocks, pb_norm_moves = _normalize_page_break_ownership(body_blocks)
    # v6.8: 참고자료 내 대용량 표 분할(page_break="1", 규칙 7)은 보존
    ref_pb_moves = []

    tbl_ratio = max(CELL_RATIO_MIN, min(CELL_RATIO_MAX, int(clean_spec.get("table_ratio", 80))))
    target_max_pages = int(clean_spec.get("max_pages", 3))

    # 3. 초기 최적화 및 생성 (페이지별 독립 줄간격 190~230%·편차 ≤ 20%p, □ 위 간격 5~13pt, 표 위 축소·표 아래 2pt)
    req_h1_gap = max(H1_GAP_MIN_PT, min(H1_GAP_MAX_PT, int(clean_spec.get("h1_gap_pt", 8))))
    optimized_pages, line_sp, pack_mode, h1_gap_pt, page_configs = _optimize_pagination_and_spacing(
        body_blocks, clean_spec.get("summary", ""), tbl_ratio, target_max_pages, h1_gap_pt=req_h1_gap
    )
    write_info = _write_hwpx_once(
        clean_spec, optimized_pages, line_sp, template_path, output_path, work_dir,
        h1_gap_pt=h1_gap_pt, page_configs=page_configs
    )
    table_violations = list((write_info or {}).get("table_violations", []))

    # 4. 자체 실행·검증 및 공백/넘침/제목고립 자동 보정 루프
    verification = verify_hwpx_file(output_path)
    smart_compressions = []
    pullback_attempts = 0
    while (verification["has_blank_issue"] or verification["has_overflow_issue"] or verification["has_orphan_heading"] or len(optimized_pages) > target_max_pages) and pullback_attempts < 10:
        pullback_attempts += 1
        changed = False

        if verification["has_orphan_heading"]:
            new_pages = [list(pg) for pg in optimized_pages]
            for pi in range(len(new_pages) - 1):
                while new_pages[pi] and new_pages[pi][-1]["type"] in ("h1", "h2"):
                    orphan = new_pages[pi].pop()
                    new_pages[pi + 1].insert(0, orphan)
                    changed = True
            optimized_pages = [pg for pg in new_pages if pg]

        elif verification["has_overflow_issue"]:
            new_pages = []
            pushed = False
            for pi, pg in enumerate(optimized_pages):
                if (not pushed and pi < len(verification["body_pages"])
                        and verification["body_pages"][pi]["fill_percent"] > MAX_SAFE_FILL * 100):
                    # v6.7: 쪽 분할은 □(1순위) → ○(2순위) 경계에서만 — － 레벨 중간 분할 금지
                    split_idx = -1
                    for k in range(len(pg) - 1, 0, -1):
                        if pg[k]["type"] == "h1":
                            split_idx = k
                            break
                    if split_idx <= 0:
                        for k in range(len(pg) - 1, 0, -1):
                            if pg[k]["type"] == "h2":
                                split_idx = k
                                break
                    if split_idx > 0:
                        new_pages.append(pg[:split_idx])
                        moved = pg[split_idx:]
                        if pi + 1 < len(optimized_pages):
                            optimized_pages[pi + 1] = moved + list(optimized_pages[pi + 1])
                        else:
                            new_pages.append(moved)
                        pushed = True
                        changed = True
                        continue
                new_pages.append(pg)
            optimized_pages = new_pages

        elif verification["has_blank_issue"] or len(optimized_pages) > target_max_pages:
            new_pages = []
            merged = False
            i = 0
            while i < len(optimized_pages):
                need_pull_here = (
                    i < len(verification["body_pages"])
                    and (
                        verification["body_pages"][i]["fill_percent"] < MIN_FILL_RATIO * 100
                        or (len(optimized_pages) > target_max_pages and i == len(optimized_pages) - 2)
                    )
                )
                next_is_forced_pb = (i < len(optimized_pages) - 1 and optimized_pages[i + 1] and str(optimized_pages[i + 1][0].get("page_break", "0")) == "1")
                next_starts_heading = (i < len(optimized_pages) - 1 and optimized_pages[i + 1]
                                       and optimized_pages[i + 1][0]["type"] in PAGE_BREAK_LEVELS)
                if (not merged and i < len(optimized_pages) - 1 and need_pull_here and not next_is_forced_pb
                        and next_starts_heading):
                    cur_pg = list(optimized_pages[i])
                    next_pg = list(optimized_pages[i + 1])
                    if next_pg:
                        if len(optimized_pages) > target_max_pages and i == len(optimized_pages) - 2:
                            take = list(next_pg)
                            idx = len(next_pg)
                        else:
                            take = [next_pg[0]]
                            idx = 1
                            seen_first_h2 = (next_pg[0]["type"] == "h2")
                            while idx < len(next_pg):
                                nt = next_pg[idx]["type"]
                                if nt == "h1":
                                    break
                                if nt == "h2":
                                    if seen_first_h2:
                                        break
                                    seen_first_h2 = True
                                take.append(next_pg[idx])
                                idx += 1
                        safe_cap = int(PAGE_USABLE_H * MAX_SAFE_FILL)
                        hdr_h = (9415 + _estimate_summary_height(clean_spec.get("summary", "")) + 1480) if i == 0 else 0
                        combined = cur_pg + take
                        est_min = _calc_blocks_height_on_page(
                            combined, LINE_SP_MIN, tbl_ratio, H1_GAP_MIN_PT,
                            is_first_page=(i == 0), pre_tbl_sp=PRE_TBL_SP_MIN_1L, tbl_bottom_pt=0,
                            base_header_h=hdr_h
                        )
                        if est_min <= safe_cap:
                            rem = next_pg[idx:]
                            new_pages.append(combined)
                            if rem:
                                new_pages.append(rem)
                            merged = True
                            changed = True
                        else:
                            shortfall = est_min - safe_cap
                            if 0 < shortfall <= 15000:
                                ok_cmp, _, cmp_logs = _compress_blocks_for_space(combined, shortfall + 400, LINE_SP_MIN)
                                if ok_cmp:
                                    smart_compressions.extend(cmp_logs)
                                    rem = next_pg[idx:]
                                    new_pages.append(combined)
                                    if rem:
                                        new_pages.append(rem)
                                    merged = True
                                    changed = True
                        if merged:
                            i += 2
                            continue
                new_pages.append(optimized_pages[i])
                i += 1
            optimized_pages = new_pages

        if not changed:
            break

        page_configs = _optimize_all_page_configs(optimized_pages, clean_spec.get("summary", ""), tbl_ratio, base_h1_gap_pt=req_h1_gap)
        line_sp = page_configs[0]["line_sp"] if page_configs else 200
        h1_gap_pt = page_configs[0]["h1_gap_pt"] if page_configs else req_h1_gap
        write_info = _write_hwpx_once(
            clean_spec, optimized_pages, line_sp, template_path, output_path, work_dir,
            h1_gap_pt=h1_gap_pt, page_configs=page_configs
        )
        table_violations = list((write_info or {}).get("table_violations", []))
        verification = verify_hwpx_file(output_path)

    if os.path.exists(work_dir):
        shutil.rmtree(work_dir)

    return {
        "output_path": output_path,
        "pack_mode": pack_mode,
        "selected_line_spacing": line_sp,
        "selected_h1_gap_pt": h1_gap_pt,
        "page_configs": [
            {
                "page": idx + 1,
                "line_spacing": c["line_sp"],
                "h1_gap_pt": c["h1_gap_pt"],
                "pre_table_spacing": c.get("pre_tbl_sp"),
                "table_bottom_pt": c.get("tbl_bottom_pt", 0)
            }
            for idx, c in enumerate(page_configs)
        ],
        "pullback_attempts": pullback_attempts,
        "smart_compressions": smart_compressions,
        "page_break_normalization": pb_norm_moves + ref_pb_moves,
        "concise_adjustments": body_concise_adj + ref_concise_adj,
        "title_fit": {"height": _fit_title_style(clean_spec["title"])[0], "ratio": _fit_title_style(clean_spec["title"])[1], "lines": _fit_title_style(clean_spec["title"])[3], "wrapped_warning": _fit_title_style(clean_spec["title"])[3] > 1},
        "summary_adjustment": summary_adj,
        "line_limit_adjustments": body_line_adj + ref_line_adj,
        "short_tail_adjustments": body_tail_adj + ref_tail_adj,
        "table_violations": table_violations,
        "engine_self_check_v67": {
            "all_v67_rules_ok": verification.get("all_v67_rules_ok"),
            "page_break_at_body_violations": verification.get("page_break_at_body_violations_count"),
            "h1_after_table_spacing_ok": verification.get("h1_after_table_spacing_ok"),
            "h1_gap_range_ok": verification.get("h1_gap_range_ok"),
            "fill_94_ok": verification.get("fill_94_ok"),
            "line_spacing_rule_ok": verification.get("line_spacing_rule_ok"),
            "body_ratio_spacing_ok": verification.get("body_ratio_spacing_ok"),
            "body_per_h2_ok": verification.get("body_per_h2_ok"),
            "ref_title_style_ok": verification.get("ref_title_style_ok"),
            "ref_h1_gap_ok": verification.get("ref_h1_gap_ok"),
            "photo_grid_ok": verification.get("photo_grid_ok"),
            "photo_grid_single_count": verification.get("photo_grid_single_count"),
            "h2_after_table_spacing_ok": verification.get("h2_after_table_spacing_ok"),
            "all_v69_rules_ok": verification.get("all_v69_rules_ok"),
            "all_v692_rules_ok": verification.get("all_v692_rules_ok"),
            "concise_style_violations": len(verification.get("concise_style_violations", [])),
            "page_start_levels": verification.get("page_start_levels"),
        },
        "engine_self_check_v70": {
            "all_v70_rules_ok": verification.get("all_v70_rules_ok"),
            "single_line_bullet_fill_ok": verification.get("single_line_bullet_fill_ok"),
            "single_line_bullet_fill_min_pct": verification.get("single_line_bullet_fill_min_pct"),
            "single_line_bullet_fill_violations_count": verification.get("single_line_bullet_fill_violations_count"),
            "h2_quantified_ok": verification.get("h2_quantified_ok"),
            "h2_quantified_ratio": verification.get("h2_quantified_ratio"),
            "h2_quantified_violations_count": verification.get("h2_quantified_violations_count"),
            "bullet_fill_advice": verification.get("bullet_fill_advice"),
        },
        "engine_self_check_v704": {
            "single_photo_shrink_warnings_count": verification.get("single_photo_shrink_warnings_count"),
            "single_photo_shrink_warnings": verification.get("single_photo_shrink_warnings"),
            "single_photo_shrink_advice": verification.get("single_photo_shrink_advice"),
        },
        "engine_self_check_v705": {
            "literal_markup_ok": verification.get("literal_markup_ok"),
            "literal_markup_violations_count": verification.get("literal_markup_violations_count"),
            "mid_token_split_ok": verification.get("mid_token_split_ok"),
            "mid_token_split_violations_count": verification.get("mid_token_split_violations_count"),
            "paragraph_order_ok": verification.get("paragraph_order_ok"),
            "paragraph_order_violations_count": verification.get("paragraph_order_violations_count"),
            "table_cell_keep_word_ok": verification.get("table_cell_keep_word_ok"),
            "table_cell_keep_word_violations_count": verification.get("table_cell_keep_word_violations_count"),
        },
        "engine_self_check_v66": {
            "all_v66_rules_ok": verification.get("all_v66_rules_ok"),
            "level_numeral_violations": len(verification.get("level_numeral_violations", [])),
            "short_tail_line_violations": len(verification.get("short_tail_line_violations", [])),
            "table_cell_font_violations": len(verification.get("table_cell_font_violations", [])),
            "table_cell_line_violations": len(verification.get("table_cell_line_violations", [])),
            "numeric_cell_wrap_violations": len(verification.get("numeric_cell_wrap_violations", [])),
            "two_line_cell_style_violations": len(verification.get("two_line_cell_style_violations", [])),
            "empty_table_cell_violations": len(verification.get("empty_table_cell_violations", [])),
            "prvtext_not_template": verification.get("prvtext_not_template"),
            "hpf_title_matches": verification.get("hpf_title_matches"),
        },
        "self_verification": verification
    }

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="HWPX 일반보고서 생성·자체검증 엔진 v7.0.5")
    parser.add_argument("--spec", help="JSON 명세 파일 경로")
    parser.add_argument("--template", default="templates/일반보고서 양식.hwpx", help="원본 HWPX 템플릿")
    parser.add_argument("--out", help="출력 HWPX 파일 경로")
    parser.add_argument("--verify", help="기존 HWPX 파일 자체 검증 실행")
    args = parser.parse_args()
    if args.verify:
        res_v = verify_hwpx_file(args.verify)
        print(json.dumps(res_v, ensure_ascii=False, indent=2))
        if not res_v.get("all_v70_rules_ok"):
            raise SystemExit(3)
    else:
        with open(args.spec, "r", encoding="utf-8") as f:
            data = json.load(f)
        res = build_report_hwpx(data, args.template, args.out)
        print(json.dumps(res, ensure_ascii=False, indent=2))
```
<!-- EMBED_PY_END -->

---

## 5. 내장 마스터 템플릿 (`일반보고서 양식.hwpx`, Base64)

<!-- EMBED_TPL_START -->
```text
UEsDBBQAAAAAAH1ClV2C8EFHEwAAABMAAAAIAAAAbWltZXR5cGVhcHBsaWNhdGlvbi9od3AremlwUEsDBBQAAAAAAH1ClV1lDQ+e
NgEAADYBAAALAAAAdmVyc2lvbi54bWw8P3htbCB2ZXJzaW9uPSIxLjAiIGVuY29kaW5nPSJVVEYtOCIgc3RhbmRhbG9uZT0ieWVz
IiA/PjxodjpIQ0ZWZXJzaW9uIHhtbG5zOmh2PSJodHRwOi8vd3d3LmhhbmNvbS5jby5rci9od3BtbC8yMDExL3ZlcnNpb24iIHRh
Z2V0QXBwbGljYXRpb249IldPUkRQUk9DRVNTT1IiIG1ham9yPSI1IiBtaW5vcj0iMSIgbWljcm89IjEiIGJ1aWxkTnVtYmVyPSIw
IiBvcz0iMSIgeG1sVmVyc2lvbj0iMS41IiBhcHBsaWNhdGlvbj0iSGFuY29tIE9mZmljZSBIYW5ndWwiIGFwcFZlcnNpb249IjEz
LCAwLCAwLCA0MDQ5IFdJTjMyTEVXaW5kb3dzXzEwIi8+UEsDBBQAAAAIAH1ClV0YBBV2xwAAABcBAAAMAAAAc2V0dGluZ3MueG1s
dY/NTsMwEIRfxfKduOmhQlaSCoEquFX8iPPKcWsLe9fybgm8PQ7qgQvHGe03OzPsv3JSn75yJBx132208uhojnge9dvr4eZWKxbA
GRKhH/W3Z6320xDAPr4f70pJ0YE0+MWLNEi1PGQbYNRBpFhjlmXpArTM3DnqPqoJS8nJbDd9b6AUfSUc4Sm2n5eKloAjW4Ts2Yqz
VDzO5C7Zo9i/13bt+9vlHqqXI3Fcq6gUWZ4env1p1G1PgQpXtd01SbzaZhrMfyOmH1BLAwQUAAAACAB9QpVdJ5bC3QkBAABjAwAA
FgAAAE1FVEEtSU5GL2NvbnRhaW5lci5yZGa1k8tugzAQRX/FctZ4gEpVQYEsilCXVR8f4JopoICNPKaEv68TskkUVUqbLv2Yc4+v
5PVm13fsCy21Rmc8EiFnqJWpWl1n/P2tDB44Iyd1JTujMeMzEmebfG2rz/SlKJkf15T6VcYb54YUYJomMd0JY2uIkiSBMIY4DvyN
gGbt5C7QtOILoEBSth2cz2b7tfwwo8u4P9UUpo2kZ2ndMcLvnEQ00mv2QhmxtdBMQ99BHEb30KOTMGzrFT8gLZIZrfLmj0Y71I6g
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
```
<!-- EMBED_TPL_END -->

---

---

## 6. v7.0.5 자체검증 체크리스트 (`verify_hwpx_file` 반환값, `all_v70_rules_ok` (호환 별칭 `all_v692_rules_ok`·`all_v69_rules_ok` 등))

| 검증 키 | 규칙 | 0건/true 기준 |
|---|---|---|
| `zip_integrity_ok` | 무결성 패키징 | `mimetype` 1번·무압축, 필수 엔트리 존재 |
| `level_numeral_violations` | 규칙 9 | `□/ㅇ/－` 첫 토큰 로마자·숫자·원문자 0건 |
| `short_tail_line_violations` | 규칙 10 | 문단·셀 마지막 줄 7자 이하/5cm 이하 0건 |
| `table_cell_font_violations` | 규칙 11 | 표 셀 글자 10~12pt·장평 80~90%·자간≥-10 밖 0건 |
| `two_line_cell_style_violations` | 규칙 12 | 2줄 셀 정렬 LEFT·intent<0·불릿 미적용 0건 |
| `table_cell_line_violations` | 규칙 13 | 셀 3줄 이상 0건 |
| `numeric_cell_wrap_violations` | 규칙 14 | 숫자 셀 2줄 이상 0건 |
| `empty_table_cell_violations` | 규칙 15 | 셀 문단 0개 0건 |
| `prvtext_not_template` / `hpf_title_matches` | 규칙 15 | `PrvText.txt` 템플릿 문구 아님 / `content.hpf` title = 보고서 제목 |
| `page_break_at_body_violations` | 규칙 17 | 쪽바뀜이 `□`(h1)·`○`(h2) 밖(－/note/table)에서 일어난 경우 0건 |
| `page_start_levels` | 규칙 17 | 페이지별 시작 레벨 목록(`h1` 우선, 불가피한 경우만 `h2`) |
| `h1_after_table_spacing_ok` | 규칙 16 | 표 바로 뒤 `□` 총 간격 5~15pt(표 아래 0~2pt + `□` 위 5~13pt) 모두 충족 |
| `h1_gap_range_ok` | 규칙 16 | 모든 `□` 위 간격(첫 `□`·표 뒤 `□` 포함) 5~13pt(표 뒤는 5~15pt) |
| `mid_page_fills` / `fill_94_ok` | 규칙 5 | 마지막 페이지 제외 중간 페이지 채움률 모두 93.0~94.8% |
| `line_spacing_rule_ok` | 규칙 5 | 페이지별 줄간격 190~230%, 페이지 간 편차 ≤20%p |
| `body_ratio_spacing_ok` | 규칙 3 | 본문 계층(`□/ㅇ/－/※`) 장평 96% · 자간 -4% 위반 0건 |
| `concise_style_violations` | 규칙 18 | 서술형 종결(`～한다/했다/이다/있다/밝혔다` 등) 0건 |
| `has_orphan_heading` / `line_limit_violations` / `unit_spacing_violations` / `paren_style_12pt_85pct_ok` | v6.5 규칙 3·4·8 | 각각 false/0건/true |
| `body_per_h2_ok` | 규칙 20 | `ㅇ` 소제목 1개당 `－` 본문 3개 이내 위반 0건 |
| `ref_title_style_ok` | 규칙 21 | 참고자료 제목 1줄 이내, 본체 `HY중고딕 19pt`·괄호 `한컴돋움 15pt` |
| `ref_h1_gap_ok` | 규칙 21 | 참고자료 배너↔첫 `□` 간격 10pt(9~11pt), 이후 `□` 위 간격 3~5pt(기본 5pt) 충족 |
| `photo_grid_ok` / `photo_grid_single_count` | 규칙 22 (v7.0.3) | 사진틀 1·2·3칸, 글자처럼 취급·가운데정렬, `<캡션>` 1줄, `BinData` 존재. 2·3칸은 가로·세로 94~97%·동일 크기, **1칸(v7.0.3)**은 `max(w,h)` 94~97%·`min(w,h)` ≤97%·셀 폭 48,800·원본 종횡비 보존(±1%)·행 수 2. `photo_grid_single_count` = 1칸 틀 개수 |
| `single_photo_shrink_warnings` / `single_photo_shrink_warnings_count` | 규칙 22 (v7.0.4, **경고성**) | **통과/실패 판정 아님** — 1칸 사진(`cols=1`)이 잔여 높이 맞춤으로 기본 폭(48,800×0.955=46,604)의 **70% 미만**(`shrink_ratio = pic_w / (셀 폭×0.955) < 0.70`)으로 축소된 경우 `page`·`pic_w`·`pic_h`·`base_pic_w`·`shrink_ratio`·`shrink_percent`·`advice`와 함께 기록. 1건 이상이면 사진 전용 페이지 대신 `photo_grid cols=2` 2장 배치로 전환 권장(`all_v70_rules_ok`·종료코드에는 영향 없음) |
| `h2_after_table_spacing_ok` | 규칙 23 | 표·사진틀 바로 뒤 `ㅇ`(h2) 위 간격 `2pt` 확보 |
| `all_body_fill_ok` / `ref_fill_ok` / `all_pages_fill_ok` / `ref_page_fills` / `ref_page_count` | v6.9.2 규칙 5 · v7.0.2 | 1쪽·마지막 쪽·참고자료 페이지(1쪽 또는 다쪽)까지 모두 90.0~96.0% 채움 (목표 ~94%). **v7.0.2**: 참고자료는 페이지별(`ref_page_fills`)로 검증 |
| `single_line_bullet_fill_ok` / `single_line_bullet_fill_min_pct` / `single_line_bullet_fill_pct` / `single_line_bullet_fill_violations` | **규칙 24 (v7.0.2)** | `ㅇ`(h2)·`－`(body) 1줄 문단 가로 채움률 모두 ≥ 85.0% (위반 0건). 위반 항목에는 `advice`("내용을 보강해(장평·자간·글자 크기 조정 금지) 1줄 85% 이상으로 작성")가 붙는다 |
| `h2_quantified_ok` / `h2_quantified_ratio` / `h2_quantified_violations` | **규칙 25 (v7.0.2)** | 모든 `ㅇ`(h2) 문단에 숫자·비율·기간·금액·건수 등 계량 토큰 포함 (위반 0건, ratio 100.0%) |
| `line_limit_ok` / `hangul_3line_risk_violations` / `hangul_3line_risk_violations_count` | **규칙 4·24 (v7.0.2)** | `ㅇ`(h2)·`－`(body) 2줄 문단의 2째 줄 가로 채움률 **90.0% 이하** (초과 시 3줄 밀림 위험 위반 0건) + `line_limit_violations` 0건 |
| `literal_markup_ok` / `literal_markup_violations` / `literal_markup_violations_count` | **규칙 27 (v7.0.5)** | 본문·표·주석·`PrvText.txt`·`content.hpf`에 리터럴 `**` 잔여 0건 (`where`·`text`·`advice` 기록, 차단) |
| `table_cell_keep_word_ok` / `table_cell_keep_word_violations` / `table_cell_keep_word_violations_count` | **규칙 28 (v7.0.5)** | 표 셀 문단 `paraPr` `breakNonLatinWord="KEEP_WORD"` 위반 0건 (차단) |
| `mid_token_split_ok` / `mid_token_split_violations` / `mid_token_split_violations_count` | **규칙 28 (v7.0.5)** | 표 셀 `lineseg`가 다음 줄 가용 폭 안에 들어가는 토큰(수치+단위·약어·한글 어절)을 중간에서 끊은 경우 0건 (`token`·`token_kind`·`token_width_hu`·`line_avail_hu`·`advice`, 차단) |
| `paragraph_order_ok` / `paragraph_order_violations` / `paragraph_order_violations_count` | **규칙 29 (v7.0.5)** | 모든 문단 자식 순서 `run → linesegarray` (linesegarray 뒤 다른 자식 0건, 차단) |
| `all_v70_rules_ok` (호환 별칭 `all_v692_rules_ok`·`all_v69_rules_ok`·`all_v68_rules_ok`·`all_v67_rules_ok`) | **전체 (v7.0.5)** | `all_v692_rules_ok` + `single_line_bullet_fill_ok` + `h2_quantified_ok` + `line_limit_ok` + `literal_markup_ok` + `mid_token_split_ok` + `paragraph_order_ok` + `table_cell_keep_word_ok` 모두 충족 시 true (`--verify` 종료코드 0). `single_photo_shrink_warnings`는 경고성 지표로 판정에 미포함. **종료코드 0을 확인하기 전에는 제출 금지(최대 5회 수정·재실행)** |

---

## 부록. 버전 변경 이력

### 0-00000000. v7.0.5 보완 요약 (※ 주석 굵게·잔여 마크업 검사 + 표 셀 KEEP_WORD·토큰 중간 절단 검출 + 작성자 문단 XML 순서 + --verify 종료코드 0 제출 게이트 — 2026-12-29)

| 항목 | v7.0.4 | v7.0.5 |
| --- | --- | --- |
| **※ 참고 주석 굵게** | `※` 주석은 `**…**`를 굵게로 바꾸지 못해 별표가 그대로 찍힘 | `_build_note_runs`가 `**…**`를 **노트 굵게 전용 charPr(id=43, 한컴돋움 13pt 굵게 · 장평 96% · 자간 -4%)**로 변환(굵게 안 괄호는 12pt 85% 굵게 `cid=27`). 굵게를 지원하지 않는 `□`·`ㅇ`·표 셀·제목·요약·일자·작성자·참고자료 제목은 짝 맞는 `**…**` 표식만 제거 |
| **잔여 마크업 검사** | 없음 | `--verify`가 본문·표·주석·`PrvText.txt`·`content.hpf`에 리터럴 `**`가 남으면 **`literal_markup_violations`**(차단 — `all_v70_rules_ok`·종료코드 3)로 검출 |
| **표 셀 KEEP_WORD** | 표 셀 paraPr `breakNonLatinWord="BREAK_WORD"`라 `48/2명`·`RO/I`·`9/1.6%`처럼 토큰이 줄 끝에서 중간 절단 | 표 셀 paraPr(템플릿 21·22, 동적 30~34, 2줄 셀 좌측 문단)를 **`KEEP_WORD`**로 변경. 셀 줄바꿈 추정·`lineseg`를 공백 토큰(어절·수치·약어) 단위 word-wrap(`_estimate_runs_words_lines`)으로 맞춰 `482명`·`3,214명`·`27개`·`91.6%`·`8,350㎡`·`ROI`·`p.42`을 통째로 유지(한 줄보다 긴 토큰만 불가피하게 분할) |
| **토큰 중간 절단 검출** | 없음 | `--verify`가 표 셀 `lineseg` 경계(`textpos`)가 토큰 중간을 끊고, 끊긴 토큰이 다음 줄 가용 폭 안에 통째로 들어갈 수 있으면 **`mid_token_split_violations`**(차단, `token`·`token_kind`·`token_width_hu`·`line_avail_hu`·`advice`)로 검출. 셀 paraPr 설정은 `table_cell_keep_word_ok`로 검증 |
| **작성자 문단 XML 순서** | 제목 표 작성자 문단이 `linesegarray → run` 순서(OWPML 스키마 위반) | 템플릿 자식 순서대로 **`run → linesegarray`**로 생성. `--verify`가 linesegarray 뒤에 다른 자식이 오면 **`paragraph_order_violations`**(차단)로 검출 |
| **제출 게이트** | 체크리스트에 통과 기준 산재 | 스킬·프롬프트·README 핵심 체크리스트에 **`--verify` 종료코드 `0`(94% 채움·자투리 0·마크업 잔여 0) 통과 전 제출 금지 · 최대 5회 수정·재실행**을 선명하게 명시 |
| **하위 호환** | — | 스펙 스키마·기존 검증 키·채움률 계산·사진틀·표 서식 규칙 그대로. `all_v70_rules_ok`에 v7.0.5 차단 항목 4개만 추가 |
| **문서·메타** | v7.0.4 | frontmatter `version: 7.0.5`·제목·docstring·argparse·`content.hpf lastsaveby = HWPX Report Engine v7.0.5`·체크리스트·README·프롬프트·변환기 라벨 v7.0.5 통일 |

### 0-0000000. v7.0.4 보완 요약 (1칸 사진 70% 미만 축소 → 2칸 2장 전환 규칙 명문화 + 축소 경고 지표 — 2026-12-29)

| 항목 | v7.0.3 | v7.0.4 |
| --- | --- | --- |
| **1칸 사진이 크게 축소될 때** | 페이지 잔여 높이에 맞춰 비율을 유지한 채 줄이기만 함(예: 3:4 세로 42,452×56,603 → 25,119×33,492, 원래 폭의 54%) → 사진이 작아져 가독성 저하 | **사진 전용 페이지로 넘기지 말고 `photo_grid cols=2`(2개용 사진틀)에 사진 2장을 배치해 채우는 방식으로 처리**(규칙 22·§3-1·§6 명문화). 2칸은 각 사진 94~97% 채움·동일 크기 |
| **축소 경고 지표** | 없음 | 1칸 사진 축소율 `pic_w / base_pic_w`(기본 폭 48,800×0.955=46,604)가 **0.70 미만**이면 `verify_hwpx_file`이 **`single_photo_shrink_warnings`**(`page`·`pic_w`·`pic_h`·`base_pic_w`·`shrink_ratio`·`shrink_percent`·`advice`)로 기록. **경고성 지표 — `all_v70_rules_ok`·종료코드에 영향 없음.** `build_report_hwpx`는 `engine_self_check_v704`로 같은 값 반환 |
| **레이아웃 dict** | `cols`·`col_widths`·`total_w`·`pic_w`·`pic_h`·`photo_row_h`·`cap_row_h`·`total_h`·`fill_ratio`·`aspect`·`fit_shrunk`·`max_total_h`·`items` | 위 키 그대로 유지 + **`base_pic_w`·`shrink_ratio`** 추가(하위 호환) |
| **하위 호환** | — | 1칸 사진 페이지 넘김 방지·비율 유지 축소·`photo_grid_ok` 검증, 2·3칸 틀, 기존 검증 키 전부 그대로. `cols: 1` 호출을 강제 오류로 바꾸지 않음 |
| **문서·메타** | v7.0.3 | frontmatter `version: 7.0.4`·제목·docstring·argparse·`content.hpf lastsaveby = HWPX Report Engine v7.0.4`·체크리스트·README·프롬프트·변환기 라벨 v7.0.4 통일 |

### 0-000000. v7.0.3 보완 요약 (사진 1장 단독 틀 `photo_grid cols=1` + 페이지 넘김 방지 — 2026-12-27)

| 항목 | v7.0.2 | v7.0.3 |
| --- | --- | --- |
| **사진 1장 배치** | `photo_grid`는 2칸·3칸만 지원(사진 1장은 2칸 틀의 반쪽만 차지) | **1칸 단독 틀(`cols: 1`) 신규** — 틀 폭 48,800 꽉 채움, 세로는 원본 종횡비(`ph/pw`) 비례(1칸은 종횡비 제한 제거·찌그러짐 없음), 외곽 0.12mm 실선(`bf 23`)·내부선 없음, 사진 행 1칸 + `<사진설명>` 행 1칸(`HY중고딕 12pt 굵게`, 가운데 정렬). `cols` 생략 시 `items` 수로 자동 결정(1장→1칸) |
| **페이지 넘김 방지** | 남은 높이를 고려하지 않아 사진 높이가 페이지를 넘기면 쪽 넘침 | 배치 전 **현재 페이지 남은 가용 높이**를 계산해 `_compute_photo_grid_layout(..., max_total_h=...)`로 전달 — 넘치면 **원본 종횡비를 유지한 채 `pic_w`·`pic_h` 함께 축소**(틀 폭 48,800 유지·사진만 가운데 정렬). 사진 높이가 최소 임계치 **`PHOTO_SINGLE_MIN_PIC_H = 7,000` HWPUNIT(약 24.7mm)** 미만이면 직전 `□`(없으면 `ㅇ`) 제목에 `page_break="1"`을 넘겨 다음 쪽에서 그 쪽 가용 높이로 재계산. 페이지 높이 모델(`_calc_blocks_height_on_page`)도 1칸 틀을 유연하게 계산(뒤따르는 블록 높이 예약 포함) |
| **검증 확장** | `colCnt` 2·3만 허용, 가로·세로 각각 94~97% | `colCnt` 1·2·3 허용. **1칸은 `max(w_ratio, h_ratio)` 94~97% + `min(w_ratio, h_ratio)` ≤97% + 셀 폭 48,800 + 원본 종횡비 보존(orgSz 대비 ±1%) + 행 수 2**를 검증(`photo_grid_single_count` 반환). 2·3칸은 종전과 동일 |
| **로컬 검증 결과** | 2회차 10/10 통과 | 가로 16:9 1장(46,604×26,215, 폭 95.5%·비율 0.5625·쪽 91.3%) / 세로 3:4 1장(남은 높이 맞춤 축소 42,452×56,603, 비율 1.3333·94.5%) / 9:16 `cols` 생략 자동 1칸(31,839×56,603, 비율 1.7778·94.5%) / 참고자료 1칸 잔여 맞춤(44,124×24,820·93.8%) / 잔여 임계치 미만 → 다음 쪽 넘김(3쪽·94.5%) / 2·3칸 회귀·`SAMPLE_JSON` 회귀 포함 **8/8 통과** (`--verify` 종료코드 0). GitHub 업로드 없음(로컬만) |

### 0-00000. v7.0.2 보완 요약 (참고자료 다쪽 페이지별 채움 검증 + 규칙 0·AI 작업 절차 전면 배치 — 2026-12-27)

| 항목 | v7.0.1 | v7.0.2 |
| --- | --- | --- |
| **참고자료 다쪽(2쪽 이상) 채움 검증** | 모든 참고자료 페이지 높이를 합산해 1쪽 상한(96%)과 비교 → `page_break`로 2쪽이 된 참고자료는 채움과 무관하게 `ref_fill_ok=False`·`all_pages_fill_ok=False` | **참고자료 페이지별 높이(`ref_page_h`)를 쪽바뀜마다 누적·기록**해 `ref_pages`·`ref_page_fills`·`ref_page_count` 반환, 페이지별 90~96% 검증 → 2쪽 이상 대비표 참고자료도 통과 |
| **문서 첫머리 정리** | frontmatter 다음에 버전 변경 이력(~110줄)이 먼저 나와 작성 규칙이 뒤에 묻힘 | frontmatter → 제목 → **규칙 0(정확성이 서식보다 먼저다)** → **AI 작업 절차** → 규칙 1~26, 버전 변경 이력은 **`## 부록. 버전 변경 이력`**으로 이동 |
| **규칙 0-3 예외 한 줄** | (없음) | "자료가 부족하면 먼저 묻는다"에 **"단, 공개 자료 조회가 가능하거나 사용자가 예시·임시값 작성을 요청한 경우는 먼저 작성하되 출처 또는 예시 여부를 명시한다."** 추가 |
| **문서·메타 정합성** | frontmatter `description`·엔진 docstring·argparse가 `(v7.0)` 표기, 체크리스트 표에 `line_limit_ok`·`hangul_3line_risk_violations` 행 누락, 규칙 21 참고자료 간격이 `3~5pt(기본 4pt)`로 구식 | 모든 버전 표기 **v7.0.2** 통일(frontmatter `name: hwpx-report-generator`·`version: 7.0.2`, docstring·argparse·`lastsaveby`·README), 체크리스트에 **`line_limit_ok`·`hangul_3line_risk_violations`·`ref_page_fills`·`ref_page_count`** 행 추가, 규칙 21을 **배너↔첫 □ 10pt · 이후 □ 위 5pt(3~5pt 허용)**로 최신 규칙과 일치. 검증 키(`all_v70_rules_ok` 등) 이름은 하위 호환 유지 |
| **2회차 10건 검증** | — | v7.0.1: 9/10(09 다쪽 참고자료 `ref_fill_ok` 실패) → v7.0.2: **10/10 통과** (09 4쪽: 본문 94.0·94.3%, 참고자료 94.1·92.9%) |

### 0-0000. v7.0.1 보완 요약 (한글 3줄 밀림 원천 차단 + 중복 쉼표 수정 + 메타 정비 — 2026-12-26)

| 항목 | v7.0 | v7.0.1 |
| --- | --- | --- |
| **실제 한글 3줄 밀림 방지** | 2째 줄이 95~99% 차도 2줄 통과 판정 → 한글(`KEEP_WORD`)에서 3줄 밀림 발생 | **본문 굵게(`cid=23`) 폭 현실화(`1350`) + `ㅇ/－` 2째 줄 가로 채움률 `90.0%` 상한(`BULLET_LINE2_MAX_FILL_PCT`) 적용** → 초과 시 자동 간결화 및 `hangul_3line_risk_violations`·`line_limit_ok`로 `all_v70_rules_ok` 차단 |
| **자동 간결화 중복 쉼표 버그** | `본격화, 반면` → `본격화,,` 발생 | `(r',?\s*반면\s*', ', ')` 및 `(r',\s*,+', ',')` 적용으로 연속 쉼표 원천 제거 |
| **메타·문서 정합성** | `content.hpf` `lastsaveby`가 `v6.9`, 미포함 `check_spec_rules.py` 안내 잔존 | `lastsaveby` `v7.0.1` 갱신, 단일 파일 기준 `--verify` 안내로 통일 |

### 0-000. v7.0 보완 요약 (ㅇ·－ 1줄 가로 채움률 85% 이상 + ㅇ 계량화·구체화 — 2026-12-26)

| 항목 | v6.9.2 | v7.0 |
| --- | --- | --- |
| **ㅇ·－ 1줄 가로 채움률** | 미검증(짧은 1줄 항목 허용) | **1줄로 렌더되는 `ㅇ`(h2)·`－`(body) 문단은 가로 채움률 `85.0%` 이상** — 엔진 글자 폭 산정(글꼴·크기·장평·자간·내어쓰기 반영) ÷ 문단 첫 줄 가용 폭 `48,800 HWPUNIT` × 100 기준 (`BULLET_SINGLE_LINE_MIN_FILL_PCT = 85.0`) → `single_line_bullet_fill_ok`·`single_line_bullet_fill_pct`·`single_line_bullet_fill_violations` |
| **채우는 방법** | — | **글을 더 써서(내용 보강) 채운다** — 구체적 사실·수치·기간·대상·근거·기대효과를 보강해 1줄 85% 이상으로 작성. **장평(`ratio`)·자간(`spacing`)·글자 크기(폰트 크기) 조정과 공백(빈칸·무의미 문자) 채우기는 금지** |
| **ㅇ(h2) 계량화·구체화** | 미검증 | **모든 `ㅇ` 문단에 숫자·비율(`%`)·기간(`YYYY`/`MM.DD`/분기·월·일·주)·금액·건수·범위(`~`)·증감(`▲▼`) 등 구체적 수치 토큰 포함** → `h2_quantified_ok`·`h2_quantified_ratio`·`h2_quantified_violations` |
| **통합 검증** | `all_v69_rules_ok`·`all_v692_rules_ok` | **`all_v70_rules_ok` = `all_v692_rules_ok` + `single_line_bullet_fill_ok` + `h2_quantified_ok`** (`--verify` 종료코드 기준, 기존 키 전부 유지·하위 호환) |

### ✍️ ㅇ·－ 1줄 채움률 85% 이상 — "채우는 방법은 글을 더 써야지"

- **원칙: 글을 더 써서(내용 보강) 채운다.** 1줄짜리 `ㅇ`·`－` 항목이 짧으면 **내용을 더 구체적으로 보강**한다.
  - 수치·기간·대상·근거·기대효과·세부 내역을 덧붙여 1줄 가로 폭의 **85% 이상**(가용 폭 48,800 HWPUNIT 중 41,480 HWPUNIT 이상)을 채운다.
  - 1줄로 85%를 채울 내용이 없다면 **2줄 문단**으로 작성해도 된다(2줄 이상 문단은 이 규칙 대상에서 제외. 단, 규칙 10의 자투리 줄 금지 적용 — 2째 줄이 7자·5cm 초과).
  - 대상은 **최상위 문단 중 `ㅇ`(h2)·`－`(body)이면서 실제 렌더 줄 수가 1줄인 문단**(본문·참고자료 모두 포함)뿐이다. 표 셀·제목·요약 박스·`※`(note)·`□`(h1)는 대상이 아니다.
- **금지(우회 수단) — 절대 하지 말 것:**
  - 통과를 위해 **장평(`BODY_RATIO`·`table_ratio`)·자간(`BODY_SPACING`)·글자 크기(폰트 크기)를 늘리거나 줄이는 행위**
  - **공백·특수문자·무의미한 말을 덧붙여 칸을 채우는 행위**
  - 엔진은 본문 계층(`□/ㅇ/－/※`) 장평 96%·자간 -4%를 고정 검증(`body_ratio_spacing_ok`)하므로, 우회 수단을 써도 통과하지 않는다.
- 위반 시 안내 문구: **`내용을 보강해(장평·자간·글자 크기 조정 금지) 1줄 85% 이상으로 작성`**

**나쁜 예 → 좋은 예 (ㅇ 소제목)**

| 구분 | 문장 | 1줄 가로 채움률(엔진 산정) |
| --- | --- | --- |
| ❌ 나쁜 예 | `ㅇ 상반기 추진 현황 긍정적` | 39.3% — 수치·근거 없음 |
| ✅ 좋은 예 | `ㅇ 상반기 100건 목표 대비 96건 달성, 달성률 96.0%로 순항 중` | 88.6% — 구체 수치로 내용 보강 |

**나쁜 예 → 좋은 예 (－ 본문)**

| 구분 | 문장 | 1줄 가로 채움률(엔진 산정) |
| --- | --- | --- |
| ❌ 나쁜 예 | `－ 사업비 집행률 높음` | 32.9% — 모호한 표현 |
| ✅ 좋은 예 | `－ 상반기 사업비 120억원 중 113억원을 집행, 집행률 94.2% 달성` | 88.5% — 금액·비율·기간 보강 |
| 🚫 금지 우회 | `－ 사업비 집행률 높음` + 글자 크기·장평·자간 확대 / 공백 추가 | 85% 문턱을 넘겨도 `body_ratio_spacing_ok` 위반 + 내용 없음 → 금지 |

### 📊 ㅇ(h2) 레벨 계량화·구체화 — 나쁜 예 → 좋은 예

- **원칙:** `ㅇ` 소제목에는 추상어(`다각적 검토`, `지속 추진`, `적극 대응`, `안정적 운영`)만 쓰지 말고 **숫자·비율·기간·금액·목표·건수** 등 계량 수치를 넣는다.
- 자동검사(`h2_quantified_violations`)는 **수치 토큰 누락**을 잡아낸다. 수치가 의미 있는 대상·기간을 가리키는지(표현의 구체성 품질)는 **AI·작성자가 최종 확인**한다.

| ❌ 나쁜 예(계량 없음) | ✅ 좋은 예(계량·구체화) |
| --- | --- |
| `ㅇ 사업 추진 상황 다각적 검토` | `ㅇ ’26년 4분기 목표 100건 중 96건 달성, 전분기 대비 +12건` |
| `ㅇ 지속 추진으로 성과 제고` | `ㅇ 상반기 100건 목표 대비 96건 달성, 달성률 96.0%로 순항 중` |
| `ㅇ 안정적 운영 기반 마련` | `ㅇ 12개소 운영 개시 후 이용객 15만명, 전년 대비 18.5% 증가` |

- 위반 시 안내 문구: `ㅇ 레벨은 숫자·비율(%)·기간·금액·목표·건수 등 계량 수치를 넣어 구체적으로 작성`

### 0-00. v6.9.2 보완 요약 (전 페이지 채움 검증 + 참고자료 내용 채우기 우선 — 2026-12-26)

| 항목 | v6.9.1 | v6.9.2 |
| --- | --- | --- |
| **전 페이지 채움 검증** | 본문 중간 쪽(`mid_fills`)만 검사(1쪽·마지막 쪽·참고자료 누락) | **`all_body_fill_ok`·`ref_fill_ok`·`all_pages_fill_ok`·`all_v692_rules_ok` 추가** — 1쪽짜리 본문·마지막 쪽·참고자료 쪽 모두 `90.0~96.0%`(목표 `~94%`) 검증 |
| **참고자료 채움 우선순위** | 지표(`ref_fill_recommended_ok`, 하한 85%)만 제공 | **① 내용 채우기 우선**(세부 항목·근거·관련 통계·일정 보강) → **② 그래도 부족할 때만 표 상하 간격·행 여백 일부 확장** (10pt 미만 금지·셀 줄수 등 절대 규칙 유지) |
| **표 vs 도표 원칙** | 유지 | **표(Table) 기존 서식·검증 유지, 도표(차트·그래프)는 별도 요청 시에만 작성(자동 생성 금지)** |
| **참고자료 배너 ↔ 첫 `□` / 이후 `□` 간격** | `3~5pt` | **배너↔첫 `□` `10pt` (`REF_BANNER_TO_H1_GAP_PT = 10`) · 2번째 이후 `□` 기본 `5pt` (`REF_H1_GAP_DEFAULT_PT = 5`)** |
| **요약박스 줄바꿈** | 글자 기준 `lineseg` | **`KEEP_WORD` + 어절(단어) 단위 `lineseg` 동기화** (한컴·뷰어 모두 단어 중간 끊김 방지) |

### 0-0. v6.9.1 보완 요약 (일일 10건 검증 1회차 — 2026-12-26)

| 항목 | v6.9 | v6.9.1 |
| --- | --- | --- |
| **`ref_h1_gap_ok` 오탐** | 참고자료 표 직후 `pageBreak="1"` 새 쪽 `□` 간격을 `0.0pt`로 오탐 | 본문 `□`와 동일하게 `pageBreak="1"` 제외 → 오탐 해소 |
| **참고자료 페이지 채움 기준** | 본문 페이지만 채움 목표(~94%) 관리 | **참고자료 페이지도 채움 목표(~94%)·권장 하한(85%) 안내 및 `ref_fill_recommended_ok` 지표 추가** (여백 시 내용 보강 또는 표 상하 간격 일부 확장) |
| **표 vs 도표(차트) 원칙** | 미명시 | **표(Table)는 기존 서식·검증 규칙 유지, 도표(차트·그래프)는 별도 요청 시에만 작성(자동 생성 금지)** |

### 0. v6.9 보완 요약 (가독성·참고자료·사진 삽입 양식 강화)

| 구분 | v6.8 | v6.9 보완 |
|---|---|---|
| **`ㅇ`당 `－` 개수 제한** | 제한 없음 (`－` 나열 시 가독성 저하) | **`ㅇ`(소제목) 1개당 `－`(본문) 최대 3개 이내** 제한 (`MAX_BODY_PER_H2=3`, 4개 이상 시 `ㅇ` 분리·통합 유도, `body_per_h2_ok` 검증) |
| **참고자료 제목 서식** | HY견고딕 14~18pt 단일 폰트 | **제목 본체 `HY중고딕 19pt`**, 부기 **괄호 `(...)`는 `한컴돋움 15pt`** 분리 적용 + **무조건 1줄 이내** 간결화·자동 맞춤 (`ref_title_style_ok` 검증) |
| **참고자료 `□` 위 간격** | 본문 `h1_gap_pt`(5~13pt) 혼용·첫 `□` 누락 | **참고자료 첫 `□` 포함 모든 `□` 위 `3~5pt`(기본 4pt)** 전용 간격 적용(참고자료 배너 `next` + `□ prev` 연동, `ref_h1_gap_ok` 검증) |
| **사진 삽입(2칸/3칸) 양식** | 미지원 | **`"type": "photo_grid"` 블록 신규 지원** — `사진삽입 서식.hwpx` 기반(외곽 0.12mm 실선·내부선 없음, 2칸/3칸, 하단 `<사진설명>` 1줄 `HY중고딕 12pt 굵게`) |
| **사진 배치·크기 자동화** | 미지원 | **'글자처럼 취급' + 가운데 정렬**, 사진 비율에 따라 **셀 상하 크기 자동 조정**, **박스 내 94~97%(목표 95.5%) 채움**, **같은 그림틀 내 2~3장 동일 크기 고정** (`photo_grid_ok` 검증) |
| **표·사진틀 뒤 `ㅇ` 위 간격** | 표·사진틀 바로 뒤 `ㅇ`(h2) 위 간격 미보장 | **`ㅇ`(소제목) 바로 위에 표(`table`) 또는 사진틀(`photo_grid`)이 있는 경우 2pt 띄움** (`tbl_host_h2` next=2pt, `h2_after_table_spacing_ok` 검증) |

### 0-1. v6.8 보완 요약 (v6.7 감사 발견 5대 결함 수정)

| 구분 | v6.7 결함 | v6.8 보완 |
|---|---|---|
| **`content.hpf` XML 깨짐** | 요약(`summary`)에 큰따옴표(`"`)가 있으면 `content="..."` 속성이 깨져 XML 파싱 오류(`not well-formed`) 발생 | OWPML 표준 `<opf:meta name="description" content="text">요약</opf:meta>` 본문 기록 + `verify_hwpx_file`에 **`hpf_xml_valid` XML 파싱 검증** 및 `&`/`"` 포함 제목 비교 보완 |
| **`compact` 2줄 셀 서식 붕괴** | `compact=True` 표 2줄 셀 생성 시 `paraPr id="33"` 탐색 실패 → `□` 대제목(`id="25"`, 줄간격 200%+·`keepWithNext="1"`)로 폴백 | `h_str + pp_add`에서 `id="33"`(줄간격 110%) 정상 복제 + `keepWithNext="0"` 강제 + `hp:default` 우측 여백 보정 |
| **개조식 자동 변환 비문** | `한다/했다/있다/이다` 무조건 삭제 규칙으로 `"높이고 있다."` → `"높이고"` 등 미완성 비문 생성 | 무조건 삭제 제거 → 문법적으로 안전한 명사형 치환 패턴만 자동 적용, 미지원 서술형은 원문 보존 후 `concise_style_violations`로 경고 |
| **표 셀 자투리 5cm 충돌** | 좁은 표 열(<5.5cm)에도 본문과 동일한 5cm 하한을 적용해 물리적으로 통과 불가 | 본문은 `≤7자 또는 ≤5cm` 유지, **표 셀은 `≤5자 또는 ≤min(5cm, 셀 가용폭×35%)`**로 현실화 |
| **참고자료 표 쪽나눔 무시** | 규칙 7(10pt 대용량 참고표 `page_break="1"` 분할)과 규칙 17(`body/table` 쪽나눔 금지)이 충돌해 참고표 쪽나눔이 무시됨 | 본문은 `□/○` 쪽나눔 엄수 유지, **참고자료(`reference`) 내 `table`의 `page_break="1"`은 정상 허용** 및 참고자료 표 뒤 `□` 간격(`tbl_host_h1`) 지원 |
| **본문 장평 96%·자간 -4% 강제·검증** | 템플릿 기본값에만 의존하고 코드 강제 적용 및 자체검증 항목이 누락됨 | 본문 계층(`□/ㅇ/－/※`, `charPr 13~16·23~25`)에 **장평 96% · 자간 -4%**를 엔진에서 명시적 강제 적용하고 **`body_ratio_spacing_ok` 자체검증** 추가 |

### 0-2. v6.7 누적 변경 요약 (v6.6 대비)

| 구분 | v6.6 | v6.7 |
|---|---|---|
| **표 바로 뒤 `□` 위 간격** | `□` 문단 자신의 `paraPr prev`(5~13pt)만 설정 → 표 호스트 문단 next=0, `lineseg vertpos` 누적이 prev/next를 무시해 뷰어에서 **표 바닥에 □가 붙음** | **표 호스트 문단의 `next`(문단 아래)** = 표 아래 0~2pt + `□` 위 5~13pt, 뒤따르는 `□`의 prev=0(중복 방지). `lineseg vertpos` 누적이 `paraPr prev/next`를 반영 → 뷰어·HWP 모두 실제 띄움. **1쪽 첫 `□`(요약 박스 뒤)도 요약 문단 next로 보장** → `h1_after_table_spacing_ok`, `h1_gap_range_ok` |
| **쪽바뀜 레벨** | 자동 분할·강제 `page_break`가 `－`(body) 중간에도 발생(예: v6.6 set2 본문 p22·p45, set3 p22·p33·p44) | **1순위 `□`(h1), 2순위 `○`(h2) 시작 직전에서만** 쪽바뀜. `body(－)/note/table`에 붙은 `page_break="1"`은 직전 `□`로 자동 이동(없으면 직전 `○`), 자동 분할도 `○` 경계만 허용 → **`page_break_at_body_violations` 0건** |
| **표현·분량 맞춤** | 서술형 문장 혼재, 페이지 분량이 `－` 레벨 중간에서 잘림 | **모든 표현 개조식 간결화**(서술형 종결 `~한다/했다/이다/있다/밝혔다` → 명사형 자동 변환, `concise_style_violations` 검증) + **`□` 레벨 기준 페이지 분할 우선**(`h1_clean` 배치 가점, `○` 시작 페이지 감점 — 불가피한 경우만 `○`) |
| **채움률·간격 기준** | 중간 페이지 94%(93.0~94.8%), 줄간격 190~230%·편차 ≤20%p, 표 위 160%/175% 축소 전용, 표 아래 0~2pt, `□` 위 5~13pt | **모두 유지** + `mid_page_fills`·`fill_94_ok`·`line_spacing_rule_ok`·`h1_gap_range_ok`를 `all_v67_rules_ok`에 포함. 첫 `□` 포함 `□` 위 5~13pt 변동, 표 바로 뒤 `□`는 표 아래 0~2pt + `□` 위 5~13pt가 실제로 보이게 |
| **자체검증** | `all_v66_rules_ok` | v6.6 6대 규칙 + v6.7 4대 검증을 합친 **`all_v67_rules_ok`** (`--verify` 종료코드 기준) |
