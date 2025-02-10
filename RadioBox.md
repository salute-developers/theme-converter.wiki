| Поле                     | Описание                            | Тип данных        | Xml (атрибут)                | Compose (параметр)       | IOS (параметр)     |
| ------------------------ | ----------------------------------- | ----------------- | ---------------------------- | ------------------------ | ------------------ |
| togglePadding            | Внутренний отступ тоггла            | number            | sd_buttonPadding             | checkedPadding           | -                  |
| toggleShape              | Форма тоггла                        | Токен скругления  | -                            | -                        | -                  |
| toggleColor              | Цвет заливки тоггла                 | Токен цвета       | sd_buttonBoxColor            | checkedColor             | imageTintColor     |
| toggleBorderColor        | Цвет бордера тоггла                 | Токен цвета       | sd_buttonBorderColor         | idleColor / focusedColor | -                  |
| toggleBorderWidth        | Толщина бордера                     | number            | -                            | strokeWidth              | -                  |
| toggleCheckedBorderWidth | Толщина бордера в состоянии checked | number            | -                            | checkedStrokeWidth       | -                  |
| toggleWidth              | Ширина тоггла                       | number            | sd_buttonSize                | controlSize              | imageSize          |
| toggleHeight             | Высота тоггла                       | number            | sd_buttonSize                | controlSize              | imageSize          |
| toggleIcon               | Иконка тоггла в состоянии checked   | Ссылка на иконку  | -                            | -                        | -                  |
| toggleIconColor          | Цвет checked иконки тоггла          | Токен цвета       | sd_buttonMarkColor           | baseColor                | -                  |
| toggleIconWidth          | Ширина checked иконки тоггла        | number            | sd_buttonMarkSize            | innerDiameter            | -                  |
| toggleIconHeight         | Высота checked иконки тоггла        | number            | sd_buttonMarkSize            | innerDiameter            | -                  |
| textPadding              | Отступ между кнопкой и текстом      | number            | android:drawablePadding      | horizontalSpacing        | horizontalGap      |
| labelStyle               | Стиль текста лейбла                 | Токен типографики | android:textAppearance       | labelStyle               | titleTypography    |
| descriptionStyle         | Стиль текста описания               | Токен типографики | sd_descriptionTextAppearance | descriptionStyle         | subtitleTypography |
| descriptionPadding       | Отступ между лейблом и описанием    | number            | sd_descriptionPadding        | verticalSpacing          | verticalGap        |
| labelColor               | Цвет текста лейбла                  | Токен цвета       | android:textColor            | labelColor               | titleColor         |
| descriptionColor         | Цвет текста описания                | Токен цвета       | sd_descriptionTextColor      | descriptionColor         | subtitleColor      |