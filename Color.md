## Purpose

The Color field allows users to select a color through the [Iris](http://automattic.github.io/Iris/) color picker.

![color-field](images/color-field.png)

## Settings

There are no additional settings for the Color field.

## Usage

Both `get_value` and `the_value` functions will return a hexadecimal color code.

```php
<p style="color: <?php the_value( 'message_color' ) ?>">This is a colorful message.</p>
```

