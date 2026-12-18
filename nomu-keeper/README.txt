# NOMU KEEPER 홈페이지 등록 순서

## 내일 스크린샷 (NOMU 5장 + FolderKeeper 확대컷)
개인정보 없는 샘플 데이터로 찍을 것. 이름·전화번호·계좌번호가 보이면 안 됨.
1. screen-dashboard.png — 대시보드 (소개 페이지 맨 위 큰 화면)
2. screen-schedule.png — 스케쥴 달력
3. screen-statement.png — 노무비 내역서
4. screen-delegation.png — 위임장
5. screen-office.png — 인력소

찍은 사진을 척척이에게 주면, 자리표시 div를 img로 교체해 완성본 zip을 다시 만든다.

## 홈페이지에 넣는 법 (PC 04_홈페이지 폴더)
1. nomu-keeper 폴더를 홈페이지 최상위에 복사 (folderkeeper 폴더 옆)
2. 메인 index.html 프로그램 탭: FolderKeeper 카드 아래에 NOMU KEEPER 카드 추가
   - "새로운 상품 준비중.." 문구는 NOMU 카드가 들어가면 지우거나 아래로 내림
   - 카드 문구: NOMU KEEPER / 출역은 찍고, 계산은 맡기고. / 배지: 판매 준비 중 / 소개 보기 → nomu-keeper/
   - 가격 확정 전까지 구매 버튼 없이 소개 버튼만
3. 업데이트 내역에 NOMU KEEPER 항목 추가 (버전·날짜)
4. git add / commit / push 후 https://hadoongstudio.github.io/nomu-keeper/ 확인

## 아직 안 정한 것
- 가격 (확정되면 배지·FAQ·버튼 교체)
- 크몽 상품 주소 (등록 후 문의하기 버튼 교체)
- 영어·일본어 소개 (지금은 한국어만, 언어 버튼은 홈으로 연결)
