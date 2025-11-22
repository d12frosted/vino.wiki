Vino is built around notes—structured Org Mode files that represent your wines, ratings, producers, and more. These notes follow a defined structure but can be extended to suit your needs (see the Extensions section).

While Vino doesn't provide specialized views for most features, it does include a dedicated UI for the [Inventory](https://github.com/d12frosted/vino/wiki/Inventory) feature.

This guide covers the essential workflows and interactive functions you'll use with Vino.

## Quick Reference

Bind these essential interactive functions to keys for easy access:

**Core Functions:**
- `vino-entry-create`: Create a new wine entry. Prompts for all required information and allows you to create related notes (producer, region/appellation, grapes) on the fly.
- `vino-entry-find-file`: Find and visit a wine entry using completion.
- `vino-entry-rate`: Rate a wine entry. Works with the current entry or lets you select one. See [Rating Configuration](https://github.com/d12frosted/vino/wiki/Rating-Config) for setup.
- `vino-entry-update`: Synchronize a wine entry with its linked notes. Updates titles, ratings, and metadata to ensure consistency.
- `vino-entry-set-region`: Change a wine's origin (country, region, or appellation). Use this instead of manual edits.
- `vino-entry-set-grapes`: Update the grape varieties for a wine.
- `vino-entry-set-price`: Set or update a wine's price.

**Inventory Functions** (if using `vino-inv`):
- `vino-inv-consume`: Mark a bottle as consumed and optionally rate it. Preferred over `vino-entry-rate` when tracking inventory, as it records additional metadata (bottle ID, volume, etc.).
- `vino-inv-ui`: Open the inventory management interface. See [Inventory](https://github.com/d12frosted/vino/wiki/Inventory) for details.

Read on to learn more about these functions and discover additional features.

## Creating and Visiting Notes

While Vino notes are standard Org Mode files, you should use Vino's dedicated creation functions. These ensure all required information is properly captured and formatted.

You can use `vulpea-find` to locate and visit any Vino note, but Vino's specialized functions provide wine-specific features and validation.

### Wine Entries

**Creating**: Use `vino-entry-create` to create a new wine entry. This interactive function:
- Uses your configured `vino-entry-template`
- Prompts for all required wine information
- Allows you to create related notes (producer, region/appellation, grapes) during the process
- Can be extended via `vino-entry-create-handle-functions` hooks (see Extensions)

**Visiting**: Use `vino-entry-find-file` to find and open a wine entry. It provides completion based on wine titles, making it easy to locate specific wines.

### Supporting Notes

Each note type (producer, country, region, appellation, grape) has dedicated creation and find functions. While you typically create these through the wine entry workflow, you can also create them directly:

- `vino-producer-create` / `vino-producer-find-file`
- `vino-country-create` / `vino-country-find-file`
- `vino-region-create` / `vino-region-find-file`
- `vino-appellation-create` / `vino-appellation-find-file`
- `vino-grape-create` / `vino-grape-find-file`

All `vino-*-find-file` functions allow you to create a new note if it doesn't exist yet.

For more details on origin selection, see [Selecting Origin](https://github.com/d12frosted/vino/wiki/Selecting-Origin).

## Wine Entry Titles and Properties

Wine entry titles follow this format: **Producer Name Wine Name Vintage** (or **Producer Name Wine Name NV** if no vintage).

The title is automatically generated from the entry's metadata. If you modify the producer, wine name, or vintage properties, run `vino-entry-update` to regenerate the title. This function also updates all linked rating note titles to maintain consistency.

## Rating Wines

Use `vino-entry-rate` to create a rating for a wine entry. This function:
- Uses your configured rating system (see [Rating Configuration](https://github.com/d12frosted/vino/wiki/Rating-Config))
- Creates a new rating note
- Links it to the wine entry
- Updates the wine's overall rating

**With Inventory Tracking**: If you're using the Inventory feature, use `vino-inv-consume` instead. It performs all the same rating tasks while also:
- Managing inventory state (marking bottles as consumed)
- Recording additional metadata (bottle ID, volume, consumption date)

You can extend the rating process using `vino-rating-create-handle-functions` hooks. See the [Extensions](https://github.com/d12frosted/vino/wiki/Extensions) guide for details.

## Additional Wine Entry Functions

Beyond the core functions listed above, Vino provides several utility functions:

### Setting Wine Metadata

- `vino-entry-set-price`: Update the price metadata of a wine entry.
- `vino-entry-set-grapes`: Interactively select and set grape varieties for a wine entry.
- `vino-entry-set-region`: Change the origin (country, region, or appellation) of a wine entry. This function ensures all related metadata is properly updated.

### Synchronizing Wine Entries

`vino-entry-update` is a critical maintenance function that keeps your wine data consistent. When run, it:

- Regenerates the wine entry title from its metadata (producer, name, vintage)
- Updates all linked rating note titles to match the new wine title
- Recalculates the wine's overall rating from all individual ratings
- Ensures all data remains synchronized across related notes

**When to use**: Run this function after manually editing:
- Producer names
- Wine names
- Vintage information
- Rating properties (when you've changed your rating system)

## Inventory Management

The `vino-inv` feature adds cellar tracking capabilities. After enabling it (see [Inventory](https://github.com/d12frosted/vino/wiki/Inventory)), you gain access to these functions:

- `vino-inv-acquire`: Add bottles to your inventory for a wine entry. Captures details like purchase price, location, and acquisition date. Can be automatically triggered when creating new wine entries by registering the appropriate hook.

- `vino-inv-consume`: Record bottle consumption. Marks a specific bottle as consumed and optionally creates a rating with enhanced metadata (bottle ID, volume, etc.). Use this instead of `vino-entry-rate` when tracking inventory.

- `vino-inv-ui`: Launch the inventory management interface. Provides a visual overview of your cellar with filtering, sorting, and batch operations.

- `vino-inv-update-availability`: Recalculate a wine entry's availability count based on current inventory data. Useful after manual inventory adjustments.
