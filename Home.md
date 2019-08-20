# C64 Playground WIKI

As the project title suggests, this is a repository that contains some C64 Assembly code, hope it may help you.

## Debug for fun

### International Soccer

![screenshot](https://github.com/fstarred/c64-playground/blob/master/docs/images/International_Soccer.png?raw=true)

* Player color selection screen is in BITMAP graphic mode
* Multiplexing can occurs during gameplay
* Height of each sprite is doubled
* Screen scrolling routine was made with [Speedcode](http://codebase64.org/doku.php?id=base:speedcode) technique. Basically, by using absolute addressing and save loop data you'll gain with performances; this will obviously mean increasing memory usage because a lot of code (and patience as well to write it) is needed.
* Player horizontal direction takes 3px scrolling, whereas diagonal takes 2px