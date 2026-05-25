# Architecture 

```bash
ai-reviewer-kimi/
├── cmd/api/main.go
├── go.mod
├── internal/
│   ├── domain/
│   │   ├── review.go
│   │   └── provider.go
│   ├── application/
│   │   └── review_usecase.go
│   ├── infrastructure/
│   │   ├── http/
│   │   │   ├── server.go
│   │   │   └── handlers/
│   │   │       └── review_handler.go
│   │   └── ai/
│   │       └── kimi_adapter.go
│   └── config/
│       └── config.go
├── pkg/
│   └── ulid/
│       └── ulid.go
└── .env.example
```