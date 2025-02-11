| Поле                | Описание                             | Тип данных        | Xml (атрибут)          | Compose (параметр) | IOS (параметр)  |
| ------------------- | ------------------------------------ | ----------------- | ---------------------- | ------------------ | --------------- |
| height              | Высота чипа                          | number            | android:minHeight      | height             | height          |
| paddingStart        | Внутренний отступ вначале            | number            | android:paddingStart   | startPadding       | leadingInset    |
| paddingEnd          | Внутренний отступ вконце             | number            | android:paddingEnd     | endPadding         | trailingInset   |
| contentStartPadding | Отступ от контента вначала до лейбла | number            | sd_textPaddingStart    | startContentMargin | spacing         |
| contentEndPadding   | Отступ от контента вконце до лейбла  | number            | sd_textPaddingEnd      | endContentMargin   | spacing         |
| contentStartSize    | Размер контента вначале              | number            | sd_drawableSize        | startContentSize   | iconImageSize   |
| contentEndSize      | Размер контента вконце               | number            | sd_drawableSize        | endContentSize     | buttonImageSize |
| shape               | Форма чипа                           | Токен формы       | sd_shapeAppearance     | shape              | cornerRadius    |
| labelStyle          | Стиль текста лейбла                  | Токен типографики | android:textAppearance | labelStyle         | titleTypography |
| backgroundColor     | Цвет фона чипа                       | Токен цвета       | android:backgroundTint | backgroundColor    | backgroundColor |
| labelColor          | Цвет текста лейбла                   | Токен цвета       | android:textColor      | labelColor         | titleColor      |
| contentStartColor   | Цвет контента вначале                | Токен цвета       | sd_drawableStartTint   | startContentColor  | imageTintColor  |
| contentEndColor     | Цвет контента вконце                 | Токен цвета       | sd_drawableEndTint     | endContentColor    | buttonTintColor |
| disableAlpha        | Альфа в состоянии disabled           | number            | sd_disabledAlpha       | disableAlpha       | disabledAlpha   |