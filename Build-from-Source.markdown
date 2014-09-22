1. Clone TeeTime
__2. Install JCTools from Source__
 2. cd submodules/JCTools
 2. ``git submodule init``
 2. ``git submodule update``
 2. ``git pull origin master``
 2. ``JAVA_HOME=<path-to-java-8>``
 2. ``mvn install``
3. Build TeeTime with ``mvn jar:jar`` or install TeeTime with`` mvn install -DskiptTests``