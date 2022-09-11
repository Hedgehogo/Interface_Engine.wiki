Прежде чем читать эту статью необходимо ознакомится со статьей [Использование](https://github.com/Hedgehogo/Interface_Engine/wiki/Использование).
В движке есть мощная интеграция с YAML.
Первое, что вам стоило бы освоить при работе с YAML это шаблонную функцию loadFromYaml. В качестве аргумента шаблона она принимает тип данных, который вы хотите загрузить из YAML, а в качестве аргумента путь к файлу YAML, возвращает указатель на запрощенный тип.
Пример вызова:
```c++
ui::loadFromYaml<IScalable>("../test.yaml")
```
Пример рабочего файла YAML для такого вызова: 
```yaml
type: Capsule
color: green
```
Почти все типы данных библиотеки поддерживают загрузку из YAML, кроме тех, что запрашивают лямбда-выражения и еще нескольких классов, которым эта возможность просто не нужна.
Но есть несколько базовых типов, которые мы здесь упомянем:
- [Цвета (sf::Color)](https://github.com/Hedgehogo/Interface_Engine/wiki/YAML-Цвета)
- [Вектора (sf::Vector2<T>)](https://github.com/Hedgehogo/Interface_Engine/wiki/YAML-Вектора)
- [Бинарные (bool)](https://github.com/Hedgehogo/Interface_Engine/wiki/YAML-Бинарные)
- [Кнопки клавиатуры и мыши (sf::Mouse::Button, sf::Keyboard::Key, ui::Key)](https://github.com/Hedgehogo/Interface_Engine/wiki/YAML-Кнопки-клавиатуры-и-мыши)
- [Углы (ui::Corner), стороны (ui::Side), расположения (ui::Location) и расположения2 (ui::Location2)](https://github.com/Hedgehogo/Interface_Engine/wiki/YAML-Углы,-стороны-и-расположения)
- [Связанные переменные](https://github.com/Hedgehogo/Interface_Engine/wiki/YAML-Связанные-переменные)