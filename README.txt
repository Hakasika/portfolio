최현식 · 레벨 디자이너 포트폴리오 사이트

[폴더 구성]
index.html          사이트 본문 (이 파일 하나에 디자인과 내용이 모두 들어 있습니다)
assets/hero.mp4     첫 화면 배경 영상
assets/thumb.jpg    프래그마타 작업 썸네일
assets/games/       플레이 기록 카드 이미지 6장

폴더 구조를 그대로 유지한 채 올려야 이미지와 영상이 보입니다.

[가장 쉬운 방법: Netlify Drop (무료)]
1. https://app.netlify.com/drop 에 접속합니다.
2. 압축을 푼 폴더 전체를 화면에 끌어다 놓습니다.
3. 바로 주소가 생깁니다. 회원가입 후 Site settings > Change site name에서
   주소 앞부분을 원하는 이름으로 바꿀 수 있습니다. (예: choi-leveldesign.netlify.app)

[GitHub Pages (무료)]
1. GitHub에서 <아이디>.github.io 이름으로 새 저장소를 만듭니다.
2. Add file > Upload files로 이 폴더 안의 파일과 assets 폴더를 모두 올립니다.
3. 몇 분 뒤 https://<아이디>.github.io 에서 열립니다.

[내 도메인 연결]
Netlify와 GitHub Pages 모두 설정의 Custom domain 메뉴에서 구입한 도메인을 연결할 수 있습니다.

[내용 고치기]
index.html을 메모장이나 VS Code로 열어 글자를 바로 고치면 됩니다.
이미지를 바꾸려면 assets/games 안의 파일을 같은 이름으로 덮어쓰세요.

[링크 미리보기 이미지]
카카오톡 등에서 링크 미리보기에 썸네일이 뜨게 하려면, 사이트 주소가 정해진 뒤
index.html 위쪽의 og:image 값을 전체 주소로 바꾸세요.
예: content="https://<내 사이트 주소>/assets/thumb.jpg"
