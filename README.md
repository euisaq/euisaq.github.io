# euisaq.github.io

The personal portfolio of **Isaque Alves**, a Business Analytics master's student at ISCTE in Lisbon.

**Live site:** [euisaq.github.io](https://euisaq.github.io)

The site is a single gallery of data projects. It opens with a SQL query instead of a bio, and the project grid underneath reads like the query's results:

```sql
SELECT *
FROM projects
WHERE author = 'Isaque Alves'
ORDER BY started DESC;
```

## Projects

| Project | Question it answers | Tools | Status |
| --- | --- | --- | --- |
| [Sales pipeline analysis](https://github.com/euisaq/sales-pipeline-analysis) | Which deals close, how fast, and what slows them down? | SQL | Demo (synthetic data, to be replaced) |
| From messy sheet to dashboard | Turning a raw public dataset into a one-page view a manager can use | Excel | Soon |
| A world in numbers | What global development data says about where growth is happening | Tableau | Soon |
| Management report | A monthly performance report built the way a real team would read it | Power BI | Soon |
| Where data centers are rising | Capacity and investment trends from public sources, end to end | Python, Pandas | Soon |
| Is VDC worth it? | The business case for digital construction tools in data center builds | Python (master's thesis) | 2027 |

Each project gets its own repository with the code, the data source and a short write-up of what I found. Its card on the site will link straight to it as it ships.

## How the site is built

- **One file.** Everything is in `index.html`: hand-written HTML and CSS, with no framework, no build step and no JavaScript.
- **Design.** A dark, minimal layout, set in [Geist](https://vercel.com/font) and Geist Mono from Google Fonts, with one blue accent. It was prototyped on a design canvas first, then rebuilt as a standalone page.
- **Charts.** The project previews are drawn with plain CSS bars and inline SVG, so the page loads fast and stays sharp at any size.
- **Responsive.** The grid drops from two columns to one on phones, with no media-query juggling.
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
