1. Clone
2. Install JCTools from Source
 2.1 cd submodules/JCTools
 2.2 git submodule init
 2.3 git submodule update
 2.4 git pull origin master
 2.5 JAVA_HOME=<path-to-java-8>
 2.6 mvn install
3. ``mvn jar:jar`` or `` mvn install -DskiptTests``