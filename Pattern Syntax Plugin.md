# Pattern Syntax Plugin

**Pattern Syntax Plugin** — это расширение для Structurizr DSL,
добавляющее поддержку новой синтаксической конструкции `$pattern`
для подключения архитектурных шаблонов в DSL-моделях.

Подробнее о синтаксисе см. [Использование паттернов в DSL моделях](./Pattern%20Syntax.md).

## Как использовать

Плагин реализован в виде [**Java-агента**](https://docs.oracle.com/javase/8/docs/api/java/lang/instrument/package-summary.html). Для его подключения достаточно:

1. Скачать предварительно собранный JAR-файл с плагином.
2. Указать его при запуске вашего приложения, использующего Structurizr DSL.

### Пример запуска

```bash
java -javaagent:/path/to/pattern-syntax-plugin.jar \
     -jar /path/to/your-app.jar \
     arg1
     arg2
     ...
```
