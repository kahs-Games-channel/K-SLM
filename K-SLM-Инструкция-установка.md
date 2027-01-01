# K-SLM — Инструкция: полный комплект сервисов и ссылок

**K-SLM** — локальная AI-платформа: чат с персонажами, ролевая игра (RP), генерация изображений, озвучка ответов, долговременная память, напоминания и голосовой ввод. Всё работает на вашем компьютере, данные наружу не уходят.

Эта инструкция собирает всю «обвязку» K-SLM из готовых ссылок: текстовая модель (LM Studio + GGUF), ComfyUI **portable**, Silero TTS **portable** и Android-приложение **k-slm.apk** из архива.

---

## Как это работает вместе

| Роль | Сервис | Адрес по умолчанию | Ссылка/способ установки |
| --- | --- | --- | --- |
| Интерфейс K-SLM | FastAPI-сервер проекта | `http://127.0.0.1:8455` | Шаг 1 (Python + `K-SLM-start-v1.0.5.py`) |
| «Мозг» — текст, RP, промпты | LM Studio (OpenAI-совместимый API) | `http://127.0.0.1:1234` | Шаг 2 (lmstudio.ai) |
| Модель текста | gemma-4-E4B-it-ultra-uncensored-heretic (GGUF) | — | Шаг 2 (HuggingFace) |
| «Кисть» — изображения | ComfyUI portable | `http://127.0.0.1:8188` | Шаг 3 (GitHub Releases) |
| Модель изображений | NetaYume Lumina v3.5 (all-in-one) | — | Шаг 3 (Civitai) |
| Озвучка ответов | Silero TTS portable (из архива) | `http://127.0.0.1:8891` | Шаг 4 |
| Распознавание речи 🎙 | faster-whisper (встроен в K-SLM) | — | уже в `requirements.txt` |
| Приложение Android | **k-slm.apk** | адрес ПК:8455 | Шаг 5 (файл в архиве) |

Каждый сервис запускается отдельно и опционален: без ComfyUI не будет картинок, без Silero — озвучки, без LM Studio — ответов. K-SLM стартует и без них.

**Конвейер изображений:** LM Studio («мозг») интерпретирует просьбу пользователя с учётом личности персонажа и готовит промпт — и только затем ComfyUI («кисть») рисует. Сырой текст пользователя в ComfyUI не отправляется.

---

## Требования к компьютеру

- Windows 10/11 x64 (всё проверено именно на Windows), либо Linux — K-SLM кроссплатформенный, но portable-сборки ComfyUI/батники ниже — под Windows.
- Python **3.10–3.12**: <https://www.python.org/downloads/> — при установке отметьте **«Add python.exe to PATH»**.
- Видеокарта NVIDIA — желательна: для текстовой модели хватит **8 GB VRAM** (есть вариант под 6 GB), для картинок комфортно от 8 GB. Всё запускается и на CPU, но медленно.
- Диск: ~15 GB (K-SLM + модели текста) + ~8 GB (ComfyUI portable + модель картинок).
- 7-Zip для распаковки ComfyUI portable: <https://www.7-zip.org/>

---

## Шаг 1. K-SLM

```bash
pip install -r requirements.txt
python K-SLM-start-v1.0.5.py
```

Скрипт проверит зависимости, создаст базу и откроет браузер на `http://127.0.0.1:8455`. Адрес и порт меняются в `.env` или Настройках → «Сетевые настройки» (применяются после перезапуска).

Адреса сервисов K-SLM подставит из `.env` при первом запуске — дальше всё меняется прямо в интерфейсе. Если что-то уже работает на другом порту — просто впишите его в Настройках.

---

## Шаг 2. «Мозг»: LM Studio + рекомендуемая модель

### 2.1. LM Studio

- Скачать (Windows/Mac/Linux): **<https://lmstudio.ai/>**
- Установить, запустить, загрузить модель (ниже).
- Включить локальный сервер: вкладка **Developer** → переключатель **Status: Running** (порт `1234`). K-SLM подключается к `http://127.0.0.1:1234/v1` — это значение по умолчанию, ничего менять не нужно.

### 2.2. Рекомендуемая текстовая модель

**gemma-4-E4B-it-ultra-uncensored-heretic-GGUF** — быстрый мультимодальный чат-компонент (4.5 B активных параметров, контекст до 128K, понимает картинки и аудио на вход), снятый цензурные ограничения методом Heretic (99/100 отказов → 3/100, качество почти не пострадало — MMLU 68.6% против 69.5%). Подходит и для RP.

**Страница модели:** <https://huggingface.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF>

В LM Studio: вкладка Search → вставьте `llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic` → скачайте нужный вариант из таблицы:

| Файл (GGUF) | Размер | Когда брать |
| --- | --- | --- |
| **Q4_K_M** | 4.97 GB | Минимум памяти: видеокарты 6–8 GB VRAM |
| Q5_K_M | 5.37 GB | Хороший баланс качества и скорости |
| Q6_K | 5.79 GB | Заметно лучше Q5, если есть память |
| **Q8_0** | 7.48 GB | **Рекомендуется** автором модели — почти без потерь (10–12 GB VRAM) |
| BF16 | 14.02 GB | Максимум качества (24 GB VRAM и выше) |
| mmproj-BF16 | 0.92 GB | Только если хотите отправлять модели **картинки** в чат (визуальный модуль) |

Прямые ссылки на скачивание (браузером или менеджером):

- [Q4_K_M (4.97 GB)](https://huggingface.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF/resolve/main/gemma-4-E4B-it-ultra-uncensored-heretic-Q4_K_M.gguf)
- [Q8_0 (7.48 GB)](https://huggingface.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF/resolve/main/gemma-4-E4B-it-ultra-uncensored-heretic-Q8_0.gguf)
- [mmproj-BF16 — визуальный модуль (0.92 GB)](https://huggingface.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF/resolve/main/gemma-4-E4B-it-mmproj-BF16.gguf)
- остальные варианты — на [странице модели, вкладка Files](https://huggingface.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF/tree/main)

**Рекомендуемые настройки в LM Studio:** Temperature **1.0**, Top-P **0.95**, Top-K **64** (так рекомендует карточка модели). Контекст: 16 000–32 000 токенов достаточно для RP и памяти K-SLM (максимум 128K, но это требует много RAM/VRAM).

**Альтернатива без LM Studio** (Ollama): `ollama run hf.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF:Q4_K_M` — но K-SLM ожидает OpenAI-совместимый API, в Ollama для этого нужно поднять отдельный шлюз, поэтому рекомендуем именно LM Studio.

---

## Шаг 3. «Кисть»: ComfyUI portable + модель изображений

### 3.1. ComfyUI portable (без установки Python отдельно)

Официальная portable-сборка — распаковал и запустил:

| Версия | Ссылка |
| --- | --- |
| **NVIDIA** (основная) | <https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_nvidia.7z> |
| AMD | <https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_amd.7z> |
| Intel | <https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_intel.7z> |
| Все сборки (страница релизов) | <https://github.com/comfyanonymous/ComfyUI/releases> |

Порядок:

1. Скачайте `ComfyUI_windows_portable_nvidia.7z` (~1.8 GB) и распакуйте 7-Zip **в путь без кириллицы** (например `C:\AI\ComfyUI_windows_portable`).
2. Запустите `run_nvidia_gpu.bat` (для AMD — `run_amd_gpu.bat`). Откроется `http://127.0.0.1:8188` — это адрес по умолчанию и для K-SLM.
3. Обновление сборки — `update_comfyui.bat` и `update_comfyui_and_python_dependencies.bat` в корне папки.

### 3.2. Модель изображений: NetaYume Lumina v3.5

Workflow, который идёт в комплекте с K-SLM (`data/workflows/Workflow-ComfyUI.json`), настроен на аниме-модель **NetaYume Lumina v3.5** (файл `NetaYumev35_pretrained_all_in_one.safetensors` — единый чекпоинт «всё в одном»: модель + CLIP + VAE). Встроенный workflow уже содержит её настройки: 1280×720, 29 шагов, CFG 4.5, сэмплер `euler_ancestral`.

- **Скачать модель (Civitai, нужен бесплатный аккаунт):** <https://civitai.com/models/1790792/netayume-lumina-neta-luminalumina-image-20> — на странице модели выберите версию **v3.5** и файл `pretrained all-in-one` (`*.safetensors`).
- Куда положить: `ComfyUI_windows_portable\ComfyUI\models\checkpoints\`
- Перезапустите ComfyUI — модель появится в списке чекпоинтов.

Подключение в K-SLM: Настройки → **ComfyUI** → адрес `http://127.0.0.1:8188` → «Проверить соединение» → выберите чекпоинт и workflow. Если у вашей карты мало памяти — снизьте разрешение генерации на странице «Генерация» или в настройках.

> Справка: официальный workflow NetaYume Lumina для ComfyUI — <https://comfy.org/hub/workflows/netayume-lumina-text-to-image-46a80518c9c6>

---

## Шаг 4. Озвучка: Silero TTS portable (из архива)

В архиве лежит папка **`Silero-TTS-portable/`** — готовый локальный сервер озвучки, специально собранный под API K-SLM (эндпоинты `/synthesize` и `/update_speakers`, порт 8891). Протестирован с адаптером K-SLM на Gradio 6.

**Запуск (Windows):**

1. Нужен Python 3.10+ (см. Требования).
2. Дважды щёлкните **`Запуск-Silero-TTS.bat`**. Первый запуск сам создаст окружение, поставит PyTorch (CPU) и Gradio и скачает модель озвучки (~30 МБ) — интернет нужен один раз.
3. Сервер поднимется на `http://127.0.0.1:8891` — окно можно свернуть, но **не закрывать** (закрыли — озвучка пропала до перезапуска).

**Подключение в K-SLM:** Настройки → **Silero TTS** → адрес `http://127.0.0.1:8891` → «Проверить соединение» → голос по умолчанию `xenia`, sample rate `48000`. Включите «Автоозвучка ответов ИИ», если хотите, чтобы каждый ответ озвучивался сам.

**Голоса и языки:**

| Язык | Голоса |
| --- | --- |
| Russian (v4_ru) | `aidar`, `baya`, `kseniya`, `xenia`, `eugene`, `random` |
| English (v3_en) | `en_0` … `en_117`, `random` |
| German / Spanish / French | модели `v3_de` / `v3_es` / `v3_fr` |
| Italian | официальной модели Silero нет — сервер вернёт понятную ошибку |

Длинные ответы сервер сам делит на фрагменты ≤900 символов (по предложениям, слова не обрезаются) и склеивает в один WAV. Поддерживается SSML. После скачивания моделей работает **полностью офлайн**. Ручной запуск без батника и подробности — в `README.txt` внутри папки.

**Официальные источники Silero** (на случай, если захотите обновлять модели вручную):

- Описание моделей и голосов: <https://github.com/snakers4/silero-models>
- Прямые ссылки на модели: <https://models.silero.ai/models/tts/ru/v4_ru.pt> · <https://models.silero.ai/models/tts/en/v3_en.pt>

---

## Шаг 5. Android-приложение k-slm.apk

Файл **`k-slm.apk`** лежит в том же архиве, что и эта инструкция.

Приложение — клиент к K-SLM на вашем компьютере: чат, персонажи, картинки, озвучка и настройки открываются с телефона, при этом всё считается и хранится на ПК.

**Установка на телефон:**

1. Перекиньте `k-slm.apk` на телефон (USB/мессенджер/облако).
2. Откройте файл: Android спросит разрешение **«устанавливать приложения из неизвестных источников»** — разрешите для той программы, через которую открываете файл (приложение распространяется вне Play Market, это нормально для личной сборки).
3. Установите и откройте.

**Подготовка компьютера (один раз):**

1. Разрешите доступ с сети: в `.env` поставьте `K_SLM_HOST=0.0.0.0` **или** в K-SLM: Настройки → «Сетевые настройки» → хост `0.0.0.0`. Перезапустите сервер.
2. Разрешите порт 8455 в брандмауэре Windows (запустить cmd **от администратора**):

   ```
   netsh advfirewall firewall add rule name="K-SLM 8455" dir=in action=allow protocol=TCP localport=8455
   ```

3. Узнайте IP компьютера: `ipconfig` → строка «IPv4-адрес» (например `192.168.1.10`).
4. Телефон и ПК должны быть **в одной Wi-Fi сети**. В приложении укажите адрес сервера: `http://192.168.1.10:8455` (ваш IP вместо примера).

**Важно про безопасность:** `0.0.0.0` открывает K-SLM для всей локальной сети — подключайте только к своей домашней сети и **не** пробрасывайте порт в интернет. Данные при этом всё равно не покидают ваш дом: приложение общается только с вашим компьютером.

**Если не подключается:** ПК запущен и сервер K-SLM работает → оба устройства в одной сети → брандмауэр пропускает 8455 → IP не сменился (роутер раздаёт адреса динамически; если IP «прыгает», задайте ПК статический IP в настройках роутера).

---

## Финальная проверка (чек-лист)

1. Шапка K-SLM: три индикатора — **LM Studio**, **ComfyUI**, **Silero TTS** — зелёные.
2. Чат: бот отвечает (модель загружена в LM Studio, сервер Running).
3. «Генерация»: картинка рисуется (ComfyUI запущен, чекпоинт выбран).
4. Озвучка: под ответом аудио проигрывается (Silero запущен).
5. 🎙 в чате: наговорите сообщение — faster-whisper расшифрует локально. Для лучшего русского — Настройки → «Распознавание речи» → модель `small` или `medium` (скачается с HuggingFace один раз).

Автотест самого K-SLM (офлайн, сервисы не нужны): `python scripts/test_kslm.py`.

---

## Если что-то не работает

| Симптом | Что проверить |
| --- | --- |
| K-SLM не видит LM Studio | В LM Studio включён Developer → **Status: Running**? Модель загружена? Порт 1234? |
| «ComfyUI отклонил workflow» / ошибка валидации | Чекпоинт `NetaYumev35_pretrained_all_in_one.safetensors` лежит в `models/checkpoints`? В настройках K-SLM выбрана именно эта модель? Workflow из `data/workflows/Workflow-ComfyUI.json`? |
| Озвучки нет, «Соединение не установлено» | Сервер Silero запущен (`Запуск-Silero-TTS.bat`, окно открыто)? Адрес в настройках `http://127.0.0.1:8891`? Первый запуск качал модель без интернета? |
| Ошибка «язык Italian не поддерживается» | У Silero нет итальянской модели — переключитесь на Russian/English/German/Spanish/French |
| Озвучка обрывается/текст не читается | Не закрывайте окно сервера Silero; лимит фрагмента в настройках TTS — 900 символов |
| Картинка генерируется часами | Мало VRAM → снизьте разрешение (например 768×512); или модель не загрузилась в GPU — смотрите окно ComfyUI |
| Телефон не подключается | См. Шаг 5: `0.0.0.0`, брандмауэр, одна Wi-Fi сеть, правильный IP |
| Микрофон 🎙 не работает на телефоне | Браузеры дают микрофон только по HTTPS или на самом ПК; на телефоне используйте приложение/проверьте его разрешения |

---

## Все ссылки одной таблицей

| Что | Ссылка |
| --- | --- |
| Python 3.10–3.12 | <https://www.python.org/downloads/> |
| 7-Zip | <https://www.7-zip.org/> |
| LM Studio | <https://lmstudio.ai/> |
| **Модель текста (GGUF, рекомендованная)** | <https://huggingface.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF> |
| └ Q4_K_M | <https://huggingface.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF/resolve/main/gemma-4-E4B-it-ultra-uncensored-heretic-Q4_K_M.gguf> |
| └ Q8_0 (рекомендуемый) | <https://huggingface.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF/resolve/main/gemma-4-E4B-it-ultra-uncensored-heretic-Q8_0.gguf> |
| └ Визуальный модуль mmproj | <https://huggingface.co/llmfan46/gemma-4-E4B-it-ultra-uncensored-heretic-GGUF/resolve/main/gemma-4-E4B-it-mmproj-BF16.gguf> |
| **ComfyUI portable NVIDIA** | <https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_nvidia.7z> |
| └ AMD / Intel | <https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_amd.7z> · <https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_intel.7z> |
| └ Страница релизов ComfyUI | <https://github.com/comfyanonymous/ComfyUI/releases> |
| **Модель изображений NetaYume Lumina (Civitai, аккаунт нужен)** | <https://civitai.com/models/1790792/netayume-lumina-neta-luminalumina-image-20> |
| └ Справочный workflow NetaYume | <https://comfy.org/hub/workflows/netayume-lumina-text-to-image-46a80518c9c6> |
| **Silero TTS portable** | в архиве: `Silero-TTS-portable/Запуск-Silero-TTS.bat` |
| └ Официальные модели Silero | <https://github.com/snakers4/silero-models> · <https://models.silero.ai/models/tts/ru/v4_ru.pt> |
| **k-slm.apk (Android)** | в архиве, рядом с этой инструкцией |

---

*Версия K-SLM: 1.0.9 · Инструкция для сборки «K-SLM v1.0.0 test RP-2» · все ссылки проверены 01.01.2027*
