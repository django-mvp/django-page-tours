# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

<!-- scriv-insert-here -->

## [v0.3.2] - 2026-12-28

### Changed

- The documentation is built with fairdm-docs at 05c0642 (its 0.0.4 release) and sphinx-daisyui 0.6.0

- A draft pull request, and one that changes only documentation or a release, no longer runs the test suite. A change to the code or its configuration still does. A failure of the tests on `main` opens an issue, and a lock file conflict between `main` and an open pull request is resolved automatically.

- mvp-shared 0.8.0 and the latest fairdm-docs are used for development and the documentation build.

## [v0.3.1] - 2026-12-14

### Changed

- Development and documentation use fairdm-docs 0.0.3, mvp-shared 0.7.0 and sphinx-daisyui 0.4.0.

## [v0.3.0] - 2026-11-12

### Added

- Translations of the tour, hint and checklist controls into German, Spanish, French, Italian, Dutch, Polish, Brazilian Portuguese, Russian, Turkish, Japanese, Korean and Simplified Chinese. A
  page served in one of those languages shows them translated with nothing to set up, and a
  project's own catalogue still wins.
- A `PAGE_TOURS_TEXT` setting that words every tour, set of hints and checklist on a site at once.
  Keyed by `"tour"`, `"hint"` or `"checklist"` and then by the name of the text, such as
  `nextBtnText`, `buttonText` or `title`, it gives the text a declaration leaves at the package's
  own. Text set on a step, hint, tour, hints or checklist still wins. The setting is read once,
  when the package is imported. The tour's progress text and the checklist's launcher progress text are now
  translatable like the other default texts.
- A checklist on a page. `Checklist`, `ChecklistItem` and `Offset` declare a panel of items, each
  of which starts a tour, opens a page or is ticked by the app or the visitor. A view or a context
  processor puts the checklist in the template context under `checklist`, and the page outputs it
  with `{{ checklist }}`. `dataclasses.replace(checklist, completed=...)` reports items done, an
  element marked `data-page-checklist-toggle` opens and closes the panel, and
  `PAGE_TOURS_OVERRIDES` replaces a checklist or an item's tour by name. To use it, add
  `checklist.iife.js` after `hints.iife.js` in your base template.
- Two parts to style, `launcher` and `item`, with the documented names `page-tour-launcher` and
  `page-tour-item`. They take classes from `PAGE_TOURS_CLASSES` and from an app's
  `page_tour_classes`.
- The remaining Driver.js 1.11.0 options that take a plain value. `Tour` and `TourStep` take
  `allowedElements`, a selector or a tuple of selectors for elements that stay usable while a step
  shows. `TourStep` takes `skipMissingElement=False`, which shows the step attached to nothing when
  its element is missing instead of skipping it, and `closeBtnLabel`, the close button's
  accessible name on that step.

### Changed

- System check messages and configuration errors are no longer marked for translation, so the
  English catalogue holds only text people see on the site: the controls of a tour, a hint and a
  checklist, and the app's name in the admin.
- **Breaking:** the element a tour renders is now `<script id="page-tours-tour">`, in place of
  `page-tour-steps`, and the Driver.js options and the steps are under `config`. Only the package's
  own script reads it.
- **Breaking:** `page_tours.tours.declared_tours()` and `tour_overrides()` are now
  `page_tours.driver.declarations()` and `declaration_overrides()`, and `resolve_override` moved to
  `page_tours.driver`. To upgrade, import them from there.
- **Breaking:** `Tour` and `TourStep` take keyword arguments only. To upgrade, write
  `Tour(name="dashboard", steps=[...])`, never positional arguments.
- **Breaking:** what a browser remembers of a seen tour has a new shape, so a browser that saw a
  tour before this release sees it once more.
- **Breaking:** Driver.js 1.11.0 is shipped in place of 1.10.2, under
  `page_tours/vendor/driver.js-1.11.0/`. To upgrade, change the path of the script in your base
  template to `{% static 'page_tours/vendor/driver.js-1.11.0/driver.js.iife.js' %}`. The release's
  hints and checklist builds are shipped beside it: `hints.iife.js`, `hints.css`,
  `checklist.iife.js` and `checklist.css`. sha256 of the archive `npm pack driver.js@1.11.0`
  downloads:
  `d30f1b74d5c7864112d456cbcb21f030f77d605b844d468b7a195f19c7442c2a`.
- **Breaking:** `advanceOnClick` on `Tour` and `TourStep` is now `advanceOn`, as Driver.js 1.11.0
  names it. It takes `False`, an event name or a tuple of event names. To upgrade, replace
  `advanceOnClick=True` with `advanceOn="click"`.
- `overlayClickBehavior` also takes `"none"`, so clicking the overlay does nothing.
- **Breaking:** `TourStep`'s `text` is now `description`, matching Driver.js. To upgrade, rename the
  argument: `TourStep(title="Welcome", text="Hello")` becomes
  `TourStep(title="Welcome", description="Hello")`.
- A step takes Driver.js's per-step options, under the names Driver.js gives them: `side`, `align`,
  `popoverClass`, `showButtons`, `disableButtons`, `showProgress`, `progressText`, `nextBtnText`,
  `prevBtnText`, `doneBtnText`, `disableActiveInteraction`, `advanceOn` and `waitForElement`. An
  option a step leaves out uses the tour's value.
- Titles and descriptions are passed to Driver.js as they are, so HTML in them renders. Never build
  one from a visitor's input.
- A step no longer refuses an empty title or description.
- **Breaking:** a page outputs its own tour with `{{ tour }}`, in place of `{% page_tour %}` in the
  base template. A `Tour` renders itself as the `<script type="application/json">` element the
  package's script plays it from, so `{{ tour }}` needs no tag library and Django does not escape
  it. A view puts the tour in its template context like any other value. A tour that
  `PAGE_TOURS_OVERRIDES` replaces renders the replacement, and one it turns off renders nothing.
  A tour still never plays over an error page, because the error page renders its own context.
  To upgrade:
  1. Include the package's stylesheet and scripts in your base template, and remove
     `{% load page_tours %}` and `{% page_tour %}`:

     ```django
     {% load static %}
     <link rel="stylesheet" href="{% static 'page_tours/page-tours.css' %}">
     <script src="{% static 'page_tours/vendor/driver.js-1.11.0/driver.js.iife.js' %}" defer></script>
     <script src="{% static 'page_tours/page-tours.js' %}" defer></script>
     ```

  2. Put `{{ tour }}` in the template of each page that has a tour, once.
  3. Move each class-based view's `tour` into its context: replace `tour = DASHBOARD_TOUR` with
     `extra_context = {"tour": DASHBOARD_TOUR}`, or add it in `get_context_data`, and replace
     `as_view(tour=...)` with `as_view(extra_context={"tour": ...})`. A function-based view that
     already passes `tour` to `render` needs no change.
- The package's script waits until the page is parsed before it looks for the tour, so
  `{{ tour }}` can sit anywhere in the page and the scripts can be loaded with or without
  `defer`. On a page with no tour it still does nothing, so a replay control written with
  `hidden` stays hidden.
- The script finds the package's stylesheet by its path, `page_tours/page-tours.`, before moving
  it to the start of `<head>`. The `data-page-tour-stylesheet` attribute is no longer needed.

- **Breaking:** a tour is named where it is declared, and the name is required:
  `Tour(name="dashboard", steps=[...])`. The name is what a browser remembers a seen tour by and
  what `PAGE_TOURS_OVERRIDES` is keyed by, in place of the dotted path of the view that declared
  the tour. Renaming or moving a view no longer brings its tour back, and the view's path is no
  longer in the page source. A reusable app names its tours `"<app_label>.<tour>"`.
- **Breaking:** every tour plays once more after upgrading, in every browser that had seen it,
  because what a browser remembered was stored under the old, view-based names.
- **Breaking:** the keys of `PAGE_TOURS_OVERRIDES` are tour names now. Replace each view path
  with the name the app gives its tour, such as `{"library.book": "myproject.tours.book_tour"}`.
  A replacement tour needs a name of its own too, and still plays under the name of the tour it
  replaces.
- `page_tours.W002` now warns about an override key that names no declared tour, rather than one
  that no routed view declares a tour under.
- **Breaking:** the `{% page_tour_replay %}` tag is removed. A replay control is now your own
  button with the `data-page-tour-replay` attribute, such as
  `<button type="button" class="btn" data-page-tour-replay>Show the tour</button>`, which the
  package's script makes start the tour. You place it on the pages that have a tour. The script
  also removes `hidden` from it, so a button in a template shared with pages that have no tour
  can carry `hidden` and stay hidden on those pages and with JavaScript off. To upgrade, replace
  each `{% page_tour_replay class="btn" %}Show the tour{% endpage_tour_replay %}` with that
  button, adding `hidden` if it sits in a shared template, and writing `aria-label` where you
  wrote `aria_label`.

### Added

- Hints: `Hints`, `Hint` and `Beacon` declare small markers on a page's elements that a visitor
  opens in any order, and `{{ hints }}` renders them. Each class takes Driver.js 1.11.0's hints
  options under Driver.js's names, and options that take a function are not available. A visitor
  dismisses a hint for good in their browser until the hints' version is raised. A page can carry
  hints and a tour. See <https://driverjs.com/docs/hints>.
- An element marked `data-page-hints-restore`, written `hidden`, becomes a control that shows the
  dismissed hints again. It is shown only on a page with hints.
- The beacon is a part of its own, `beacon`, with the class name `page-tour-beacon`, configured
  with `PAGE_TOURS_CLASSES` and `page_tour_classes` like the parts of a step. A hint's popover
  carries the parts of a tour step.
- Hints and tours share one namespace of names: `page_tours.W005` warns when two different
  declarations are given one name, and `PAGE_TOURS_OVERRIDES` replaces or turns off hints by name.
- A demo page, "Hints", shows hints and a tour on one page.
- `Tour` has a field for each Driver.js 1.11.0 configuration option that takes a plain value,
  named and defaulted as in Driver.js: `Tour(showProgress=True)`. Options that take a function are not available. See
  <https://driverjs.com/docs/configuration>.
- The labels of a tour's controls (`nextBtnText`, `prevBtnText`, `doneBtnText` and
  `closeBtnLabel`) can be set per tour. They still default to the translated strings, and a
  label you set is shown as markup, as Driver.js shows it (closes #38).
- System check `page_tours.W005` warns when tours with different steps are declared with one
  name, since they would share what a browser remembers.
- `page_tours.driver.declarations()` returns every tour and set of hints that exists, by name, so
  a project can find the names of an installed app's tours.
- A demo page, "Function view", shows a tour passed in a function-based view's context.

### Removed

- **Breaking:** the `{% page_tour %}` tag, the `page_tours` template tag library and its
  template, `page_tours/page_tour.html`.
- **Breaking:** the `tour` attribute of a class-based view, and `Tour.for_page`, which read it.
  Put the tour in the view's context instead.
- **Breaking:** `with_tour`. A function-based view passes its tour in the template context
  instead: `render(request, "dashboard.html", {"tour": DASHBOARD_TOUR})`.
- **Breaking:** `page_tours.tours.tour_id` and `page_tours.tours.declaring_view_name`, along with
  the rule that named a tour after the first class along a view's method resolution order to set
  `tour`.
- The system check `page_tours.W001`. The package no longer needs
  `django.template.context_processors.request`.

## [v0.2.0] - 2026-11-10

### Added

- A tour can be given a version, `Tour(version=2)`. A browser that saw another version of the tour
  plays it by itself once more, and is then quiet again. A tour without a version is at version 1,
  and tours seen before this release count as seen at version 1. Editing a tour without changing
  its version brings it back to nobody. The demo project has a page for a tour at a new version.
- A project can replace the tour of an installed app, or turn it off, with the
  `PAGE_TOURS_OVERRIDES` setting, which maps a tour's name to the dotted path of a `Tour` or to
  `None`. A mistake in the setting is refused when the project starts, and `page_tours.W002`
  warns about a key that names no tour. The demo project has a small library app whose tours
  it changes.
- Every part of a shown tour step has a documented class name, from `page-tour-box` to
  `page-tour-highlight`, so a site can style the tour from its own stylesheet.
- The `PAGE_TOURS_CLASSES` setting gives parts classes of your own, for every step of every tour.
  An empty string gives a part none.
- System checks `page_tours.W003`, for a part that does not exist, and `page_tours.W004`, for a
  value that is not a string of class names. A wrong entry is ignored when the page renders.
- A design system installed as an app can supply classes for the parts as defaults, with
  `page_tour_classes` on its `AppConfig`. The project's `PAGE_TOURS_CLASSES` replaces them part by
  part, and between apps the first in `INSTALLED_APPS` wins. The checks name the app an entry came
  from.
- A demo page, "Own look", shows a tour with a look of its own.

### Changed

- Driver.js's stylesheet is now imported into a cascade layer named `page-tours`, the lowest on
  the page. A site's rules outside any layer win over it whatever their order. A site's element
  rules, such as `button { ... }`, and a framework's layered reset now reach the tour's parts as
  they reach the rest of the page. Style the documented names to settle any of it.

## [v0.1.0] - 2026-11-10

### Added

- The package skeleton: an installable Django app with its test suite, CI and release flow.
- A demo project in `demo/` and the documentation site, with installation and contributing pages.
- A tour for a page: `Tour` and `TourStep` declare it, `tour` on a class-based view or
  `with_tour` on a function-based view attaches it, and `{% page_tour %}` in the base template
  plays it when the page opens. A mistake in a declared tour raises `ImproperlyConfigured`.
- A visitor can move through a tour with next, back and close. A step whose element is missing,
  hidden or named by an invalid selector is skipped, a tour with nothing to show does not play,
  and a tour that fails ends and leaves the page usable. With JavaScript off the page is
  unchanged.
- A tour page in the demo project, at `/tour/`, showing each kind of step.
- A tour plays by itself the first time a browser opens its page, and not again in that browser.
  Which tours a browser has seen is kept in its local storage only, per declaring view; a
  browser that blocks storage sees the tour on every visit.
- A replay control: `{% page_tour_replay %}` places a button, with your own content and
  attributes, that plays the page's tour again from its first step. It shows only on pages with
  a tour and only with JavaScript on.
- A tour declared with `autoplay=False` does not play by itself and plays only when a visitor
  uses a replay control. The demo project has a page for a tour that plays once and a page for
  one that plays only on request.
- Tours can be followed with the keyboard and a screen reader. When a tour ends, focus goes back
  to where it was before the tour started, at any step and however the tour ends.
- A tour's own controls (next, previous, done and the close button's label) are shown in the
  language the page is served in. The package ships an English catalogue for its strings in
  `page_tours/locale/en/`, which a project translates like the rest of its site.
- The system check `page_tours.W001` warns when the request context processor is missing.
- Driver.js 1.10.2 is shipped as a static file, so nothing is loaded from a CDN. sha256 of
  `driver.js.iife.js`: `541520f33f84cc5cf6696b421f705cc9efe2d72656b3b5cd7f72c22e6d7e17c0`; of
  `driver.css`: `ff1934a5a7ef3f50deb9266ba8945b3eb407ee10b97da12feda4b7c10055bf12`.
