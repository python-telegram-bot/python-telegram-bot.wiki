import asyncio
import logging
import httpx 
import json
import os
from datetime import datetime, timedelta
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackContext

# ✅ BOT CONFIGURATION
BOT_TOKEN = "7464554074:AAHAj7pownrhjDl9Wi-MlV6IMTHe7dLIxdU"
OWNER_ID = 6679794718
CHANNEL_ID = -1002616950238
CHANNEL_INVITE_LINK = "https://t.me/Raushanofficiallike"

# ✅ FILE PATHS
VIP_USERS_FILE = "vip_users.json"
FREE_USERS_FILE = "free_users.json"
CONFIG_FILE = "bot_config.json"
ALLOWED_GROUPS_FILE = "allowed_groups.json"

# ✅ GLOBAL VARIABLES
admin_users = {OWNER_ID}
promotion_message = ""
massage_message = ""
upgrade_user = "raushanff"
API_TIMEOUT = 20
MAX_CONCURRENT_REQUESTS = 2
request_semaphore = asyncio.Semaphore(MAX_CONCURRENT_REQUESTS)

# ✅ LOGGING SETUP
logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO
)
logger = logging.getLogger(__name__)

ALLOWED_COMMANDS_FOR_NON_ADMINS = {"like", "check", "remain"}

# ✅ DATA HANDLING FUNCTIONS
def load_json_file(file_path, date_fields=None):
    try:
        if os.path.exists(file_path):
            with open(file_path, "r") as f:
                data = json.load(f)
                if date_fields:
                    for item_id, item_data in data.items():
                        for field in date_fields:
                            if field in item_data:
                                if field == "last_request_date":
                                    data[item_id][field] = datetime.strptime(
                                        item_data[field], "%Y-%m-%d"
                                    ).date()
                                else:
                                    data[item_id][field] = datetime.strptime(
                                        item_data[field], "%Y-%m-%d %H:%M:%S"
                                    )
                return data
        return {}
    except Exception as e:
        logger.error(f"Error loading {file_path}: {e}")
        return {}

def save_json_file(file_path, data, date_fields=None):
    try:
        data_to_save = {}
        for item_id, item_data in data.items():
            data_to_save[item_id] = item_data.copy()
            if date_fields:
                for field in date_fields:
                    if field in data_to_save[item_id]:
                        if field == "last_request_date":
                            data_to_save[item_id][field] = item_data[field].strftime("%Y-%m-%d")
                        else:
                            data_to_save[item_id][field] = item_data[field].strftime("%Y-%m-%d %H:%M:%S")
        
        with open(file_path, "w") as f:
            json.dump(data_to_save, f, indent=4)
    except Exception as e:
        logger.error(f"Error saving {file_path}: {e}")

# ✅ LOAD DATA
vip_users = load_json_file(VIP_USERS_FILE, ["expiry_date"])
free_users = load_json_file(FREE_USERS_FILE, ["last_request_date"])
config = load_json_file(CONFIG_FILE)
allowed_groups = load_json_file(ALLOWED_GROUPS_FILE, ["expiry_date", "last_request_date"])
promotion_message = config.get("promotion_message", "")
massage_message = config.get("massage_message", "")
upgrade_user = config.get("upgrade_user", "raushanff")

# ✅ AUTHORIZATION CHECKS
def is_authorized_user(user_id: int, command: str = None) -> bool:
    if user_id in admin_users:
        return True
    if command and command in ALLOWED_COMMANDS_FOR_NON_ADMINS:
        return True
    return False

def is_allowed_chat(update: Update, context: CallbackContext) -> bool:
    if update.effective_user.id == OWNER_ID:
        return True
    if update.effective_chat.type in ["group", "supergroup", "channel"]:
        return True
    return False

# ✅ API REQUEST
async def make_api_request(region: str, uid: str) -> dict:
    region = region.lower()
    api_url = f"https://jwt-aditya.vercel.app/{region}/{uid}?key=Yg&tc%DEuh6%Zc^8"
    
    try:
        async with request_semaphore:
            async with httpx.AsyncClient(timeout=API_TIMEOUT) as client:
                response = await client.get(api_url)
                return response.json()
    except httpx.TimeoutException:
        return {"status": 0, "message": "SERVER DOWN TRY AFTER SOMETIME"}
    except Exception as e:
        logger.error(f"API request error: {e}")
        return {"status": 0, "message": "An error occurred while processing your request"}

# ✅ COMMANDS
async def help_command(update: Update, context: CallbackContext) -> None:
    if not is_allowed_chat(update, context):
        return
        
    user_id = update.effective_user.id
    help_text = "📜 *Available Commands:*\n"
    help_text += (
        "\n👉 */like <region> <uid>* - Send likes to a Free Fire ID\n"
        "👉 */check* - Check your remaining requests\n"
        "👉 */remain* - Check group's remaining requests\n"
    )

    if str(user_id) in admin_users:
        help_text += (
            "\n👉 */addvip <user_id> <requests_per_day> <days>* - Add VIP user\n"
            "👉 */removevip <user_id>* - Remove VIP user\n"
        )

    if user_id in admin_users:
        help_text += (
            "\n👉 */setpromotion <message>* - Set promotion message\n"
            "👉 */setmassage <message>* - Set massage message\n"
            "👉 */setupgradeuser <username>* - Set upgrade contact\n"
            "👉 */allowgroup <group_id> <requests_per_day> <days>* - Allow group\n"
            "👉 */listvip* - List all VIP users\n"
            "👉 */listgroups* - List all allowed groups\n"
        )

    await update.message.reply_text(help_text, parse_mode="Markdown")

async def start(update: Update, context: CallbackContext) -> None:
    if not is_allowed_chat(update, context):
        return
        
    keyboard = [[InlineKeyboardButton("Join Channel", url=CHANNEL_INVITE_LINK)]]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text(
        "**WELCOME I AM A LIKE BOT I CAN INCREASE LIKES IN FREE FIRE 🔥\n\n"
        "To use this bot, you must join our channel:",
        parse_mode="Markdown",
        reply_markup=reply_markup
    )

async def remain_command(update: Update, context: CallbackContext) -> None:
    if not is_allowed_chat(update, context):
        return
        
    if update.message.chat.type not in ["group", "supergroup"]:
        await update.message.reply_text("❌ This command only works in groups!")
        return

    group_id = str(update.message.chat_id)
    if group_id not in allowed_groups:
        await update.message.reply_text(
            "❌ This group is not authorized to use the bot. Contact @raushanff to buy access.\n"
            "Join this group to use the bot: https://t.me/freelikegrup"
        )
        return
    
    group_data = allowed_groups[group_id]
    today = datetime.now().date()
    
    if group_data.get("last_request_date") != today:
        group_data["requests_used"] = 0
        group_data["last_request_date"] = today
        save_json_file(ALLOWED_GROUPS_FILE, allowed_groups, ["expiry_date", "last_request_date"])
    
    remaining = group_data["requests_per_day"] - group_data.get("requests_used", 0)
    expiry_date = group_data["expiry_date"].strftime("%Y-%m-%d")
    remaining_days = (group_data["expiry_date"] - datetime.now()).days
    
    await update.message.reply_text(
        f"📊 Group Request Status:\n"
        f"🔄 Remaining Requests Today: {remaining}\n"
        f"📅 Daily Limit: {group_data['requests_per_day']}\n"
        f"⏳ Group Access Expires: {expiry_date}\n"
        f"📆 Days Remaining: {remaining_days}"
    )

async def like_command(update: Update, context: CallbackContext) -> None:
    if not is_allowed_chat(update, context):
        return
        
    user_id = update.effective_user.id
    chat_id = update.effective_chat.id
    user_id_str = str(user_id)
    today = datetime.now().date()

    try:
        chat_member = await context.bot.get_chat_member(CHANNEL_ID, user_id)
        if chat_member.status not in ["member", "administrator", "creator"]:
            keyboard = [[InlineKeyboardButton("Join Channel", url=CHANNEL_INVITE_LINK)]]
            reply_markup = InlineKeyboardMarkup(keyboard)
            await update.message.reply_text(
                "❌ You must join our channel to use this command. Please join the channel and try again.",
                reply_markup=reply_markup
            )
            return
    except Exception as e:
        logger.error(f"Error checking channel membership: {e}")
        await update.message.reply_text("❌ Error checking channel membership.")
        return

    # Check group authorization
    if update.message.chat.type in ["group", "supergroup"]:
        group_id = str(chat_id)
        if group_id not in allowed_groups:
            await update.message.reply_text(
                "❌ This group is not authorized. Contact @raushanff to buy access.\n"
                "Join: https://t.me/freelikegrup"
            )
            return
        
        if allowed_groups[group_id]["expiry_date"] < datetime.now():
            del allowed_groups[group_id]
            save_json_file(ALLOWED_GROUPS_FILE, allowed_groups, ["expiry_date", "last_request_date"])
            await update.message.reply_text("❌ Group access has expired. Contact @raushanff.")
            return

        if allowed_groups[group_id].get("last_request_date") != today:
            allowed_groups[group_id]["requests_used"] = 0
            allowed_groups[group_id]["last_request_date"] = today
            save_json_file(ALLOWED_GROUPS_FILE, allowed_groups, ["expiry_date", "last_request_date"])

        if allowed_groups[group_id]["requests_used"] >= allowed_groups[group_id]["requests_per_day"]:
            await update.message.reply_text(
                f"❌ Group has reached daily limit ({allowed_groups[group_id]['requests_per_day']}). "
                "Contact @raushanff to upgrade."
            )
            return

    # Check user authorization
    if not is_authorized_user(user_id, "like"):
        await update.message.reply_text("NOT AVAL. FOR YOU")
        return

    # Check VIP status
    if user_id_str in vip_users:
        if vip_users[user_id_str]["expiry_date"] < datetime.now():
            del vip_users[user_id_str]
            save_json_file(VIP_USERS_FILE, vip_users, ["expiry_date"])
            await update.message.reply_text("❌ Your VIP status has expired to renew it contact @raushanff")
            return
        
        if vip_users[user_id_str].get("last_request_date") != today:
            vip_users[user_id_str]["successful_attempts"] = 0
            vip_users[user_id_str]["last_request_date"] = today
            save_json_file(VIP_USERS_FILE, vip_users, ["expiry_date", "last_request_date"])

        if vip_users[user_id_str]["successful_attempts"] >= vip_users[user_id_str]["requests_per_day"]:
            await update.message.reply_text("❌ You have reached your daily VIP request limit.")
            return

    # Check free user limits
    elif user_id not in admin_users:
        if user_id_str in free_users and free_users[user_id_str].get("last_request_date") == today:
            if free_users[user_id_str]["successful_attempts"] >= 1:
                await update.message.reply_text(
                    "❌ You have used your daily free request. Contact @raushanff for VIP access.\n\n"
                )
                return
        else:
            free_users[user_id_str] = {
                "successful_attempts": 0,
                "last_request_date": today
            }

    args = context.args
    if len(args) != 2:
        await update.message.reply_text("❌ Invalid format! Use: /like <region> <uid>")
        return

    region, uid = args
    msg = await update.message.reply_text("⏳ Processing your request...🔄")

    try:
        response_data = await make_api_request(region, uid)
        
        if response_data.get("error") == "Failed to retrieve initial player info.":
            await msg.edit_text(f"❌ Failed to get player {uid} in {region.upper()} server.")
            return

        if response_data.get("status") == 3:
            await msg.edit_text(
                f"❌ UID {uid} has already received its max amount of likes today.\n"
                f"🚫 Daily limit set by Garena (resets after 1:30 AM GMT)\n"
                f"⚠️ Please try again tomorrow or with a different UID."
            )
            return

        if response_data.get("status") == 2:
            await msg.edit_text(
                f"❌ UID {uid} is temporarily rate limited.\n"
                f"⏳ Please wait 1-2 hours before trying again.\n"
                f"⚠️ This is a Garena restriction, not a bot limitation."
            )
            return

        if response_data.get("status") == 1:
            response = response_data.get("response", {})
            final_msg = (
                f"✅ Like action completed!\n"
                f"👤 Player: {response.get('PlayerNickname', 'N/A')}\n"
                f"🆔 UID: {response.get('UID', 'N/A')}\n"
                f"📊 Level: {response.get('PlayerLevel', 'N/A')}\n"
                f"🤡 Before: {response.get('LikesbeforeCommand', 'N/A')}\n"
                f"🗿 After: {response.get('LikesafterCommand', 'N/A')}\n"
                f"🎉 Given by Bot: {response.get('LikesGivenByAPI', 'N/A')}\n"
                f"🔑 Requests Left: {response.get('KeyRemainingRequests', 'N/A')}\n"
                f"⏳ Key Expires At: {response.get('KeyExpiresAt', 'N/A')}"
            )
            
            # Update user counters
            if user_id_str in vip_users:
                vip_users[user_id_str]["successful_attempts"] += 1
                save_json_file(VIP_USERS_FILE, vip_users, ["expiry_date", "last_request_date"])
            elif user_id not in admin_users:
                free_users[user_id_str]["successful_attempts"] = 1
                free_users[user_id_str]["last_request_date"] = today
                save_json_file(FREE_USERS_FILE, free_users, ["last_request_date"])
            
            # Update group counters
            if update.message.chat.type in ["group", "supergroup"]:
                group_id = str(chat_id)
                allowed_groups[group_id]["requests_used"] += 1
                save_json_file(ALLOWED_GROUPS_FILE, allowed_groups, ["expiry_date", "last_request_date"])

            await msg.edit_text(final_msg)
            return

        else:
            final_msg = f"❌ Failed: {response_data.get('message', 'Unknown error')}"

        if promotion_message:
            final_msg += f"\n\n{promotion_message}"

        await msg.edit_text(final_msg)

    except Exception as e:
        logger.error(f"Error in like_command: {e}")
        await msg.edit_text("❌ An error occurred. Please try again later.")

async def check_requests(update: Update, context: CallbackContext) -> None:
    if not is_allowed_chat(update, context):
        return
        
    user_id = update.effective_user.id
    user_id_str = str(user_id)
    today = datetime.now().date()

    if not is_authorized_user(user_id, "check"):
        await update.message.reply_text("NOT AVAL. FOR YOU")
        return

    if user_id_str in vip_users:
        if vip_users[user_id_str]["expiry_date"] < datetime.now():
            del vip_users[user_id_str]
            save_json_file(VIP_USERS_FILE, vip_users, ["expiry_date"])
            await update.message.reply_text("❌ Your VIP status has expired.")
            return
            
        if vip_users[user_id_str].get("last_request_date") != today:
            vip_users[user_id_str]["successful_attempts"] = 0
            vip_users[user_id_str]["last_request_date"] = today
            save_json_file(VIP_USERS_FILE, vip_users, ["expiry_date", "last_request_date"])

        remaining_requests = vip_users[user_id_str]["requests_per_day"] - vip_users[user_id_str]["successful_attempts"]
        expiry_date = vip_users[user_id_str]["expiry_date"].strftime("%Y-%m-%d %H:%M:%S")
        await update.message.reply_text(
            f"📊 VIP Details:\n"
            f"🔄 Remaining Requests: {remaining_requests}\n"
            f"⏳ VIP Expiry Date: {expiry_date}\n"
            f"🚀 Daily Request Limit: {vip_users[user_id_str]['requests_per_day']}"
        )
    elif user_id in admin_users:
        await update.message.reply_text("🚀 Admin: Unlimited requests")
    else:
        remaining = 1 - free_users.get(user_id_str, {"successful_attempts": 0}).get("successful_attempts", 0)
        if free_users.get(user_id_str, {}).get("last_request_date") != today:
            remaining = 1
            
        keyboard = [[InlineKeyboardButton("Upgrade to VIP", url=f"https://t.me/{upgrade_user}")]]
        reply_markup = InlineKeyboardMarkup(keyboard)
        await update.message.reply_text(
            f"📊 Free User: {remaining} attempt(s) remaining today\n"
            f"Upgrade to VIP for more requests!",
            reply_markup=reply_markup
        )

async def add_vip(update: Update, context: CallbackContext) -> None:
    if not is_allowed_chat(update, context):
        return
        
    if not is_authorized_user(update.effective_user.id):
        await update.message.reply_text("NOT AVAL. FOR YOU")
        return

    args = context.args
    if len(args) != 3:
        await update.message.reply_text("❌ Usage: /addvip <user_id> <requests_per_day> <days>")
        return

    try:
        target_user_id = str(args[0])
        requests_per_day = int(args[1])
        days = int(args[2])

        vip_users[target_user_id] = {
            "expiry_date": datetime.now() + timedelta(days=days),
            "requests_per_day": requests_per_day,
            "successful_attempts": 0,
            "last_request_date": None
        }
        save_json_file(VIP_USERS_FILE, vip_users, ["expiry_date", "last_request_date"])
        await update.message.reply_text(f"✅ VIP added: {target_user_id}")
    except ValueError:
        await update.message.reply_text("❌ Invalid input")

async def remove_vip(update: Update, context: CallbackContext) -> None:
    if not is_allowed_chat(update, context):
        return
        
    if not is_authorized_user(update.effective_user.id):
        await update.message.reply_text("NOT AVAL. FOR YOU")
        return

    args = context.args
    if len(args) != 1:
        await update.message.reply_text("❌ Usage: /removevip <user_id>")
        return

    target_user_id = str(args[0])
    if target_user_id in vip_users:
        del vip_users[target_user_id]
        save_json_file(VIP_USERS_FILE, vip_users, ["expiry_date", "last_request_date"])
        await update.message.reply_text(f"✅ VIP removed: {target_user_id}")
    else:
        await update.message.reply_text(f"❌ User {target_user_id} is not a VIP")

async def list_vip(update: Update, context: CallbackContext) -> None:
    if not is_allowed_chat(update, context):
        return
        
    if update.effective_user.id not in admin_users:
        await update.message.reply_text("NOT AVAL. FOR YOU")
        return

    if not vip_users:
        await update.message.reply_text("❌ No VIP users")
        return

    vip_list = "📋 VIP Users:\n\n"
    for user_id, user_data in vip_users.items():
        expiry_date = user_data["expiry_date"].strftime("%Y-%m-%d %H:%M:%S")
        remaining_days = (user_data["expiry_date"] - datetime.now()).days
        used = user_data.get("successful_attempts", 0)
        vip_list += (
            f"👤 ID: {user_id}\n"
            f"📅 Expires: {expiry_date}\n"
            f"⏳ Days left: {remaining_days}\n"
            f"🔄 Daily limit: {user_data['requests_per_day']}\n"
            f"🔢 Used today: {used}\n"
            f"────────────────────\n"
        )

    await update.message.reply_text(vip_list)

async def list_groups(update: Update, context: CallbackContext) -> None:
    if not is_allowed_chat(update, context):
        retur