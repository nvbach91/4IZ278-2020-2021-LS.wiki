# Cvičení 06 - To a great mind, nothing is little

## Povinná četba (na doma)
- https://github.com/4iz278/cviceni/tree/master/05-sql
- https://github.com/4iz278/cviceni/tree/master/06-databaze
- https://github.com/4iz278/cviceni/tree/master/07-session-cookies (1-5)

## Náplň cvičení
- Připojení k databázi v PHP pomocí **`PDO`** a abstrakce OOP
- Posílání SQL příkazů do databáze pomocí `PDO prepared statement`
- Zpracování výsledků z databáze
- Návrh databáze pro e-shop
- SQL dotazy pro e-shop

## Obrázek ze cvičení
![conceptual model](https://user-images.githubusercontent.com/20724910/54817986-831d8280-4c98-11e9-9daa-fbe02e0d906a.png)

## PDO - PHP Data Objects
- PHP extension
- Konzistentní API pro práci s databází
- Funguje s různými databázemi, MySQL, PostgreSQL, MS SQL, Oracle, ...
- OOP přístup
- Bezpečné & odolné vůči SQL injection díky prepared statement
- Prepared statement - předkompilované instrukce, custom šablony s parametry
- Obsahuje pomocné funkcionality pro usnadnění práce s databází
- Přepoužitelnost
- Snadné zacházení s chybami

## Bodovaná samostatná práce na cvičení
- Vytvořte domovskou stránku pro e-shop, kde budou zobrazeny seznam kategorií, produkty a slider pro akční produkty podle dat v databázi.

## Návod
- V phpMyAdmin nastavte svou databázi tak, aby měla vždy charset `utf8mb4` a collation `utf8mb4_unicode_ci` pro zajištění správného zobrazení dat.
- Stáhněte si Bootstrap HTML šablonu pro e-shop https://github.com/BlackrockDigital/startbootstrap-shop-homepage
- Z ní vystřihněte části produkty, kategorie, slider a umístěte je do samostatných souborů, např. ProductDisplay.php, CategoryDisplay.php, SlideDisplay.php.
- ====================
- V části produkty zparametrizujte název, cenu a obrázek, tj. nahraďte příslušné placeholdery s PHP bloky kódu.
- Vytvořte pole obsahující alespoň 7 produktů. Každý produkt obsahuje zmíněné 4 údaje `id`, `name`, `price`, `img`.
- Naimplementujte HTML komponentu pro zobrazení produktů, tj. pomocí cyklu vypište všechny produkty do HTML šablony.
```php
/**
 * File: ProductDisplay.php
 * + Requires File: ProductsDB.php
 */
<?php require __DIR__ . '/../db/ProductsDB.php'; ?>
<?php

// $products = [
//   ['name' => 'Tommy Atkins', 'price' => 49.9, 'img' => 'https://www.mango.org/wp-content/uploads/2017/11/kent-variety.jpg'],
//   ['name' => 'Ataulfo', 'price' => 60.9, 'img' => 'http://elbefruit.eu/wp-content/uploads/2018/07/tommy-variety-1.jpg'],
//   ['name' => 'Kent', 'price' => 47.9, 'img' => 'https://media.mercola.com/assets/images/foodfacts/mango-nutrition-facts.jpg'],
//   ['name' => 'Haden', 'price' => 51.9, 'img' => 'https://images-na.ssl-images-amazon.com/images/I/21jivLJsAeL.jpg'],
//   ['name' => 'Keitt', 'price' => 39.9, 'img' => 'http://betterhomegardening.com/wp-content/uploads/2015/05/pakistan-Ataulfo-mango.jpg'],
//   ['name' => 'Francine', 'price' => 59.9, 'img' => 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStvS-QHWIlsLILy-fIIGXcxlb2jUIrXNDjKXs4eLbSJt4gJKLu'],
// ];

// INSERT INTO `products` (`name`, `price`, `img`) VALUES
// ('Tommy Atkins', '40', 'https://www.mango.org/wp-content/uploads/2017/11/kent-variety.jpg'),
// ('Ataulfo', '61', 'http://elbefruit.eu/wp-content/uploads/2018/07/tommy-variety-1.jpg'),
// ('Kent', '48', 'https://media.mercola.com/assets/images/foodfacts/mango-nutrition-facts.jpg'),
// ('Haden', '52', 'https://images-na.ssl-images-amazon.com/images/I/21jivLJsAeL.jpg'),
// ('Keitt', '40', 'http://betterhomegardening.com/wp-content/uploads/2015/05/pakistan-Ataulfo-mango.jpg'),
// ('Francine', '60', 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStvS-QHWIlsLILy-fIIGXcxlb2jUIrXNDjKXs4eLbSJt4gJKLu');

$productsDB = new ProductsDB();
// custom metoda fetchAll pošle SQL dotaz do databáze a vrátí všechny produkty z databáze
$products = $productsDB->fetchAll();

?>

<div class="row">
  <?php foreach($products as $product): ?>
  <div class="col-lg-4 col-md-6 mb-4">
    <div class="card h-100 product">
      <a href="#"><img class="card-img-top product-image" src="<?php echo $product['img']; ?>" alt="mango-product-image"></a>
      <div class="card-body">
        <h4 class="card-title"><a href="#"><?php echo $product['name']; ?></a></h4>
        <h5><?php echo number_format($product['price'], 2), ' ', GLOBAL_CURRENCY; ?></h5>
        <p class="card-text">...</p>
      </div>
      <div class="card-footer">
        <small class="text-muted">&#9733; &#9733; &#9733; &#9733; &#9734;</small>
      </div>
    </div>
  </div>
  <?php endforeach; ?>
</div>
```
- Tuto komponentu zapíchněte zpátky do hlavní HTML stránky pomocí `require`.
- Otevřete hlavní stránku a ověřte, že komponenta funguje správně.
- Nyní v rámci této komponenty budeme dotazovat na data produktů z databáze.
- Vytvořte tabulku `products` a do ní naimportujte všech 7 vytvořených produktů v kódu. U každého produktu evidujte 4 informace, tj. bude mít 4 sloupce:
  - ID - `id` (primární klíč),
  - Název - `name`,
  - Cena - `price`,
  - Obrázek - `img` (v podobě krátkých URL odkazujících na nějaký obrázek na internetu).
- Vyzkoušejte SQL dotaz `SELECT * FROM products;` v phpMyAdmin.
- Naimplementujte třídu `ProductsDB` pro práci s touto tabulkou:
  - V konstruktoru vytvořte novou instanci PDO pro připojení k databázi.
  - Naimplementujte vlastní metodu `fetchAll()` pro načtení všech produktů, která pošle zmíněný SQL dotaz do databáze a vrátí pole všech produktů z tabulky.
```php
SELECT * FROM products
```
- Zavolejte tuto metodu a a výsledek volání uložte do pole produktů ve vaší komponentě.
- ====================
- Tento postup zopakujte pro zbylé dvě komponenty (kategorie a slidy)
  - Tabulka `categories` bude mít sloupce `id`, `number`, `name`.
  - Tabulka `slides` bude mít sloupce `id`, `img`, `title`.
- Ukázkové řešení: https://eso.vse.cz/~nguv03/cv06/
- 1 bod dostanete až po 
  - nahrání programu na GitHub přes PullRequest včetně odkazu https://eso.vse.cz/~xname/cv06/
  - jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2020-2021-LS/wiki/Postup-pro-odevzd%C3%A1n%C3%AD-prac%C3%AD-p%C5%99es-Pull-Request)


![img](https://scontent-prg1-1.xx.fbcdn.net/v/t1.0-9/55489178_1921591007944943_2708830191345467392_n.png?_nc_cat=102&_nc_eui2=AeFyBhcEkqZzV5p_hakVhb-5EwO19X3RQJim1nPnlYCbYhaq2syLN9WbA13q9LHM540VgvrRjlyg9dFRsQBG830WTKeZqxgOxtSTlzLwEl7Rgg&_nc_ht=scontent-prg1-1.xx&oh=abbc30bcb95f75eb3040430f3591d58d&oe=5D497475)