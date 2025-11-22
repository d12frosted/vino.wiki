<h1 align="center">Vino</h1>
<p align="center">
  <img width="256px" src="https://github.com/d12frosted/vino/blob/master/images/logo.png" alt="Banner">
</p>
<p align="center">🍷 It's your cellar, your dear cantina 🍷</p>
<p align="center">
    <a href="https://github.com/d12frosted/vino/blob/master/LICENSE"><img src="https://img.shields.io/github/license/d12frosted/vino.svg?color=green" alt="license"></a>
    <a href="https://github.com/d12frosted/vino/blob/master/CHANGELOG.org"><img src="https://img.shields.io/badge/view-changelog-green.svg" alt="changelog"></a>
    <a href="https://github.com/d12frosted/vino/releases"><img src="https://img.shields.io/github/v/tag/d12frosted/vino" alt="version"></a>
</p>

## What is Vino?

Vino is an advanced Emacs program designed for managing wine cellars. It provides built-in features for wine rating and cellar tracking, along with powerful extension points for customization. Unlike other wine management tools, Vino does not come with a pre-populated database of wine-related information (regions, appellations, grape varieties, producers, or wines). Instead, you build your own knowledge base, creating a truly personalized experience tailored to your collection and preferences.

To see what's possible with Vino, explore [Barberry Garden](https://barberry.io)—a showcase of features built using Vino and its companion library, [Vulpea](https://github.com/d12frosted/vulpea).

> **⚠️ Important:** As of Vino 0.5.0, Vulpea v2 is required. Vulpea v2 no longer depends on org-roam and uses a different setup process. If you're upgrading from an earlier version, please review the updated installation instructions below carefully.

## Quick Start Guide

Vino is not currently available on MELPA. You can install it manually using package managers like [straight](https://github.com/raxod502/straight) or [quelpa](https://github.com/quelpa/quelpa).

### Installation

Vino requires [Vulpea v2](https://github.com/d12frosted/vulpea) as a dependency. After installing both packages, initialize Vino by calling `vino-setup`.

#### Using `straight`

Follow these steps to install with straight:

1. Install and configure Vulpea v2:

   ```emacs-lisp
   (straight-use-package 'vulpea)

   ;; Configure Vulpea database
   (setq vulpea-db-location (expand-file-name "vulpea.db" org-directory)
         vulpea-db-sync-directories (list org-roam-directory))

   ;; Enable automatic database synchronization
   (vulpea-db-autosync-mode +1)
   ```

2. Install and configure Vino:

   ```emacs-lisp
   ;; Configure rating system (5-point scale with 1 decimal place)
   (setq-default vino-rating-scale 5.0
                 vino-rating-precision 1
                 vino-rating-props `((1 . ((SCORE . 5.0)))))

   ;; Install Vino
   (straight-use-package
    '(vino :type git :host github :repo "d12frosted/vino"))
   (vino-setup)

   ;; Optional: Perform initial database synchronization
   (vulpea-db-sync-full-scan 'force)
   ```

##### Integration with `use-package`

If you have [integrated straight](https://github.com/raxod502/straight.el/#integration-with-use-package) with [use-package](https://github.com/jwiegley/use-package), use the following configuration:

```emacs-lisp
(use-package vulpea
  :straight t
  :custom
  (vulpea-db-location (expand-file-name "vulpea.db" org-directory))
  (vulpea-db-sync-directories (list org-roam-directory))
  :hook
  (after-init . vulpea-db-autosync-mode))

(use-package vino
  :straight (vino
             :type git
             :host github
             :repo "d12frosted/vino")
  :after vulpea
  :hook
  (after-init . vino-setup)
  :init
  (setq-default vino-rating-scale 5.0
                vino-rating-precision 1)
  :config
  (setq vino-rating-props `((1 . ((SCORE . 5.0)))))
  ;; Optionally perform initial database sync when vino is loaded
  (vulpea-db-sync-full-scan 'force))
```

### Required Configuration

While Vino works out-of-the-box in most scenarios, a few essential configurations ensure proper functionality:

- **Vulpea v2 Configuration**: Configure `vulpea-db-location` and `vulpea-db-sync-directories`, then enable `vulpea-db-autosync-mode`. See the setup examples above for details.
- **Unique Note IDs**: Every note must have a unique ID. Vulpea handles this automatically when creating notes.
- **Proper Tagging**: Notes must be tagged appropriately for Vino to identify them. See the [Setting Tags](https://github.com/d12frosted/vino/wiki/Notes-Structure#setting-tags) guide for instructions.
- **Rating Configuration**: Configure `vino-rating-props` to define how you rate wines. See the [Rating Configuration](https://github.com/d12frosted/vino/wiki/Rating-Config) guide for detailed instructions and examples.

### Pre-Flight Checklist

Before using Vino, verify that:

- [ ] Vulpea v2 is installed and configured
- [ ] `vulpea-db-location` points to your database file
- [ ] `vulpea-db-sync-directories` includes the directory containing your notes
- [ ] `vulpea-db-autosync-mode` is enabled
- [ ] `vino-rating-props` is configured
- [ ] You've called `vino-setup`
- [ ] (Optional) You've performed an initial database sync: `(vulpea-db-sync-full-scan 'force)`

Beyond these required settings, Vino offers numerous optional configurations to customize your experience. Explore the Configuration section to learn more.
