## Quick Start / Local Development Environemnts using Vagrant

### Deploy the vagrant vm to start a local datawake instance

While the datawake is designed to operate in conjunction with a cluster running kafka, storm, hbase and impla and web crawlers a local deployment is great for developemnt and integration.  For easy set up of development environemtns we use Vagrant.

1. Install [Vagrant](https://www.vagrantup.com/)
2. If you don't already have a virtualization solution install [Virtual Box](https://www.virtualbox.org/)
3. clone this repo
4. execute the 'vagrant up' command from the directory containing VagrantFile


### Install the chrome browser plugin

[Install the plugin](https://github.com/Sotera/Datawake/wiki/Browser-Plugin)

### Test it out

open a new tab


[[images/newtab.png]]


This the new tab screen when you have datawake enabled.  Normally you would have to sign in, but by default your user is mocked to be "John Doe"

1. Click ON at the top of the page to enable datawake recording.
2. Under 'Domain:' use the drop down to select "memex_program"
3. Under 'Create New Trail' type 'first trail' and hit enter.

[[images/newtab_withtrail.png]]


1. In the search bar at the top of the page enter the term 'darpa memex' and press enter
2.  Once the search results are loaded you should see a small blue "1" on the datawake icon at the top right of your screen.  The one indicates that the current page has been viewed one time using the datawake.  Its blue because there are no 'domain hits' (see the wiki for information about domains).
3.  Press the datawake icon to view information about the current page.
4.  Finally click on the link for the first search result (http://www.darpa.mil/NewsEvents/Releases/2014/02/09.aspx)

[[images/first_query.png]]

1. Once the page is loaded the datawake icon should now show a red number indicating that there is a domain hit on this page.
2. Scroll down to the bottom of the page and hover over the highlighted term.  You should see a popup showing the extracted term and provding links to external domain specific tools.  (If no term is highlighted or the badge at the top of the page isn't read try hitting the refresh button, while it should load correctly right away sometimes the services in the VM can lag behind)
3.  You can also click on the datawake icon as you did before to see all the information extracted from the current page.

[[images/feature_hover.png]]

