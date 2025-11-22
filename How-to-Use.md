Notes are the pillars of Vino. The notes are regular Org Mode files with defined structure, which can be extended (see 'Extensions' section).

At the moment, there are no special views bundles with Vino, except for [Inventory](https://github.com/d12frosted/vino/wiki/Inventory) which comes with its own UI.

This document describes usage flows and interactive functions of interest.

## TL;DR

Bind and use the following interactive functions:

- `vino-entry-create`: Create a new wine entry using `vino-entry-template`. This function allows you to create other notes on the go—producer, region/appellation, and grapes.
- `vino-entry-find-file`: Visit a wine entry using completion.
- `vino-entry-rate`: Rate a given wine entry (either the one that is being visited or pick one using completion). See [Ratings](https://github.com/d12frosted/vino/wiki/Rating-Config) for configuration options.
- `vino-entry-update`: Update/synchronise data in the wine entry according to linked notes and also update title and descriptions of the linked notes.
- `vino-entry-set-region`: Change origin of the wine entry. Avoid making any manual modifications.
- `vino-entry-set-grapes`: Change grapes of the wine entry.
- `vino-entry-set-price`: Set or update the price of a wine entry.

If you are using the `vino-inv` feature, you have additional interactive functions:

- `vino-inv-consume`: Consume and optionally rate a specific bottle from your inventory. This should be used instead of `vino-entry-rate` as `vino-inv-consume` registers more meta-information to the rating note.
- `vino-inv-ui`: Open your inventory. Refer to [Inventory](https://github.com/d12frosted/vino/wiki/Inventory) to learn more about this feature.

This is the bare minimum. Read further to learn more about these functions and discover some unmentioned ones.

## Creating and Visiting Notes

While Vino works with regular Org Mode files, it's best to use dedicated functions to create notes for Vino as they ensure all required information is provided.

You can also use `vulpea-find` to select and visit Vino notes, but Vino provides dedicated functions for that.

### Wine Entry

`vino-entry-create` is an interactive function to create a new wine entry using `vino-entry-template`. You should bind and use it whenever you want to create a new entry as it queries all the information required by `vino` and also allows you to create other notes on the go (producer, region/appellation, and grapes).

This function can be extended using `vulpea-insert-handle-functions`. Refer to the 'Extensions' section for more information.

`vino-entry-find-file` is an interactive function to visit a wine entry by picking one using a completion interface (based on the title of the wine entry).

### Other Notes

Each other note type has a dedicated interactive create function. While normally you should not use them directly, you are free to use them if needed.

- `vino-producer-create` / `vino-producer-find-file`
- `vino-country-create` / `vino-country-find-file`
- `vino-region-create` / `vino-region-find-file`
- `vino-appellation-create` / `vino-appellation-find-file`
- `vino-grape-create` / `vino-grape-find-file`

Note that all of the mentioned `vino-*-find-file` functions allow you to create a new note.

See 'Selecting origin' for more information about country, region and appellation selection.

## Wine Entry Title and Other Properties

A wine entry title is composed of the producer's title, wine name, and vintage (or NV if missing). You can change it by updating any of these properties. To apply the changes (both to the wine entry and the linked rating notes), you should use `vino-entry-update`.

## Rating Wines

`vino-entry-rate` allows you to rate a wine entry based on [Rating Configurations](https://github.com/d12frosted/vino/wiki/Rating-Config). It handles the linking between notes and other related tasks.

If you are using the Inventory feature, you should use `vino-inv-consume` instead as it also manages your inventory state and optionally allows you to rate the wine while populating it with additional information (like bottle ID and volume).

This function can be extended using `vino-rating-create-handle-functions`. Refer to the [Extensions](https://github.com/d12frosted/vino/wiki/Extensions) section for more information.

## Additional Wine Entry Functions

Beyond the core functions listed above, Vino provides several utility functions:

### Setting Wine Metadata

- `vino-entry-set-price`: Update the price metadata of a wine entry.
- `vino-entry-set-grapes`: Interactively select and set grape varieties for a wine entry.
- `vino-entry-set-region`: Change the origin (country, region, or appellation) of a wine entry. This function ensures all related metadata is properly updated.

### Updating Wine Entries

`vino-entry-update` is a crucial function that synchronizes data across your wine notes. It:

- Updates wine entry titles based on producer, name, and vintage
- Updates all linked rating note titles to match
- Recalculates the overall rating from individual ratings
- Ensures consistency across your cellar

It's recommended to run this function whenever you modify producer names, wine names, vintages, or ratings manually.

## Inventory Management

If you've enabled the `vino-inv` feature (see [Inventory](https://github.com/d12frosted/vino/wiki/Inventory)), additional functions become available:

- `vino-inv-acquire`: Add bottles to your inventory for a specific wine entry. This is automatically called when creating new entries if you've registered the hook.
- `vino-inv-consume`: Mark a bottle as consumed and optionally rate it. This is the preferred way to rate wines when using inventory tracking.
- `vino-inv-ui`: Open the inventory user interface to view and manage your bottles.
- `vino-inv-update-availability`: Update the availability count for a wine entry based on inventory data.
