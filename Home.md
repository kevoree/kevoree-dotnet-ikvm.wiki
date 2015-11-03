# IKVM procedure
## Java
The first step is to build a jar to compile.
To lighten the procedure we will build jar with external dependencies embedded.

To do so you should add the following configuration to you project's pom.xml and then run `mvn clean install`.
A file ${project.basedir}/target/${artifactId}-${version}-jar-with-dependencies.jar is generated.

	<plugin>
		<artifactId>maven-assembly-plugin</artifactId>
		<version>2.5.5</version>
		<configuration>
			<descriptorRefs>
				<descriptorRef>jar-with-dependencies</descriptorRef>
			</descriptorRefs>
		</configuration>
		<executions>
			<execution>
				<id>make-assembly</id> <!-- this is used for inheritance merges -->
				<phase>package</phase> <!-- bind to the packaging phase -->
				<goals>
					<goal>single</goal>
				</goals>
			</execution>
		</executions>
	</plugin>


# ikvm
Once the jar is build, the next step is to convert it into a dll.
To do so you ikvm must be installed : http://sourceforge.net/p/ikvm/wiki/Installation/

To command to convert a jar to a dll is : 
    `ikvmc -target:library -reference:dependency-from-java.dll target.jar`

The -reference part if optional if not needed.

**Note :** If a class if found in target.jar and dependency-from-java.dll it will be ignored in target.dll


# NuGet
Once compiled using ikvm the component can be publish to NuGet.
To do so update the .nuspec description file and publish it.
Do not forget to commit and tag the published version repository.

# Important points
## Naming conventions
Source jar (${NAME}.jar), target dll (${NAME}.dll) and nuget packaged file (lib/${NAME}.dll) should have the same name. If this rules is not followed visual studio is not able to identify assemblies at runtime.

## NuGet dependencies to IKVM
Each component build with ikvm and publish to NuGet should declare as a dependency the *exact* IKVM version which was used to build it (you should not allow a minimal version number).

For example if I use IKVM v7.2.4630.5 to build a component I will add `<dependency id="IKVM" version="[7.2.4630.5]" />` to my dependencies (the brackets are important).