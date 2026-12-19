# BMVC conference website



## Configuration

Global parameters, and hence most reconfiguring for a new year, is in `_config.yml`.
Everything dynamically generated would typically be found in `yaml` files within `_data`.
The top level Markdown (`.md`) files then provide assorted content.

Points of confusion:
* `_data/events.yml` is shown on the main page while `_data/timeline.yml` is shown on the dates page. Format is identical, so can just C&P between them — allows for a streamlined set on landing page.
* The folder `_site` contains the compiled website; if you're having issues with the website not updating with respect to your changes (dependency handling appears to be unreliable) then delete that folder while the test server is off.



## BMVC Logo

Located in `assets/images/layout/bmvc-logo.png`, though you will need to get the .svg version to edit.

Easiest to change colour in a text editor, rather than trying to do it Inkscape, as can just search and replace the hex codes.

Font for the digits is `Source Sans Pro`, `Semi-Bold` (free, but will probably have to install).
In Inkscape you can match the size after opening the .svg logo file with 184pt.



## Local testing environment setup

Below was written for an Ubuntu environment; may need adapting for other environments.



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
