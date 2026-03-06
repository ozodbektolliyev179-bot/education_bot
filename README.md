# education_bot
education_bot/
│
├── bot/
│   ├── main.py
│   ├── handlers/
│   │   ├── start.py
│   │   ├── student.py
│   │   ├── course.py
│   │   └── payment.py
│
├── db/
│   ├── database.py
│   └── queries.py
│
├── models/
│   ├── student.py
│   ├── teacher.py
│   ├── course.py
│   ├── group.py
│   └── payment.py
│
├── config.py
├── requirements.txt
└── README.md

Bot orqali bajariladigan asosiy funksiyalar:

Admin funksiyalari

course yaratish

teacher qo‘shish

group yaratish

lesson schedule qilish

Student funksiyalari

ro‘yxatdan o‘tish

kurslarni ko‘rish

groupga yozilish

to‘lov qilish

Oddiy start komandasi misoli:

from telegram import Update
from telegram.ext import CommandHandler, CallbackContext

def start(update: Update, context: CallbackContext):
    update.message.reply_text(
        "Education Center botga xush kelibsiz"
    )

Keyin botni ishga tushirish:

from telegram.ext import Application, CommandHandler
from handlers.start import start

app = Application.builder().token("TOKEN").build()

app.add_handler(CommandHandler("start", start))

app.run_polling()

Keyin database bilan ulash (PostgreSQL):

import psycopg2

conn = psycopg2.connect(
    dbname="education_db",
    user="postgres",
    password="1234",
    host="localhost"
)

Bot workflow odatda shunday bo‘ladi:

User /start bosadi

Bot rolini aniqlaydi (admin / student)

Menu chiqaradi

Tugmalar orqali buyruqlar ishlaydi

Masalan:

Student menu

📚 Kurslar
📝 Ro'yxatdan o'tish
💳 To'lovlar
📊 Mening kurslarim
