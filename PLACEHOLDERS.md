# Kate Dawe site: placeholders to replace before launch

Find and replace these across **all** files (any code editor's "replace in files" works).

| Placeholder | Replace with | Where |
|---|---|---|
| `https://example.com` | Kate's real domain, e.g. `https://www.katedawe.com` | Schema, share tags, canonical links, robots.txt, sitemap.xml |
| `REPLACE-HANDLE` / `REPLACE-PAGE` | Instagram, TikTok and Facebook handles | Person schema (`sameAs`) on every page |
| `href="#"` in the socials list | Full profile links | Home page and contact page |
| `BOOK TITLE` | The real title | Book page title, schema and breadcrumbs |
| `book-one` (folder name) | A slug of the title, e.g. `the-primer` | Rename the folder, then replace `book-one` everywhere |
| `ISBN-PAPERBACK`, `ISBN-EBOOK` | Real ISBNs | Book schema |
| `YYYY-MM-DD` | Release date | Book schema |
| `"price": "0.00"`, `https://STORE-LINK` | Price and store links | Book schema `offers`, plus the Buy button |
| `PreOrder` | `InStock` once it's out | Book schema |
| `assets/cover.jpg`, `assets/kate.jpg`, `assets/share.jpg` | Add these images (share.jpg 1200x630) | Schema and share previews |

## When a placeholder page gets real content
1. Delete its `<meta name="robots" content="noindex">` line (it stops Google indexing half-empty pages).
2. Un-comment its line in `sitemap.xml`.

## Schema on each page
- Home: WebSite, Person (Kate), WebPage
- About: ProfilePage + Person, breadcrumbs
- Books: CollectionPage listing each Book, breadcrumbs (add BookSeries when there's a series)
- Book page: Book with paperback and ebook editions and offers, breadcrumbs
- Notes: Blog
- Notes post: BlogPosting (copy `notes/sample-post/` for each new post)
- Contact: ContactPage

Check with https://validator.schema.org and https://search.google.com/test/rich-results once live.
