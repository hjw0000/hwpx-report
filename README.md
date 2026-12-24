# HWPX 문서(일반보고서) 자동 생성·자체검증 올인원 스킬 (v6.9)

단일 마크다운 파일(`SKILL_hwpx_report_v6.9.md`) 안에 **문서 작성 규칙 + 파이썬 생성·검증 엔진 + 일반보고서 마스터 템플릿(Base64)**을 모두 내장한 올인원 AI 스킬입니다.

별도의 외부 라이브러리 설치나 다중 파일 관리 없이, 파이썬 표준 라이브러리만으로 한컴오피스 한글(`.hwpx`, OWPML) 일반보고서를 생성하고 XML 수준에서 자체 검증합니다.

---

## 주요 특징

* **단일 파일 올인원 구조:** 마크다운 파일 1개만 AI 대화창이나 지식(Knowledge)에 업로드하면 즉시 `.hwpx` 생성 및 검증 가능
* **외부 의존성 0개:** Python 표준 라이브러리(`zipfile`, `xml.etree.ElementTree`, `re`, `base64`, `json` 등)만 사용
* **보안등급 '높음' 호환 OWPML 패키징:** `mimetype` 1번 무압축(`ZIP_STORED`), `PrvImage.png` 제거, `CaretPosition` 초기화, `content.hpf` XML 무결성 및 빈 셀 문단(`<hp:p>`) 보장
* **문서 정밀 레이아웃 자동 최적화:**
  * 제목 1줄 고정, 상단 하늘색 요약 박스 **최대 2줄** 엄수
  * 마지막 본문 쪽 제외 중간 페이지 **94% 채움** (`93.0 ~ 94.8%`)
  * 페이지별 독립 줄간격 **190 ~ 230%** (페이지 간 편차 `20%p` 이내)
  * `□` 위 간격 **5 ~ 13pt** (1쪽 첫 `□` 및 표 바로 뒤 `□` 포함), 표 위 문단 축소(`160%`/`175%`), 표 아래 `0 ~ 2pt`
  * 쪽바뀜 **1순위 `□` · 2순위 `ㅇ`** (`－` 레벨 분할 및 제목 고립 원천 차단, `keepWithNext="1"`)
  * 계층 첫머리 번호 병기 금지, 개조식 간결화, 괄호(12pt 장평 85%)·단위 붙여쓰기 자동 정규화
  * 표 셀 10~12pt·장평 80~90%, 2줄 셀 좌측 정렬+불릿(`· `)+내어쓰기, 숫자 셀 1줄 고정(자간 -10)
* **자동 자체검증(`--verify`):** 생성 직후 `.hwpx`를 다시 열어 22개 핵심 항목(`all_v68_rules_ok`)을 자동 검증

---

## 빠른 시작 (Quick Start)

### 1. AI 대화창(Gemini 등)에서 사용
1. `SKILL_hwpx_report_v6.9.md` 파일을 대화창에 첨부합니다.
2. 보고서 주제나 참고 자료(PDF, 텍스트, 뉴스 등)를 함께 올리고 **"이 스킬로 일반보고서 HWPX 만들어줘"**라고 요청합니다.

### 2. 로컬 Python에서 직접 실행
```python
import re, base64, json

md = open("SKILL_hwpx_report_v6.9.md", encoding="utf-8").read()
py_code = re.search(r"<!-- EMBED_PY_START -->\n```python\n(.*?)\n```\n<!-- EMBED_PY_END -->", md, re.S).group(1)
tpl_b64 = re.search(r"<!-- EMBED_TPL_START -->\n```text\n(.*?)\n```\n<!-- EMBED_TPL_END -->", md, re.S).group(1)

open("hwpx_report_generator.py", "w", encoding="utf-8").write(py_code)
open("일반보고서 양식.hwpx", "wb").write(base64.b64decode("".join(tpl_b64.split())))

import hwpx_report_generator as gen
res = gen.build_report_hwpx(spec, "일반보고서 양식.hwpx", "결과보고서.hwpx")
print(json.dumps(res["engine_self_check_v67"], ensure_ascii=False, indent=2))
```

### 3. 기존 `.hwpx` 파일 자체검증 (CLI)
```bash
python3 hwpx_report_generator.py --verify 결과보고서.hwpx
```
* 모든 규칙(`all_v68_rules_ok`)을 통과하면 종료코드 `0`, 미충족 시 `3`을 반환합니다.

---

## 저장소 구성

| 파일명 | 설명 |
| :--- | :--- |
| `SKILL_hwpx_report_v6.9.md` | 작성 규칙 + 파이썬 생성·검증 엔진(v6.9) + 마스터 템플릿(Base64) 올인원 스킬 |
| `SKILL_hwpx_report_v6.8.md` | 이전 판본(v6.8) 보관용 |
| `README.md` | 프로젝트 소개 및 사용 방법 |
| `LICENSE` | MIT License |

---

## 개인정보 및 저작권 안내

* 본 저장소의 파일에는 실명, 연락처, 특정 기관명 등 개인·민감정보가 포함되어 있지 않습니다. (작성자 기본값: `OO처장:OOO☎0000-0000 OO팀장:OOO☎0000 담당:OOO☎0000`)
* 상용 폰트 파일(`.ttf`/`.otf`)이나 타사 SDK는 포함하지 않으며, 문서 XML 내 표준 글꼴 이름만 참조합니다.
