#### В [Using](https://github.com/Hedgehogo/Interface_Engine/wiki/Использование) при разборе `main.cpp` мы столкнулись с `ui::Interface` здесь хотелось бы подробно разобрать его использование.

## Описание 
Класс `ui::Interface` создан, чтобы хранить различные менеджеры. Что даёт возможность использовать его как основу интерфейса или для создания обособленного пространства внутри интерфейса.

## Конструктор
```c++
Interface(IScalable *object, InteractionStack *interactionStack);
```
1. Первым аргументом передаётся масштабируемый объект интерфейса (сам `ui::Interface` также является [`ui::IScalable`](https://github.com/Hedgehogo/Interface_Engine/wiki/IScalable-ru)).
2. Вторым аргументом передаётся [`ui::InteractionStack`](https://github.com/Hedgehogo/Interface_Engine/wiki/InteractionStack-ru), призванный обеспечивать взаимодействие нескольких объектов.

## Init
`ui::Interface` имеет уникальную функцию `init(sf::RenderTarget &renderTarget)`, в которую необходимо передать куда будет отрисовываться интерфейс.

## Update
`ui::Interface` имеет уникальную функцию `update(sf::Vector2f mousePosition, bool active)`, в которую необходимо передать позицию мыши (относительно `sf::RenderTarget &renderTarget`, переданного в `init(sf::RenderTarget &renderTarget)`) и активность окна.

## Наследование
#### Родители
* [`ui::IScalable`](https://github.com/Hedgehogo/Interface_Engine/wiki/IScalable-ru)
* [`ui::IUpdatable`](https://github.com/Hedgehogo/Interface_Engine/wiki/IUpdatable-ru)
* [`ui::IDrawable`](https://github.com/Hedgehogo/Interface_Engine/wiki/IDrawable-ru)