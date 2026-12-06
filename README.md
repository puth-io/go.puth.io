# go.puth.io

The site behind the import paths `go.puth.io` and `go.puth.io/laravel`. `go get` asks
it where a module is, and the `go-import` meta tag of each page answers with the
repository and the directory. A person who opens a page is sent to the documentation.

It is served by GitHub Pages from a repository of its own, because a repository has one
custom domain and `puth-io/puth` uses `puth.io`. Copy a change here to that repository.

- `index.html` answers for `go.puth.io`, `laravel.html` for `go.puth.io/laravel`.
- Each module needs its own page with its own directory. A module that is found through
  the page of another one gets a tag name that the release does not push.
- A new module needs a page here, and its tag in `release-client-go` of `tag.yml`.
