<h1 align="center">Vino</h1>
<p align="center">
  <img width="256px" src="https://github.com/d12frosted/vino/blob/master/images/logo.png" alt="Banner">
</p>
<p align="center">🍷 It's your cellar, your dear cantina 🍷</p>
<p align="center">
    <a href="https://github.com/d12frosted/vino/blob/master/LICENSE.txt"><img src="https://img.shields.io/github/license/d12frosted/vino.svg?color=green" alt="license"></a>
    <a href="https://github.com/d12frosted/vino/blob/master/CHANGELOG.md"><img src="https://img.shields.io/badge/view-changelog-green.svg" alt="changelog"></a>
    <a href="https://github.com/d12frosted/vino/releases"><img src="https://img.shields.io/github/commits-since/d12frosted/vino/latest.svg?color=green" alt="version"></a>
</p>

## What is Vino?

Vino is an advanced Emacs program tailored for managing wine cellars. It boasts a variety of built-in features, including wine rating and cellar tracking, alongside extension points for customisation. Importantly, Vino does not come preloaded with a database of wine-related information such as regions, appellations, grape varieties, producers, or specific wines. This design choice allows for a more personalised experience.

Explore [Barberry Garden](https://barberry.io) to see the potential of what can be developed using Vino and its companion, [Vulpea](https://github.com/d12frosted/vulpea).

## Quickstart guide

Currently, Vino is not available on MELPA. However, you can manually install it using various tools like [straight](https://github.com/raxod502/straight), [quelpa](https://github.com/quelpa/quelpa), or others.

### Initial setup

After installation, initiate Vino by running `vino-setup`. Remember, Vino requires [Vulpea](https://github.com/d12frosted/vulpea) as a dependency.

#### Using `straight`

To install using straight, follow these steps:

1. Install and setup Vulpea:

   ```emacs-lisp
   (straight-use-package 'vulpea)
   (vulpea-setup)
   ```
   
2. Install and setup Vino:

   ```emacs-lisp
   (setq-default vino-rating-scale 5.0
                 vino-rating-precision 1
                 vino-rating-props `((1 . ((SCORE . 5.0)))))

   (straight-use-package
    '(vino :type git :host github :repo "d12frosted/vino"))
   (vino-setup)

   ;; optionally sync the database
   (org-roam-db-sync)
   ```

##### Integration with `use-package`

If you have [integrated straight](https://github.com/raxod502/straight.el/#integration-with-use-package) with [use-package](https://github.com/jwiegley/use-package), use the following configuration:

```emacs-lisp
(use-package vino
  :straight (vino
             :type git
             :host github
             :repo "d12frosted/vino")
  :hook
  (after-init . vino-setup)
  :init
  (setq-default vino-rating-scale 5.0
                vino-rating-precision 1)
  :config
  (setq vino-rating-props `((1 . ((SCORE . 5.0)))))
  ;; optionally sync the database when vino is loaded
  (org-roam-db-sync))
```

### Mandatory configuration

While Vino is designed to work out-of-the-box in most scenarios, there are a few essential requirements to ensure its proper functioning:

- Unique IDs for Notes: Every note should have a unique ID. This is generally managed by the Vulpea library.
- Proper Tagging: Ensure that each note is appropriately tagged. For guidance on how to do this, refer to the ['Setting Tags'](https://github.com/d12frosted/vino/wiki/Notes-Structure#setting-tags) section.
- Configure `vino-rating-props`: This variable must be set up for Vino to understand how you intend to rate your wines. Detailed instructions can be found in the ['Rating'](https://github.com/d12frosted/vino/wiki/Rating-Config) section.

Apart from these mandatory configurations, Vino offers a variety of optional settings to tailor the experience to your needs. For more information on these, please visit the 'Configuration' section.
