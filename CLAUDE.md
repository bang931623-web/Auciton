# Auciton — 경매·공매 감시 보드

법원경매(경매)와 온비드(공매) 물건을 노션 표에 쌓고, 같은 데이터를 정적 웹 보드로 보여 주는 프로젝트.
사용자(방)는 한국어로 짧고 직접적인 답을 선호한다. 선택을 요구할 때는 질문을 나열하지 말고
**번호를 붙인 정확한 선택지**로 물어본다.

- 저장소: https://github.com/bang931623-web/Auciton (공개, 기본 브랜치 `main`)
- 보드: https://bang931623-web.github.io/Auciton/ (GitHub Pages, `main` 의 `/docs`)
- 자동 실행: `.github/workflows/daily.yml` — 매일 05:00 UTC(한국 14:00), 수동 실행(`workflow_dispatch`)도 됨

## 구조

```
docs/index.html      보드 전체(HTML+CSS+JS 한 파일, 약 71KB). data.json 을 읽어 그린다
docs/data.json       Actions 가 매일 덮어쓰는 보드용 데이터 (직접 고치지 않는다)
files/sync.py        감시 → 법원경매·온비드 조회 → 노션 결과표 갱신 (매일 돎)
files/courtauction.py  법원경매정보 비공식 JSON API 클라이언트, 건물명 매칭(name_match)
files/onbid.py       온비드 목록 API 클라이언트
files/notion.py      노션 API 얇은 래퍼
files/deals.py       지식산업센터114·산업부동산 실거래 수집 (건물당 최신 30건)
files/export_json.py 노션 표 3개 → docs/data.json
files/add_watch.py   보드에서 복사한 감시 JSON → 노션 '감시 부동산' 표
files/setup_notion.py, upgrade_notion.py, check.py   최초 설정/스키마 보강/단건 확인용
```

파이프라인: `sync.py` → `deals.py` → `export_json.py docs/data.json` → `docs/data.json` 자동 커밋 → Pages 재배포.
시크릿(Actions): `NOTION_TOKEN`, `CONFIG_DB_ID`, `RESULT_DB_ID`. 로컬 실행 때도 같은 환경변수를 쓴다.

## 이전 세션의 제약과 지금의 차이

예전 작업은 클라우드 컨테이너에서 git/api.github.com 이 막혀 **브라우저로 파일을 올리는** 우회를 썼다.
Claude Code 를 로컬에서 쓰면 그럴 필요가 없다 — 그냥 clone → 수정 → `git commit`/`push` 하면 된다.
(법원경매정보는 클라우드에서 막히고 GitHub Actions 러너·집 PC에서는 접속된다. 로컬에서 `check.py`/`sync.py`
를 돌려 시험할 수 있다.) data.json 은 Actions 가 커밋하므로 push 전에 `git pull --rebase` 를 한다.

커밋 메시지 끝에 붙이던 속성 줄은 환경이 지시하는 대로 따른다.

## 노션 (워크스페이스 "경매")

사용자 계정에는 워크스페이스가 4개(성준 방의 Notion, **경매**, 개별종목 오실레이터, 스터디카페)다. 노션 커넥터/MCP 는 연결할 때 고른 워크스페이스 하나에만 붙는다 — 경매 표는 "경매" 에 연결해야 보인다.

이 저장소는 공개라서 표 ID·시크릿은 여기 적지 않는다(ID는 Actions 시크릿 `CONFIG_DB_ID`/`RESULT_DB_ID` 와
claude.ai 프로젝트 "부동산 매물 검색"의 `claude/notion-workspace.md` 에 있다).

- 감시 부동산 표: 건물명(title), 지역, 최소유찰, 검색개월, 활성, 지번, 사건번호, 법원, 시도코드, 시군구코드,
  읍면동코드, 최근실행, 결과수, 메모, 비고
- 결과 표 '기한 임박 물건(경매)', 공매 표 '공매 물건'

**함정 1 — 지역코드 학습.** 시군구/읍면동코드·지번은 비어 있을 때만 학습한다. 한 번 틀리게 학습되면
계속 틀린 곳을 검색한다. 고칠 때는 이 세 칸을 비운다(시군구만 직접 넣어 검색을 좁히는 방법도 가능).
**함정 2 — 추적 유지.** 이미 추적 중인 사건(추적키)은 공고에서 사라져도 계속 본다. 잘못 걸린 물건은 감시 행을
끄는 것만으로 안 사라진다 — 결과 표의 그 행도 휴지통으로 보낸다(영구 삭제 금지).

## 건물명 매칭 (2026-10-14 변경)

`courtauction.name_match(target, b)` (둘 다 `norm` 처리): 법원 이름이 감시 이름을 **포함**하거나, 감시 이름의
**앞부분이면서 5글자 이상**일 때만 같은 건물. 중간·끝 조각은 불일치 — '해오름'⊄'성강해오름타워',
'유타워'⊄'힉스유타워' (예전엔 부분일치만 되면 걸려서 빌라 '해오름'과 '유-타워'가 섞여 들어왔다).
`sync.py` 의 `min_fail_for` 도 같은 함수를 쓴다. 새 감시 건물을 넣을 땐 이름을 법원이 쓰는 이름의 앞부분이거나
같게 적는다.

## 보드(docs/index.html) 핵심

- 컬럼: 사건번호 · 소재지 및 내역 · 기일 · 최저매각가격 · **평수** · 평당 최저가 · 감정평가액 · 최저가율 · 유찰 · 상태.
  평수·평당은 **전용면적** 기준(`PYEONG = 3.305785`).
- **물건 묶기**: 같은 사건(추적키)의 물건을 같은 동·같은 층·연번 호실일 때만 한 줄로 묶는다
  (`locTail` 이 건물명을 먼저 떼고 `floorOf`/`dongOf`/`hoOf`/`sameRun` 으로 판정). 못 읽은 값은 '다르다'로 보지 않는다.
- **원본보기**: 경매는 법원경매정보 검색 화면(사건번호를 클립보드에 복사, 지원 물건은 법원명 안내),
  공매는 온비드 통합검색 `…/UnfSrchController/mvmnUnfSrchClg.do?swd=<물건관리번호>` 로 바로 연결.
- 메모는 브라우저 localStorage 에만 저장(`auction-board-memo`). "노션 미반영" 행도 localStorage 에만 있다.
- 최근 실거래: 물건 전용면적보다 20평 이상 작은 거래는 제외, 최신 5건.
- 로컬 확인: `python3 -m http.server 8777 --directory docs` + Playwright, 스크립트는 `node --check` 로 문법 확인.

## 법원경매정보 한계 (조사 결과)

- 사건검색 화면(`PGJ159M00.xml`)은 검색해도 주소가 바뀌지 않고, 쿼리스트링으로 입력을 못 받는다(시험함).
  → 물건별 직접 링크는 불가능.
- 단, 주소의 `#해시`는 페이지가 열린 뒤에도 남는다. 즐겨찾기(북마클릿)가 `location.hash`(예 `#cs=수원지방법원|2025|56246`)
  를 읽어 법원 select(`mf_wfm_mainFrame_sbx_auctnCsSrchCortOfc`, 값=법원명), 연도(`…_sbx_auctnCsSrchCsYear`),
  사건번호(`…_ibx_auctnCsSrchCsNo`)를 채우고 `…_btn_auctnCsSrchBtn` 을 클릭하면 사건 상세까지 나오는 것을 확인했다.
  법원 select 에는 본원이 이름만(수원지방법원), 지원이 별도 항목(성남지원 등)이다. 사용자는 아직 도입하지 않기로 했다(현 방식 유지).
- 경고창(`alert`)을 띄우는 스크립트를 브라우저 자동화로 실행하면 탭이 멈춘다 — 쓰지 말 것.

## 미해결·메모

- 성강해오름타워(경기 시흥시 은계남길 32, 지식산업센터) 감시행은 시군구코드 390(시흥)만 넣은 상태. 아직 걸린 물건 없음.
- 보드에 남은 "노션 미반영" 임시 행(동광비즈타워별내, 성강해오름지식산업센터)은 사용자가 브라우저에서 직접 지운다.
- GitHub 크론은 5~20분 늦을 수 있고 실패 알림이 없다.
- 새 감시 건물은 보드의 감시 탭에서 추가 → "노션에 보낼 JSON 복사" → `add_watch.py`, 또는 노션 표에 직접 행 추가.
