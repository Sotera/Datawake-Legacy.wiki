## Quick Start / Local Development Environemnts using Vagrant

While the datawake is designed to operate in conjunction with a cluster running kafka, storm, hbase and impla and web crawlers a local deployment is great for developemnt and integration.  For easy set up of development environemtns we use Vagrant.

1. Install [Vagrant](https://www.vagrantup.com/)
2. If you don't already have a virtualization solution install [Virtual Box](https://www.virtualbox.org/)
3. clone this repo
4. execute the 'vagrant up' command from the directory containing VagrantFile
5. visit [localhost:8088/domain-loader](http://localhost:8088/domain-loader) to esnure everythign is up and running.
