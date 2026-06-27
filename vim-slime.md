## Install

```
mkdir -p ~/.vim/pack/plugins/start
cd ~/.vim/pack/plugins/start
git clone https://github.com/jpalardy/vim-slime.git
touch $HOME/.slime_paste
```
[vim-slime](https://github.com/jpalardy/vim-slime)

## Usage

Type `screen -S session01` <kbd>C-a :</kbd> `split -v` <kbd>C-a TAB</kbd> <kbd>C-a c</kbd> `irb` and <kbd>C-a TAB</kbd>.

In `0 bash` start **vim** press `i` and type `puts "Hello, world!"` then press `Esc` and type `vip`.

Type <kbd>C-c C-c</kbd> entering the values `screen session name: session01` and `screen window name: 1`.

```
puts "Hello, world!"             | bash-4.3$ irb
~                                | irb(main):001:0> puts "Hello, world!"
~                                | Hello, world!
~                                | => nil
~                                | irb(main):002:0> 
~                                |
screen window name: 1   1,1  All |
   0 bash                        |    1 bash
```