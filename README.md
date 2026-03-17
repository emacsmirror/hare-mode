# hare-mode for GNU/Emacs

A mode for editing the Hare language in [GNU/Emacs](https://www.gnu.org/software/emacs/).
It includes:

- Syntax highlighting
- Indentation
- Some keybindings
 
Implementation tries to keep actual lists of keywords, builtins and attributes
as described in the [language specification](https://harelang.org/specification/).

On the moment of last change it uses Hare 0.26.0 syntax.

## Realization notes
### Indentation

The mode follows Hare’s canonical style with using 8-column hard tabs.

Internally the mode uses SMIE for indentation. It defines a simple grammar, and
tries to indent accordingly. Until all quirks are fixed in the grammar and
indentation, we offer some indentation bindings, making handling of indentation
a little easier.

### Bindings
| Binding | Name                          |
|---------|-------------------------------|
| tab     | `hare-mode-indent-forward`    |
| backtab | `hare-mode-indent-backward`   |

## Installation

Use appropriate way for your Emacs configuration.

With `use-package` from MELPA:
``` emacs-lisp
(use-package hare-mode
  :ensure t)
```

With `straight`:
``` emacs-lisp
;; with use-package
(use-package hare-mode
  :straight t)

;; or without use-package
(straight-use-package 'hare-mode)

;; or directly from source
(use-package hare-mode
  :straight (hare-mode :type git :host sourcehut :repo "grafov/hare-mode"))
```

For Doom/Emacs select one of:
``` emacs-lisp
;; from MELPA (stable versions)
(package! hare-mode)

;; or just latest version from source
(package! hare-mode
:recipe (:host sourcehut :repo "grafov/hare-mode"))
```

## Similar projects

Tree sitter version of hare-mode: https://sr.ht/~p00f/hare-ts-mode/
