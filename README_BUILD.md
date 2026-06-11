# Почему были 62 ошибки и как это исправлено

## Причины ошибок

### 1. `${minecraft_version}` вместо `${project.minecraft_version}`
Gradle в Groovy DSL не подставляет переменные из gradle.properties
автоматически без `project.` — классы Minecraft просто не качались.

**Было (сломано):**
```groovy
minecraft "com.mojang:minecraft:${minecraft_version}"
```
**Стало (правильно):**
```groovy
minecraft "com.mojang:minecraft:${project.minecraft_version}"
```

### 2. Не было `processResources`
Без него `fabric.mod.json` с `"version": "${version}"` не обрабатывается
и мод не загружается вообще.

### 3. Не было `tasks.withType(JavaCompile)`
Java 21 не включался явно → компилятор использовал старый таргет
и не понимал record, sealed classes и другие конструкции.

### 4. Не было `mavenCentral()` в `settings.gradle`
Mojang, LWJGL и другие зависимости Loom качает именно оттуда.

---

## Правильная структура build.gradle (v2 исправлено)

```groovy
plugins {
    id 'fabric-loom' version '1.9-SNAPSHOT'   // Loom ДОЛЖЕН быть здесь
    id 'maven-publish'
}

version = project.mod_version                 // project. обязательно
group   = project.maven_group

base { archivesName = project.archives_base_name }

repositories {
    mavenCentral()                            // для Mojang/LWJGL
    maven { url = 'https://maven.fabricmc.net/' }
    maven { url = 'https://libraries.minecraft.net/' }
}

dependencies {
    minecraft         "com.mojang:minecraft:${project.minecraft_version}"
    mappings          "net.fabricmc:yarn:${project.yarn_mappings}:v2"
    modImplementation "net.fabricmc:fabric-loader:${project.loader_version}"
    modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_version}"
}

processResources {                             // обрабатывает fabric.mod.json
    inputs.property "version", project.version
    filesMatching("fabric.mod.json") {
        expand "version": project.version
    }
}

tasks.withType(JavaCompile).configureEach {
    it.options.release = 21                   // явно Java 21
    it.options.encoding = 'UTF-8'
}

java {
    withSourcesJar()
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}
```

---

## Как собрать (шаги)

```
1. Установить Java 21 (JDK, не JRE)
   → https://adoptium.net/

2. Открыть папку pvpvisual в IntelliJ IDEA
   File → Open → выбрать папку → Trust Project

3. Подождать пока Gradle скачает зависимости
   (~200-400 MB, первый раз 3-5 минут)

4. В правой панели Gradle:
   pvpvisual → Tasks → build → build

5. JAR будет здесь:
   build/libs/pvpvisual-2.0.0.jar

6. Скопировать в .minecraft/mods/
   (вместе с fabric-api-*.jar)
```

---

## Если снова ошибки

| Ошибка | Решение |
|--------|---------|
| `Could not resolve com.mojang:minecraft` | Проверь интернет; убедись что maven репозитории в build.gradle есть |
| `package net.minecraft does not exist` | Gradle не видит Minecraft → проверь `minecraft` dependency с `project.` |
| `incompatible types: java version` | `tasks.withType(JavaCompile)` отсутствует |
| `Cannot find symbol MinecraftClient` | Mappings не скачались → `./gradlew --refresh-dependencies` |
