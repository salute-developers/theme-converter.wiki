### Структура size вариации: 

|     Поле     |           Описание           |    Тип данных     |     XML (аттрибут)     | Compose (параметр) |   iOS (параметр)    |   Web (параметр)   |
| :----------: | :--------------------------: | :---------------: | :--------------------: | :----------------: | :-----------------: | :----------------: |
|    shape     |         форма кнопки         | токен скругления  |   sd_shapeAppearance   |       shape        |    cornerRadius     | buttonRadius |
|  labelStyle  |    стиль основного текста    | токен типографики | android:textAppearance |     labelStyle     |  titleTypography    | buttonFontFamily, buttonFontSize, buttonFontStyle, buttonFontWeight, buttonLetterSpacing, buttonLineHeight |
|  valueStyle  | стиль дополнительного текста | токен типографики |           -            |     valueStyle     | subtitleTypography  | -  |
|    height    |        высота кнопки         |      number       |   android:minHeight    |       height       |       height        | buttonHeight |
| paddingStart | отступ от начала до контента |      number       |  android:paddingStart  |      paddings      |      paddings       | buttonPadding |
|  paddingEnd  | отступ от контента до конца  |      number       |       paddingEnd       |      paddings      |      paddings       | buttonPadding |
|   minWidth   |  минимальная ширина кнопки   |      number       |    android:minWidth    |      minWidth      |         -           | buttonWidth |
|   iconSize   |        размер иконки         |      number       |      sd_iconSize       |      iconSize      |      iconSize       | - |
| spinnerSize  |  размер индикатора загрузки  |      number       |     sd_spinnerSize     |    spinnerSize     |    spinnerSize      | buttonSpinnerSize |
|  iconMargin  |  отступ от иконки до текста  |      number       |     sd_iconPadding     |     iconMargin     | iconHorizontalGap   | buttonLeftContentMargin, buttonRightContentMargin |
| valueMargin  |   отступ от label до value   |      number       |    sd_valuePadding     |    valueMargin     | titleHorizontalGap  | buttonValueMargin |

### Структура color вариации 

| Поле            | Описание                                                                                              | Тип Данных       | XML (аттрибут)    | Compose         | iOS             | Web (параметр)        |
|-----------------|-------------------------------------------------------------------------------------------------------|------------------|-------------------|-----------------|-----------------|-----------------------|
| contentColor    | Цвет контента (label + value + icon + spinner). Позволяет задать цвет одним параметром. Для удобства. | InteractiveColor | -                 | contentColor    | -               | -                     |
| backgroundColor | Цвет фона кнопки                                                                                      | InteractiveColor | backgroundTint    | backgroundColor | backgroundColor | buttonBackgroundColor |
| labelColor      | Цвет основного текста                                                                                 | InteractiveColor | android:textColor | labelColor      | titleColor      | buttonColor           |
| valueColor      | Цвет дополнительного текста                                                                           | InteractiveColor | sd_valueTextColor | valueColor      | subtitleColor   | buttonValueColor      |
| iconColor       | Цвет иконки                                                                                           | InteractiveColor | sd_iconTint       | iconColor       | iconColor       | -                     |
| spinnerColor    | Цвет индикатора загрузки                                                                              | InteractiveColor | sd_spinnerTint    | spinnerColor    | spinnerColor    | buttonSpinnerColor    |

### Структура InteractiveColor

| Поле    | Описание                 | Тип данных  |
| ------- | ------------------------ | ----------- |
| default | Цвет по-умолчанию        | токен цвета |
| focused | Цвет для состояния focus | токен цвета |
| pressed | Цвет для состояния press | токен цвета |
| hovered | Цвет для состояния hover | токен цвета |
