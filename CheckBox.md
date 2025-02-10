| Поле                          | Описание                                          | Тип данных        | Xml (атрибут)                | Compose (параметр)       | IOS (параметр)     |
| ----------------------------- | ------------------------------------------------- | ----------------- | ---------------------------- | ------------------------ | ------------------ |
| togglePadding                 | Внутренний отступ тоггла                          | number            | sd_buttonPadding             | innerCheckBoxPadding     | -                  |
| toggleShape                   | Форма тоггла                                      | Токен скругления  | -                            | controlRadius            | -                  |
| toggleColor                   | Цвет заливки тоггла                               | Токен цвета       | sd_buttonBoxColor            | checkedColor             | imageTintColor     |
| toggleBorderColor             | Цвет бордера тоггла                               | Токен цвета       | sd_buttonBorderColor         | idleColor / focusedColor | -                  |
| toggleBorderWidth             | Толщина бордера                                   | number            | -                            | strokeWidth              | -                  |
| toggleCheckedBorderWidth      | Толщина бордера в состоянии checked/indeterminate | number            | -                            | checkedStrokeWidth       | -                  |
| toggleWidth                   | Ширина тоггла                                     | number            | sd_buttonSize                | toggleWidth              | imageSize          |
| toggleHeight                  | Высота тоггла                                     | number            | sd_buttonSize                | toggleHeight             | imageSize          |
| toggleCheckedIcon             | Иконка тоггла в состоянии checked                 | Ссылка на иконку  | -                            | -                        | -                  |
| toggleCheckedIconColor        | Цвет checked иконки тоггла                        | Токен цвета       | sd_buttonMarkColor           | baseColor                | -                  |
| toggleCheckedIconWidth        | Ширина checked иконки тоггла                      | number            | -                            | -                        | -                  |
| toggleCheckedIconHeight       | Высота checked иконки тоггла                      | number            | -                            | -                        | -                  |
| toggleIndeterminateIcon       | Иконка тоггла в состоянии indeterminate           | Ссылка на иконку  | -                            | -                        | -                  |
| toggleIndeterminateIconColor  | Цвет indeterminate иконки тоггла                  | Токен цвета       | sd_buttonMarkColor           | baseColor                | -                  |
| toggleIndeterminateIconWidth  | Ширина indeterminate иконки тоггла                | number            | -                            | -                        | -                  |
| toggleIndeterminateIconHeight | Высота indeterminate иконки тоггла                | number            | -                            | -                        | -                  |
| textPadding                   | Отступ между кнопкой и текстом                    | number            | android:drawablePadding      | horizontalSpacing        | horizontalGap      |
| labelStyle                    | Стиль текста лейбла                               | Токен типографики | android:textAppearance       | labelStyle               | titleTypography    |
| descriptionStyle              | Стиль текста описания                             | Токен типографики | sd_descriptionTextAppearance | descriptionStyle         | subtitleTypography |
| descriptionPadding            | Отступ между лейблом и описанием                  | number            | sd_descriptionPadding        | verticalSpacing          | verticalGap        |
| labelColor                    | Цвет текста лейбла                                | Токен цвета       | android:textColor            | labelColor               | titleColor         |
| descriptionColor              | Цвет текста описания                              | Токен цвета       | sd_descriptionTextColor      | descriptionColor         | subtitleColor      |