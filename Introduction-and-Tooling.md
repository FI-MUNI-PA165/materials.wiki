# Java EE vs Java SE
Java EE (Enterprise Edition) is a **set of specifications and technologies** for building and running **enterprise-level Java applications**. It provides a platform for developing and deploying large-scale, multi-tier, secure, and robust network applications. It includes APIs for technologies such as Servlets, JSPs, EJBs, JPA, JMS, and more, which are not present in Java SE (Standard Edition).

On the other hand, Java SE is a **set of basic Java technologies and libraries** designed for developing **desktop applications and applets**. It provides the core features of the Java programming language and a minimal set of libraries for developing basic applications.

In summary, Java SE is a subset of Java EE and provides a basic platform for developing Java applications, while Java EE offers a comprehensive platform for developing enterprise-level Java applications. 

This course is not primarily about Java EE, but about enterprise application design and development in general. 

# IDE
There are many IDEs available for Java programming, each with its own set of features and tools. In this course, we will be using **IntelliJ IDEA**. As students, you have access to the **Ultimate Edition** (for educational purposes only) for one year. All you have to do is create a JetBrains account (if you don't already have one) with your university email and [apply for the Educational License](https://www.jetbrains.com/community/education/#students). Or you can [download the Community Edition](https://www.jetbrains.com/idea/download) for free, which has some limitations. 

**Important:** This IDE is installed on all computers in B130 and is accessible through modules. Use the following commands to add and run the IDE:
```shell
  module add idea
  idea.sh &
```

## IntelliJ IDEA
Here are some recommended settings, keyboard shortcuts and other tips to help improve your productivity. 
 
## Settings
You can open your settings with `Ctrl+Alt+S` or through _File → Settings_.

**Note:** These settings are just a personal preference.

- Editor → Code Style → Java
  - Class count to use import with “*”: 5
  - Names count to use static import with “*”: 3
- Build, Execution, Deployment → Build Tools → Maven → Importing
  - Automatically download: ☑️ Sources ☑️ Documentation ☑️ Annotations

## Keyboard Shortcuts
Here are some important keyboard shortcuts (Windows), which can come in handy. You can find a complete list of keyboard shortcuts [here](https://www.jetbrains.com/help/idea/mastering-keyboard-shortcuts.html)
<html>
<body>
<!--StartFragment-->

Shortcut | Action
-- | --
Double `Shift` | Search Everywhere
`Ctrl+Shift+A` | Find Action
`Alt+Enter` | Show Context Actions
`Ctrl+B` / `Middle Mouse` | Go To Declaration
`Ctrl+/` | Add/remove line or block comment
`Ctrl+Alt+L` | Reformat code
`Ctrl+P` | Parameter Info
`Ctrl+Q` | Quick Documentation
`Alt+Insert` | Generate…
`Ctrl+Alt+S` | Open Settings

<!--EndFragment-->
</body>
</html>

## Live Templates
Live Templates are pre-defined code snippets designed to save time and improve productivity by reducing the amount of manual typing and reducing the possibility of typos and other errors.

<details>
<summary>Here are some examples</summary>

`psfs`

```java 
public static final String
```

`main` / `psvm`

```java
public static void main(String[] args){  }
```

`sout`
```java
System.out.println();
```

`fori`
```java
for (int i = 0; i < ; i++) {

}
```

`ifn`
```java
if (var == null) {

}
```
</details>

You can also configure your own live templates in _Settings -> Editor -> Live Templates_

## Tips
### Scratch Files
Scratch Files are temporary files that allow developers to quickly write and test code snippets outside of a larger project. They provide a convenient way to try out code ideas, test a hypothesis, or experiment with new technologies or libraries, without the need to create a new project or add the code to an existing project.
You can open a new Scratch File with `Ctrl+Shift+Alt+Insert` (or by Double `Shift` and typing `Scratch File`) and selecting the language of your choice.

### Downloading Java
In this course, we will be working with Java 17, the latest LTS version. You can either download an OpenJDK yourself, or you can use IntelliJ IDEA to download it for you (we recommend the latter). To download the OpenJDK using IntelliJ IDEA, you have to open a project (any, or create a new one), go to _File -> Project Structure_ and here you can choose the SDK, which will be used for your current project. If you don't see Java 17, you can _Add SDK -> Download JDK_, select `Version: 17` and choose a vendor (e.g. Eclipse Temurin (AdoptOpenJDK HotSpot)).

# Build tool
Build tools are software tools that automate the process of **building and deploying applications**. Their main goal is to free developers from repetitive tasks and allow them to focus on writing and testing code.

The most commonly used build tools for Java are Maven, Gradle and Ant. In this course, we will be using [Apache Maven](https://maven.apache.org/).

## Maven
Maven is an open-source build tool for Java-based projects. We will be using Maven 3.8.7. You can download Maven [here](https://maven.apache.org/download.cgi) and then follow the installation instructions [here](https://maven.apache.org/install.html). 

**Note**: If you are working on a school PC, Maven should be already installed. You can verify that Maven is installed correctly by running the command `mvn --version`. Be aware that the terminal in IntelliJ IDEA can use a different Maven version than the one you have installed on your computer.

## Archetypes
An Archetype is a **template** or a **blueprint** for creating a Maven project structure. It helps to standardize the structure of a Maven project and provides a starting point for developers to build their projects on.

### Creating a Maven project
At the same time, Maven has a built in plugin called `archetype` (more later about plugins), which can be used for generating a new project based on an archetype (a.k.a blueprint). You can call maven plugins in this format: `mvn [plugin:goal]`. Here's the call for the `archetype` plugin with the `generate` goal:
```cmd
mvn archetype:generate
```

This will start an **interactive program** for creating a new Maven project based on an archetype. First, it starts downloading existing archetypes from Maven's central repository. Then it shows a list of archetypes and prompts you to choose one (by it's number) from the internal catalog (default value should be for the archetype `org.apache.maven.archetypes:maven-archetype-quickstart` - an archetype which contains a sample Maven project) and the version of the archetype (defaults for latest). 
After selecting an archetype, it then asks you to enter values for:
- `groupId` - unique identifier of the organization or group, usually the reverse domain name (e.g. cz.muni.fi.pa165)
- `artifactId` - unique base name of the artifact
- `version`
- base package name

The last step is to confirm the entered values and Maven takes care of the rest and creates a project based on your input.

You can also run the plugin in **non-interactive** (batch) mode and supply all the necessary information as options:
```bash
mvn -B archetype:generate -DgroupId=cz.muni.fi.pa165 -DartifactId=mvn-demo -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.4
```

**Note**: You can also create a new Maven project using IntelliJ IDEA in _File -> New -> Project_. Select Maven on the left side, choose an archetype (or click Next for default) and fill in the groupId, artifactId and version.

The created project should have a directory structure following the Maven convention:
```
mvn-demo
|-- pom.xml
`-- src
    |-- main
    |   `-- java
    |       `-- cz
    |           `-- muni
    |               `-- fi
    |                   `-- pa165
    |                       `-- App.java
    `-- test
        `-- java
            `-- cz
                `-- muni
                    `-- fi
                        `-- pa165
                            `-- AppTest.java
```

## POM
The **POM** (Project Object Model) is the basic unit of work in Maven and is defined by the `pom.xml` file. It contains information about a Maven project, including its groupId, artifactId, version, dependencies, build configurations and plugins.

Here is an example of a minimal POM:
```xml
<project>
  <modelVersion>4.0.0</modelVersion>
 
  <groupId>cz.muni.fi.pa165</groupId>
  <artifactId>mvn-demo</artifactId>
  <version>1</version>
</project>
```

A POM requires that its groupId, artifactId, and version be configured. These three values form the project's fully qualified artifact name. If the configuration details are not specified, Maven will use their defaults inherited from the Super POM, which is Maven's default POM.

## Dependency management
Dependency management is a core feature of Maven. You can define your project's dependencies in `<dependencies>` element in the POM file and Maven will automatically download and manage these dependencies for you. When a Maven project is built, Maven first evaluates its direct dependencies and downloads them from the local or remote repository. Maven then evaluates the dependencies of those dependencies and downloads any necessary components, and so on. This process continues until all transitive dependencies have been resolved and the entire dependency tree has been constructed.

An example of a dependency:
```xml
...
    <dependencies>
      <dependency>
        <groupId>group-a</groupId>
        <artifactId>artifact-a</artifactId>
        <version>1.0</version>
      </dependency>
    </dependencies>
...
```

Sometimes you may need to define a concrete version of a library without actually including it in the build for that project. This is done by declaring the dependency in `<dependencyManagement>` element in your POM. This can be very useful, particularly when working with **multi-module projects**. Centralizing the management of dependencies in this way can greatly simplify the task of maintaining consistency and control across a project and its sub-modules.

Another scenario where the `<dependencyManagement>` element comes in handy is when multiple libraries have **transitive dependencies** on different versions of the same library. While Maven has a method for determining which version should be included in the build, you have the option to specify your desired version by including the library in the `<dependencyManagement>` section. Essentially, whenever Maven encounters a dependency while downloading it - either directly or transitively - it will first check the `<dependencyManagement>` element in your project's POM (or any inherited from a parent POM). If the dependency is defined there, Maven will use the specified version.

## Plugins
Maven plugins are components that extend the capabilities of Maven by adding additional goals and functionalities. Plugins are written in Java and can be created and distributed by anyone. Maven provides a large repository of plugins that are available for use, and you can also create and use your own custom plugins. You can find a complete list of Maven's core plugins in the [documentation](https://maven.apache.org/plugins/index.html).

Maven plugins are executed during specific **phases of the Maven build lifecycle** (more about Build lifecycles in the next section), and they can be configured using parameters defined in the POM file. You can also use the `<pluginManagement>` section in the same way as the `<dependencyManagement>`. In fact, if you take a look at the sample project generated earlier, the POM includes a list of default plugins and their version inside the `<pluginManagement>`.

### Example
For example, to configure `exec-maven-plugin`, you can add this to your `<plugins>` section in your POM:

```xml
...
  <plugins>
    <plugin>
      <groupId>org.codehaus.mojo</groupId>
      <artifactId>exec-maven-plugin</artifactId>
      <version>3.1.0</version>
      <executions>
        <execution>
          <id>run-main-class</id>
          <phase>compile</phase>
          <goals>
            <goal>java</goal>
          </goals>
          <configuration>
            <mainClass>cz.muni.fi.pa165.App</mainClass>
          </configuration>
        </execution>
      </executions>
    </plugin>
  </plugins>
...
```

In this example, we are configuring the **Exec Maven Plugin** to run the Main class in the `compile` build phase. The plugin is defined with its group ID, artifact ID and the version number, which allow Maven to identify the plugin in the repository. The `<executions>` section is used to specify the plugin's execution configuration. In this case, we're defining a single execution with an `id`, a `phase`, and a `goal` to be executed (this plugin has two goals - `java`, which is used to execute a java Main class, and `exec`, which can be used to run custom scripts or programs as part of your build process). The `<configuration>` section is used to specify the plugin's configuration options, such as the main class to be run (`cz.muni.fi.pa165.App` in this case).

## Build lifecycle
Maven is based around the central concept of a **build lifecycle**. A **build lifecycle** is a well-defined sequence of **build phases** that define the steps involved in building the project. Each phase represents a stage in the build process and is executed in a specific order. There are three built-in lifecycles: 
- `default` - handles the project deployment 
- `clean` - handles project cleaning
- `site` - handles the creation of your project's web site

Each of these build lifecycles is defined by a different list of build phases. For example, the `default` lifecycle includes the following phases:
1. `validate`: Validates the project is correct and all necessary information is available.
2. `compile`: Compiles the source code of the project.
3. `test`: Tests the compiled source code using a suitable unit testing framework.
4. `package`: Packages the compiled code in its distributable format, such as JAR.
5. `verify`: Runs any checks to verify the package is valid and meets quality criteria.
6. `install`: Installs the package into the local repository, making it available to other projects.
7. `deploy`: Copies the final package to the remote repository for sharing with other developers and projects.

### What are build phases made of ?
Each phase in the lifecycle can execute one or more Maven **plugin goals**, which perform specific tasks related to that phase. You can use command line calls to call Maven phases and/or plugin goals. When executing a phase, Maven will execute each lifecycle phase in order **up to the specified phase**. In other words, you only need to call the last build phase that you want to execute and Maven will automatically execute all the previous phases.

Build phases are then made up of **plugin goals**. Plugin goals can be bound to multiple build phases, in which case they will be called in all of those phases. Furthermore, a build phase can also have zero or more goals bound to it. If a build phase has no goals bound to it, that build phase will not execute.

### So how can Maven build the project with minimal POM?

There are two ways, how to assign tasks to build phases. The first, and most common way, is to set the packaging for your project via the equally named POM element `<packaging>`. Some of the valid packaging values are `jar`, `war`, `ear` and `pom`. If no packaging value has been specified, it will default to `jar`. Each packaging contains a list of goals to bind to a particular phase. So even though you don't specify any goals explicitly, just by using the default packaging, a set of plugin goals are automatically assigned to some of the build phases.

The second way to add goals to phases is to configure some plugins in your `pom.xml`. This was demonstrated in the Plugins section.

You can find out more about how Maven works in the [official documentation](https://maven.apache.org/).

***
Sources:
https://maven.apache.org/
https://www.jetbrains.com/help/idea