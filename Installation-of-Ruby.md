The class requires Ruby 2.3.x however for my Jekyll blog it requires `ruby 2.6.3p62 (2019-04-16 revision 67580) [x86_64-darwin19]` so I will use the `rbenv` package manager. The installation guide [video](https://www.youtube.com/watch?v=-DJz7yC3iOI) is useful. 

- The `rbenv` [repo](https://github.com/rbenv/rbenv) has a lot of information that is useful.
- rbenv [cheatsheet](https://devhints.io/rbenv) is here

So for our classwork I installed `Ruby 2.3.7` by doing `rbenv install 2.3.7 `

Now when I need to use 2.3.7 I will set it as global ruby to use by using `rbenv global 2.3.7` after that I can reset by using `rbenv global 2.6.3` when using jekyll.

- `rbenv versions` to see all the installed ruby
