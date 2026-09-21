400만원 프로젝트 가계부 · iPhone + GitHub Pages 완성본

이 폴더의 파일을 그대로 GitHub Pages에 올리면 iPhone Safari에서 홈 화면 앱처럼 설치할 수 있습니다.

[GitHub Pages 올리는 방법]
1. github.com에서 새 저장소(repository)를 만듭니다. 예: cashflow-400
2. 저장소에서 Add file > Upload files를 누릅니다.
3. 이 폴더 안의 파일들을 모두 업로드합니다. ZIP 자체가 아니라 압축을 푼 파일들을 올리세요.
4. 저장소의 Settings > Pages로 이동합니다.
5. Build and deployment의 Source를 'Deploy from a branch'로 선택합니다.
6. Branch는 main, 폴더는 /(root)를 선택하고 Save합니다.
7. Pages 화면에 표시되는 https://사용자명.github.io/저장소명/ 주소를 iPhone Safari에서 엽니다.

[iPhone 설치]
1. 반드시 Safari에서 위 주소를 엽니다.
2. Safari의 공유 버튼을 누릅니다.
3. '홈 화면에 추가'를 누릅니다.
4. 우측 상단 '추가'를 누릅니다.
5. 홈 화면의 '400만원 가계부' 아이콘으로 실행합니다.

[이 버전에 포함된 것]
- iPhone 홈 화면용 180x180 아이콘
- standalone 앱 실행 메타태그
- safe-area 대응(노치/다이내믹 아일랜드)
- Service Worker 오프라인 캐시
- GitHub Pages 하위 경로에서도 작동하는 상대경로
- iPhone Safari 접속 시 설치 방법 자동 안내
- 예정금액/실제금액 수정
- 예상외 수입·지출·추가저축·대출상환 반영
- 현재잔액/월말예상/3월말예상/400만원 목표 자동 재계산
- JSON 백업/복원

[중요]
- PWA 데이터는 해당 기기의 Safari 저장공간(localStorage)에 저장됩니다.
- Safari 웹사이트 데이터 삭제, 기기 초기화 등으로 데이터가 사라질 수 있으므로 주기적으로 '백업 내보내기'를 사용하세요.
- PC와 iPhone 자동 동기화가 필요하면 이전에 만든 Google Sheets 연동판을 사용하세요.
