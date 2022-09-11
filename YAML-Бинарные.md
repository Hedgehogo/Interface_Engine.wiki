Помимо уже встроенной в YAML загрузки булевых значений, унас поддерживается также еще один способ их загрузки, он похож на enum с двумя значениями:
```yaml
state: active
```
Это пример из Switch, в С++ у него нет переменной state, но есть булева переменная startActive, в C++ ее загрузка выглядит так:
```c++
startActive = createBoolFromYaml(node["state"], "active", "inactive");
```