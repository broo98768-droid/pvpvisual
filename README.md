# PvP Visual — Fabric Mod v2.0  
## README + Промт для другого ИИ

---

## 📁 Структура проекта

```
pvpvisual/
├── build.gradle               ← Fabric Loom сборщик
├── gradle.properties          ← версии MC, Fabric, Yarn
├── settings.gradle            ← имя проекта
│
└── src/main/
    ├── resources/
    │   ├── fabric.mod.json              ← метаданные мода (id, entrypoint, mixins)
    │   ├── pvpvisual.mixins.json        ← список всех mixin-классов
    │   └── assets/pvpvisual/lang/en_us.json  ← переводы кнопок
    │
    └── java/com/pvpvisual/
        │
        ├── PvpVisualClient.java         ← ГЛАВНЫЙ ФАЙЛ (ClientModInitializer)
        │     Инициализирует все фичи, регистрирует тики и HUD рендер.
        │     Обнаруживает двойное нажатие Right Shift → открывает меню.
        │     Содержит все публичные static поля для доступа из миксинов.
        │
        ├── config/
        │   └── ModConfig.java           ← Все настройки мода (boolean/float/int)
        │         Загружается из .minecraft/config/pvpvisual.json
        │         static get() → всегда актуальный экземпляр
        │         SKY_PRESETS — массив [r,g,b] для 6 пресетов неба
        │
        ├── feature/
        │   ├── AutoTotem.java      ← tick(): если оффхенд пустой → ищет тотем в инвентаре
        │   │                          clickSlot(slot, 40, SWAP) → кладёт в оффхенд
        │   ├── AutoSprint.java     ← tick(): если W зажата → setSprinting(true)
        │   ├── AutoMine.java       ← tick(): если W+LMB зажаты → attackBlock(crosshairTarget)
        │   │                          Майнит блок на который смотришь, без кликов
        │   └── AutoInvis.java      ← tick(): если нет инвиза → использует splash potion
        │
        ├── render/
        │   ├── HitParticleManager.java   ← spawn(pos, crit) → добавляет частицы
        │   │                                tick() → двигает частицы, удаляет старые
        │   ├── DamageNumberManager.java  ← add(pos, damage, crit) → добавляет число
        │   │                                render(ctx, mc) → рендерит в мировом пространстве
        │   ├── CritEffectRenderer.java   ← triggerCrit() → начинает вспышку
        │   │                                render() → рисует flash + низкий HP пульс + вигнетку
        │   ├── TargetHUDRenderer.java    ← render() → находит цель через raycast
        │   │                                Показывает имя + HP бар + предпросмотр урона
        │   └── HudOverlayRenderer.java   ← render() → ватермарк, FPS, координаты,
        │                                   CPS, кейстроуки, броня
        │
        ├── gui/
        │   └── ModMenuScreen.java   ← extends Screen
        │         6 вкладок: Visual / Sky / Combat / AutoMine / Utility / Settings
        │         Открывается: Right Shift × 2
        │         Рефлексия для чтения/записи полей ModConfig по имени строки
        │         Пикер неба: 6 цветовых пресетов
        │         Пикер цветов: 8 пресетов акцентного цвета
        │
        └── mixin/
            ├── LivingEntityMixin.java          ← @Inject damage() → spawn частиц и чисел
            │                                      @Inject tryUseTotem() → уведомляет AutoTotem
            ├── ClientPlayerEntityMixin.java    ← хук на tickMovement (для future фич)
            ├── InGameHudMixin.java             ← @Inject renderPortalOverlay → anti-nausea
            └── BackgroundRendererMixin.java    ← @Inject applyFog → кастомный цвет неба
```

---

## 🔧 Как скомпилировать

```bash
# Требования: Java 21, Git
cd pvpvisual

# Скачать Gradle Wrapper (если нет)
gradle wrapper --gradle-version 8.8

# Сборка мода
./gradlew build

# Готовый .jar будет здесь:
# build/libs/pvpvisual-2.0.0.jar
```

### В IntelliJ IDEA:
1. File → Open → папка pvpvisual
2. Подождать пока Gradle скачает зависимости
3. Справа Gradle → pvpvisual → Tasks → build → build
4. .jar в `build/libs/`

---

## 📦 Установка

1. Установить [Fabric Loader 1.21.4](https://fabricmc.net/use/installer/)
2. Скачать [Fabric API](https://modrinth.com/mod/fabric-api) для 1.21.4
3. Кинуть `pvpvisual-2.0.0.jar` и `fabric-api-*.jar` в `.minecraft/mods/`
4. Запустить игру с профилем Fabric 1.21.4

---

## 🎮 Управление

| Действие | Кнопка |
|---|---|
| Открыть меню | Right Shift × 2 (быстро) |
| Закрыть меню | ESC |
| AutoMine | Держать W + LMB |

---

## ⚠️ Промт для другого ИИ (если нужно доработать)

```
Ты помогаешь доработать Fabric мод для Minecraft 1.21.4 под названием PvP Visual.

Структура проекта:
- Главный файл: PvpVisualClient.java (ClientModInitializer)
- Все настройки: config/ModConfig.java (GSON сериализация, static get())
- Фичи: feature/AutoTotem, AutoSprint, AutoMine, AutoInvis
- Рендер: render/HitParticleManager, DamageNumberManager, CritEffectRenderer, 
          TargetHUDRenderer, HudOverlayRenderer
- GUI: gui/ModMenuScreen.java (6 вкладок, открыть Right Shift × 2)
- Миксины: mixin/LivingEntityMixin, ClientPlayerEntityMixin, 
           InGameHudMixin, BackgroundRendererMixin

Версии:
- minecraft_version=1.21.4
- yarn_mappings=1.21.4+build.8
- loader_version=0.16.10
- fabric_version=0.119.5+1.21.4

Важно:
- Мод клиентский (environment: client)
- Для рендера GUI используй DrawContext, не MatrixStack напрямую
- ctx.getMatrices() для трансформаций
- HudRenderCallback.EVENT для HUD оверлеев
- ClientTickEvents.END_CLIENT_TICK для тиков
- SlotActionType.SWAP с button=40 для своп в оффхенд
- mc.crosshairTarget instanceof BlockHitResult для AutoMine

Добавь следующую фичу: [ОПИШИ ФИЧУ ЗДЕСЬ]
```

---

## 🧩 Как добавить новую фичу (чеклист)

1. Создать `feature/МояФича.java` с методом `tick(MinecraftClient mc)`
2. Добавить поле в `ModConfig.java`: `public boolean myFeature = false;`
3. Добавить `public static МояФича myFeature;` в `PvpVisualClient.java`
4. Инициализировать `myFeature = new МояФича();` в `onInitializeClient()`
5. Вызвать `myFeature.tick(mc);` в tick event
6. Добавить в `ModMenuScreen.java` в массив ITEMS нужной вкладки:
   `{"T","Название","myFeature"}`
7. Если нужен мixin — добавить класс и зарегистрировать в `pvpvisual.mixins.json`
