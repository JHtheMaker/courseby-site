# 공개용 사이트 배포 폴더 (GitHub Pages)

- index.html: 빌드된 사이트 한 장(템플릿의 `python3 build.py --site sites/public` 결과)
- .nojekyll: GitHub Pages가 파일을 그대로 내보내게 함
- robots.txt: 검색엔진 수집 허용
- 도메인을 정하면 `CNAME` 파일(도메인 한 줄)을 추가합니다.

공개 순서: 저장소를 만들고(비공개로 시작) 이 폴더를 올린 뒤, 공개할 준비가 되면 저장소를 공개로 바꾸고 Settings → Pages에서 main 브랜치 루트를 선택합니다.
