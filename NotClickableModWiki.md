---

# 📦 NotClickable Mod

In ENGILSH:

> A simple Minecraft Forge mod for 1.20.1 that makes specific blocks un-interactable by players (right-click prevention), with optional particle highlighting and teleportable coordinate list.

---

## 📥 Installation

1. Install [[Minecraft Forge 1.20.1](https://files.minecraftforge.net/net/minecraftforge/forge/)](https://files.minecraftforge.net/net/minecraftforge/forge/)
2. Download the latest `notclickable-x.y.z.jar` from [[Releases](https://github.com/yourname/NotClickable/releases)](https://github.com/Netlifex/NotClickable/releases)
3. Drop it into your `mods/` folder
4. Launch the game

---

## 🎮 What It Does

This mod prevents players from **interacting (right-clicking)** with certain blocks by marking their position with a simple command.

Great for:

* Adventure maps
* Cutscene environments
* Decorative blocks that shouldn’t be touched
* Preventing misuse of functional blocks like buttons, doors, chests, etc.

---

## 🧩 Commands

### `/notclickable <pos> [true/false]`

Marks or unmarks a block at given position.

* Example: `/notclickable 100 64 -30 true` – disables right-click on the block at 100,64,-30

### `/notclickable [true/false]`

Marks the block you are currently looking at.

* Example: `/notclickable false` – unsets the block you are targeting

### `/notclickable list`

Shows all currently marked positions.
Each listed position is clickable and teleports you to it.

---

## ✨ Particle Preview

When you use `/notclickable list`, all listed blocks will temporarily **glow with cyan particles** around their edges.

This helps visualize which blocks are currently protected.

---

## 🔧 Config (future)

Planned configuration options:

* Default particle color and duration
* Toggle particle effect entirely
* Limit number of protected blocks

---

## 🧱 Technical Notes

* Block positions are stored in `SavedData` per world
* Data persists across server restarts
* Supports all block types
* Only cancels **right-click** interaction (not punching)

---

## 🛠 Dependencies

* Minecraft Forge 1.20.1
* No external libraries

---


# На РУССКОМ / In RUSSIAN:

---

> Простой мод для Minecraft Forge 1.20.1, который запрещает игрокам взаимодействовать (ПКМ) с определёнными блоками. Есть визуальная подсветка и список позиций для телепортации.

---

## 📥 Установка

1. Установите [[Minecraft Forge 1.20.1](https://files.minecraftforge.net/net/minecraftforge/forge/)](https://files.minecraftforge.net/net/minecraftforge/forge/)
2. Скачайте последнюю версию `notclickable-x.y.z.jar` с [[Releases](https://github.com/yourname/NotClickable/releases)](https://github.com/yourname/NotClickable/releases)
3. Поместите `.jar` в папку `mods/`
4. Запустите игру

---

## 🎮 Что делает мод

Мод позволяет запретить **взаимодействие (ПКМ)** с любыми блоками в мире.

Полезен для:

* Карты-приключения
* Кат-сцены и декоративные сцены
* Украшений и блоков, которые не должны открываться или нажиматься
* Защиты кнопок, сундуков, дверей и др.

---

## 🧩 Команды

### `/notclickable <pos> [true/false]`

Добавляет или удаляет блок в списке защищённых по указанным координатам.

* Пример: `/notclickable 100 64 -30 true` — запретить ПКМ по блоку на 100 64 -30

### `/notclickable [true/false]`

Добавляет или удаляет **тот блок**, на который вы **смотрите**.

* Пример: `/notclickable false` — убрать защиту у блока, на который смотрите

### `/notclickable list`

Показать все текущие защищённые блоки.
Каждая строка — кликабельная, можно телепортироваться.

---

## ✨ Подсветка частицами

После выполнения `/notclickable list` блоки подсвечиваются **бирюзовыми частицами** по краям на короткое время.

Это помогает визуализировать защищённые позиции.

---

## 🔧 Конфигурация (в разработке)

Планируется:

* Цвет и длительность частиц
* Полное отключение подсветки
* Лимит защищённых блоков

---

## 🧱 Технические детали

* Использует `SavedData` для хранения данных по мирам
* Поддержка всех типов блоков
* Только **ПКМ** (правый клик) отменяется
* Работает на сервере и в одиночной игре

---

## 🛠 Зависимости

* Minecraft Forge 1.20.1
* Без сторонних библиотек

---
