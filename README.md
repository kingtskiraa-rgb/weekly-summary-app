from fastapi import FastAPI, File, UploadFile, HTTPException
from fastapi.responses import HTMLResponse, FileResponse
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates
from typing import List, Dict, Any
import uvicorn
from datetime import datetime
import json
import os

# Import core modules
from core.processor import DataProcessor
from core.exporter import ReportExporter
from core.models import WeekSummary, UserSession

app = FastAPI(title="Week Summary System")

# Mount static files
app.mount("/static", StaticFiles(directory="web/static"), name="static")
templates = Jinja2Templates(directory="web/templates")

# User sessions (ใช้ dict แบบง่ายสำหรับ 2 users)
sessions: Dict[str, UserSession] = {}
MAX_FREE_USERS = 2

@app.get("/")
async def home():
    return HTMLResponse("""
    <html>
        <head>
            <title>Week Summary System</title>
            <style>
                body { font-family: Arial, sans-serif; margin: 40px; }
                .upload-area { 
                    border: 2px dashed #ccc; 
                    padding: 20px; 
                    text-align: center; 
                    margin: 20px 0;
                }
                button { 
                    background: #4CAF50; 
                    color: white; 
                    padding: 10px 20px; 
                    border: none; 
                    cursor: pointer;
                    margin: 5px;
                }
            </style>
        </head>
        <body>
            <h1>📊 Week Summary System</h1>
            <div class="upload-area">
                <form id="uploadForm" enctype="multipart/form-data">
                    <input type="file" id="dataFile" accept=".csv,.json,.xlsx" />
                    <button type="submit">Upload & Process</button>
                </form>
            </div>
            <div id="results"></div>
            <div id="exportOptions" style="display:none;">
                <h3>Export Options:</h3>
                <button onclick="exportFile('pdf')">📄 Export PDF</button>
                <button onclick="exportFile('jpg')">📷 Export JPG</button>
                <button onclick="exportFile('json')">📋 Export JSON</button>
            </div>
        </body>
    </html>
    """)

@app.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    """อัปโหลดและประมวลผลไฟล์ข้อมูล"""
    
    # ตรวจสอบจำนวน user
    if len(sessions) >= MAX_FREE_USERS:
        raise HTTPException(status_code=429, detail="ถึงขีดจำกัดผู้ใช้ฟรีแล้ว (2 คน)")
    
    # บันทึกไฟล์
    file_path = f"data/uploads/{datetime.now().timestamp()}_{file.filename}"
    os.makedirs(os.path.dirname(file_path), exist_ok=True)
    
    with open(file_path, "wb") as f:
        content = await file.read()
        f.write(content)
    
    # ประมวลผลข้อมูล
    processor = DataProcessor()
    summary = processor.process_file(file_path)
    
    # สร้าง session
    session_id = f"user_{len(sessions) + 1}"
    sessions[session_id] = UserSession(
        id=session_id,
        data=summary,
        created_at=datetime.now()
    )
    
    return {
        "status": "success",
        "session_id": session_id,
        "summary": summary
    }

@app.get("/export/{format}")
async def export_report(format: str, session_id: str):
    """Export รายงานในรูปแบบต่างๆ"""
    
    if session_id not in sessions:
        raise HTTPException(status_code=404, detail="Session not found")
    
    session = sessions[session_id]
    exporter = ReportExporter()
    
    if format == "pdf":
        file_path = exporter.to_pdf(session.data)
    elif format == "jpg":
        file_path = exporter.to_jpg(session.data)
    elif format == "json":
        file_path = exporter.to_json(session.data)
    else:
        raise HTTPException(status_code=400, detail="Unsupported format")
    
    return FileResponse(file_path, filename=f"weekly_summary.{format}")

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
