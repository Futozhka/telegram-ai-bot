# Telegram AI Bot

AI-ассистент в Telegram с памятью диалога на основе OpenAI GPT-4o-mini.

## Что умеет
- Отвечает на любые вопросы через OpenAI API
- Помнит контекст всего разговора
- Команда /reset очищает историю диалога

## Стек
- Python 3.12
- python-telegram-bot
- OpenAI API (gpt-4o-mini)
- python-dotenv

## Запуск

1. Клонируй репозиторий
2. Создай файл `.env`:
TELEGRAM_TOKEN=твой_токен
OPENAI_API_KEY=твой_ключ
3. Установи зависимости:
```bash
   pip install -r requirements.txt
```
4. Запусти:
```bash
   python bot.py
```

## Архитектура

Пользователь → Telegram → bot.py → OpenAI API → ответ пользователю

История диалога хранится в памяти (словарь по user_id).