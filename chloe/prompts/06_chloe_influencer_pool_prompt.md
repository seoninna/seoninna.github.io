# Chloe 06 - 인플루언서 풀 확장 (매일 배치)

- n8n 파일: `n8n/06_chloe_influencer_pool.json`
- 실행: **Schedule Trigger 매일 04:17 (Asia/Seoul)** + Webhook `POST /webhook/chloe-influencer-pool`
  - `action: "get"` 목록 조회 (워크플로 02가 추천 전에 호출) · `"run"` 지금 실행 · `"remove"` + `handle` 계정 빼기(다시 추가되지 않음)
- 모델: **AI 사용 안 함** (YouTube Data API + Code 노드만 사용)

## 1. 왜 AI가 없나

새 인플루언서를 AI에게 "제안"받으면 존재하지 않는 계정이나 틀린 팔로워 수가 섞일 수 있습니다.
그래서 실제 공개 데이터(YouTube 채널 소개란)에서만 계정을 찾고, 중복 확인·필터는 코드가 합니다.

## 2. 처리 순서

1. **배치 준비**: 오늘의 검색어 선택 (12개 뷰티 검색어를 하루씩 돌아가며 사용)
2. **기존·제외 목록 불러오기**: `data/influencers_real.csv`, `data/influencers_real_excluded.csv`
3. **유튜브 채널 검색** (type=channel, 한국, 50개) → **채널 정보** (소개란·구독자 수)
4. **새 인스타 계정 추가·저장**
   - 소개란에서 `instagram.com/계정` 또는 `인스타 @계정` 표기를 찾음
   - 기존 목록·제외 목록·이미 추가한 계정·대표가 뺀 계정과 겹치면 건너뜀
   - 구독자 1천 미만, 300만 초과, 공식·뉴스 채널은 건너뜀
   - 하루 최대 10명, 워크플로 static data에 저장, 실행 기록 30회 보관

## 3. 한계

- 인스타그램은 계정 검색 공식 API가 없어 **유튜브도 하는 크리에이터만** 찾을 수 있습니다.
- 팔로워 수는 **유튜브 구독자 기준 추정치**입니다. 추천 화면에 "인스타에서 확인 필요"로 표시되고 신뢰도 점수가 3점 낮게 계산됩니다.
- 정확한 팔로워·참여율이 필요하면 Instagram Graph API(Business Discovery) 연결이 다음 단계입니다.
