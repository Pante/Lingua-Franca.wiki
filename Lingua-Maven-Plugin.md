### Configuring the lingua-maven-plugin

The Lingua Maven Plugin is an add-on for the Lingua Franca library. It provides compile-time linting and generation of embedded locale files via the `lint` and `generate` goals respectively. Each goal is optional and can be omitted. By default, both goals scans and generates the embedded locale files relative to `${project.dir}/src/main/resources` folder. 

The following example illustrates the configuration of the resources folder for the lingua-maven-plugin:
```XML
<build>
    <plugin>
        <groupId>com.karuslabs</groupId>
        <artifactId>lingua-maven-plugin</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <configuration>
            <!-- Denotes a custom resources folder -->
            <resources>${project.dir}/path/to/folder</resources> 
        </configuration>
        <executions>
            <execution>
                <goals>
                    <!-- Lints the usage of Lingua Franca annotations in the project -->
                    <goal>lint</goal>
                    <!-- Generates the embedded template locale file(s) at compilation -->
                    <goal>generate</goal>
                </goals>
            </execution>
        </executions>
    </plugin>
</build>
```

### Futher information
For more information, please refer to the [Javadoc](https://repo.karuslabs.com/repository/lingua-franca-project/1.0.0/lingua-maven-plugin/apidocs/overview-summary.html)