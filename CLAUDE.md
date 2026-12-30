# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

GNOme (Glycan Naming and Subsumption Ontology, OBO Foundry prefix `GNO`) organizes GlyTouCan glycan accessions by subsumption. This repo holds the ontology's input data, the generated data files, and the static JavaScript browsers published from it at https://gnome.glyomics.org (GitHub Pages/Jekyll; see `CNAME` and `_config.yml`).

The code that *builds* the ontology and the browser data is not here. It is in the [PyGly](https://github.com/glygen-glycan-data/PyGly) repo (`scripts/gnome.sh`). The `GNOme.owl/.obo/.json` files are attached to GitHub releases, not committed.

## Commands

There is no package manager, build step, linter or test suite in this repo.

```sh
# Serve locally (the browsers load JSON by XHR, so file:// does not work)
python -m http.server 8000
# then open http://localhost:8000/StructureBrowser.html
#           http://localhost:8000/restrictions/GlyGen.StructureBrowser.html

# Syntax check after editing the viewer
node --check JS/gnome.js
```

Check viewer changes in both the Structure and Composition browsers, and in at least one restriction browser, since each takes different code paths. Useful deep links: `?focus=G62109NW`, `?HexNAc=5&Hex=6`. A pushed branch can be previewed at `https://raw.githack.com/glygen-glycan-data/GNOme/<branch>/StructureBrowser.html`.

`convert.sh` converts any `.owl` files in the tree to OBO and JSON using the `obolibrary/robot` Docker image.

## Release flow

Documented in `docs/Release.Process.md`. In short: refresh the raw inputs in `data/` and `restrictions/GNOme_*.accessions.txt` on master, then run PyGly's `gnome.sh VX.Y.Z`, which regenerates everything and pushes it as `Branch_VX.Y.Z`. Check the browsers, merge to master, and create the GitHub release with the ontology files attached.

A `Version VX.Y.Z` commit is therefore almost entirely generated data. Do not hand-edit generated files; the next release overwrites them.

- **Inputs** (mostly copied from PyGly's `smw/glycandata/data/`): `data/gnome_subsumption_raw.txt`, `data/glytoucan_archived.txt`, `data/glytoucan_replaced.txt`, the `data/*2glytoucan.txt` synonym files, `restrictions/GNOme_<name>.accessions.txt`
- **Generated**: `BrowserData*.json`, `restrictions/<name>.BrowserData*.json`, `JS/theme/*.json`, `data/all_accession`, `data/exact_synonym.txt`, `data/mass_lookup_2decimal`

Many of these files are tens of MB, and the `.min.json` files are a single line. Use `head -c`, line ranges or targeted searches with limited output, and exclude them from repo-wide greps.

## Viewer architecture (`JS/gnome.js`)

All viewer logic is in this one file, written as plain script globals. jQuery and vis.js 4.21 come from CDNs in the HTML pages.

- `glycanviewer`: object that draws the subsumption graph with vis.js, including its image cache and right-click context menu.
- `GNOmeBrowserBase`: shared state, UI, theme and data loading, and on-demand queries. `DisplayScreen` 0 is the selector (monosaccharide buttons plus matching glycans); 1 is the subsumption navigator, drawn by `glycanviewer`.
- `GNOmeStructureBrowser` and `GNOmeCompositionBrowser`: call the base constructor, then override `IsAllowedSubsumptionCategory`, `ComputeTopLevelThings`, `DataPreProcess`, `ButtonConfigCleanUp` and `MatchToCurrentItemCount`. The first covers `topology`/`saccharide` levels, the second `basecomposition`/`composition`. The overrides are near-duplicates, so a fix in one often belongs in the other.
- `GNOmeDisplayPresetFullScreen`: wrapper for full-page use. It handles resizing, keyboard shortcuts, and two-way sync between browser state and the URL (polled every 100 ms). URL parameters are parsed in `UpdateGNOmeBrowser`.

The HTML pages are thin: each creates a browser and calls `Init({data, theme})`. `UpdateGNOmeBrowser` does not read a `theme` URL parameter, although `docs/Browser.URLParameters.md` describes one; the theme is whatever the page passes to `Init`.

### Data formats

- **BrowserData**: map of accession to `{level, children, count, score, archetype, syms, edgetype, inrestriction}` (most are optional), plus a `__VERSION__` key that `Init` removes before processing. Parents and descendants are computed client-side.
- **Theme**: icon style, image URL prefix/suffix, `brand`, optional `default_params`, and `external_resources` (the context-menu links). A resource's `glycan_set` may be null (all glycans), an array of accessions, or an object mapping accession to external ID; the object form also makes those IDs searchable.
- Pages load the `.min.json` versions. If you change a theme or data file by hand for testing, update both the `.json` and `.min.json`.

### Restrictions

A restriction is a subset of accessions with its own files: `restrictions/<name>.{StructureBrowser.html,CompositionBrowser.html,BrowserData.json,BrowserData.min.json,valid-accessions.txt}`. **File naming matters to the code**:

- `Init` gets the restriction name by splitting the data path on `.` and requiring exactly 5 parts, as in `./GlyGen.BrowserData.min.json`. Changing that path's form silently turns off restriction behavior.
- The context menu's Structure/Composition cross-link is built from the page's `<name>.<type>Browser.html` filename.
- Some code checks for `/restrictions/` in the page path.

Several restrictions share a theme (for example, both GlycoTree restrictions use `Sandbox`). Page-level changes to the root HTML files must be repeated in the restriction HTML files, which use `../JS/` paths.

### External services

On-demand queries go through `CalculationGO`: GlyLookup (`glylookup.glyomics.org`) first checks for a known accession; if there is none in the current data, `SubsumptionRequest` submits to `subsumption.glyomics.org`. Both are submitted as tasks and polled for results. `RenderRTResult` then merges the result into the loaded data as a `Query` node, and `RestrictRelationships` first limits the relationships in restriction browsers. Images come from `glymage.glyomics.org`. Commented-out `localhost` URLs near the top of `GNOmeBrowserBase` show how to point at local services.

## SNFG page

`SNFG/` is a separate, self-contained page: `SNFG/js/d3table.js` renders `snfgmono.tsv` using column settings in `snfgmono.col`. It does not use `gnome.js`.
