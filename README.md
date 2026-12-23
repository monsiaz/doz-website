# doz-website

Static site of DOZ, a Lagree studio and coffee shop in Anglet: five HTML pages, a blog of generated articles and a small PHP page to edit the class schedule and the menus.

Page: https://doz-instantbrut.fr

## Input and output

- `index.html`, `lagree.html`, `coffee.html`, `blog.html`, `mentions-legales.html`: the pages
- `blog/articles_html/`: one HTML file per article, `blog/articles_list.csv`: the topic list
- `data/planning.json`, `data/menu_breakfast.json`, `data/menu_lunch.json`: the schedule and the menus
- `admin/index.php`: a password-protected form that rewrites the three JSON files
- `admin/config.yml`: a Decap CMS configuration for the same files
- `assets/`, `Visuels/`: photos, logos and characters of the brand

## Stack and requirements

- HTML, CSS and JavaScript, with Bootstrap 5.3 and Font Awesome 6 from CDNs. No build step.
- PHP 8.2 on the host for the admin page (`.ovhconfig`). GitHub Pages serves the same files without PHP.

## Run

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

The admin page needs PHP and a password hash kept outside the repository:

```bash
php -r "echo password_hash('your-password', PASSWORD_DEFAULT), PHP_EOL;"
```

Put the hash in the `DOZ_ADMIN_PASSWORD_HASH` environment variable, or in a `doz-admin-config.php` file one level above the web root (template: `admin/config.example.php`). Without a hash the page answers 503 and lets nobody in. `GUIDE_DEPLOYMENT.md` holds the deployment notes in French.

## Result

The site is online at https://doz-instantbrut.fr, and GitHub Pages publishes this repository at https://monsiaz.github.io/doz-website/.

## Limits

- GitHub Pages does not run PHP: there the admin page is served as source text and does nothing.
- The admin form has no CSRF token and no limit on login attempts.
- Blog articles are static files. A new article is added by hand to `blog.html`.

## Licence

No open-source licence. Texts, photos and brand visuals belong to DOZ.
