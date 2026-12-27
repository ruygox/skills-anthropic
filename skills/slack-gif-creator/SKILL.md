---
name: slack-gif-creator
description: Знания и утилиты для создания анимированных GIF, оптимизированных для Slack. Даёт ограничения, инструменты проверки и концепции анимации. Используйте, когда пользователи просят анимированные GIF для Slack, например "make me a GIF of X doing Y for Slack."
license: Complete terms in LICENSE.txt
---

# Slack GIF Creator

Набор инструментов, который даёт утилиты и знания для создания анимированных GIF, оптимизированных для Slack.

## Требования Slack

**Размеры:**
- GIF для эмодзи: 128x128 (рекомендуется)
- GIF для сообщений: 480x480

**Параметры:**
- FPS: 10-30 (ниже: меньше размер файла)
- Цвета: 48-128 (меньше = меньше размер файла)
- Длительность: держите меньше 3 секунд для GIF эмодзи

## Основной процесс

```python
from core.gif_builder import GIFBuilder
from PIL import Image, ImageDraw

# 1. Create builder
builder = GIFBuilder(width=128, height=128, fps=10)

# 2. Generate frames
for i in range(12):
    frame = Image.new('RGB', (128, 128), (240, 248, 255))
    draw = ImageDraw.Draw(frame)

    # Draw your animation using PIL primitives
    # (circles, polygons, lines, etc.)

    builder.add_frame(frame)

# 3. Save with optimization
builder.save('output.gif', num_colors=48, optimize_for_emoji=True)
```

## Рисование графики

### Работа с изображениями, загруженными пользователем
Если пользователь загружает изображение, подумайте, хочет ли он:
- **Использовать его напрямую** (например, "animate this", "split this into frames")
- **Использовать его как вдохновение** (например, "make something like this")

Загружайте изображения и работайте с ними через PIL:
```python
from PIL import Image

uploaded = Image.open('file.png')
# Use directly, or just as reference for colors/style
```

### Рисование с нуля
Когда рисуете графику с нуля, используйте примитивы PIL ImageDraw:

```python
from PIL import ImageDraw

draw = ImageDraw.Draw(frame)

# Circles/ovals
draw.ellipse([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)

# Stars, triangles, any polygon
points = [(x1, y1), (x2, y2), (x3, y3), ...]
draw.polygon(points, fill=(r, g, b), outline=(r, g, b), width=3)

# Lines
draw.line([(x1, y1), (x2, y2)], fill=(r, g, b), width=5)

# Rectangles
draw.rectangle([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)
```

**Не используйте:** шрифты эмодзи (ненадёжны на разных платформах) и не предполагайте, что в этом skill есть заранее упакованная графика.

### Как сделать графику хорошей

Графика должна выглядеть отполированной и творческой, а не базовой. Вот как:

**Используйте более толстые линии**: всегда задавайте `width=2` или выше для контуров и линий. Тонкие линии (width=1) выглядят рваными и любительскими.

**Добавьте визуальную глубину**:
- Используйте градиенты для фонов (`create_gradient_background`)
- Слоите несколько фигур для сложности (например, звезда с меньшей звездой внутри)

**Сделайте фигуры интереснее**:
- Не рисуйте просто обычный круг: добавьте блики, кольца или узоры
- У звёзд может быть свечение (рисуйте более крупные полупрозрачные версии позади)
- Комбинируйте несколько фигур (звёзды + искры, круги + кольца)

**Обращайте внимание на цвета**:
- Используйте яркие дополняющие цвета
- Добавляйте контраст (тёмные контуры на светлых фигурах, светлые контуры на тёмных)
- Думайте о общей композиции

**Для сложных фигур** (сердца, снежинки и т. д.):
- Используйте комбинации многоугольников и эллипсов
- Аккуратно считайте точки для симметрии
- Добавляйте детали (у сердца может быть кривая блика, у снежинок сложные ветви)

Будьте творческими и детальными! Хороший Slack GIF должен выглядеть отполированным, а не как графика-заглушка.

## Доступные утилиты

### GIFBuilder (`core.gif_builder`)
Собирает кадры и оптимизирует для Slack:
```python
builder = GIFBuilder(width=128, height=128, fps=10)
builder.add_frame(frame)  # Add PIL Image
builder.add_frames(frames)  # Add list of frames
builder.save('out.gif', num_colors=48, optimize_for_emoji=True, remove_duplicates=True)
```

### Validators (`core.validators`)
Проверяют, соответствует ли GIF требованиям Slack:
```python
from core.validators import validate_gif, is_slack_ready

# Detailed validation
passes, info = validate_gif('my.gif', is_emoji=True, verbose=True)

# Quick check
if is_slack_ready('my.gif'):
    print("Ready!")
```

### Функции easing (`core.easing`)
Плавное движение вместо линейного:
```python
from core.easing import interpolate

# Progress from 0.0 to 1.0
t = i / (num_frames - 1)

# Apply easing
y = interpolate(start=0, end=400, t=t, easing='ease_out')

# Available: linear, ease_in, ease_out, ease_in_out,
#           bounce_out, elastic_out, back_out
```

### Хелперы кадров (`core.frame_composer`)
Удобные функции для частых нужд:
```python
from core.frame_composer import (
    create_blank_frame,         # Solid color background
    create_gradient_background,  # Vertical gradient
    draw_circle,                # Helper for circles
    draw_text,                  # Simple text rendering
    draw_star                   # 5-pointed star
)
```

## Концепции анимации

### Shake/Vibrate
Смещайте позицию объекта с колебанием:
- Используйте `math.sin()` или `math.cos()` с индексом кадра
- Добавьте небольшие случайные вариации для естественности
- Применяйте к позиции x и/или y

### Pulse/Heartbeat
Ритмично масштабируйте размер объекта:
- Используйте `math.sin(t * frequency * 2 * math.pi)` для плавной пульсации
- Для сердцебиения: два быстрых пульса, затем пауза (подстройте синусоиду)
- Масштабируйте между 0.8 и 1.2 базового размера

### Bounce
Объект падает и отскакивает:
- Используйте `interpolate()` с `easing='bounce_out'` для приземления
- Используйте `easing='ease_in'` для падения (ускорение)
- Применяйте гравитацию, увеличивая скорость по y на каждом кадре

### Spin/Rotate
Вращайте объект вокруг центра:
- PIL: `image.rotate(angle, resample=Image.BICUBIC)`
- Для покачивания: используйте синусоиду для угла вместо линейного изменения

### Fade In/Out
Постепенное появление или исчезновение:
- Создайте изображение RGBA, меняйте альфа-канал
- Или используйте `Image.blend(image1, image2, alpha)`
- Fade in: альфа от 0 до 1
- Fade out: альфа от 1 до 0

### Slide
Переместите объект из-за кадра на позицию:
- Стартовая позиция: за пределами кадра
- Конечная позиция: целевое место
- Используйте `interpolate()` с `easing='ease_out'` для плавной остановки
- Для перелёта: используйте `easing='back_out'`

### Zoom
Масштаб и позиция для эффекта зума:
- Zoom in: масштаб от 0.1 до 2.0, обрезка центра
- Zoom out: масштаб от 2.0 до 1.0
- Можно добавить motion blur для драмы (фильтр PIL)

### Explode/Particle Burst
Создайте частицы, разлетающиеся наружу:
- Сгенерируйте частицы со случайными углами и скоростями
- Обновите каждую частицу: `x += vx`, `y += vy`
- Добавьте гравитацию: `vy += gravity_constant`
- Гасите частицы со временем (уменьшайте альфу)

## Стратегии оптимизации

Только когда просят уменьшить размер файла, реализуйте несколько из следующих методов:

1. **Меньше кадров**: ниже FPS (10 вместо 20) или короче длительность
2. **Меньше цветов**: `num_colors=48` вместо 128
3. **Меньше размеры**: 128x128 вместо 480x480
4. **Убрать дубликаты**: `remove_duplicates=True` в save()
5. **Режим эмодзи**: `optimize_for_emoji=True` оптимизирует автоматически

```python
# Maximum optimization for emoji
builder.save(
    'emoji.gif',
    num_colors=48,
    optimize_for_emoji=True,
    remove_duplicates=True
)
```

## Философия

Этот skill даёт:
- **Знания**: требования Slack и концепции анимации
- **Утилиты**: GIFBuilder, валидаторы, функции easing
- **Гибкость**: создавайте логику анимации примитивами PIL

Он НЕ даёт:
- Жёсткие шаблоны анимации или готовые функции
- Отрисовку шрифтами эмодзи (ненадёжна на разных платформах)
- Библиотеку заранее упакованной графики, встроенную в skill

**Замечание о загрузках пользователя**: в этом skill нет готовой графики, но если пользователь загружает изображение, используйте PIL, чтобы загрузить его и работать с ним. Интерпретируйте по запросу, хотят ли использовать его напрямую или только как вдохновение.

Будьте творческими! Комбинируйте концепции (отскок + вращение, пульсация + скольжение и т. д.) и используйте полные возможности PIL.

## Зависимости

```bash
pip install pillow imageio numpy
```
