At the Moment you only need these Dependencys!
In the Future you may have to Install the Plugin to use all Features.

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
        implementation 'com.github.DavidAllendorf:Minebase:1.1.0'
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
    <version>1.1.0</version>
</dependency>
```