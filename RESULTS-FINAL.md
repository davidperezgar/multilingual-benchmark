# Final results

All 17 models, measured again on one machine on December 29, 2026, with newly generated databases. This replaces [RESULTS-2026-12-28.md](RESULTS-2026-12-28.md) as the file to compare models with. What each model stores is in the [README](README.md).

What changed since that file:

- *Meta + block bindings + index* (`multilingual` in the raw results) is the Multilingual plugin with [multilingual#100](https://github.com/davidperezgar/multilingual/pull/100), which makes rendering faster.
- WPGlobus is 3.0.10 and not 3.0.9.
- Every case was measured at least twice, and each time here is the lowest of the passes.

## Summary

Milliseconds, at 500,000 language versions in 5 languages, without a persistent object cache. Lists are of 10 posts, the admin list of 20.

### Reads

| | List, with total | List, no total | List, default language | Admin list | Search | Counts | Find by slug | Database (MB) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Monolingual (1) | 155 | 2.6 | 154 | 150 | 1,974 | 106 | – | 673 |
| One post per language: column | 41 | 4.3 | 65 | 37 | 1,972 | 123 | 0.9 | 801 |
| One post per language: taxonomy | 164 | 166 | 596 | 168 | 461 | 997 | 1.9 | 797 |
| One post per language: custom table | 1,118 | 3.0 | 1,094 | 1,194 | 3,286 | 1,274 | 1.9 | 750 |
| One post per language: post meta | 2,273 | 2,333 | 2,332 | 2,541 | 3,799 | 2,986 | 1.9 | 822 |
| **One post: meta + block bindings + index** | 138 | 4.1 | 245 | 155 | 2,403 (3) | 123 | 3.0 | 691 |
| One post: meta + blocks + index | 129 | 2.6 | 56 | 141 | 446 (3) | 294 | 2.0 | 651 |
| One post: JSON + index | 136 | 2.5 | 57 | 146 | 1,343 | 297 | 1.5 | 571 |
| One post: translation rows + index | 39 | 3.4 | 72 | 39 | 1,846 | 296 | 2.6 | 805 |
| One post: translation rows by block + index | 38 | 3.5 | 72 | 38 | 1,879 | 295 | 2.7 | 813 |
| One post: qTrad | 117 | 32 | 62 | 118 | 982 (3) | 911 | 3.7 | 613 |
| One post: WPGlobus (2) | 56 | 2.7 | 56 | 53 | 803 | 36 | 1.9 | 466 |
| One post: JSON | 171 | 2.0 | 56 | 313 | 1,911 | 537 | 263 | 477 |
| One post: meta | 1,245 | 3.0 | 55 | 1,371 | 3,370 | 1,645 | 144 | 542 |
| One post: inline | 1,551 | 2.8 | 149 | 1,866 | 2,229 (3) | 4,730 | 857 | 504 |
| One post: blocks | 206 | 203 | 237 | 230 | 1,065 (3) | 945 | 1,180 | 607 |
| One post: meta + blocks | 1,002 | 2.8 | 56 | 1,090 | 2,015 (3) | 1,342 | 1,157 | 557 |

### Writes and pages

`q` is the number of queries.

| | Insert a post | Add a translation | Add an image to 3 languages | Load 10 long posts | Render 40 blocks, 30 translated | Render 40 blocks, 6 translated |
|---|---:|---:|---:|---:|---:|---:|
| Monolingual (1) | 5.0 / 32q | – | – | – | 1.8 | 1.7 |
| One post per language: column | 5.9 / 36q | 9.0 / 44q | 19.6 / 78q | 5.0 | 1.6 | 1.9 |
| One post per language: taxonomy | 162 / 42q | 163 / 37q | 25 / 75q | 2.8 | 1.9 | 1.7 |
| One post per language: custom table | 5.7 / 34q | 2.7 / 17q | 20 / 75q | 2.5 | 1.9 | 1.8 |
| One post per language: post meta | 6.4 / 36q | 6.0 / 32q | 24 / 72q | 2.8 | 1.8 | 1.9 |
| **One post: meta + block bindings + index** | 7.3 / 42q | 13.3 / 59q | 10.9 / 39q | 6.2 | 8.5 | 3.5 |
| One post: meta + blocks + index | 5.7 / 36q | 7.5 / 34q | 6.1 / 28q | 2.9 | 2.7 | 1.9 |
| One post: JSON + index | 6.1 / 36q | 8.6 / 30q | 6.3 / 29q | 3.7 | 1.8 | 1.8 |
| One post: translation rows + index | 6.2 / 37q | 8.2 / 37q | 9.4 / 44q | 3.6 | 1.9 | 1.9 |
| One post: translation rows by block + index | 7.0 / 37q | 10.4 / 37q | 10.2 / 32q | 4.2 | 2.7 | 2.3 |
| One post: qTrad | 6.7 / 41q | 9.7 / 42q | 9.0 / 33q | 3.6 | 2.0 | 1.9 |
| One post: WPGlobus (2) | 5.3 / 32q | 7.6 / 29q | 7.4 / 29q | 3.0 | 1.8 | 1.8 |
| One post: JSON | 5.8 / 35q | 7.5 / 29q | 7.8 / 29q | 3.7 | 1.9 | 1.8 |
| One post: meta | 5.7 / 35q | 7.1 / 37q | 8.0 / 34q | 3.0 | 1.8 | 1.8 |
| One post: inline | 5.4 / 32q | 7.6 / 31q | 7.5 / 28q | 3.0 | 1.8 | 1.8 |
| One post: blocks | 220 / 41q | 223 / 49q | 11.4 / 37q | 3.4 | 2.8 | 2.0 |
| One post: meta + blocks | 5.5 / 35q | 7.2 / 33q | 7.3 / 28q | 3.0 | 2.8 | 2.0 |

(1) No language to filter by: it lists every post of the site, 3 to 6 times as many as the others.

(2) WPGlobus does not filter by language (it lists every post, 127,609 and not 63,912, with the default language as fallback), does not translate slugs and does not count per language. Its lists, searches, counts and slugs are not the same task as in the other models.

(3) Matches words in any language, so it finds about 17% more posts than there are in that language. Of these models, only *meta + block bindings + index* looks for translated titles kept in post meta; *meta + blocks*, with and without index, does not look at them.

## Findings

- **An index with the language decides the lists.** The column and the translation rows take 38–41 ms because they answer the list from one index. The other models with an index table, and qTrad, need a join and take 117–138 ms. The rest take from 164 ms to 2.3 s, except WPGlobus, which does not filter.
- **Without the total, most models are the same**: 2.0–4.3 ms. The exceptions are qTrad (32 ms), taxonomy (166 ms), blocks (203 ms) and post meta (2.3 s), which cannot stop at the tenth post.
- **Slugs need an index**: 0.9–3.7 ms with one, 144 ms to 1.2 s without it.
- **Terms make inserts and translations slow**: 162–223 ms in the two models with languages as terms, because of the term recount.
- **One post for every language makes shared changes cheap.** Adding an image to 3 languages takes 28–44 queries, against 72–78 with one post per language.
- **One post per language loads less**: 117 KB for 10 long posts, against 504–574 KB when every language comes with the post, and 226–243 KB with the translation rows. The difference in time is a few milliseconds.
- **With a warm Redis cache every list takes 0.6–3.1 ms**, in every model.

## Meta + block bindings + index

- **The index does its work**: a list with total takes 138 ms, against 1,002 ms for *meta + blocks* without the index table, and a translated slug is found in 3 ms, against 1,157 ms.
- **Rendering takes 8.5 ms with 30 translated blocks**, and took 14.7 ms before the fix. It is still the slowest, against 1.6–2.8 ms. Most of what is left is WordPress putting the bound text in the markup of each block, and an object cache does not help (8.4 ms with Redis).
- **Search is its slowest case**: 2.4 s, 5.4 times *meta + blocks + index* (446 ms). For each word the plugin reads the whole `wp_postmeta` table. Part of the difference is work that the other model does not do, see (3).
- **The default language is slower than it has to be**: 245 ms, against 55–62 ms in the one-post models that do not filter it. Every post has the source language here, but the plugin goes through the index table all the same.
- **Lists are 3.4 times slower than with the column** (138 ms against 41 ms), because the query also compares the status with the one in `wp_posts` and has to read each post row.
- **Adding a translation takes 59 queries**, the most of all the models: 13.3 ms, against 7.1–10.4 ms in the other one-post models without terms.

## How reliable the numbers are

- Each pass has the median of 15 runs per case. There were two passes of every case, and four more of the writes and of `load_long_posts`. Reads differ by 2% between passes in the median case.
- **Writes vary much more, up to double between passes**, on this virtual machine. The number of queries is the same in every pass, so compare writes by it first.
- Differences of a millisecond or two, or of 10%, are noise.
- Every listing and search finds the same number of posts as on December 28. The conclusions are the same too, apart from the faster rendering.
- MariaDB. MySQL 8 chooses other plans for some cases: on MySQL 8.0 the search of the column model is much faster ([RESULTS-2026-12-24-object.md](RESULTS-2026-12-24-object.md)).
- Every post has one paragraph of 80 words. The pages of the render cases, and the 10 long posts, have 40 blocks.
- The one-post models list 63,912 posts in one language and not 64,110, because a translation takes the status of its source.
- Not measured: multisite, terms, translated meta fields other than the title and slug, and concurrent requests.

## Setup

Cloud container with 4 vCPU (Intel Xeon, 2.10 GHz) and 15 GB RAM. Nothing else running, one database after another. MariaDB 10.11.14 with a 6 GB buffer pool, WordPress 7.2, PHP 8.3.6, Redis 7.0.15.

Plugins: Multilingual at commit `4cd2d10`, and its first version, then called Lang (the column model), at commit `8b96220`, qTrad 1.14.8, WPGlobus 3.0.10, Translation Object Storage Tables at commit `7cc7577`.

Raw results, with every pass: [results/final.jsonl](results/final.jsonl). `report.php` keeps the lowest time of each case.

## All cases

Time and number of queries. In the headings, "posts" are language versions.

#### 100,000 posts, no persistent object cache

| Case | Monolingual | Column | Taxonomy | Custom table | Post meta | One post: blocks | One post: inline | One post: meta | One post: JSON | One post: JSON + index | One post: meta + blocks | One post: meta + blocks + index | qTrad (one post) | One post: meta + block bindings + index | WPGlobus (one post) | One post: translation rows + index | One post: translation rows by block + index |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `listing_all_languages` | 35.0 ms / 6q | 36.2 ms / 8q | 34.7 ms / 6q | 34.3 ms / 6q | 34.9 ms / 6q | 14.2 ms / 6q | 13.8 ms / 6q | 13.7 ms / 6q | 13.2 ms / 6q | 13.3 ms / 6q | 13.9 ms / 6q | 13.8 ms / 6q | 14.2 ms / 7q | 14.8 ms / 7q | 13.9 ms / 6q | 14.3 ms / 7q | 13.9 ms / 7q |
| `listing` | 34.8 ms / 6q | 11.6 ms / 8q | 37.3 ms / 8q | 188.4 ms / 6q | 430.2 ms / 6q | 43.2 ms / 8q | 317.7 ms / 6q | 243.4 ms / 6q | 38.6 ms / 6q | 30.6 ms / 6q | 191.1 ms / 6q | 30.9 ms / 6q | 24.5 ms / 7q | 31.9 ms / 7q | 13.8 ms / 6q | 10.8 ms / 8q | 10.6 ms / 8q |
| `listing_join` | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | 26.9 ms / 8q | 27.7 ms / 8q |
| `listing_no_count` | 2.3 ms / 5q | 4.3 ms / 7q | 35.8 ms / 7q | 2.8 ms / 5q | 428.8 ms / 5q | 40.4 ms / 7q | 3.1 ms / 5q | 2.9 ms / 5q | 2.6 ms / 5q | 2.6 ms / 5q | 2.9 ms / 5q | 2.7 ms / 5q | 8.7 ms / 6q | 3.8 ms / 6q | 2.6 ms / 5q | 3.5 ms / 7q | 3.5 ms / 7q |
| `listing_default` | 34.3 ms / 6q | 17.0 ms / 8q | 115.2 ms / 8q | 188.3 ms / 6q | 431.9 ms / 6q | 45.1 ms / 8q | 35.2 ms / 6q | 13.7 ms / 6q | 13.5 ms / 6q | 13.6 ms / 6q | 14.0 ms / 6q | 13.3 ms / 6q | 15.7 ms / 7q | 51.7 ms / 7q | 13.5 ms / 6q | 17.4 ms / 8q | 17.6 ms / 8q |
| `listing_page_50` | 34.2 ms / 6q | 11.9 ms / 8q | 36.2 ms / 8q | 186.2 ms / 6q | 426.9 ms / 6q | 40.6 ms / 8q | 326.1 ms / 6q | 243.4 ms / 6q | 39.6 ms / 6q | 29.2 ms / 6q | 190.9 ms / 6q | 29.7 ms / 6q | 24.3 ms / 7q | 30.7 ms / 7q | 13.8 ms / 6q | 10.6 ms / 8q | 10.5 ms / 8q |
| `admin_list` | 33.3 ms / 6q | 12.2 ms / 8q | 37.3 ms / 8q | 205.8 ms / 6q | 475.0 ms / 6q | 45.6 ms / 8q | 380.5 ms / 6q | 264.8 ms / 6q | 68.6 ms / 6q | 31.3 ms / 6q | 206.6 ms / 6q | 31.8 ms / 6q | 25.6 ms / 7q | 33.7 ms / 7q | 13.4 ms / 6q | 11.1 ms / 8q | 10.6 ms / 8q |
| `category` | 8.9 ms / 8q | 11.7 ms / 10q | 14.8 ms / 10q | 17.1 ms / 8q | 29.1 ms / 8q | 9.5 ms / 10q | 18.7 ms / 8q | 18.2 ms / 8q | 6.5 ms / 8q | 8.3 ms / 8q | 15.9 ms / 8q | 7.7 ms / 8q | 7.6 ms / 9q | 9.6 ms / 9q | 6.0 ms / 8q | 8.7 ms / 10q | 8.5 ms / 10q |
| `category_meta` | 24.3 ms / 8q | 15.7 ms / 10q | 18.5 ms / 10q | 21.5 ms / 8q | 30.5 ms / 8q | 16.3 ms / 10q | 23.6 ms / 8q | 21.1 ms / 8q | 9.9 ms / 8q | 11.7 ms / 8q | 18.3 ms / 8q | 15.9 ms / 8q | 13.0 ms / 9q | 17.8 ms / 9q | 11.1 ms / 8q | 11.8 ms / 10q | 11.1 ms / 10q |
| `search` | 399.9 ms / 6q | 403.7 ms / 8q | 97.2 ms / 8q | 606.0 ms / 6q | 734.4 ms / 6q | 212.1 ms / 8q | 447.8 ms / 6q | 652.7 ms / 6q | 389.4 ms / 6q | 273.6 ms / 6q | 394.1 ms / 6q | 93.7 ms / 6q | 188.8 ms / 7q | 484.6 ms / 7q | 163.9 ms / 6q | 361.7 ms / 7q | 360.3 ms / 7q |
| `counts_by_language` | 22.0 ms / 1q | 24.9 ms / 1q | 196.7 ms / 1q | 227.3 ms / 1q | 585.3 ms / 1q | 180.5 ms / 1q | 957.1 ms / 1q | 316.4 ms / 1q | 106.0 ms / 1q | 60.4 ms / 1q | 255.2 ms / 1q | 60.3 ms / 1q | 162.3 ms / 10q | 25.3 ms / 1q | 7.4 ms / 1q | 60.6 ms / 1q | 60.2 ms / 1q |
| `find_outdated` | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | 0.4 ms / 1q | 0.4 ms / 1q |
| `translations_of_post` | – | 1.6 ms / 5q | 3.6 ms / 9q | 0.3 ms / 2q | 1.7 ms / 9q | 0.9 ms / 4q | 0.4 ms / 2q | 0.2 ms / 1q | 0.1 ms / 1q | 0.1 ms / 1q | 0.2 ms / 1q | 0.1 ms / 1q | 0.4 ms / 2q | 0.8 ms / 2q | 0.0 ms / 0q | 0.2 ms / 1q | 0.1 ms / 1q |
| `single_by_slug` | – | 1.9 ms / 4q | 1.9 ms / 4q | 1.7 ms / 4q | 1.0 ms / 4q | 224.6 ms / 5q | 151.0 ms / 5q | 30.6 ms / 5q | 54.9 ms / 5q | 2.1 ms / 5q | 217.8 ms / 5q | 2.2 ms / 5q | 1.8 ms / 9q | 3.0 ms / 7q | 0.9 ms / 4q | 2.5 ms / 6q | 1.7 ms / 6q |
| `load_long_posts` | – | 4.4 ms / 7q | 2.7 ms / 5q | 1.4 ms / 5q | 2.7 ms / 5q | 3.3 ms / 5q | 2.9 ms / 5q | 3.2 ms / 5q | 3.7 ms / 5q | 3.7 ms / 5q | 3.0 ms / 5q | 2.9 ms / 5q | 3.7 ms / 6q | 6.2 ms / 6q | 3.0 ms / 5q | 3.6 ms / 7q | 3.8 ms / 7q |
| `listing_with_switcher` | – | 11.5 ms / 8q | 39.8 ms / 12q | 190.8 ms / 8q | 434.8 ms / 10q | 40.9 ms / 8q | 312.7 ms / 6q | 244.2 ms / 6q | 38.3 ms / 6q | 29.4 ms / 6q | 190.7 ms / 6q | 29.8 ms / 6q | 24.7 ms / 7q | 31.9 ms / 7q | 13.4 ms / 6q | 11.3 ms / 9q | 11.1 ms / 9q |
| `render_page_full` | 1.7 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.9 ms / 0q | 1.8 ms / 0q | 2.9 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.9 ms / 0q | 1.9 ms / 0q | 2.8 ms / 0q | 2.7 ms / 0q | 1.9 ms / 0q | 8.3 ms / 0q | 1.8 ms / 0q | 1.9 ms / 0q | 2.8 ms / 0q |
| `render_page_partial` | 1.6 ms / 0q | 1.9 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 2.0 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 2.1 ms / 0q | 2.0 ms / 0q | 1.8 ms / 0q | 3.4 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 2.2 ms / 0q |
| `insert_post` | 5.4 ms / 32q | 5.8 ms / 36q | 40.7 ms / 42q | 6.1 ms / 34q | 5.8 ms / 36q | 47.4 ms / 41q | 7.2 ms / 32q | 5.4 ms / 35q | 5.7 ms / 35q | 6.3 ms / 36q | 5.7 ms / 35q | 5.8 ms / 36q | 6.5 ms / 41q | 6.7 ms / 42q | 5.2 ms / 32q | 5.9 ms / 37q | 6.2 ms / 37q |
| `create_translation` | – | 8.2 ms / 44q | 39.7 ms / 37q | 2.7 ms / 17q | 5.2 ms / 32q | 50.6 ms / 49q | 8.0 ms / 31q | 7.2 ms / 37q | 8.0 ms / 29q | 8.7 ms / 30q | 7.3 ms / 33q | 7.2 ms / 34q | 9.3 ms / 42q | 15.3 ms / 59q | 6.6 ms / 29q | 7.7 ms / 37q | 9.6 ms / 37q |
| `create_translation_no_save` | – | – | – | – | – | – | – | – | 0.3 ms / 2q | 0.4 ms / 3q | – | – | – | – | – | 1.3 ms / 8q | 1.3 ms / 8q |
| `update_shared` | – | 18.7 ms / 78q | 19.2 ms / 75q | 19.3 ms / 75q | 18.1 ms / 72q | 8.5 ms / 37q | 9.9 ms / 28q | 6.4 ms / 34q | 7.9 ms / 29q | 6.7 ms / 29q | 6.6 ms / 28q | 6.1 ms / 28q | 9.6 ms / 33q | 10.9 ms / 39q | 6.1 ms / 29q | 8.9 ms / 44q | 7.6 ms / 32q |

#### 100,000 posts, Redis (warm)

| Case | Monolingual | Column | Taxonomy | Custom table | Post meta | One post: blocks | One post: inline | One post: meta | One post: JSON | One post: JSON + index | One post: meta + blocks | One post: meta + blocks + index | qTrad (one post) | One post: meta + block bindings + index | WPGlobus (one post) | One post: translation rows + index | One post: translation rows by block + index |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `listing_all_languages` | 0.7 ms / 0q | 1.3 ms / 0q | 0.9 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q |
| `listing` | 0.6 ms / 0q | 1.8 ms / 0q | 1.0 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 1.0 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.9 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.9 ms / 0q | 0.8 ms / 0q | 1.2 ms / 0q | 1.2 ms / 0q |
| `listing_join` | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | 1.2 ms / 0q | 1.3 ms / 0q |
| `listing_no_count` | 0.6 ms / 0q | 1.7 ms / 0q | 1.0 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 1.0 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 1.0 ms / 0q | 0.8 ms / 0q | 1.2 ms / 0q | 1.2 ms / 0q |
| `listing_default` | 0.7 ms / 0q | 1.6 ms / 0q | 1.0 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 1.0 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.9 ms / 0q | 0.7 ms / 0q | 0.9 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 1.1 ms / 0q | 0.8 ms / 0q | 1.3 ms / 0q | 1.2 ms / 0q |
| `listing_page_50` | 0.8 ms / 0q | 1.7 ms / 0q | 1.0 ms / 0q | 0.8 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.9 ms / 0q | 0.8 ms / 0q | 1.2 ms / 0q | 1.2 ms / 0q |
| `admin_list` | 0.9 ms / 0q | 3.0 ms / 0q | 1.3 ms / 0q | 1.0 ms / 0q | 1.1 ms / 0q | 1.2 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 1.3 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 0.9 ms / 0q | 1.0 ms / 0q | 1.4 ms / 0q | 0.8 ms / 0q | 1.7 ms / 0q | 2.0 ms / 0q |
| `category` | 0.9 ms / 0q | 1.8 ms / 0q | 1.2 ms / 0q | 0.9 ms / 0q | 1.0 ms / 0q | 1.2 ms / 0q | 0.9 ms / 0q | 0.9 ms / 0q | 0.9 ms / 0q | 0.9 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 1.3 ms / 0q | 1.6 ms / 0q | 1.0 ms / 0q | 1.5 ms / 0q | 1.5 ms / 0q |
| `category_meta` | 0.9 ms / 0q | 2.1 ms / 0q | 1.3 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 1.2 ms / 0q | 1.4 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 0.9 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 1.1 ms / 0q | 1.7 ms / 0q | 1.0 ms / 0q | 1.5 ms / 0q | 1.6 ms / 0q |
| `search` | 0.7 ms / 0q | 1.9 ms / 0q | 1.1 ms / 0q | 0.8 ms / 0q | 0.9 ms / 0q | 1.1 ms / 0q | 0.9 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.9 ms / 0q | 0.8 ms / 0q | 1.3 ms / 0q | 0.9 ms / 0q | 1.6 ms / 0q | 1.6 ms / 0q |
| `counts_by_language` | 21.9 ms / 1q | 25.5 ms / 1q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 25.4 ms / 1q | 7.5 ms / 1q | 0.1 ms / 0q | 0.1 ms / 0q |
| `find_outdated` | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | 0.5 ms / 1q | 0.4 ms / 1q |
| `translations_of_post` | – | 0.3 ms / 0q | 0.8 ms / 0q | 0.1 ms / 0q | 0.7 ms / 0q | 0.2 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.0 ms / 0q | 0.0 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.2 ms / 0q | 0.3 ms / 0q | 0.0 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q |
| `single_by_slug` | – | 0.6 ms / 0q | 0.6 ms / 0q | 0.5 ms / 0q | 0.5 ms / 0q | 0.5 ms / 0q | 0.7 ms / 0q | 0.5 ms / 0q | 0.5 ms / 0q | 0.6 ms / 0q | 0.7 ms / 0q | 0.6 ms / 0q | 1.1 ms / 2q | 0.6 ms / 0q | 0.6 ms / 0q | 0.6 ms / 0q | 0.7 ms / 0q |
| `load_long_posts` | – | 2.1 ms / 0q | 0.9 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 1.2 ms / 0q | 1.8 ms / 0q | 1.0 ms / 0q | 2.6 ms / 0q | 2.6 ms / 0q | 1.6 ms / 0q | 1.3 ms / 0q | 1.9 ms / 0q | 4.0 ms / 0q | 1.2 ms / 0q | 1.4 ms / 0q | 1.4 ms / 0q |
| `listing_with_switcher` | – | 2.3 ms / 0q | 2.9 ms / 0q | 1.3 ms / 0q | 2.2 ms / 0q | 1.4 ms / 0q | 1.2 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 0.8 ms / 0q | 1.2 ms / 0q | 1.1 ms / 0q | 1.6 ms / 0q | 2.3 ms / 0q | 0.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q |
| `render_page_full` | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.7 ms / 0q | 2.7 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.7 ms / 0q | 1.8 ms / 0q | 2.6 ms / 0q | 2.8 ms / 0q | 1.8 ms / 0q | 8.3 ms / 0q | 1.6 ms / 0q | 1.7 ms / 0q | 2.6 ms / 0q |
| `render_page_partial` | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.7 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.7 ms / 0q | 1.7 ms / 0q | 1.8 ms / 0q | 1.9 ms / 0q | 2.0 ms / 0q | 1.8 ms / 0q | 3.4 ms / 0q | 1.8 ms / 0q | 1.7 ms / 0q | 2.0 ms / 0q |
| `insert_post` | 8.5 ms / 31q | 10.8 ms / 35q | 45.0 ms / 41q | 8.7 ms / 33q | 10.4 ms / 35q | 53.9 ms / 40q | 8.2 ms / 31q | 8.8 ms / 34q | 9.0 ms / 34q | 9.2 ms / 35q | 9.4 ms / 34q | 12.2 ms / 35q | 10.4 ms / 40q | 11.7 ms / 41q | 8.2 ms / 31q | 9.3 ms / 36q | 10.2 ms / 36q |
| `create_translation` | – | 12.4 ms / 38q | 38.4 ms / 27q | 3.8 ms / 14q | 6.0 ms / 22q | 56.3 ms / 43q | 10.3 ms / 27q | 10.7 ms / 34q | 10.7 ms / 26q | 10.2 ms / 27q | 10.4 ms / 30q | 11.9 ms / 31q | 12.8 ms / 38q | 17.7 ms / 55q | 9.9 ms / 27q | 13.6 ms / 34q | 16.5 ms / 34q |
| `create_translation_no_save` | – | – | – | – | – | – | – | – | 0.2 ms / 1q | 0.4 ms / 2q | – | – | – | – | – | 1.8 ms / 7q | 1.8 ms / 7q |
| `update_shared` | – | 26.5 ms / 67q | 29.6 ms / 60q | 24.7 ms / 67q | 24.4 ms / 57q | 10.5 ms / 31q | 11.4 ms / 24q | 12.6 ms / 31q | 11.0 ms / 26q | 9.7 ms / 26q | 9.3 ms / 25q | 9.5 ms / 25q | 10.4 ms / 29q | 12.9 ms / 35q | 10.4 ms / 27q | 14.4 ms / 41q | 10.6 ms / 29q |

#### 500,000 posts, no persistent object cache

| Case | Monolingual | Column | Taxonomy | Custom table | Post meta | One post: blocks | One post: inline | One post: meta | One post: JSON | One post: JSON + index | One post: meta + blocks | One post: meta + blocks + index | qTrad (one post) | One post: meta + block bindings + index | WPGlobus (one post) | One post: translation rows + index | One post: translation rows by block + index |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `listing_all_languages` | 156.8 ms / 6q | 158.2 ms / 8q | 157.0 ms / 6q | 162.3 ms / 6q | 158.4 ms / 6q | 56.5 ms / 6q | 55.9 ms / 6q | 56.1 ms / 6q | 56.7 ms / 6q | 57.0 ms / 6q | 56.6 ms / 6q | 56.3 ms / 6q | 57.1 ms / 7q | 56.8 ms / 7q | 56.6 ms / 6q | 56.5 ms / 7q | 55.9 ms / 7q |
| `listing` | 154.5 ms / 6q | 40.7 ms / 8q | 164.4 ms / 8q | 1,117.6 ms / 6q | 2,273.0 ms / 6q | 206.3 ms / 8q | 1,551.2 ms / 6q | 1,245.2 ms / 6q | 171.4 ms / 6q | 136.3 ms / 6q | 1,002.2 ms / 6q | 129.4 ms / 6q | 117.2 ms / 7q | 137.7 ms / 7q | 56.1 ms / 6q | 39.1 ms / 8q | 38.1 ms / 8q |
| `listing_join` | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | 121.2 ms / 8q | 124.5 ms / 8q |
| `listing_no_count` | 2.6 ms / 5q | 4.3 ms / 7q | 165.6 ms / 7q | 3.0 ms / 5q | 2,333.1 ms / 5q | 203.3 ms / 7q | 2.8 ms / 5q | 3.0 ms / 5q | 2.0 ms / 5q | 2.5 ms / 5q | 2.8 ms / 5q | 2.6 ms / 5q | 31.7 ms / 6q | 4.1 ms / 6q | 2.7 ms / 5q | 3.4 ms / 7q | 3.5 ms / 7q |
| `listing_default` | 154.1 ms / 6q | 64.9 ms / 8q | 596.3 ms / 8q | 1,093.8 ms / 6q | 2,331.6 ms / 6q | 237.3 ms / 8q | 148.6 ms / 6q | 55.1 ms / 6q | 55.7 ms / 6q | 56.7 ms / 6q | 55.9 ms / 6q | 55.9 ms / 6q | 61.6 ms / 7q | 244.5 ms / 7q | 55.5 ms / 6q | 72.4 ms / 8q | 72.5 ms / 8q |
| `listing_page_50` | 155.8 ms / 6q | 39.5 ms / 8q | 164.5 ms / 8q | 1,061.5 ms / 6q | 2,263.0 ms / 6q | 205.0 ms / 8q | 1,553.1 ms / 6q | 1,247.3 ms / 6q | 175.4 ms / 6q | 132.3 ms / 6q | 1,001.9 ms / 6q | 131.3 ms / 6q | 116.9 ms / 7q | 138.5 ms / 7q | 55.5 ms / 6q | 38.4 ms / 8q | 38.8 ms / 8q |
| `admin_list` | 149.7 ms / 6q | 37.1 ms / 8q | 168.2 ms / 8q | 1,193.9 ms / 6q | 2,541.3 ms / 6q | 230.1 ms / 8q | 1,866.4 ms / 6q | 1,370.7 ms / 6q | 313.1 ms / 6q | 145.8 ms / 6q | 1,090.4 ms / 6q | 140.5 ms / 6q | 118.2 ms / 7q | 155.3 ms / 7q | 52.5 ms / 6q | 38.6 ms / 8q | 37.6 ms / 8q |
| `category` | 38.2 ms / 8q | 39.8 ms / 10q | 57.6 ms / 10q | 83.9 ms / 8q | 133.8 ms / 8q | 30.3 ms / 10q | 81.6 ms / 8q | 77.7 ms / 8q | 21.0 ms / 8q | 30.6 ms / 8q | 67.2 ms / 8q | 28.7 ms / 8q | 24.0 ms / 9q | 32.5 ms / 9q | 19.5 ms / 8q | 28.5 ms / 10q | 29.4 ms / 10q |
| `category_meta` | 114.0 ms / 8q | 55.5 ms / 10q | 75.2 ms / 10q | 103.3 ms / 8q | 141.3 ms / 8q | 65.9 ms / 10q | 108.0 ms / 8q | 93.9 ms / 8q | 38.8 ms / 8q | 45.6 ms / 8q | 78.7 ms / 8q | 62.3 ms / 8q | 52.4 ms / 9q | 75.4 ms / 9q | 48.5 ms / 8q | 43.2 ms / 10q | 45.2 ms / 10q |
| `search` | 1,974.5 ms / 6q | 1,972.0 ms / 8q | 460.7 ms / 8q | 3,285.6 ms / 6q | 3,798.6 ms / 6q | 1,064.8 ms / 8q | 2,229.0 ms / 6q | 3,369.8 ms / 6q | 1,910.9 ms / 6q | 1,343.0 ms / 6q | 2,014.5 ms / 6q | 445.5 ms / 6q | 982.4 ms / 7q | 2,403.0 ms / 7q | 803.3 ms / 6q | 1,845.7 ms / 7q | 1,879.1 ms / 7q |
| `counts_by_language` | 106.4 ms / 1q | 122.7 ms / 1q | 996.8 ms / 1q | 1,274.3 ms / 1q | 2,986.3 ms / 1q | 945.4 ms / 1q | 4,729.9 ms / 1q | 1,645.2 ms / 1q | 536.5 ms / 1q | 297.1 ms / 1q | 1,342.1 ms / 1q | 294.3 ms / 1q | 910.6 ms / 10q | 122.6 ms / 1q | 36.4 ms / 1q | 296.0 ms / 1q | 295.2 ms / 1q |
| `find_outdated` | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | 0.4 ms / 1q | 0.4 ms / 1q |
| `translations_of_post` | – | 1.6 ms / 5q | 1.9 ms / 9q | 0.4 ms / 2q | 3.5 ms / 9q | 0.8 ms / 4q | 0.2 ms / 2q | 0.1 ms / 1q | 0.1 ms / 1q | 0.2 ms / 1q | 0.2 ms / 1q | 0.1 ms / 1q | 0.8 ms / 2q | 0.8 ms / 2q | 0.0 ms / 0q | 0.2 ms / 1q | 0.2 ms / 1q |
| `single_by_slug` | – | 0.9 ms / 4q | 1.9 ms / 4q | 1.9 ms / 4q | 1.9 ms / 4q | 1,180.4 ms / 5q | 857.2 ms / 5q | 143.7 ms / 5q | 262.7 ms / 5q | 1.5 ms / 5q | 1,156.7 ms / 5q | 2.0 ms / 5q | 3.7 ms / 9q | 3.0 ms / 7q | 1.9 ms / 4q | 2.6 ms / 6q | 2.7 ms / 6q |
| `load_long_posts` | – | 5.0 ms / 7q | 2.8 ms / 5q | 2.5 ms / 5q | 2.8 ms / 5q | 3.4 ms / 5q | 3.0 ms / 5q | 3.0 ms / 5q | 3.7 ms / 5q | 3.7 ms / 5q | 3.0 ms / 5q | 2.9 ms / 5q | 3.6 ms / 6q | 6.2 ms / 6q | 3.0 ms / 5q | 3.6 ms / 7q | 4.2 ms / 7q |
| `listing_with_switcher` | – | 40.5 ms / 8q | 167.2 ms / 12q | 1,041.9 ms / 8q | 2,258.8 ms / 10q | 208.0 ms / 8q | 1,538.2 ms / 6q | 1,257.1 ms / 6q | 166.7 ms / 6q | 131.9 ms / 6q | 994.3 ms / 6q | 129.5 ms / 6q | 121.0 ms / 7q | 139.1 ms / 7q | 55.4 ms / 6q | 39.3 ms / 9q | 38.9 ms / 9q |
| `render_page_full` | 1.8 ms / 0q | 1.6 ms / 0q | 1.9 ms / 0q | 1.9 ms / 0q | 1.8 ms / 0q | 2.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.9 ms / 0q | 1.8 ms / 0q | 2.8 ms / 0q | 2.7 ms / 0q | 2.0 ms / 0q | 8.5 ms / 0q | 1.8 ms / 0q | 1.9 ms / 0q | 2.7 ms / 0q |
| `render_page_partial` | 1.7 ms / 0q | 1.9 ms / 0q | 1.7 ms / 0q | 1.8 ms / 0q | 1.9 ms / 0q | 2.1 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 2.0 ms / 0q | 1.9 ms / 0q | 1.9 ms / 0q | 3.5 ms / 0q | 1.8 ms / 0q | 1.9 ms / 0q | 2.3 ms / 0q |
| `insert_post` | 5.0 ms / 32q | 5.9 ms / 36q | 162.2 ms / 42q | 5.7 ms / 34q | 6.4 ms / 36q | 220.0 ms / 41q | 5.4 ms / 32q | 5.7 ms / 35q | 5.8 ms / 35q | 6.1 ms / 36q | 5.5 ms / 35q | 5.7 ms / 36q | 6.7 ms / 41q | 7.3 ms / 42q | 5.3 ms / 32q | 6.2 ms / 37q | 7.0 ms / 37q |
| `create_translation` | – | 9.0 ms / 44q | 162.6 ms / 37q | 2.7 ms / 17q | 6.0 ms / 32q | 223.3 ms / 49q | 7.6 ms / 31q | 7.1 ms / 37q | 7.5 ms / 29q | 8.6 ms / 30q | 7.2 ms / 33q | 7.5 ms / 34q | 9.7 ms / 42q | 13.3 ms / 59q | 7.6 ms / 29q | 8.2 ms / 37q | 10.4 ms / 37q |
| `create_translation_no_save` | – | – | – | – | – | – | – | – | 0.3 ms / 2q | 0.5 ms / 3q | – | – | – | – | – | 1.3 ms / 8q | 1.5 ms / 8q |
| `update_shared` | – | 19.6 ms / 78q | 24.6 ms / 75q | 20.2 ms / 75q | 23.8 ms / 72q | 11.4 ms / 37q | 7.5 ms / 28q | 8.0 ms / 34q | 7.8 ms / 29q | 6.3 ms / 29q | 7.4 ms / 28q | 6.1 ms / 28q | 9.0 ms / 33q | 11.0 ms / 39q | 7.4 ms / 29q | 9.4 ms / 44q | 10.2 ms / 32q |

#### 500,000 posts, Redis (warm)

| Case | Monolingual | Column | Taxonomy | Custom table | Post meta | One post: blocks | One post: inline | One post: meta | One post: JSON | One post: JSON + index | One post: meta + blocks | One post: meta + blocks + index | qTrad (one post) | One post: meta + block bindings + index | WPGlobus (one post) | One post: translation rows + index | One post: translation rows by block + index |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `listing_all_languages` | 0.7 ms / 0q | 1.4 ms / 0q | 0.9 ms / 0q | 0.7 ms / 0q | 0.9 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.9 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.6 ms / 0q | 0.9 ms / 0q | 0.7 ms / 0q | 1.0 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q |
| `listing` | 0.7 ms / 0q | 1.7 ms / 0q | 1.1 ms / 0q | 0.7 ms / 0q | 0.9 ms / 0q | 1.0 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.9 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 1.1 ms / 0q | 0.8 ms / 0q | 1.1 ms / 0q | 1.2 ms / 0q | 1.2 ms / 0q |
| `listing_join` | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | 1.2 ms / 0q | 1.3 ms / 0q |
| `listing_no_count` | 0.8 ms / 0q | 1.7 ms / 0q | 1.0 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 1.0 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 1.1 ms / 0q | 1.2 ms / 0q |
| `listing_default` | 0.8 ms / 0q | 1.8 ms / 0q | 1.3 ms / 0q | 0.7 ms / 0q | 1.1 ms / 0q | 1.1 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.9 ms / 0q | 1.1 ms / 0q | 0.9 ms / 0q | 0.8 ms / 0q | 1.2 ms / 0q | 1.3 ms / 0q |
| `listing_page_50` | 0.7 ms / 0q | 1.7 ms / 0q | 1.0 ms / 0q | 0.9 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.7 ms / 0q | 0.7 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 1.1 ms / 0q | 0.9 ms / 0q | 1.1 ms / 0q | 1.3 ms / 0q | 1.3 ms / 0q |
| `admin_list` | 0.9 ms / 0q | 2.9 ms / 0q | 1.3 ms / 0q | 1.0 ms / 0q | 1.1 ms / 0q | 1.7 ms / 0q | 0.9 ms / 0q | 1.1 ms / 0q | 1.1 ms / 0q | 0.9 ms / 0q | 1.1 ms / 0q | 1.1 ms / 0q | 1.1 ms / 0q | 1.2 ms / 0q | 1.0 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q |
| `category` | 0.9 ms / 0q | 2.3 ms / 0q | 1.2 ms / 0q | 0.9 ms / 0q | 1.2 ms / 0q | 1.3 ms / 0q | 1.1 ms / 0q | 1.0 ms / 0q | 0.9 ms / 0q | 1.0 ms / 0q | 0.9 ms / 0q | 1.2 ms / 0q | 1.6 ms / 0q | 1.6 ms / 0q | 1.0 ms / 0q | 1.5 ms / 0q | 1.5 ms / 0q |
| `category_meta` | 1.1 ms / 0q | 2.0 ms / 0q | 1.3 ms / 0q | 1.0 ms / 0q | 1.4 ms / 0q | 1.3 ms / 0q | 1.0 ms / 0q | 1.0 ms / 0q | 1.1 ms / 0q | 1.0 ms / 0q | 1.3 ms / 0q | 1.0 ms / 0q | 1.6 ms / 0q | 1.4 ms / 0q | 1.5 ms / 0q | 1.5 ms / 0q | 1.5 ms / 0q |
| `search` | 0.7 ms / 0q | 2.2 ms / 0q | 1.1 ms / 0q | 0.7 ms / 0q | 0.9 ms / 0q | 1.4 ms / 0q | 1.1 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 1.2 ms / 0q | 1.1 ms / 0q | 1.2 ms / 0q | 1.3 ms / 0q | 1.5 ms / 0q |
| `counts_by_language` | 106.4 ms / 1q | 122.3 ms / 1q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 123.9 ms / 1q | 35.7 ms / 1q | 0.1 ms / 0q | 0.1 ms / 0q |
| `find_outdated` | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – | 0.2 ms / 1q | 0.4 ms / 1q |
| `translations_of_post` | – | 0.3 ms / 0q | 0.9 ms / 0q | 0.1 ms / 0q | 0.7 ms / 0q | 0.2 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.0 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q | 0.2 ms / 0q | 0.3 ms / 0q | 0.0 ms / 0q | 0.1 ms / 0q | 0.1 ms / 0q |
| `single_by_slug` | – | 0.6 ms / 0q | 0.7 ms / 0q | 0.5 ms / 0q | 0.6 ms / 0q | 0.7 ms / 0q | 0.5 ms / 0q | 0.7 ms / 0q | 0.5 ms / 0q | 0.5 ms / 0q | 0.5 ms / 0q | 0.5 ms / 0q | 2.0 ms / 2q | 0.8 ms / 0q | 0.5 ms / 0q | 0.6 ms / 0q | 0.6 ms / 0q |
| `load_long_posts` | – | 2.1 ms / 0q | 0.9 ms / 0q | 0.8 ms / 0q | 0.9 ms / 0q | 1.8 ms / 0q | 1.3 ms / 0q | 1.0 ms / 0q | 2.6 ms / 0q | 2.5 ms / 0q | 1.2 ms / 0q | 1.2 ms / 0q | 1.9 ms / 0q | 4.0 ms / 0q | 1.7 ms / 0q | 1.3 ms / 0q | 1.4 ms / 0q |
| `listing_with_switcher` | – | 2.8 ms / 0q | 3.1 ms / 0q | 1.3 ms / 0q | 2.4 ms / 0q | 1.9 ms / 0q | 1.1 ms / 0q | 1.2 ms / 0q | 0.8 ms / 0q | 0.9 ms / 0q | 0.8 ms / 0q | 0.8 ms / 0q | 2.0 ms / 0q | 2.4 ms / 0q | 0.8 ms / 0q | 1.7 ms / 0q | 1.8 ms / 0q |
| `render_page_full` | 1.9 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 2.8 ms / 0q | 1.7 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 2.8 ms / 0q | 2.6 ms / 0q | 1.9 ms / 0q | 8.4 ms / 0q | 1.7 ms / 0q | 1.7 ms / 0q | 2.8 ms / 0q |
| `render_page_partial` | 1.7 ms / 0q | 1.7 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 1.7 ms / 0q | 1.9 ms / 0q | 1.8 ms / 0q | 1.7 ms / 0q | 1.8 ms / 0q | 1.8 ms / 0q | 2.0 ms / 0q | 2.0 ms / 0q | 1.9 ms / 0q | 3.4 ms / 0q | 1.7 ms / 0q | 1.8 ms / 0q | 2.2 ms / 0q |
| `insert_post` | 8.3 ms / 31q | 11.5 ms / 35q | 168.0 ms / 41q | 8.5 ms / 33q | 9.9 ms / 35q | 228.8 ms / 40q | 9.3 ms / 31q | 8.7 ms / 34q | 13.6 ms / 34q | 10.3 ms / 35q | 10.3 ms / 34q | 11.9 ms / 35q | 11.2 ms / 40q | 10.6 ms / 41q | 8.8 ms / 31q | 9.1 ms / 36q | 11.1 ms / 36q |
| `create_translation` | – | 12.2 ms / 38q | 162.2 ms / 27q | 3.8 ms / 14q | 6.3 ms / 22q | 227.7 ms / 43q | 11.0 ms / 27q | 10.7 ms / 34q | 9.6 ms / 26q | 10.1 ms / 27q | 11.4 ms / 30q | 10.6 ms / 31q | 15.9 ms / 38q | 19.6 ms / 55q | 9.9 ms / 27q | 10.4 ms / 34q | 12.5 ms / 34q |
| `create_translation_no_save` | – | – | – | – | – | – | – | – | 0.2 ms / 1q | 0.4 ms / 2q | – | – | – | – | – | 1.8 ms / 7q | 2.1 ms / 7q |
| `update_shared` | – | 31.6 ms / 67q | 29.0 ms / 60q | 35.6 ms / 67q | 28.1 ms / 57q | 17.0 ms / 31q | 9.3 ms / 24q | 11.1 ms / 31q | 9.8 ms / 26q | 9.4 ms / 26q | 11.8 ms / 25q | 9.7 ms / 25q | 12.5 ms / 29q | 15.4 ms / 35q | 9.6 ms / 27q | 11.8 ms / 41q | 10.5 ms / 29q |

### Query plans (no persistent object cache)

#### 100,000 posts

| Case | Model | Main query | Plan |
|---|---|---:|---|
| `listing_all_languages` | mono | 31.9 ms | posts(ref type_status_date, 47684 rows, where+index) |
| `listing_all_languages` | lang | 31.82 ms | posts(ref type_status_date, 47187 rows, where+index) |
| `listing_all_languages` | taxonomy | 31.68 ms | posts(ref type_status_date, 47180 rows, where+index) |
| `listing_all_languages` | table | 31.67 ms | posts(ref type_status_date, 47558 rows, where+index) |
| `listing_all_languages` | postmeta | 32.02 ms | posts(ref type_status_date, 47306 rows, where+index) |
| `listing_all_languages` | onepost | 11.15 ms | posts(ref type_status_date, 13723 rows, where+index) |
| `listing_all_languages` | inline | 11.31 ms | posts(ref type_status_date, 13820 rows, where+index) |
| `listing_all_languages` | langmeta | 11.05 ms | posts(ref type_status_date, 15862 rows, where+index) |
| `listing_all_languages` | json | 10.7 ms | posts(ref type_status_date, 14490 rows, where+index) |
| `listing_all_languages` | jsonindex | 10.78 ms | posts(ref type_status_date, 14367 rows, where+index) |
| `listing_all_languages` | hybrid | 11.06 ms | posts(ref type_status_date, 14331 rows, where+index) |
| `listing_all_languages` | hybridindex | 11.06 ms | posts(ref type_status_date, 15059 rows, where+index) |
| `listing_all_languages` | qtrad | 11.02 ms | posts(ref type_status_date, 14262 rows, where+index) |
| `listing_all_languages` | multilingual | 11.11 ms | posts(ref type_status_date, 14678 rows, where+index) |
| `listing_all_languages` | wpglobus | 11.16 ms | posts(ref type_status_date, 14880 rows, where+index) |
| `listing_all_languages` | object | 11.04 ms | posts(ref type_status_date, 15904 rows, where+index) |
| `listing_all_languages` | objectblocks | 11.04 ms | posts(ref type_status_date, 15813 rows, where+index) |
| `listing` | mono | 31.72 ms | posts(ref type_status_date, 47684 rows, where+index) |
| `listing` | lang | 7.24 ms | posts(ref type_status_locale_date, 24104 rows, where+index) |
| `listing` | taxonomy | 33.15 ms | term_relationships(ref term_taxonomy_id, 33428 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing` | table | 184.97 ms | posts(ref type_status_date, 47558 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing` | postmeta | 426.94 ms | posts(ref type_status_date, 47306 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing` | onepost | 38.54 ms | posts(ref type_status_date, 13723 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing` | inline | 315.06 ms | posts(ALL no key, 27640 rows, filesort+where) |
| `listing` | langmeta | 240.39 ms | posts(ref type_status_date, 15862 rows, where+index) > bench_title(ref post_id, 4 rows, where) |
| `listing` | json | 35.8 ms | posts(ALL no key, 28980 rows, filesort+where) |
| `listing` | jsonindex | 27.68 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing` | hybrid | 187.75 ms | posts(ref type_status_date, 14331 rows, where+index) > bench_title(ref post_id, 3 rows, where) |
| `listing` | hybridindex | 27.81 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing` | qtrad | 20.94 ms | posts(ref type_status_date, 14262 rows, where+index) > qtrad_missing(ref PRIMARY, 31172 rows, where+index) |
| `listing` | multilingual | 27.71 ms | multilingual_locales(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing` | wpglobus | 11.24 ms | posts(ref type_status_date, 14880 rows, where+index) |
| `listing` | object | 7.35 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) |
| `listing` | objectblocks | 7.14 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) |
| `listing_join` | object | 23.03 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_join` | objectblocks | 23.53 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_no_count` | mono | 0.28 ms | posts(ref type_status_date, 47684 rows, where+index) |
| `listing_no_count` | lang | 0.32 ms | posts(ref type_status_locale_date, 24104 rows, where+index) |
| `listing_no_count` | taxonomy | 31.96 ms | term_relationships(ref term_taxonomy_id, 33428 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_no_count` | table | 0.61 ms | posts(ref type_status_date, 47558 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing_no_count` | postmeta | 425.18 ms | posts(ref type_status_date, 47306 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing_no_count` | onepost | 36.43 ms | posts(ref type_status_date, 13723 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_no_count` | inline | 0.65 ms | posts(range type_status_date, 13820 rows, where) |
| `listing_no_count` | langmeta | 0.55 ms | posts(ref type_status_date, 15862 rows, where+index) > bench_title(ref post_id, 4 rows, where) |
| `listing_no_count` | json | 0.38 ms | posts(range type_status_date, 14490 rows, where) |
| `listing_no_count` | jsonindex | 0.34 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_no_count` | hybrid | 0.52 ms | posts(ref type_status_date, 14331 rows, where+index) > bench_title(ref post_id, 3 rows, where) |
| `listing_no_count` | hybridindex | 0.37 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_no_count` | qtrad | 5.55 ms | posts(ref type_status_date, 14262 rows, where+index) > qtrad_missing(ref PRIMARY, 33778 rows, where+index) |
| `listing_no_count` | multilingual | 0.36 ms | multilingual_locales(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_no_count` | wpglobus | 0.29 ms | posts(ref type_status_date, 14880 rows, where+index) |
| `listing_no_count` | object | 0.3 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) |
| `listing_no_count` | objectblocks | 0.31 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) |
| `listing_default` | mono | 31.46 ms | posts(ref type_status_date, 47684 rows, where+index) |
| `listing_default` | lang | 12.71 ms | posts(range type_status_locale_date, 45891 rows, filesort+where+index) |
| `listing_default` | taxonomy | 111.08 ms | posts(ref type_status_date, 47180 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_default` | table | 185.28 ms | posts(ref type_status_date, 47558 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing_default` | postmeta | 428.25 ms | posts(ref type_status_date, 47306 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing_default` | onepost | 40.66 ms | posts(ref type_status_date, 13723 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_default` | inline | 31.83 ms | posts(ALL no key, 27640 rows, filesort+where) |
| `listing_default` | langmeta | 10.86 ms | posts(ref type_status_date, 15862 rows, where+index) |
| `listing_default` | json | 11.01 ms | posts(ref type_status_date, 14490 rows, where+index) |
| `listing_default` | jsonindex | 11.13 ms | posts(ref type_status_date, 14367 rows, where+index) |
| `listing_default` | hybrid | 11.18 ms | posts(ref type_status_date, 14331 rows, where+index) |
| `listing_default` | hybridindex | 10.82 ms | posts(ref type_status_date, 15059 rows, where+index) |
| `listing_default` | qtrad | 12.43 ms | posts(ref type_status_date, 14262 rows, where+index) > qtrad_missing(ref PRIMARY, 1 rows, where+index) |
| `listing_default` | multilingual | 47.6 ms | multilingual_locales(ref type_status_locale_date, 50306 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_default` | wpglobus | 10.98 ms | posts(ref type_status_date, 14880 rows, where+index) |
| `listing_default` | object | 14.02 ms | tost_l(ref type_status_locale_date, 50306 rows, where+index) |
| `listing_default` | objectblocks | 14.1 ms | tost_l(ref type_status_locale_date, 45392 rows, where+index) |
| `listing_page_50` | mono | 31.19 ms | posts(ref type_status_date, 47684 rows, where+index) |
| `listing_page_50` | lang | 7.45 ms | posts(ref type_status_locale_date, 24104 rows, where+index) |
| `listing_page_50` | taxonomy | 32.17 ms | term_relationships(ref term_taxonomy_id, 33428 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_page_50` | table | 183.02 ms | posts(ref type_status_date, 47558 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing_page_50` | postmeta | 423.71 ms | posts(ref type_status_date, 47306 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing_page_50` | onepost | 35.93 ms | posts(ref type_status_date, 13723 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_page_50` | inline | 321.34 ms | posts(ALL no key, 27640 rows, filesort+where) |
| `listing_page_50` | langmeta | 239.74 ms | posts(ref type_status_date, 15862 rows, where+index) > bench_title(ref post_id, 4 rows, where) |
| `listing_page_50` | json | 36.35 ms | posts(ALL no key, 28980 rows, filesort+where) |
| `listing_page_50` | jsonindex | 26.11 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_page_50` | hybrid | 187.53 ms | posts(ref type_status_date, 14331 rows, where+index) > bench_title(ref post_id, 3 rows, where) |
| `listing_page_50` | hybridindex | 26.55 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_page_50` | qtrad | 21.01 ms | posts(ref type_status_date, 14262 rows, where+index) > qtrad_missing(ref PRIMARY, 33778 rows, where+index) |
| `listing_page_50` | multilingual | 26.86 ms | multilingual_locales(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_page_50` | wpglobus | 11.07 ms | posts(ref type_status_date, 14880 rows, where+index) |
| `listing_page_50` | object | 7.28 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) |
| `listing_page_50` | objectblocks | 7.14 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) |
| `admin_list` | mono | 29.79 ms | posts(range type_status_date, 62759 rows, filesort+where+index) |
| `admin_list` | lang | 6.93 ms | posts(range type_status_locale_date, 27592 rows, filesort+where+index) |
| `admin_list` | taxonomy | 32.29 ms | term_relationships(ref term_taxonomy_id, 33428 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `admin_list` | table | 202.26 ms | posts(range type_status_date, 62633 rows, filesort+where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `admin_list` | postmeta | 470.98 ms | posts(range type_status_date, 62381 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `admin_list` | onepost | 40.02 ms | posts(range type_status_date, 16610 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `admin_list` | inline | 376.87 ms | posts(ref type_status_author, 16707 rows, filesort+where+index) |
| `admin_list` | langmeta | 260.76 ms | posts(range type_status_date, 18749 rows, filesort+where+index) > bench_title(ref post_id, 4 rows, where) |
| `admin_list` | json | 65.41 ms | posts(ref type_status_author, 17377 rows, filesort+where+index) |
| `admin_list` | jsonindex | 27.86 ms | bench_l(range type_status_locale_date, 25410 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `admin_list` | hybrid | 202.77 ms | posts(range type_status_date, 17218 rows, filesort+where+index) > bench_title(ref post_id, 3 rows, where) |
| `admin_list` | hybridindex | 27.93 ms | bench_l(range type_status_locale_date, 25410 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `admin_list` | qtrad | 21.11 ms | posts(range type_status_date, 17149 rows, filesort+where+index) > qtrad_missing(ref PRIMARY, 33778 rows, where+index) |
| `admin_list` | multilingual | 28.2 ms | multilingual_locales(range type_status_locale_date, 25410 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `admin_list` | wpglobus | 10.26 ms | posts(range type_status_date, 17767 rows, filesort+where+index) |
| `admin_list` | object | 7.23 ms | tost_l(range type_status_locale_date, 25410 rows, filesort+where+index) |
| `admin_list` | objectblocks | 6.89 ms | tost_l(range type_status_locale_date, 25410 rows, filesort+where+index) |
| `category` | mono | 6.38 ms | term_relationships(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | lang | 6.58 ms | term_relationships(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | taxonomy | 10.31 ms | tt1(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `category` | table | 13.79 ms | term_relationships(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > bench_t(eq_ref element, 1 rows, where+index) |
| `category` | postmeta | 25.09 ms | term_relationships(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category` | onepost | 5.19 ms | tt1(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `category` | inline | 15.42 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | langmeta | 14.65 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > bench_title(ref post_id, 4 rows, where) |
| `category` | json | 3.38 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | jsonindex | 4.96 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > bench_l(eq_ref PRIMARY, 1 rows, where) |
| `category` | hybrid | 12.55 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > bench_title(ref post_id, 3 rows, where) |
| `category` | hybridindex | 4.23 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > bench_l(eq_ref PRIMARY, 1 rows, where) |
| `category` | qtrad | 3.61 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > qtrad_missing(eq_ref PRIMARY, 1 rows, where+index) |
| `category` | multilingual | 5.14 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows) > multilingual_locales(eq_ref PRIMARY, 1 rows, where) |
| `category` | wpglobus | 2.69 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | object | 4.42 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > tost_l(eq_ref PRIMARY, 1 rows, where) |
| `category` | objectblocks | 4.4 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > tost_l(eq_ref PRIMARY, 1 rows, where) |
| `category_meta` | mono | 21.79 ms | term_relationships(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | lang | 10.13 ms | term_relationships(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | taxonomy | 13.67 ms | tt1(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > term_relationships(eq_ref PRIMARY, 1 rows, index) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | table | 17.77 ms | term_relationships(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > bench_t(eq_ref element, 1 rows, where+index) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | postmeta | 26.69 ms | term_relationships(ref term_taxonomy_id, 3513 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) > mt1(ref post_id, 1 rows, where) |
| `category_meta` | onepost | 11.58 ms | tt1(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > term_relationships(eq_ref PRIMARY, 1 rows, index) > postmeta(ref post_id, 3 rows, where) |
| `category_meta` | inline | 19.87 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 2 rows, where) |
| `category_meta` | langmeta | 17.37 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 4 rows, where) > bench_title(ref post_id, 4 rows, where) |
| `category_meta` | json | 6.41 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | jsonindex | 8.12 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > bench_l(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | hybrid | 14.63 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 3 rows, where) > bench_title(ref post_id, 3 rows, where) |
| `category_meta` | hybridindex | 12.16 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > bench_l(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 3 rows, where) |
| `category_meta` | qtrad | 8.55 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 2 rows, where) > qtrad_missing(eq_ref PRIMARY, 1 rows, where+index) |
| `category_meta` | multilingual | 13.27 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows) > multilingual_locales(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 4 rows, where) |
| `category_meta` | wpglobus | 7.68 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | object | 7.49 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > tost_l(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | objectblocks | 7.21 ms | term_relationships(ref term_taxonomy_id, 1187 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > tost_l(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `search` | mono | 396.82 ms | posts(ALL no key, 95369 rows, filesort+where) |
| `search` | lang | 397.78 ms | posts(ALL no key, 94374 rows, filesort+where) |
| `search` | taxonomy | 92.34 ms | term_relationships(ref term_taxonomy_id, 33428 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `search` | table | 602.63 ms | posts(ALL no key, 95117 rows, filesort+where) > bench_t(eq_ref element, 1 rows, where+index) |
| `search` | postmeta | 731.04 ms | posts(index PRIMARY, 94612 rows, filesort+temporary+where) > postmeta(ref post_id, 1 rows, where) |
| `search` | onepost | 207.67 ms | posts(index PRIMARY, 27447 rows, filesort+temporary+where) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `search` | inline | 444.54 ms | posts(ALL no key, 27640 rows, filesort+where) |
| `search` | langmeta | 649.24 ms | posts(ALL no key, 31724 rows, filesort+where) > bench_title(ref post_id, 4 rows, where) > bench_content(ref post_id, 4 rows, where) |
| `search` | json | 386.19 ms | posts(ALL no key, 28980 rows, filesort+where) |
| `search` | jsonindex | 270.13 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `search` | hybrid | 390.78 ms | posts(ALL no key, 28662 rows, filesort+where) > bench_title(ref post_id, 3 rows, where) |
| `search` | hybridindex | 90.46 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `search` | qtrad | 184.85 ms | posts(ALL no key, 28525 rows, filesort+where) > qtrad_missing(ref PRIMARY, 33778 rows, where+index) |
| `search` | multilingual | 479.59 ms | multilingual_locales(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) > multilingual_text(ALL no key, 299215 rows, where) > multilingual_status(ALL no key, 299215 rows, where) > multilingual_text(ALL no key, 299215 rows, where) > multilingual_status(ALL no key, 299215 rows, where) |
| `search` | wpglobus | 160.41 ms | posts(ALL no key, 29760 rows, filesort+where) |
| `counts_by_language` | mono | 21.86 ms | posts(ref type_status_author, 47684 rows, where+index) |
| `counts_by_language` | lang | 24.79 ms | posts(ref type_status_locale_date, 47187 rows, where+index) |
| `counts_by_language` | taxonomy | 196.52 ms | tt(ref taxonomy, 5 rows, filesort+temporary+index) > tr(ref term_taxonomy_id, 4 rows, index) > p(eq_ref PRIMARY, 1 rows, where) |
| `counts_by_language` | table | 227.09 ms | p(ref type_status_author, 47558 rows, filesort+temporary+where+index) > t(eq_ref element, 1 rows, index) |
| `counts_by_language` | postmeta | 585.17 ms | p(ref type_status_author, 47306 rows, filesort+temporary+where+index) > pm(ref post_id, 1 rows, where) |
| `counts_by_language` | onepost | 180.32 ms | tt(ref taxonomy, 5 rows, filesort+temporary+index) > tr(ref term_taxonomy_id, 1737 rows, index) > p(eq_ref PRIMARY, 1 rows, where) |
| `counts_by_language` | inline | 956.92 ms | posts(range type_status_date, 13820 rows, where) |
| `counts_by_language` | langmeta | 316.21 ms | p(ref type_status_author, 15862 rows, filesort+temporary+where+index) > pm(ref post_id, 4 rows, where) |
| `counts_by_language` | json | 105.85 ms | posts(range type_status_date, 14490 rows, where) |
| `counts_by_language` | jsonindex | 60.18 ms | post_locales(ref type_status_locale_date, 56268 rows, filesort+temporary+where+index) |
| `counts_by_language` | hybrid | 255.02 ms | p(ref type_status_author, 14331 rows, filesort+temporary+where+index) > pm(ref post_id, 3 rows, where) |
| `counts_by_language` | hybridindex | 60.16 ms | post_locales(ref type_status_locale_date, 47532 rows, filesort+temporary+where+index) |
| `counts_by_language` | qtrad | 21.14 ms | posts(ref type_status_date, 14262 rows, where+index) > qtrad_missing(ref PRIMARY, 33778 rows, where+index) |
| `counts_by_language` | multilingual | 25.14 ms | post_locales(ref type_status_locale_date, 56400 rows, where+index) |
| `counts_by_language` | wpglobus | 7.34 ms | posts(ref type_status_author, 14880 rows, where+index) |
| `counts_by_language` | object | 60.44 ms | post_locales(ref type_status_locale_date, 50388 rows, filesort+temporary+where+index) |
| `counts_by_language` | objectblocks | 59.98 ms | post_locales(ref type_status_locale_date, 47592 rows, filesort+temporary+where+index) |
| `single_by_slug` | onepost | 221.89 ms | posts(ref type_status_date, 13723 rows, filesort+temporary+where+index) > postmeta(ref post_id, 3 rows, where) |
| `single_by_slug` | inline | 148.89 ms | posts(ref type_status_date, 13820 rows, filesort+temporary+where+index) > postmeta(ref post_id, 2 rows, where) |
| `single_by_slug` | langmeta | 28.02 ms | postmeta(ref meta_key, 31316 rows, filesort+temporary+where) > posts(eq_ref PRIMARY, 1 rows, where) |
| `single_by_slug` | json | 52.73 ms | posts(range type_status_date, 14490 rows, where) |
| `single_by_slug` | jsonindex | 0.34 ms | bench_l(ref slug_locale, 1 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `single_by_slug` | hybrid | 215.23 ms | posts(ref type_status_date, 14331 rows, filesort+temporary+where+index) > postmeta(ref post_id, 3 rows, where) |
| `single_by_slug` | hybridindex | 0.37 ms | bench_l(ref slug_locale, 1 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `load_long_posts` | lang | 0.39 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | taxonomy | 0.34 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | table | 0.19 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | postmeta | 0.35 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | onepost | 0.34 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | inline | 0.37 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | langmeta | 0.3 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | json | 0.34 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | jsonindex | 0.35 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | hybrid | 0.37 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | hybridindex | 0.36 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | qtrad | 0.36 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | multilingual | 0.4 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | wpglobus | 0.36 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | object | 0.43 ms | tost_l(range PRIMARY, 10 rows, filesort+where) > posts(eq_ref PRIMARY, 1 rows, index) |
| `load_long_posts` | objectblocks | 0.41 ms | tost_l(range PRIMARY, 10 rows, filesort+where) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_with_switcher` | lang | 7.34 ms | posts(ref type_status_locale_date, 26100 rows, where+index) |
| `listing_with_switcher` | taxonomy | 32.48 ms | term_relationships(ref term_taxonomy_id, 33428 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_with_switcher` | table | 186.33 ms | posts(ref type_status_date, 47558 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing_with_switcher` | postmeta | 427.7 ms | posts(ref type_status_date, 47306 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing_with_switcher` | onepost | 36.29 ms | posts(ref type_status_date, 13723 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_with_switcher` | inline | 309.12 ms | posts(ALL no key, 27640 rows, filesort+where) |
| `listing_with_switcher` | langmeta | 241.16 ms | posts(ref type_status_date, 15862 rows, where+index) > bench_title(ref post_id, 4 rows, where) |
| `listing_with_switcher` | json | 34.93 ms | posts(ALL no key, 28980 rows, filesort+where) |
| `listing_with_switcher` | jsonindex | 26.05 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_with_switcher` | hybrid | 187.51 ms | posts(ref type_status_date, 14331 rows, where+index) > bench_title(ref post_id, 3 rows, where) |
| `listing_with_switcher` | hybridindex | 26.75 ms | bench_l(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_with_switcher` | qtrad | 20.72 ms | posts(ref type_status_date, 14262 rows, where+index) > qtrad_missing(ref PRIMARY, 33778 rows, where+index) |
| `listing_with_switcher` | multilingual | 26.82 ms | multilingual_locales(ref type_status_locale_date, 23936 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_with_switcher` | wpglobus | 11.11 ms | posts(ref type_status_date, 14880 rows, where+index) |
| `listing_with_switcher` | object | 7.23 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) |
| `listing_with_switcher` | objectblocks | 7.31 ms | tost_l(ref type_status_locale_date, 23936 rows, where+index) |

#### 500,000 posts

| Case | Model | Main query | Plan |
|---|---|---:|---|
| `listing_all_languages` | mono | 153.83 ms | posts(ref type_status_date, 236322 rows, where+index) |
| `listing_all_languages` | lang | 152.76 ms | posts(ref type_status_date, 239278 rows, where+index) |
| `listing_all_languages` | taxonomy | 153.55 ms | posts(ref type_status_date, 236322 rows, where+index) |
| `listing_all_languages` | table | 159.09 ms | posts(ref type_status_date, 236322 rows, where+index) |
| `listing_all_languages` | postmeta | 154.94 ms | posts(ref type_status_date, 236322 rows, where+index) |
| `listing_all_languages` | onepost | 52.99 ms | posts(ref type_status_date, 70461 rows, where+index) |
| `listing_all_languages` | inline | 52.83 ms | posts(ref type_status_date, 68582 rows, where+index) |
| `listing_all_languages` | langmeta | 52.84 ms | posts(ref type_status_date, 79222 rows, where+index) |
| `listing_all_languages` | json | 53.41 ms | posts(ref type_status_date, 73449 rows, where+index) |
| `listing_all_languages` | jsonindex | 53.69 ms | posts(ref type_status_date, 73449 rows, where+index) |
| `listing_all_languages` | hybrid | 53.57 ms | posts(ref type_status_date, 70461 rows, where+index) |
| `listing_all_languages` | hybridindex | 53.08 ms | posts(ref type_status_date, 70461 rows, where+index) |
| `listing_all_languages` | qtrad | 53.15 ms | posts(ref type_status_date, 69105 rows, where+index) |
| `listing_all_languages` | multilingual | 52.55 ms | posts(ref type_status_date, 72336 rows, where+index) |
| `listing_all_languages` | wpglobus | 53.22 ms | posts(ref type_status_date, 72060 rows, where+index) |
| `listing_all_languages` | object | 53.02 ms | posts(ref type_status_date, 79434 rows, where+index) |
| `listing_all_languages` | objectblocks | 52.37 ms | posts(ref type_status_date, 79038 rows, where+index) |
| `listing` | mono | 151.36 ms | posts(ref type_status_date, 236322 rows, where+index) |
| `listing` | lang | 35.47 ms | posts(ref type_status_locale_date, 117110 rows, where+index) |
| `listing` | taxonomy | 160.06 ms | term_relationships(ref term_taxonomy_id, 166384 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing` | table | 1114.3 ms | posts(ref type_status_date, 236322 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing` | postmeta | 2269.31 ms | posts(ref type_status_date, 236322 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing` | onepost | 201.94 ms | posts(ref type_status_date, 70461 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing` | inline | 1548.3 ms | posts(ALL no key, 137164 rows, filesort+where) |
| `listing` | langmeta | 1242.13 ms | posts(ref type_status_date, 79222 rows, where+index) > bench_title(ref post_id, 4 rows, where) |
| `listing` | json | 168.2 ms | posts(ALL no key, 146899 rows, filesort+where) |
| `listing` | jsonindex | 132.93 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing` | hybrid | 998.55 ms | posts(ref type_status_date, 70461 rows, where+index) > bench_title(ref post_id, 3 rows, where) |
| `listing` | hybridindex | 126.32 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing` | qtrad | 112.87 ms | posts(ref type_status_date, 69105 rows, where+index) > qtrad_missing(ref PRIMARY, 166670 rows, where+index) |
| `listing` | multilingual | 133.05 ms | multilingual_locales(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing` | wpglobus | 52.86 ms | posts(ref type_status_date, 72060 rows, where+index) |
| `listing` | object | 34.93 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) |
| `listing` | objectblocks | 34.25 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) |
| `listing_join` | object | 116.97 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_join` | objectblocks | 119.99 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_no_count` | mono | 0.3 ms | posts(ref type_status_date, 236322 rows, where+index) |
| `listing_no_count` | lang | 0.31 ms | posts(ref type_status_locale_date, 117110 rows, where+index) |
| `listing_no_count` | taxonomy | 161.36 ms | term_relationships(ref term_taxonomy_id, 166384 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_no_count` | table | 0.64 ms | posts(ref type_status_date, 236322 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing_no_count` | postmeta | 2329.7 ms | posts(ref type_status_date, 236322 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing_no_count` | onepost | 199.06 ms | posts(ref type_status_date, 70461 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_no_count` | inline | 0.51 ms | posts(range type_status_date, 68582 rows, where) |
| `listing_no_count` | langmeta | 0.55 ms | posts(ref type_status_date, 79222 rows, where+index) > bench_title(ref post_id, 4 rows, where) |
| `listing_no_count` | json | 0.28 ms | posts(range type_status_date, 73449 rows, where) |
| `listing_no_count` | jsonindex | 0.35 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_no_count` | hybrid | 0.49 ms | posts(ref type_status_date, 70461 rows, where+index) > bench_title(ref post_id, 3 rows, where) |
| `listing_no_count` | hybridindex | 0.36 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_no_count` | qtrad | 27.97 ms | posts(ref type_status_date, 69105 rows, where+index) > qtrad_missing(ref PRIMARY, 166670 rows, where+index) |
| `listing_no_count` | multilingual | 0.37 ms | multilingual_locales(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_no_count` | wpglobus | 0.3 ms | posts(ref type_status_date, 72060 rows, where+index) |
| `listing_no_count` | object | 0.29 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) |
| `listing_no_count` | objectblocks | 0.32 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) |
| `listing_default` | mono | 151.05 ms | posts(ref type_status_date, 236322 rows, where+index) |
| `listing_default` | lang | 59.45 ms | posts(range type_status_locale_date, 222561 rows, filesort+where+index) |
| `listing_default` | taxonomy | 591.85 ms | posts(ref type_status_date, 236322 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_default` | table | 1089.97 ms | posts(ref type_status_date, 236322 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing_default` | postmeta | 2328.02 ms | posts(ref type_status_date, 236322 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing_default` | onepost | 232.46 ms | posts(ref type_status_date, 70461 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_default` | inline | 145.28 ms | posts(ALL no key, 137164 rows, filesort+where) |
| `listing_default` | langmeta | 51.93 ms | posts(ref type_status_date, 79222 rows, where+index) |
| `listing_default` | json | 52.66 ms | posts(ref type_status_date, 73449 rows, where+index) |
| `listing_default` | jsonindex | 53.57 ms | posts(ref type_status_date, 73449 rows, where+index) |
| `listing_default` | hybrid | 52.5 ms | posts(ref type_status_date, 70461 rows, where+index) |
| `listing_default` | hybridindex | 52.76 ms | posts(ref type_status_date, 70461 rows, where+index) |
| `listing_default` | qtrad | 57.64 ms | posts(ref type_status_date, 69105 rows, where+index) > qtrad_missing(ref PRIMARY, 1 rows, where+index) |
| `listing_default` | multilingual | 239.85 ms | multilingual_locales(ref type_status_locale_date, 222050 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_default` | wpglobus | 52.11 ms | posts(ref type_status_date, 72060 rows, where+index) |
| `listing_default` | object | 68.18 ms | tost_l(ref type_status_locale_date, 193344 rows, where+index) |
| `listing_default` | objectblocks | 68.64 ms | tost_l(ref type_status_locale_date, 222050 rows, where+index) |
| `listing_page_50` | mono | 152.69 ms | posts(ref type_status_date, 236322 rows, where+index) |
| `listing_page_50` | lang | 34.64 ms | posts(ref type_status_locale_date, 117110 rows, where+index) |
| `listing_page_50` | taxonomy | 160.2 ms | term_relationships(ref term_taxonomy_id, 166384 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_page_50` | table | 1058.14 ms | posts(ref type_status_date, 236322 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing_page_50` | postmeta | 2259.47 ms | posts(ref type_status_date, 236322 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing_page_50` | onepost | 200.63 ms | posts(ref type_status_date, 70461 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_page_50` | inline | 1549.82 ms | posts(ALL no key, 137164 rows, filesort+where) |
| `listing_page_50` | langmeta | 1243.76 ms | posts(ref type_status_date, 79222 rows, where+index) > bench_title(ref post_id, 4 rows, where) |
| `listing_page_50` | json | 172.08 ms | posts(ALL no key, 146899 rows, filesort+where) |
| `listing_page_50` | jsonindex | 128.91 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_page_50` | hybrid | 998.25 ms | posts(ref type_status_date, 70461 rows, where+index) > bench_title(ref post_id, 3 rows, where) |
| `listing_page_50` | hybridindex | 128.01 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_page_50` | qtrad | 112.49 ms | posts(ref type_status_date, 69105 rows, where+index) > qtrad_missing(ref PRIMARY, 166670 rows, where+index) |
| `listing_page_50` | multilingual | 133.85 ms | multilingual_locales(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_page_50` | wpglobus | 52.29 ms | posts(ref type_status_date, 72060 rows, where+index) |
| `listing_page_50` | object | 34.79 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) |
| `listing_page_50` | objectblocks | 34.81 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) |
| `admin_list` | mono | 146.08 ms | posts(range type_status_date, 302600 rows, filesort+where+index) |
| `admin_list` | lang | 30.82 ms | posts(range type_status_locale_date, 129282 rows, filesort+where+index) |
| `admin_list` | taxonomy | 163.4 ms | term_relationships(ref term_taxonomy_id, 166384 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `admin_list` | table | 1188.75 ms | posts(range type_status_date, 302600 rows, filesort+where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `admin_list` | postmeta | 2536.99 ms | posts(range type_status_date, 302600 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `admin_list` | onepost | 223.97 ms | posts(range type_status_date, 96150 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `admin_list` | inline | 1862.63 ms | posts(ref type_status_author, 94267 rows, filesort+where+index) |
| `admin_list` | langmeta | 1366.64 ms | posts(range type_status_date, 104911 rows, filesort+where+index) > bench_title(ref post_id, 4 rows, where) |
| `admin_list` | json | 309.4 ms | posts(ref type_status_author, 99134 rows, filesort+where+index) |
| `admin_list` | jsonindex | 141.67 ms | bench_l(range type_status_locale_date, 129178 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `admin_list` | hybrid | 1086.5 ms | posts(range type_status_date, 96150 rows, filesort+where+index) > bench_title(ref post_id, 3 rows, where) |
| `admin_list` | hybridindex | 136.84 ms | bench_l(range type_status_locale_date, 129178 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `admin_list` | qtrad | 112.46 ms | posts(range type_status_date, 94794 rows, filesort+where+index) > qtrad_missing(ref PRIMARY, 166670 rows, where+index) |
| `admin_list` | multilingual | 148.94 ms | multilingual_locales(range type_status_locale_date, 129178 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `admin_list` | wpglobus | 49.1 ms | posts(range type_status_date, 97749 rows, filesort+where+index) |
| `admin_list` | object | 33.66 ms | tost_l(range type_status_locale_date, 129178 rows, filesort+where+index) |
| `admin_list` | objectblocks | 32.93 ms | tost_l(range type_status_locale_date, 129178 rows, filesort+where+index) |
| `category` | mono | 34.9 ms | term_relationships(ref term_taxonomy_id, 36316 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | lang | 34.14 ms | term_relationships(ref term_taxonomy_id, 36390 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | taxonomy | 52.86 ms | tt1(ref term_taxonomy_id, 32894 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `category` | table | 79.69 ms | term_relationships(ref term_taxonomy_id, 36316 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > bench_t(eq_ref element, 1 rows, where+index) |
| `category` | postmeta | 128.79 ms | term_relationships(ref term_taxonomy_id, 36390 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category` | onepost | 25.51 ms | tt1(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `category` | inline | 77.33 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | langmeta | 73.85 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > bench_title(ref post_id, 4 rows, where) |
| `category` | json | 18.02 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | jsonindex | 26.49 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > bench_l(eq_ref PRIMARY, 1 rows, where) |
| `category` | hybrid | 62.8 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > bench_title(ref post_id, 3 rows, where) |
| `category` | hybridindex | 24.85 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > bench_l(eq_ref PRIMARY, 1 rows, where) |
| `category` | qtrad | 19.11 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > qtrad_missing(eq_ref PRIMARY, 1 rows, where+index) |
| `category` | multilingual | 26.45 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows) > multilingual_locales(eq_ref PRIMARY, 1 rows, where) |
| `category` | wpglobus | 15.58 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `category` | object | 24.25 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > tost_l(eq_ref PRIMARY, 1 rows, where) |
| `category` | objectblocks | 24.79 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > tost_l(eq_ref PRIMARY, 1 rows, where) |
| `category_meta` | mono | 110.8 ms | term_relationships(ref term_taxonomy_id, 36316 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | lang | 49.14 ms | term_relationships(ref term_taxonomy_id, 36390 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | taxonomy | 70.16 ms | tt1(ref term_taxonomy_id, 32894 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > term_relationships(eq_ref PRIMARY, 1 rows, index) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | table | 98.55 ms | term_relationships(ref term_taxonomy_id, 36316 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > bench_t(eq_ref element, 1 rows, where+index) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | postmeta | 136.68 ms | term_relationships(ref term_taxonomy_id, 36390 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) > mt1(ref post_id, 1 rows, where) |
| `category_meta` | onepost | 59.94 ms | tt1(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > term_relationships(eq_ref PRIMARY, 1 rows, index) > postmeta(ref post_id, 3 rows, where) |
| `category_meta` | inline | 103.32 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 2 rows, where) |
| `category_meta` | langmeta | 89.31 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 4 rows, where) > bench_title(ref post_id, 4 rows, where) |
| `category_meta` | json | 34.71 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | jsonindex | 41.55 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > bench_l(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | hybrid | 74.57 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 3 rows, where) > bench_title(ref post_id, 3 rows, where) |
| `category_meta` | hybridindex | 57.92 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > bench_l(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 3 rows, where) |
| `category_meta` | qtrad | 47.03 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 2 rows, where) > qtrad_missing(eq_ref PRIMARY, 1 rows, where+index) |
| `category_meta` | multilingual | 69.19 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows) > multilingual_locales(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 4 rows, where) |
| `category_meta` | wpglobus | 44.07 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | object | 38.84 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > tost_l(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `category_meta` | objectblocks | 40.12 ms | term_relationships(ref term_taxonomy_id, 6008 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, index) > tost_l(eq_ref PRIMARY, 1 rows, where) > postmeta(ref post_id, 1 rows, where) |
| `search` | mono | 1971.35 ms | posts(ALL no key, 472644 rows, filesort+where) |
| `search` | lang | 1966.4 ms | posts(ALL no key, 478556 rows, filesort+where) |
| `search` | taxonomy | 455.98 ms | term_relationships(ref term_taxonomy_id, 166384 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `search` | table | 3282.2 ms | posts(ALL no key, 472644 rows, filesort+where) > bench_t(eq_ref element, 1 rows, where+index) |
| `search` | postmeta | 3794.79 ms | posts(index PRIMARY, 472644 rows, filesort+temporary+where) > postmeta(ref post_id, 1 rows, where) |
| `search` | onepost | 1060.33 ms | posts(index PRIMARY, 140922 rows, filesort+temporary+where) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `search` | inline | 2225.6 ms | posts(ALL no key, 137164 rows, filesort+where) |
| `search` | langmeta | 3366.27 ms | posts(ALL no key, 158445 rows, filesort+where) > bench_title(ref post_id, 4 rows, where) > bench_content(ref post_id, 4 rows, where) |
| `search` | json | 1907.46 ms | posts(ALL no key, 146899 rows, filesort+where) |
| `search` | jsonindex | 1339.51 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `search` | hybrid | 2010.52 ms | posts(ALL no key, 140922 rows, filesort+where) > bench_title(ref post_id, 3 rows, where) |
| `search` | hybridindex | 442.45 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `search` | qtrad | 977.96 ms | posts(ALL no key, 138211 rows, filesort+where) > qtrad_missing(ref PRIMARY, 166670 rows, where+index) |
| `search` | multilingual | 2397.99 ms | multilingual_locales(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) > multilingual_text(ALL no key, 1489826 rows, where) > multilingual_status(ALL no key, 1489826 rows, where) > multilingual_text(ALL no key, 1489826 rows, where) > multilingual_status(ALL no key, 1489826 rows, where) |
| `search` | wpglobus | 799.69 ms | posts(ALL no key, 144120 rows, filesort+where) |
| `counts_by_language` | mono | 106.2 ms | posts(ref type_status_author, 236322 rows, where+index) |
| `counts_by_language` | lang | 122.58 ms | posts(ref type_status_locale_date, 239278 rows, where+index) |
| `counts_by_language` | taxonomy | 996.59 ms | tt(ref taxonomy, 5 rows, filesort+temporary+index) > tr(ref term_taxonomy_id, 4 rows, index) > p(eq_ref PRIMARY, 1 rows, where) |
| `counts_by_language` | table | 1274.09 ms | p(ref type_status_author, 236322 rows, filesort+temporary+where+index) > t(eq_ref element, 1 rows, index) |
| `counts_by_language` | postmeta | 2986.15 ms | p(ref type_status_author, 236322 rows, filesort+temporary+where+index) > pm(ref post_id, 1 rows, where) |
| `counts_by_language` | onepost | 945.2 ms | tt(ref taxonomy, 5 rows, filesort+temporary+index) > tr(ref term_taxonomy_id, 11522 rows, index) > p(eq_ref PRIMARY, 1 rows, where) |
| `counts_by_language` | inline | 4729.75 ms | posts(range type_status_date, 68582 rows, where) |
| `counts_by_language` | langmeta | 1644.99 ms | p(ref type_status_author, 79222 rows, filesort+temporary+where+index) > pm(ref post_id, 4 rows, where) |
| `counts_by_language` | json | 536.35 ms | posts(range type_status_date, 73449 rows, where) |
| `counts_by_language` | jsonindex | 296.89 ms | post_locales(ref type_status_locale_date, 266547 rows, filesort+temporary+where+index) |
| `counts_by_language` | hybrid | 1341.94 ms | p(ref type_status_author, 70461 rows, filesort+temporary+where+index) > pm(ref post_id, 3 rows, where) |
| `counts_by_language` | hybridindex | 294.15 ms | post_locales(ref type_status_locale_date, 251651 rows, filesort+temporary+where+index) |
| `counts_by_language` | qtrad | 116.51 ms | posts(ref type_status_date, 69105 rows, where+index) > qtrad_missing(ref PRIMARY, 166670 rows, where+index) |
| `counts_by_language` | multilingual | 122.41 ms | post_locales(ref type_status_locale_date, 266912 rows, where+index) |
| `counts_by_language` | wpglobus | 36.21 ms | posts(ref type_status_author, 72060 rows, where+index) |
| `counts_by_language` | object | 295.79 ms | post_locales(ref type_status_locale_date, 193344 rows, filesort+temporary+where+index) |
| `counts_by_language` | objectblocks | 295.03 ms | post_locales(ref type_status_locale_date, 222892 rows, filesort+temporary+where+index) |
| `single_by_slug` | onepost | 1177.68 ms | posts(ref type_status_date, 70461 rows, filesort+temporary+where+index) > postmeta(ref post_id, 3 rows, where) |
| `single_by_slug` | inline | 854.63 ms | posts(ref type_status_date, 68582 rows, filesort+temporary+where+index) > postmeta(ref post_id, 2 rows, where) |
| `single_by_slug` | langmeta | 141.07 ms | postmeta(ref meta_key, 151374 rows, filesort+temporary+where) > posts(eq_ref PRIMARY, 1 rows, where) |
| `single_by_slug` | json | 260.27 ms | posts(range type_status_date, 73449 rows, where) |
| `single_by_slug` | jsonindex | 0.32 ms | bench_l(ref slug_locale, 1 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `single_by_slug` | hybrid | 1154.45 ms | posts(ref type_status_date, 70461 rows, filesort+temporary+where+index) > postmeta(ref post_id, 3 rows, where) |
| `single_by_slug` | hybridindex | 0.37 ms | bench_l(ref slug_locale, 1 rows, filesort+where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `load_long_posts` | lang | 0.38 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | taxonomy | 0.38 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | table | 0.38 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | postmeta | 0.38 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | onepost | 0.38 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | inline | 0.38 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | langmeta | 0.29 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | json | 0.36 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | jsonindex | 0.35 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | hybrid | 0.37 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | hybridindex | 0.37 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | qtrad | 0.36 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | multilingual | 0.39 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | wpglobus | 0.37 ms | posts(range PRIMARY, 10 rows, filesort+where) |
| `load_long_posts` | object | 0.41 ms | tost_l(range PRIMARY, 10 rows, filesort+where) > posts(eq_ref PRIMARY, 1 rows, index) |
| `load_long_posts` | objectblocks | 0.43 ms | tost_l(range PRIMARY, 10 rows, filesort+where) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_with_switcher` | lang | 35 ms | posts(ref type_status_locale_date, 117110 rows, where+index) |
| `listing_with_switcher` | taxonomy | 159.3 ms | term_relationships(ref term_taxonomy_id, 166384 rows, filesort+temporary+where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_with_switcher` | table | 1037.55 ms | posts(ref type_status_date, 236322 rows, where+index) > bench_t(eq_ref element, 1 rows, where+index) |
| `listing_with_switcher` | postmeta | 2250.91 ms | posts(ref type_status_date, 236322 rows, filesort+temporary+where+index) > postmeta(ref post_id, 1 rows, where) |
| `listing_with_switcher` | onepost | 202.9 ms | posts(ref type_status_date, 70461 rows, filesort+temporary+where+index) > term_relationships(eq_ref PRIMARY, 1 rows, index) |
| `listing_with_switcher` | inline | 1534.86 ms | posts(ALL no key, 137164 rows, filesort+where) |
| `listing_with_switcher` | langmeta | 1253.5 ms | posts(ref type_status_date, 79222 rows, where+index) > bench_title(ref post_id, 4 rows, where) |
| `listing_with_switcher` | json | 163.53 ms | posts(ALL no key, 146899 rows, filesort+where) |
| `listing_with_switcher` | jsonindex | 128.46 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_with_switcher` | hybrid | 991.01 ms | posts(ref type_status_date, 70461 rows, where+index) > bench_title(ref post_id, 3 rows, where) |
| `listing_with_switcher` | hybridindex | 126.03 ms | bench_l(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, index) |
| `listing_with_switcher` | qtrad | 116.11 ms | posts(ref type_status_date, 69105 rows, where+index) > qtrad_missing(ref PRIMARY, 166670 rows, where+index) |
| `listing_with_switcher` | multilingual | 133.18 ms | multilingual_locales(ref type_status_locale_date, 116546 rows, where+index) > posts(eq_ref PRIMARY, 1 rows, where) |
| `listing_with_switcher` | wpglobus | 52.17 ms | posts(ref type_status_date, 72060 rows, where+index) |
| `listing_with_switcher` | object | 34.84 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) |
| `listing_with_switcher` | objectblocks | 34.61 ms | tost_l(ref type_status_locale_date, 116546 rows, where+index) |
