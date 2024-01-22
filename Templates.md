# File Templates

Vino utilizes specific templates for creating different types of notes, each tailored to the note type. These templates are integral to various interactive functions within Vino. Below is an overview of the templates and their associated functions:

- `vino-rating-template`: Used in the wine rating process by `vino-entry-rate`.
- `vino-entry-template`: Used by `vino-entry-create` for general wine entries.
- `vino-region-template`: Used by `vino-region-create`, often triggered via `vino-region-select` during `vino-entry-create`.
- `vino-appellation-template`: Used by `vino-appellation-create`, commonly activated by `vino-region-select` as part of `vino-entry-create`.
- `vino-grape-template`: Used by `vino-grape-create`, typically as part of `vino-entry-create` through `vino-grape-select`.
- `vino-producer-template`: Used by `vino-producer-create`, often as part of `vino-entry-create` via `vino-producer-select`.

## Template Structure

These templates adhere to the `vulpea-create` API and are structured as property lists, supporting the following attributes:

- `:file-name` (Mandatory): File name, relative to `org-roam-directory`.
- `:head` (Optional): Additional header content for the note.
- `:body` (Optional): Main body of the note.
- `:properties` (Optional): Additional properties for the `PROPERTIES` block.
- `:context` (Optional): Extra variables used in `:file-name`, `:head`, `:body`. See `vulpea-create` for more details.
- `:tags` (Optional): Additional tags, alongside mandatory ones specific to each note type (e.g., `wine` and `grape` for grape notes).

## Example Template

Here is an example of how a template might be configured for grape notes:

```emacs-lisp
(setq vino-grape-template
      '(:file-name "wine/grape/%<%Y%m%d%H%M%S>-${slug}.org"
        :tags ("barberry/public")))
```

In this example, the `vino-grape-template` is set up to create a file with a specific naming convention in the wine/grape directory, and it includes additional tags for categorization purposes.
