```
bash-4.3$ gem environment gemdir
/usr/lib/ruby/gems/2.2.0
bash-4.3$ mkdir -p ~/.gem/ruby/2.2.0/bin
bash-4.3$ export PATH=$HOME/.gem/ruby/2.2.0/bin:${PATH}
bash-4.3$
```

Then use `gem install GEMNAME --user-install`.

[RubyGems](https://rubygems.org/)