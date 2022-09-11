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
      <li><code>unknown</code>      - Не обработанный ключ</li>
      <li><code>a</code>            - Клавиша A</li>
      <li><code>b</code>            - Клавиша B</li>
      <li><code>c</code>            - Клавиша C</li>
      <li><code>d</code>            - Клавиша D</li>
      <li><code>e</code>            - Клавиша E</li>
      <li><code>f</code>            - Клавиша F</li>
      <li><code>g</code>            - Клавиша G</li>
      <li><code>h</code>            - Клавиша H</li>
      <li><code>i</code>            - Клавиша I</li>
      <li><code>j</code>            - Клавиша J</li>
      <li><code>k</code>            - Клавиша K</li>
      <li><code>l</code>            - Клавиша L</li>
      <li><code>m</code>            - Клавиша M</li>
      <li><code>n</code>            - Клавиша N</li>
      <li><code>o</code>            - Клавиша O</li>
      <li><code>p</code>            - Клавиша P</li>
      <li><code>q</code>            - Клавиша Q</li>
      <li><code>r</code>            - Клавиша R</li>
      <li><code>s</code>            - Клавиша S</li>
      <li><code>t</code>            - Клавиша T</li>
      <li><code>u</code>            - Клавиша U</li>
      <li><code>v</code>            - Клавиша V</li>
      <li><code>w</code>            - Клавиша W</li>
      <li><code>x</code>            - Клавиша X</li>
      <li><code>y</code>            - Клавиша Y</li>
      <li><code>z</code>            - Клавиша Z</li>
      <li><code>num0</code>         - Клавиша 0</li>
      <li><code>num1</code>         - Клавиша 1</li>
      <li><code>num2</code>         - Клавиша 2</li>
      <li><code>num3</code>         - Клавиша 3</li>
      <li><code>num4</code>         - Клавиша 4</li>
      <li><code>num5</code>         - Клавиша 5</li>
      <li><code>num6</code>         - Клавиша 6</li>
      <li><code>num7</code>         - 7 клавиша</li>
      <li><code>num8</code>         - 8 клавиша</li>
      <li><code>num9</code>         - Клавиша 9</li>
      <li><code>escape</code>       - Клавиша Escape</li>
      <li><code>l-control</code>    - Левая клавиша управления</li>
      <li><code>l-shift</code>      - Левая клавиша Shift</li>
      <li><code>l-alt</code>        - Левая клавиша Alt</li>
      <li><code>l-system</code>     - Левая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</li>
      <li><code>r-control</code>    - Правая клавиша Control</li>
      <li><code>r-shift</code>      - Правая клавиша Shift</li>
      <li><code>r-alt</code>        - Правая клавиша Alt</li>
      <li><code>r-system</code>     - Правая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</li>
      <li><code>menu</code>         - Клавиша меню</li>
      <li><code>l-bracket</code>    - Клавиша [</li>
      <li><code>r-bracket</code>    - Клавиша ]</li>
      <li><code>semicolon</code>    - Клавиша ;</li>
      <li><code>comma</code>        - Клавиша ,</li>
      <li><code>period</code>       - Клавиша .</li>
      <li><code>quote</code>        - Клавиша '</li>
      <li><code>slash</code>        - Клавиша /</li>
      <li><code>backslash</code>    - Клавиша \</li>
      <li><code>tilde</code>        - Клавиша ~</li>
      <li><code>equal</code>        - Клавиша =</li>
      <li><code>hyphen</code>       - Клавиша - (дефис)</li>
      <li><code>space</code>        - Клавиша Space</li>
      <li><code>enter</code>        - Клавиши Enter/Return</li>
      <li><code>backspace</code>    - Клавиша Backspace</li>
      <li><code>tab</code>          - Клавиша Tab</li>
      <li><code>page-up</code>      - Клавиша PageUp</li>
      <li><code>page-down</code>    - Клавиша PageDown</li>
      <li><code>end</code>          - Клавиша End</li>
      <li><code>home</code>         - Клавиша Home</li>
      <li><code>insert</code>       - Клавиша Insert</li>
      <li><code>del</code>          - Клавиша Delete</li>
      <li><code>add</code>          - Клавиша +</li>
      <li><code>subtract</code>     - Клавиша - (минус, обычно с numpad)</li>
      <li><code>multiply</code>     - Клавиша *</li>
      <li><code>divide</code>       - Клавиша /</li>
      <li><code>left</code>         - Стрелка влево</li>
      <li><code>right</code>        - Стрелка вправо</li>
      <li><code>up</code>           - Стрелка вверх</li>
      <li><code>down</code>         - Стрелка вниз</li>
      <li><code>numpad0</code>      - Клавиша numpad 0</li>
      <li><code>numpad1</code>      - Клавиша numpad 1</li>
      <li><code>numpad2</code>      - Клавиша numpad 2</li>
      <li><code>numpad3</code>      - Клавиша numpad 3</li>
      <li><code>numpad4</code>      - Клавиша numpad 4</li>
      <li><code>numpad5</code>      - Клавиша numpad 5</li>
      <li><code>numpad6</code>      - Клавиша numpad 6</li>
      <li><code>numpad7</code>      - Клавиша numpad 7</li>
      <li><code>numpad8</code>      - Клавиша numpad 8</li>
      <li><code>numpad9</code>      - Клавиша numpad 9</li>
      <li><code>f1</code>           - Клавиша F1</li>
      <li><code>f2</code>           - Клавиша F2</li>
      <li><code>f3</code>           - Клавиша F3</li>
      <li><code>f4</code>           - Клавиша F4</li>
      <li><code>f5</code>           - Клавиша F5</li>
      <li><code>f6</code>           - Клавиша F6</li>
      <li><code>f7</code>           - Клавиша F7</li>
      <li><code>f8</code>           - Клавиша F8</li>
      <li><code>f9</code>           - Клавиша F9</li>
      <li><code>f10</code>          - Клавиша F10</li>
      <li><code>f11</code>          - Клавиша F11</li>
      <li><code>f12</code>          - Клавиша F12</li>
      <li><code>f13</code>          - Клавиша F13</li>
      <li><code>f14</code>          - Клавиша F14</li>
      <li><code>f15</code>          - Клавиша F15</li>
      <li><code>pause</code>        - Клавиша Pause</li>
      <li><code>dash</code>         - \deprecated Использовать вместо него дефис</li>
      <li><code>back-space</code>   - \deprecated Используйте вместо него Backspace</li>
      <li><code>back-slash</code>   - \deprecated Используйте обратную косую черту.</li>
      <li><code>semi-colon</code>   - \deprecated Использовать вместо запятой точку с запятой</li>
      <li><code>mouse-left</code>      - Левая кнопка мыши</li>
      <li><code>mouse-right</code>     - Правая кнопка мыши</li>
      <li><code>mouse-middle</code>    - Средняя кнопка мыши (колесико)</li>
      <li><code>mouse-x-button1</code> - Первая дополнительная кнопка мыши</li>
      <li><code>mouse-x-button2</code> - Вторая дополнительная кнопка мыши</li>
      <li><code>mouse-wheel-up</code>    - Прокрутка колесико мыши вверх</li>
      <li><code>mouse-wheel-down</code>  - Прокрутка колесико мыши вниз</li>
      <li><code>mouse-wheel-left</code>  - Прокрутка колесика мыши влево</li>
      <li><code>mouse-wheel-right</code> - Прокрутка колесика мыши вправо</li>
    </ul>
  </details>
  
- Клавиши (sf::Keyboard::Key)

  Пример:
  ```yaml
  key: e #клавиша E
  #или
  key: return #клавиша Enter
  ```

  <details>
    <summary>Полный список клавиш</summary>
    <ul>
      <li><code>unknown</code>      - Не обработанный ключ</li>
      <li><code>a</code>            - Клавиша A</li>
      <li><code>b</code>            - Клавиша B</li>
      <li><code>c</code>            - Клавиша C</li>
      <li><code>d</code>            - Клавиша D</li>
      <li><code>e</code>            - Клавиша E</li>
      <li><code>f</code>            - Клавиша F</li>
      <li><code>g</code>            - Клавиша G</li>
      <li><code>h</code>            - Клавиша H</li>
      <li><code>i</code>            - Клавиша I</li>
      <li><code>j</code>            - Клавиша J</li>
      <li><code>k</code>            - Клавиша K</li>
      <li><code>l</code>            - Клавиша L</li>
      <li><code>m</code>            - Клавиша M</li>
      <li><code>n</code>            - Клавиша N</li>
      <li><code>o</code>            - Клавиша O</li>
      <li><code>p</code>            - Клавиша P</li>
      <li><code>q</code>            - Клавиша Q</li>
      <li><code>r</code>            - Клавиша R</li>
      <li><code>s</code>            - Клавиша S</li>
      <li><code>t</code>            - Клавиша T</li>
      <li><code>u</code>            - Клавиша U</li>
      <li><code>v</code>            - Клавиша V</li>
      <li><code>w</code>            - Клавиша W</li>
      <li><code>x</code>            - Клавиша X</li>
      <li><code>y</code>            - Клавиша Y</li>
      <li><code>z</code>            - Клавиша Z</li>
      <li><code>num0</code>         - Клавиша 0</li>
      <li><code>num1</code>         - Клавиша 1</li>
      <li><code>num2</code>         - Клавиша 2</li>
      <li><code>num3</code>         - Клавиша 3</li>
      <li><code>num4</code>         - Клавиша 4</li>
      <li><code>num5</code>         - Клавиша 5</li>
      <li><code>num6</code>         - Клавиша 6</li>
      <li><code>num7</code>         - 7 клавиша</li>
      <li><code>num8</code>         - 8 клавиша</li>
      <li><code>num9</code>         - Клавиша 9</li>
      <li><code>escape</code>       - Клавиша Escape</li>
      <li><code>l-control</code>    - Левая клавиша управления</li>
      <li><code>l-shift</code>      - Левая клавиша Shift</li>
      <li><code>l-alt</code>        - Левая клавиша Alt</li>
      <li><code>l-system</code>     - Левая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</li>
      <li><code>r-control</code>    - Правая клавиша Control</li>
      <li><code>r-shift</code>      - Правая клавиша Shift</li>
      <li><code>r-alt</code>        - Правая клавиша Alt</li>
      <li><code>r-system</code>     - Правая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</li>
      <li><code>menu</code>         - Клавиша меню</li>
      <li><code>l-bracket</code>    - Клавиша [</li>
      <li><code>r-bracket</code>    - Клавиша ]</li>
      <li><code>semicolon</code>    - Клавиша ;</li>
      <li><code>comma</code>        - Клавиша ,</li>
      <li><code>period</code>       - Клавиша .</li>
      <li><code>quote</code>        - Клавиша '</li>
      <li><code>slash</code>        - Клавиша /</li>
      <li><code>backslash</code>    - Клавиша \</li>
      <li><code>tilde</code>        - Клавиша ~</li>
      <li><code>equal</code>        - Клавиша =</li>
      <li><code>hyphen</code>       - Клавиша - (дефис)</li>
      <li><code>space</code>        - Клавиша Space</li>
      <li><code>enter</code>        - Клавиши Enter/Return</li>
      <li><code>backspace</code>    - Клавиша Backspace</li>
      <li><code>tab</code>          - Клавиша Tab</li>
      <li><code>page-up</code>      - Клавиша PageUp</li>
      <li><code>page-down</code>    - Клавиша PageDown</li>
      <li><code>end</code>          - Клавиша End</li>
      <li><code>home</code>         - Клавиша Home</li>
      <li><code>insert</code>       - Клавиша Insert</li>
      <li><code>del</code>          - Клавиша Delete</li>
      <li><code>add</code>          - Клавиша +</li>
      <li><code>subtract</code>     - Клавиша - (минус, обычно с numpad)</li>
      <li><code>multiply</code>     - Клавиша *</li>
      <li><code>divide</code>       - Клавиша /</li>
      <li><code>left</code>         - Стрелка влево</li>
      <li><code>right</code>        - Стрелка вправо</li>
      <li><code>up</code>           - Стрелка вверх</li>
      <li><code>down</code>         - Стрелка вниз</li>
      <li><code>numpad0</code>      - Клавиша numpad 0</li>
      <li><code>numpad1</code>      - Клавиша numpad 1</li>
      <li><code>numpad2</code>      - Клавиша numpad 2</li>
      <li><code>numpad3</code>      - Клавиша numpad 3</li>
      <li><code>numpad4</code>      - Клавиша numpad 4</li>
      <li><code>numpad5</code>      - Клавиша numpad 5</li>
      <li><code>numpad6</code>      - Клавиша numpad 6</li>
      <li><code>numpad7</code>      - Клавиша numpad 7</li>
      <li><code>numpad8</code>      - Клавиша numpad 8</li>
      <li><code>numpad9</code>      - Клавиша numpad 9</li>
      <li><code>f1</code>           - Клавиша F1</li>
      <li><code>f2</code>           - Клавиша F2</li>
      <li><code>f3</code>           - Клавиша F3</li>
      <li><code>f4</code>           - Клавиша F4</li>
      <li><code>f5</code>           - Клавиша F5</li>
      <li><code>f6</code>           - Клавиша F6</li>
      <li><code>f7</code>           - Клавиша F7</li>
      <li><code>f8</code>           - Клавиша F8</li>
      <li><code>f9</code>           - Клавиша F9</li>
      <li><code>f10</code>          - Клавиша F10</li>
      <li><code>f11</code>          - Клавиша F11</li>
      <li><code>f12</code>          - Клавиша F12</li>
      <li><code>f13</code>          - Клавиша F13</li>
      <li><code>f14</code>          - Клавиша F14</li>
      <li><code>f15</code>          - Клавиша F15</li>
      <li><code>pause</code>        - Клавиша Pause</li>
      <li><code>dash</code>         - \deprecated Использовать вместо него дефис</li>
      <li><code>back-space</code>   - \deprecated Используйте вместо него Backspace</li>
      <li><code>back-slash</code>   - \deprecated Используйте обратную косую черту.</li>
      <li><code>semi-colon</code>   - \deprecated Использовать вместо запятой точку с запятой</li>
    </ul>
  </details>

- Кнопки мыши (sf::Mouse::Button)

  Пример:
  ```yaml
  key: mouse-left #левая кнопка мыши
  #или
  key: mouse-wheel-up #прокрутка колеса мыши наверх
  ```

  <details>
    <summary>Полный список кнопок</summary>
    <ul>
      <li><code>mouse-left</code>      - Левая кнопка мыши</li>
      <li><code>mouse-right</code>     - Правая кнопка мыши</li>
      <li><code>mouse-middle</code>    - Средняя кнопка мыши (колесико)</li>
      <li><code>mouse-x-button1</code> - Первая дополнительная кнопка мыши</li>
      <li><code>mouse-x-button2</code> - Вторая дополнительная кнопка мыши</li>
      <li><code>mouse-wheel-up</code>    - Прокрутка колесико мыши вверх</li>
      <li><code>mouse-wheel-down</code>  - Прокрутка колесико мыши вниз</li>
      <li><code>mouse-wheel-left</code>  - Прокрутка колесика мыши влево</li>
      <li><code>mouse-wheel-right</code> - Прокрутка колесика мыши вправо</li>
    </ul>
  </details>