<div align="center">

<img src=".github/icon.png" width="96" alt="Иконка Magic Video">

# Magic Video

**Создавайте видео с помощью нейросетей — на своём компьютере**

![Windows x64](https://img.shields.io/badge/Windows-x64-2675BF?style=flat-square&logo=windows&logoColor=white)
![Portable](https://img.shields.io/badge/Portable-без_установки-63C6A7?style=flat-square)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-desktop-FFC131?style=flat-square&logo=tauri&logoColor=black)
![Local](https://img.shields.io/badge/Генерация-локально-8B83D6?style=flat-square)

[Возможности](#возможности) · [Первый запуск](#установка-и-первый-запуск) · [Модели](#где-скачать-модели) · [Подборка для 8 и 16 ГБ](#подборка-для-видеокарт-с-8-и-16-гб)

</div>

---

**Magic Video** — portable-приложение для Windows для локальной генерации видео с помощью нейросетей. Программа использует [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp), написана на Rust и Tauri и не требует установки Python или PyTorch.

Генерация выполняется на вашем компьютере: промпты, кадры, референсы и готовые ролики не отправляются в облачный сервис. Подключение к интернету понадобится для первоначальной загрузки весов моделей.

---

## Возможности

### Модели и режимы

- **MiniMax H3** — основной пайплайн. Image to Video (первый и необязательный последний кадр), Text to Video и Reference to Video. Модель сразу генерирует видео и звук.
- **Wan 2.2** — Image to Video и Text to Video на A14B (пара low/high noise), плюс Reference to Video через VACE.
- **HunyuanVideo 1.5** — Image to Video и Text to Video.
- **LTX 2.3 / 2.5** — Image to Video и Text to Video со звуком; для 2.3 доступен spatial hires.
- **Склейка видео** — объединяет несколько роликов в один MP4.
- **RTX Upscaler** — постобработка готового видео через NVIDIA RTX Video Super Resolution. Не зависит от модели генерации.

### Инструменты

- Выбор разрешения, длительности, числа шагов, seed, LoRA и силы адаптера.
- Для MiniMax H3: turbo LoRA, несколько LoRA сразу, референсы-картинки, видео и аудио в Ref2VA.
- Перетаскивание кадров и референсов, удаление выбранного файла из слота.
- Сохранение настроек отдельно для каждого режима, просмотр результата и открытие папки `output`.

> [!NOTE]
> MiniMax H3 I2V/T2V и Ref2VA используют разные diffusion-веса: для Ref2VA нужен Ref2VA checkpoint, а не обычный FL2VA/Hybrid. Wan Reference to Video требует отдельные VACE-веса, а не Remix I2V.

## Что нужно для запуска

- Windows x64 и установленный Microsoft Edge WebView2 Runtime.
- Совместимая видеокарта NVIDIA, актуальный драйвер и portable-сборка с CUDA runtime. Основная проверка шла на RTX 4070 Ti SUPER 16 ГБ; совместимость с другими картами зависит от сборки runtime и драйвера.
- Свободное место на диске под выбранные веса, оперативная память и видеопамять. Видеомодели тяжелее картиночных: длинный ролик и высокое разрешение быстро упираются в VRAM. На видеокарте с **8 ГБ** нужен минимум **32 ГБ ОЗУ**: программа выгружает веса в оперативную память. Для 16 ГБ VRAM тоже ориентируйтесь на 32 ГБ ОЗУ.
- License Key. При первом запуске программа показывает **Request Code**; ключ привязан к этому компьютеру.
- Для скачивания отдельных моделей на Hugging Face может потребоваться учётная запись и принятие условий доступа.

> [!IMPORTANT]
> Модели в состав приложения не входят. Их необходимо скачать самостоятельно.

## Установка и первый запуск

Скачайте архив `Magic.Video.portable.zip` со страницы [последнего релиза](https://github.com/sx66627/magic_video/releases/latest).

1. Распакуйте portable-версию в удобную папку, сохранив её структуру.
2. Запустите `Magic Video.exe` и активируйте программу: отправьте Request Code и вставьте полученный License Key.
3. Скачайте компоненты нужной модели из раздела ниже и поместите их в соответствующие папки. Для стартового комплекта MiniMax H3 можно также открыть **Настройки** и нажать **«Скачать недостающие модели»**.
4. Нажмите **Refresh models**, выберите семейство и режим, затем укажите diffusion-модель, текстовый энкодер, VAE и остальные нужные файлы.
5. Введите промпт, при необходимости добавьте кадр или референс и нажмите **Generate**. Готовые ролики сохраняются в папку `output`.

При запуске программа проверяет [публичный репозиторий](https://github.com/sx66627/magic_video/releases) и, если вышла новая версия, показывает в боковой панели ссылку на скачивание. Обновление ставится вручную: закройте программу, замените файлы сборки и сохраните папки `models` и `output`.

**Структура папок**

```text
Magic Video portable/
├── Magic Video.exe
├── runtime/                      # stable-diffusion.cpp, CUDA runtime, ffmpeg
├── models/
│   ├── diffusion_models/         # основные модели генерации
│   ├── text_encoders/            # текстовые энкодеры, vision projector, connector
│   ├── vae/                      # video VAE и audio VAE
│   ├── loras/                    # LoRA
│   └── latent_upscale_models/    # LTX spatial upscaler, необязательно
└── output/                       # готовые ролики
```

## Где скачать модели

> [!IMPORTANT]
> Для одного режима нужно скачать **все обязательные компоненты**, а не только файл diffusion-модели. Выбирайте один подходящий файл из вариантов каждого компонента. После копирования файлов нажмите **Refresh models**.

### MiniMax H3

I2V и T2V используют FL2VA / Hybrid веса. Ref2VA использует отдельные Ref2VA веса. Общие для всех режимов H3: video VAE, audio VAE и текстовый энкодер.

| Компонент | Источник | Куда положить |
| --- | --- | --- |
| Diffusion I2V/T2V | [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/diffusion_models) · [GGUF leejet](https://huggingface.co/leejet/MiniMax-H3-GGUF/tree/main) · [GGUF unsloth Q2/Q3](https://huggingface.co/unsloth/MiniMax-H3-GGUF/tree/main) | `models/diffusion_models/` |
| Diffusion Ref2VA | [minimax_h3_ref2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) · [GGUF unsloth](https://huggingface.co/unsloth/MiniMax-H3-GGUF/tree/main) · [GGUF leejet](https://huggingface.co/leejet/MiniMax-H3-GGUF/tree/main) | `models/diffusion_models/` |
| Текстовый энкодер 32B | [leejet/MiniMax-H3-GGUF](https://huggingface.co/leejet/MiniMax-H3-GGUF/tree/main): `qwen3vl_32b_minimax_h3-Q2_K_M.gguf` или `Q4_K_M` | `models/text_encoders/` |
| Текстовый энкодер 4B | [Qwen3-VL-4B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct-GGUF/tree/main) | `models/text_encoders/` |
| ClipProj для Qwen3-VL-4B/8B | [NicoLab28/ClipProj-MiniMax-H3](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3) | `models/text_encoders/` |
| Vision projector для кадров и референсов | `mmproj` из [Qwen3-VL-4B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct-GGUF/tree/main) | `models/text_encoders/` |
| Video VAE | [minimax_h3_video_vae_fp16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/vae/minimax_h3_video_vae_fp16.safetensors) | `models/vae/` |
| Audio VAE | [minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/vae/minimax_h3_audio_vae_fp32.safetensors) | `models/vae/` |
| Turbo LoRA, необязательно | [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo/tree/main) · [Ref2VA 4-step](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/loras) | `models/loras/` |

Официальный 32B-энкодер уже содержит нужные слои MiniMax. Для обычного Qwen3-VL-4B/8B обязателен совместимый ClipProj, а для I2V и Ref2VA ещё и vision projector. FP4/NVFP4/AWQ-сборки энкодера программа не использует.

Для Ref2VA в промпте на референсы ссылаются как на `<Picture 1>`, `<Video 1>`, `<Audio 1>` в порядке списка. Можно добавить до 9 картинок, 3 видео и 3 аудио. Референс-видео: AVI MJPEG/RGB24, WebP или VP8 WebM, не H.264 MP4.

Вместо штатного video VAE можно выбрать [Sol-H3-VAE](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae) (`minimax_h3_sol_vae_fp16.safetensors`). Это более быстрый video decoder; audio VAE остаётся прежним. По умолчанию лучше начинать со штатного `minimax_h3_video_vae_fp16`.

Подробности по компонентам: [документация stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/minimax_h3.md).

### Wan 2.2

| Компонент | Источник | Куда положить |
| --- | --- | --- |
| I2V A14B, low и high noise | [Comfy-Org Wan 2.2](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models) · [GGUF QuantStack](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF/tree/main) | `models/diffusion_models/` |
| T2V A14B, low и high noise | [Comfy-Org Wan 2.2](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/diffusion_models) · [GGUF QuantStack](https://huggingface.co/QuantStack/Wan2.2-T2V-A14B-GGUF/tree/main) | `models/diffusion_models/` |
| VACE Fun A14B для Reference to Video | [Comfy FP8](https://huggingface.co/Comfy-Org/Wan-2.2/tree/main/split_files/diffusion_models) · [GGUF](https://huggingface.co/QuantStack/Wan2.2-VACE-Fun-A14B-GGUF/tree/main) | `models/diffusion_models/` |
| Текстовый энкодер UMT5-XXL | [umt5_xxl_fp8](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors) · [GGUF](https://huggingface.co/city96/umt5-xxl-encoder-gguf/tree/main) | `models/text_encoders/` |
| VAE | [wan_2.1_vae.safetensors](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/vae/wan_2.1_vae.safetensors) | `models/vae/` |
| Lightning LoRA, необязательно | [Comfy-Org Wan 2.2 loras](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/tree/main/split_files/loras) | `models/loras/` |

Для I2V и T2V нужны **оба** файла: low noise и high noise. I2V-веса не подходят для Text to Video, T2V-веса не подходят для Image to Video. Reference to Video берёт VACE, а не Remix/I2V.

### HunyuanVideo 1.5

| Компонент | Источник | Куда положить |
| --- | --- | --- |
| Diffusion T2V | [Comfy-Org HunyuanVideo 1.5](https://huggingface.co/Comfy-Org/HunyuanVideo_1.5_repackaged/tree/main/split_files/diffusion_models) · [GGUF T2V 480p](https://huggingface.co/jayn7/HunyuanVideo-1.5_T2V_480p-GGUF/tree/main/480p) · [GGUF T2V 720p](https://huggingface.co/jayn7/HunyuanVideo-1.5_T2V_720p-GGUF/tree/main/720p) | `models/diffusion_models/` |
| Diffusion I2V | [GGUF I2V 480p](https://huggingface.co/jayn7/HunyuanVideo-1.5_I2V_480p-GGUF/tree/main) · [GGUF I2V 720p](https://huggingface.co/jayn7/HunyuanVideo-1.5_I2V_720p-GGUF/tree/main) | `models/diffusion_models/` |
| Qwen2.5-VL 7B | [mradermacher GGUF](https://huggingface.co/mradermacher/Qwen2.5-VL-7B-Instruct-GGUF/tree/main) | `models/text_encoders/` |
| ByT5 | [byt5_small_glyphxl](https://huggingface.co/Comfy-Org/HunyuanVideo_1.5_repackaged/tree/main/split_files/text_encoders) | `models/text_encoders/` |
| VAE | [hunyuanvideo15_vae_fp16.safetensors](https://huggingface.co/Comfy-Org/HunyuanVideo_1.5_repackaged/tree/main/split_files/vae) | `models/vae/` |

I2V и T2V используют разные diffusion-файлы. Ref2VA у Hunyuan в этой программе нет.

### LTX 2.3

| Компонент | Источник | Куда положить |
| --- | --- | --- |
| Diffusion | [unsloth/LTX-2.3-GGUF](https://huggingface.co/unsloth/LTX-2.3-GGUF/tree/main) · [Kijai safetensors](https://huggingface.co/Kijai/LTX2.3_comfy/tree/main/diffusion_models) | `models/diffusion_models/` |
| Gemma 3 12B | [unsloth/gemma-3-12b-it-GGUF](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/tree/main) | `models/text_encoders/` |
| Embeddings connectors | [unsloth/LTX-2.3-GGUF text_encoders](https://huggingface.co/unsloth/LTX-2.3-GGUF/tree/main/text_encoders) | `models/text_encoders/` |
| Video VAE | [unsloth/LTX-2.3-GGUF vae](https://huggingface.co/unsloth/LTX-2.3-GGUF/tree/main/vae) | `models/vae/` |
| Audio VAE | [unsloth/LTX-2.3-GGUF vae](https://huggingface.co/unsloth/LTX-2.3-GGUF/tree/main/vae) | `models/vae/` |
| Spatial upscaler, необязательно | [ltx-2.3-spatial-upscaler-x2-1.1](https://huggingface.co/Lightricks/LTX-2.3/resolve/main/ltx-2.3-spatial-upscaler-x2-1.1.safetensors) | `models/latent_upscale_models/` |

### LTX 2.5

| Компонент | Источник | Куда положить |
| --- | --- | --- |
| Diffusion | [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models) · [GGUF](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/tree/main) | `models/diffusion_models/` |
| Gemma 4 12B with projection | [gemma4-12b-with-proj-ltx-2.5](https://huggingface.co/Lightricks/LTX-2.5/tree/main/text_encoders): для 8 ГБ берите `...-comfy-int8-convrot.safetensors` | `models/text_encoders/` |
| Video VAE | [ltx-2.5-video-vae-conv-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/blob/main/vae/ltx-2.5-video-vae-conv-bf16.safetensors) | `models/vae/` |
| Audio VAE | [ltx-2.5-audio-vae-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/blob/main/vae/ltx-2.5-audio-vae-bf16.safetensors) | `models/vae/` |
| Spatial upscaler, необязательно | [ltx-2.5-latent-spatial-upscaler-x2](https://huggingface.co/Lightricks/LTX-2.5/blob/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors) | `models/latent_upscale_models/` |

Для LTX-2.5 нужен именно LTX Gemma 4 **with projection**. Обычный Gemma 4 не подходит. Video VAE должен быть **conv**-вариантом: diffusion decoder программа не использует. Репозиторий Lightricks может требовать принятия условий на Hugging Face.

## Подборка для видеокарт с 8 и 16 ГБ

Ниже — **стартовые варианты**, а не гарантированные требования к памяти: размер файла на диске не равен пиковому расходу VRAM. На результат влияют разрешение, длительность, число референсов, энкодер, свободная VRAM, драйвер и версия runtime. Начните с короткого ролика и небольшого разрешения. Если памяти не хватает, уменьшите разрешение или длительность; где доступно, включите offload.

Проверка portable-сборки шла на RTX 4070 Ti SUPER 16 ГБ. На картах с **8 ГБ** программа держит текстовый энкодер на CPU и выгружает веса в ОЗУ, поэтому одной видеопамяти мало: нужен минимум **32 ГБ ОЗУ**. С 16 ГБ ОЗУ Windows начнёт писать в файл подкачки, и генерация станет очень медленной или оборвётся.

| Видеопамять | ОЗУ | Режим и основной файл | Остальные компоненты | Что ожидать |
| --- | --- | --- | --- | --- |
| **8 ГБ** | **32 ГБ** | MiniMax H3 FL2VA [`minimax_h3_fl2va_pruned-Q2_K.gguf`](https://huggingface.co/unsloth/MiniMax-H3-GGUF/blob/main/minimax_h3_fl2va_pruned-Q2_K.gguf), около 6,7 ГБ | Video VAE, audio VAE; Qwen3-VL-4B Q4_K_M + ClipProj + mmproj | Основной стартовый комплект для I2V/T2V на 8 ГБ. Начинайте около 0.3 МП и 2–3 секунд. Q2 заметно грубее Q4. |
| **8 ГБ** | **32 ГБ** | MiniMax H3 Ref2VA [`minimax_h3_ref2va_pruned-Q2_K.gguf`](https://huggingface.co/unsloth/MiniMax-H3-GGUF/blob/main/minimax_h3_ref2va_pruned-Q2_K.gguf) или [`...-Q2_K_M.gguf`](https://huggingface.co/leejet/MiniMax-H3-GGUF/blob/main/minimax_h3_ref2va_pruned-Q2_K_M.gguf), около 6,7 ГБ | Те же VAE и 4B-энкодер, что для I2V | Для Reference to Video. На 8 ГБ берите 1 референс: каждый следующий увеличивает память и время encode. |
| **8 ГБ** | **32 ГБ** | HunyuanVideo 1.5 GGUF Q4_K_M 480p: [T2V](https://huggingface.co/jayn7/HunyuanVideo-1.5_T2V_480p-GGUF/blob/main/480p/hunyuanvideo1.5_480p_t2v-Q4_K_M.gguf) или [I2V](https://huggingface.co/jayn7/HunyuanVideo-1.5_I2V_480p-GGUF/blob/main/480p/hunyuanvideo1.5_480p_i2v-Q4_K_M.gguf), около 5,1 ГБ | Qwen2.5-VL 7B Q4_K_M, ByT5, Hunyuan VAE | Самый лёгкий вход в T2V/I2V. I2V и T2V — разные файлы. Держитесь 480p и короткого ролика. |
| **8 ГБ** | **32 ГБ** | Wan 2.2 I2V или T2V A14B GGUF Q3_K_M, около 7,2 ГБ на эксперта | Low + high noise, UMT5-XXL Q4_K_M, `wan_2.1_vae` | Рабочий вариант при коротком ролике и низком разрешении. Оба эксперта лежат в ОЗУ, на GPU — по одному. |
| **8 ГБ** | **32 ГБ**, лучше 48 ГБ | LTX-2.3 distilled [`ltx-2.3-22b-distilled-Q3_K_M.gguf`](https://huggingface.co/unsloth/LTX-2.3-GGUF/blob/main/distilled/ltx-2.3-22b-distilled-Q3_K_M.gguf), около 10,8 ГБ | Gemma 3 12B Q4, connectors, video/audio VAE | Ролики со звуком. Spatial upscaler на 8 ГБ лучше не включать. |
| **8 ГБ** | **48 ГБ** | LTX-2.5 distilled [`ltx-2.5-22b-distilled-transformer-Q3_K_M.gguf`](https://huggingface.co/vantagewithai/LTX-2.5-GGUF/blob/main/distilled/ltx-2.5-22b-distilled-transformer-Q3_K_M.gguf), около 12,9 ГБ | Gemma 4 with-proj `int8_convrot`, conv video VAE, audio VAE | Самый тяжёлый комплект на 8 ГБ. Нужна сильная квантизация, низкое разрешение и много ОЗУ. |
| **16 ГБ** | **32 ГБ** | MiniMax H3 FL2VA `int8_convrot` или GGUF Q4_K_M | Video VAE, audio VAE; 32B Q2_K_M **или** Qwen3-VL-4B + ClipProj + mmproj | Основной стартовый комплект для I2V/T2V. На 16 ГБ разумнее начинать около 0.3 МП и нескольких секунд. |
| **16 ГБ** | **32 ГБ** | MiniMax H3 Ref2VA `int8_convrot` | Те же VAE и энкодер, что для I2V | Для Reference to Video. Каждый референс увеличивает расход памяти и время encode, особенно на высоком разрешении. |
| **16 ГБ** | **32 ГБ** | HunyuanVideo 1.5 GGUF Q4/Q5 | Qwen2.5-VL 7B Q4_K_M, ByT5, Hunyuan VAE | Более лёгкий вход в T2V/I2V, чем полные 14B Wan. I2V и T2V — разные файлы. |
| **16 ГБ** | **32 ГБ** | Wan 2.2 I2V или T2V A14B FP8 / GGUF | Low + high noise, UMT5 FP8, `wan_2.1_vae` | Рабочий вариант при коротком ролике. Два эксперта и высокое разрешение быстро упираются в 16 ГБ. |
| **16 ГБ** | **32 ГБ** | LTX-2.3 distilled GGUF | Gemma 3 12B, connectors, video/audio VAE | Подходит для роликов со звуком. Spatial upscaler необязателен и добавляет расход памяти. |
| **16 ГБ** | **32 ГБ**, лучше 48 ГБ | LTX-2.5 distilled | Gemma 4 with-proj, conv video VAE, audio VAE | Тяжёлый комплект. Может потребоваться более сильная квантизация и аккуратное разрешение. |

Если на 8 ГБ остаётся запас, можно попробовать MiniMax H3 Q3_K вместо Q2_K: файл около 8,8 ГБ, качество выше, но выгрузка в ОЗУ почти неизбежна. Официальный 32B-энкодер Q2_K_M на 8 ГБ лучше не ставить: он занимает около 13 ГБ ОЗУ сам по себе, поэтому для него нужно уже **48 ГБ ОЗУ**.

Q2, Q3, Q4 и INT8 уменьшают размер весов ценой возможной потери качества относительно менее сжатых вариантов. Turbo/Lightning ускоряют генерацию и обычно требуют меньше шагов, но результат грубее, чем у полной модели на 20–30 шагах.

## Лицензии моделей

У каждой модели, LoRA и отдельно распространяемого компонента свои условия использования. У MiniMax H3, Wan, HunyuanVideo, LTX, Gemma, Qwen и сторонних квантизаций — собственные лицензии авторов. Перед скачиванием, распространением или коммерческим использованием проверьте актуальные лицензии на страницах соответствующих репозиториев.
