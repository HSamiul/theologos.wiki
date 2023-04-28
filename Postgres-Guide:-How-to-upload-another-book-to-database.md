Uploading another Bible book to Postgres should be fairly quick thanks to a Django feature called fixtures. For more information on fixtures, take a look at this Django guide: [How to provide initial data for models](https://docs.djangoproject.com/en/4.1/howto/initial-data/). The following steps will take you through how to create and upload fixtures for the Book, Chapter, and Verse models found in `bible/models.py`.

# 1. Format the data into a CSV
As shown in the Django guide, fixtures are in the format of a JSON file. However, since formatting everything into a JSON file can be a hassle, we have provided a parser that takes a CSV and will convert it to the proper JSON format for you. Before we do that – what should the CSV look like?
1. Create 2 separate spreadsheets (e.g. in Microsoft Excel, Google Sheets). Title the first one “books” and the second one “verses”.
   * As we will see later, the Chapter fixture will be created using the books data, so a separate “chapters” sheet is not necessary.
2. Here’s what should be in the “books” sheet and an example:

<img width="552" alt="Sample Bible books CSV sheet" src="https://user-images.githubusercontent.com/47267548/235053975-8b769599-8b50-4ddc-8431-b778509bed93.png">

   * There are five columns. The headers for each are: `symbol`, `number`, `full_title`, `testament`, `length`.
   * In this example, there are four books (i.e. Genesis, Exodus, Leviticus, Philippians) but this works for any number of books.
   * `symbol` – This is the abbreviated version of the book title and will be used as the primary key of the Book model. If possible, use common abbreviations like the ones found [here](https://www.logos.com/bible-book-abbreviations).
   * `number` – This is the number of the book, which is used to ensure that the books are loaded in the correct order. (E.g. Genesis is the first book so its number is 1. Exodus is 2. Since there are 39 books in the Old Testament and Philippians is the 11th book of the New Testament, it has number 50.) Each book must have a unique number.
   * `full_title` – This is the full human-readable title of the book.
   * `testament` – The only two values here should be “old” or “new” to indicate whether the book is part of the Old or New Testament.
   * `length` – The number of chapters in the book. This field is used by the parser to create the Chapter fixtures as well.
3. Here’s what should be in the “verses” sheet and an example:

<img width="551" alt="Sample Bible verses CSV sheet" src="https://user-images.githubusercontent.com/47267548/235054192-f44268ee-7117-480d-bc87-b5692fbd295f.png">

   * There are four columns. The headers for each are: `book`, `chapter`, `number`, `text`.
   * `book` – This is the book that the verse belongs to. Use the book symbol, since that is the primary key for the Book model. (Note: This means that the book must exist in the database before you can add the verse.)
   * `chapter` – This is the chapter number that the verse belongs to.
   * `number` – This is the verse number. It is used to make sure the verses are loaded in the correct order.
      * The parser will generate a verse id of the format `<book symbol>-<chapter number>-<verse number>` for you using this data. (E.g. “gen-001-001”)
   * `text` – The text that corresponds to the verse.
4. Export the sheet as a CSV. Move the sheet into the `data` directory in theologos. See an example [here](https://github.com/HSamiul/theologos/tree/5d3869fc981d1804d0a9814e419e5a805a345e88/data).
   * The CSV files can be named anything, but for simplicity we will name them `books.csv` and `verses.csv`.

# 2. Create a JSON fixture using the parser
1. While in the `theologos` project directory in your terminal, open the Python shell.
   * To do this, run the command `python`.
2. If you’ve put `books.csv` into the `data` directory, you can run the following to create the `Book` and `Chapter` fixtures:
   ```
   from parser.parser import *
   Book.createFixtureFromCsv(“data/books.csv”)
   ```
   * This will write both the `Book` fixture in `bible/fixtures/books.json` and the `Chapter` fixture in `bible/fixtures/chapters.json`.
   * _**Warning**_: This will overwrite the existing fixtures in those files. If you’ve already uploaded those fixtures to Postgres, you won’t need them so this is fine. You may want to complete **3. Upload the fixtures to Postgres** for the existing fixtures before running `createFixtureFromCsv()`.
3. You can do the same for the verses if you’ve put `verses.csv` into the data directory and run `Verse.createFixtureFromCsv(“data/verses.csv”)`
   * The parser will write the `Verse` fixture in `bible/fixtures/verses.json`.
   * Whether you parse `verses.csv` or `books.csv` first does not matter. You can also just parse one sheet without parsing the other, as they aren’t dependent on each other. For uploading to Postgres, however, order does matter.
4. You can now exit out of the Python shell. We no longer need the parser or CSV files.

# 3. Upload the fixtures to Postgres
1. Make sure that the Postgres.app server is running.

<img width="263" alt="Postgres.app server running" src="https://user-images.githubusercontent.com/47267548/235054248-ab7575d8-4fe6-4994-9894-baaf34a89ff3.png">

2. In the terminal, run the following commands to upload all of the Book, Chapter, and Verse fixtures to Postgres.
   ```
   python manage.py loaddata books
   python manage.py loaddata chapters
   python manage.py loaddata verses
   ```
   * _**Warning**_: If you have a fixture for an existing object (e.g. a book), this will overwrite that object in your database. However, if the object does not exist in the database (i.e. it uses a new primary key) this will create a new instance and not affect anything else in the database.
   * Note: While you do not have to run all three of these commands every time, make sure that all of the books that the chapters belong to exist in the Postgres database before uploading the chapters fixture. The same applies to making sure all of the corresponding chapters exist in the database before uploading the verses fixture. If loaded in the wrong order, this will cause an error and the fixture will not get uploaded.
   * How does the `loaddata` command work? Django looks in all of the apps for a `fixtures/` directory and if there’s a JSON, XML, or YAML file with the corresponding name. For example, if we were to rename our fixture `book-data.json` instead of `books.json`, we should run the command `python manage.py loaddata book-data`.