# euisaq.github.io

The personal portfolio of **Isaque Alves**, a Business Analytics master's student at ISCTE in Lisbon.

**Live site:** [euisaq.github.io](https://euisaq.github.io)

The site is a gallery of data projects. It opens with a SQL query instead of a bio, and the projects underneath read like the query's results:

```sql
SELECT *
FROM projects
WHERE author = 'Isaque Alves'
ORDER BY started DESC;
```

## Projects

| Project | What it shows | Built with |
| --- | --- | --- |
| [Who emits the CO₂?](https://euisaq.github.io/world-in-numbers/) | An interactive world map and charts of CO₂ emissions per person by country, 1990–2024 | D3.js, Our World in Data |

Each project lives in its own folder with its data and a short write-up. New ones are added as they're finished.

## How the site is built

- **Plain files.** Hand-written HTML and CSS, with no framework and no build step.
- **Design.** A dark, minimal layout, set in Geist and Geist Mono from Google Fonts, with one blue accent.
- **Hosting.** Served for free by GitHub Pages straight from the `main` branch.

## Run it locally

```bash
git clone https://github.com/euisaq/euisaq.github.io.git
cd euisaq.github.io
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Contact

[LinkedIn](https://www.linkedin.com/in/isaque--alves/)
