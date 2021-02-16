## Návod ke zjednodušení vývojového procesu

abychom při vývoji nemuseli pokaždé změně v kódu mačkat F5, nastavíme skript, který to udělá za nás.

1. Stáhněte si tento soubor https://github.com/felippe-regazio/php-hot-reloader/blob/master/hotreloader.php do složky **`D:\Users\nguv03\Programs\xampp\htdocs\4IZ278-2020-2021-LS\www\`**. Otevřete ho v textovém editoru a připište na konec php tagu následující kód 
```php
$reloader = new HotReloader(); 
$reloader->init();
```
2. Ve Vaších php zdrojácích vložte následující kód před ukončovacím tagem `</body>` (odkaz na `hotreloader.php` soubor podle toho, kde se nachází)
```php
<?php require '../hotreloader.php'; ?>
``` 
3. Nezapomeňte tento kousek kódu odstranit před nahráváním na eso.vse.cz nebo vymažte obsah souboru `hotreloader.php` na serveru eso.vse.cz




