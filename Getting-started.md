In order to get started you would need to add the libary to your project using **maven** or **gradle**

***

Maven Dependency:
```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>

	<dependency>
	    <groupId>com.github.TryDev07</groupId>
	    <artifactId>TriteJection</artifactId>
	    <version>v1.1.0</version>
	</dependency>
```


Gradle dependency:
```gradle
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}

	dependencies {
	        implementation 'com.github.TryDev07:TriteJection:v1.1.0'
	}
```

