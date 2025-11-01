

import random
from aiogram import Bot, Dispatcher, executor, types
from aiogram.types import ReplyKeyboardMarkup, KeyboardButton

# Ваш токен бота
TOKEN = 8232023853:AAFxuZGqcgd53HH6YPIwPzaBxXRpfTybHYM

bot = Bot(token=TOKEN)
dp = Dispatcher(bot)

# Начальное состояние игрока
player_state = {
    'hp': 100,
    'level': 1,
    'world': None,
    'infection_stage': 0,
}

# Функция обновления состояния героя
def update_player_state(state_update):
    global player_state
    player_state.update(state_update)

# Функции проверки здоровья и заражения
def check_health():
    if player_state['hp'] <= 0 or player_state['infection_stage'] >= 3:
        return False
    else:
        return True

# Основной сценарий путешествия игрока
async def start_game(message: types.Message):
    # Стартовая сцена игры
    reply_markup = ReplyKeyboardMarkup(resize_keyboard=True, one_time_keyboard=False)
    reply_markup.add(KeyboardButton('Продолжить'))
    await bot.send_message(
        message.chat.id,
        'Добро пожаловать в загадочный мир!\nПеред вами древняя карта пяти миров.\nКаждый мир ждёт приключений.',
        reply_markup=reply_markup
    )

# Переход в новый мир
async def enter_world(world_name):
    reply_markup = ReplyKeyboardMarkup(resize_keyboard=True, one_time_keyboard=False)
    reply_markup.add(KeyboardButton('Исследовать'), KeyboardButton('Отдохнуть'))
    await bot.send_message(player_state['world'], f'Вы прибыли в {world_name}. Что будете делать?', reply_markup=reply_markup)

# Обработка основных действий игрока
@dp.message_handler()
async def handle_actions(message: types.Message):
    action = message.text.lower()
    current_world = player_state.get('world')
    
    if action == 'продолжить':
        await start_game(message)
        
    elif action == 'исследовать':
        event = random.choice(['найден гриб', 'атака монстра', 'заражение'])
        
        if event == 'найден гриб':
            update_player_state({'hp': max(0, player_state['hp'] - 20)})
            await bot.send_message(current_world, 'Вы нашли лечебный гриб!')
            
        elif event == 'атака монстра':
            damage = random.randint(10, 30)
            update_player_state({'hp': max(0, player_state['hp'] - damage)})
            await bot.send_message(current_world, f'Вас атаковал монстр и нанес {damage} урона.')
            
        elif event == 'заражение':
            infection_level = min(3, player_state['infection_stage'] + 1)
            update_player_state({'infection_stage': infection_level})
            await bot.send_message(current_world, f'Вы заразились чумой ({infection_level}/3)')
            
    elif action == 'отдохнуть':
        heal_amount = random.randint(10, 20)
        new_hp = min(100, player_state['hp'] + heal_amount)
        update_player_state({'hp': new_hp})
        await bot.send_message(current_world, f'Вы отдохнули и восстановили здоровье (+{heal_amount})')

# Запуск бота
if __name__ == '__main__':
    executor.start_polling(dp, skip_updates=True)
# # 


