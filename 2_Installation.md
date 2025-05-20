# Dependencys
## Gradle
Add it in your root settings.gradle at the end of repositories:
`	dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://jitpack.io' }
		}
	}`
Add the dependency
`	dependencies {
	        implementation 'com.github.DavidAllendorf:Minebase:1.1.0'
	}`
## Maven