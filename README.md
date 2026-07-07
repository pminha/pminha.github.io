# pminha.github.io

Personal academic website built with [al-folio](https://github.com/alshedivat/al-folio), a Jekyll theme for academic homepages.

## Common Edits

- Home/about page: `_pages/about.md`
- Site-wide name, URL, blog settings, and feature toggles: `_config.yml`
- Social links: `_data/socials.yml`
- Publications: `_bibliography/papers.bib`
- Blog posts: `_posts/YYYY-MM-DD-title.md`
- Projects: `_projects/*.md`
- Profile photo: replace `assets/img/prof_pic.jpg` with a square JPG

## Local Preview

The al-folio docs recommend Docker for the most reproducible local setup:

```sh
docker compose pull
docker compose up
```

The site should then be available at `http://localhost:8080`.

If you use the local Ruby setup instead:

```sh
bundle install
bundle exec jekyll serve
```
