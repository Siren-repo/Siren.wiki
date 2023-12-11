## 배포 전략

<img width="721" alt="image" src="https://github.com/Siren-repo/Siren/assets/35358294/10e8e0ae-b02f-47af-9f09-db358dae5881">

## 테스트/빌드 자동화
1. 머지용 브랜치인 develop브랜치로 PR이 생성되거나 push 이벤트가 일어남
2. github actions에서 테스트, 빌드, 테스트 커버리지 리포트 생성 단계를 수행함 

## 배포 자동화
1. 배포용 브랜치인 main브랜치에 push 이벤트가 일어남 
2. github에서 webhook을 통해 jenkins가 설치된 서버로 요청 페이로드를 보냄
3. 요청을 수신한 jenkins가 해당 github repository로부터 최신 커밋 기준으로 clone을 받아옴
4. gradle 빌드 수행 
5. 생성된 jar파일을 운영서버에 publish over SSH 통신으로 전송하고 운영서버의 실행 배치를 백그라운드로 실행함
6.  운영서버는 갱신된 jar파일을 받고 배포서버가 명령한대로 새로운 프로세스를 실행

## 기술스택
- Github Actions: 코드 통합 시 자동 빌드 수행
- JACOCO: 코드 통합시 Test Coverage 리포트 생성 및 분석 도구
    - 리포트 파일 생성 위치: /build/reports/jacoco/test/jacocoTestReport.xml
    - 현재 설정한 테스트 커버리지 : 50 → 70으로 바뀔예정
- Jenkins: 배포 자동화 도구
- AWS EC2: 클라우드 기반 서버 구축