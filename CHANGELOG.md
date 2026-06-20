# Changelog

## 1.0.0-beta.1

First public beta release.

### Added

- Relationship summaries relative to a signed-in user's linked or favourite individual.
- Configurable public and tree-root reference-person fallbacks.
- Summary placement near the title, above the tabs or inside Facts and events.
- Relationship path links using the built-in webtrees Relationships chart.
- Optional relationship labels for close-relative and associate events.
- Responsive, theme-aware cards with an optional Potts teal-and-gold appearance.
- Public-reference validation, privacy-aware fallback calculations and browser diagnostics.

### Changed

- Renumbered the tested internal beta 35 build as the first public beta.

### Notes

- The internal development history is retained below for reference.

## 0.1.0-beta.35

### Fixed

- Detects Potts Modern when Use active theme colours is selected.
- Uses the module's teal-and-gold palette for Potts Modern instead of Bootstrap's default bright blue.
- Continues using active Bootstrap theme variables for Xenea, Clouds and other webtrees themes.

## 0.1.0-beta.34

### Added

- Adds a Card appearance setting with active-theme colours and Potts teal-and-gold options.
- Uses Bootstrap theme variables with safe fallbacks for broad webtrees theme compatibility.

### Security

- Makes fallback ancestor calculations respect the current visitor's webtrees access level.
- Skips private associated individuals when producing event relationship labels.

## 0.1.0-beta.33

### Changed

- Removes retired header-card code and settings left from the early proof of concept.
- Removes unused geometry-based placement functions from the beta 14 through beta 21 experiments.
- Removes obsolete CSS selectors while retaining the proven facts-table, title and tabs layouts.
- Reduces the module's browser payload without changing visible behaviour.

## 0.1.0-beta.32

### Changed

- Adds responsive styling for relationship summaries on phones and narrow screens.
- Makes the near-title summary span the mobile layout instead of sharing the title row.
- Reduces card spacing and icon size while preserving readable relationship text and links.
- Allows long names and relationships to wrap without overflowing.

## 0.1.0-beta.31

### Changed

- Detects relationship wording already rendered by webtrees for associated and close-relative events.
- Avoids adding duplicate labels when an associate already appears as an uncle, aunt or other relative.
- Retains fallback labels for themes and event types that do not show the relationship.

## 0.1.0-beta.30

### Changed

- Gives the no-relationship state a neutral grey visual treatment.
- Uses a question-mark icon instead of the confirmed-relationship arrows.
- Removes the relationship-card shadow when no connection was found.

## 0.1.0-beta.29

### Fixed

- Opens View relationship path using Find any relationship rather than the tree's ancestor-only chart preference.
- Requests the closest path so relationships by marriage, including in-laws, can be displayed.

## 0.1.0-beta.28

### Added

- Resolves the configured public-reference XREF to a name, lifespan and tree on the settings page.
- Shows whether the selected person is visible to signed-out visitors.
- Validates the XREF before saving and retains the previous valid reference when validation fails.

### Fixed

- Prevents a private individual from being used as the public visitor reference.

## 0.1.0-beta.27

### Changed

- Keeps the Relationship checkbox available for every relationship-summary placement.
- Labels summaries Relationship to you for a linked logged-in user.
- Labels public and favourite-reference summaries Relationship to followed by the reference person's name.

## 0.1.0-beta.26

### Fixed

- Restricts relationship-context output to the current request being an individual page.
- Stops a previously viewed individual's relationship banner from appearing on the home page via the HTTP referrer.
- Keeps support for pretty and legacy individual-page URLs.

## 0.1.0-beta.25

### Fixed

- Replaces the misleading connected message with No relationship could be found when calculation returns no relationship.
- Hides View relationship path when no relationship was found.
- Suppresses the relationship-context banner on the built-in webtrees Relationships chart page.

## 0.1.0-beta.24

### Added

- Adds an optional View relationship path link to the relationship summary.
- Uses the built-in webtrees Relationships chart and the tree's configured relationship preferences.
- Adds a settings option to show or hide the path link.

## 0.1.0-beta.23

### Changed

- Adds a dedicated compact layout for the Near individual page title position.
- Prevents the relationship card from stretching across the full height and width of the title grid.
- Keeps the compact card vertically centred beside the individual title.

## 0.1.0-beta.22

### Fixed

- Uses valid table markup for the relationship statement on the Facts and events tab.
- Inserts a dedicated table row with a cell spanning both fact columns.
- Leaves the native checkbox row and table layout unchanged.

## 0.1.0-beta.21

### Fixed

- Treats the native Facts and events control section as normal block flow rather than assuming it is flex-based.
- Keeps the checkbox labels inline and places the relationship statement directly beneath them.
- Prevents the statement from occupying an off-screen grid column.

## 0.1.0-beta.20

### Fixed

- Allows the existing Facts and events control section to wrap onto a second row.
- Places the relationship statement on that full-width second row instead of beyond the right edge of the panel.
- Prevents the hidden off-screen card from creating an oversized blank beige area.

## 0.1.0-beta.19

### Fixed

- Uses webtrees' existing full-width Facts and events control section without moving or resizing it.
- Adds the Relationship checkbox to the existing checkbox row.
- Adds the relationship statement as a full-width second row within the same control section.
- Removes the resize listener and repeated geometry calculations used by earlier layout attempts.

## 0.1.0-beta.18

### Fixed

- Fixes a JavaScript scope error in the facts-panel selector.
- Restores the Relationship checkbox and relationship statement while retaining the full-width filter layout.

## 0.1.0-beta.17

### Fixed

- Keeps the existing event controls inside their valid webtrees fact-layout container.
- Extends the controls and relationship summary visually across the facts panel without moving them into an incompatible table or grid parent.
- Restores the controls and summary when the beta 16 direct insertion caused them to disappear.

## 0.1.0-beta.16

### Fixed

- Selects the containing Facts and events root instead of the first ancestor that merely appears wider.
- Places the controls and relationship summary in a direct full-width child of the facts panel.
- Keeps the Relationship checkbox beside the existing event filters.

## 0.1.0-beta.15

### Fixed

- Further improved the Facts and events control-panel placement.
- Stretches the existing facts/events filter controls when webtrees has rendered them in the narrow left fact column.
- Stretches the relationship summary to the wider facts/events panel so it no longer behaves like a fact tile.
- Keeps the Relationship checkbox with the existing Associated events, Events of close relatives and Historic events controls.

## 0.1.0-beta.13

### Changed

- Changed the default facts-and-events placement so the relationship summary is inserted inside the same control panel as the Associated events, Events of close relatives and Historic events checkboxes.
- Improved filter-bar detection so the summary and Relationship checkbox are placed in the full-width control area rather than a narrow fact/event tile.
- Updated the summary position wording in settings to describe the default placement more accurately.

## 0.1.0-beta.11

### Changed

- Added a **Relationship summary position** setting so administrators can choose where the summary sentence appears.
- Improved the default facts-and-events placement so the relationship summary is inserted as a full-width panel, not as a narrow event tile.
- Improved selection of the webtrees facts/events filter bar so the **Relationship** checkbox is more likely to sit with **Associated events**, **Events of close relatives** and **Historic events**.
- Kept the individual-page top relationship card removed by default.

## 0.1.0-beta.10

### Changed

- Removed the individual-page header relationship card from page output.
- Improved the facts-and-events relationship summary so it is inserted across the main facts panel rather than as a narrow fact tile.
- Improved detection of the facts/events filter bar so the **Relationship** checkbox sits with the existing filter checkboxes.
- Removed the header-card display controls from the settings page to keep the module focused on the facts/events panel summary.

## 0.1.0-beta.9

### Changed

- Restyled the facts-and-events relationship summary so it spans the facts panel instead of appearing as a narrow fact tile.
- Added a clearer summary layout with a small icon, heading and relationship sentence.
- Changed relationship summary wording to replace hyphens and underscores with spaces, for example `paternal grandmother`.
- Shortened the visitor checkbox label from `Relationship summary` to `Relationship` so it fits better beside the existing facts/events filters.

## 0.1.0-beta.8

### Added

- Added an optional relationship summary at the top of the facts and events panel.
- Added a visitor checkbox beside the existing facts/events filter checkboxes to show or hide the relationship summary.
- Added a settings option to enable or disable the facts-panel relationship summary.
- Added wording such as `John Maxwell Duthie is your 2nd cousin.` for the new summary panel.

## 0.1.0-beta.7

### Changed

- Softened the individual-page card wording by removing forced uppercase styling from the heading.
- Added an optional details expander to the relationship card showing the reference person, current person and reference mode used for the calculation.
- Added a new setting to place the relationship card near the page title, above the individual page tabs or turn it off.
- Suppressed extra close-relative relationship labels when the webtrees event title already includes the relationship, such as `Marriage of a brother`.

## 0.1.0-beta.6

### Changed

- Changed compact close-relative and associate event labels from `Relationship: maternal-grandfather` to cleaner labels such as `Maternal grandfather`.
- Added a late tidy pass so relationship labels are moved above Potts Fact Ages labels if the age labels load after this module.
- Improved fact/event tile label spacing and centring.

## 0.1.0-beta.5

### Fixed

- Avoided broad page/container matches when placing relationship labels on fact/event tiles.
- Reduced incorrect labels being placed on the first visible fact tile.
- Improved label insertion so relationship labels appear near the title and before existing age labels or edit controls where possible.
- Added extra exclusions for sidebars, family navigator panels and page navigation areas.

## 0.1.0-beta.4

### Fixed

- Tightened close-relative and associate event matching so relationship labels are not added to ordinary personal facts such as the viewed person's own birth.
- Reduced duplicate relationship labels by giving each generated label a stable row key.
- Improved placement so event relationship labels favour the left fact/event title tile rather than the right-hand details column.
- Updated browser diagnostics to count inserted relationship labels more reliably.

## 0.1.0-beta.3

### Fixed

- Added a container-based request fallback for pages where the global `request()` helper is unavailable.
- Improved diagnostics when the module cannot access the current webtrees request.

## 0.1.0-beta.2

### Fixed

- Improved detection of the current webtrees tree and individual on pretty URLs.
- Added multiple fallbacks for resolving the current tree from webtrees services.
- Added better diagnostics when the module cannot identify the individual page.

## 0.1.0-beta.1

Initial beta release.

### Added

- Individual-page relationship card.
- Reference person selection using logged-in account individual, favourite individual, public reference XREF or tree root fallback.
- Relationship calculation using webtrees close relationship names where available.
- Simple fallback for bloodline relationships, including ancestors, descendants, aunts, uncles, nieces, nephews and cousins.
- Experimental close-relative and associate event relationship labels.
- Settings page with navigation buttons.
- Browser console diagnostics via `window.pottsRelationshipContextStatus`.
