# Антоний Малыхин — Game Developer

[English](README.md) · **Русский**

![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Cocos Creator](https://img.shields.io/badge/Cocos_Creator-55C2E1?style=flat-square&logo=cocos&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)

Разработчик на Unity и Cocos Creator: 5+ лет в геймдеве, до этого нативная iOS-разработка. Работал над живыми хитами с сотнями миллионов установок и сделал 15+ прототипов, от идеи до сборки в сторе.

**Связь:** [Telegram @Jackvo26](https://t.me/Jackvo26) · **Резюме:** [PDF на русском](Antonij_Malykhin_CV_RU.pdf), [PDF на английском](Antonij_Malykhin_CV_EN.pdf)

## Главное

| Проект | Что делал | Масштаб |
| --- | --- | --- |
| [Bridge Race](#bridge-race) | Новая мета, уровни и UI для A/B-тестов | 500M+ установок в Google Play |
| [Stacky Dash](#stacky-dash) | Новая мета для A/B-тестов, поддержка | 100M+ установок в Google Play |
| [Photo Puzzle: Swap & Solve](#photo-puzzle-swap--solve) | Собственная игра, от идеи до релиза | 250 уровней, 13 языков |
| [Secrets of the Past](#secrets-of-the-past) | Порт с веба на Android, платежи, LiveOps | 5 площадок примерно за месяц |
| [Пинбол для Telegram](#пинбол-для-telegram-mini-apps) | Весь клиент, редактор уровней, автотесты | 20+ уровней собрано в редакторе |

**Разделы:** [Живые хиты](#живые-хиты) · [Своя игра](#своя-игра) · [Коммерческие проекты](#коммерческие-проекты) · [Прототипы](#прототипы) · [iOS-приложения](#ios-приложения) · [Стек](#стек)

## Живые хиты

Работал над ними в Ollie Games. Издатель обеих игр — Supersonic Studios.

### Bridge Race

**Гиперказуальная гонка** · Unity · 500M+ установок · [Google Play](https://play.google.com/store/apps/details?id=com.Garawell.BridgeRace)

Игрок собирает блоки своего цвета, строит мосты и старается прийти к финишу раньше соперников.

- Разработал новую мету, новые уровни и новый UI для A/B-тестов на живой аудитории.
- Выигравший вариант вошёл в релизную версию.

<p>
  <img src="images/bridge-race-1.jpg" height="270" alt="Bridge Race — screenshot 1">
  <img src="images/bridge-race-2.jpg" height="270" alt="Bridge Race — screenshot 2">
  <img src="images/bridge-race-3.jpg" height="270" alt="Bridge Race — screenshot 3">
  <img src="images/bridge-race-4.jpg" height="270" alt="Bridge Race — screenshot 4">
  <img src="images/bridge-race-5.jpg" height="270" alt="Bridge Race — screenshot 5">
</p>

### Stacky Dash

**Гиперказуальная головоломка** · Unity · 100M+ установок · [Google Play](https://play.google.com/store/apps/details?id=com.Born2Play.StackyDash)

Игрок свайпами проходит лабиринты, собирает стопку плиток и тратит её, чтобы дойти до финиша.

- Разработал новую мету для A/B-тестов.
- Поддерживал живой проект.

<p>
  <img src="images/stacky-dash-1.jpg" height="270" alt="Stacky Dash — screenshot 1">
  <img src="images/stacky-dash-2.jpg" height="270" alt="Stacky Dash — screenshot 2">
  <img src="images/stacky-dash-3.jpg" height="270" alt="Stacky Dash — screenshot 3">
  <img src="images/stacky-dash-4.jpg" height="270" alt="Stacky Dash — screenshot 4">
  <img src="images/stacky-dash-5.jpg" height="270" alt="Stacky Dash — screenshot 5">
</p>

## Своя игра

### Photo Puzzle: Swap & Solve

**Пазл** · Cocos Creator, TypeScript · [Играть в браузере](https://playgama.com/game/photo-puzzle-swap--solve)

Картинка разрезана на части и перемешана. Части меняются местами, а подошедшие друг к другу склеиваются и двигаются одним блоком.

- 250 уровней в 10 регионах, поля от 2×2 до 8×8, 13 языков.
- Интегрировал Playgama Bridge SDK, рекламу и лидерборды.
- При подготовке релиза на Playgama уменьшил объём файлов, которые скачиваются при запуске игры, с 17,6 до 3,9 МБ.

<p>
  <a href="https://playgama.com/game/photo-puzzle-swap--solve"><img src="images/photo-puzzle.jpg" width="600" alt="Photo Puzzle: Swap & Solve — обложка"></a>
</p>

## Коммерческие проекты

### Secrets of the Past

**Три в ряд** · Cocos Creator · Rightway Games

- Портировал игру с Facebook (веб) на Android и примерно за месяц выпустил в RuStore, Huawei AppGallery, Xiaomi GetApps, Bazaar и Facebook Gaming.
- Написал нативный код на Kotlin для внутриигровых покупок и обработки платежей в каждом сторе.
- LiveOps: исправление багов, сезонные ивенты, новые фичи.

### Пинбол для Telegram Mini Apps

**Web3-пинбол** · Cocos Creator, TypeScript, Planck.js · единственный клиентский разработчик · нет в открытом доступе

- Спроектировал и написал редактор уровней с визуальной настройкой препятствий и выгрузкой в JSON. Заказчик собрал в нём 20+ уровней без программиста.
- Написал автотесты геймплея: они симулируют запуски шарика для калибровки физики и баланса.
- Интегрировал бэкенд API и собственную аналитику.

### Playable-реклама «гонка с погоней»

**Playable ad** · Unity · для Unity Ads · заказчик не раскрывается

- Сделал playable целиком: раннер, в котором игрок уходит от полиции.
- Уложил билд в 3,9 МБ.

### Файтинг в MARS12

**Файтинг** · Unity, Universal Fighting Engine

- Верстал UI, добавлял новые скины бойцов, тестировал игру и исправлял баги.

### Другие игры, которые поддерживал в Ollie Games

#### Murder Cleaner

**Аркада** · 1M+ установок · [Google Play](https://play.google.com/store/apps/details?id=com.GPG.MurderCleaner)

<p>
  <img src="images/murder-cleaner-1.jpg" height="270" alt="Murder Cleaner — screenshot 1">
  <img src="images/murder-cleaner-2.jpg" height="270" alt="Murder Cleaner — screenshot 2">
  <img src="images/murder-cleaner-3.jpg" height="270" alt="Murder Cleaner — screenshot 3">
  <img src="images/murder-cleaner-4.jpg" height="270" alt="Murder Cleaner — screenshot 4">
  <img src="images/murder-cleaner-5.jpg" height="270" alt="Murder Cleaner — screenshot 5">
</p>

#### Stair Challenge

**Раннер** · 500K+ установок · [Google Play](https://play.google.com/store/apps/details?id=com.PXS.STAIRCHALLENGE)

<p>
  <img src="images/stair-challenge-1.jpg" height="270" alt="Stair Challenge — screenshot 1">
  <img src="images/stair-challenge-2.jpg" height="270" alt="Stair Challenge — screenshot 2">
  <img src="images/stair-challenge-3.jpg" height="270" alt="Stair Challenge — screenshot 3">
  <img src="images/stair-challenge-4.jpg" height="270" alt="Stair Challenge — screenshot 4">
  <img src="images/stair-challenge-5.jpg" height="270" alt="Stair Challenge — screenshot 5">
</p>

Также: Fishing Empire, Zombie Sniper, Mining Rush (поддержка) и Train Master (доработка в одиночку).

## Прототипы

В каждом я был единственным разработчиком и работал вместе с художниками и проджект-менеджером. Прототипы делались, чтобы проверить идею на живой аудитории, в сторах их уже нет.

### Ollie Games

#### Plants Defence

**Tower defense + ферма** · единственный разработчик · [архивная страница](https://apkcombo.com/plants-defence/com.TM.PlantsDefence/)

Растения выращиваются на грядках, а затем ставятся как башни вдоль дороги и останавливают волны врагов.

<p>
  <img src="images/plants-defence-1.jpg" height="270" alt="Plants Defence — screenshot 1">
  <img src="images/plants-defence-2.jpg" height="270" alt="Plants Defence — screenshot 2">
  <img src="images/plants-defence-3.jpg" height="270" alt="Plants Defence — screenshot 3">
  <img src="images/plants-defence-4.jpg" height="270" alt="Plants Defence — screenshot 4">
</p>

#### Terraforming Mars

**Аркадный айдлер** · единственный разработчик · [архивная страница](https://apkcombo.com/terraforming-mars/com.GPG.TerraformingMars/)

Добыча ресурсов на Марсе и строительство колонии для поселенцев.

<p>
  <img src="images/terraforming-mars-1.jpg" height="270" alt="Terraforming Mars — screenshot 1">
  <img src="images/terraforming-mars-2.jpg" height="270" alt="Terraforming Mars — screenshot 2">
  <img src="images/terraforming-mars-3.jpg" height="270" alt="Terraforming Mars — screenshot 3">
</p>

Также: Air Traffic Controller (в одиночку).

### SquareDino

#### Constructor Factory

**Аркадный айдлер** · единственный разработчик · [архивная страница](https://apkcombo.com/constructor-factory/constructor.factory.bricks/)

Фабрика игрушечных конструкторов: заправка баков, покупка станков, продажа наборов и прокачка персонажа.

<p>
  <img src="images/constructor-factory-1.jpg" height="270" alt="Constructor Factory — screenshot 1">
  <img src="images/constructor-factory-2.jpg" height="270" alt="Constructor Factory — screenshot 2">
  <img src="images/constructor-factory-3.jpg" height="270" alt="Constructor Factory — screenshot 3">
  <img src="images/constructor-factory-4.jpg" height="270" alt="Constructor Factory — screenshot 4">
  <img src="images/constructor-factory-5.jpg" height="270" alt="Constructor Factory — screenshot 5">
</p>

#### Seek and Fit Puzzle

**2D-головоломка** · единственный разработчик · [архивная страница](https://apkcombo.com/seek-and-fit-puzzle/com.mistplay.puzzle/)

Сцены-загадки в рисованном стиле: нужно понять, чего не хватает персонажу, и дать ему нужный предмет.

<p>
  <img src="images/seek-and-fit-puzzle-1.jpg" height="270" alt="Seek and Fit Puzzle — screenshot 1">
  <img src="images/seek-and-fit-puzzle-2.jpg" height="270" alt="Seek and Fit Puzzle — screenshot 2">
  <img src="images/seek-and-fit-puzzle-3.jpg" height="270" alt="Seek and Fit Puzzle — screenshot 3">
  <img src="images/seek-and-fit-puzzle-4.jpg" height="270" alt="Seek and Fit Puzzle — screenshot 4">
  <img src="images/seek-and-fit-puzzle-5.jpg" height="270" alt="Seek and Fit Puzzle — screenshot 5">
</p>

#### Healthy Food Sim

**Кулинарный симулятор** · единственный разработчик · [архивная страница](https://apkcombo.com/healthy-food-sim/healthy.food.sim/)

Принять заказ, выбрать овощи, нарезать, собрать блюдо и получить оценку клиента.

<p>
  <img src="images/healthy-food-sim-1.jpg" height="270" alt="Healthy Food Sim — screenshot 1">
  <img src="images/healthy-food-sim-2.jpg" height="270" alt="Healthy Food Sim — screenshot 2">
  <img src="images/healthy-food-sim-3.jpg" height="270" alt="Healthy Food Sim — screenshot 3">
  <img src="images/healthy-food-sim-4.jpg" height="270" alt="Healthy Food Sim — screenshot 4">
  <img src="images/healthy-food-sim-5.jpg" height="270" alt="Healthy Food Sim — screenshot 5">
</p>

#### Flying Island

**Айдл-тайкун** · единственный разработчик · [архивная страница](https://apkcombo.com/flying-island/flying.island.tycoon.clicker/)

Остров, который нужно удерживать в воздухе: покупка топлива, найм собирателей и охотников, улучшение острова.

<p>
  <img src="images/flying-island-1.jpg" height="270" alt="Flying Island — screenshot 1">
  <img src="images/flying-island-2.jpg" height="270" alt="Flying Island — screenshot 2">
  <img src="images/flying-island-3.jpg" height="270" alt="Flying Island — screenshot 3">
  <img src="images/flying-island-4.jpg" height="270" alt="Flying Island — screenshot 4">
  <img src="images/flying-island-5.jpg" height="270" alt="Flying Island — screenshot 5">
</p>

#### Body Parts Runner

**Раннер** · единственный разработчик · [архивная страница](https://apkcombo.com/body-parts-runner/body.parts.runner.fight/)

Сбор частей тела на трассе, сборка бойца и финальный бой на ринге.

<p>
  <img src="images/body-parts-runner-1.jpg" height="270" alt="Body Parts Runner — screenshot 1">
  <img src="images/body-parts-runner-2.jpg" height="270" alt="Body Parts Runner — screenshot 2">
  <img src="images/body-parts-runner-3.jpg" height="270" alt="Body Parts Runner — screenshot 3">
  <img src="images/body-parts-runner-4.jpg" height="270" alt="Body Parts Runner — screenshot 4">
  <img src="images/body-parts-runner-5.jpg" height="270" alt="Body Parts Runner — screenshot 5">
</p>

#### Mighty Dragon Invader

**Раннер с боссом** · единственный разработчик · [архивная страница](https://apkcombo.com/mighty-dragon-invader/mighty.dragon.runner/)

Дракон растёт, побеждая врагов и уворачиваясь от ловушек, затем бой с магом и похищение принцессы.

<p>
  <img src="images/mighty-dragon-invader-1.jpg" height="270" alt="Mighty Dragon Invader — screenshot 1">
  <img src="images/mighty-dragon-invader-2.jpg" height="270" alt="Mighty Dragon Invader — screenshot 2">
  <img src="images/mighty-dragon-invader-3.jpg" height="270" alt="Mighty Dragon Invader — screenshot 3">
  <img src="images/mighty-dragon-invader-4.jpg" height="270" alt="Mighty Dragon Invader — screenshot 4">
  <img src="images/mighty-dragon-invader-5.jpg" height="270" alt="Mighty Dragon Invader — screenshot 5">
</p>

## iOS-приложения

Нативные приложения на Swift, 2018–2021.

| Компания | Приложения |
| --- | --- |
| UnitBean | «Лейка», «Еврообувь», «Папа Панда», сервисы доставки еды и страхования |
| FoodTechLab | «Суши Весла» и «Блинбери» (заказ и доставка еды) |

## Стек

| Область | Инструменты |
| --- | --- |
| Движки | Unity, Cocos Creator |
| Языки | C#, TypeScript, Swift, Kotlin (нативные плагины) |
| Архитектура | SOLID, MVC / MVVM / MVP, ECS, Zenject, UniTask, R3 |
| Unity | Addressables, DOTween, Spine, URP, Localization, WebGL |
| Платформы | Android, iOS, HTML5, Telegram Mini Apps, playable ads |
| Монетизация и аналитика | In-App Purchases, IronSource, Unity Ads, AppMetrica, Firebase, Adjust |
