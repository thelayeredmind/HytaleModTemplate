requirement open-jdk-25 and maven

```ps
choco install maven
```

groupId + ArtifactName have to match in `src/main/resources/manifest.json` and `pom.xml`

copy task_template/tasks.json to .vscode and set your environment settings

Use ctrl+T to run tasks

launch.ps1 server script to start server on localhost

Install the HytaleServer.jar dependency in maven

```ps
mvn install:install-file `
>>     -Dfile="HytaleServer.jar" `    
>>     -DgroupId="com.hypixel.hytale" `
>>     -DartifactId="HytaleServer-parent" `
>>     -Dversion="1.0-SNAPSHOT" `
>>     -Dpackaging="jar"
```

Inside the server CLI enter `/plugin load groupId:ArtifactName`