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
| textBeforeLeadingPadding | отступ спереди для TextBefore  | number                 | -                             | -                          | textBeforeLeadingPadding              |
| textBeforeTrailingPadding | отступ сзади для TextBefore  | number                 | -                             | -                          | textBeforeTrailingPadding              |
| textAfterLeadingPadding | отступ спереди для TextAfter  | number                 | -                             | -                          | textAfterLeadingPadding              |
| textAfterLeadingPadding | отступ сзади для TextAfter  | number                 | -                             | -                          | textAfterTrailingPadding              |
| iconActionSize | размер IconAction  | number                 | -                             | -                          | iconActionSize              |
| iconActionPadding | отступ слева от ContentRight до Content  | number                 | -                             | -                          | iconActionPadding              |
| cornerRadius | радиус скругления бэкграунда для текстового поля | number                 | -                             | -                          | cornerRadius 
| borderWidth | ширина линии границы бэкграунда для текстового поля | number                 | -                             | -                          | borderWidth               |
| lineWidth | высота линии под текстовым полем в Clear | number                 | -                             | -                          | lineWidth               |
| fieldHeight | высота контейнера Field | number                 | -                             | -                          | fieldHeight               |
| multipleValueHorizontalPadding | горизонтальный оступ между чипами | number                 | -                             | -                          | multipleValueHorizontalPadding               |
| textInputPaddings.top | В TextField отступ сверху от текстового ввода до верхней границы Content | number                 | -                             | -                          | textInputPaddings.top               |
| textInputPaddings.leading | В TextField отступ слева от текстового ввода до левой границы Content | number                 | -                             | -                          | textInputPaddings.leading               |
| textInputPaddings.trailing | В TextField отступ справа от текстового ввода до правой границы Content | number                 | -                             | -                          | textInputPaddings.trailing               |
| textInputPaddings.bottom | В TextField отступ снизу от текстового ввода до нижней границы Content | number                 | -                             | -                          | textInputPaddings.bottom               |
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
| valueColorReadOnly                              | цвет основного текста в состоянии readOnly     | InteractiveColor | sd_valueColor       | valueColorReadOnly                              |                |
| innerLabelColor                                 | цвет внутреннего лэйбла                        | InteractiveColor | sd_labelColor       | innerLabelColor                                 |                |
| outerLabelColor                                 | цвет внешнего лэйбла                           | InteractiveColor | sd_labelColor       | outerLabelColor                                 |                |
| outerLabelColorReadOnly                         | цвет внешнего лэйбла в состоянии readOnly      | InteractiveColor | sd_labelColor       | outerLabelColorReadOnly                         |                |
| captionColor                                    | цвет надписи (надпись снизу)                   | InteractiveColor | sd_captionColor     | captionColor                                    |                |
| captionColorReadOnly                            | цвет надписи в состоянии readOnly              | InteractiveColor | sd_captionColor     | captionColorReadOnly                            |                |
| startContentColor                               | цвет контента в начале                         | InteractiveColor | sd_iconTint         | startContentColor                               |                |
| endContentColor                                 | цвет контента в конце                          | InteractiveColor | sd_actionTint       | endContentColor                                 |                |
| optionalColor                                   | цвет optional текста                           | InteractiveColor | -                   | optionalColor                                   |                |
| counterColor                                    | цвет счетчика                                  | InteractiveColor | sd_counterColor     | counterColor                                    |                |
| placeholderColor                                | цвет плэйсхолдера                              | InteractiveColor | sd_placeholderColor | placeholderColor                                |                |
| placeholderColorReadOnly                        | цвет плэйсхолдера в состоянии readOnly         | InteractiveColor | sd_placeholderColor | placeholderColorReadOnly                        |                |
| backgroundColor (для clear отсутствует)         | цвет фона текстового поля                      | InteractiveColor | sd_boxTint          | backgroundColor (для clear отсутствует)         |                |
| backgroundColorReadOnly (для clear отсутствует) | цвет фона текстового поля в состоянии readOnly | InteractiveColor | sd_boxTint          | backgroundColorReadOnly (для clear отсутствует) |                |
| indicatorColor                                  | цвет required индикатора                       | InteractiveColor | -                   | indicatorColor                                  |                |
| cursorColor                                     | цвет курсора                                   | InteractiveColor | -                   | cursorColor                                     |                |
| dividerColor (только для clear)                 | цвет разделителя (только для clear)            | InteractiveColor | -                   | dividerColor (только для clear)                 |                |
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
