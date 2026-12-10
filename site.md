---
title: "How the Days Out in Herts site works"
subtitle: "A beginner-friendly tour of site.html"
---

# The site's job

**Days Out in Herts** brings posts from several WordPress sites into one
browsable page.

- Visitors can filter posts by source site, category, recency window, and title
  keyword.
- Visitors can sort matching results by newest, oldest, or title (A-Z), and
  reset filters in one click.
- Visitors can switch between the standard card grid and a denser list while
  keeping their current filters and sort order.
- Each matching post appears as a card with a title, date, short description,
  and (when available) a photo.
- A theme toggle lets visitors switch between light and dark modes, and the
  choice is remembered.
- The same small nature-and-location SVG mark appears in the header and as the
  browser-tab favicon.
- A live results summary reports how many posts match and which filters are
  active.
- Visitors can save favourite posts and show only favourites using a dedicated
  toggle.
- Clicking **View Post** opens the action menu. The menu can show the locally
  stored post in the reader dialog or open the original post in a new tab.
- Favourites are stored in localStorage and restored on reload.
- Accessibility improvements include visible keyboard focus, skip-to-posts
  support, clearer labels, keyboard-operable post actions, and a dialog with a
  visible close button.
- A floating Go to Top button appears after scrolling and returns the visitor
  smoothly to the top.
- The page uses the visitor profile in `persona.md`: a Hertfordshire parent
  looking for family-friendly outdoor activities and some local fitness options.

The page is not a WordPress theme. It reads an exported dataset and builds a
small, separate browsing experience in the web browser.

# What happens when the page opens?

1. **HTML** creates the page areas: skip link, site header with Browse link and
  theme toggle, short introduction, status message, filter panel, results
  summary, card grid, and floating Go to Top button.
2. **CSS** sets the colours, spacing, responsive grid, and card appearance.
3. **JavaScript** restores saved theme preference and asks the `Loader` helper
  to prepare the data.
4. The helper loads data into an in-browser SQLite database; `curation.sql`
   applies editorial changes.
5. JavaScript runs SQL queries and turns the results into filter buttons and
   post cards.

In short:

```text
HTML structure + CSS styling
            ↓
JavaScript loads data → SQL selects posts → JavaScript draws the page
```

# The HTML page skeleton

In `<head>`, the page sets its title and mobile viewport, then loads:

- `sql.js`, which lets JavaScript run a SQLite database in the browser.
- The hosted `Loader` helper, which prepares the database and provides small
  display helpers.
- `starter.css`, which contains the main visual styles.

The `<body>` contains a few named placeholders:

```html
<a class="skip-link" href="#content">Skip to posts</a>
<header class="site-header">
  <a class="site-brand" href="#top">Days Out in Herts</a>
  <nav aria-label="Main navigation"><a href="#content">Browse</a></nav>
  <button id="theme-toggle">...</button>
</header>
<main id="main-content">
<section class="page-intro">...</section>
<div class="status-line" id="status-line">Loading...</div>
<section class="filter-section" aria-label="Discovery filters">
  <div class="filter-groups" id="filters"></div>
</section>
<section class="post-controls-section">Search, sort, favourites, and view controls</section>
<div id="results-summary" class="results-summary"></div>
<div id="content" class="grid"></div>
</main>
<button id="go-top-btn" class="go-top-btn">Top</button>
<dialog id="post-dialog">...<article id="post-reader"></article></dialog>
<div id="post-context-menu" role="menu">...</div>
```

JavaScript finds these elements by their `id` and fills them in. The extra
`<style>` block in the page adds image-specific rules on top of `starter.css`.
The header and main content share a centered maximum width of about 1,160px;
desktop content uses 24px side padding and narrow screens use 16px.
Typography uses shared size and line-height tokens for page headings, card
titles, body copy, and metadata. Long titles can wrap without clipping.

# Preparing the data

The first JavaScript state is:

```js
const state = {
  db: null,
  siteFilter: null,
  categoryFilters: new Set(),
  recentDays: null,
  titleSearch: '',
  sortBy: 'newest',
  siteTitleById: {},
  categoryLabelByKey: {},
  favorites: new Set(),
  showFavoritesOnly: false,
  postsByKey: new Map(),
  contextPostKey: null,
  contextTrigger: null
};
```

- `db` will hold the ready-to-query database.
- `siteFilter`, `categoryFilters`, `recentDays`, `titleSearch`, and `sortBy`
  remember the visitor's choices.
- `categoryFilters` stores selected site/term ID pairs so equal category names
  from different source sites stay distinct.
- `favorites` and `showFavoritesOnly` track saved posts and favourites-only
  mode.
- `compactView` tracks whether the results use the denser list layout.
- `postsByKey` maps each visible post's combined site/post ID to its database
  row, so card and context-menu actions can find the correct post.
- `contextPostKey` and `contextTrigger` track which post opened the context
  menu and which control should regain focus when it closes.
- `null` means “show all” for site/category/date filters.
- An empty `titleSearch` means no title keyword filtering.
- `siteTitleById` supports friendly site names in the results summary text.
- Favourites are loaded from localStorage key `favorite-posts` at startup.

Theme setup also runs before loading data:

- The app checks `localStorage` for `preferred-theme`.
- If nothing is stored yet, it falls back to the browser's color-scheme
  preference.
- Clicking the theme button flips light/dark mode and saves the new value.

Theme colors are shared CSS custom properties in `starter.css`: the light
palette uses warm off-white, forest green, charcoal, sage borders, and amber
highlights; `[data-theme='dark']` overrides those same tokens for dark green-gray
surfaces and lighter text. Primary buttons and active filter pills use the
green and `--primary-text` tokens, while `aria-pressed` communicates selection
without relying on color alone.

Page-level helpers also initialize:

- The Go to Top button appears only after roughly 300 pixels of scroll and
  scrolls to the top on click.
- Smooth scrolling is used unless the user prefers reduced motion.

`startApp()` calls `Loader.initializeDatabase()`. The expected helper creates
the database tables, loads the shared `site-cache.json` data, and tries to run
the nearby `curation.sql`. The page then reads the sites and categories from
the database before drawing the controls and posts.

# The data model and SQL

The page expects four related tables:

- **`sites`** — source website names and IDs.
- **`posts`** — titles, dates, descriptions, content, and visibility.
- **`terms`** — category and tag names.
- **`post_terms`** — connections between posts and terms.

The main query joins each post to its source site and excludes posts whose
`isPublic` value is not `1`:

```sql
SELECT p.title, p.date, p.excerpt, p.content, s.title AS site_title
FROM posts p
JOIN sites s ON s.site_id = p.site_id
WHERE p.isPublic = 1
ORDER BY p.date DESC
```

The real query also selects IDs and links, and adds optional filters. `ORDER BY`
puts newer dates first, assuming the stored date values sort consistently.

The optional filters currently include:

- Site filter: `p.site_id = ?`
- Category filter via `terms`/`post_terms` link table
- Recent filter: `datetime(p.date) >= datetime('now', ?)`
- Search across title, excerpt, and content using bound `instr()` terms.
  Case-insensitive mode is enabled by default; visitors can turn it off to match
  letter case exactly.
- Search phrases are highlighted in result titles and excerpts and throughout
  the sanitized content in the preview reader.
- When a search is active, the preview header counts matches in the reader and
  provides Previous/Next controls that wrap through them and center the active
  match.

Sorting is also dynamic:

- Newest first: `ORDER BY p.date DESC`
- Oldest first: `ORDER BY p.date ASC`
- Title A-Z: `ORDER BY LOWER(p.title) ASC`

# How the filters work

`renderFilters()` creates a multi-select source-site dropdown, a dependent category picker, and a date-range dropdown:

- **Site:** A checkbox dropdown for All sites or any combination of source sites. Selecting multiple sites includes posts from any selected source; the summary reports the selection count.
- **Categories:** A dependent dropdown picker of checkbox choices, grouped by source
  site when All sites is selected and limited to the chosen site otherwise.
  Multiple categories can be selected.
- **Date range:** A dropdown with Any time and recent windows (**Last 7 days**, **Last 14 days**,
  **Last 30 days**)

When a visitor changes a site, category, or date selection:

1. The handler updates the matching filter state.
2. Choosing a site refreshes the category choices and clears categories that
   belong to a different site.
3. The page runs the post query again.

Category choices are labelled native checkboxes grouped in fieldsets by source
site. Native selects and checked inputs expose their selected values to
assistive technologies.

The discovery filters have their own labelled groups. Selecting a site narrows
the category choices; with All sites selected, categories remain grouped by
their source site. Search, sort, Favorites only, Compact view, and Clear filters
sit in a separate post-controls toolbar.
On narrow screens, the groups stack and the search and sort controls each use
their own row; the action buttons wrap into two columns.

The controls row also includes:

- A title search input that filters results as the visitor types.
- A sort dropdown for newest/oldest/title ordering.
- A Favorites only toggle that filters results to bookmarked posts.
- A Compact view toggle that switches the results grid to shorter horizontal
  rows while retaining the current filters and sort order.
- A **Clear filters** button that resets site/category/date/title and turns off
  Favorites only.

`buildQuery()` adds a condition only when a filter has a value. The site and
category conditions can both apply, so a visitor can narrow results by both.
Selected categories match when a post has **any** selected term. The category
condition follows the post-to-term links and checks each site/term ID pair and
term kind; this keeps same-named or same-ID terms from different WordPress
sites distinct. If one or more site filters are active, results must come from
one of those sites and match at least one selected category.

Values supplied to the SQL query use `?` placeholders and a separate parameter
list, rather than being pasted into the SQL text.

The search input listens for `input` events and updates `state.titleSearch`
live. The case-insensitive checkbox updates `state.caseInsensitiveSearch` and
reruns the search. The sort dropdown listens for `change` events and updates
`state.sortBy`.

The Compact view button toggles a class on the results grid. CSS lays the same
posts out in shorter horizontal rows; filters, favourites, and sort order stay
as selected. Its `aria-pressed` value and label describe the current layout.

# Turning rows into cards

`renderPosts()` runs the SQL and converts its result into ordinary JavaScript
objects. For each post it:

- Looks for the first image in the post's HTML content.
- Shows a themed image placeholder when a post has no image or its image fails
  to load, including in Compact view.
- Uses the excerpt if it is non-empty; otherwise it removes HTML tags, tidies
  whitespace, and takes the first 160 characters.
- Adds the source site's name as a badge, formats the date, and creates an
`<article>` card with a **View Post** link to the original post. The link
opens in a new tab and only accepts HTTP or HTTPS URLs.
- Crops card images to a consistent 16:9 shape. The source badge is compact,
  while the title is prominent and the date and excerpt use muted styling.
- Shows a Save/Saved favourite button on each card.
- Shows the post's word count and an estimated reading time on cards and in the
  preview header. The estimate uses about 200 words per minute and falls back
  to the excerpt if stored content is missing.
- Adds a subtle **Today**, **Yesterday**, or days-ago badge to card dates for
  posts published within the last three calendar months.
- Shows every assigned category as a tag at the top-left of the card, opposite
  the Save control; posts without a category display “Uncategorised”.
- Keeps the favourite control at the top of the card and anchors **View Post**
  consistently along the bottom edge.
- Persists favourite changes to localStorage immediately.
- Filters out non-favourite rows before rendering when Favorites only is
  active.
- Renders matching cards in batches of 12 and adds the next batch when the
  visitor selects **Load more posts**. Newly loaded cards are appended; current
  filters and sort order remain in effect.
- Updates a summary line (for example `Showing 12 of 24 posts, filtered by ...`)
  above the card grid.
- Shows an empty-state panel if no posts match, with suggestions to clear
  filters, widen the date range, or relax keyword/site/category choices.
- Includes extra empty-state guidance to turn off Favorites only when active.

Text and image URLs are passed through `Loader.escapeHtml()` before being
inserted into HTML. Images use `loading="lazy"`, so the browser can wait to load
them until they are near the visible part of the page.

# Accessibility and navigation

The page now includes several practical accessibility improvements:

- A skip link at the top lets keyboard users jump directly to the posts area.
- Consistent `:focus-visible` styles make keyboard focus obvious for buttons,
  links, inputs, and selects.
- Results use three card columns above 900px, two columns from 600px to 900px,
  and one column below 600px. Search and sort stack on narrow screens, while
  filters wrap within their groups.
- Filter pills and primary controls have a 44px minimum height for easier
  pointer and touch use. Long titles and descriptions wrap inside cards.
- Filter controls use semantic buttons with descriptive labels and pressed
  states.
- Favorites toggle and per-card favourite buttons expose pressed state for
  assistive technologies.
- The theme toggle updates its label text to describe the next action.
- The empty-state clear action and other controls have descriptive labels.
- **View Post** is a regular link that opens the source in a new tab. Its
  right-click menu can also be opened with Shift+F10 or the keyboard context
  menu key; arrow keys move through menu actions, and Escape closes the menu.
- The menu's reading-preview action displays sanitized post HTML stored in the
  database. The dialog header keeps a **View Original Page** link for the full
  source page, a Save/Saved toggle, and a Copy link action with brief feedback.
  At the bottom of the reader, up to three posts from the same
  site or sharing a category provide another browsing path.
- The preview dialog fits within the viewport at desktop and phone sizes; long
  content scrolls inside the dialog's content area with a visible scrollbar.

# What curation changes

`curation.sql` changes the database view before the page queries it. For
example, it marks WordPress's default “About” posts and empty navigation pages
as not public. The page's `p.isPublic = 1` condition then leaves those items out
of both the cards and category counts.

This keeps content selection separate from presentation:

- **SQL curation** decides which records should be shown.
- **JavaScript** decides how selected records are displayed.
- **CSS** decides how that display looks.

The status line reports whether curation ran. If the SQL file has an error, the
page displays a warning but continues using the data it has. A more serious
loading error is caught and shown as a failure message.

# Assumptions and limitations

- The hosted `Loader` script and `sql.js` library are reachable, and the browser
  has JavaScript and internet access.
- The cache has the four expected tables and fields, with post/term links that
  include the source `site_id`.
- The page is served from a web server or hosting service so it can fetch the
  cache and `curation.sql`. Opening it directly as a `file://` URL may prevent
  those requests from working.
- Post content contains WordPress-style HTML. The image finder expects a
  double-quoted `src` on an `<img>` tag and uses only the first matching image.
- The preview dialog renders sanitized stored post content; the original page
  opens in a new tab if visitors need external links or content omitted by the
  sanitizer.
- Matching posts are displayed in batches of 12. The local SQLite query still
  retrieves the filtered rows before card rendering.
- Date filtering depends on parseable `posts.date` values in SQLite datetime
  comparisons.
- Title search uses SQL `LIKE` and wildcard matching; it is not full-text
  search/ranking.
- The Go to Top button appears only after a scroll threshold, so very short
  pages may never show it.
- Favourites depend on browser localStorage availability and are device/browser
  specific.
- Favorites only can show zero items if no saved posts match active filters.

# Change Log

- **Added a persistent light/dark theme toggle.** A header button switches
  between modes by setting a root `data-theme` attribute and stores the choice
  in `localStorage` as `preferred-theme`.
- **Refreshed shared theme tokens.** Light and dark palettes now share semantic
  background, surface, text, border, action, and accent variables; primary
  actions and active filters use green in both themes.
- **Added a recent-post window filter.** Visitors can choose Any time, Last 7
  days, Last 14 days, or Last 30 days. `buildQuery()` adds a SQLite datetime
  condition only when a recent window is selected.
- **Added live title keyword search.** A search input filters cards by post
  title using `p.title LIKE ?` with wildcard parameters.
- **Added per-site post counts in site filter buttons.** The site query now
  joins `sites` to public `posts` and shows counts next to each site label.
- **Added sort controls.** Visitors can switch between newest-first,
  oldest-first, and title A-Z ordering.
- **Added a one-click Clear filters action.** The new control resets site,
  category selections, date window, and title search together.
- **Grouped categories by source site and added multi-select.** Category
  buttons now retain their site and term IDs; selecting several matches posts
  with any selected category, and the site filter can narrow that set further.
- **Added live results summary text.** The page now reports match count and
  active filter labels above the card grid.
- **Added guided empty-state feedback.** When no results match, the page shows
  specific suggestions (including clear filters and wider date range).
- **Added batched post rendering.** The page initially renders 12 cards and
  appends the next batch with **Load more posts**, preserving active filters
  and sort order.
- **Added persistent favourites feature.** Visitors can save and unsave posts
  from each card, with data stored in localStorage under `favorite-posts`.
- **Added Favorites only view toggle.** Results can be restricted to saved
  posts, and this state is reflected in the results summary and empty-state
  guidance.
- **Improved accessibility across controls.** Added skip-to-posts navigation,
  visible keyboard focus styles, semantic filter buttons with pressed states,
  and clearer control labels.
- **Added a scroll-aware Go to Top button.** A floating button appears after
  scrolling and returns visitors to the top (with reduced-motion handling).
- **Added scroll progress indicators.** A slim top bar tracks page progress;
  the preview dialog tracks scrolling through its locally rendered post.
- **Rendered stored post content in the preview dialog.** Sanitized HTML from
  the local database displays instantly with the current theme, and the header
  links to the original page.
- **Added related posts to the preview reader.** Up to three public posts from
  the same source or sharing a category appear at the end of the content and
  open in the same dialog when selected.
- **Added reading actions to the preview header.** Readers can save or unsave
  the current post and copy its original URL, with a brief confirmation state.
- **Added a Compact view toggle.** Visitors can switch the same filtered posts
  between the standard card grid and a denser, responsive list layout.
- **Added direct post links and stored-content previews.** View Post opens a
  menu for reading the sanitized database content or opening the original page.

- **Excluded the `site1` source site from the public feed.** This editorial
  rule runs in `curation.sql` after the shared data cache is loaded: an
  `UPDATE posts SET isPublic = 0 WHERE site_id = 'site1'` statement marks every
  post from `site1` as not public. The exclusion happens in the in-browser
  SQLite database view before `site.html` builds its filter buttons and card
  feed. The source site's filter remains available, but its public post count
  is zero and selecting it displays no cards. This is an editorial decision
  that affects which content is shown; it does not delete or restructure the
  underlying cached WordPress data.

# Takeaway

`site.html` is a small data-driven web page: it loads a prepared dataset,
applies simple SQL rules, remembers filter choices in JavaScript, and renders
the matching content as HTML cards.

The main idea is to keep each job in its familiar place: **HTML for structure,
CSS for appearance, JavaScript for interaction, and SQL for selecting and
curating data.**

# Challenge 2: Build a site-based menu

**Goal:** Add a top menu with one heading per originating site and submenus for
that site's categories and tags.

**Start here:**

- The existing site buttons are built in `renderFilters()`. The `sites`,
  `terms`, and `post_terms` tables provide starting points for the menu data.
- A term's `kind` distinguishes a category from a tag. How could the menu make
  those two groups clear to visitors?
- The current category filter uses a term name. What extra information should a
  menu item retain so a term with the same name on another site is not confused
  with it?

**Before calling it finished:** Decide how submenus open and close on both
mouse and keyboard, and how the menu should fit on a narrow screen. Try to reuse
the current filtering behavior rather than creating a second, inconsistent
filtering system.

# Challenge 3: Add a taxonomy sidebar and full-post feed

**Goal:** Put categories and tags in a left column. Selecting one shows a
date-ordered sequence of full post contents in the main area.

**Start here:**

- Use the `terms` and `post_terms` relationship to work out which posts belong
  to a selected term.
- The current `buildQuery()` and `renderPosts()` already separate choosing
  posts from displaying them. Which parts could be extended for this view?
- Decide how selection should work when a term name appears on more than one
  site, and how the sidebar should show a term with no matching public posts.

**Before calling it finished:** Keep the sidebar usable on small screens, show
which term is selected, and consider what visitors see before selecting a term
or when no posts match. Full post bodies contain HTML too, so treat that content
carefully when displaying it.

# Summary

By completing this practical, you have:

- Learned why documentation is essential before making changes.
- Practiced using version control to track your edits.
- Collaborated with an AI assistant to keep your documentation up to date.
- Separated presentation (CSS, HTML) from behavior (JavaScript) and data (SQL).
- Made meaningful, observable changes to a real web page.

You now understand how small, well-documented changes build a maintainable
project.
