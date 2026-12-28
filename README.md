# DRAXSUS — Вертикальный ролик «Криштиану Роналду» (Reels / Shorts / TikTok)

Архив готового проекта и всех производственных материалов для передачи заказчику: два финальных мастера (`_IG` и `_CLEAN`), утверждённые и резервные листы персонажей, исходные референсные фото, 5 локаций `9:16`, все 10 сгенерированных видеоклипов (в `1080p` и `720p`), оригинальное видео вращения карточки и полный реестр использованных промптов.

---

## 1. Структура папок

```text
├── 01_Финальные_ролики/
│   ├── DRAXSUS_Роналду_IG_1080x1920.mp4               # Мастер для Instagram Reels (титры, цифры, CTA «РОНАЛДУ»)
│   └── DRAXSUS_Роналду_CLEAN_без_текста_1080x1920.mp4 # Чистая версия без экранного текста
├── 02_Персонажи_листы/
│   ├── Роналду_15_лет_Лиссабон_УТВЕРЖДЁН.png          # 3-панельный лист Эпохи 1 (2736×1536 PNG)
│   ├── Роналду_15_лет_Лиссабон_вариант_2_резерв.png
│   ├── Роналду_31_год_пик_УТВЕРЖДЁН.png               # 3-панельный лист Эпохи 2 (2736×1536 PNG)
│   └── Роналду_31_год_пик_вариант_1_резерв.png
├── 03_Исходные_референсы_персонажей/
│   ├── Роналду_15_лет/                                # Исходные фото для генерации Листа №1
│   └── Роналду_31_год/                                # Исходные фото для генерации Листа №2
├── 04_Локации/
│   ├── L1_Больничная_палата_Лиссабон_ночь.png         # 1530×2720 PNG (9:16)
│   ├── L2_Тренировочное_поле_Лиссабон_дождь.png       # 1530×2720 PNG (9:16)
│   ├── L3_Подтрибунный_тоннель_ночь.png               # 1530×2720 PNG (9:16)
│   ├── L4_Ночной_стадион_дождь.png                    # 1530×2720 PNG (9:16)
│   └── L5_Одинокий_луч_прожектора.png                 # 1530×2720 PNG (9:16)
├── 05_Сгенерированные_клипы/
│   ├── 1080p_финальные/                               # Все 10 клипов после апскейла (1080×1920, 30 fps)
│   └── 720p_исходники/                                # Оригинальные генерации Muse Video 2.0 (720×1280, 24 fps)
└── 06_Карточка_и_пэкшот/
    ├── Видео_вращения_карты_оригинал.mp4              # Реальная карточка в магнитном картхолдере (без ИИ)
    └── Референс_оформления_пэкшота_IG.jpg             # Визуальный ориентир вёрстки CTA
```

---

## 2. Как делался проект

### Идея и драматургия (Формат А — киноистория)
Вертикальная мини-документалка **`9:16`**, **`59.71 сек`** о пути Криштиану Роналду через 2 контрастные визуальные эпохи — **без клубных логотипов и спонсоров в ИИ-кадрах** и с показом **реальной карточки только в финальном пэкшоте**:
1. **00:00–00:05.30 — Хук:** пульсирующий монитор ЭКГ в ночной палате (`68 → 138 ♥`), без карты и бренда.
2. **00:05.30–00:18.83 — Контекст (Лиссабон, 15 лет):** диагноз тахикардии, операция, возвращение под дождём на мокрое поле академии.
3. **00:18.83–00:39.53 — Эскалация (пик карьеры, белая длиннорукавная форма):** выход из тоннеля в свет прожекторов, рывок, гол в девятку, минималистичные титры (`5× ЗОЛОТОЙ МЯЧ`, `5× ЛИГА ЧЕМПИОНОВ`, `140 ГОЛОВ В ЛЧ`, `992 ОФИЦИАЛЬНЫХ ГОЛА`), культовый прыжок.
4. **00:39.53–00:50.80 — Пик и твист:** замедленный флешбэк 15-летнего мальчишки (ладонь на груди), одинокий вертикальный луч прожектора и переход в чёрный студийный фон.
5. **00:50.80–00:59.71 — Пэкшот и CTA:** реальное вращение карточки в прозрачном магнитном картхолдере (без генерации лицевой стороны ИИ), крупный призыв `НАПИШИ В КОММЕНТАРИЯХ «РОНАЛДУ»`.

### Инструменты и пайплайн
1. **Листы персонажей (Higgsfield · `FLUX 3.1 Image`, `2k PNG`, `16:9`):**
   - По 4 исходным фото каждой эпохи сгенерированы чистые 3-панельные листы (анфас, ¾, полный рост) без клубных логотипов и спонсоров.
   - Утверждённые листы загружены полными PNG (`2736×1536`, `type: "media_input"`) в `My Elements / Characters` (исключён баг сжатия превью).
   - *Примечание:* первоначальный тест на `Seedream 5.5` отклонён платформой по `ip_detected` (с автоматическим возвратом кредитов), поэтому выбран `FLUX 3.1 Image`.
2. **Локации (Higgsfield · `Nano Banana 3`, `2k PNG`, `9:16`, `thinking_level: high`):**
   - Сгенерированы сразу вертикально (`1530×2720`) без людей и логотипов в единой ночной световой дуге, загружены полными PNG в `My Elements / Locations`.
3. **Видеоклипы (Higgsfield · `Muse Video 2.0`, `9:16`, `4 с`, `720p`):**
   - 10 клипов с привязкой к созданным `My Elements` персонажей и локаций (`<<<element_id>>>`).
   - Для сцен на большом стадионе (`5A` и `6B`) после ложных срабатываний модерации перешли на съёмку строго со спины / в контровом силуэте с привязкой только к локации `L4`.
4. **Апскейл (Higgsfield · `Bytedance Video Upscale`, `1080p`, `30 fps`, `aigc standard`):**
   - Все 10 вошедших в монтаж клипов апскейлены до `1080×1920 @ 30 fps`.
   - Реальное видео карточки масштабировано локально в FFmpeg (`Lanczos` + лёгкий `unsharp`), чтобы на 100% сохранить резкость надписей `КРИШТИАНУ РОНАЛДУ`, `22/24` и автографа.
5. **Озвучка, музыка и саунд-дизайн (FFmpeg + Python):**
   - Озвучка (9 кусков, ElevenLabs — мужской документальный голос `Igor`) очищена от краевой тишины и нормализована в два прохода `loudnorm`.
   - Музыка (`Relentless Rise`, **Google Flow Music**): вырезан брак генерации в начале (`0:00–0:05.03`), добавлен `fade-in 0.3 с`, `high-pass 40 Hz`, EQ-вырез `-3 dB` на `2750 Hz` (`Q=1.0`) и `-1.5 dB` на `300 Hz` под голос диктора; старт сдвинут на `00:11.03` так, чтобы пик оркестра совпал с `07_twist_boy` (`00:39.5`), а спад перкуссии — с `0.50 с` паузой перед разворотом карты (`00:54.0`).
   - Автодакинг музыки (`-20…-23 dB` под речью, `-12.5…-14 dB` в паузах, плавный `fade-out 1.4 с` в конце).
   - Точечные SFX: ускоряющийся пульс и писк ЭКГ (`85 → 170 BPM`), розжиг хирургической лампы, дождь, переходы `whoosh`, удар мяча в мокрую сетку.
   - Итоговый мастер-звук: **`-14.0 LUFS`**, LRA `3.0 LU`, True Peak **`-2.0 dBFS`**.
6. **Монтаж и полировка (Remotion + FFmpeg):**
   - Вёрстка титров (Montserrat), анимированный счётчик `940 → 992`, мерцание вспышек стадиона, плавный замедленный флешбэк, подъём карточки в пэкшоте для защиты от интерфейса Instagram Reels (`safe zones`: сверху `15%`, снизу `35%`, слева `11%`, справа `18%`).
   - Выполнена режиссёрская полировка (раунд 1): уточнена синхронизация склеек `5B`/`6A`/`6B` под слоги диктора, поднята карточка и перебалансирован CTA, усилены подложки под `5×` и `140`, поднят эпиграф `8A` над лучом света.

### Технические параметры финальных файлов
- **Формат:** `MP4 (H.264 / AAC 48 kHz stereo)`
- **Разрешение и частота:** `1080×1920` (`9:16`), `30 fps`
- **Длительность:** `59.71 с` (`1 791` кадров)
- **Размер:** `~71 MB` каждый файл (`~10 Mbps`)
- **Громкость:** `-14.0 LUFS`, True Peak `-2.0 dBFS`

### Сводка затрат в Higgsfield
- Лист персонажа №1 (`FLUX 3.1 Image` 2K ×2): **`4.00 кр.`** *(предыдущая попытка `Seedream 5.5` — возврат `0`)*
- Лист персонажа №2 (`FLUX 3.1 Image` 2K ×2): **`4.00 кр.`**
- 5 локаций `L1–L5` (`Nano Banana 3` 2K `high` ×5): **`3.75 кр.`**
- 10 видеоклипов `Muse Video 2.0` (`4 с`): **`44.00 кр.`** (`40.0` за 10 готовых + `4.0` за 1 сбой `lookup_failed` без возврата; 4 отказа `nsfw` автоматически вернулись)
- Апскейл 10 клипов (`Bytedance Video Upscale` 1080p 30fps `standard`): **`8.00 кр.`**
- Сохранение всех 7 элементов в `My Elements`, монтаж, озвучка, музыка и SFX: **`0.00 кр.`**
- **Итого:** **`63.75` кредитов** (при лимите `150 кр.`).

> **Важно перед публикацией:** проверить коммерческую лицензию трека `Relentless Rise.wav` (Google Flow Music) на своём тарифе.

---

## 3. Все использованные промпты

### 3.1. Листы персонажей (`FLUX 3.1 Image`, `2k PNG`, `16:9`, `mode: quality`)

**Лист №1 — Роналду, 15 лет (Лиссабон, чистая тёмная тренировочная форма)**
*Входы:* `01_анфас.jpg`, `02_три_четверти.jpg`, `04_профиль.jpg`, `05_дополнительный_юный.jpg`
```text
Clean three-panel photographic character turnaround sheet on a uniform matte neutral mid-grey studio backdrop, depicting the slender 15-year-old Portuguese teenage male football player from the reference portraits. Identical face, brow, nose, jawline, and lean narrow teenage build across all three panels, with uniform natural dark brown-black short wavy curly hair and a calm serious neutral expression. Wearing a solid unpatterned dark navy matte woven polyester short-sleeve training shirt with completely blank chest and sleeves, plain solid black athletic shorts, plain black socks, and worn black leather football boots. Left panel: head-and-shoulders straight-on front portrait. Center panel: chest-up three-quarter portrait turned 35 degrees to the right. Right panel: full-body standing pose from head to boots showing slender teenage proportions. Soft diffused neutral overcast studio lighting with gentle side modeling, 50mm prime lens, f/4 deep sharp focus across all three panels, natural skin texture and subtle photographic film grain.
```

**Лист №2 — Роналду, 31 год (пик, чистая белая длиннорукавная форма)**
*Входы:* `01_анфас.jpg`, `03_полный_рост_с_мячом.jpg`, `04_полный_рост_белая_форма.jpg`, `05_стойка_белая_форма.jpg`
```text
Clean three-panel photographic character turnaround sheet on a uniform matte neutral mid-grey studio backdrop, depicting the athletic 31-year-old Portuguese male football player from the reference portraits. Identical face, brow, cheekbones, nose, defined jawline, and lean muscular build across all three panels, with uniform short dark brown-black neatly styled hair and a calm intense focused expression. Wearing a solid unpatterned matte pure white woven polyester long-sleeve football jersey with completely blank chest and sleeves, plain solid pure white athletic shorts, plain solid white knee-high football socks, and sleek dark matte black football boots. Left panel: head-and-shoulders straight-on front portrait. Center panel: chest-up three-quarter portrait turned 35 degrees to the right. Right panel: full-body standing pose from head to boots showing lean muscular footballer proportions. Soft diffused neutral overcast studio lighting with gentle side modeling, 50mm prime lens, f/4 deep sharp focus across all three panels, natural skin pores and subtle photographic film grain.
```

---

### 3.2. Локации (`Nano Banana 3`, `2k PNG`, `9:16`, `thinking_level: high`)

**L1 — Больничная палата ночью (Лиссабон, 2000)**
```text
Empty dim European hospital room at night in Lisbon circa 2000, vertical 9:16 composition. Tall rain-streaked glass window on the right letting in cool blue-grey urban streetlight glow, empty white metal hospital bed with wrinkled pale linen sheets in the lower left foreground, small bedside medical heart monitor screen casting a soft teal-green glow onto matte plaster walls, muted dark tiled floor. Quiet lonely nocturnal atmosphere, cold tungsten-teal color contrast, 35mm prime lens, f/2.0 shallow depth of field, fine natural film grain, completely uninhabited empty room.
```

**L2 — Мокрое тренировочное поле академии (Лиссабон, 2000)**
```text
Empty modest youth academy football training pitch in Lisbon on a rainy night circa 2000, vertical 9:16 composition. Low eye-level perspective looking across wet worn natural grass glistening with puddles and rain droplets, fine steady rain streaks illuminated by two aging elevated stadium lamp posts casting warm-amber and cool-white misty cones of light through humid night air, simple dark concrete perimeter wall, chain-link fence, and empty small tiered bleachers fading into dark mist in the background. Uncluttered dark central pitch area, 35mm anamorphic lens, f/2.0 shallow depth of field, natural film grain, completely empty field with nobody present.
```

**L3 — Подтрибунный тоннель ночью**
```text
Empty concrete players stadium tunnel at night leading out onto a massive football pitch, vertical 9:16 symmetrical one-point perspective. Dark textured matte charcoal concrete walls with subtle overhead recessed utility strip lights reflecting off a damp black rubberized floor, framed toward the distant bright rectangular exit flooded with intense cold white floodlight beams cutting through stadium mist and swirling rain. Unbranded clean architectural surfaces with completely blank walls, 28mm wide-angle prime lens, f/2.4 crisp depth leading into bright backlight bloom, natural film grain, completely empty tunnel.
```

**L4 — Ночной европейский стадион под дождём**
```text
Empty world-class European football stadium pitch at night during light rain, vertical 9:16 composition. Low ground-level angle slightly above glistening wet dark emerald grass with painted white touchline, towering multi-tier stadium stands rising into soft bokeh darkness in the upper background under a bright crown of hard white overhead floodlight towers cutting through humid night mist and falling rain droplets, warm distant specks of stadium lights along the blurred tiers, unbranded clean perimeter boards out of focus. 35mm anamorphic lens, f/2.0 shallow depth of field, rich dark contrast and natural film grain, completely empty pitch.
```

**L5 — Одинокий вертикальный луч прожектора в темноте**
```text
Empty pitch-black night football stadium interior illuminated by a single narrow vertical overhead spotlight beam, vertical 9:16 composition. Deep matte near-black void filling the upper and side edges of the frame, one crisp cool-white volumetric cone of light descending straight down the center through fine drifting rain droplets and suspended mist onto a small circular patch of dark glistening wet grass at the bottom third. High-contrast chiaroscuro lighting, clean dark negative space around the beam, 50mm prime lens, f/2.0 shallow depth of field, fine photographic film grain, completely empty pitch.
```

---

### 3.3. Все 10 финальных видеоклипов (`Muse Video 2.0`, `9:16`, `4 с`, `720p`)

*(Ниже приведены финальные сработавшие промпты. Условные метки `[ЭЛЕМЕНТ: ...]` в API передавались как `<<<UUID>>>` соответствующих элементов из `My Elements`.)*

**01 — Хук: монитор ЭКГ в палате (`01_Хук_монитор_ЭКГ`)**
```text
Tight macro close-up of the retro bedside CRT medical heart monitor screen inside the dim nocturnal hospital room [ЭЛЕМЕНТ: L1], vertical 9:16 framing. Opening frame fills the center with the glowing teal-green ECG waveform line tracing across dark curved glass, reflecting soft blue rainlight from the window. A single continuous beat: the pulsing heartbeat spikes steadily accelerate faster and closer together across the screen while the soft teal reflection flickers on the dark bezel. Locked slow straight dolly push-in, 85mm macro lens, f/2.0 shallow depth of field, stable dim hospital lighting, fine film grain.
```

**02 (`2A`) — Подросток у окна в палате (`02_2A_Подросток_у_окна`)**
```text
Medium rear-three-quarter silhouette shot inside the dim nocturnal hospital room [ЭЛЕМЕНТ: L1], vertical 9:16 framing. Opening frame shows the slender 15-year-old boy [ЭЛЕМЕНТ: Роналду 15 лет] from behind in a plain dark t-shirt standing alone by the tall rain-streaked glass window, cold blue-grey streetlight illuminating his outline and wet window droplets. One continuous beat: his shoulders rise in a slow quiet breath, he gently rests his right palm over the left side of his chest while watching rain slide down the glass. Slow steady forward push-in, 50mm prime lens, f/2.0 shallow depth of field, stable moody blue-teal lighting, fine film grain.
```

**03 (`2B`) — Операционная лампа (`03_2B_Операционная_лампа`)**
```text
Low-angle macro shot looking straight up at a circular multi-bulb surgical operating lamp suspended in a dark quiet hospital room, vertical 9:16 framing. Opening frame holds the dark metallic rim centered against matte grey shadows. One continuous beat: the central surgical lights ignite in a stark cold-white sterile glow, lens flare blooming softly across the glass reflectors while subtle dust motes drift through the sharp downward cone of light. Locked-off static tripod camera, 50mm prime lens, f/2.4, crisp clinical cold-white lighting, fine photographic grain.
```

**04 (`3A`) — Бутсы и мяч в луже (`04_3A_Бутсы_и_мяч_в_луже`)**
```text
Low ground-level close-up on the wet muddy grass and puddles of the rainy night training pitch [ЭЛЕМЕНТ: L2], vertical 9:16 framing. Opening frame places a scuffed classic white-and-black leather football resting in a shallow rainwater puddle in the lower center, with warm-amber and cool floodlight streaks reflecting in the water. One continuous beat: a worn black leather football boot steps cleanly beside the ball and taps it forward, sending a crisp spray of rainwater droplets catching the floodlight glow. Locked-off low static shot, 50mm lens, f/2.0 shallow depth of field, steady rain streaks, fine film grain.
```

**05 (`3B`) — Подросток на мокром поле (`05_3B_Подросток_на_мокром_поле`)**
```text
Medium three-quarter shot on the rain-soaked night academy pitch [ЭЛЕМЕНТ: L2], vertical 9:16 framing. Opening frame centers the slender 15-year-old footballer [ЭЛЕМЕНТ: Роналду 15 лет] standing alone in the steady rain wearing his plain solid dark navy short-sleeve training shirt with blank chest and plain black shorts, backlit by the misty amber and cool-white floodlight towers. One continuous beat: he presses his right palm briefly against his chest over his heart, exhales visible white mist into the cold night air, lowers his hand with focused determination, and takes a strong stride forward toward a football on the wet grass. Smooth slow lateral dolly tracking right, 50mm anamorphic lens, f/2.0 shallow depth of field, stable rain lighting, natural film grain.
```

**06 (`4A`) — Выход из тоннеля (`06_4A_Выход_из_тоннеля`)**
```text
Medium-wide rear tracking shot inside the dark symmetrical concrete players tunnel [ЭЛЕМЕНТ: L3], vertical 9:16 framing. Opening frame shows the athletic footballer [ЭЛЕМЕНТ: Роналду 31 год] strictly from behind walking away from camera in his plain solid pure white long-sleeve football jersey and white shorts toward the blazing cold-white stadium exit ahead. One continuous beat: he walks forward with poised athletic strides across the wet dimpled rubber floor, his white silhouette sharpening as intense white stadium floodlights and drifting rain mist wash over his shoulders. Smooth forward tracking shot matching his walking pace, 35mm prime lens, f/2.0, stable backlit contrast, fine film grain.
```

**07 (`5A`) — Рывок по мокрому газону (`07_5A_Рывок_по_газону`)**
```text
Low-angle rear tracking shot on the rain-soaked night stadium pitch [ЭЛЕМЕНТ: L4], vertical 9:16 framing. Opening frame views an athletic male footballer with short dark hair strictly from behind wearing an entirely plain solid pure white long-sleeve football jersey with blank back and sleeves, plain pure white shorts, white knee-high socks, and sleek dark matte black boots dribbling a classic black-and-white football at speed across glistening wet emerald grass. One continuous beat: he explodes into a powerful forward sprint down the rain-slicked pitch under bright overhead white floodlights, spraying crisp shimmering arcs of rainwater droplets from beneath his boots while towering dark multi-tier stands rush past in blurred bokeh. Fast smooth low forward tracking shot staying behind the runner, 35mm anamorphic lens, f/2.0 shallow depth of field, stable night stadium floodlights, fine film grain.
```

**08 (`5B`) — Гол в мокрую сетку (`08_5B_Гол_в_мокрую_сетку`)**
```text
Tight close-up of the upper corner of a white football goal net in the rainy night stadium [ЭЛЕМЕНТ: L4], vertical 9:16 framing. Opening frame shows glistening rain-soaked mesh cords stretched taut against blurred dark stadium stands and bright white floodlight bokeh. One continuous beat: a football strikes hard into the top corner of the wet net, bulging the mesh sharply backward and exploding a shimmering mist of water droplets illuminated by the strong backlight. Locked-off static camera, 85mm prime lens, f/2.0 shallow depth of field, stable night stadium lighting, natural film grain.
```

**09 (`6B`) — Фирменный прыжок и приземление (`09_6B_Фирменный_прыжок`)**
```text
Low-angle rear backlit silhouette shot on the rain-soaked night stadium pitch [ЭЛЕМЕНТ: L4], vertical 9:16 framing. Opening frame views a tall lean muscular male footballer with short dark hair strictly from behind wearing an entirely plain solid pure white long-sleeve football jersey with blank back, plain white shorts, white socks, and dark boots standing beneath towering dark stadium tiers and blazing overhead white floodlights in falling rain. One continuous beat: he leaps high vertically into the rainy night air in crisp white rim light, spins slightly mid-air, and lands firmly on the wet emerald grass with feet planted wide and both arms thrust strongly down and outward at his sides, splashing rainwater droplets around his boots while distant white camera flashes twinkle across the dark stands. Slow steady low-angle push-in, 35mm anamorphic lens, f/2.0 shallow depth of field, hard overhead floodlight rim glow, fine natural film grain.
```

**10 (`7B`) — Одинокий луч света (`10_7B_Одинокий_луч_света`)**
```text
Medium rear shot strictly from behind inside the pitch-black night stadium under the single vertical overhead light cone [ЭЛЕМЕНТ: L5], vertical 9:16 framing. Opening frame centers the athletic footballer [ЭЛЕМЕНТ: Роналду 31 год] viewed strictly from behind wearing his plain solid pure white long-sleeve jersey and plain white shorts, standing motionless in the narrow cool-white volumetric beam surrounded by pure deep blackness and glistening falling rain droplets. One continuous beat: his shoulders rise and drop in a slow composed exhale of visible mist, and he calmly lifts his chin upward toward the vertical beam of light above. Slow steady straight dolly push-in, 50mm prime lens, f/2.0 shallow depth of field, stable high-contrast chiaroscuro lighting, fine photographic film grain.
```
