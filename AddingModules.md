## Modularity

UniLib has modular structure, this means that its functionality is separated into
smaller subprojects. If you don't need the whole library functionality for your plugin
you can just select modules that you need.

## Available Modules

1. **unilib-database-utils**
	- Database management module
	- Create databases, tables and requests with builders
	- Locate databases in world, plugin or custom directories
	- Store different data types (including Vector3f and Vector3i)
	- Update, remove and add new data into tables with builders
	- Don't require SQL syntax knowledge
2. **unilib-config-utils**
	- Config managment module
	- Create simple configs in .conf format (in plugin folder)
	- Store primitives and custom classes
	- Comment any entry with as many comments as needed
3. **unilib-terrain-materials**
    - Terrain Material data storage module
    - Contains all terrain materials as constants with IDs, names and average colors
    - Have additional methods to get terrain by ID/name or get grass by length

## How To Add Modules

### For Gradle

1. You need to create a custom configuration that extends `implementation` to allow required module
   to be included into plugin jar (before `dependencies` section).
2. In example below this is an `implAndInclude` configuration:

```groovy
configurations {
	implAndInclude
	implementation.extendsFrom(implAndInclude)
}
```

2. Add JitPack into your sources:

```groovy
repositories {
	mavenCentral()
	maven { url 'https://jitpack.io' }
}
```

3. Specify modules that you want to add in `dependencies` section.
   You need to do this in this format:
   `com.github.paulevsGitch.UniLib:MODULE_NAME:MODULE_VERSION`
   Replace `MODULE_NAME` with one of modules from the list, and `MODULE_VERSION` with version
   number (like 0.1.0) or commit (like a01c0649b7). Example:

```groovy
dependencies {
	// Plugin API
	implementation files('D:/SteamLibrary/steamapps/common/RisingWorld/_New Version/Data/SDK/PluginAPI.jar')
	
	// Module that we need
	implAndInclude 'com.github.paulevsGitch.UniLib:unilib-database-utils:a01c0649b7'
}
```

4. Add this section to allow your custom group be packed together with jar:

```groovy
jar {
	duplicatesStrategy(DuplicatesStrategy.EXCLUDE)
	from configurations.implAndInclude.asFileTree.files.collect { zipTree(it) }
}
```

5. Rebuild your project, the library should become available in your IDE and will be included into
   the project during building process.

### For Maven

I'm not completely sure how to add it with Maven, but most likely that module can be added
like this:

1. Add JitPack repository:

```xml
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
```

2. Add specified module dependency:
```xml
<dependency> 
	<groupId>com.github.paulevsGitch.UniLib</groupId> 
	<artifactId>unilib-database-utils</artifactId> 
	<version>a01c0649b7</version> 
</dependency>
```