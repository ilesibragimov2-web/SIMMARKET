# SIMMARKET
 платформа продажи eSIM.

import os
import sqlite3
from telegram import (
    Update,
    ReplyKeyboardMarkup,
)
from telegram.ext import (
    Application,
    CommandHandler,
    MessageHandler,
    ContextTypes,
    ConversationHandler,
    filters,
)

TOKEN = os.getenv("BOT_TOKEN")
ADMIN_ID = 6033212661

OPERATOR, COUNTRY, CONFIRM = range(3)

db = sqlite3.connect("simmarket.db", check_same_thread=False)
db.execute("""
CREATE TABLE IF NOT EXISTS applications (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    operator TEXT,
    country TEXT,
    status TEXT
)
""")
db.commit()

menu = ReplyKeyboardMarkup(
    [
        ["📲 Сдать eSIM"],
        ["👤 Личный кабинет"],
        ["ℹ️ Информация"]
    ],
    resize_keyboard=True
)


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "🔵 Добро пожаловать в SIMMARKET!\n\n"
        "Платформа покупки и продажи eSIM.\n\n"
        "Выберите нужный раздел:",
        reply_markup=menu
    )


async def new_application(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Выберите оператора вашей eSIM:"
    )
    return OPERATOR


async def get_operator(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data["operator"] = update.message.text
    await update.message.reply_text(
        "Укажите страну, для которой выпущена eSIM:"
    )
    return COUNTRY


async def get_country(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data["country"] = update.message.text

    keyboard = ReplyKeyboardMarkup(
        [["✅ Подтверждаю", "❌ Отмена"]],
        resize_keyboard=True
    )

    await update.message.reply_text(
        "Подтвердите, что вы владелец eSIM "
        "или имеете право передать её для перепродажи "
        "в соответствии с правилами оператора.\n\n"
        "Активационные QR-коды и секретные ключи "
        "здесь не отправляйте.",
        reply_markup=keyboard
    )
    return CONFIRM


async def confirm(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.text != "✅ Подтверждаю":
        await update.message.reply_text(
            "Заявка отменена.",
            reply_markup=menu
        )
        return ConversationHandler.END

    user_id = update.effective_user.id
    operator = context.user_data["operator"]
    country = context.user_data["country"]

    cursor = db.execute(
        """INSERT INTO applications
        (user_id, operator, country, status)
        VALUES (?, ?, ?, ?)""",
        (user_id, operator, country, "Новая")
    )
    db.commit()

    application_id = cursor.lastrowid

    await context.bot.send_message(
        ADMIN_ID,
        f"🔔 НОВАЯ ЗАЯВКА SIMMARKET\n\n"
        f"Номер: #{application_id}\n"
        f"Пользователь: {user_id}\n"
        f"Оператор: {operator}\n"
        f"Страна: {country}\n"
        f"Статус: Новая"
    )

    await update.message.reply_text(
        f"✅ Заявка #{application_id} отправлена!\n"
        "Ожидайте рассмотрения.",
        reply_markup=menu
    )

    return ConversationHandler.END


async def cabinet(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id

    count = db.execute(
        "SELECT COUNT(*) FROM applications WHERE user_id = ?",
        (user_id,)
    ).fetchone()[0]

    await update.message.reply_text(
        f"👤 Личный кабинет\n\n"
        f"ID: {user_id}\n"
        f"Всего заявок: {count}\n"
        f"Баланс: 0 €"
    )


async def info(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "ℹ️ SIMMARKET\n\n"
        "Платформа для подачи заявок "
        "на передачу eSIM для перепродажи.\n"
        "Все заявки проходят проверку."
    )


async def cancel(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Действие отменено.",
        reply_markup=menu
    )
    return ConversationHandler.END


def main():
    if not TOKEN:
        raise RuntimeError("Не задан BOT_TOKEN")

    app = Application.builder().token(TOKEN).build()

    conversation = ConversationHandler(
        entry_points=[
            MessageHandler(
                filters.Regex("^📲 Сдать eSIM$"),
                new_application
            )
        ],
        states={
            OPERATOR: [
                MessageHandler(filters.TEXT & ~filters.COMMAND, get_operator)
            ],
            COUNTRY: [
                MessageHandler(filters.TEXT & ~filters.COMMAND, get_country)
            ],
            CONFIRM: [
                MessageHandler(filters.TEXT & ~filters.COMMAND, confirm)
            ],
        },
        fallbacks=[CommandHandler("cancel", cancel)]
    )

    app.add_handler(CommandHandler("start", start))
    app.add_handler(conversation)
    app.add_handler(MessageHandler(filters.Regex("^👤 Личный кабинет$"), cabinet))
    app.add_handler(MessageHandler(filters.Regex("^ℹ️ Информация$"), info))

    app.run_polling()


if __name__ == "__main__":
    main()
