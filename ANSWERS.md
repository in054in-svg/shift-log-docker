# תשובות – מבחן Docker: אריזת אפליקציה עם Redis, שבוע 9

**קישור ל־Repository ב־GitHub:** 
https://github.com/in054in-svg/shift-log-docker.git

**שם:** איתמר ניסנבוים

**איך ממלאים:**
- בכל שלב כותבים את **כל** הפקודות שהרצתם, לפי הסדר שבו הרצתם אותן.
- את `Dockerfile`, את `.dockerignore` ואת `compose.yaml` כותבים בתוך `shift-log/`, לא כאן.

---

## שלב 1 – תיקון ה־`Dockerfile`

**הפקודות שהרצתי:**
```powershell

```

---

## שלב 2 – `.dockerignore`

**הפקודות שהרצתי** (בנייה מחדש, ואז בדיקה של מה שנכנס ל־Image):
```docker build -t shift-log:1.0 .

```docker run --rm shift-log:1.0 ls

**הפלט של פקודת הבדיקה:**
```app
requirements.txt

```

---

## שלב 3 – הרצה ידנית עם רשת

**הפקודות שהרצתי** (רשת, Redis, השרת ושלוש הבדיקות):
```docker network create shift-net

```docker run -d --network shift-net -v redis-data:/data --name shift-redis redis:7.4

docker run -d --network shift-net -p 8080:8000 --env STATION_NAME=north --env REDIS_HOST=shift-redis --name shift-log shift-log:1.0

curl.exe http://localhost:8080/health

curl.exe -X POST "http://localhost:8080/entries?text=radio-check"

curl.exe http://localhost:8080/entries

**ההסבר – למה `REDIS_HOST` הוא לא `localhost`:**


---בגלל שהגישה היא מתוך הקונטיינר

## שלב 4 – החלפת Container

**הפקודות שהרצתי:**
```rm -f shift-log

```docker run -d --network shift-net -p 8080:8000 --env STATION_NAME=north --env REDIS_HOST=shift-redis --name shift-log shift-log:1.0

curl.exe http://localhost:8080/entries

**הפלט של `GET /entries` אחרי ההרצה מחדש:**
```

```[{"time":"2026-12-31T09:31:10+00:00","station":"north","text":"radio-check"}]

**ההסבר – למה הרשומה לא נמחקה:**


--- השרת שומר את הנתונים במסד נתונים של redis

## שלב 5 – `compose.yaml`

**הפקודות שהרצתי** (העלאה, ואחריה כל פקודות הבדיקה):
```docker container rm -f shift-log shift-redis

```docker compose up -d --build 

---docker compose ps

curl.exe http://localhost:8080/health

curl.exe http://localhost:8081/health

curl.exe -X POST "http://localhost:8081/entries?text=fuel-check"

curl.exe http://localhost:8081/entries

curl.exe http://localhost:8080/entries

## שלב 6 – פקודות Compose

```powershell
# 1 docker compose up -d --build

# 2 docker compose ps

# 3 docker logs -f shift-log-south-1

# 4 docker exec shift-log-redis-1 redis-cli LRANGE entries:south 0 -1

# 5 docker compose up -d --build

# 6 docker compose config

# 7 docker compose down

# 8 docker compose down -v

```

**הפלט של `GET /entries` ב־8081, אחרי משימה 7 והעלאה מחדש:**
```

```[{"time":"2026-12-31T10:18:07+00:00","station":"south","text":"fuel-check"}]
