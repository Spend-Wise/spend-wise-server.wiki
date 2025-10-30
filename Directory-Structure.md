```bash
fastapi_app/
├── app/
│   ├── __init__.py
│   ├── main.py                # Entry point: creates FastAPI app
│   ├── core/                  # Core config, settings, security, etc.
│   │   ├── __init__.py
│   │   ├── config.py          # Pydantic BaseSettings (env vars)
│   │   ├── security.py        # JWT/OAuth2 utils
│   │   └── logging_config.py  # Optional centralized logging setup
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py            # Dependencies (auth, db, etc.)
│   │   └── v1/                # Versioned API routers
│   │       ├── __init__.py
│   │       ├── endpoints/
│   │       └── router.py      # Combines endpoints into one router
│   ├── models/
│   │   └── __init__.py
│   ├── schemas/
│   │   └── __init__.py
│   │   
│   ├── services/              # Business logic (not API layer)
│   │   └── __init__.py
│   │
│   ├── db/
│   │   └── __init__.py
│   │
│   └── utils/
│
├── tests/
│    
├── .env
├── requirements.txt          
├── README.md
└── run.sh                     # (optional) startup script
```