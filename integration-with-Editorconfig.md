I wrote this snippet to make the indent-bars follow indentaiton settings from [editorconfig](https://github.com/editorconfig/editorconfig-emacs) package.
```elisp
  (use-package editorconfig
    :demand t
    :config
    (setq editorconfig-trim-whitespaces-mode (if (boundp 'ws-butler-mode) 'ws-butler-mode nil))
    (defun oxcl/update-indent-bars-with-editorconfig (size)
      (when (bound-and-true-p indent-bars-mode)
        (setq indent-bars-spacing-override size)
        (indent-bars-reset)))
    (dolist (_mode editorconfig-indentation-alist)
      (let ((_varlist (cdr _mode)))
        (setcdr _mode (append '((_ . oxcl/update-indent-bars-with-editorconfig))
                                  (if (listp _varlist) _varlist `(,_varlist))))))
        (editorconfig-mode 1))
```