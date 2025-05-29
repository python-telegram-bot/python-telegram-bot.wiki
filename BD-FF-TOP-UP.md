from telegram import InlineKeyboardButton, InlineKeyboardMarkup, Update
from telegram.ext import (
    ApplicationBuilder, CommandHandler, CallbackQueryHandler,
    MessageHandler, ContextTypes, ConversationHandler, filters
)

TOKEN = '8180423040:AAHUbZs5xWFeN7FdMInYVDpQevhpjKw1N8E'

ASK_UID = 1
user_data_dict = {}

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("💎 অর্ডার", callback_data='order')],
        [InlineKeyboardButton("📞 সাপোর্ট", callback_data='support')],
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text(
        "🎮 স্বাগতম Free Fire Diamond Bot-এ!\nনিচের অপশন থেকে বেছে নিন:",
        reply_markup=reply_markup
    )

async def button(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    if query.data == 'order':
        await query.edit_message_text("🆔 দয়া করে আপনার Free Fire UID লিখুন:")
        return ASK_UID

    elif query.data == 'support':
        keyboard = [[InlineKeyboardButton("🔙 ব্যাক", callback_data='home')]]
        support_info = (
            "📞 সাপোর্ট:\n"
            "📧 Email: alahishak0@gmail.com\n"
            "📱 মোবাইল: 01931650747\n"
            "⏰ সকাল ৯টা - রাত ১০টা"
        )
        await query.edit_message_text(support_info, reply_markup=InlineKeyboardMarkup(keyboard))
        return ConversationHandler.END

    elif query.data == 'home':
        keyboard = [
            [InlineKeyboardButton("💎 অর্ডার", callback_data='order')],
            [InlineKeyboardButton("📞 সাপোর্ট", callback_data='support')],
        ]
        await query.edit_message_text("🏠 হোমে ফিরে এসেছেন:", reply_markup=InlineKeyboardMarkup(keyboard))
        return ConversationHandler.END

async def ask_uid(update: Update, context: ContextTypes.DEFAULT_TYPE):
    uid = update.message.text
    user_id = update.message.from_user.id

    user_data_dict[user_id] = {'uid': uid}

    price_list = (
        "💎 ডায়মন্ড প্রাইস লিস্ট:\n\n"
        "💠 100💎 = 95৳\n"
        "💠 220💎 = 190৳\n"
        "💠 530💎 = 475৳\n"
        "💠 1080💎 = 950৳\n"
        "💠 2200💎 = 1890৳\n"
        "💠 5600💎 = 4700৳\n\n"
        "📲 পেমেন্ট নাম্বার:\n"
        "📌 বিকাশ/নগদ: 01924805752\n\n"
        f"✅ পেমেন্ট করার পর এই UID-এ ডায়মন্ড দেওয়া হবে: {uid}\n\n"
        "📤 এখন আপনি পেমেন্টের স্ক্রিনশট ও পরিমাণ পাঠান।"
    )

    await update.message.reply_text(price_list)
    return ConversationHandler.END

async def cancel(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("❌ অর্ডার বাতিল হয়েছে।")
    return ConversationHandler.END

def main():
    app = ApplicationBuilder().token(TOKEN).build()

    conv_handler = ConversationHandler(
        entry_points=[CallbackQueryHandler(button)],
        states={
            ASK_UID: [MessageHandler(filters.TEXT & ~filters.COMMAND, ask_uid)],
        },
        fallbacks=[CommandHandler('cancel', cancel)],
    )

    app.add_handler(CommandHandler("start", start))
    app.add_handler(conv_handler)

    app.run_polling()

if __name__ == '__main__':
    main()