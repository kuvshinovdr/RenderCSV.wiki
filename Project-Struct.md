О типах struct и class
======================

Ключевое слово `struct` вводит новый пользовательский составной тип.
В C++ отличие между struct и class, по существу, стилистическое: в struct доступ и наследование по умолчанию public, в class — private.
Из-за этого можно столкнуться с совершенно разными подходами к использованию struct и class:

1. Всегда использовать только class.
2. Всегда использовать только struct.
3. Использовать struct для интерфейсов, где всё public, class — для конкретных классов с private-частью.
4. Использовать struct для C API, class — для C++ API.
5. Использовать struct для кортежей без инвариантов, class — для типов с инвариантами и для классов, участвующих в иерархиях наследования (даже если это чистый интерфейс — абстрактный базовый класс без состояния).

Предлагается придерживаться варианта 5.

Также мне нравится идея использовать struct для явного задания названий аргументов в вызове функции. Например, вместо:

```cpp
[[nodiscard]] auto newDocument(
    std::string_view title = "", 
    std::string_view author = "", 
    Document::Format format = Document::Format::PlainText
    ) -> std::unique_ptr<Document>;

// Вызов:
auto curDoc = newDocument("New Document", "Unknown author");
```

можно написать:

```cpp
struct NewDocumentParams
{
    std::string_view title  { "Unknown title"sv  };
    std::string_view author { "Unknown author"sv };
    Document::Format format { Document::Format::PlainText };
};

[[nodiscard]] auto newDocument(NewDocumentParams)
    -> std::unique_ptr<Document>;

// Вызов:
auto curDoc = newDocument({.title = "New Document", .author = "No author"});
// Теперь перепутать параметры невозможно.
```