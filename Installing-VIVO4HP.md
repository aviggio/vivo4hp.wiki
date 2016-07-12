# Installing VIVO and Karma

Per instructions at https://github.com/lawlesst/vivo-vagrant

1. Download and install Virtualbox
2. Download and install Vagrant
3. Clone git@github.com:lawlesst/vivo-vagrant.git -- I use GitHub Desktop client for Mac
4. Bring up command line app


     $ cd ~\GitHub\lawlesst\vivo-vagrant

     $ vagrant up

5. This process will take several minutes depending on the speed of our computer and Internet connection -- when it is complete you should see a "VIVO Installed" message.
6. To install Karma, you must log into the virtual machine, change one script file's permission, and run that script:


     $ vagrant ssh

     $ chmod o+x /home/vagrant/provision/karma.sh

     $ sudo /home/vagrant/provision/karma.sh install

# Installing Karma

Karma likes having lots of memory to operate in. This isn't always highly available in a virtual machine environment, so you might want to install Karma locally. Per information at https://github.com/usc-isi-i2/Web-Karma/wiki/Installation

1. Install Java Development Kit (JDK 8 Update 92) for Mac
2. Install Maven 3.x

 * /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
 * brew install maven

3. Build/install Karma after changing to root of Karma directory downloaded from GitHub

 * mvn clean install

4. Launch Karma's web app

 * cd karma-web
 * mvn jetty:run

5. Bring up Karma in a local web browser at http://localhost:8080

# Using Karma

1. Import From File

 * OWL Ontology: vivo-isf-public-1.6.owl.xml
 * OWL Ontology: vivo4hp.owl
 * XML: ODBN profiles XML file

2. PyTransforms

 * uri = Person URI
 * label = Person label
 * url = ODNB DOI

3. Add outgoing link for vCard

## Issues

1. XXX: issue with ODNB titles, e.g., http://www.oxforddnb.com/view/article/63416 lists Anstruther as "Sir" and "diplomat and politician", but not seeing the latter in ODNB XML
2. Edit mission RDF output in Atom, and search "http(.*)" and replace with <http$1> to fix an issue with diplomat role URIs coming over as literals
3. Think ahead about rdfs:label for individuals -- descriptive names are useful
4. Is possible to trigger low level exceptions that crash VIVO web app if you ingest RDF triples with unexpected values like string literals as URIs or URIs containing square brackets []
5. Example PyTransform to strip problem chars from URIs = return getValue("Receiving_country_1").translate({ord(i):None for i in ' []()&?'})