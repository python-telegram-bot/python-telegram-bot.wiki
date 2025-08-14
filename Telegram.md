import requests
import time

# 🔑 Telegram bot token (o'zingnikini yoz)
TOKEN = "7858356708:AAFkSyPHiVYMDhcM0ijsZ3U9KMTmUnSXt6s"
URL = f"https://api.telegram.org/bot{TOKEN}/"

last_update_id = 0

def get_updates():
    r = requests.get(URL + "getUpdates", params={"offset": last_update_id + 1})
    return r.json()

def send_message(chat_id, text):
    requests.post(URL + "sendMessage", data={"chat_id": chat_id, "text": text})

def get_weather(city="Tashkent"):
    try:
        r = requests.get(f"https://wttr.in/{city}?format=%t+%C")
        return f"{city} ob-havo: {r.text}"
    except:
        return "Ob-havoni olishda xatolik!"

def get_joke():
    try:
        r = requests.get("https://official-joke-api.appspot.com/random_joke")
        data = r.json()
        return f"{data['setup']} - {data['punchline']}"
    except:
        return "Hazil olishda xatolik!"

def get_crypto():
    try:
        r = requests.get("https://api.coindesk.com/v1/bpi/currentprice/BTC.json")
        data = r.json()
        return f"Bitcoin narxi: ${data['bpi']['USD']['rate']}"
    except:
        return "Kripto narxini olishda xatolik!"

def get_dog():
    try:
        r = requests.get("https://dog.ceo/api/breeds/image/random")
        data = r.json()
        return data["message"]
    except:
        return "Rasm olishda xatolik!"

def handle_message(chat_id, text):
    text = text.lower()
    if "ob-havo" in text:
        send_message(chat_id, get_weather())
    elif "hazil" in text:
        send_message(chat_id, get_joke())
    elif "kripto" in text:
        send_message(chat_id, get_crypto())
    elif "rasm" in text:
        send_message(chat_id, get_dog())
    else:
        send_message(chat_id, "Buyruqlar: ob-havo | hazil | kripto | rasm")

while True:
    updates = get_updates()
    if updates.get("result"):
        for update in updates["result"]:
            last_update_id = update["update_id"]
            chat_id = update["message"]["chat"]["id"]
            text = update["message"].get("text", "")
            handle_message(chat_id, text)
    time.sleep(2)