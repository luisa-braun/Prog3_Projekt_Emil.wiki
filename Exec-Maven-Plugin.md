# Ausführung
Maven Projekt kann jetzt direkt mit **mvn exec:java** ausgeführt werden

# Code
> In der pom.xml eingefügt:

```
<plugin>
          <groupId>org.codehaus.mojo</groupId>
          <artifactId>exec-maven-plugin</artifactId>
          <version>3.3.0</version>
            <configuration>
                <mainClass>de.emil.pr3.WorkScheduleManager</mainClass>
            </configuration>
</plugin>
```

