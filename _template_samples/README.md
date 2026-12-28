# Theme samples (not part of the live site)

These are the sample pages that came with the site theme (al-folio). They were taken off the live site on December 28, 2026 and kept here for reference, in case a format is useful later. The site build skips this whole folder, so nothing in it is published.

To see how each sample looks as a finished page, open the theme’s demo site at https://alshedivat.github.io/al-folio/

To bring a sample back, move its file from this folder to the original place in the table, then publish as usual.

| Sample                     | Files in this folder                             | Original place                        | Address on the site      |
| -------------------------- | ------------------------------------------------ | ------------------------------------- | ------------------------ |
| Blog posts (31)            | `_posts/`                                        | `_posts/`                             | `/blog/2024/...` etc.    |
| Blog front page            | `_pages/blog.md`                                 | `_pages/blog.md`                      | `/blog/`                 |
| Bookshelf                  | `_pages/books.md`, `_books/the_godfather.md`     | `_pages/books.md`, `_books/`          | `/books/`                |
| News items (3)             | `_pages/news.md`, `_news/`                       | `_pages/news.md`, `_news/`            | `/news/`                 |
| People (lab or group page) | `_pages/profiles.md`, `_pages/about_einstein.md` | `_pages/`                             | `/people/`               |
| Repositories               | `_pages/repositories.md`                         | `_pages/repositories.md`              | `/repositories/`         |
| Projects (card grid)       | `_pages/projects.md`, `_projects/`               | `_pages/projects.md`, `_projects/`    | `/projects/`             |
| Course pages (2)           | `_teachings/`                                    | `_teachings/`                         | `/teachings/...`         |
| Submenu example            | `_pages/dropdown.md`                             | `_pages/dropdown.md`                  | a dropdown in the menu   |

Things to know when bringing one back

- A page shows in the top menu only when the first lines of its file say `nav: true`. The samples say `nav: false`.
- The pictures and files the samples use were left where they were (`assets/img/1.jpg` to `12.jpg`, `assets/img/book_covers/`, `assets/jupyter/`, `assets/json/`, `assets/plotly/`, `assets/video/`, `assets/audio/`), so a sample works as soon as its file is moved back. One sample file is gone (`assets/pdf/example_pdf.pdf`), so the links to it in the posts will not open.
- The repositories page reads its list from `_data/repositories.yml`, which also stayed in place.
- The blog could also pull in posts from other sites. That setting (`external_sources` in `_config.yml`) is turned off. The theme’s sample feeds are still there as commented lines.
- The home page can show news items and recent posts. Both are switched off in `_pages/about.md` (`announcements` and `latest_posts`).
- The theme’s own help files (`QUICKSTART.md`, `CUSTOMIZE.md`, `INSTALL.md`, `FAQ.md`, `TROUBLESHOOTING.md`, `SEO.md`, `ANALYTICS.md`) are at the top level of the site folder. They are not published either.
