

| Поле           | Описание                      | Тип данных         | Xml (атрибут)          | Compose (параметр) | IOS (параметр)       |
|----------------|-------------------------------|--------------------|------------------------|--------------------|----------------------|
|shape|форма кнопки|токен скругления|sd_shapeAppearance|shape|shapeStyle|
|labelStyle|стиль основного текста|токен типографики|android:textAppearance|labelStyle|titleTypography|
|valueStyle|стиль дополнительного текста|токен типографики|android:textAppearance|valueStyle|subtitleTypography|
|minHeight|высота кнопки|number|android:minHeight|height|height|
|paddingStart|отступ от начала до контента|number|android:paddingStart|paddings|paddings|
|paddingEnd|отступ от контента до конца|number|paddingEnd|paddings|paddings|
|minWidth|минимальная ширина кнопки|number|android:minWidth|minWidth|-|
|iconSize|размер иконки|number|sd_iconSize|iconSize|iconSize|
|spinnerSize|размер индикатора загрузки|number|sd_spinnerSize|spinnerSize|spinnerSize|
|iconMargin|отступ от иконки до текста|number|sd_iconPadding|iconMargin|conHorizontalGap      |
|valueMargin|отступ от label до value|number|sd_valuePadding|valueMargin|titleHorizontalGap    |
|counterMargin|отступ от label до counter|number|sd_counterPadding|valueMargin|counterHorizontalGap|
|contentColor|Цвет контента (label + value + icon + spinner). Позволяет задать цвет одним параметром. Для удобства.|InteractiveColor|-|contentColor|-|
|backgroundColor |Цвет фона кнопки|InteractiveColor|backgroundTint|backgroundColor|backgroundColor|
|labelColor|Цвет основного текста|InteractiveColor|android:textColor|labelColor|titleColor|
|valueColor|Цвет дополнительного текста|InteractiveColor|sd_valueTextColor|valueColor| subtitleColor|
|iconColor|Цвет иконки|InteractiveColor|sd_iconTint|iconColor| iconColor|
|counterStyle|стиль counter|ссылка на стиль|sd_counterStyl|counterStyle|counterAppearance|