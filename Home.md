# Kommentare und Ergänzungen zur d:swarm-Dokumentation

## Developer Install

### 13.

    pushd dswarm-graph-neo4j
    mvn -s /home/hagbeck/.m2/dswarm_settings.xml -U -PRELEASE -DskipTests clean package
    popd
    mv dswarm-graph-neo4j/target/graph-1.3-jar-with-dependencies.jar dswarm-graph-neo4j.jar

### 14.

    pushd dswarm
    mvn -s /home/hagbeck/.m2/dswarm_settings.xml -U -DskipTests clean install -Dconfig.file=/home/hagbeck/IdeaProjects/dswarm/dswarm.conf
    popd

### 15.

    pushd dswarm-backoffice-web; pushd yo
    sudo npm install
    bower install
    STAGE=unstable DMP_HOME=../../dswarm grunt build
    popd
    rsync --delete --verbose --recursive yo/dist/ yo/publish
    popd
