![kaolin-logo](https://user-images.githubusercontent.com/9018005/31884317-5715a32c-b7f5-11e7-8dce-0416051f55ce.png)

Kaolin is a set of eye pleasing themes for GNU Emacs with support a large number of modes and external packages.        
Kaolin themes are based on the pallete that was originally inspired by [Sierra](https://github.com/AlessandroYorba/Sierra) theme for vim with adding some extra colors.              
                                                                   
#  This package includes the following themes               
                                                                   
 * [kaolin-dark](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-dark-theme) - a dark jade variant inspired by [Sierra.vim](https://github.com/AlessandroYorba/Sierra)     
* [kaolin-aurora](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-aurora-theme) - Kaolin meets polar lights.
* [kaolin-bubblegum](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-bubblegum-theme) - Kaolin colorful theme with dark blue background.   
 * [kaolin-light](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-light-theme) - light variant of the original kaolin-dark.  
 * [kaolin-eclipse](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-eclipse-theme) - a dark purple variant                          
* [kaolin-ocean](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-ocean-theme) - a dark blue variant.                                                                   
* [kaolin-galaxy](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-galaxy-theme) - bright theme based on one of the Sebastian Andaur arts.
* [kaolin-valley-dark](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-valley-dark-theme) - colorful Kaolin theme with brown background.

All the screenshots above use [Roboto Mono](https://fonts.google.com/specimen/Roboto+Mono) font.

#  Configuration example

```emacs-lisp                                                       
(require 'kaolin-themes)
(load-theme 'kaolin-dark t)
;; Apply treemacs customization for Kaolin themes, requires the all-the-icons package.
(kaolin-treemacs-theme)

;; Or if you have use-package installed
(use-package kaolin-themes
  :config
  (load-theme 'kaolin-dark t)
  (kaolin-treemacs-theme))                                         
```    
##  Custom theme settings                                 

```emacs-lisp                                                                
;; The following set to t by default                               
(setq kaolin-themes-bold t       ; If nil, disable the bold style.        
      kaolin-themes-italic t     ; If nil, disable the italic style.      
      kaolin-themes-underline t) ; If nil, disable the underline style.

;; If you want to disable mode-line border, set kaolin-themes-modeline-border to nil
(setq kaolin-themes-modeline-border nil)   
```      
## Some extra theme features (disabled by default) 
```emacs-lisp                                                           
;; If t, use the wave underline style instead of regular underline.
(setq kaolin-themes-underline-wave t)

;; If t, enable italic style in comments.
(setq kaolin-themes-italic-comments  t)
  
;; When t, will display colored hl-line style instead monochrome.     
(setq kaolin-themes-hl-line-colored t)       

;; Enable distinct background for fringe and line numbers.
(setq kaolin-themes-distinct-fringe t)  

;; Enable distinct colors for company popup scrollbar.
(setq kaolin-themes-distinct-company-scrollbar t)

;; Show git-gutter indicators as solid lines
(setq kaolin-themes-git-gutter-solid t)           
```
## Treemacs theme
![kaolin-treemacs](https://user-images.githubusercontent.com/9018005/45601420-17bad580-ba15-11e8-9b7e-09e924674fa8.png)

###### Noto mono font

#### Custom options

- **kaolin-themes-treemacs-hl-line** - Remap hl-line face for treemacs, uses distinct foreground and default background, t by default.
- **kaolin-themes-treemacs-icons** - enable predefined icons from the all-the-icons pack, t by default.
- **kaolin-themes-treemacs-line-spacing** - defines line-spacing for treemacs buffer, by default is 1.

## Face customization 

You can change some faces via `custom-theme-set-faces` (put your theme name instead of `kaolin-dark`):

```emacs-lisp
(custom-theme-set-faces                           
 'kaolin-dark                                 
 '(whitespace-space ((t (:foreground "gray27")))) 
 '(whitespace-tab   ((t (:foreground "grey27")))))
```

Additional information about face options you can find in GNU Emacs Lisp Reference Manual on the [Face Attributes](https://www.gnu.org/software/emacs/manual/html_node/elisp/Face-Attributes.html) page. 

To find face name and its attributes under mouse cursor, you could use `M-x describe-face`. <br> Also you can call `M-x customize-face` - hit RET to customize the face at point 

######      The end of the path is the beginning.    