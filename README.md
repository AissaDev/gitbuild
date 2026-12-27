# gitbuild

A minimal Java console example associated with a Jenkins build demonstration. The repository currently contains one class, `gitbuildtest.PrintDemo`, whose `main` method prints a short build-demo message.

## Technology

- Java
- Standard JDK compiler and runtime

No Maven or Gradle build file is currently included.

## Compile and run

From the repository root:

```bash
mkdir -p out
javac -d out gitbuilddemo/src/gitbuildtest/PrintDemo.java
java -cp out gitbuildtest.PrintDemo
```

## Scope

This is a small build-pipeline sample rather than a full application. No Jenkinsfile or automated pipeline definition is present in the current repository tree.
