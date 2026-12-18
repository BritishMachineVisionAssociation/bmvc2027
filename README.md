# BMVC conference website



## Local testing environment setup

Below was written for an Ubuntu environment; may need adapting elsewhere.



### Package manager

Going to use the `asdf` package manager. Dependencies:
```
sudo apt install git bash
```

Grab a release from `https://github.com/asdf-vm/asdf/releases`, e.g.
```
cd
wget https://github.com/asdf-vm/asdf/releases/download/v0.20.2/asdf-v0.20.2-linux-amd64.tar.gz
```
then install it
```
tar -xzf asdf-v0.20.2-linux-amd64.tar.gz
mv asdf ~/.local/bin/
rm asdf-v0.20.2-linux-amd64.tar.gz
```
and check happy
```
asdf -v
```

Now add the Ruby plugin,
```
asdf plugin add ruby
```
or
```
asdf plugin add ruby https://github.com/asdf-vm/asdf-ruby.git
```

And make sure the shim folder is first in your path,
```
vi ~/.bashrc
```
and add to end
```
export PATH=~/.asdf/shims${PATH:+:${PATH}}
```
Will need to restart shell to pickup path adjustment.



### Ruby

Add the Ruby dependencies,
```
sudo apt install build-essential autoconf libssl-dev libyaml-dev zlib1g-dev libffi-dev libgmp-dev rustc
```
then install a suitable Ruby version,
```
asdf plugin update ruby
asdf list all ruby
asdf install ruby 3.4.13
```

Already done, but to set the ruby version in the project,
```
asdf set ruby 3.4.13
git add .tool-versions
```

Verify right version is available within project,
```
ruby -v
```
Should be `3.4.13`.
Note that this automatically installs `bundler`, and that `gem` is hence tied into this version within the project directory.



### Jekyll and its dependencies

Just
```
bundle install
```
within the project directory.



### Server

Within the root of the project run
```
bundle exec jekyll serve --incremental
```
which will normally spin up a server at `http://127.0.0.1:4000/`, but it tells you.
