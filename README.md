# Multilingual benchmark

Measures how WordPress performs with multilingual content, stored in sixteen different ways, against a monolingual site with the same content. It was made to choose the model of the [Multilingual](https://github.com/davidperezgar/multilingual) plugin.

## Results

At 500,000 language versions in 5 languages, without a persistent object cache. Milliseconds, except the size:

| | List, with total | List, no total | Search | Find by slug | Add a translation | Render 30 translated blocks | Database (MB) |
|---|---:|---:|---:|---:|---:|---:|---:|
| One post per language: column | 41 | 4.3 | 1,972 | 0.9 | 9.0 | 1.6 | 801 |
| One post per language: taxonomy | 164 | 166 | 461 | 1.9 | 163 | 1.9 | 797 |
| **One post: meta + block bindings + index** | 138 | 4.1 | 2,403 | 3.0 | 13.3 | 8.5 | 691 |
| One post: meta + blocks + index | 129 | 2.6 | 446 | 2.0 | 7.5 | 2.7 | 651 |
| One post: translation rows + index | 39 | 3.4 | 1,846 | 2.6 | 8.2 | 1.9 | 805 |
| One post: qTrad | 117 | 32 | 982 | 3.7 | 9.7 | 2.0 | 613 |

In bold, the model of the Multilingual plugin. Not every search does the same work: see the notes in the detail.

- **An index with the language decides the lists.** The column and the translation rows answer them from one index, in about 40 ms. Without an index, one post with its translations in post meta takes over a second.
- **One post for every language makes shared changes cheap**, such as adding an image: 28–44 queries for 3 languages, against 72–78 with one post per language. In exchange, most of these models load every language with the post.
- **Languages as terms make writes slow**, over 160 ms, because of the term recount.
- **With a warm Redis cache the model hardly matters for lists**: 0.6–3.1 ms in all of them.
- **Meta + block bindings + index** is not the fastest. Its lists take about the same as the other models that join an index table. Its slowest points are the search, the default language and the rendering of the blocks.

**[All the models, every case and how it was measured: RESULTS-FINAL.md](RESULTS-FINAL.md)**

<details>
<summary>Earlier results</summary>

They come from different machines or versions, so do not compare their times with each other.

- [RESULTS.md](RESULTS.md): column, taxonomy and custom table.
- [RESULTS-2026-12-21.md](RESULTS-2026-12-21.md): adds post meta and one post with blocks.
- [RESULTS-2026-12-23.md](RESULTS-2026-12-23.md): six more one-post models, with markers, post meta, JSON columns and block variants.
- [RESULTS-2026-12-23-qtrad.md](RESULTS-2026-12-23-qtrad.md): qTrad.
- [RESULTS-2026-12-23-wpglobus.md](RESULTS-2026-12-23-wpglobus.md): WPGlobus, on MySQL.
- [RESULTS-2026-12-24-object.md](RESULTS-2026-12-24-object.md): translation rows, with every model on MySQL 8.
- [RESULTS-2026-12-28.md](RESULTS-2026-12-28.md): every model on one machine, before the last changes in the plugins.

</details>

## Models

`lang` is the first version of the Multilingual plugin, which was called Lang and had one post per language. Its model, folder and database keep that name.

| Model | Language of a post | Translation group | Plugin |
|---|---|---|---|
| `mono` | none (baseline) | none | none |
| `lang` | `wp_posts.post_locale` column, index `(post_type, post_status, post_locale, post_date, ID)` | `wp_translation_group` term | Multilingual, first version (commit [`8b96220`](https://github.com/davidperezgar/multilingual/commit/8b96220)) |
| `taxonomy` | `wp_language` term on every post | `wp_translation_group` term | written in `run.php` |
| `table` | row in a separate `wp_translations` table (`element_type`, `element_id`, `group_id`, `locale`) | `group_id` in that table | written in `run.php` |
| `postmeta` | `_post_locale` meta row on every post | `wp_translation_group` term | written in `run.php` |
| `onepost` | variants in a container block inside `post_content`; titles and slugs per language in post meta; `wp_language` terms for the set of languages available | none, there is one post | written in `run.php` |
| `inline` | variants between markers inside each field, `[:en_US]Hello[:es_ES]Hola[:]`; slugs per language in post meta | none, there is one post | written in `run.php` |
| `langmeta` | source in the core fields; `_title_{locale}`, `_content_{locale}` and `_slug_{locale}` post meta | none, there is one post | written in `run.php` |
| `json` | source in the core fields; one JSON column per translated field in `wp_posts` | none, there is one post | written in `run.php` |
| `jsonindex` | `json`, plus a `wp_post_locales` table with a row per post and language | none, there is one post | written in `run.php` |
| `hybrid` | titles and slugs as in `langmeta`, content as in `onepost`; the title meta tells the languages available | none, there is one post | written in `run.php` |
| `hybridindex` | `hybrid`, plus the `wp_post_locales` table | none, there is one post | written in `run.php` |
| `qtrad` | every language inside `post_title` and `post_content`, between language markers; slugs per language in post meta; one `_qtrad_available_languages` meta row lists the languages available, and a `wp_qtrad_missing_translations` table (`language`, `post_id`) the missing ones | none, there is one post | [qTrad](https://wordpress.org/plugins/qtrad/) |
| `multilingual` | source in the core fields and in the markup of the blocks; titles and slugs per language in post meta, the text of each block in its block bindings; a `wp_post_locales` table with a row per post and language | none, there is one post | [Multilingual](https://github.com/davidperezgar/multilingual), current version |
| `wpglobus` | every language inside `post_title` and `post_content`, between markers, `{:en}Hello{:}{:es}Hola{:}`; no translated slugs (the language is a URL prefix, the slug is the core `post_name`); listings are not filtered by language, a post without a translation shows in the default language | none, there is one post | [WPGlobus](https://wordpress.org/plugins/wpglobus/) |
| `object` | source in the core fields; one row per translated field in `wp_content_translations`, with the digest of the original it was made from; the digest of every original field in `wp_translatable_content`; the `wp_post_locales` table | none, there is one post | [Translation Object Storage Tables](https://github.com/sareiodata/translation-object-storage-tables), experimental |
| `objectblocks` | `object`, with one translated field per block of the content and not one for the whole content | none, there is one post | Translation Object Storage Tables |

The models other than the two of Multilingual, qTrad, WPGlobus and the object models are written in `run.php` the way a careful plugin would: translations of a listing loaded with a fixed number of queries, and object cache where it is cheap to add.

## Requirements

- MySQL 8 or MariaDB 10.6+, PHP 8.1+ with mysqli, WP-CLI.
- A fresh WordPress install whose `wp-config.php` reads the database name from the environment, so one install runs against every generated database. The first version of Multilingual must be in `wp-content/plugins/lang`, the current one in `wp-content/plugins/multilingual`, qTrad in `wp-content/plugins/qtrad`, WPGlobus in `wp-content/plugins/wpglobus` and [Translation Object Storage Tables](https://github.com/sareiodata/translation-object-storage-tables) in `wp-content/plugins/translation-object-storage-tables`, but none of them active in the source database:

  ```php
  define( 'DB_NAME', getenv( 'BENCH_DB' ) ?: 'benchsrc' );
  define( 'SAVEQUERIES', true );
  define( 'DISABLE_WP_CRON', true );
  define( 'WP_REDIS_PREFIX', getenv( 'BENCH_DB' ) ?: 'benchsrc' );
  ```

- For the persistent object cache runs: Redis and the `object-cache.php` drop-in of the [Redis Object Cache](https://github.com/rhubarbgroup/redis-cache) plugin (`includes/object-cache.php`).

## Run

```sh
# 1. Generate the databases (copies the schema, options and users of `benchsrc`).
for n in 100000 500000; do
  for m in mono lang taxonomy table postmeta onepost inline langmeta json jsonindex hybrid hybridindex qtrad multilingual wpglobus object objectblocks; do
    php generate.php --source=benchsrc --db=bench_$((n/1000))k_$m --posts=$n --languages=5 --model=$m
  done
done

# 2. Run every case on every database, without and with Redis.
./run.sh /path/to/wordpress /path/to/redis-cache/includes/object-cache.php results.jsonl
# MySQL on another host: --host=db for generate.php and DB_HOST=db for run.sh.
# Other databases: a prefix as the fourth argument of run.sh (default bench_).

# 3. Turn the results into Markdown tables.
php report.php results.jsonl

# Writes vary more than reads. To repeat only them, and keep the lowest time of each case:
BENCH_CASES=writes ./run.sh /path/to/wordpress /path/to/redis-cache/includes/object-cache.php writes.jsonl
php report.php results.jsonl writes.jsonl
```

`generate.php` writes straight to MySQL: `wp_insert_post()` would take hours for 500,000 posts. Every model gets the same posts, IDs and dates (fixed seed). Every translation group has a post in the default language and each other language with a 50% chance; 85% posts and 15% pages; 90% published; 30 categories; three meta keys per post. `--blocks` and `--words` set the paragraphs of a post and the words of each (1 and 80 by default; with them the output is the same as before the options). `--posts` counts language versions, so the one-post models have one row in `wp_posts` per translation group (156,322 linked groups and 166,776 posts for 500,000 versions).

`run.php` reports the median of `BENCH_RUNS` runs (default 15) per case:

- `ms`: wall time of the PHP call (`WP_Query` and everything it does).
- `sql_ms`, `main_ms`: time of all queries, and of the main query (`SAVEQUERIES`).
- `queries`: number of queries.
- `found`: total posts found by listings, to check that every model returns the same content.
- `explain`: `EXPLAIN` of the main query (runs without a persistent object cache only).

With `BENCH_CACHE=none` the object cache is flushed before every run, as on a site without a persistent object cache. With `BENCH_CACHE=redis` the cache is primed once and every run starts with an empty runtime cache, so reads come from Redis. Write cases run in a transaction that is rolled back.

## License

GPL-2.0-or-later, like Multilingual.
