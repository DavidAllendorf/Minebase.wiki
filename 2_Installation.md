Download and move the Plugin to your Server-Plugin-Folder.
Download [here](https://github.com/DavidAllendorf/Minebase/releases)

# Dependencys
## Gradle

Add it in your root settings.gradle at the end of repositories: 
```gradle
dependencyResolutionManagement { 
	repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS) 
	repositories { 
		mavenCentral() 
		maven { url 'https://jitpack.io' } 
	} 
}
```

Add the dependency:  
```gradle	
dependencies {
        implementation 'com.github.DavidAllendorf:Minebase:MC1.21.11_V1.2.4'
}
```
## Maven
Add to pom.xml:
```xml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```

Add the dependency:
```xml
<dependency>
    <groupId>com.github.DavidAllendorf</groupId>
    <artifactId>Minebase</artifactId>
    <version>MC1.21.11_V1.2.4</version>
</dependency>
```