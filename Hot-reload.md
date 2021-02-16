## Návod ke zjednodušení vývojového procesu

abychom při vývoji nemuseli pokaždé změně v kódu mačkat F5, nastavíme skript, který to udělá za nás.

1. Stáhněte si tento soubor https://github.com/felippe-regazio/php-hot-reloader/blob/master/hotreloader.php do složky **`D:\Users\nguv03\Programs\xampp\htdocs\4IZ278-2020-2021-LS\www\`**. Otevřete ho v textovém editoru a připište na konec php tagu následující kód 
```php
$reloader = new HotReloader(); 
$reloader->init();
```
2. Ve Vaších php zdrojácích vložte tento kód před končícím tagem `</body>` (podle toho, kde se nachází daný HotReloader skript)
```php
?php 
    require '../hotreloader.php'; 
    $reloader = new HotReloader();
    $reloader->init();
?>
``` 
3. Nezapomeňte tento kousek kódu odstranit před nahráváním na Git a eso.vse.cz



