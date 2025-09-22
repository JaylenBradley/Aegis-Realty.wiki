I can see the issue now. Looking at your .env file, your DATABASE_URL has channel_binding=require which is causing the connection error. Also, you have a function naming conflict in your user router.

1. Fix your .env file by removing the channel_binding parameter:
DATABASE_URL=postgresql+psycopg2://neondb_owner:npg_6KT9wStlGPHh@ep-dark-moon-ael43m83-pooler.c-2.us-east-2.aws.neon.tech/neondb?sslmode=require

FIREBASE_CREDENTIALS=aegis-realty-1d2a7-firebase-adminsdk-fbsvc-6944c3770c.json
GOOGLE_GENAI_KEY=AIzaSyAeO5cOvYMfh91b6oZIyqPuT_kLSRrPrto
RENTCAST_API_KEY=6d12b5dca0bc4e1f9fdfcdde5a6a8c3e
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