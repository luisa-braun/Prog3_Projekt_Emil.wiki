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

<img width="1164" height="477" alt="image" src="https://github.com/user-attachments/assets/fc2121e7-2939-40d2-b729-63fe9dbdfdd4" />

