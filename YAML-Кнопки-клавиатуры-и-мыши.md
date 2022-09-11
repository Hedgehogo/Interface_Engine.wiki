При написании чего-то интерактивного почти всегда нужны кнопки клавивтуры или мыши и они запрашиваются. У нас есть целых 3 типа, которые к этому относятся:
- Кнопки клавиатуры и мыши (ui::Key)

  Пример:
  ```yaml
  key: return #клавиша Enter
  #или
  key: mouse-left #левая кнопка мыши
  ```

  <details>
    <summary>Полный список кнопок</summary>
    <ul>
      <li>"unknown"      - Не обработанный ключ</li>
      <li>"a"            - Клавиша A</li>
      <li>"b"            - Клавиша B</li>
      <li>"c"            - Клавиша C</li>
      <li>"d"            - Клавиша D</li>
      <li>"e"            - Клавиша E</li>
      <li>"f"            - Клавиша F</li>
      <li>"g"            - Клавиша G</li>
      <li>"h"            - Клавиша H</li>
      <li>"i"            - Клавиша I</li>
      <li>"j"            - Клавиша J</li>
      <li>"k"            - Клавиша K</li>
      <li>"l"            - Клавиша L</li>
      <li>"m"            - Клавиша M</li>
      <li>"n"            - Клавиша N</li>
      <li>"o"            - Клавиша O</li>
      <li>"p"            - Клавиша P</li>
      <li>"q"            - Клавиша Q</li>
      <li>"r"            - Клавиша R</li>
      <li>"s"            - Клавиша S</li>
      <li>"t"            - Клавиша T</li>
      <li>"u"            - Клавиша U</li>
      <li>"v"            - Клавиша V</li>
      <li>"w"            - Клавиша W</li>
      <li>"x"            - Клавиша X</li>
      <li>"y"            - Клавиша Y</li>
      <li>"z"            - Клавиша Z</li>
      <li>"num0"         - Клавиша 0</li>
      <li>"num1"         - Клавиша 1</li>
      <li>"num2"         - Клавиша 2</li>
      <li>"num3"         - Клавиша 3</li>
      <li>"num4"         - Клавиша 4</li>
      <li>"num5"         - Клавиша 5</li>
      <li>"num6"         - Клавиша 6</li>
      <li>"num7"         - 7 клавиша</li>
      <li>"num8"         - 8 клавиша</li>
      <li>"num9"         - Клавиша 9</li>
      <li>"escape"       - Клавиша Escape</li>
      <li>"l-control"    - Левая клавиша управления</li>
      <li>"l-shift"      - Левая клавиша Shift</li>
      <li>"l-alt"        - Левая клавиша Alt</li>
      <li>"l-system"     - Левая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</li>
      <li>"r-control"    - Правая клавиша Control</li>
      <li>"r-shift"      - Правая клавиша Shift</li>
      <li>"r-alt"        - Правая клавиша Alt</li>
      <li>"r-system"     - Правая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</li>
      <li>"menu"         - Клавиша меню</li>
      <li>"l-bracket"    - Клавиша [</li>
      <li>"r-bracket"    - Клавиша ]</li>
      <li>"semicolon"    - Клавиша ;</li>
      <li>"comma"        - Клавиша ,</li>
      <li>"period"       - Клавиша .</li>
      <li>"quote"        - Клавиша '</li>
      <li>"slash"        - Клавиша /</li>
      <li>"backslash"    - Клавиша \</li>
      <li>"tilde"        - Клавиша ~</li>
      <li>"equal"        - Клавиша =</li>
      <li>"hyphen"       - Клавиша - (дефис)</li>
      <li>"space"        - Клавиша Space</li>
      <li>"enter"        - Клавиши Enter/Return</li>
      <li>"backspace"    - Клавиша Backspace</li>
      <li>"tab"          - Клавиша Tab</li>
      <li>"page-up"      - Клавиша PageUp</li>
      <li>"page-down"    - Клавиша PageDown</li>
      <li>"end"          - Клавиша End</li>
      <li>"home"         - Клавиша Home</li>
      <li>"insert"       - Клавиша Insert</li>
      <li>"del"          - Клавиша Delete</li>
      <li>"add"          - Клавиша +</li>
      <li>"subtract"     - Клавиша - (минус, обычно с numpad)</li>
      <li>"multiply"     - Клавиша *</li>
      <li>"divide"       - Клавиша /</li>
      <li>"left"         - Стрелка влево</li>
      <li>"right"        - Стрелка вправо</li>
      <li>"up"           - Стрелка вверх</li>
      <li>"down"         - Стрелка вниз</li>
      <li>"numpad0"      - Клавиша numpad 0</li>
      <li>"numpad1"      - Клавиша numpad 1</li>
      <li>"numpad2"      - Клавиша numpad 2</li>
      <li>"numpad3"      - Клавиша numpad 3</li>
      <li>"numpad4"      - Клавиша numpad 4</li>
      <li>"numpad5"      - Клавиша numpad 5</li>
      <li>"numpad6"      - Клавиша numpad 6</li>
      <li>"numpad7"      - Клавиша numpad 7</li>
      <li>"numpad8"      - Клавиша numpad 8</li>
      <li>"numpad9"      - Клавиша numpad 9</li>
      <li>"f1"           - Клавиша F1</li>
      <li>"f2"           - Клавиша F2</li>
      <li>"f3"           - Клавиша F3</li>
      <li>"f4"           - Клавиша F4</li>
      <li>"f5"           - Клавиша F5</li>
      <li>"f6"           - Клавиша F6</li>
      <li>"f7"           - Клавиша F7</li>
      <li>"f8"           - Клавиша F8</li>
      <li>"f9"           - Клавиша F9</li>
      <li>"f10"          - Клавиша F10</li>
      <li>"f11"          - Клавиша F11</li>
      <li>"f12"          - Клавиша F12</li>
      <li>"f13"          - Клавиша F13</li>
      <li>"f14"          - Клавиша F14</li>
      <li>"f15"          - Клавиша F15</li>
      <li>"pause"        - Клавиша Pause</li>
      <li>"dash"         - \deprecated Использовать вместо него дефис</li>
      <li>"back-space"   - \deprecated Используйте вместо него Backspace</li>
      <li>"back-slash"   - \deprecated Используйте обратную косую черту.</li>
      <li>"semi-colon"   - \deprecated Использовать вместо запятой точку с запятой</li>
      <li>"mouse-left"      - Левая кнопка мыши</li>
      <li>"mouse-right"     - Правая кнопка мыши</li>
      <li>"mouse-middle"    - Средняя кнопка мыши (колесико)</li>
      <li>"mouse-x-button1" - Первая дополнительная кнопка мыши</li>
      <li>"mouse-x-button2" - Вторая дополнительная кнопка мыши</li>
      <li>"mouse-wheel-up"    - Прокрутка колесико мыши вверх</li>
      <li>"mouse-wheel-down"  - Прокрутка колесико мыши вниз</li>
      <li>"mouse-wheel-left"  - Прокрутка колесика мыши влево</li>
      <li>"mouse-wheel-right" - Прокрутка колесика мыши вправо</li>
    </ul>
  </details>
  
- Клавиши

  Пример:
  ```yaml
  key: e #клавиша E
  #или
  key: return #клавиша Enter
  ```

  <details>
    <summary>Полный список клавиш</summary>
    <ul>
      <li>"unknown"      - Не обработанный ключ</li>
      <li>"a"            - Клавиша A</li>
      <li>"b"            - Клавиша B</li>
      <li>"c"            - Клавиша C</li>
      <li>"d"            - Клавиша D</li>
      <li>"e"            - Клавиша E</li>
      <li>"f"            - Клавиша F</li>
      <li>"g"            - Клавиша G</li>
      <li>"h"            - Клавиша H</li>
      <li>"i"            - Клавиша I</li>
      <li>"j"            - Клавиша J</li>
      <li>"k"            - Клавиша K</li>
      <li>"l"            - Клавиша L</li>
      <li>"m"            - Клавиша M</li>
      <li>"n"            - Клавиша N</li>
      <li>"o"            - Клавиша O</li>
      <li>"p"            - Клавиша P</li>
      <li>"q"            - Клавиша Q</li>
      <li>"r"            - Клавиша R</li>
      <li>"s"            - Клавиша S</li>
      <li>"t"            - Клавиша T</li>
      <li>"u"            - Клавиша U</li>
      <li>"v"            - Клавиша V</li>
      <li>"w"            - Клавиша W</li>
      <li>"x"            - Клавиша X</li>
      <li>"y"            - Клавиша Y</li>
      <li>"z"            - Клавиша Z</li>
      <li>"num0"         - Клавиша 0</li>
      <li>"num1"         - Клавиша 1</li>
      <li>"num2"         - Клавиша 2</li>
      <li>"num3"         - Клавиша 3</li>
      <li>"num4"         - Клавиша 4</li>
      <li>"num5"         - Клавиша 5</li>
      <li>"num6"         - Клавиша 6</li>
      <li>"num7"         - 7 клавиша</li>
      <li>"num8"         - 8 клавиша</li>
      <li>"num9"         - Клавиша 9</li>
      <li>"escape"       - Клавиша Escape</li>
      <li>"l-control"    - Левая клавиша управления</li>
      <li>"l-shift"      - Левая клавиша Shift</li>
      <li>"l-alt"        - Левая клавиша Alt</li>
      <li>"l-system"     - Левая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</li>
      <li>"r-control"    - Правая клавиша Control</li>
      <li>"r-shift"      - Правая клавиша Shift</li>
      <li>"r-alt"        - Правая клавиша Alt</li>
      <li>"r-system"     - Правая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</li>
      <li>"menu"         - Клавиша меню</li>
      <li>"l-bracket"    - Клавиша [</li>
      <li>"r-bracket"    - Клавиша ]</li>
      <li>"semicolon"    - Клавиша ;</li>
      <li>"comma"        - Клавиша ,</li>
      <li>"period"       - Клавиша .</li>
      <li>"quote"        - Клавиша '</li>
      <li>"slash"        - Клавиша /</li>
      <li>"backslash"    - Клавиша \</li>
      <li>"tilde"        - Клавиша ~</li>
      <li>"equal"        - Клавиша =</li>
      <li>"hyphen"       - Клавиша - (дефис)</li>
      <li>"space"        - Клавиша Space</li>
      <li>"enter"        - Клавиши Enter/Return</li>
      <li>"backspace"    - Клавиша Backspace</li>
      <li>"tab"          - Клавиша Tab</li>
      <li>"page-up"      - Клавиша PageUp</li>
      <li>"page-down"    - Клавиша PageDown</li>
      <li>"end"          - Клавиша End</li>
      <li>"home"         - Клавиша Home</li>
      <li>"insert"       - Клавиша Insert</li>
      <li>"del"          - Клавиша Delete</li>
      <li>"add"          - Клавиша +</li>
      <li>"subtract"     - Клавиша - (минус, обычно с numpad)</li>
      <li>"multiply"     - Клавиша *</li>
      <li>"divide"       - Клавиша /</li>
      <li>"left"         - Стрелка влево</li>
      <li>"right"        - Стрелка вправо</li>
      <li>"up"           - Стрелка вверх</li>
      <li>"down"         - Стрелка вниз</li>
      <li>"numpad0"      - Клавиша numpad 0</li>
      <li>"numpad1"      - Клавиша numpad 1</li>
      <li>"numpad2"      - Клавиша numpad 2</li>
      <li>"numpad3"      - Клавиша numpad 3</li>
      <li>"numpad4"      - Клавиша numpad 4</li>
      <li>"numpad5"      - Клавиша numpad 5</li>
      <li>"numpad6"      - Клавиша numpad 6</li>
      <li>"numpad7"      - Клавиша numpad 7</li>
      <li>"numpad8"      - Клавиша numpad 8</li>
      <li>"numpad9"      - Клавиша numpad 9</li>
      <li>"f1"           - Клавиша F1</li>
      <li>"f2"           - Клавиша F2</li>
      <li>"f3"           - Клавиша F3</li>
      <li>"f4"           - Клавиша F4</li>
      <li>"f5"           - Клавиша F5</li>
      <li>"f6"           - Клавиша F6</li>
      <li>"f7"           - Клавиша F7</li>
      <li>"f8"           - Клавиша F8</li>
      <li>"f9"           - Клавиша F9</li>
      <li>"f10"          - Клавиша F10</li>
      <li>"f11"          - Клавиша F11</li>
      <li>"f12"          - Клавиша F12</li>
      <li>"f13"          - Клавиша F13</li>
      <li>"f14"          - Клавиша F14</li>
      <li>"f15"          - Клавиша F15</li>
      <li>"pause"        - Клавиша Pause</li>
      <li>"dash"         - \deprecated Использовать вместо него дефис</li>
      <li>"back-space"   - \deprecated Используйте вместо него Backspace</li>
      <li>"back-slash"   - \deprecated Используйте обратную косую черту.</li>
      <li>"semi-colon"   - \deprecated Использовать вместо запятой точку с запятой</li>
    </ul>
  </details>

- Кнопки мыши

  Пример:
  ```yaml
  key: mouse-left #левая кнопка мыши
  #или
  key: mouse-wheel-up #прокрутка колеса мыши наверх
  ```

  <details>
    <summary>Полный список кнопок</summary>
    <ul>
      <li>"mouse-left"      - Левая кнопка мыши</li>
      <li>"mouse-right"     - Правая кнопка мыши</li>
      <li>"mouse-middle"    - Средняя кнопка мыши (колесико)</li>
      <li>"mouse-x-button1" - Первая дополнительная кнопка мыши</li>
      <li>"mouse-x-button2" - Вторая дополнительная кнопка мыши</li>
      <li>"mouse-wheel-up"    - Прокрутка колесика мыши вверх</li>
      <li>"mouse-wheel-down"  - Прокрутка колесика мыши вниз</li>
      <li>"mouse-wheel-left"  - Прокрутка колесика мыши влево</li>
      <li>"mouse-wheel-right" - Прокрутка колесика мыши вправо</li>
    </ul>
  </details>