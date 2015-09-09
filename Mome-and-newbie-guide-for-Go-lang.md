# Where to start?
https://golang.org/doc/ is a good point to start learning.

# Language and Syntax
I spent several hours to go through all chapters of [A tour of Go](https://tour.golang.org/),
and it's worth to do some exercises too. I recorded it in my gist:https://gist.github.com/xavierchow (Others's solutions are there: https://gist.github.com/zyxar/2317744)

In the tour i also use some metaphor and comparison with other language I experienced. Below is some personal points:

* pointer and structure part is like C
* package and build is like Java
* closure and first-class-function are just like JavaScript
* defer is similar with the html script tag 'defer'
* goroutines is like thread and channel is similar to pipe/stream

# How to install go?
here: https://golang.org/doc/install

# How to write code? (best practice and convention)
https://golang.org/doc/code.html

# What's good and not good for Go
http://www.javaworld.com/article/2929811/scripting-jvm-languages/whats-the-go-language-really-good-for.html

#IDE
I'm coding with vim, the following two plugins make me comfortable for go coding.
* https://github.com/fatih/vim-go
* https://github.com/scrooloose/syntastic

# Consideration about the quiz
Basically I need a http library to make a request to my api(https://github.com/Wiredcraft/backend-test), as a newcomer to Go, I'd prefer the package[http/net](http://golang.org/pkg/net/http/) instead of 3rd party libraries.


