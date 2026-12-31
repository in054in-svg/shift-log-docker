<div dir="rtl">

# מבחן מעשי ב־Docker – אריזת אפליקציה עם Redis, שבוע 9

## תיעוד רשמי

| נושא | כתובת |
|---|---|
| קובץ Dockerfile | <span dir="ltr">https://docs.docker.com/reference/dockerfile/</span> |
| ה־Build context והקובץ dockerignore | <span dir="ltr">https://docs.docker.com/build/concepts/context/</span> |
| הפקודה docker run | <span dir="ltr">https://docs.docker.com/reference/cli/docker/container/run/</span> |
| רשתות ב־Docker | <span dir="ltr">https://docs.docker.com/engine/network/</span> |
| הפקודה docker network create | <span dir="ltr">https://docs.docker.com/reference/cli/docker/network/create/</span> |
| נפחי אחסון (Volumes) | <span dir="ltr">https://docs.docker.com/engine/storage/volumes/</span> |
| שירותים בקובץ Compose | <span dir="ltr">https://docs.docker.com/reference/compose-file/services/</span> |
| ההגדרות build, ports ו־depends_on של שירות | <span dir="ltr">https://docs.docker.com/reference/compose-file/workload-spec/</span> |
| ההגדרות image, environment ו־volumes של שירות | <span dir="ltr">https://docs.docker.com/reference/compose-file/container-spec/</span> |
| נפחי אחסון בקובץ Compose | <span dir="ltr">https://docs.docker.com/reference/compose-file/volumes/</span> |
| רשת ב־Compose | <span dir="ltr">https://docs.docker.com/compose/how-tos/networking/</span> |
| הפקודות של docker compose | <span dir="ltr">https://docs.docker.com/reference/cli/docker/compose/</span> |

---

## הנחיות

- את המבחן פותרים בתוך התיקייה `shift-log`, וכל הפקודות רצות ממנה.
- את הקבצים שכותבים שמים בתוך התיקייה `shift-log`, ליד הקובץ `requirements.txt`.
- **כל פקודה שהרצתם** נכתבת בקובץ `ANSWERS.md`, תחת השלב שלה, לפי הסדר שבו הרצתם אותה. גם הפלטים וההסברים המבוקשים נכתבים שם.
- כל הקוד נכתב באנגלית.
- לפני שמתחילים, מריצים את הפקודה `docker version`, ובודקים שמופיעים בה שני החלקים: `Client` וגם `Server` בפלט.
- המבחן בנוי משישה שלבים. כל שלב נשען על השלב שלפניו. מסיימים שלב, בודקים שהוא עובד, ורק אז ממשיכים לשלב הבא.

---

## הרקע

תחנת שטח מנהלת יומן משמרת דרך שרת API קטן. השרת שומר את היומן ב־Redis, שהוא מסד נתונים שרץ כשרת נפרד. השרת עובד על המחשב של מי שכתב אותו. עכשיו צריך לארוז אותו ב־Docker, כך שכל תחנה תריץ אותו באותה צורה, עם שם תחנה משלה, ובלי לאבד את היומן כשמחליפים Container.

חבר צוות כבר התחיל לכתוב `Dockerfile`, אבל הטיוטה שלו לא עובדת.

אלה הקבצים בתיקייה:

<div dir="ltr">

```text
shift-log/
├── app/
│   ├── __init__.py
│   ├── main.py            # FastAPI object named "app", stores the log in Redis
│   └── __pycache__/
├── Dockerfile             # draft from a teammate - does NOT work (stage 1)
├── requirements.txt       # fastapi, uvicorn, redis (pinned versions)
├── tests/                 # tests for the developer
├── data/                  # a Redis dump from the developer's laptop
├── .venv/                 # local virtual environment
├── .env                   # local developer secret - must NOT enter the image
└── README.md
```

</div>

**איך מפעילים את השרת:** מתוך התיקייה שבה נמצאת החבילה `app`, בפקודה הזאת:

<div dir="ltr">

```text
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

</div>

**משתני הסביבה שהשרת קורא:**

| משתנה | מה הוא קובע | ערך ברירת המחדל |
|---|---|---|
| `STATION_NAME` | שם התחנה, שמופיע בכל תשובה | `unknown` |
| `REDIS_HOST` | השם של השרת שבו רץ Redis | `localhost` |
| `REDIS_PORT` | ה־Port של Redis | `6379` |

**הנתיבים של השרת:**

<div dir="ltr">

```text
GET  /health              ->  {"status":"ok","station":"<STATION_NAME>","redis":"ok"}
                              503 when Redis cannot be reached
POST /entries?text=...    ->  adds one entry to this station's log, returns it with 201
GET  /entries             ->  all the entries of this station
```

</div>

**מה צריך לדעת על Redis:** את Redis עוד לא למדתם, ואין צורך לכתוב לו קוד. מספיק לדעת את העובדות האלה:

| מה | הערך |
|---|---|
| ה־Image הרשמי | `redis:7.4` |
| ה־Port שבו Redis מאזין בתוך ה־Container | `6379` |
| התיקייה שבה Redis שומר את הנתונים בתוך ה־Container | <code dir="ltr">/data</code> |
| כל תחנה שומרת את היומן שלה במפתח נפרד | `entries:north`, ‏`entries:south` |

---

## שלב 1 – תיקון ה־Dockerfile

זו הטיוטה של חבר הצוות, שנמצאת בקובץ `shift-log/Dockerfile`:

<div dir="ltr">

```dockerfile
FROM python:3.12
COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt
EXPOSE 8000
CMD uvicorn app.main:app --port 8000
```

</div>

הטיוטה נבנית, אבל ה־Image שהיא יוצרת לא עובד כמו שצריך. כותבים את הקובץ מחדש, באותו מקום, כך שהוא יבנה Image בשם `shift-log:1.0`, עם הדרישות האלה:
- הבסיס הוא `python:3.12-slim` ולא גרסה אחרת.
- שינוי בקוד שבתיקייה `app` **לא** גורם להתקנה מחדש של החבילות.
- ההתקנה של pip נעשית בלי Cache.
- ב־Image נמצאים רק הקובץ `requirements.txt` והחבילה `app`, במבנה המקורי שלה.
- השרת נגיש מחוץ ל־Container, ב־Port 8000.
- פקודת ההפעלה כתובה ב־Exec form, כלומר כרשימה ולא כמחרוזת:

<div dir="ltr">

```dockerfile
CMD ["program", "arg1", "arg2"]
```

</div>

- ליד כל שורה ששיניתם או הוספתם, כותבים הערה קצרה באנגלית: מה היה שגוי בטיוטה.

---

## שלב 2 – קובץ dockerignore

- כותבים קובץ <code dir="ltr">.dockerignore</code>, כך שהדברים האלה לא ייכנסו ל־Build context:

<div dir="ltr">

```text
.env    .venv    tests    data    every __pycache__ folder, at any depth
```

</div>

- בונים את ה־Image מחדש.
- כותבים ב־`ANSWERS.md` את הפקודה שבעזרתה בדקתם מה נכנס בפועל לתיקייה <code dir="ltr">/app</code> שבתוך ה־Image, ומצרפים את הפלט שלה.

---

## שלב 3 – הרצה ידנית עם רשת

בשלב הזה מריצים את השרת ואת Redis בשני Containers נפרדים, עם `docker run`. כדי שהשרת יוכל לפנות ל־Redis לפי שם, שניהם מחוברים לאותה רשת.

**3א – רשת**
- יוצרים רשת בשם `shift-net` במחשב.

**3ב – Redis**
- מריצים Container בשם `shift-redis`, ברקע, מה־Image `redis:7.4` הרשמי.
- הוא מחובר לרשת `shift-net` משלב 3א.
- הנתונים שלו נשמרים ב־Named Volume בשם `redis-data`, שמחובר בתיקייה של Redis.
- **לא** מפרסמים לו Port. רק השרת צריך לגשת אליו, דרך הרשת.

**3ג – השרת**
- מריצים Container בשם `shift-log`, ברקע, מה־Image `shift-log:1.0` משלב 2.
- הוא מחובר לרשת `shift-net` משלב 3א.
- הוא נגיש מהמחשב בכתובת `http://localhost:8080` מהדפדפן.
- שם התחנה הוא `north` בתוך משתנה הסביבה.
- הערך של `REDIS_HOST` הוא שם ה־Container של Redis.

**בדיקה:**

<div dir="ltr">

```powershell
curl.exe http://localhost:8080/health
# {"status":"ok","station":"north","redis":"ok"}

curl.exe -X POST "http://localhost:8080/entries?text=radio-check"
# returns the new entry

curl.exe http://localhost:8080/entries
# shows radio-check
```

</div>

אם מתקבל `503`, השרת לא מצליח להגיע ל־Redis. בודקים ששני ה־Containers מחוברים לאותה רשת, ושהערך של `REDIS_HOST` נכון.

**הסבירו** ב־`ANSWERS.md`, במשפט אחד: למה הערך של `REDIS_HOST` הוא לא `localhost` במקרה הזה?

---

## שלב 4 – החלפת Container

- מוחקים **רק** את ה־Container בשם `shift-log`, ומריצים אותו שוב באותה פקודה משלב 3ג. ה־Container של Redis ממשיך לרוץ.
- מריצים שוב את `curl.exe http://localhost:8080/entries` ובודקים שהרשומה `radio-check` עדיין שם.
- מצרפים ב־`ANSWERS.md` את הפלט של הבדיקה.
- **הסבירו** ב־`ANSWERS.md`, במשפט אחד: למה הרשומה לא נמחקה עם ה־Container של השרת?
- בסוף השלב מוחקים את שני ה־Containers, `shift-log` ו־`shift-redis`. הם תופסים שמות ו־Port, שצריך בשלב הבא.

---

## שלב 5 – קובץ compose.yaml

עכשיו יש שתי תחנות, צפון ודרום, ושתיהן שומרות את היומן באותו Redis. במקום להריץ כמה פקודות `docker run` ארוכות, כותבים קובץ אחד שמריץ הכול.

יוצרים את הקובץ `compose.yaml` בתוך התיקייה `shift-log`, עם שלושה שירותים:

| מה מגדירים | השירות `redis` | השירות `north` | השירות `south` |
|---|---|---|---|
| מאיפה מגיע ה־Image | מה־Image `redis:7.4` הרשמי | נבנה מהתיקייה הנוכחית | נבנה מהתיקייה הנוכחית |
| ה־Port במחשב | אין, לא מפרסמים | 8080 | 8081 |
| ה־Port בתוך ה־Container | 6379 | 8000 | 8000 |
| המשתנה `STATION_NAME` | אין | `north` | `south` |
| המשתנה `REDIS_HOST` | אין | `redis` | `redis` |
| ה־Named Volume | `redis-data`, מחובר ב־<code dir="ltr">/data</code> | אין | אין |
| עולה רק אחרי השירות | אין | `redis` | `redis` |

**עזרה:**
- בקובץ יש שני חלקים ברמה העליונה, ללא הזחה: `services` ו־`volumes`. אלה שמות החלקים.
- את השירותים כותבים בתוך החלק `services`, וכל מה ששייך לשירות כותבים בהזחה מתחת לשם שלו.
- ב־Compose לא צריך ליצור רשת. Compose יוצר רשת אחת לכל השירותים בקובץ, וכל שירות נגיש לפי **השם שלו**. בגלל זה הערך של `REDIS_HOST` הוא `redis` ולא שם אחר.
- את הסדר "עולה רק אחרי" כותבים בהגדרה `depends_on` בתוך השירות.
- ה־Named Volume נכתב **בשני מקומות**: בתוך השירות `redis`, וגם ברשימה של החלק `volumes` בסוף הקובץ.
- הסדר ב־`ports` וב־`volumes` זהה לסדר ב־`docker run`: קודם הצד של המחשב, ואחרי הנקודתיים הצד של ה־Container.
- הזחה ב־YAML נכתבת ברווחים בלבד, ולא בטאבים.
- Compose מוסיף לשם של ה־Volume את שם התיקייה. לכן ב־`docker volume ls` יופיע השם `shift-log_redis-data` ברשימה. זה תקין.

**בדיקה:**

<div dir="ltr">

```powershell
docker compose up -d --build
docker compose ps
# three services: redis, north and south, all "Up"
# only north and south show a port on 0.0.0.0

curl.exe http://localhost:8080/health
# {"status":"ok","station":"north","redis":"ok"}

curl.exe http://localhost:8081/health
# {"status":"ok","station":"south","redis":"ok"}

curl.exe -X POST "http://localhost:8081/entries?text=fuel-check"

curl.exe http://localhost:8081/entries
# shows fuel-check

curl.exe http://localhost:8080/entries
# does NOT show fuel-check: north has its own key in Redis
```

</div>

---

## שלב 6 – פקודות Compose

כותבים ב־`ANSWERS.md` פקודה אחת לכל משימה, לפי המספור. כל הפקודות רצות מתוך התיקייה `shift-log`.
1. להעלות את כל המערכת ברקע, כולל בנייה של ה־Image.
2. לראות אילו שירותים רצים, ובאיזה מצב.
3. לעקוב בזמן אמת אחרי הלוגים של השירות `south` בלבד.
4. להריץ בתוך השירות `redis` את הפקודה הבאה, שמציגה את היומן של תחנת הדרום ישירות מ־Redis:

<div dir="ltr">

```text
redis-cli LRANGE entries:south 0 -1
```

</div>

5. שיניתם את הקובץ `app/main.py`, ורוצים שהתחנות ירוצו עם הקוד החדש.
6. לראות את הקובץ `compose.yaml` כפי ש־Compose מבין אותו.
7. לעצור ולמחוק את כל המערכת, **ולשמור** את היומנים.
8. לעצור ולמחוק את כל המערכת, **וגם** את היומנים.

אחרי משימה 7 מריצים `docker compose up -d` שוב, ובודקים ב־`curl.exe http://localhost:8081/entries` שהרשומה `fuel-check` עדיין שם. מצרפים את הפלט ב־`ANSWERS.md`.

---

## מה מגישים

מגישים ארבעה קבצים:

| הקובץ | השלב |
|---|---|
| הקובץ `shift-log/Dockerfile`, מתוקן, עם הערות ליד השורות ששיניתם | שלב 1 |
| הקובץ `shift-log/.dockerignore` | שלב 2 |
| הקובץ `shift-log/compose.yaml` | שלב 5 |
| הקובץ `ANSWERS.md`, מלא: כל הפקודות לפי סדר השלבים, הפלטים וההסברים | שלבים 2 עד 6 |

**קישור ל־GitHub:** בנוסף לקבצים, מעלים את הפתרון ל־Repository ב־GitHub:
- יוצרים Repository חדש בשם `shift-log-docker` בחשבון שלכם.
- מעלים אליו את כל התיקייה `shift-log`, כולל שלושת הקבצים שכתבתם, וגם את הקובץ `ANSWERS.md` שלכם.
- הקובץ <code dir="ltr">.env</code> והתיקייה <code dir="ltr">.venv</code> **לא** עולים ל־GitHub. כותבים אותם בקובץ <code dir="ltr">.gitignore</code> לפני ה־commit הראשון.
- ה־Repository צריך להיות ציבורי, כדי שהמרצה יוכל לפתוח אותו.
- את הקישור ל־Repository כותבים בשורה הראשונה של הקובץ `ANSWERS.md`, במקום המסומן.
- הקוד ב־GitHub צריך להיות זהה לקבצים שהגשתם.

**לפני ההגשה:**
- אל תשנו את הקוד שבתיקייה `app` ואת הקובץ `requirements.txt`.
- ודאו שהפקודה `docker compose up -d --build` מתוך `shift-log` מעלה את כל המערכת בלי שום שינוי.
- ודאו שהקובץ `ANSWERS.md` נשמר.

---

**בהצלחה!**

</div>
