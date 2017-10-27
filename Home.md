![kaolin-logo](https://user-images.githubusercontent.com/9018005/31884317-5715a32c-b7f5-11e7-8dce-0416051f55ce.png)

Kaolin is a set of eye pleasing themes for GNU Emacs with support a large number of modes and external packages.        
Kaolin themes are based on the pallete that was originally inspired by Sierra.vim with adding some extra colors.              
                                                                   
#  This package includes the following themes               
                                                                   
 * [kaolin-dark](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-dark-theme) - a dark jade variant inspired by [Sierra.vim](https://github.com/AlessandroYorba/Sierra)        
 * [kaolin-light](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-light-theme) - light variant of the original kaolin-dark        
 * [kaolin-eclipse](https://github.com/ogdenwebb/emacs-kaolin-themes/wiki/Kaolin-eclipse-theme) - a dark purple variant                          
                                                                   
Coming soon:                                                       
                                                                   
 * kaolin-ocean - dark blue variant                                
                                                                   
#  Configuration example
```emacs-lisp                                                       
(require 'kaolin-themes)                                           
;; Choose one by yourself                                                
(load-theme 'kaolin-dark)                                          
```                                                            
##  Custom theme settings                                 

```emacs-lisp                                                                
;; The following set to t by default                               
(setq kaolin-bold t       ; If nil, disable the bold style.        
      kaolin-italic t     ; If nil, disable the italic style.      
      kaolin-underline t) ; If nil, disable the underline style.   
```                                                               
## Some extra theme features (disabled by default)         
```emacs-lisp                                                           
;; If t, use the wave underline style instead of regular underline.
(setq kaolin-wave t)                                               
                                                                   
;; When t, will display colored hl-line style instead dim gray     
(setq kaolin-hl-line-colored t)                                    
```
                                                                
######      The end of the path is the beginning.    