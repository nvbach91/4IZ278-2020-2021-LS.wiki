## Návod ke zjednodušení vývojového procesu

abychom nemuseli pokaždé změně v kódu mačkat F5, nastavíme skript, který to udělá za nás.

1. Stáhněte si tento soubor https://github.com/felippe-regazio/php-hot-reloader/blob/master/hotreloader.php do složky **`D:\Users\nguv03\Programs\xampp\htdocs`**. Otevřete ho v textovém editoru a připište na konec php tagu následující kód 
```php
$reloader = new HotReloader(); 
$reloader->init();
```
2. Ve Vaších php zdrojácích vložte tento kód před končícím tagem `</body>` (podle toho, kde se nachází daný skript)
```php
<?php require "../hotreloader.php"; ?>
``` 


