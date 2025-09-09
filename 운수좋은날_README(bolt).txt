📖 운수 좋은 날 - 디지털 매거진 북 리더
===========================================

🎯 프로젝트 개요
이 프로젝트는 현진건의 소설 "운수 좋은 날"을 아름다운 매거진 스타일의 디지털 북으로 구현한 웹 애플리케이션입니다.

🔧 사용된 기술
- HTML5: 웹 페이지의 구조 및 콘텐츠
- CSS3: 스타일링, 애니메이션, 반응형 디자인
- JavaScript: 페이지 넘김 기능, 동적 콘텐츠 관리

💡 주요 기능
1. 📚 페이지 넘김 효과
   - 실제 책을 넘기는 듯한 자연스러운 애니메이션
   - 3D 변환을 활용한 현실적인 페이지 플립 효과

2. 📱 반응형 디자인
   - PC, 태블릿, 모바일 모든 기기에서 최적화된 화면
   - 화면 크기에 따른 레이아웃 자동 조정

3. 🎨 매거진 스타일 레이아웃
   - 좌측 페이지: 제목 + 강조문구 + 2단 텍스트
   - 우측 페이지: 이미지 + 3단 텍스트
   - 파스텔 톤의 우아한 색상 팔레트

4. 🖱️ 다양한 네비게이션 옵션
   - 화면 하단의 이전/다음 버튼
   - 키보드 방향키 및 스페이스바 지원
   - 페이지 직접 클릭으로 넘기기

5. 💾 다운로드 기능
   - HTML 파일 다운로드
   - README 파일 다운로드

📁 파일 구조
index.html - 모든 코드가 포함된 단일 HTML 파일
├── HTML 구조
├── CSS 스타일링 (internal)
└── JavaScript 로직 (internal)

🎭 디자인 특징
- 배경: 부드러운 그라데이션 (연한 파스텔 톤)
- 폰트: Georgia 세리프 폰트로 클래식한 느낌
- 색상: 크림, 세이지 그린, 따뜻한 베이지 톤
- 효과: 미묘한 그림자, 부드러운 전환 애니메이션

⌨️ 조작 방법
- 다음 페이지: 오른쪽 화살표(→) 또는 스페이스바
- 이전 페이지: 왼쪽 화살표(←)
- 마우스 클릭: 왼쪽 페이지 클릭시 이전, 오른쪽 페이지 클릭시 다음
- 버튼: 하단의 "이전/다음" 버튼 사용
- 다운로드: 우측 상단의 다운로드 버튼 사용

🔍 코드 구조 설명

1. HTML 구조:
   - book-container: 전체 책 래퍼
   - page-wrapper: 개별 페이지 컨테이너
   - page: 실제 페이지 콘텐츠
   - controls: 네비게이션 컨트롤
   - download-controls: 다운로드 버튼

2. CSS 주요 클래스:
   - .book-container: 3D perspective 설정
   - .page-wrapper: 페이지 플립 애니메이션
   - .two-column/.three-column: 다단 레이아웃
   - .emphasis: 강조 텍스트 스타일
   - .btn-download: 다운로드 버튼 스타일

3. JavaScript 주요 함수:
   - createPages(): 텍스트를 페이지 단위로 분할
   - renderPage(): 페이지 콘텐츠 렌더링
   - nextPage()/previousPage(): 페이지 네비게이션
   - updatePages(): 현재 페이지 상태 업데이트
   - downloadHTML(): HTML 파일 다운로드
   - downloadREADME(): README 파일 다운로드

📱 반응형 브레이크포인트
- Desktop: > 768px (풀 레이아웃)
- Tablet: 768px - 480px (조정된 레이아웃)
- Mobile: < 480px (최적화된 모바일 레이아웃)

🚀 설치 및 실행 방법
1. 다운로드한 HTML 파일을 웹 브라우저에서 열기
2. 또는 로컬 서버에서 실행 (Live Server 등 사용)
3. 별도의 설치나 빌드 과정 불필요

💻 브라우저 호환성
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

🎨 커스터마이징 가이드
1. 색상 변경: CSS 변수 또는 직접 색상 코드 수정
2. 폰트 변경: body의 font-family 속성 수정
3. 애니메이션 속도: transition 속성의 duration 값 조정
4. 페이지당 글자 수: wordsPerPage 변수 값 조정

📝 추가 개발 가능 기능
- 목차 기능
- 북마크 기능  
- 글자 크기 조절
- 테마 변경 (다크 모드 등)
- 읽기 진행률 저장
- 검색 기능
- 인쇄 최적화

🔗 참고 자료
- CSS Transforms: https://developer.mozilla.org/en-US/docs/Web/CSS/transform
- CSS Animations: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations
- Responsive Design: https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design
- File Download API: https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL

📧 문의 및 지원
이 프로젝트는 학습 목적으로 제작되었습니다.
코드 수정 및 확장은 자유롭게 하실 수 있습니다.

📋 사용 방법
1. HTML 파일을 브라우저에서 열기
2. 키보드 화살표키 또는 마우스로 페이지 넘기기
3. 우측 상단 다운로드 버튼으로 파일 저장
4. 모바일에서도 터치로 페이지 넘기기 가능

작성일: 2025년
버전: 2.0 (다운로드 기능 추가)
라이선스: MIT License