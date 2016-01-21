```
$ git clone https://github.com/duke-libraries/dul-hydra.git
$ cd dul-hydra
$ bundle install --without production
$ cp config/log4r.yml.sample config/log4r.yml
$ rake dul_hydra:config:samples
$ rake jetty:clean
$ rake db:migrate
```

- Create `config/local_env.yml`