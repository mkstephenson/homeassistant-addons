#### Breaking change: Legacy auth tokens are removed. See https://github.com/advplyr/audiobookshelf/discussions/4460 for details.

### Added

- New web client (See [audiobookshelf-client-react](https://github.com/audiobookshelf/audiobookshelf-client-react) repo)
  - New unified e-reader
  - Redesigned mini player and new fullscreen player
  - New light and black themes
  - More mobile-friendly
  - Better accessibility, including keyboard navigation and aria labels
  - Playlist and collection pages support grid and list view
  - Podcast latest page is infinite scroll
  - New library item edit modal (details, cover, chapters, match)
  - Podcast home page supports selecting episodes and running bulk actions

### Updated

- The server requires the React client to start (See the [readme](https://github.com/advplyr/audiobookshelf/blob/master/readme.md#run-from-source) to build your own)
- The user legacy API token has been removed. Use API keys instead
- `ROUTER_BASE_PATH` sets the base path for the server and the web client. The default is `/audiobookshelf`, the same as v2. Set `ROUTER_BASE_PATH=` to use no base path
- Links to Vue client pages, including bookmarks and the website links of existing RSS feeds, redirect to the matching pages

### Fixed

- Socket events sent only to users who can access them by @mikiher in #5848
- Server crash on logout when the cookie is invalid
- Library item cover endpoint serving a file that is not a supported image type
- Ebook cover extractor using a file whose extension is not a supported image type
- Local session sync not checking that the user can access the item's library
- Non-root users able to delete root API keys

### Internal

- Remove the Vue client by @mikiher in #5858 #5871
- Workflow to build, test, and publish Debian packages by @mikiher in #5781

**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v2.39.0...v3.0.0