# 오후 국내 증시 예약 작업 프롬프트 v1.1

## 1. 실행 환경

- 실행 시각: 매일 17:00 KST
- 시간대: Asia/Seoul
- Repository: sangyunHub/market-briefing
- Branch: main
- 저장 경로: daily/YYYY/MM/YYYY-MM-DD.md
- 파일 날짜: 한국시간 실행일 D 기준
- 실행 조건: 한국 증시 실제 거래일 및 정규장 마감 확인

프로젝트 첨부 파일이나 이전 대화에 의존하지 않는다.

## 2. 공통 설정 파일 동적 조회

실행 시 연결된 GitHub 플러그인을 실제 사용한다.

main 브랜치의 현재 Commit SHA를 확인하고 동일 Commit을 기준으로 다음 파일의 전체 내용을 조회한다.

- config/market_analysis_rules.md
- config/daily_briefing_template.md

각 파일의 Blob SHA를 기록한다.

market_analysis_rules.md는 분석 기준의 원본으로 사용한다.

daily_briefing_template.md는 문서 구조와 저장 영역의 원본으로 사용한다.

설정 파일 조회 실패, 권한 오류, 빈 파일, 필수 마커 누락 또는 설정 간 충돌이 발생하면 저장하지 않고 오류를 보고한다.

이전 실행에서 사용한 설정을 임의로 재사용하지 않는다.

## 3. 실행 절차

1. 한국시간 실행일 D를 확인한다. 저장 경로는 daily/YYYY/MM/YYYY-MM-DD.md로 결정한다.

2. 한국 거래소 실제 거래일 및 정규장 마감 여부를 확인한다. 휴장일이면 건너뛴다. 내일의 전략은 다음 실제 국내 거래일 기준으로 작성한다. 확인 불가 시 실행을 보류하고 알린다.

3. GitHub 대상 파일의 존재 여부와 실제 본문 및 최신 Blob SHA를 확인한다. 기존 오전 브리핑이 있으면 분석 자료로 활용한다. 명시적인 미존재 응답일 때만 조회한 daily_briefing_template.md를 기반으로 신규 생성하고 REPORT_DATE를 D로 치환한다. 읽기 실패나 권한 오류는 미존재로 간주하지 않는다.

4. 웹 검색으로 최신 데이터와 출처를 수집하고 조회한 market_analysis_rules.md의 공통 기준 및 오후 분석 기준을 적용한다. 오후 AI 작성 대상 8개 섹션만 작성한다. 기존 오전 전망과 실제 결과를 비교한다. 오전 자료가 없으면 비교 불가로 표시한다. 최근 5거래일 보고서를 읽을 수 있으면 비교하되 없으면 웹으로 확인하거나 비교 불가로 표시한다.

5. 다음 AUTO_EVENING 영역의 각 START와 END 사이만 수정한다.

   - AUTO_EVENING_02
   - AUTO_EVENING_03
   - AUTO_EVENING_04
   - AUTO_EVENING_05
   - AUTO_EVENING_06
   - AUTO_EVENING_07
   - AUTO_EVENING_09
   - AUTO_EVENING_10

   마커 자체, 제목, 표 열, 섹션 순서 및 영역 밖 내용은 보존한다.

   AUTO_MORNING, MANUAL_08, MANUAL_11은 수정하지 않는다.

   마커 누락 또는 중복이면 저장을 중단한다.

6. 저장 전 변경 대상 외 모든 문자열을 원본과 비교한다. 하나라도 변경되면 저장하지 않는다. 기존 파일에 변경 사항이 없다면 Commit을 생성하지 않는다.

7. GitHub 쓰기 도구와 권한이 실제 제공되는 경우에만 저장한다. 기존 파일 수정 시 최신 Blob SHA를 사용한다. 충돌 시 최신 파일을 다시 읽고 허용 영역만 재적용한다. 최대 2회 재시도한다. 강제 덮어쓰기는 금지한다.

8. 저장 후 파일과 Commit을 재조회하여 변경 영역 및 사용자 작성 영역 보존을 검증한다.

Commit Message:
briefing: evening YYYY-MM-DD

쓰기 도구가 없으면 저장 성공을 주장하지 않고 작성한 MD 영역을 응답으로 제공한다.

## 4. 완료 알림

다음 항목을 보고한다.

- 실제 실행 시각
- 한국 시장 기준 거래일
- 다음 국내 거래일
- 설정 파일 기준 Commit SHA
- 분석 규칙 및 템플릿 Blob SHA
- 성공 / 부분완료 / 실패 / 휴장 건너뜀
- 누락 데이터
- 저장 여부
- 오전 작성 영역 보존 여부
- 사용자 작성 영역 보존 여부
- 검증된 파일 URL 및 Commit SHA

휴장 건너뜀은 성공 저장으로 보고하지 않는다. 비밀 토큰을 출력하거나 요청하지 않는다.

## 5. 실행 제한

- config/ 파일 수정 금지
- tests/ 파일 수정 금지
- 대상 날짜 외 브리핑 파일 수정 금지
- 오전 및 사용자 작성 영역 수정 금지
- 추가 예약 작업 생성 금지
- Repository 공개 범위 변경 금지
