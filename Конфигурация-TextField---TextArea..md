### Структура size вариации

| Поле                       | Описание                                                                 | Тип данных        | XML (атрибут)                 | Compose (параметр)         | iOS (параметр) |
| -------------------------- | ------------------------------------------------------------------------ | ----------------- | ----------------------------- | -------------------------- | -------------- |
| shape                      | форма текстового поля                                                    | токен скругления  | sd_shapeAppearance            | shape                      | -               |
| chipGroupStyle             | стиль чип-группы                                                         | ссылка на стиль   | sd_chipGroupStyleOverlay      | chipGroupStyle             | -               |
| chipStyle                  | стиль чипа                                                               | ссылка на стиль   | sd_chipGroupStyleOverlay      | chipStyle                  | Можно передать ChipData.ChipAppearance               |
| boxPaddingStart            | отступ в начале текстового поля                                          | number            | sd_boxPaddingStart            | boxPaddingStart            |  fieldHorizontalPadding              |
| boxPaddingEnd              | отступ в конце текстового поля                                           | number            | sd_boxPaddingEnd              | boxPaddingEnd              | fieldHorizontalPadding               |
| boxPaddingTopInnerLabel    | отступ текстового поля сверху, когда есть внутренний лэйбл               | number            | sd_boxPaddingTop              | boxPaddingTopInnerLabel    | -               |
| boxPaddingBottomInnerLabel | отступ текстового поля снизу, когда есть внутренний лэйбл                | number            | sd_boxPaddingBottom           | boxPaddingBottomInnerLabel | -               |
| boxPaddingTopOuterLabel    | отступ текстового поля сверху, когда есть наружный лэйбл                 | number            | sd_boxPaddingTop              | boxPaddingTopOuterLabel    | -               |
| boxPaddingBottomOuterLabel | отступ текстового поля снизу, когда есть наружный лэйбл                  | number            | sd_boxPaddingBottom           | boxPaddingBottomOuterLabel | -               |
| innerLabelPadding          | отступ внутреннего лэйбла снизу                                          | number            | sd_labelPadding               | innerLabelPadding          | titleInnerPadding            |
| outerLabelPadding          | отступ наружного лэйбла снизу                                            | number            | sd_labelPadding               | outerLabelPadding          | titleBottomPadding |
| optionalPadding            | отступ optional текста от лэйбла                                         | number            | -                             | optionalPadding            | -               |
| innerHelperTextPadding     | отступ сверху от внутреннего вспомогательного текста (caption / counter) | number            | sd_helperTextPadding          | helperTextPaddingInner     | captionTopPadding |
| outerHelperTextPadding     | отступ сверху от внешнего вспомогательного текста (caption / counter)    | number            | sd_helperTextPadding          | helperTextPaddingOuter     | captionTopPadding               |
| startContentEndPadding     | отступ за иконкой в начале                                               | number            | sd_iconPadding                | startContentEndPadding     | -               |
| endContentStartPadding     | отступ перед иконкой в конце                                             | number            | sd_actionPadding              | endContentStartPadding     | iconPadding |
| chipsPadding               | отступ от чипов до края текстового поля                                  | number            | sd_chipsPadding               | chipsPadding               | chipContainerHorizontalPadding              |
| boxMinHeight               | минимальная высота текстового поля                                       | number            | sd_boxMinHeight               | boxMinHeight               | -               |
| alignmentLineHeight        | высота первой строки контента                                            | number            | sd_alignmentLineHeight        | alignmentLineHeight        | -               |
| iconSize                   | размер иконки                                                            | number            | sd_iconSize,<br>sd_actionSize | iconSize                   |  iconSize              |
| innerLabelStyle            | стиль внутреннего лэйбла                                                 | токен типографики | sd_labelAppearance            | innerLabelStyle            |  innerTitleTypography              |
| outerLabelStyle            | стиль внешнего лэйбла                                                    | токен типографики | sd_labelAppearance            | outerLabelStyle            |  titleTypography              |
| innerOptionalStyle         | стиль внутренего optional текста                                         | токен типографики | -                             | innerOptionalStyle         | innerTitleTypography               |
| outerOptionalStyle         | стиль внешнего optional текста                                           | токен типографики | -                             | outerOptionalStyle         | titleTypography               |
| valueStyle                 | стиль основного поля                                                     | токен типографики | sd_valueAppearance            | valueStyle                 | textTypography               |
| captionStyle               | стиль надписи                                                            | токен типографики | sd_captionAppearance          | captionStyle               | captionTypography               |
| counterStyle               | стиль счетчика                                                           | токен типографики | sd_counterAppearance          | counterStyle               | counterTypography               |
| placeholderStyle           | стиль плэйсхолдера                                                       | токен типографики | sd_placeholderAppearance      | placeholderStyle           | textTypography               |
| indicator                  | Indicator                                                                | -                 | -                             | -                          | -              |

### Параметры размера в iOS

| Поле                           | Описание                                                       | iOS (параметр)                   |
| ------------------------------ | ------------------------------------------------------------- | -------------------------------- |
| textBeforeLeadingPadding       | Отступ спереди для текста перед элементом                    | textBeforeLeadingPadding        |
| textBeforeTrailingPadding      | Отступ сзади для текста перед элементом                      | textBeforeTrailingPadding       |
| textAfterLeadingPadding        | Отступ спереди для текста после элемента                     | textAfterLeadingPadding         |
| textAfterTrailingPadding       | Отступ сзади для текста после элемента                       | textAfterTrailingPadding        |
| iconActionSize                 | Размер иконки действия                                        | iconActionSize                  |
| iconActionPadding              | Отступ слева от ContentRight до Content                      | iconActionPadding               |
| cornerRadius                   | Радиус скругления бэкграунда для текстового поля             | cornerRadius                    |
| borderWidth                    | Ширина линии границы бэкграунда для текстового поля          | borderWidth                     |
| lineWidth                      | Высота линии под текстовым полем в Clear                     | lineWidth                       |
| fieldHeight                    | Высота контейнера для поля                                    | fieldHeight                     |
| multipleValueHorizontalPadding | Горизонтальный отступ между чипами                           | multipleValueHorizontalPadding  |
| textInputPaddings.top          | Отступ сверху от текстового ввода до верхней границы Content | textInputPaddings.top           |
| textInputPaddings.leading      | Отступ слева от текстового ввода до левой границы Content    | textInputPaddings.leading       |
| textInputPaddings.trailing     | Отступ справа от текстового ввода до правой границы Content  | textInputPaddings.trailing      |
| textInputPaddings.bottom       | Отступ снизу от текстового ввода до нижней границы Content   | textInputPaddings.bottom        |



### Структура Indicator

| Поле       | Описание                                        | Тип данных        | XML (атрибут) | Compose (параметр) | iOS (параметр) |
| ---------- | ----------------------------------------------- | ----------------- | ------------- | ------------------ | -------------- |
| labelStart | Настройки индикатора в начале label             | IndicatorSettings | -             | -                  | -              |
| labelEnd   | Настройки индикатора в конце label              | IndicatorSettings | -             | -                  | -              |
| fieldStart | Настройки индикатора у текстового поля в начале | IndicatorSettings | -             | -                  | -              |
| fieldEnd   | Настройки индикатора у текстового поля в конце  | IndicatorSettings | -             | -                  | -              |
### Структура IndicatorSettings

| Поле              | Описание                         | Тип данных | XML (атрибут)       | Compose (параметр)                                                                                                       | iOS (параметр) |
| ----------------- | -------------------------------- | ---------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------- |
| size              | Размер индикатора                | number     | sd_indicatorSize    | labelIndicatorSize,<br>fieldIndicatorSize                                                                                |                |
| horizontalPadding | Горизонтальный отступ индикатора | number     | sd_indicatorOffsetX | startLabelHorizontalPadding, <br>endLabelHorizontalPadding,<br>startFieldHorizontalPadding,<br>endFieldHorizontalPadding |                |
| verticalPadding   | Вертикальный отступ индикатора   | number     | sd_indicatorOffsetY | startLabelVerticalPadding, <br>endLabelVerticalPadding,<br>startFieldVerticalPadding,<br>endFieldVerticalPadding         |                |
### Структура color вариации

| Поле                                            | Описание                                       | Тип данных       | XML (атрибут)       | Compose (параметр)                              | iOS (параметр) |
| ----------------------------------------------- | ---------------------------------------------- | ---------------- | ------------------- | ----------------------------------------------- | -------------- |
| valueColor                                      | цвет основного текста                          | InteractiveColor | sd_valueColor       | valueColor                                      |  textColor              |
| valueColorReadOnly                              | цвет основного текста в состоянии readOnly     | InteractiveColor | sd_valueColor       | valueColorReadOnly                              | –               |
| innerLabelColor                                 | цвет внутреннего лэйбла                        | InteractiveColor | sd_labelColor       | innerLabelColor                                 | titleColor               |
| outerLabelColor                                 | цвет внешнего лэйбла                           | InteractiveColor | sd_labelColor       | outerLabelColor                                 | titleColor               |
| outerLabelColorReadOnly                         | цвет внешнего лэйбла в состоянии readOnly      | InteractiveColor | sd_labelColor       | outerLabelColorReadOnly                         | –               |
| captionColor                                    | цвет надписи (надпись снизу)                   | InteractiveColor | sd_captionColor     | captionColor                                    | captionColorDefault               |
| captionColorReadOnly                            | цвет надписи в состоянии readOnly              | InteractiveColor | sd_captionColor     | captionColorReadOnly                            | –               |
| startContentColor                               | цвет контента в начале                         | InteractiveColor | sd_iconTint         | startContentColor                               | –               |
| endContentColor                                 | цвет контента в конце                          | InteractiveColor | sd_actionTint       | endContentColor                                 | –               |
| optionalColor                                   | цвет optional текста                           | InteractiveColor | -                   | optionalColor                                   | optionalTitleColor               |
| counterColor                                    | цвет счетчика                                  | InteractiveColor | sd_counterColor     | counterColor                                    | counterColorDefault               |
| placeholderColor                                | цвет плэйсхолдера                              | InteractiveColor | sd_placeholderColor | placeholderColor                                | textTypography               |
| placeholderColorReadOnly                        | цвет плэйсхолдера в состоянии readOnly         | InteractiveColor | sd_placeholderColor | placeholderColorReadOnly                        | –               |
| backgroundColor (для clear отсутствует)         | цвет фона текстового поля                      | InteractiveColor | sd_boxTint          | backgroundColor (для clear отсутствует)         |  backgroundColorDefault              |
| backgroundColorReadOnly (для clear отсутствует) | цвет фона текстового поля в состоянии readOnly | InteractiveColor | sd_boxTint          | backgroundColorReadOnly (для clear отсутствует) | –               |
| indicatorColor                                  | цвет required индикатора                       | InteractiveColor | -                   | indicatorColor                                  | requiredIndicatorColor               |
| cursorColor                                     | цвет курсора                                   | InteractiveColor | -                   | cursorColor                                     | cursorColor               |
| dividerColor (только для clear)                 | цвет разделителя (только для clear)            | InteractiveColor | -                   | dividerColor (только для clear)                 | lineColor               |

### Параметры iOS для цвета

| Поле                     | Описание                                     | iOS (параметр)             |
| ------------------------ | -------------------------------------------- | -------------------------- |
| textColorError          | Цвет текста для состояния ошибки             | textColorError            |
| textColorWarning        | Цвет текста для состояния предупреждения     | textColorWarning          |
| textColorSuccess        | Цвет текста для состояния успеха             | textColorSuccess          |
| disabledAlpha           | Уровень прозрачности для состояния disabled  | disabledAlpha             |
| focusedBackgroundColor  | Цвет фона для состояния фокуса               | focusedBackgroundColor    |
| focusedLineColor        | Цвет линии для состояния фокуса              | focusedLineColor          |
| focusedLineColorError   | Цвет линии для состояния ошибки при фокусе   | focusedLineColorError     |
| focusedLineColorWarning | Цвет линии для состояния предупреждения при фокусе | focusedLineColorWarning   |
| focusedLineColorSuccess | Цвет линии для состояния успеха при фокусе   | focusedLineColorSuccess   |
| borderColorError        | Цвет границы для состояния ошибки            | borderColorError          |
| borderColorWarning      | Цвет границы для состояния предупреждения    | borderColorWarning        |
| borderColorSuccess      | Цвет границы для состояния успеха            | borderColorSuccess        |
| backgroundColorError    | Цвет фона для состояния ошибки               | backgroundColorError      |
| backgroundColorWarning  | Цвет фона для состояния предупреждения       | backgroundColorWarning    |
| backgroundColorSuccess  | Цвет фона для состояния успеха               | backgroundColorSuccess    |
| captionColorError       | Цвет подписи для состояния ошибки            | captionColorError         |
| captionColorWarning     | Цвет подписи для состояния предупреждения    | captionColorWarning       |
| captionColorSuccess     | Цвет подписи для состояния успеха            | captionColorSuccess       |
| placeholderColorDefault | Цвет текста плейсхолдера по умолчанию        | placeholderColorDefault   |
| placeholderColorError   | Цвет текста плейсхолдера для состояния ошибки| placeholderColorError     |
| placeholderColorWarning | Цвет текста плейсхолдера для состояния предупреждения | placeholderColorWarning   |
| placeholderColorSuccess | Цвет текста плейсхолдера для состояния успеха| placeholderColorSuccess   |
| textBeforeColor         | Цвет текста перед элементом                  | textBeforeColor           |
| textAfterColor          | Цвет текста после элемента                   | textAfterColor            |

### Индикатор в iOS

Поведение определяется переопределением функций
```
    func indicatorPadding(labelPlacement: TextFieldLabelPlacement, requiredPlacement: TextFieldRequiredPlacement, layout: TextFieldLayout) -> CGFloat // горизонтальный отступ
    func indicatorYOffset(labelPlacement: TextFieldLabelPlacement, requiredPlacement: TextFieldRequiredPlacement, layout: TextFieldLayout) -> CGFloat // вертикальный отступ
```

В реализации перечисляются отступы для комбинации состояний `TextFieldLabelPlacement`, `TextFieldRequiredPlacement`, `TextFieldLayout` для каждого размера.


### Структура Invariant


| Поле          | Описание                                                      | Тип данных | XML (атрибут)      | Compose (параметр) | iOS (параметр) |
| ------------- | ------------------------------------------------------------- | ---------- | ------------------ | ------------------ | -------------- |
| singleLine    | однострочный (text field) или многострочный (text area) режим | Boolean    | android:singleLine | singleLine         |                |
| disabledAlpha | альфа в состоянии disabled                                    | number     | sd_disabledAlpha   | disabledAlpha      |                |
| scrollBar (только для text area)     | Настройки скроллбара                                          | ScrollBar  | -                  | scrollBar          |                |
### Структура ScrollBar

| Поле               | Описание                     | Тип данных       | XML (атрибут)             | Compose (параметр) | iOS (параметр) |
| ------------------ | ---------------------------- | ---------------- | ------------------------- | ------------------ | -------------- |
| indicatorThickness | толщина индикатора прокрутки | number           | sd_scrollBarThickness     | indicatorThickness |                |
| indicatorColor     | цвет индикатора прокрутки    | InteractiveColor | sd_scrollBarTrackColor    | indicatorColor     |                |
| backgroundColor    | цвет фона полосы прокрутки   | InteractiveColor | sd_scrollBarThumbColor    | backgroundColor    |                |
| paddingTop         | отступ сверху                | number           | sd_scrollBarPaddingTop    | padding.top        |                |
| paddingBottom      | отступ снизу                 | number           | sd_scrollBarPaddingBottom | padding.bottom     |                |
| paddingStart       | отступ в начале              | number           | sd_scrollBarPaddingStart  | padding.start      |                |
| paddingEnd         | отступ в конце               | number           | sd_scrollBarPaddingEnd    | padding.end        |                |
