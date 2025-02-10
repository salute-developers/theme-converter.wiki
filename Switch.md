| Поле                   | Описание                              | Тип данных        | Xml (атрибут)                | Compose (параметр)                      | IOS (параметр)     |
| ---------------------- | ------------------------------------- | ----------------- | ---------------------------- | --------------------------------------- | ------------------ |
| toggleTrackShape       | Форма неподвижной части тоггла        | Токен скругления  | -                            | -                                       | -                  |
| toggleTrackColor       | Цвет фона неподвижной части тоггла    | Токен цвета       | sd_buttonTrackColor          | activeTrackColor/<br>inactiveTrackColor | tintColor          |
| toggleTrackBorderColor | Цвет бордера неподвижной части тоггла | Токен цвета       | -                            | -                                       | -                  |
| toggleTrackWidth       | Ширина неподвижной части тоггла       | number            | sd_switchWidth               | toggleWidth                             | width              |
| toggleTrackHeight      | Высота неподвижной части тоггла       | number            | sd_switchHeight              | toggleHeight                            |                    |
| toggleThumbShape       | Форма подвижной части тоггла          | Токен скругления  | -                            | -                                       | -                  |
| toggleThumbColor       | Цвет подвичной части тоггла           | Токен цвета       | sd_buttonThumbColor          | thumbColor                              | -                  |
| toggleThumbWidth       | Ширина подвижной части тоггла         | number            | -                            | thumbDiameter                           | -                  |
| toggleThumbHeight      | Высота подвижной части тоггла         | number            | -                            | thumbDiameter                           | -                  |
| togglePadding          | Отступ между кнопкой и текстом        | number            | android:drawablePadding      | horizontalSpacing                       | -                  |
| labelStyle             | Стиль текста лейбла                   | Токен типографики | android:textAppearance       | labelStyle                              | titleTypography    |
| descriptionStyle       | Стиль текста описания                 | Токен типографики | sd_descriptionTextAppearance | descriptionStyle                        | subtitleTypography |
| descriptionPadding     | Отступ между лейблом и описанием      | number            | sd_descriptionPadding        | verticalSpacing                         | verticalGap        |
| labelColor             | Цвет текста лейбла                    | Токен цвета       | android:textColor            | labelColor                              | titleColor         |
| descriptionColor       | Цвет текста описания                  | Токен цвета       | sd_descriptionTextColor      | descriptionColor                        | subtitleColor      |