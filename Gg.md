import asyncio
import aiohttp
import datetime
import pytz
import nest_asyncio
import logging
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

# ========= CONFIG ==========
BOT_TOKEN = "8035431265:AAEv-KI3IQOys66MzUlt88-qAv2JZpk4hcc"
OWNER_ID = 6370963374  # 👑 Owner ID
ADMIN_IDS = [6370963374]  # 👑 Admin IDs (initially only owner)
ALLOWED_GROUPS = [-1003945759984]  # ✅ Only these groups can use bot
ALLOWED_USERS = []  # ✅ Specific users who can use bot (even if not in group)
DEFAULT_GROUP_ID = -1003945759984  # Main group ID
DEVELOPER_TAG = "@AutoNitin"   # ⚡ Your username or brand tag
API_URL_TEMPLATE = "https://pnx20-like.vercel.app/like?uid={uid}&region=ind&key=PNX"

# ========= STATE ==========
VIP_USERS = {}  # tg_id -> set of uids
autolike_tasks = []  # [{uid, region, days, remaining, group_id, user_notify_id, added_by}]
tasks_lock = asyncio.Lock()
custom_time = {"hour": 5, "minute": 0}  # Default time: 5:00 AM IST
MAINTENANCE_MODE = False  # Maintenance mode on/off
USERNAME_CACHE = {}  # Store username by user_id: {user_id: username}

# ========= LOGGING ==========
logging.basicConfig(level=logging.INFO)
log = logging.getLogger("AutoLikeBot")

# ========= HELPERS ==========
def is_owner(user_id: int) -> bool:
    return user_id == OWNER_ID

def is_admin(user_id: int) -> bool:
    return user_id in ADMIN_IDS

def is_allowed_user(user_id: int) -> bool:
    """Check if user is allowed to use bot"""
    return user_id in ALLOWED_USERS or is_admin(user_id) or is_owner(user_id)

async def is_allowed_chat(update: Update) -> bool:
    """Check if chat is allowed to use bot"""
    chat_id = update.effective_chat.id
    chat_type = update.effective_chat.type
    
    # Private chat check
    if chat_type == "private":
        return is_allowed_user(update.effective_user.id)
    
    # Group/supergroup check
    return chat_id in ALLOWED_GROUPS

def restrict_access():
    """Decorator to restrict command access"""
    def decorator(func):
        async def wrapper(update: Update, context: ContextTypes.DEFAULT_TYPE):
            # Maintenance check for all users
            if MAINTENANCE_MODE and not is_admin(update.effective_user.id):
                maintenance_msg = (
                    "🔧 <b>Bot is under maintenance!</b>\n\n"
                    "We're currently performing some updates.\n"
                    "Please try again later.\n\n"
                    "For updates join: https://t.me/AutoNitinff\n"
                    "✨━━━━━━━━━━━━━━━✨"
                )
                return await update.message.reply_text(maintenance_msg, parse_mode="HTML")
            
            # Check if chat/user is allowed
            if not await is_allowed_chat(update):
                not_allowed_msg = (
                    "🚫 <b>Access Denied!</b>\n\n"
                    "This bot can only be used in authorized groups.\n"
                    "Or by specific users.\n\n"
                    f"Contact {DEVELOPER_TAG} for access.\n"
                    "✨━━━━━━━━━━━━━━━✨"
                )
                return await update.message.reply_text(not_allowed_msg, parse_mode="HTML")
            
            return await func(update, context)
        return wrapper
    return decorator

def admin_only(func):
    """Decorator for admin-only commands"""
    async def wrapper(update: Update, context: ContextTypes.DEFAULT_TYPE):
        if not is_admin(update.effective_user.id):
            return await update.message.reply_text("⛔ You are not authorized!")
        return await func(update, context)
    return wrapper

def owner_only(func):
    """Decorator for owner-only commands"""
    async def wrapper(update: Update, context: ContextTypes.DEFAULT_TYPE):
        if not is_owner(update.effective_user.id):
            return await update.message.reply_text("⛔ Only owner can use this command!")
        return await func(update, context)
    return wrapper

async def get_username(update: Update) -> str:
    """Get username with fallback"""
    user = update.effective_user
    if user.username:
        username = f"@{user.username}"
    elif user.first_name:
        username = user.first_name
    else:
        username = f"User_{user.id}"
    
    # Cache the username
    USERNAME_CACHE[user.id] = username
    return username

def get_username_from_id(user_id: int) -> str:
    """Get username from ID with fallback"""
    if user_id in USERNAME_CACHE:
        return USERNAME_CACHE[user_id]
    return f"User_{user_id}"

def next_run_time(hour: int, minute: int):
    tz = pytz.timezone("Asia/Kolkata")
    now = datetime.datetime.now(tz)
    next_run = now.replace(hour=hour, minute=minute, second=0, microsecond=0)
    if now >= next_run:
        next_run += datetime.timedelta(days=1)
    return next_run, round((next_run - now).total_seconds() / 3600, 1)

def format_schedule_message():
    next_run, hours_wait = next_run_time(custom_time["hour"], custom_time["minute"])
    total_entries = len(autolike_tasks)
    return (
        "✨━━━━━━━━━━━━━━━✨\n"
        "⏰ <b>Next Auto-Like Batch</b>\n"
        f"📅 <b>{next_run.strftime('%d %B %Y %I:%M %p IST')}</b>\n"
        f"⏳ Waiting <b>{hours_wait} hours</b>\n"
        f"📊 Total entries now: <b>{total_entries}</b>\n"
        "✨━━━━━━━━━━━━━━━✨"
    )

# ========= START ==========
@restrict_access()
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    username = await get_username(update)
    
    # Show admin badge if admin
    role = ""
    if is_owner(user.id):
        role = "👑 Owner"
    elif is_admin(user.id):
        role = "⚡ Admin"
    
    welcome_text = (
        "✨━━━━━━━━━━━━━━━✨\n"
        "🎉 <b>WELCOME TO AGAJAYOFFICIAL AUTO-LIKE BOT</b> 🎉\n"
        "✨━━━━━━━━━━━━━━━✨\n\n"
        f"Hello, <b>{user.first_name}</b>! 👋\n"
        f"Username: {username}\n"
        f"User ID: <code>{user.id}</code>\n"
        f"{role}\n\n"
        "This bot gives daily auto-likes at the configured time.\n\n"
        "💰 <b>PRICING PLANS</b>:\n"
        "• 80 Rs - 30 days\n"
        "• 120 Rs - 60 days\n"
        "• 180 Rs - 90 days\n"
        "• 240 Rs - 120 days\n\n"
        f"📞 <b>Contact:</b> {DEVELOPER_TAG}\n"
        "✨━━━━━━━━━━━━━━━✨"
    )
    keyboard = [[InlineKeyboardButton("📢 Join Channel", url="https://t.me/AutoNitinff")]]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text(welcome_text, parse_mode="HTML", reply_markup=reply_markup)

# ========= VIP LIST ==========
@admin_only
async def viplist(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not VIP_USERS:
        return await update.message.reply_text("❌ No VIP users found.")
    msg = "👑 VIP USERS LIST 👑\n━━━━━━━━━━━━━━━━━\n"
    for tg_id, uids in VIP_USERS.items():
        username = get_username_from_id(tg_id)
        msg += f"User: {username} (ID: {tg_id})\n"
        for uid in uids:
            msg += f"• UID: {uid}\n"
        msg += "\n"
    msg += f"━━━━━━━━━━━━━━━━━\nTotal VIP Users: {len(VIP_USERS)}"
    await update.message.reply_text(msg)

# ========= REMOVE VIP ==========
@admin_only
async def removevip(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) != 1:
        return await update.message.reply_text("⚙️ Usage: /removevip <tg_id>")
    try:
        tg_id = int(context.args[0])
    except ValueError:
        return await update.message.reply_text("⚠️ TG ID must be numeric.")
    if tg_id in VIP_USERS:
        del VIP_USERS[tg_id]
        async with tasks_lock:
            autolike_tasks[:] = [t for t in autolike_tasks if t["user_notify_id"] != tg_id]
        await update.message.reply_text(f"✅ Removed VIP TG ID: {tg_id} and all tasks.")
    else:
        await update.message.reply_text(f"❌ TG ID {tg_id} not found.")

# ========= AUTO LIKE ==========
@admin_only
async def autolike(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) < 3:
        return await update.message.reply_text("⚙️ Usage: /autolike <region> <uid1> ... <days> <user_id>")

    region = context.args[0]
    *uids, days_str, user_notify_id = context.args[1:]
    try:
        days = int(days_str)
        user_notify_id = int(user_notify_id)
    except ValueError:
        return await update.message.reply_text("⚠️ <days> and <user_id> must be numeric.")

    # Get username of who added
    added_by = update.effective_user.id
    added_by_name = get_username_from_id(added_by)
    
    group_id = DEFAULT_GROUP_ID
    async with tasks_lock:
        for uid in uids:
            if any(t["uid"] == str(uid) for t in autolike_tasks):
                await update.message.reply_text(f"🚫 UID {uid} is already active.")
                continue
            task = {
                "region": region, 
                "uid": str(uid), 
                "days": days, 
                "remaining": days,
                "group_id": group_id, 
                "user_notify_id": user_notify_id,
                "added_by": added_by,
                "added_by_name": added_by_name,
                "added_date": datetime.datetime.now().strftime("%Y-%m-%d")
            }
            autolike_tasks.append(task)
            if user_notify_id not in VIP_USERS:
                VIP_USERS[user_notify_id] = set()
            VIP_USERS[user_notify_id].add(int(uid))

    # Get username of target user
    target_username = get_username_from_id(user_notify_id)
    
    async with aiohttp.ClientSession() as session:
        for uid in uids:
            try:
                url = API_URL_TEMPLATE.format(uid=uid, region=region)
                async with session.get(url) as resp:
                    data = await resp.json()
                    likes_given = int(data.get("LikesGivenByAPI", 0))
                    player = data.get("PlayerNickname", "Unknown")
                    level = data.get("PlayerLevel", "N/A")
                    likes_before = data.get("LikesbeforeCommand", "N/A")
                    likes_after = data.get("LikesafterCommand", "N/A")

                    msg = (
                        "✅ AUTO-LIKE SUCCESS ✅\n"
                        "━━━━━━━━━━━━━━━━━━━━━━━\n"
                        f"👤 Player: {player}\n"
                        f"🆔 UID: {uid}\n"
                        f"🌍 Region: {region}\n"
                        f"🎯 Level: {level}\n"
                        f"❤️ Likes Given: {likes_given}\n"
                        f"📈 Before: {likes_before} | After: {likes_after}\n"
                        f"📅 Days: {days}\n"
                        f"👤 User: {target_username} (ID: {user_notify_id})\n"
                        f"➕ Added by: {added_by_name}\n"
                        "━━━━━━━━━━━━━━━━━━━━━━━\n"
                        f"⚡ Powered by {DEVELOPER_TAG}"
                    )
                    await update.message.reply_text(msg)
                    await context.bot.send_message(chat_id=user_notify_id, text=msg)
                    await context.bot.send_message(chat_id=DEFAULT_GROUP_ID, text=msg)
            except Exception as e:
                await update.message.reply_text(f"❌ Error sending like for UID {uid}: {e}")

    await update.message.reply_text(format_schedule_message(), parse_mode="HTML")

# ========= CUSTOM TIME, EXTEND, LIST ==========
@admin_only
async def settime(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) != 1 or ":" not in context.args[0]:
        return await update.message.reply_text("⚙️ Usage: /settime <HH:MM> (24-hour format)")

    try:
        hour, minute = map(int, context.args[0].split(":"))
        if not (0 <= hour < 24 and 0 <= minute < 60):
            raise ValueError
    except ValueError:
        return await update.message.reply_text("⚠️ Invalid time format. Example: /settime 05:00")

    custom_time["hour"], custom_time["minute"] = hour, minute
    next_run, hours_wait = next_run_time(hour, minute)
    await update.message.reply_text(
        f"✅ AutoLike time set to <b>{hour:02d}:{minute:02d} IST</b>\n"
        f"Next run: <b>{next_run.strftime('%d %B %Y %I:%M %p')}</b>\n"
        f"(~{hours_wait} hours from now)",
        parse_mode="HTML"
    )

@admin_only
async def autolikeff(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if len(context.args) != 2:
        return await update.message.reply_text("⚙️ Usage: /autolikeff <uid> <days>")

    uid, add_days_str = context.args
    try:
        add_days = int(add_days_str)
    except ValueError:
        return await update.message.reply_text("⚠️ Days must be numeric.")

    tz = pytz.timezone("Asia/Kolkata")
    now = datetime.datetime.now(tz).strftime("%Y-%m-%d %H:%M:%S")
    admin_name = get_username_from_id(update.effective_user.id)

    for task in autolike_tasks:
        if task["uid"] == uid:
            old_days = task["days"]
            task["days"] += add_days
            task["remaining"] += add_days
            
            user_name = get_username_from_id(task['user_notify_id'])
            msg = (
                f"✅ UID EXTENDED SUCCESSFULLY\n"
                f"━━━━━━━━━━━━━━━━━━━━━━━\n"
                f"UID: {uid}\n"
                f"Region: {task['region']}\n"
                f"User: {user_name}\n"
                f"Old Days: {old_days}\n"
                f"Added Days: {add_days}\n"
                f"New Total Days: {task['days']}\n"
                f"Extended by: {admin_name}\n"
                f"Extended on: {now}\n"
                f"━━━━━━━━━━━━━━━━━━━━━━━\n"
                f"Developer: {DEVELOPER_TAG}"
            )
            return await update.message.reply_text(msg)
    await update.message.reply_text(f"❌ UID {uid} not found in list.")

@admin_only
async def like_list(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not autolike_tasks:
        return await update.message.reply_text("❌ No active UIDs.")
    msg = "📋 <b>ACTIVE UID LIST</b>\n━━━━━━━━━━━━━━━━━━\n"
    for i, t in enumerate(autolike_tasks, 1):
        user_name = get_username_from_id(t["user_notify_id"])
        msg += (
            f"<b>{i}.</b> UID: <code>{t['uid']}</code>\n"
            f"🌍 Region: {t['region']}\n"
            f"📅 Days: {t['remaining']}/{t['days']}\n"
            f"👤 User: {user_name}\n"
            f"➕ Added by: {t.get('added_by_name', 'Unknown')}\n"
            f"📅 Added on: {t.get('added_date', 'N/A')}\n\n"
        )
    msg += f"━━━━━━━━━━━━━━━━━━\n<b>Total:</b> {len(autolike_tasks)} UIDs"
    await update.message.reply_text(msg, parse_mode="HTML")

# ========= ADMIN MANAGEMENT ==========
@owner_only
async def addadmin(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Add a new admin (Owner only)"""
    if len(context.args) != 1:
        return await update.message.reply_text("⚙️ Usage: /addadmin <telegram_id>")
    
    try:
        new_admin_id = int(context.args[0])
    except ValueError:
        return await update.message.reply_text("⚠️ Telegram ID must be numeric.")
    
    if new_admin_id in ADMIN_IDS:
        return await update.message.reply_text("⚠️ User is already an admin.")
    
    ADMIN_IDS.append(new_admin_id)
    # Also add to allowed users
    if new_admin_id not in ALLOWED_USERS:
        ALLOWED_USERS.append(new_admin_id)
    
    await update.message.reply_text(
        f"✅ Added {new_admin_id} as admin.\n"
        f"Total admins: {len(ADMIN_IDS)}"
    )

@owner_only
async def removeadmin(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Remove an admin (Owner only)"""
    if len(context.args) != 1:
        return await update.message.reply_text("⚙️ Usage: /removeadmin <telegram_id>")
    
    try:
        admin_id = int(context.args[0])
    except ValueError:
        return await update.message.reply_text("⚠️ Telegram ID must be numeric.")
    
    if admin_id == OWNER_ID:
        return await update.message.reply_text("⚠️ Cannot remove owner!")
    
    if admin_id in ADMIN_IDS:
        ADMIN_IDS.remove(admin_id)
        await update.message.reply_text(
            f"✅ Removed {admin_id} from admins.\n"
            f"Remaining admins: {len(ADMIN_IDS)}"
        )
    else:
        await update.message.reply_text("❌ Admin ID not found.")

@admin_only
async def adminlist(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Show all admins"""
    msg = "👑 ADMIN LIST 👑\n━━━━━━━━━━━━━━━━━\n"
    msg += f"Owner: {OWNER_ID}\n\n"
    msg += "Admins:\n"
    for i, admin_id in enumerate(ADMIN_IDS, 1):
        username = get_username_from_id(admin_id)
        msg += f"{i}. {username} (ID: {admin_id})\n"
    
    msg += f"\n━━━━━━━━━━━━━━━━━\nTotal Admins: {len(ADMIN_IDS)}"
    await update.message.reply_text(msg)

# ========= MAINTENANCE MODE ==========
@owner_only
async def maintenance(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Toggle maintenance mode (Owner only)"""
    global MAINTENANCE_MODE
    
    if len(context.args) > 0 and context.args[0].lower() == "on":
        MAINTENANCE_MODE = True
        status = "ON 🔧"
        msg = "🛑 Bot is now in MAINTENANCE MODE\n"
        msg += "Users will see maintenance message on /start"
    elif len(context.args) > 0 and context.args[0].lower() == "off":
        MAINTENANCE_MODE = False
        status = "OFF ✅"
        msg = "✅ Bot is now ACTIVE\n"
        msg += "Users can use the bot normally"
    else:
        # Toggle if no argument
        MAINTENANCE_MODE = not MAINTENANCE_MODE
        status = "ON 🔧" if MAINTENANCE_MODE else "OFF ✅"
        msg = f"Maintenance mode is now {status}"
    
    # Notify all admins
    for admin_id in ADMIN_IDS:
        try:
            await context.bot.send_message(
                chat_id=admin_id,
                text=f"🔔 Maintenance mode changed to: {status}\nBy: {update.effective_user.id}"
            )
        except:
            pass
    
    await update.message.reply_text(msg)

# ========= ALLOW USER/GROUP ==========
@owner_only
async def allowuser(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Allow specific user to use bot anywhere"""
    if len(context.args) != 1:
        return await update.message.reply_text("⚙️ Usage: /allowuser <telegram_id>")
    
    try:
        user_id = int(context.args[0])
    except ValueError:
        return await update.message.reply_text("⚠️ Telegram ID must be numeric.")
    
    if user_id in ALLOWED_USERS:
        return await update.message.reply_text("⚠️ User is already allowed.")
    
    ALLOWED_USERS.append(user_id)
    await update.message.reply_text(
        f"✅ User {user_id} can now use bot anywhere.\n"
        f"Total allowed users: {len(ALLOWED_USERS)}"
    )

@owner_only
async def allowgroup(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Allow specific group to use bot"""
    if len(context.args) != 1:
        return await update.message.reply_text("⚙️ Usage: /allowgroup <group_id>")
    
    try:
        group_id = int(context.args[0])
    except ValueError:
        return await update.message.reply_text("⚠️ Group ID must be numeric.")
    
    if group_id in ALLOWED_GROUPS:
        return await update.message.reply_text("⚠️ Group is already allowed.")
    
    ALLOWED_GROUPS.append(group_id)
    await update.message.reply_text(
        f"✅ Group {group_id} can now use bot.\n"
        f"Total allowed groups: {len(ALLOWED_GROUPS)}"
    )

@owner_only
async def showaccess(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Show all allowed groups and users"""
    msg = "🔐 ACCESS CONTROL LIST 🔐\n━━━━━━━━━━━━━━━━━━━\n"
    
    msg += "👥 <b>Allowed Groups:</b>\n"
    if ALLOWED_GROUPS:
        for group_id in ALLOWED_GROUPS:
            msg += f"• <code>{group_id}</code>\n"
    else:
        msg += "• None\n"
    
    msg += "\n👤 <b>Allowed Users:</b>\n"
    if ALLOWED_USERS:
        for user_id in ALLOWED_USERS:
            username = get_username_from_id(user_id)
            msg += f"• {username} (<code>{user_id}<