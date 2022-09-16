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
    <table>
      <tr><th>Ключ</th><th>Описание</th></tr>
      <tr><td><code>unknown</code></td>      <td>Не обработанный ключ</td></tr>
      <tr><td><code>a</code></td>            <td>Клавиша A</td></tr>
      <tr><td><code>b</code></td>            <td>Клавиша B</td></tr>
      <tr><td><code>c</code></td>            <td>Клавиша C</td></tr>
      <tr><td><code>d</code></td>            <td>Клавиша D</td></tr>
      <tr><td><code>e</code></td>            <td>Клавиша E</td></tr>
      <tr><td><code>f</code></td>            <td>Клавиша F</td></tr>
      <tr><td><code>g</code></td>            <td>Клавиша G</td></tr>
      <tr><td><code>h</code></td>            <td>Клавиша H</td></tr>
      <tr><td><code>i</code></td>            <td>Клавиша I</td></tr>
      <tr><td><code>j</code></td>            <td>Клавиша J</td></tr>
      <tr><td><code>k</code></td>            <td>Клавиша K</td></tr>
      <tr><td><code>l</code></td>            <td>Клавиша L</td></tr>
      <tr><td><code>m</code></td>            <td>Клавиша M</td></tr>
      <tr><td><code>n</code></td>            <td>Клавиша N</td></tr>
      <tr><td><code>o</code></td>            <td>Клавиша O</td></tr>
      <tr><td><code>p</code></td>            <td>Клавиша P</td></tr>
      <tr><td><code>q</code></td>            <td>Клавиша Q</td></tr>
      <tr><td><code>r</code></td>            <td>Клавиша R</td></tr>
      <tr><td><code>s</code></td>            <td>Клавиша S</td></tr>
      <tr><td><code>t</code></td>            <td>Клавиша T</td></tr>
      <tr><td><code>u</code></td>            <td>Клавиша U</td></tr>
      <tr><td><code>v</code></td>            <td>Клавиша V</td></tr>
      <tr><td><code>w</code></td>            <td>Клавиша W</td></tr>
      <tr><td><code>x</code></td>            <td>Клавиша X</td></tr>
      <tr><td><code>y</code></td>            <td>Клавиша Y</td></tr>
      <tr><td><code>z</code></td>            <td>Клавиша Z</td></tr>
      <tr><td><code>num0</code></td>         <td>Клавиша 0</td></tr>
      <tr><td><code>num1</code></td>         <td>Клавиша 1</td></tr>
      <tr><td><code>num2</code></td>         <td>Клавиша 2</td></tr>
      <tr><td><code>num3</code></td>         <td>Клавиша 3</td></tr>
      <tr><td><code>num4</code></td>         <td>Клавиша 4</td></tr>
      <tr><td><code>num5</code></td>         <td>Клавиша 5</td></tr>
      <tr><td><code>num6</code></td>         <td>Клавиша 6</td></tr>
      <tr><td><code>num7</code></td>         <td>Клавиша 7</td></tr>
      <tr><td><code>num8</code></td>         <td>Клавиша 8</td></tr>
      <tr><td><code>num9</code></td>         <td>Клавиша 9</td></tr>
      <tr><td><code>escape</code></td>       <td>Клавиша Escape</td></tr>
      <tr><td><code>l-control</code></td>    <td>Левая клавиша управления</td></tr>
      <tr><td><code>l-shift</code></td>      <td>Левая клавиша Shift</td></tr>
      <tr><td><code>l-alt</code></td>        <td>Левая клавиша Alt</td></tr>
      <tr><td><code>l-system</code></td>     <td>Левая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</td></tr>
      <tr><td><code>r-control</code></td>    <td>Правая клавиша Control</td></tr>
      <tr><td><code>r-shift</code></td>      <td>Правая клавиша Shift</td></tr>
      <tr><td><code>r-alt</code></td>        <td>Правая клавиша Alt</td></tr>
      <tr><td><code>r-system</code></td>     <td>Правая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</td></tr>
      <tr><td><code>menu</code></td>         <td>Клавиша меню</td></tr>
      <tr><td><code>l-bracket</code></td>    <td>Клавиша [</td></tr>
      <tr><td><code>r-bracket</code></td>    <td>Клавиша ]</td></tr>
      <tr><td><code>semicolon</code></td>    <td>Клавиша ;</td></tr>
      <tr><td><code>comma</code></td>        <td>Клавиша ,</td></tr>
      <tr><td><code>period</code></td>       <td>Клавиша .</td></tr>
      <tr><td><code>quote</code></td>        <td>Клавиша '</td></tr>
      <tr><td><code>slash</code></td>        <td>Клавиша /</td></tr>
      <tr><td><code>backslash</code></td>    <td>Клавиша \</td></tr>
      <tr><td><code>tilde</code></td>        <td>Клавиша ~</td></tr>
      <tr><td><code>equal</code></td>        <td>Клавиша =</td></tr>
      <tr><td><code>hyphen</code></td>       <td>Клавиша - (дефис)</td></tr>
      <tr><td><code>space</code></td>        <td>Клавиша Space</td></tr>
      <tr><td><code>enter</code></td>        <td>Клавиши Enter/Return</td></tr>
      <tr><td><code>backspace</code></td>    <td>Клавиша Backspace</td></tr>
      <tr><td><code>tab</code></td>          <td>Клавиша Tab</td></tr>
      <tr><td><code>page-up</code></td>      <td>Клавиша PageUp</td></tr>
      <tr><td><code>page-down</code></td>    <td>Клавиша PageDown</td></tr>
      <tr><td><code>end</code></td>          <td>Клавиша End</td></tr>
      <tr><td><code>home</code></td>         <td>Клавиша Home</td></tr>
      <tr><td><code>insert</code></td>       <td>Клавиша Insert</td></tr>
      <tr><td><code>del</code></td>          <td>Клавиша Delete</td></tr>
      <tr><td><code>add</code></td>          <td>Клавиша +</td></tr>
      <tr><td><code>subtract</code></td>     <td>Клавиша - (минус, обычно с numpad)</td></tr>
      <tr><td><code>multiply</code></td>     <td>Клавиша *</td></tr>
      <tr><td><code>divide</code></td>       <td>Клавиша /</td></tr>
      <tr><td><code>left</code></td>         <td>Стрелка влево</td></tr>
      <tr><td><code>right</code></td>        <td>Стрелка вправо</td></tr>
      <tr><td><code>up</code></td>           <td>Стрелка вверх</td></tr>
      <tr><td><code>down</code></td>         <td>Стрелка вниз</td></tr>
      <tr><td><code>numpad0</code></td>      <td>Клавиша numpad 0</td></tr>
      <tr><td><code>numpad1</code></td>      <td>Клавиша numpad 1</td></tr>
      <tr><td><code>numpad2</code></td>      <td>Клавиша numpad 2</td></tr>
      <tr><td><code>numpad3</code></td>      <td>Клавиша numpad 3</td></tr>
      <tr><td><code>numpad4</code></td>      <td>Клавиша numpad 4</td></tr>
      <tr><td><code>numpad5</code></td>      <td>Клавиша numpad 5</td></tr>
      <tr><td><code>numpad6</code></td>      <td>Клавиша numpad 6</td></tr>
      <tr><td><code>numpad7</code></td>      <td>Клавиша numpad 7</td></tr>
      <tr><td><code>numpad8</code></td>      <td>Клавиша numpad 8</td></tr>
      <tr><td><code>numpad9</code></td>      <td>Клавиша numpad 9</td></tr>
      <tr><td><code>f1</code></td>           <td>Клавиша F1</td></tr>
      <tr><td><code>f2</code></td>           <td>Клавиша F2</td></tr>
      <tr><td><code>f3</code></td>           <td>Клавиша F3</td></tr>
      <tr><td><code>f4</code></td>           <td>Клавиша F4</td></tr>
      <tr><td><code>f5</code></td>           <td>Клавиша F5</td></tr>
      <tr><td><code>f6</code></td>           <td>Клавиша F6</td></tr>
      <tr><td><code>f7</code></td>           <td>Клавиша F7</td></tr>
      <tr><td><code>f8</code></td>           <td>Клавиша F8</td></tr>
      <tr><td><code>f9</code></td>           <td>Клавиша F9</td></tr>
      <tr><td><code>f10</code></td>          <td>Клавиша F10</td></tr>
      <tr><td><code>f11</code></td>          <td>Клавиша F11</td></tr>
      <tr><td><code>f12</code></td>          <td>Клавиша F12</td></tr>
      <tr><td><code>f13</code></td>          <td>Клавиша F13</td></tr>
      <tr><td><code>f14</code></td>          <td>Клавиша F14</td></tr>
      <tr><td><code>f15</code></td>          <td>Клавиша F15</td></tr>
      <tr><td><code>pause</code></td>        <td>Клавиша Pause</td></tr>
      <tr><td><code>dash</code></td>         <td>\deprecated Используйте вместо него <code>hyphen</code></td></tr>
      <tr><td><code>back-space</code></td>   <td>\deprecated Используйте вместо него <code>backspace</code></td></tr>
      <tr><td><code>back-slash</code></td>   <td>\deprecated Используйте вместо него <code>backslash</code></td></tr>
      <tr><td><code>semi-colon</code></td>   <td>\deprecated Используйте вместо него <code>semicolon</code></td></tr>
      <tr><td><code>mouse-left</code></td>        <td>Левая кнопка мыши</td></tr>
      <tr><td><code>mouse-right</code></td>       <td>Правая кнопка мыши</td></tr>
      <tr><td><code>mouse-middle</code></td>      <td>Средняя кнопка мыши (колесико)</td></tr>
      <tr><td><code>mouse-x-button1</code></td>   <td>Первая дополнительная кнопка мыши</td></tr>
      <tr><td><code>mouse-x-button2</code></td>   <td>Вторая дополнительная кнопка мыши</td></tr>
      <tr><td><code>mouse-wheel-up</code></td>    <td>Прокрутка колесико мыши вверх</td></tr>
      <tr><td><code>mouse-wheel-down</code></td>  <td>Прокрутка колесико мыши вниз</td></tr>
      <tr><td><code>mouse-wheel-left</code></td>  <td>Прокрутка колесика мыши влево</td></tr>
      <tr><td><code>mouse-wheel-right</code></td> <td>Прокрутка колесика мыши вправо</td></tr>
    </table>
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
    <table>
      <tr><th>Ключ</th><th>Описание</th></tr>
      <tr><td><code>unknown</code></td>      <td>Не обработанный ключ</td></tr>
      <tr><td><code>a</code></td>            <td>Клавиша A</td></tr>
      <tr><td><code>b</code></td>            <td>Клавиша B</td></tr>
      <tr><td><code>c</code></td>            <td>Клавиша C</td></tr>
      <tr><td><code>d</code></td>            <td>Клавиша D</td></tr>
      <tr><td><code>e</code></td>            <td>Клавиша E</td></tr>
      <tr><td><code>f</code></td>            <td>Клавиша F</td></tr>
      <tr><td><code>g</code></td>            <td>Клавиша G</td></tr>
      <tr><td><code>h</code></td>            <td>Клавиша H</td></tr>
      <tr><td><code>i</code></td>            <td>Клавиша I</td></tr>
      <tr><td><code>j</code></td>            <td>Клавиша J</td></tr>
      <tr><td><code>k</code></td>            <td>Клавиша K</td></tr>
      <tr><td><code>l</code></td>            <td>Клавиша L</td></tr>
      <tr><td><code>m</code></td>            <td>Клавиша M</td></tr>
      <tr><td><code>n</code></td>            <td>Клавиша N</td></tr>
      <tr><td><code>o</code></td>            <td>Клавиша O</td></tr>
      <tr><td><code>p</code></td>            <td>Клавиша P</td></tr>
      <tr><td><code>q</code></td>            <td>Клавиша Q</td></tr>
      <tr><td><code>r</code></td>            <td>Клавиша R</td></tr>
      <tr><td><code>s</code></td>            <td>Клавиша S</td></tr>
      <tr><td><code>t</code></td>            <td>Клавиша T</td></tr>
      <tr><td><code>u</code></td>            <td>Клавиша U</td></tr>
      <tr><td><code>v</code></td>            <td>Клавиша V</td></tr>
      <tr><td><code>w</code></td>            <td>Клавиша W</td></tr>
      <tr><td><code>x</code></td>            <td>Клавиша X</td></tr>
      <tr><td><code>y</code></td>            <td>Клавиша Y</td></tr>
      <tr><td><code>z</code></td>            <td>Клавиша Z</td></tr>
      <tr><td><code>num0</code></td>         <td>Клавиша 0</td></tr>
      <tr><td><code>num1</code></td>         <td>Клавиша 1</td></tr>
      <tr><td><code>num2</code></td>         <td>Клавиша 2</td></tr>
      <tr><td><code>num3</code></td>         <td>Клавиша 3</td></tr>
      <tr><td><code>num4</code></td>         <td>Клавиша 4</td></tr>
      <tr><td><code>num5</code></td>         <td>Клавиша 5</td></tr>
      <tr><td><code>num6</code></td>         <td>Клавиша 6</td></tr>
      <tr><td><code>num7</code></td>         <td>Клавиша 7</td></tr>
      <tr><td><code>num8</code></td>         <td>Клавиша 8</td></tr>
      <tr><td><code>num9</code></td>         <td>Клавиша 9</td></tr>
      <tr><td><code>escape</code></td>       <td>Клавиша Escape</td></tr>
      <tr><td><code>l-control</code></td>    <td>Левая клавиша управления</td></tr>
      <tr><td><code>l-shift</code></td>      <td>Левая клавиша Shift</td></tr>
      <tr><td><code>l-alt</code></td>        <td>Левая клавиша Alt</td></tr>
      <tr><td><code>l-system</code></td>     <td>Левая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</td></tr>
      <tr><td><code>r-control</code></td>    <td>Правая клавиша Control</td></tr>
      <tr><td><code>r-shift</code></td>      <td>Правая клавиша Shift</td></tr>
      <tr><td><code>r-alt</code></td>        <td>Правая клавиша Alt</td></tr>
      <tr><td><code>r-system</code></td>     <td>Правая клавиша для конкретной ОС: window (Windows и Linux), apple (MacOS X), ...</td></tr>
      <tr><td><code>menu</code></td>         <td>Клавиша меню</td></tr>
      <tr><td><code>l-bracket</code></td>    <td>Клавиша [</td></tr>
      <tr><td><code>r-bracket</code></td>    <td>Клавиша ]</td></tr>
      <tr><td><code>semicolon</code></td>    <td>Клавиша ;</td></tr>
      <tr><td><code>comma</code></td>        <td>Клавиша ,</td></tr>
      <tr><td><code>period</code></td>       <td>Клавиша .</td></tr>
      <tr><td><code>quote</code></td>        <td>Клавиша '</td></tr>
      <tr><td><code>slash</code></td>        <td>Клавиша /</td></tr>
      <tr><td><code>backslash</code></td>    <td>Клавиша \</td></tr>
      <tr><td><code>tilde</code></td>        <td>Клавиша ~</td></tr>
      <tr><td><code>equal</code></td>        <td>Клавиша =</td></tr>
      <tr><td><code>hyphen</code></td>       <td>Клавиша - (дефис)</td></tr>
      <tr><td><code>space</code></td>        <td>Клавиша Space</td></tr>
      <tr><td><code>enter</code></td>        <td>Клавиши Enter/Return</td></tr>
      <tr><td><code>backspace</code></td>    <td>Клавиша Backspace</td></tr>
      <tr><td><code>tab</code></td>          <td>Клавиша Tab</td></tr>
      <tr><td><code>page-up</code></td>      <td>Клавиша PageUp</td></tr>
      <tr><td><code>page-down</code></td>    <td>Клавиша PageDown</td></tr>
      <tr><td><code>end</code></td>          <td>Клавиша End</td></tr>
      <tr><td><code>home</code></td>         <td>Клавиша Home</td></tr>
      <tr><td><code>insert</code></td>       <td>Клавиша Insert</td></tr>
      <tr><td><code>del</code></td>          <td>Клавиша Delete</td></tr>
      <tr><td><code>add</code></td>          <td>Клавиша +</td></tr>
      <tr><td><code>subtract</code></td>     <td>Клавиша - (минус, обычно с numpad)</td></tr>
      <tr><td><code>multiply</code></td>     <td>Клавиша *</td></tr>
      <tr><td><code>divide</code></td>       <td>Клавиша /</td></tr>
      <tr><td><code>left</code></td>         <td>Стрелка влево</td></tr>
      <tr><td><code>right</code></td>        <td>Стрелка вправо</td></tr>
      <tr><td><code>up</code></td>           <td>Стрелка вверх</td></tr>
      <tr><td><code>down</code></td>         <td>Стрелка вниз</td></tr>
      <tr><td><code>numpad0</code></td>      <td>Клавиша numpad 0</td></tr>
      <tr><td><code>numpad1</code></td>      <td>Клавиша numpad 1</td></tr>
      <tr><td><code>numpad2</code></td>      <td>Клавиша numpad 2</td></tr>
      <tr><td><code>numpad3</code></td>      <td>Клавиша numpad 3</td></tr>
      <tr><td><code>numpad4</code></td>      <td>Клавиша numpad 4</td></tr>
      <tr><td><code>numpad5</code></td>      <td>Клавиша numpad 5</td></tr>
      <tr><td><code>numpad6</code></td>      <td>Клавиша numpad 6</td></tr>
      <tr><td><code>numpad7</code></td>      <td>Клавиша numpad 7</td></tr>
      <tr><td><code>numpad8</code></td>      <td>Клавиша numpad 8</td></tr>
      <tr><td><code>numpad9</code></td>      <td>Клавиша numpad 9</td></tr>
      <tr><td><code>f1</code></td>           <td>Клавиша F1</td></tr>
      <tr><td><code>f2</code></td>           <td>Клавиша F2</td></tr>
      <tr><td><code>f3</code></td>           <td>Клавиша F3</td></tr>
      <tr><td><code>f4</code></td>           <td>Клавиша F4</td></tr>
      <tr><td><code>f5</code></td>           <td>Клавиша F5</td></tr>
      <tr><td><code>f6</code></td>           <td>Клавиша F6</td></tr>
      <tr><td><code>f7</code></td>           <td>Клавиша F7</td></tr>
      <tr><td><code>f8</code></td>           <td>Клавиша F8</td></tr>
      <tr><td><code>f9</code></td>           <td>Клавиша F9</td></tr>
      <tr><td><code>f10</code></td>          <td>Клавиша F10</td></tr>
      <tr><td><code>f11</code></td>          <td>Клавиша F11</td></tr>
      <tr><td><code>f12</code></td>          <td>Клавиша F12</td></tr>
      <tr><td><code>f13</code></td>          <td>Клавиша F13</td></tr>
      <tr><td><code>f14</code></td>          <td>Клавиша F14</td></tr>
      <tr><td><code>f15</code></td>          <td>Клавиша F15</td></tr>
      <tr><td><code>pause</code></td>        <td>Клавиша Pause</td></tr>
      <tr><td><code>dash</code></td>         <td>\deprecated Используйте вместо него <code>hyphen</code></td></tr>
      <tr><td><code>back-space</code></td>   <td>\deprecated Используйте вместо него <code>backspace</code></td></tr>
      <tr><td><code>back-slash</code></td>   <td>\deprecated Используйте вместо него <code>backslash</code></td></tr>
      <tr><td><code>semi-colon</code></td>   <td>\deprecated Используйте вместо него <code>semicolon</code></td></tr>
    </table>
  </details>

- Кнопки мыши (sf::Mouse::Button)

  Пример:
  ```yaml
  key: left #левая кнопка мыши
  #или
  key: middle #средняя кнопка мыши (колесико)
  ```

  <details>
    <summary>Полный список кнопок</summary>
    <table>
      <tr><td><code>left</code></td>        <td>Левая кнопка мыши</td></tr>
      <tr><td><code>right</code></td>       <td>Правая кнопка мыши</td></tr>
      <tr><td><code>middle</code></td>      <td>Средняя кнопка мыши (колесико)</td></tr>
      <tr><td><code>x-button1</code></td>   <td>Первая дополнительная кнопка мыши</td></tr>
      <tr><td><code>x-button2</code></td>   <td>Вторая дополнительная кнопка мыши</td></tr>
    </table>
  </details>