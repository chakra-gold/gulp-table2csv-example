gulp-table2csv-example
======================

Convert html tables to valid csv using gulp

Example project for the [gulp-table2csv](https://www.npmjs.com/package/gulp-table2csv) plugin: the sample pages in
`html/` are turned into `.csv` files, one per page, in a `csv` folder (see `gulpfile.js`).

## Recap (2014)

- **19 Feb 2014:** initial commit (README and MIT license) and, the same day, the example itself: `gulpfile.js`,
  `package.json` and three sample pages in `html/`.

**Status:** inactive, no commits since 19 Feb 2014. History in [`CHANGELOG.md`](CHANGELOG.md).

## Usage

```bash
$ sudo npm install -g gulp
$ npm install
$ gulp
```

| Task | What it does |
| --- | --- |
| `gulp html2csv` | converts every `html/**/*.html` once |
| `gulp watch` | runs `html2csv` again when a page changes |
| `gulp` | `html2csv` and then `watch` |

The project uses gulp 3 (`~3.5.2`) and `gulp-table2csv` `~1.0.0`. The `npm start` script in `package.json` points
to an `index.js` that is not in the repository.
