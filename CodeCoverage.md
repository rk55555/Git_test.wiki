code coverage we find through :cobertura
mvn cobertura:cobertura 
we add in the pom.xml and the File  location is in the targetfolder/site/cobertura/index.html


```<project>```

```      <reporting>```

```     <plugins>```

```     <plugin>```

```     <groupId>org.codehaus.mojo</groupId>```

```     <artifactId>cobertura-maven-plugin</artifactId>```

```     <configuration>```

```        <formats>```

     ```            <format>html</format>```

     ```            <format>xml</format>```

    ```        </formats>```

    ```     </configuration>```

    ``` </plugin>```

    ``` </plugins>```

```     </reporting>```

``` </project>```