from telegram.ext import ApplicationBuilder, CommandHandler
import random

BOT_TOKEN = " Ton token
7694623632:AAFgLmK_ssUWMDmBCa2vXyNHoGySX7GlaZg
# Fonction de prédiction
def predict():
    joueur = random.randint(40, 60)
    banquier = 100 - joueur
    return joueur, banquier

# Commande /predict
async def predict_command(update, context):
    joueur, banquier = predict()
    message = f"Prédiction Baccarat :\n\nJoueur : {joueur}%\nBanquier : {banquier}%"
    await update.message.reply_text(message)

# Lancer le bot
async def main():
    app = ApplicationBuilder().token(BOT_TOKEN).build()
    app.add_handler(CommandHandler("predict", predict_command))
    print("Bot lancé.")
    await app.run_polling()

# Exécution
if __name__ == "__main__":
    import asyncio
    asyncio.run(main())