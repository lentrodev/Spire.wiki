## Using keyboard markup builders

Framework has built-in inline and reply keyboard builders for creating markups.

Currently, there is `InlineKeyboardMarkupBuilder` and `ReplyKeyboardMarkupBuilder`.

### Example

```csharp

InlineKeyboardMarkupBuilder inlineKeyboardMarkupBuilder = InlineKeyboardMarkupBuilder.New;

InlineKeyboardMarkupBuilder.WithRow(
    rowBuilder =>
        {
            rowBuilder.WithCallbackDataButton("Click Me!!!", "click_me_button")
        });

InlineKeyboardMarkup inlineKeyboardMarkup = inlineKeyboardMarkupBuilder.Build();

```

Here, `inlineKeyboardMarkup` will have one row, and one button called `Click Me!!!` with `click_me_button` callback data.

Both `InlineKeyboardMarkupBuilder` and `ReplyKeyboardMarkupBuilder` row builders implements static methods, which are contained in `InlineKeyboardButton` and `ReplyKeyboardButton` classes.

For example, 

This is default button creation:

```csharp

InlineKeyboardButton button = InlineKeyboardButton.WithCallbackData("Click Me!!!", "click_me_button");

```

So, `InlineKeyboardButton.WithCallbackData(...)` became `rowBuilder.WithCallbackDataButton(...)`. 

All other methods are alsoo implemented in this way. **Method** -> **Method**Button.

