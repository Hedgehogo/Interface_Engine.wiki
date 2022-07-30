## Описание
`ui::IUpdatable` обязует реализовать функцию `update()`. В большинстве случаев его наследники передают себя в [`ui::UpdateManager`](https://github.com/Hedgehogo/Interface_Engine/wiki/UpdateManager-ru) чтобы он вызывал функцию `update()` каждый кадр.
## Наследование
#### Дети
* `ui::BasePanel`
* `ui::Text`
* `ui::Interactive_Simple`
* [`ui::Interface`](https://github.com/Hedgehogo/Interface_Engine/wiki/Interface-ru)