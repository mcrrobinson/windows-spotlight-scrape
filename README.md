# windows-spotlight-scrape

Saves the metadata from Windows Spotlight images. It is a small Go scraper,
built on [colly](https://github.com/gocolly/colly), that walks the listing
pages of windows10spotlight.com and records the date, title and image URLs of
every picture it finds. It stores metadata only; it does not download the
images.

Each record has this shape:

```go
Date  string   `json:"date"`
Link  []string `json:"link"`
Title string   `json:"title"`
```

<img width="1291" alt="image" src="https://github.com/user-attachments/assets/da18f656-2729-4bdd-88e9-83813c0be80e" />

## How it works

`main.go` visits the home page and then `/page/2` up to `/page/607`. For each
`<article>` element on a page it reads:

- `Date` from the `.date` element,
- `Title` from the `.entry-title` element,
- `Link` from the image's `srcset` attribute, keeping every entry that starts
  with `http` (the different sizes of the same picture).

After each page the records are appended to `results.json` in the working
directory. `*.json` is in `.gitignore`, so the output is never committed.

## Running

Requires Go and network access to the site. The only third-party dependency is
`github.com/gocolly/colly` (the v1 import path).

The repository has no `go.mod`, so the dependency versions it was written
against are not recorded. With a module in place the program is started with:

```
go run main.go
```

A fresh `go mod init` followed by `go mod tidy` on a current Go toolchain
resolves colly v1.2.0 with up-to-date transitive dependencies, and that
combination did not compile when last tried (`undefined: glob.Glob` inside
colly). Expect to pin older dependency versions, or port the import to
`github.com/gocolly/colly/v2`, before it builds.

## Limitations

- The page count (607) is hard-coded to what the site had when this was
  written; it does not detect the real last page.
- `results.json` is not a valid JSON document as written. Each page's array is
  appended with its outer brackets removed and nothing separating it from the
  previous page, so the file needs wrapping in `[` `]` and commas adding
  between pages before it will parse. Running the program twice appends to the
  existing file.
- Requests are sent one after another with no delay or retry, and failed page
  visits are ignored.
- It depends on the site's markup at the time; it has not been re-run against
  the current site, so treat it as untested.
