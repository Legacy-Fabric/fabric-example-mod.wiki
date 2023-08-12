⚠️ Chocoloom is not supported by us and things might break! ⚠️

### 1. Add Plugin repo

In `settings.gradle` you need to add Jitpack as a maven.

```diff
pluginManagement {
	repositories {
		maven {
			name = "Fabric"
			url = "https://maven.fabricmc.net/"
		}
		maven {
			name = "legacy-fabric"
			url = "https://repo.legacyfabric.net/repository/legacyfabric/"
		}
+ 		maven {
+			name = 'Jitpack'
+			url = 'https://jitpack.io'
+		}
		gradlePluginPortal()
	}
}
```

### 2. Change loom version

The fabric-loom version needs to be changed to a commit hash from this repo https://github.com/Chocohead/Fabric-Loom.

```diff
plugins {
-	id "fabric-loom" version "1.0-SNAPSHOT"
+	id "fabric-loom" version "f7d1318"
}
```

### Additional info

Additional info be found here https://github.com/Chocohead/Fabric-Loom#readme