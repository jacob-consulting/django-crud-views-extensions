# Changelog

All notable changes to `django-crud-views-extensions` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.1] — 2026-12-09

### Changed
- Example app: loads Bootstrap 5.3.8 from the CDN and renders flash messages with `{% cv_messages %}`, like
  django-crud-views' own example, so `django-bootstrap5` is gone from the `dev` extra and the demo requirements.
  New tests pin that the custom `quick_assign` / `pick_assignee` actions need `change` on the team.

## [0.5.0] — 2026-12-09

### Changed
- **Breaking:** requires django-crud-views >= 1.0.0rc1 (was >= 0.29). The widget apps need no code changes; see the
  [django-crud-views 1.0 migration guide](https://django-crud-views.readthedocs.io/en/latest/migrating-1.0/) for
  your own project.
- Example app: the nested `task` ViewSet declares ancestor permissions for its custom `quick_assign` and
  `pick_assignee` actions (`change` on the team, like task update), uses the `"lg"` modal-size token, drops the
  removed `CRUD_VIEWS_OBJECT_DETAIL_ICONS_*` settings and prefixes its object-detail group icons (`fas:calendar`). `django-bootstrap5`, no longer pulled in by django-crud-views,
  is now listed in the `dev` extra and the demo requirements.

## [0.4.0] — 2026-11-21

### Added
- Typeahead skins read `--cv-*` CSS tokens (`--cv-secondary-color`, `--cv-body-bg`, `--cv-border-radius`,
  `--cv-border-color-translucent`, `--cv-highlight-bg`), so a theme maps one token set for crud_views and these
  extensions. See [CSS tokens](docs/reference/typeahead/skins.md#css-tokens).

### Fixed
- Every `--bs-*` reference in the typeahead skins now has a hard fallback: under Bootstrap forks that rename their
  properties (CoreUI) the select popup is no longer transparent and the match highlight follows the theme.
