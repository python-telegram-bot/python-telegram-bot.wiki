import sys
import asyncio
import logging
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QVBoxLayout,
QHBoxLayout, QTextEdit, QLineEdit, QPushButton,
QLabel, QStatusBar, QGroupBox, QGridLayout)
from PyQt5.QtCore import Qt, QThread, pyqtSignal
from PyQt5.QtGui import QFont
from telegram import Update, ReplyKeyboardMarkup
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes, CallbackQueryHandler

# Replace with your actual bot token
BOT_TOKEN = 8023891075:AAEh4nB0EOZt_NnYMbP3X049Uz6t9w8hDlA

# Set up logging
logging.basicConfig(
format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
level=logging.INFO
)

class BotWorker(QThread):
message_received = pyqtSignal(str)

def __init__(self, token):
super().__init__()
self.token = token
self.running = False

def run(self):
self.running = True
asyncio.run(self.start_bot())

async def start_bot(self):
# Create application
application = Application.builder().token(self.token).build()

# Add handlers
application.add_handler(CommandHandler("start", self.start_command))
application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, self.handle_message))

# Start polling
await application.initialize()
await application.start()
await application.updater.start_polling()

# Keep running until stopped
while self.running:
await asyncio.sleep(1)

await application.updater.stop()
await application.stop()
await application.shutdown()

def create_reply_keyboard(self):
# Create the custom keyboard with your buttons
keyboard = [
["🛒 BUY", "💰 STAKE"],
["🚀 UNSTAKE", "🎁 CLAIM STAKE VALUE"],
["🔑 CONNECT WALLET", "📜 COPY WALLET"],
["🔙 BACK", "🔗 INVITE FRIENDS"]
]
return ReplyKeyboardMarkup(keyboard, resize_keyboard=True)

async def start_command(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
reply_markup = self.create_reply_keyboard()
await update.message.reply_text(
"Welcome to the Crypto Bot! Choose an option:",
reply_markup=reply_markup
)
self.message_received.emit(f"User {update.effective_user.first_name} started the bot")

async def handle_message(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
user_message = update.message.text
user_name = update.effective_user.first_name

# Handle different button presses
responses = {
"🛒 BUY": "Redirecting to purchase options...",
"💰 STAKE": "Staking interface loading...",
"🚀 UNSTAKE": "Unstaking options displayed...",
"🎁 CLAIM STAKE VALUE": "Processing your claim request...",
"🔑 CONNECT WALLET": "Wallet connection interface opening...",
"📜 COPY WALLET": "Wallet address copied to clipboard!",
"🔙 BACK": "Returning to main menu...",
"🔗 INVITE FRIENDS": "Generating your referral link..."
}

response = responses.get(user_message, "I received your message, but I'm not sure how to handle it.")

await update.message.reply_text(response)
self.message_received.emit(f"{user_name}: {user_message}\nBot: {response}")

def stop(self):
self.running = False

class TelegramBotGUI(QMainWindow):
def __init__(self):
super().__init__()
self.bot_worker = None
self.initUI()

def initUI(self):
self.setWindowTitle('Crypto Telegram Bot Controller')
self.setGeometry(300, 300, 800, 600)

# Central widget
central_widget = QWidget()
self.setCentralWidget(central_widget)

# Main layout
main_layout = QHBoxLayout()
central_widget.setLayout(main_layout)

# Left panel for controls
left_panel = QWidget()
left_layout = QVBoxLayout()
left_panel.setLayout(left_layout)
left_panel.setMaximumWidth(300)

# Title
title = QLabel("Crypto Bot Control Panel")
title.setAlignment(Qt.AlignCenter)
title.setStyleSheet("font-size: 18px; font-weight: bold; margin: 10px; color: #2c3e50;")
title.setFont(QFont("Arial", 14, QFont.Bold))
left_layout.addWidget(title)

# Token input
token_group = QGroupBox("Bot Configuration")
token_layout = QVBoxLayout()
token_group.setLayout(token_layout)

token_label = QLabel("Bot Token:")
self.token_input = QLineEdit()
self.token_input.setPlaceholderText("Enter your bot token from BotFather")
self.token_input.setText(BOT_TOKEN)
token_layout.addWidget(token_label)
token_layout.addWidget(self.token_input)

# Control buttons
self.start_button = QPushButton("Start Bot")
self.start_button.setStyleSheet("QPushButton { background-color: #27ae60; color: white; }")
self.stop_button = QPushButton("Stop Bot")
self.stop_button.setStyleSheet("QPushButton { background-color: #e74c3c; color: white; }")
self.stop_button.setEnabled(False)

token_layout.addWidget(self.start_button)
token_layout.addWidget(self.stop_button)

left_layout.addWidget(token_group)

# Button preview
preview_group = QGroupBox("Button Preview")
preview_layout = QGridLayout()
preview_group.setLayout(preview_layout)

buttons = [
"🛒 BUY", "💰 STAKE",
"🚀 UNSTAKE", "🎁 CLAIM STAKE VALUE",
"🔑 CONNECT WALLET", "📜 COPY WALLET",
"🔙 BACK", "🔗 INVITE FRIENDS"
]

positions = [(i, j) for i in range(4) for j in range(2)]

for position, button in zip(positions, buttons):
btn = QPushButton(button)
btn.setStyleSheet("QPushButton { font-size: 10px; padding: 5px; }")
preview_layout.addWidget(btn, *position)

left_layout.addWidget(preview_group)
left_layout.addStretch()

# Right panel for logs
right_panel = QWidget()
right_layout = QVBoxLayout()
right_panel.setLayout(right_layout)

log_label = QLabel("Bot Activity Log:")
log_label.setStyleSheet("font-weight: bold;")
self.log_area = QTextEdit()
self.log_area.setReadOnly(True)
right_layout.addWidget(log_label)
right_layout.addWidget(self.log_area)

# Add panels to main layout
main_layout.addWidget(left_panel)
main_layout.addWidget(right_panel)

# Status bar
self.statusBar = QStatusBar()
self.setStatusBar(self.statusBar)
self.statusBar.showMessage("Not connected")

# Connect buttons
self.start_button.clicked.connect(self.start_bot)
self.stop_button.clicked.connect(self.stop_bot)

def start_bot(self):
token = self.token_input.text().strip()
if not token:
self.log_area.append("Please enter a valid bot token")
return

self.bot_worker = BotWorker(token)
self.bot_worker.message_received.connect(self.update_log)
self.bot_worker.start()

self.start_button.setEnabled(False)
self.stop_button.setEnabled(True)
self.token_input.setEnabled(False)
self.statusBar.showMessage("Bot running...")
self.log_area.append("Bot started successfully with custom buttons!")

def stop_bot(self):
if self.bot_worker:
self.bot_worker.stop()
self.bot_worker.wait()

self.start_button.setEnabled(True)
self.stop_button.setEnabled(False)
self.token_input.setEnabled(True)
self.statusBar.showMessage("Bot stopped")
self.log_area.append("Bot stopped")

def update_log(self, message):
self.log_area.append(message)

def closeEvent(self, event):
if self.bot_worker and self.bot_worker.isRunning():
self.bot_worker.stop()
self.bot_worker.wait()
event.accept()

if __name__ == '__main__':
app = QApplication(sys.argv)
window = TelegramBotGUI()
window.show()
sys.exit(app.exec_())