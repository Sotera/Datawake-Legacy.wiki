## Quick Start / Local Development Environemnts using Vagrant

### Deploy the vagrant vm to start a local datawake instance

While the datawake is designed to operate in conjunction with a cluster running kafka, storm, hbase and impla and web crawlers a local deployment is great for developemnt and integration.  For easy set up of development environemtns we use Vagrant.

1. Install [Vagrant](https://www.vagrantup.com/)  tested with version 1.6.5
2. If you don't already have a virtualization solution install [Virtual Box](https://www.virtualbox.org/)
3. clone this repo
4. execute the 'vagrant up' command from the directory containing VagrantFile


### Install the chrome browser plugin

[Install the plugin](https://github.com/Sotera/Datawake/wiki/Browser-Plugin)

### Test it out

####  Datawake Live

Datawake Live refers to the collection of datawake features used live from the web browser while a user is searching / interacting with internet content.


open a new tab


[[images/newtab.png]]


This the new tab screen when you have datawake enabled.  Normally you would have to sign in, but by default your user is mocked to be "John Doe"

1. Click ON at the top of the page to enable datawake recording.
2. Under 'Domain:' use the drop down to select "memex_program"
3. Under 'Create New Trail' type 'firsttrail' and hit enter.

[[images/newtab_withtrail.png]]


1. In the search bar at the top of the page enter the term 'darpa memex' and press enter
2.  Once the search results are loaded you should see a small blue "1" on the datawake icon at the top right of your screen.  The one indicates that the current page has been viewed one time using the datawake.  Its blue because there are no 'domain hits' (see the wiki for information about domains).
3.  Press the datawake icon to view information about the current page.
4.  Finally click on the link for the first search result (http://www.darpa.mil/NewsEvents/Releases/2014/02/09.aspx)

[[images/first_query.png]]

1. Once the page is loaded the datawake icon should now show a red number indicating that there is a domain hit on this page.
2. Scroll down to the bottom of the page and hover over the highlighted term.  You should see a popup showing the extracted term and provding links to external domain specific tools.  (If no term is highlighted or the badge at the top of the page isn't read try hitting the refresh button, while it should load correctly right away sometimes the services in the VM can lag behind) 
3.  You can also click on the datawake icon as you did before to see all the information extracted from the current page.


**If after refreshing the page no terms are extracted it means something went wrong.  This sometimes happens with the vagrant VM deployment.  Go to the command line and run**

`
vagrant reload
`

**and try again after the VM has been reloaded**

[[images/feature_hover.png]]


#### Datawake Forensic

Datawake Forensic refers to the collection of datawake features used to view an analyze datawake data.

1. Turn the datawake off or use a different chrome user or incognito tab to visit [localhost:8088/forensic](http://localhost:8088/forensic)
2. Under Trail near the bottom right of the screen click drop down and select your trail.
3.  On the left of the screen under 'Link Options' click 'browse path - with adjacent emails'
4.  A graph showing the pages you visited and the emails extracted from them will be displayed.

[[images/forensic.png]]


#### Domain Loading

For more about domains see [domains](https://github.com/Sotera/Datawake/wiki/Domains)

The default example contains a domain consisting of some darpa memex program information.  You can easily add your own domains.

Create a new empty csv file called mydomain.csv, and edit the file to add your domain information:
```
email,myemail@gmail.com
phone,5555555555
website,http://www.mywebsite.com
```

Open the [domain-loader](http://localhost:8088/domain-loader)
Under 'Domain Name' enter "mydomain"
Under 'Domain Description' enter 'silly example'
Choose select file, select mydomain.csv and hit submit

[[images/mydomain.png]]

For more information about domains view the [domains wiki page](https://github.com/Sotera/Datawake/wiki/Domains).
