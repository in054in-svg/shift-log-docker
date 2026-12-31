FROM python:3.12-slim
# הוספה של slim
WORKDIR /app
# יצירת תיקיית עבודה לפני העתקה
COPY requirements.txt .
RUN pip install --no-cache -r requirements.txt
# העתקה של קובץ הדרישות והרצתו לפני העתקת שאר הקבצים
COPY app ./app
# העתקת תיקיית הקבצים לתוך תיקייה בתיקיית העבודה
EXPOSE 8000
CMD ["uvicorn", "app.main:app" ,"--host", "0.0.0.0", "--port", "8000"]
# שינוי הפקודה לרשימה והוספת
# "--host"
