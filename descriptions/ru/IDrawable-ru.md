## Описание
`ui::IDrawable` обязует реализовать функцию `draw()`. В большинстве случаев его наследники передают себя в [`ui::DrawManager`](https://github.com/Hedgehogo/Interface_Engine/wiki/DrawManager-ru) чтобы он вызывал функцию `draw()` каждый кадр.
## Наследование
#### Дети
* `ui::BaseSlider`
* `ui::Switch`
* `ui::LayerWithRenderTexture`
* `ui::LayerWithConstRatio`
* `ui::BasePanel`
* `ui::OnlyDrawable`
* `ui::Text`
* `ui::DebugLayer`
* [`ui::Interface`](https://github.com/Hedgehogo/Interface_Engine/wiki/Interface-ru)