Besides loading boolean values already built into YAML, we also support another way of loading them, it is similar to enum with two values:
```yaml
state: active
```
This is an example from `Switch`, in C++ it doesn't have a variable `state`, but it has a boolean variable `startActive`, in C++ its load looks like this:
```c++
startActive = createBoolFromYaml(node["state"], "active", "inactive");
```