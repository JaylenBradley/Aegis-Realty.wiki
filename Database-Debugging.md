I can see the issue now. Looking at your .env file, your DATABASE_URL has channel_binding=require which is causing the connection error. Also, you have a function naming conflict in your user router.

1. Fix your .env file by removing the channel_binding parameter:
DATABASE_URL=...
FIREBASE_CREDENTIALS=...
GOOGLE_GENAI_KEY=...
RENTCAST_API_KEY=...

---
2. Update backend/app/core/database.py for better connection handling:
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base
from .config import settings

engine = create_engine(
    settings.DATABASE_URL, 
    echo=True, 
    future=True,
    pool_pre_ping=True,
    pool_recycle=300
)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()