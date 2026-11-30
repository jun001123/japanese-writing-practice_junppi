漢字の輪 v3.0.1 — GitHub Pages
Upload index.html, manifest.webmanifest, sw.js, README.txt to the repository root, enable Pages from main / (root), then open the HTTPS URL in iPad Safari. First online launch imports external data. The status line reports success or failure. The offline cache is best-effort and can be cleared by iPadOS. Existing localStorage keys are retained.

Data attribution: https://github.com/jkindrix/japanese-language-data (CC BY-SA 4.0; underlying KANJIDIC2 and JMdict from EDRDG, https://www.edrdg.org/edrdg/licence.html; example sentences from Tatoeba, see upstream source and license details https://github.com/jkindrix/japanese-language-data/blob/main/docs/sources.md). Stroke diagrams from KanjiVG https://github.com/KanjiVG/kanjivg (CC BY-SA 3.0, https://creativecommons.org/licenses/by-sa/3.0/). Data is fetched from original repositories, not included in this zip. The app derives component groups and heuristic daily/business vocabulary selections from those sources. English glosses may be shown; categories are not manually reviewed. KanjiVG paths are displayed in sequence. Shape grading is a heuristic, not validated recognition or stroke-order grading.

Validation: JS syntax checked only; external imports and iPad device behavior not verified in this environment. The 22 original characters remain available if imports fail. For data import troubleshooting, ensure an active internet connection and use retry buttons.

Korean dictionary: libhangul https://github.com/libhangul/libhangul/blob/main/data/hanja/hanja.txt (source file has its own license header; downloaded directly at runtime). Korean hanja readings and comments are reference meanings, not Japanese contextual translations. Manual Japanese word glosses are included; unmatched entries remain labeled untranslated. Korean example translations are not included. Runtime dictionary coverage is displayed and has not been verified here.


Version 2.2: 고정형 10자 카드, 부분 갱신 페이지 이동, 구성 요소 선택, 필기 패널 고정, 펜 모드. 기존 저장 키 유지.

Version 3.0
- 랜덤 부수/한자: 현재 학습 파트와 한자 난이도에 따라 무작위 선택, 한 사이클 내 중복 방지.
- 랜덤 단어: 파트별 기본 단어 20개 및 연결 사전의 한국어 뜻이 등록된 단어. 현재 한자 난이도는 기본 단어에는 적용하지 않음.
- 문장 필사/시험: 직접 작성한 연습용 문장 각 파트 12개(총 24개). 글자별 캔버스, 시험 제출 시 형태 유사도 산출. 실제 정오/획순 인식 아님.
- 단어/문장 학습 결과는 kanji-ring-practice-v3에 별도 저장. 기존 한자 기록 및 즐겨찾기 키 유지. 문장 필기 원본은 저장하지 않음.
- 외부 데이터 캐시는 기존 이름 유지. 실제 iPad Safari 검증은 사용자 환경에서 필요.

Version 3.0.1 — 예문 데이터 확충
- 일상생활 500, 비즈니스 500, 총 1,000문장 (각 초급 100·중급 200·고급 200). 기존 24문장 포함.
- 일본어 문장·가나 읽기·한국어 번역을 정적 내장. 직접 구성한 100개 문형과 200개 표현을 문맥에 맞게 조합한 학습용 문장 및 기존 예문으로 구성. 문형이 반복되며 모든 문장에 대한 원어민 개별 교정은 하지 않음.
- 필사와 문장 시험이 같은 1,000문장을 공유. 문장 난이도 필터(전체/초급/중급/고급)를 추가. 기존 시험 입력 난이도와 별개. 분류는 JLPT 공식 기준이 아닌 자체 기준. 동일 파트·모드·난이도 선택에서 앱을 닫기 전까지 무작위 중복 방지. 난이도 변경 또는 앱 재시작 시 중복 출제 가능.
- 새 예문은 API 없이 동작. 기존 한자 데이터의 외부 사전 연동 방식과 저장 키는 변경하지 않음.
- 배포 파일 4개를 기존 저장소 루트에 덮어쓰기. 실제 iPad Safari 테스트 필요.

V3.0.1 validation: 1,000 unique Japanese sentences and all readings/translations present; JS syntax and Chromium in-memory interaction tests passed (16 random pools, difficulty, writing, scoring, mock record storage, favorites, viewport, random navigation). External dictionary data, real persistent browser storage, service-worker deployment and iPad Pencil not verified in this environment.

V3.0.2: 획순 번호, 한 획씩 이동, 자동 재생, 전체 보기. 랜덤 단어/필사에서도 접근 가능, 시험에서는 숨김. 기존 저장 키 유지. stroke-data.json: KanjiVG by Ulrich Apel, CC BY-SA 3.0 (https://creativecommons.org/licenses/by-sa/3.0/), release r20250816, https://github.com/KanjiVG/kanjivg. Derived from supplied Kotoba Lab generated data, removed component trees and retained rounded SVG paths; distributed under CC BY-SA 3.0. 6392 entries, all 2136 graded characters in supplied Kotoba Lab dictionary covered. Official Joyo list not independently compared. Missing characters use online SVG fallback. Upload all five files.

3.0.3: 필기 칸 내 획순 가이드 추가. 실제 KanjiVG 중심선 위 원형 번호, 시험 제외.
