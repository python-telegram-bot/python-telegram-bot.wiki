import hashlib
import random
from telegram import Update
from telegram.ext import Updater, CommandHandler, CallbackContext

# Bot Token (Replace with your actual token)
BOT_TOKEN = "7999499315:AAF7aEYaRioXedSGfsMlftlIczy00pJJgag"

# Game settings
GRID_SIZE = 10
MINES_COUNT = 10
server_seed = "default_seed"  # Default seed

def generate_mine_positions(grid_size, mines_count, seed):
    hash_value = hashlib.sha256(seed.encode()).hexdigest()
    random.seed(int(hash_value, 16))

    positions = set()
    while len(positions) < mines_count:
        row = random.randint(0, grid_size - 1)
        col = random.randint(0, grid_size - 1)
        positions.add((row, col))
    
    return positions

def create_board(grid_size, mines):
    board = [["⬜" for _ in range(grid_size)] for _ in range(grid_size)]
    
    for row, col in mines:
        board[row][col] = "💣"
    
    for row in range(grid_size):
        for col in range(grid_size):
            if board[row][col] == "💣":
                continue
            mine_count = sum((r, c) in mines for r in range(row-1, row+2) for c in range(col-1, col+2)
                             if 0 <= r < grid_size and 0 <= c < grid_size)
            board[row][col] = str(mine_count) if mine_count > 0 else "⬜"
    
    return board

def board_to_text(board):
    return "\n".join([" ".join(row) for row in board])

def start(update: Update, context: CallbackContext):
    update.message.reply_text("Welcome to Minesweeper Bot! Use /setseed <seed> to change the seed and /board to generate a new board.")

def set_seed(update: Update, context: CallbackContext):
    global server_seed
    if context.args:
        server_seed = " ".join(context.args)
        update.message.reply_text(f"Server seed updated to: {server_seed}")
    else:
        update.message.reply_text("Usage: /setseed <new_seed>")

def send_board(update: Update, context: CallbackContext):
    mines = generate_mine_positions(GRID_SIZE, MINES_COUNT, server_seed)
    board = create_board(GRID_SIZE, mines)
    board_text = board_to_text(board)
    update.message.reply_text(f"🟦 Minesweeper Board 🟦\nSeed: {server_seed}\n{board_text}")

def main():
    updater = Updater(BOT_TOKEN, use_context=True)
    dp = updater.dispatcher

    dp.add_handler(CommandHandler("start", start))
    dp.add_handler(CommandHandler("setseed", set_seed))
    dp.add_handler(CommandHandler("board", send_board))

    updater.start_polling()
    updater.idle()

if __name__ == "__main__":
    main()