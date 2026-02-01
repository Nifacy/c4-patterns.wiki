# C4 DSL Patterns Extension

**C4 DSL Patterns Extension** — это расширение для Visual Studio Code,
которое упрощает работу с архитектурными шаблонами в Structurizr DSL.
Расширение предоставляет удобные инструменты для разработки и
валидации шаблонов с использованием новой сущности `$pattern`.

## Возможности

- Проверка аргументов шаблонов (выделение лишних и недостающих параметров);
- Отображение встроенной документации паттернов (в формате Markdown);
- Автодополнение параметров шаблонов.

## Установка

1. **Скачайте VSIX-файл** расширения из [релизов](https://github.com/Nifacy/c4-patterns/releases);
2. **Установите расширение** в VS Code:  
   [Инструкция по установке VSIX](https://code.visualstudio.com/docs/editor/extension-marketplace#_install-from-a-vsix);
3. **Скачайте `Pattern Lens`** из [последнего релиза](https://github.com/Nifacy/c4-patterns/releases/latest);
4. Укажите путь к JAR архиву Pattern Lens в настройках VS Code:

```json
{
    "structurizrPatterns.patternLensPath": "path/to/pattern-lens.jar"
}
```

> **Что такое Pattern Lens?**
>
> Это CLI-инструмент, который используется расширением для получения информации о
> доступных паттернах: параметры, описание и прочее.
> Без него функциональность VS Code расширения будет недоступна.

## Функциональность в действии

### Проверка лишних параметров

Расширение выделяет параметры, которые не описаны в паттерне:

![extra](https://github.com/user-attachments/assets/38638e0d-08f7-48bc-9f6b-49e6675803d8)

### Проверка недостающих параметров

Расширение показывает, какие обязательные параметры вы забыли указать:

![required](https://github.com/user-attachments/assets/437450f1-3f33-4bc3-b29e-0989e2813289)

### Автодополнение параметров

Удобное автодополнение параметров шаблона прямо в `$pattern` блоке:

![auto](https://github.com/user-attachments/assets/806020f7-0a5c-40a9-82f4-541b4630f9cd)

### Документация шаблонов

Наведите курсор на `$pattern` или параметр - и сразу получите подсказку с документацией:

![docs](https://github.com/user-attachments/assets/5328ac52-1a04-4407-94a3-42f02bc3329c)
