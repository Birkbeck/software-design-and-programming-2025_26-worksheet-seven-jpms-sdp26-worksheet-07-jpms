# Worksheet on the Java Platform Module System (JPMS)

These exercises are run from the **command line** and do not require 
any answers other than "walking through" the code steps.

## Exercise 1: Create a Hello World Module

Create a "Hello world!" module. Compile, Package, and Run it. This includes the following steps.

1) Observe the following directory structure, and check the contents of the 
`module-info.java` and `Hello.java` classes.

```
    hello-world
    	src
    		module-info.java
    		com
    			foo
    				Hello.java
```

where `hello-world` is the name of the project (or IntelliJ module, 
depending on how you wish to arrange things).

**module-info.java**

```java
module com.foo.main {
    // no definition yet
}
```

**com.foo.Hello.java**

```java
package com.foo;

public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello world!");
    }
}
```

2) Compile the module artefacts

`module-info.java` is a module descriptor file. It should be compiled along 
with other classes in the module.

```bash
cd hello-world
javac src/module-info.java src/com/foo/Hello.java -d dist
```

After compilation, the`hello-world/dist` folder should include the compiled 
module descriptor and `Hello.class`.

```
hello-world
	dist
		module-info.class
		com
			foo
				Hello.class
```

3) Run the module with `dist` folder

Add the `dist` directory to the module path to be able to resolve the `com.foo` 
module inside, and run the `com.foo.Hello` class inside the`com.foo` module.

```bash
java --module-path dist -m com.foo.main/com.foo.Hello
```

Output:
```
Hello world!
```

4) Package the modular app

We can package a standard Java module as a JAR (Java Archive) file. 
Then we can call it as modular JAR file.

```bash
jar --create --file hello.jar --main-class=com.foo.Hello -C dist .
```

After the jar command completed, verify that you have a `hello.jar` file 
in the current directory.

5) Run the module with a modular JAR file

We can also add modular JAR files to the `--module-path`.

```bash
java --module-path hello.jar -m com.foo.main/com.foo.Hello
```

Output
```
Hello world!
```

6) Link

`jlink` is a link tool for Java which has been present since Java 9. 
It creates a portable bundle of your application and a JRE.

- For Windows:

```bash
jlink --module-path "%JAVA_HOME%/jmods;hello.jar" --add-modules com.foo.main --launcher hello=com.foo.main/com.foo.Hello --output release 
```

Note that `%JAVA_HOME%` may need to be replaced by its value with backslashes replaced with slashes (depending on the shell). 

- For *nix (including macOS):

```bash
jlink --module-path $JAVA_HOME/jmods:hello.jar --add-modules com.foo.main --launcher hello=com.foo.main/com.foo.Hello --output release
```

After linking, you will have a special JRE which has `Hello` module included.
You can run the module with produced launcher.

- For Windows:

```bash
cd release
bin\hello.bat 
```
- For *nix (including macOS):

```bash
cd release
./bin/hello  
```

## Exercise 2: Control Access Between Modules

We will now use the `exports` and `requires` keywords to control **access** 
between modules:

- `exports`  declares which packages will be readable to outside modules;
- `requires`  declares which modules are needed to read/access.

Open the  `module-core` directory and study its structure: 

```
printer-client module
    printer-client
        src
            module-info.java
            com
                printer
                    client
                        PrinterClient.java
printer-impl module
    printer-impl
        src
            module-info.java
            com
                printer
                    impl
                        Printer.java       
```


In this practice exercise, you are going to experiment with the  `exports` 
and the `requires` keywords to understand them better.

### Case 1  — When `exports` and `requires` are not declared in module descriptor

Check that the `printer-client/module-info.java` 
file doesn’t include `requires` and that the`printer-impl/module-info.java` file 
doesn’t include `exports` keywords.

Compile the  `com.printer.component.implementation` and `com.printer.component.client` modules, 
and notice how the Java module system prevents access when `exports` and `requires` are missed.

**Compile modules**

```bash
javac printer-impl/module-info.java printer-impl/src/com/printer/impl/Printer.java -d dist/printer-impl 

javac printer-client/module-info.java printer-client/src/com/printer/client/PrinterClient.java -p dist/printer-impl -d dist/printer-client 
```


### Case2  — When `exports` is declared, but `requires` is not declared

Update the `printer-impl/module-info.java` descriptor file to export the  
`com.printer.impl` package to other modules.

**printer-impl/module-info.java**

```java
module com.printer.component.implementation {
    exports com.printer.impl;
}
```

Compile the  `com.printer.component.implementation` and `com.printer.component.client` modules,
and notice how the Java module system prevents access when `requires` is missed.

**Compile modules**

```bash
javac printer-impl/module-info.java printer-impl/src/com/printer/impl/Printer.java -d dist/printer-impl 

javac printer-client/module-info.java printer-client/src/com/printer/client/PrinterClient.java -p dist/printer-impl -d dist/printer-client 
```


### Case 3  - When `requires` is declared, but `exports` is not declared

Update the  `printer-impl/module-info.java` descriptor file to not export 
any package, and update `printer-client/module-info.java` to require 
the `com.printer.component.implementation` module.

**printer-impl/module-info.java**

```java
module com.printer.component.implementation {

}
```

**printer-client/module-info.java**

```java
module com.printer.component.client {
    requires com.printer.component.implementation;
}
```

Compile the `com.printer.component.implementation` and the `com.printer.component.client` modules, 
and notice how the Java module system prevents access when `exports` is missed.

**Compile modules**

```bash
javac printer-impl/module-info.java printer-impl/src/com/printer/impl/Printer.java -d dist/printer-impl 

javac printer-client/module-info.java printer-client/src/com/printer/client/PrinterClient.java -p dist/printer-impl -d dist/printer-client 
```


### Case 4  - When both `requires` and `exports` are declared

Update the `printer-impl/module-info.java` descriptor file to export 
the`com.printer.impl` **package**, and update the `printer-client/module-info.java`file 
to require the  `com.printer.component.implementation` **module**.


Compile the `com.printer.component.implementation` and `com.printer.component.client` modules, 
and note that the Java module system controls access among modules successfully.

**Compile modules**

```bash
javac printer-impl/module-info.java printer-impl/src/com/printer/impl/Printer.java -d dist/printer-impl 

javac printer-client/module-info.java printer-client/src/com/printer/client/PrinterClient.java -p dist/printer-impl -d dist/printer-client 
```

**Run modules**

```bash
java --module-path dist -m com.printer.component.client/com.printer.client.PrinterClient
```


### Exercise 3: Using Auto-Modules

Auto-modules is designed for smooth migration to the Java module system.

When a non-modular classic JAR file is added to module path (`--module-path` or `-p`), 
then it becomes an *auto-module*.

Note: All packages of an auto-module are readable by other modules.

Open the`auto-module` directory, and check that there is a non-modular 
`jansi-1.17.1.jar` file present in the `lib` folder. Then, edit 
the module descriptors for both 
the `com.printer.component.client`and `com.printer.component.implementation` modules.

**printer-client/module-info.java**

```java
module com.printer.component.client {
    requires com.printer.component.implementation;
}
```

**printer-impl/module-info.java**

```java
module com.printer.component.implementation {
    exports com.printer.impl;

    requires jansi; 
}
```

`jansi` is a non-modular JAR file, and it behaves like a module (auto-module) 
if it is added to the module path. The module name is resolved without the 
version part from the file name.

```java
package com.printer.impl;

import org.fusesource.jansi.AnsiConsole;

import static org.fusesource.jansi.Ansi.Color.*;
import static org.fusesource.jansi.Ansi.ansi;

public class Printer {
    public void print(String message) {
        AnsiConsole.systemInstall();
        System.out.println(ansi().fg(BLUE).a("This is a coloured output!"));
        System.out.println(ansi().fg(RED).a(message).fg(BLACK).a(""));
    }
}
```

**Compile modules**

```bash
javac printer-impl/module-info.java printer-impl/src/com/printer/impl/Printer.java -p lib -d dist/printer-impl

javac printer-client/module-info.java printer-client/src/com/printer/client/PrinterClient.java -p dist/printer-impl;lib -d dist/printer-client
```

Note that `;` in the list of paths needs to be replaced by `:` if run on a *nix (including macOS) machine; 
Windows PowerShell also requires to enclose `dist/printer-impl;lib` in double quotation marks: `"dist/printer-impl;lib"`.
The same applies to the run command below.

**Run modules**

```bash
java --module-path dist;lib -m com.printer.component.client/com.printer.client.PrinterClient
```

After compilation, run the auto-module app and verify that the console 
output is coloured with the `jansi` library.

## Exercise 4: Using the Unnamed Module

In this exercise, you are going to test access from the unnamed module to a module.

Open the `unnamed-module` folder and check that `printer-client` folder does not have a module descriptor file.
Compile the `com.printer.component.implementation` module and 
the class in the `printer-client` folder without a `module-info.java` descriptor file (as a non-module).


```bash
javac printer-impl/module-info.java printer-impl/src/com/printer/impl/Printer.java -d dist/printer-impl 

javac printer-client/src/com/printer/client/PrinterClient.java -p dist/printer-impl --add-modules com.printer.component.implementation -d dist/printer-client 
```

After compilation, run the non-modular `printer-client` and verify that it 
is able to access the exported packages from the unnamed module.

```bash
java --module-path dist --add-modules com.printer.component.implementation -cp dist/printer-client com.printer.client.PrinterClient 
```

You can also place both the non-modular `printer-client` and the modular `printer-impl` on the classpath, which results in both becoming part of the unnamed module

```bash
java -cp dist/printer-client;dist/printer-impl com.printer.client.PrinterClient 
```

Note that `;` in the list of paths needs to be replaced by `:` if run on a *nix (including macOS) machine;
Windows PowerShell also requires to enclose the paths in double quotation marks.


------

