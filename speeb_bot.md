import logging
from telegram.ext import Updater, CommandHandler, MessageHandler, Filters

TOKEN = '6069138479:AAH_g_4DXxI5v--rMEiZxYdB-G0uXYq9ruY'

logging.basicConfig(level=logging.INFO)

def start(update, context):
    context.bot.send_message(chat_id=update.effective_chat.id, text='مرحبا!')

def main():
    updater = Updater(token=TOKEN, use_context=True)
    dispatcher = updater.dispatcher

    start_handler = CommandHandler('start', start)
    dispatcher.add_handler(start_handler)

    updater.start_polling()
    updater.idle()

if __name__ == '__main__':
    main()