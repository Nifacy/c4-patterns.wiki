# Создание архитектурных паттернов

С помощью **Pattern Library** вы можете описывать архитектурные шаблоны
в виде Java-классов, которые затем используются в моделях Structurizr DSL.

## Базовая структура паттерна

Чтобы создать новый паттерн:

1. Создайте Java-класс, расширяющий `Pattern<T>`, где `T` — это схема параметров (см. [[Описание параметров|Pattern-Library-‐-Parameters]]).
2. Реализуйте метод `apply`, в котором задаётся логика шаблона.

```java
import com.structurizr.dsl.StructurizrDslPluginContext;
import io.github.nifacy.c4patterns.lib.Pattern;
import io.github.nifacy.c4patterns.lib.params.Schema;

public class MyPattern extends Pattern<MyPattern.Arguments> {

    static class Arguments implements Schema {
        // здесь описываются параметры шаблона
    }

    @Override
    protected void apply(StructurizrDslPluginContext context, Arguments arguments) {
        // здесь реализуется поведение шаблона
    }
}
```

## Реализация логики

Метод `apply` вызывается каждый раз, когда шаблон используется в DSL-файле.

**Параметры метода:**

- `context` — текущий контекст Structurizr DSL;
- `arguments` — объект со значениями параметров, переданных в шаблон.

Пример:

```java
@Override
protected void apply(StructurizrDslPluginContext context, Arguments arguments) {
    System.out.println("Параметры: " + arguments);
}
```

## Документация к шаблону

Чтобы добавить описание шаблона, переопределите метод `getDocumentation`.

```java
public class MyPattern extends Pattern<T> {
    @Override
    public Optional<String> getDocumentation() {
        return Optional.of("Шаблон описывает базовую структуру микросервиса.");
    }

    ...
}
```

## Сборка паттерна

Каждый паттерн — это [плагин Structurizr](https://docs.structurizr.com/dsl/plugins). Чтобы использовать его:

1. Соберите `.jar`-файл вашего шаблона.
2. Поместите его в папку `plugins/` внутри Structurizr workspace.
3. Добавьте библиотеку `pattern-lib`:
   - либо как отдельный JAR;
   - либо упаковав её внутрь шаблона с помощью [Shadow Jar](https://gradleup.com/shadow/).

В зависимости от выбранного способа упаковки библиотеки workspace будет иметь следующую структуру:

**Вариант 1: с отдельной библиотекой:**

```
workspace/
  workspace.dsl
  plugins/
    pattern-lib.jar     // библиотека Pattern Library
    my-pattern.jar      // ваш шаблон
```

**Вариант 2: со встроенной библиотекой (shadow jar):**

```
workspace/
  workspace.dsl
  plugins/
    my-pattern.jar      // шаблон + Pattern Library внутри
```
