1. 목적: UTF-8 터미널에서 EUC-KR 인코딩이 포함된 소스코드 search 시 제대로 search도 되고 한글도 올바르게 출력되게 함
2. 빌드  
`$ go build cmd/pt/main.go`
3. 시스템에 설치 예  
`$ mv main pt`  
`$ sudo chown root:root pt`  
`$ sudo mv pt /usr/bin/`
4. 실행 예  
`$ pt "string including hangul"`  
`$ pt -w "테스트"`
