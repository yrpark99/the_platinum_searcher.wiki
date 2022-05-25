1. 목적: UTF-8 터미널에서 EUC-KR 인코딩이 포함된 소스코드 search 시 제대로 search도 되고 한글도 올바르게 출력되게 함
2. 소스 다운로드
   ```shell
   $ git clone https://github.com/yrpark99/the_platinum_searcher.git
   $ cd the_platinum_searcher/
   ```
1. 모듈 세팅
   ```shell
   $ go mod init
   $ go mod tidy
   ```
1. 빌드
   ```shell
   $ go build -ldflags="-s -w" cmd/pt/main.go
   ```
1. 시스템에 설치 예
   ```shell
   $ mv main pt
   $ sudo chown root:root pt
   $ sudo mv pt /usr/bin/
   ```
1. 실행 예
   ```shell
   $ pt "string including hangul"
   $ pt -w "테스트"
   ```
