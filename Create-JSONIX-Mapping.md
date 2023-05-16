# Get .jar file from repo

Navigate to [Releases](https://github.com/highsource/jsonix-schema-compiler/releases) page.
Access latest release
Download jsonix-schema-compiler-full-<VERSION>.jar

# Run Docker image with OpenJDK8 to run the compiler jar

Copy the jsonix-schema-compiler-full-<VERSION>.jar and the .xsd schema file into the same directory
Navigate to the directory
Run the following command to start the Docker container that will have a mount bind
- `$ docker run --rm -v "$(pwd)":/jsonix/ -w /jsonix -it --entrypoint /bin/bash adoptopenjdk/openjdk8:jre8u282-b08`
Once you have a command line similar to `root@23adcec3b5eb:/jsonix#` you can run the following command
- `$ java -jar jsonix-schema-compiler-full-<VERSION>.jar -p <NAME> **.xsd`

## Resulting <NAME>.js

The js file created from the command is accessible in the directory the .jar and .xsd were copied to. It is a module factory. The only part required for using the marshalling and unmarshalling commands is the object the factory returns.
Copy the object and rename using best practices.