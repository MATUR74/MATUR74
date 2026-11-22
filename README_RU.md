[English](README.md) | **Русский**

# Вадим Рафиков

**AI-инженер / интегратор.** Проектирую и собираю прикладные AI-системы: голос, RAG, edge.
Довожу до работающей версии в ограничениях — недоступные API, лимиты ресурсов, закрытый контур.

---

## Проекты

### [DevPulse](https://github.com/MATUR74/devpulse) — дашборд продуктивности разработки

React · Cloudflare Workers · D1 · вебхуки GitHub и GitVerse · LLM + Composio

Собирает события из двух платформ по подписанным вебхукам, пишет сводки и показывает, где работа
стоит. Если Composio недоступен, срабатывает резервный путь — дашборд продолжает работать.
Публичная схема OpenAPI/Swagger, данные — по ключу; 23 юнит-теста, CI на каждый пуш.

[Живой API](https://devpulse-api.cryonics-fx.workers.dev/api/docs)

### [Голосовой ассистент](https://github.com/MATUR74/ai-chrome-assistant) — Chrome MV3 + FastAPI

Python · FastAPI · LangGraph · SSE · Whisper · Langfuse

Тонкий клиент и толстый сервер: ключи и оркестрация остаются на бэкенде и не попадают в браузер.
В запрос уходит контекст открытой страницы, ответ стримится по SSE, RU/EN переключаются без потери
истории. Голос на входе и выходе, каждый запрос трассируется в Langfuse. 28 офлайн-тестов, CI на каждый пуш.

### [NurtureAI](https://github.com/MATUR74/nurture-ai) — голосовой RAG-ассистент для родителей

FastAPI · Next.js · Whisper на CPU · лексический retrieval

Структурированное интервью: каждый вопрос строится на предыдущем ответе. Отчёт со ссылками на
источники, без выдуманного автора. Whisper работает локально на CPU — аудио не уходит в облако.
Prompt-injection guard, Pydantic-валидация, retry. 22 офлайн-теста, CI на каждый пуш.

### [Инфраструктура автономного агента](https://github.com/MATUR74/ai-agent-infrastructure)

Cloudflare Workers · Docker · Python · D1 · Telegram

Cron-агент с retry и экспоненциальным backoff, kill-switch без деплоя, ежедневная доставка в
Telegram. Два собственных релея вместо сторонних прокси: allowlist хостов, проверка IP, end-to-end
TLS. Контейнер: non-root, read-only файловая система, cap-drop ALL. 7 юнит-тестов, CI на каждый пуш.

---

## Как я работаю

1. **SPEC** — требования, схема данных и критерии приёмки до первой строки кода.
2. **Каркас** — сервис, инфраструктура, контракты API и схема БД.
3. **Интеграция** — LLM-контуры и внешние сервисы; смена провайдера через адаптер.
4. **Аудит** — тесты, краевые сценарии, проверка секретов. Результат принимаю я, а не агент.

Практики: SPEC-driven, контрактные тесты, секрет-гигиена, LLM-безопасность, приёмка кода,
написанного агентами.

## Технологический контур

**AI / LLM:** LangGraph · RAG · Whisper · MCP · Langfuse · OpenAI-совместимые API  
**Backend:** Python · FastAPI · Pydantic · REST/OpenAPI · SSE · вебхуки · SQL  
**Frontend:** React · Next.js · TypeScript · Tailwind · Chrome MV3  
**Инфраструктура:** Cloudflare Workers · D1 · Docker · CI · Linux

---

## Контакты

matur74@inbox.ru · [github.com/MATUR74](https://github.com/MATUR74) · UTC+7 · удалённо
