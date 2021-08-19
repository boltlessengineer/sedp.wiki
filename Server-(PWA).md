# 개요

라즈베리파이 웹서버에서 PWA 웹 앱을 서빙하는 부분을 다룹니다.

## 경로

`/server` 폴더를 기준으로 작업하며, `/client/*` 파일들을 `./../client/*` 경로로 불러옵니다.

# 개발 언어

![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white)

# 코드

## server.go

```go
// /server/server.go (line 15~17, 32~35)
func main() {
	fs := http.FileServer(http.Dir("../client"))
	http.Handle("/static/", http.StripPrefix("/static", fs))
	...
	if err := http.ListenAndServe(":8000", nil); err != nil {
		log.Fatalln(err.Error())
	}
}
```

[TODO] 코드 설명