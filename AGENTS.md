# Cross-Device Testing — AI-навык для кросс-девайс тестирования

Навык для автоматического аудита и исправления проблем совместимости на разных устройствах. Автоматически определяет тип проекта (Web App, Telegram Mini App, PWA, Static Site), генерирует матрицу устройств, проверяет все UI-файлы и применяет фиксы.

## Правила

- Общайся с пользователем на русском языке
- Пользователь может быть нетехническим — объясняй просто
- Ядро навыка: `cross-device-testing/SKILL.md`
- Справочные материалы: `cross-device-testing/references/`
- Зависимостей и API-ключей нет — навык работает сразу

## Настройка проекта

Когда пользователь просит настроить:

1. Проверь файлы: `ls cross-device-testing/SKILL.md cross-device-testing/references/`
2. Если всё на месте — навык готов
3. Сообщи: «Cross-Device Testing готов! Скажи "проверь адаптивность" и я проведу полный аудит.»

## Тестирование на устройствах

Когда пользователь просит проверить адаптивность, мобильную версию, кросс-браузерность:

1. Прочитай `cross-device-testing/SKILL.md` — полный процесс из 5 фаз
2. Следуй фазам строго по порядку:
   - Phase 1: Project Detection — определи стек
   - Phase 2: Device Matrix — выбери матрицу из `cross-device-testing/references/device-matrix.md`
   - Phase 3: Code Audit — проверь по `cross-device-testing/references/css-checklist.md` и `cross-device-testing/references/platform-specific.md`
   - Phase 4: Fix Application — примени фиксы (CRITICAL → HIGH → MEDIUM)
   - Phase 5: Summary — выдай отчёт
3. Не генерируй отчёты без фиксов

## Ошибки

- Проект не определяется → спроси пользователя
- Нет UI-файлов → уточни путь к исходникам
