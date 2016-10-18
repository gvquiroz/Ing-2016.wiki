To develop the application you need a sophisticated text editor for code; it could be Sublime Text, Atom or any other.
Then for running tests we use Vagrant that allows us to have a unified development environment.

## Vagrant on Linux

To take the portable development environment on Vagrant, sitting in the proyect folder on console, you have to  take this commands:
* vagrant up
* vagrant ssh -> to get into the Virtual Machine.
* cd /vagrant -> to get into the share folder on Vagrant.

Then for running tests:
* bundle install --without staging production -> to install dependencies.
* bundle exec rake

If you want to check the aplication in your browser, you need to execute into Vagrant:

* PADRINO_ENV=development bundle exec rake db:migrate
* PADRINO_ENV=development bundle exec rake db:seed
* bundle exec padrino start

