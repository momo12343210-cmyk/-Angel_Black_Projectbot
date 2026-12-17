import asyncio, logging
from datetime import datetime
from aiogram import Bot, Dispatcher, F
from aiogram.filters import Command
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.fsm.storage.memory import MemoryStorage
from aiogram.types import Message, CallbackQuery
from aiogram.utils.keyboard import InlineKeyboardBuilder

BOT_TOKEN    = "9167350871:AAHPxAD01GWm-sU9RDtLeMB3YzOsZNpJCCs"
OWNER_ID     = 7374073428          # ваш ID
CODE_WORD    = "возношение"       # кодовое слово

logging.basicConfig(level=logging.INFO)
bot = Bot(BOT_TOKEN)
dp  = Dispatcher(storage=MemoryStorage())
requests, _counter = {}, 0

class Form(StatesGroup):
    code = State(); name = State(); msg = State()

# ─── /start ───
@dp.message(Command("start"))
async def start(m: Message, state: FSMContext):
    if m.from_user.id == OWNER_ID:
        return await m.answer("👑 Панель владельца. Заявки приходят сюда.")
    await state.clear()
    await m.answer("🔐 Введите кодовое слово для доступа:")
    await state.set_state(Form.code)

# ─── Проверка кодового слова ───
@dp.message(Form.code, F.text)
async def check_code(m: Message, state: FSMContext):
    if m.text.strip().lower() != CODE_WORD.lower():
        await m.answer("❌ Неверное кодовое слово. Попробуйте ещё раз или /start.")
        return
    await m.answer("✅ Доступ разрешён!\n\n@zdrastvy_angel")
    await state.set_state(Form.name)

# ─── Имя ───
@dp.message(Form.name, F.text)
async def got_name(m: Message, state: FSMContext):
    await state.update_data(name=m.text.strip()[:100])
    await m.answer("✍️ Напишите сообщение владельцу:")
    await state.set_state(Form.msg)

# ─── Сообщение → владельцу ───
@dp.message(Form.msg, F.text)
async def got_msg(m: Message, state: FSMContext):
    global _counter
    if len(m.text) > 1000:
        return await m.answer("Слишком длинно (до 1000 символов).")
    d = await state.get_data(); u = m.from_user
    _counter += 1; rid = _counter
    card = (
        f"📩 <b>Заявка #{rid}</b> ✅ <i>кодовое слово верное</i>\n\n"
        f"👤 Имя: {d.get('name')}\n"
        f"🪪 Telegram: {u.first_name or ''} {u.last_name or ''}\n"
        f"🔗 Username: {'@'+u.username if u.username else '—'}\n"
        f"🆔 ID: <code>{u.id}</code>\n"
        f"🌐 Язык: {u.language_code or '—'}\n"
        f"🕒 {datetime.now():%d.%m.%Y %H:%M}\n\n"
        f"💬 {m.text}"
    )
    kb = InlineKeyboardBuilder()
    kb.button(text="✉️ Ответить", callback_data=f"r:{rid}:{u.id}")
    kb.button(text="🚫 Блок", callback_data=f"b:{rid}:{u.id}")
    sent = await bot.send_message(OWNER_ID, card, parse_mode="HTML",
                                  reply_markup=kb.as_markup())
    requests[rid] = {"uid": u.id, "mid": sent.message_id}
    await m.answer("✅ Заявка отправлена. Ждите ответа.")
    await state.clear()

# ─── Кнопка «Блок» ───
@dp.callback_query(F.data.startswith("b:"))
async def block(cb: CallbackQuery):
    if cb.from_user.id != OWNER_ID:
        return await cb.answer("Нет доступа", show_alert=True)
    _, _, uid = cb.data.split(":")
    try: await bot.send_message(int(uid), "🚫 Заявка отклонена.")
    except: pass
    await cb.message.edit_text(cb.message.html_text + "\n\n🚫 <b>ЗАБЛОКИРОВАН</b>",
                                parse_mode="HTML")
    await cb.answer("Готово")

# ─── Кнопка «Ответить» ───
@dp.callback_query(F.data.startswith("r:"))
async def reply(cb: CallbackQuery, state: FSMContext):
    if cb.from_user.id != OWNER_ID:
        return await cb.answer("Нет доступа", show_alert=True)
    _, _, uid = cb.data.split(":")
    await state.update_data(uid=int(uid))
    await state.set_state("owner_reply")
    await cb.message.answer("✍️ Введите ответ:")
    await cb.answer()

# ─── Ответ владельца ───
@dp.message(F.from_user.id == OWNER_ID)
async def owner_reply(m: Message, state: FSMContext):
    d = await state.get_data(); uid = d.get("uid")
    if not uid:
        return await m.answer("Нажмите «Ответить» под заявкой.")
    try:
        await bot.send_message(uid, f"💬 <b>Ответ:</b>\n\n{m.text}", parse_mode="HTML")
        await m.answer("✅ Отправлено.")
    except Exception as e:
        await m.answer(f"⚠️ {e}")
    await state.clear()

async def main(): await dp.start_polling(bot)
if __name__ == "__main__": asyncio.run(main())