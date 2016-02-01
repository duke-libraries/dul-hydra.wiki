### System Requirements

- Java (Oracle Java SE recommended)
  - DulHydra 4.x - Java 7
  - DulHydra 5.x - Java 8
- [Homebrew](http://brew.sh/) recommended for Mac OSX
- [RVM](http://rvm.io/) recommended for installing Ruby
- Ruby 2.1.5 - `rvm install 2.1.5`
- ImageMagick - `brew install ImageMagick`
- Redis - `brew install redis`
- SQLite
- gcc 
- git

### Project Initialization

```
$ git clone https://github.com/duke-libraries/dul-hydra.git
$ echo -n '2.1.5' > dul-hydra/.ruby-version
$ echo -n 'dul-hydra' > dul-hydra/.ruby-gemset
$ cd dul-hydra
$ bundle install --without production
$ cp config/log4r.yml.sample config/log4r.yml
$ echo -n 'HELP_URL: http://library.duke.edu/' > config/local_env.yml
$ rake dul_hydra:config:samples
$ rake jetty:clean
$ rake db:migrate
```
