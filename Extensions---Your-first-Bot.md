import random
import logging
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, MessageHandler, filters, CallbackContext, CallbackQueryHandler

# Включи логирование, чтобы видеть ошибки
logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s', level=logging.INFO
)
logger = logging.getLogger(__name__)

# Твой токен от BotFather
TOKEN = 8479574878:AAHVEOJjgGmOgqqnWQXkfjRXo44kcQnoBK8

# Списки с веселым контентом
JOKES = [
    "Программист звонит в библиотеку и спрашивает:— Здравствуйте, есть у вас книги по C++?— Да, конечно!— Тогда зарезервируйте для меня следующую...",
    "Почему программисты путают Хэллоуин и Рождество? Потому что Oct 31 == Dec 25!",
    "— Как называют программиста, который не боится работы? — Безработный.",
    "Пошли два программиста в магазин. Вдруг один другому: 'Смотри, дура!' — 'Где?!' — 'Вон, с сумкой StringBuffer''ов.'"
]

COMPLIMENTS = [
    "Сегодня ты просто заряжаешь всех позитивом! 💥",
    "Твоё чувство юмора — это суперсила! 😄",
    "С тобой в чате стало сразу веселее! 🎉",
    "На 80% ты состоишь из харизмы, и это факт! 🔥"
]

FACTS = [
    "Кряканье утки не создает эха. И никто не знает почему!",
    "Сердце креветки находится в ее голове.",
    "В среднем человек засыпает за семь минут.",
    "Мед никогда не портится. Археологи нашли мед в египетских гробницах, и он был съедобен."
]

# Команда /start
async def start(update: Update, context: CallbackContext) -> None:
    """Отправляет приветственное сообщение и показывает кнопки."""
    keyboard = [
        [InlineKeyboardButton("🎭 Расскажи анекдот", callback_data='joke')],
        [InlineKeyboardButton("💌 Скажи комплимент", callback_data='compliment')],
        [InlineKeyboardButton("🤯 Расскажи факт", callback_data='fact')],
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text(
        'Привет! Я твой веселый бот для чата! 🎊\n'
        'Можешь использовать кнопки ниже или просто написать что-нибудь в чат — вдруг я отвечу!',
        reply_markup=reply_markup
    )

# Обработчик нажатий на кнопки
async def button(update: Update, context: CallbackContext) -> None:
    """Обрабатывает нажатия на инлайн-кнопки."""
    query = update.callback_query
    await query.answer()  # Подтверждаем нажатие

    if query.data == 'joke':
        text = random.choice(JOKES)
    elif query.data == 'compliment':
        # Выбираем случайного пользователя для комплимента, если это групповой чат
        if update.effective_chat.type in ["group", "supergroup"]:
            text = f"{random.choice(COMPLIMENTS)} (адресовано всем! 😉)"
        else:
            text = random.choice(COMPLIMENTS)
    elif query.data == 'fact':
        text = random.choice(FACTS)
    else:
        text = "Что-то пошло не так..."

    await query.edit_message_text(text=text)

# Обработчик текстовых сообщений (триггеры)
async def handle_message(update: Update, context: CallbackContext) -> None:
    """Реагирует на текстовые сообщения в чате."""
    message_text = update.message.text.lower()
    response = None

    # Триггеры и ответы
    if any(word in message_text for word in ['привет', 'хай', 'здаров']):
        responses = ['И тебе привет!', 'Здравствуй!', 'Привет-привет! 👋']
        response = random.choice(responses)

    elif any(word in message_text for word in ['шутк', 'анекдот', 'пошути']):
        response = random.choice(JOKES)

    elif any(word in message_text for word in ['комплимент']):
        response = random.choice(COMPLIMENTS)

    elif any(word in message_text for word in ['факт', 'интересно']):
        response = random.choice(FACTS)

    elif any(word in message_text for word in ['кофе', 'чай']):
        response = "О, я тоже хочу! Но я бот, мне нельзя... только байты. 😢"

    elif '?' in message_text:
        responses = [
            "Безусловно! ✅",
            "В этом нет никаких сомнений. 👍",
            "Даже не думай! ❌",
            "Мой ответ — нет. 👎",
            "Спроси еще раз, я сосредоточился... на гифке с котиком.",
            "Да, но только если ты угостишь меня виртуальным печенькой. 🍪"
        ]
        response = random.choice(responses)

    # Пасхалка
    elif 'бот, ты тут?' in message_text:
        response = "Я всегда тут, в глубинах кода, наблюдаю... 👀 Шучу! Рад общению!"

    # Отправляем ответ, если он есть
    if response:
        # Иногда можно отвечать с небольшой задержкой, чтобы было естественнее
        # await asyncio.sleep(1)
        await update.message.reply_text(response)

# Обработка ошибок
async def error(update: Update, context: CallbackContext):
    """Логирует ошибки."""
    logger.warning('Update "%s" caused error "%s"', update, context.error)

def main() -> None:
    """Запускает бота."""
    # Создаем Application и передаем ему токен.
    application = Application.builder().token(TOKEN).build()

    # Обработчики команд
    application.add_handler(CommandHandler("start", start))
    application.add_handler(CommandHandler("joke", lambda u, c: u.message.reply_text(random.choice(JOKES))))
    application.add_handler(CommandHandler("compliment", lambda u, c: u.message.reply_text(random.choice(COMPLIMENTS))))
    application.add_handler(CommandHandler("fact", lambda u, c: u.message.reply_text(random.choice(FACTS))))

    # Обработчик нажатий на кнопки
    application.add_handler(CallbackQueryHandler(button))

    # Обработчик текстовых сообщений (должен быть после команд и кнопок)
    application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))

    # Обработчик ошибок
    application.add_error_handler(error)

    # Запускаем бота
    print("Бот запущен...")
    application.run_polling(allowed_updates=Update.ALL_TYPES)

if __name__ == '__main__':
    main()
# Пример отправки гифки
await update.message.reply_animation('https://media.giphy.com/media/example/giphy.gif')
pip install python-telegram-bot --upgrade