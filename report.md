# Docker Homework 1 - Отчёт

## 1. Исходный код приложения

**Файл:** `app/main.go`

```go
package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello from Docker! This is a Go web application running in a container.")
	})

	log.Println("Server starting on port 8080...")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}
```

## 2. Dockerfile

```dockerfile
# Базовый образ с Go 1.17
FROM cimg/go:1.17

# Рабочая директория внутри контейнера
WORKDIR /app

# Копирование исходного кода приложения
COPY app/ .

# Сборка Go-приложения
RUN go build -o server main.go

# Открытие порта 8080
EXPOSE 8080

# Команда запуска приложения
CMD ["./server"]
```

## 3. Команды сборки и запуска

### Сборка образа
```bash
docker build -t docker-hw1-app .
```

### Запуск контейнера
```bash
docker run -d -p 8081:8080 --name hw1-container docker-hw1-app
```

## 4. ID контейнера

```
164994bad0772dfcb686009f9c15ec9111c9ccf23c79f389f01f53e73d30f3e9
```

## 5. Список запущенных контейнеров

```
CONTAINER ID   IMAGE            COMMAND      CREATED         STATUS         PORTS                    NAMES
164994bad077   docker-hw1-app   "./server"   Up              0.0.0.0:8081->8080/tcp   hw1-container
```

## 6. Результат curl

```bash
$ curl http://localhost:8081
Hello from Docker! This is a Go web application running in a container.
```

## Структура проекта

```
docker-hw1/
├── app/
│   └── main.go      # Исходный код Go-приложения
├── Dockerfile       # Конфигурация Docker
└── report.md        # Отчёт (этот файл)
```
