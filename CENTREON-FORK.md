# Centreon draw.io Fork — Changes vs Upstream

This document describes all Centreon-specific changes compared to upstream draw.io `v20.5.3`.

The fork embeds the draw.io diagram editor inside Centreon's map application
(centreon-map4-web-client). The editor runs in an iframe, and all communication
with the parent Centreon application uses `window.postMessage`.

To see the full diff: `git diff -w v20.5.3 -- src/main/webapp/js/ ':!*.min.js'`

## Table of Contents

- [UI Customization](#ui-customization)
- [Centreon-Specific Features](#centreon-specific-features)
- [Editor Behavior Changes](#editor-behavior-changes)
- [Key Design Patterns](#key-design-patterns)

---

## UI Customization

Changes that remove or modify draw.io UI elements irrelevant to Centreon's
embedded context.

### `src/main/webapp/js/diagramly/Dialogs.js` (-213 lines)

Removed cloud storage dialogs (Google Drive, GitHub, OneDrive, etc.). Centreon
handles diagram persistence itself through postMessage IPC — these dialogs would
show non-functional options.

Specifically removed:

- `sysFontRadio` input element (system fonts radio button in font dialog)
- Entire Google Fonts section (radio button, font name input, URL input, preview)
- The font dialog now only shows system fonts, since Google Fonts requires
  external network access that may not be available in Centreon deployments.

### `src/main/webapp/js/diagramly/Menus.js` (~24 lines)

Removed menu items for cloud storage, collaboration, and sharing features that
are managed by Centreon's platform and irrelevant to the embedded editor.

#### Exit flow rework

The `exit` action was rewritten to use page-level unsaved tracking instead of
the global `editor.modified` flag. On exit:

1. Counts pages where `page.getSaved() === 'false'`
2. If all pages are saved → exits immediately
3. Otherwise → shows a confirm dialog with "Save and Exit" / "Proceed" (discard)

The `save` handler no longer resets `editor.modified = false` after postMessage
(handled via `urlParams['keepmodified'] = '1'`).

#### Font dialog height

Reduced the font dialog height from 180 to 100 when `Editor.enableWebFonts` is
false, since the Google Fonts section is removed (see Dialogs.js).

### `src/main/webapp/js/diagramly/Minimal.js` (~320 lines)

Tailored the "min" theme (compact layout) toolbar:

- Removed sharing, external storage, and template insertion items
- Kept the Shapes and Format panels that Centreon's map editor uses, docked on
  the sides (see `CentreonDock` below)
- Preserved page tab container styling (`tabContainer.style.right = '70px'`)
  to make room for the zoom level indicator

### `src/main/webapp/js/grapheditor/Toolbar.js` (~15 lines)

Removed fill/stroke color pickers from the toolbar. Centreon manages cell
appearance through its own `editCentreonStyle` dialog, not raw draw.io style
properties. Exposing these in the toolbar would bypass Centreon's validation.

### `src/main/webapp/js/grapheditor/Sidebar.js` (~36 lines)

Reduced and reordered shape palette groups. Standard draw.io stencil libraries
are mostly irrelevant since shapes come from Centreon's resource catalog.

### `src/main/webapp/js/diagramly/sidebar/Sidebar.js` (~2 lines)

Minor palette visibility toggle (hiding search or basic shapes palette that
Centreon does not need).

---

## Centreon-Specific Features

### Name tag style (`TAG`)

Resources and containers can use a name tag: a status bar on the left and the
label inside. The `centreonTag` shape is in `grapheditor/Shapes.js`; its size
rules (130 x 32 by default, 20 at least, no maximum width) and its default
colors are in `grapheditor/Graph.js`.

### Styles drawn with an image of the module

Any other style is an image of the Centreon module with the name of the element
below. The `centreonImage` shape in `grapheditor/Shapes.js` draws
`editor/<style in lowercase>.svg`. The first size comes with the
`setStyleProperties` message (`size`, 200 x 40 by default); the minimum is 20
(`grapheditor/Graph.js`). A new image needs no change here.

### `src/main/webapp/js/grapheditor/Actions.js` (+270 lines)

The largest and most functionally rich changed file. Defines how draw.io actions
interact with Centreon's backend.

#### `editData` action override

Upstream draw.io's `editData` opens a dialog for editing raw XML attributes on a
cell. Centreon replaces this completely. Instead of showing a dialog, it:

1. Reads cell attributes from the underlying XML node, filtered by cell type:
   - For RESOURCE: reads `modelId`, `type`, `style`, `label`, `resourceId`
   - For LINK: reads `linkType`, `modelId`, `label`, etc.
2. Packages them as JSON and calls:
   ```javascript
   parent.postMessage(
     JSON.stringify({
       mxObject: cellAttributes,
       mxStyle: cell.getStyle(),
       event: "setShowWizardShapeProperties",
     }),
     "*",
   );
   ```
3. Centreon's React frontend opens its own resource-linking wizard.

The reason: Centreon cells need Centreon-specific properties (`modelId` linking
to a backend resource, `viewId` linking to a map page) that the generic XML
editor would expose in a confusing raw format.

#### `editCentreonStyle` action (new)

Changes the style of several elements at once; for a single one, `editData` is
enough.

Sends the style of the selected cells to the parent via `postMessage` with event
`'setCentreonStyle'`. The parent then shows its own style-picker UI.

#### `createMapFromContainer` action (new)

Reads CONTAINER cell properties and sends them to the parent with event
`'createMapFromContainer'`. Allows the Centreon UI to create a new map linked to
an existing CONTAINER cell on the diagram.

#### `editContent` action override

Checks if a CONTAINER cell has both `viewId` and a non-empty `label`, then opens
its map with `enterContainer` (see "Path of the containers"): the tab of the map
is selected when it is already open, otherwise the event
`'createDrawioPageFromContainer'` is sent to the parent. This enables Centreon's
"drill-down" navigation where clicking a CONTAINER opens a dedicated sub-map
page.

#### `pasteHere` and `duplicate` action overrides

Both clear `modelId=""` on pasted/duplicated cells so they do not claim to be
linked to a backend resource. For CONTAINER cells, they also move `viewId` to
`sourceViewId` (preserving the reference to the original map) while removing
`viewId` so the duplicate does not claim ownership of that map view.

The reason: if a user copies a cell that represents a router, the copy should
not also claim to represent the same router — it needs to be re-linked via the
wizard.

#### `deleteCells` helper (pre-delete hook)

Before any vertex is deleted, finds all connected edges and marks them as dashed
(`graph.setCellStyles(mxConstants.STYLE_DASHED, '1', edges)`). This is part of
the dashed edge semantics: dashed = "this connection involves an unresolved
resource".

### `src/main/webapp/js/grapheditor/Graph.js` (+403 lines)

#### Selection listener for WEATHER and GEOMETRIC styles

On every selection change:

- If a cell has `style === 'WEATHER'` and no overlay yet → calls
  `addWeatherIconToResource(cell)` to show the weather icon
- If a cell previously had WEATHER style but no longer does → calls
  `removeWeatherIconToResource(cell)` to remove the overlay
- If a cell has `style === 'GEOMETRIC'` and width > 84 → resets its size to
  20×20 (GEOMETRIC shapes are small geometry primitives)
- For connected edges: if selected vertex has `isDataAddedToEdge` or
  `linkType === 'SIMPLE'`, restores `dashed=0` on those edges

#### `duplicateCells` override

Sets `clones[i].setAttribute('modelId', "")` so duplicated cells do not
inherit the backend resource link.

#### `isDataAddedToEdge(edge)`

Checks if an edge has both `resourceId` and `linkType` in `['METRIC', 'STATUS']`.
Used to determine if an edge carries monitoring data.

#### `connectCell` override

When an edge is connected to a terminal:

- If the edge is a data edge or SIMPLE link with both source and target →
  sets `dashed=0` (solid line = valid connection)
- Otherwise → sets `dashed=1` (dashed line = unresolved connection)

#### `getCentrenMapImagePath(image)`

Constructs the absolute path to Centreon's own image assets using
`localStorage.getItem('centreon-url')`:

```javascript
return `${window.localStorage.getItem("centreon-url")}/modules/centreon-map4-web-client/img/${image}`;
```

#### `getValueByCell(cell, value)` — size enforcement

Enforces Centreon's size rules:

- WIDGET: minimum dimension of 84
- RESOURCE/CONTAINER with TAG style, or drawn with an image of the module:
  minimum dimension of 20
- RESOURCE/CONTAINER with another non-GEOMETRIC style: minimum dimension clamped
  to 84
- RESOURCE/CONTAINER with GEOMETRIC style: dimension clamped to range [20, 84]

#### `handleCentreonStyleChange(cell, cellStyle, value, imageSize)`

Called when a cell's Centreon style property changes:

- Switching to GEOMETRIC → resets cell size to 20×20
- Switching away from GEOMETRIC → resets cell size to 84×84
- Switching to TAG → tag shape, 130×32, label in the middle
- Switching away from TAG → back to the image, 84×84 (20×20 for GEOMETRIC)
- Switching to or away from an image of the module: same as TAG, with the size of
  `imageSize` (200×40 without it) and the label below
- Switching to WEATHER → adds weather overlay
- Switching away from WEATHER → removes weather overlay

The `setStyleProperties` message applies all its properties in one model update:
a single Ctrl+Z goes back to the former style.

#### `addWeatherIconToResource(cell)`

Creates an `mxCellOverlay` using an SVG image fetched from
`getCentrenMapImagePath('weather.svg')` and positions it at the top-left corner
of the cell. Centreon's "weather" display shows a color-coded status icon on a
resource.

#### `setCellDimensions(cell, width, height)`

Helper that clones the cell's geometry and applies new dimensions via
`graph.getModel().setGeometry()`.

#### `mxCellEditor.startEditing` guard

Blocks in-place label editing on OUTPUT widget cells:

```javascript
if (
  cell.getAttribute("type") === "WIDGET" &&
  cell.getAttribute("widgetType") === "OUTPUT"
)
  return;
```

These widgets display dynamic content from Centreon's monitoring system and
their labels are managed externally.

### `src/main/webapp/js/grapheditor/Menus.js` (~54 lines)

#### Right-click context menu (`createPopupMenu` override)

The entire right-click context menu was rewritten. Upstream draw.io's popup
menu shows items for history, style, cell manipulation, connection manipulation,
and selection. Centreon's version removes all of these and replaces them with:

- Edit items: delete, cut, copy, duplicate, lock
- Arrange items (via `addPopupMenuArrangeItems`)
- Centreon items, shown conditionally by cell type:
  - `editData` for LINK/MEDIA/RESOURCE/WIDGET/CONTAINER, highlighted at the top of
    the menu (`addPopupMenuMainItem`). A double click on a RESOURCE, WIDGET or
    MEDIA opens it too
  - `editCentreonStyle` ("Change style (n)") instead of `editData` when several
    RESOURCE or CONTAINER cells are selected
  - `createMapFromContainer` and `editContent` for CONTAINER cells with both
    `viewId` and `label`
  - LINK_LEGEND widgets and SIMPLE-type links are excluded from Centreon items

The reason: draw.io's standard context menu exposes general diagramming features
(change style, edit XML, add connection points) that are meaningless in
Centreon's context where visual properties come from a Centreon-managed wizard.

### `src/main/webapp/js/grapheditor/Format.js` (~528 lines)

#### Size constraint enforcement in Arrange panel

Both `widthUpdate` and `heightUpdate` in the Arrange panel now route through
`graph.getValueByCell(cell, value)` before setting the geometry. When a user
manually types a size, Centreon's size constraints are enforced (e.g., a
RESOURCE cell snaps back to 84 minimum).

#### Panel simplifications

Various draw.io style options that conflict with Centreon's managed appearance
are removed or simplified.

#### Text attributes disabled while editing a label inline

`TextFormatPanel.addFont` returns early when `graph.cellEditor.isContentEditing()`,
so the Text tab shows no attribute controls while a label is being edited inline.
In content-editing mode draw.io's text controls (font family, bold/italic,
alignment, line-height, …) apply via `document.execCommand` and write inline HTML
into the label — markup that has no dedicated column on the Centreon side and
would be persisted into the `label` value. Text styling is instead done with the
shape selected, where the same controls write cell-level style properties
(`fontFamily`, `fontStyle`, `align`, `fontColor`, …).

This replaces an earlier workaround that hid only individual content-editing
controls via the `TextFormatPanel-addFont-stylePanel-ContentEditing` CSS class
(removed from `styles/centreon.css`).

### `src/main/webapp/js/diagramly/Pages.js` (~160 lines)

#### `DiagramPage` prototype extensions

```javascript
DiagramPage.prototype.getViewId = function() { ... }
DiagramPage.prototype.setViewId = function(value) { ... }
DiagramPage.prototype.getSaved = function() { ... }
DiagramPage.prototype.setSaved = function(value) { ... }
```

- `viewId` links a draw.io page to its corresponding Centreon map view in the
  backend database
- `saved` tracks whether the page has unsaved changes

#### Path of the containers

- `enterContainer` opens the map of a container (double click or `editContent`): its
  tab when it is already open, else a new one. It keeps in `containerParents` the
  map it was opened from.
- `initContainerPath` adds the bar with the back button and the path above the
  diagram, displayed in a container only (`min` theme).
- `setContainerPath` reads the optional `data.path` of the `load` message: the maps
  (`viewId`, `label`) from the root to the one being loaded. Without it, the editor
  only knows the maps crossed since it was opened.

#### Last-page deletion guard

If `this.pages.length <= 1`, shows an error dialog with message key
`'canNotDeleteContainer'` and returns early. In Centreon's model, a map always
has at least one page.

#### Unsaved dot indicator

When `page.getSaved() == 'false'`, an orange dot is rendered on the page tab:

```javascript
dot.style.backgroundColor = "#FFA500";
```

This gives visual feedback about which pages have local changes not yet synced
to the Centreon backend.

#### Change listeners for `saved` tracking

`mxGeometryChange`, `mxValueChange`, `mxStyleChange`, and `mxChildChange` all
call `this.currentPage.setSaved(false)` and `updateTabs()`. Any cell movement,
style change, value change, or structural change marks the current page as
having unsaved work.

---

## Editor Behavior Changes

### `src/main/webapp/js/grapheditor/EditorUi.js` (~77 lines)

#### Drag-drop disabled

`dragover` and `drop` event handlers on the graph container return early.
Centreon handles file import through its own workflow — allowing raw file drops
could bypass Centreon's validation and import process.

#### Weather overlay initialization on page load

When the graph view is reset (page load, page switch), iterates all vertex cells
and re-adds weather overlays for any cells with `style === 'WEATHER'`. Ensures
weather icons persist across page navigation.

### `src/main/webapp/js/diagramly/EditorUi.js` (+360 lines)

#### Drag-drop disabled (redundant layer)

Same `return;` guards added to `dragover`/`drop` handlers in the diagramly-layer
EditorUi. Belt-and-suspenders approach since both grapheditor and diagramly
layers register their own drag handlers.

Also disables `addFileDropHandler` (returns early) and removes
`installImagePasteHandler` from init to prevent clipboard image pasting.

#### postMessage handling

Receives messages from the Centreon parent application to load/save diagrams,
switch pages, and update cell data. This is the inbound side of the IPC
contract.

#### Scroll/scale viewport persistence

When saving (`getFileData`), the current viewport state is embedded in the
mxGraphModel XML node:

- `scale` — current zoom level
- `scrollLeft`, `scrollTop` — scroll position
- `marginTop`, `marginLeft` — background page shape offsets

When loading (`setFileData`):

1. Remembers the current page name before resetting
2. Pre-parses the XML to extract scroll/scale from the matching page
3. After loading, selects the previously active page by name
4. Restores the scale and scroll position

This preserves the editor's viewport across save/reload cycles.

#### `model.prefix` removal on page switch

The upstream `SelectPage.prototype.execute` sets
`graph.model.prefix = Editor.guid() + '-'` on every page switch, adding a
GUID prefix to all new cell IDs. The fork removes this so cell IDs stay
consistent with what the Centreon backend expects.

#### `ConfirmDialog` changes

- Multi-line support: messages are split on literal `\n` sequences (escaped
  in resource strings) to render multiple paragraphs
- Dialog width increased from 340px to 400px
- Button styling: `marginRight: 7px` on cancel, `marginLeft: 15px` on OK

### `src/main/webapp/js/diagramly/Editor.js` (~24 lines)

Configuration flags adjusted for embedded context:

- `Editor.enableWebFonts = false` — web font loading disabled for CSP
  compliance in Centreon's server environment
- `Editor.enableServiceWorker` disabled — the PWA service worker is irrelevant
  for an embedded iframe
- Compression settings adjusted

#### `mxCellRenderer.prototype.redraw` override

Shows or hides cell labels based on the `displayLabel` XML attribute:

- `displayLabel="false"` → `state.text.node.style.display = 'none'`
- `displayLabel="true"` and currently hidden → restores display

This allows Centreon to control label visibility per cell without changing
the label text itself.

---

### `src/main/webapp/js/diagramly/Minimal.js`

- `CentreonDock`: the Shapes and Format panels are docked on the left and on the
  right of the diagram instead of floating over it. An open panel reduces the
  drawing area; a reduced one is a thin bar with its name, and shows over the
  diagram on hover. The choice is kept in `localStorage`
  (`centreon-map-editor-<shapes|format>-reduced`).
- `ui.sidebarWindow` and `ui.formatWindow` are `CentreonDock` objects in this theme.
  `getWindows` leaves them out, so that closing a file does not reduce them.

## Key Design Patterns

### postMessage IPC

All draw.io ↔ Centreon communication uses `parent.postMessage` with JSON
payloads:

```javascript
parent.postMessage(JSON.stringify({
    event: '<eventName>',
    mxObject: [cellAttributes...],
    mxStyle: '<styleString>'
}), '*');
```

Events sent from draw.io to Centreon:

- `setShowWizardShapeProperties` — open resource-linking wizard
- `setCentreonStyle` — open style-picker (ICON/WEATHER/GEOMETRIC)
- `createMapFromContainer` — create a new map from a container cell
- `createDrawioPageFromContainer` — add a new page linked to a container

### Cell Type Contract

Every Centreon cell has a `type` XML attribute:

- **RESOURCE** — represents a monitored resource (host, service)
- **CONTAINER** — a grouping element that can link to a sub-map
- **LINK** — a connection between resources (SIMPLE, METRIC, or STATUS)
- **MEDIA** — an image or media element
- **WIDGET** — a dynamic display element (OUTPUT, LINK_LEGEND, etc.)

Additional key attributes:

- `modelId` — links a cell to a Centreon backend resource. Empty = "unlinked"
- `viewId` — links a page or container to a map view
- `style` — Centreon visual style: `ICON`, `WEATHER`, or `GEOMETRIC`
- `linkType` — for LINK cells: `SIMPLE`, `METRIC`, or `STATUS`
- `resourceId` — for data-bearing links: the monitored resource providing data

### Dashed Edge Semantics

Dashed edges = "this connection involves an unresolved resource". This visual
language is implemented across multiple files:

- **Actions.js** `deleteCells`: marks edges dashed when a vertex is deleted
- **Actions.js** `pasteHere`/`duplicate`: clears `modelId`, so connected edges
  become dashed on next redraw
- **Graph.js** selection listener: restores `dashed=0` on edges when a vertex
  with data is selected
- **Graph.js** `connectCell`: sets `dashed=0` when edge has both endpoints
  resolved, `dashed=1` otherwise

### Size Enforcement

Centreon enforces cell sizes based on type and style:

| Cell Type          | Style     | Size Rules     |
| ------------------ | --------- | -------------- |
| WIDGET             | any       | minimum 84×84  |
| RESOURCE/CONTAINER | GEOMETRIC | 20×20 to 84×84 |
| RESOURCE/CONTAINER | other     | minimum 84×84  |

Enforced in:

- `Graph.js` `getValueByCell` — runtime enforcement
- `Format.js` width/height inputs — Arrange panel enforcement
- `Graph.js` `handleCentreonStyleChange` — resets size on style switch
