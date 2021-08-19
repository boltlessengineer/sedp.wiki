# 개요

라즈베리파이 웹서버에서 푸시알림을 허용한 유저를 관리하는 기능, 정확히는 해당 기능에 관한 go module에 대해 다룹니다.

`/server/database` 폴더를 기준으로 작업합니다.

# 개발 언어

![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)

# 코드

## database.go

```go
// /server/database/database.go (line 1~9)
package database

import (
	"database/sql"
	"fmt"
	"log"

	_ "github.com/mattn/go-sqlite3"
)
```

[TODO] 코드 추가