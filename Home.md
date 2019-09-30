1. 목적: UTF-8 터미널에서 EUC-KR 인코딩이 포함된 소스코드 search 시 제대로 search도 되고 한글도 올바르게 출력되게 함
2. 소스 다운로드  
`$ go get -u github.com/yrpark99/the_platinum_searcher/...`
3. 빌드  
`$ go build -ldflags="-s -w" cmd/pt/main.go`
4. 시스템에 설치 예  
`$ mv main pt`  
`$ sudo chown root:root pt`  
`$ sudo mv pt /usr/bin/`
5. 실행 예  
`$ pt "string including hangul"`  
`$ pt -w "테스트"`
