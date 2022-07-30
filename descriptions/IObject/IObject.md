## Описание
`ui::IObject` один из базовых интерфейсов, от которого наследуются все объекты интерфейса. 

Он обязывает реализовать функции:
- `void init(sf::RenderTarget &renderTarget, DrawManager &drawManager, UpdateManager &updateManager, InteractionManager &interactionManager, InteractionStack &interactionStack, PanelManager &panelManager) override;`
- `void resize(sf::Vector2f size, sf::Vector2f position) override;`
- `bool updateInteractions(sf::Vector2f mousePosition) override;`
- `sf::Vector2f getMinSize() override;`
- `sf::Vector2f getNormalSize() override;`
- `sf::Vector2f getAreaSize() override;`
- `sf::Vector2f getAreaPosition() override;`
- `IObject* copy() override;`

А также сам реализует, но позволяет перегрузить:
- `void setSize(sf::Vector2f size) override;`, вызывает `resize()`, используя `getAreaPosition()`
- `void setPosition(sf::Vector2f position) override;`, вызывает `resize()`, используя `getAreaSize()`
- `void move(sf::Vector2f position) override;`, вызывает `resize()`, используя `getAreaSize()` и `getAreaPosition()`
- `sf::Vector2f getSize() override;`, вызывает `getAreaSize()`
- `sf::Vector2f getPosition() override;`, вызывает `getAreaPosition()`
- `bool inArea(sf::Vector2f pointPosition) override;`, использует `getAreaSize()` и `getAreaPosition()`
- `bool in(sf::Vector2f pointPosition) override;`, использует `getSize()` и `getPosition()`
- В DrawDebug сборке `void drawDebug(sf::RenderTarget &renderTarget, int indent, int indentAddition, uint hue, uint hueOffset) override;`

## Наследование
#### Дети:
1. [`ui::Unscalable`](https://github.com/Hedgehogo/Interface_Engine/wiki/IObject/IUnscalable)
2. `ui::Layout`