from telegram.ext import Updater, CommandHandler
import random

BOT_TOKEN = "6505410787:AAF3dlA3UPoXvfO6PWjGwJMi_HFj62NG4N4"

def start(update, context):
    update.message.reply_text("Bienvenue sur le bot Baccarat !\nTape /predict pour commencer.")

def predict(update, context):
    joueur = random.randint(40, 60)
    banquier = 100 - joueur
    update.message.reply_text(f"Prédiction Baccarat :\n\nJoueur : {joueur}%\nBanquier : {banquier}%")

def main():
    updater = Updater(BOT_TOKEN, use_context=True)
    dp = updater.dispatcher
    dp.add_handler(CommandHandler("start", start))
    dp.add_handler(CommandHandler("predict", predict))
    updater.start_polling()
    updater.idle()

if __name__ == "__main__":
    main()