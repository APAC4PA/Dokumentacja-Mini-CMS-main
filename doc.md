# Mini CMS – Dokumentacja

## controllers/articlesController.js

Kontroler odpowiada za obsługę logiki związanej z artykułami: wyświetlanie listy artykułów, pojedynczego artykułu, formularza dodawania oraz walidację danych podczas dodawania nowego artykułu.

```js
const articleService = require('../services/articleService');
```

### Funkcje

| Funkcja | Opis |
|--------|------|
| `async index(req, res)` | Renderuje listę wszystkich artykułów. |
| `async show(req, res)` | Wyświetla stronę konkretnego artykułu na podstawie `slug`. |
| `async create(req, res)` | Odpowiada za walidację danych formularza oraz wywołuje `articleService.createArticle`. |
| `async newForm(req, res)` | Renderuje formularz dodawania nowego artykułu. |

---

## models/storage.js

Warstwa odpowiedzialna za odczyt i zapis danych artykułów z/do pliku `.json`.

```js
const DATA_PATH = path.join(__dirname, '..', '..', 'data', 'articles.json');
```

### Funkcje

| Funkcja | Opis |
|--------|------|
| `async readArticles()` | Odczytuje zawartość pliku `.json` i zwraca listę artykułów. |
| `async writeArticles()` | Zapisuje zaktualizowaną listę artykułów do pliku `.json`. |

---

## routes/articles.js

Definiuje ścieżki aplikacji oraz przypisuje je do odpowiednich kontrolerów.

```js
const controllers = require('../controllers/articlesController');
```

### Trasy

| Metoda | Ścieżka | Akcja |
|--------|---------|-------|
| `GET` | `/` | Lista artykułów (`controllers.index`) |
| `GET` | `/articles/new` | Formularz dodawania (`controllers.newForm`) |
| `POST` | `/articles` | Dodawanie artykułu (`controllers.create`) |
| `GET` | `/articles/:slug` | Wyświetlenie konkretnego artykułu (`controllers.show`) |

---

## services/articleService.js

Obsługuje logikę pracy na danych (pośrednik między kontrolerem a modelem).

### Funkcje

| Funkcja | Opis |
|--------|------|
| `async getAllArticles()` | Zwraca wszystkie artykuły. |
| `async getArticleBySlug(slug)` | Pobiera artykuł na podstawie `slug`. |
| `async createArticle(data)` | Dodaje nowy artykuł do bazy (.json) i tworzy unikalny `slug`. |

---

## views

### partials/header.ejs

```ejs
<header>
    <h1><a href="/">Mini CMS</a></h1>
    <nav>
        <a href="/">Artykuły</a>
        <a href="/articles/new">Dodaj</a>
    </nav>
</header>
```

### partials/footer.ejs

```ejs
<footer>
    <p>&copy; 2026 Mini CMS</p>
</footer>
```

---

## views/articles

| Plik | Przeznaczenie |
|------|--------------|
| `list.ejs` | Wyświetlanie listy artykułów |
| `new.ejs` | Formularz dodawania artykułu |
| `error.ejs` | Strona błędu |
| `show.ejs` *(jeśli istnieje)* | Widok pojedynczego artykułu |