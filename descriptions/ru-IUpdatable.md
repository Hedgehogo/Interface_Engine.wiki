## Описание
`ui::IUpdatable` обязует реализовать функцию `update()`. В большинстве случаев его наследники передают себя в `ui::UpdateManager` чтобы он вызывал функцию `update()` каждый кадр.
## Наследование
#### Дети
* `ui::BasePanel`
* `ui::Text`
* `ui::Interactive_Simple`
* [`ui::Interface`](https://github.com/Hedgehogo/Interface_Engine/wiki/ru-Interface)