# Gradle Multi-Root Workspace Setup Guide

## Overview
This guide will help you set up a multi-root Java workspace using Gradle instead of Eclipse project files. You'll create a new workspace with the same structure as your current OSP workspace but managed by Gradle.

## Prerequisites
- Java JDK installed
- Gradle installed (or use the Gradle wrapper)
- VS Code with Extension Pack for Java

## Current Project Structure

```
osp-worskspace-gradle/
├── 00-core/                     # Core libraries folder
│   └── osp/                     # OSP core library
│       ├── bin/
│       └── src/
├── 01-manuals/                  # Manuals and guides folder
│   ├── csm/                     # CSM project
│   │   ├── bin/
│   │   ├── lib/
│   │   └── src/
│   └── osp_guide/               # OSP Guide project
│       ├── bin/
│       ├── lib/
│       └── src/
└── GRADLE_SETUP_GUIDE.md        # This guide
```

## Project Structure After Gradle Setup

```
osp-worskspace-gradle/
├── settings.gradle              # Multi-project configuration
├── build.gradle                 # Root build configuration (optional)
├── gradle/                      # Gradle wrapper files
├── gradlew                      # Gradle wrapper script (Unix)
├── gradlew.bat                  # Gradle wrapper script (Windows)
├── 00-core/
│   └── osp/
│       ├── build.gradle         # OSP core build config
│       ├── bin/
│       └── src/
├── 01-manuals/
│   ├── csm/
│   │   ├── build.gradle         # CSM build config
│   │   ├── bin/
│   │   ├── lib/
│   │   └── src/
│   └── osp_guide/
│       ├── build.gradle         # OSP Guide build config
│       ├── bin/
│       ├── lib/
│       └── src/
├── workspace.code-workspace     # VS Code multi-root workspace file
└── GRADLE_SETUP_GUIDE.md
```

## Step-by-Step Instructions

### Step 1: Navigate to Your Workspace

```bash
cd /storage/develop/osp-worskspace-gradle
```

You already have the directory structure in place with:
- `00-core/osp/` - Your core OSP library
- `01-manuals/csm/` - CSM project
- `01-manuals/osp_guide/` - OSP Guide project

### Step 2: Initialize Gradle Multi-Project

Create a `settings.gradle` file in the root directory:

```gradle
rootProject.name = 'osp-workspace'

// Include all projects
include 'osp'
include 'csm'
include 'osp_guide'

// Map project names to their actual directories
project(':osp').projectDir = file('00-core/osp')
project(':csm').projectDir = file('01-manuals/csm')
project(':osp_guide').projectDir = file('01-manuals/osp_guide')
```

### Step 3: Create Build Configuration for OSP Core Library

Create `00-core/osp/build.gradle`:

```gradle
plugins {
    id 'java-library'
}

group = 'org.opensourcephysics'
version = '1.0.0'

repositories {
    mavenCentral()
}

// Use existing src directory structure
sourceSets {
    main {
        java {
            srcDirs = ['src']  // Keep your existing 'src' directory
        }
    }
}

dependencies {
    // Add any external dependencies here
    // Example: implementation 'com.google.guava:guava:31.1-jre'
}

java {
    sourceCompatibility = JavaVersion.VERSION_11
    targetCompatibility = JavaVersion.VERSION_11
}
```

### Step 4: Create Build Configuration for CSM Project

Create `01-manuals/csm/build.gradle`:

```gradle
plugins {
    id 'java'
    id 'application'
}

group = 'org.opensourcephysics'
version = '1.0.0'

repositories {
    mavenCentral()
}

// Use existing src directory structure
sourceSets {
    main {
        java {
            srcDirs = ['src']
        }
        resources {
            srcDirs = ['lib']  // If lib contains resources
        }
    }
}

dependencies {
    // Depend on the core OSP library
    implementation project(':osp')
}

java {
    sourceCompatibility = JavaVersion.VERSION_11
    targetCompatibility = JavaVersion.VERSION_11
}

// Configure the main class if you have one
// application {
//     mainClass = 'org.opensourcephysics.csm.MainClass'
// }
```

### Step 4b: Create Build Configuration for OSP Guide Project

Create `01-manuals/osp_guide/build.gradle`:

```gradle
plugins {
    id 'java'
    id 'application'
}

group = 'org.opensourcephysics'
version = '1.0.0'

repositories {
    mavenCentral()
}

// Use existing src directory structure
sourceSets {
    main {
        java {
            srcDirs = ['src']
        }
        resources {
            srcDirs = ['lib']  // If lib contains resources
        }
    }
}

dependencies {
    // Depend on the core OSP library
    implementation project(':osp')
}

java {
    sourceCompatibility = JavaVersion.VERSION_11
    targetCompatibility = JavaVersion.VERSION_11
}

// Configure the main class if you have one
// application {
//     mainClass = 'org.opensourcephysics.guide.MainClass'
// }
```

### Step 5: Initialize Gradle Wrapper (Recommended)

```bash
gradle wrapper --gradle-version 8.5
```

This creates:
- `gradlew` and `gradlew.bat` (wrapper scripts)
- `gradle/wrapper/` directory

Benefits: Team members don't need Gradle installed - the wrapper downloads it automatically.

### Step 6: Verify Your Existing Source Files

You already have source files in:
- `00-core/osp/src/` - Your OSP core library source code
- `01-manuals/csm/src/` - CSM project source code
- `01-manuals/osp_guide/src/` - OSP Guide project source code

No need to create sample files - Gradle will use your existing source directories!

### Step 7: Create VS Code Multi-Root Workspace File

Create `workspace.code-workspace` in the root directory:

```json
{
    "folders": [
        {
            "name": "OSP Core Library",
            "path": "00-core/osp"
        },
        {
            "name": "CSM",
            "path": "01-manuals/csm"
        },
        {
            "name": "OSP Guide",
            "path": "01-manuals/osp_guide"
        }
    ],
    "settings": {
        "java.configuration.updateBuildConfiguration": "automatic"
    }
}
```

### Step 8: Build the Projects

```bash
# Build all projects
./gradlew build

# Or build specific project
./gradlew :osp:build
./gradlew :csm:build
./gradlew :osp_guide:build
```

### Step 9: Run Your Applications

```bash
# Run CSM application (if it has a main class)
./gradlew :csm:run

# Run OSP Guide application (if it has a main class)
./gradlew :osp_guide:run

# Or run a specific class with arguments
./gradlew :csm:run --args="arg1 arg2"
```

### Step 10: Open in VS Code

```bash
code workspace.code-workspace
```

VS Code will automatically:
- Detect the Gradle projects
- Import dependencies
- Set up IntelliSense
- Configure the Java Language Server

## Common Gradle Tasks

```bash
# Clean build artifacts
./gradlew clean

# Build without tests
./gradlew build -x test

# Run tests only
./gradlew test

# See all projects
./gradlew projects

# See all tasks
./gradlew tasks

# Build and create JAR files
./gradlew jar

# Create distribution (if using application plugin)
./gradlew distZip
```

## Your Migration Strategy

Your current setup follows **Option A: Minimal Migration** - keeping your existing directory structure and adding Gradle configuration files. This approach:

✅ **Preserves** your existing folder organization (`00-core`, `01-manuals`)
✅ **Keeps** your current `src/` directories (no need to reorganize to `src/main/java`)
✅ **Maintains** your existing `bin/` and `lib/` folders
✅ **Adds** Gradle build management without disrupting your workflow

The steps above configure Gradle to work with your existing structure using custom `sourceSets` configuration.

### Alternative: Full Gradle Structure (Not Recommended for Your Case)

If you wanted to follow standard Gradle conventions (not necessary), you would:
1. Reorganize from `src/` to `src/main/java/`
2. Move resources to `src/main/resources/`
3. This requires more work and isn't needed - stick with Option A!

## VS Code Integration Benefits

With Gradle, VS Code will:

1. **Auto-detect projects** - No manual `.classpath` or `.project` files needed
2. **Manage dependencies** - Automatically download and configure libraries
3. **Provide build tasks** - Integrate with VS Code's task runner
4. **Debug support** - Set breakpoints and debug with full dependency resolution
5. **Test integration** - Run and debug tests from the editor

## Advanced Configuration

### Adding More Subprojects

In `settings.gradle`, you can add more projects:
```gradle
include 'osp'
include 'csm'
include 'osp_guide'
include 'new-project'  // Add new projects here

project(':osp').projectDir = file('00-core/osp')
project(':csm').projectDir = file('01-manuals/csm')
project(':osp_guide').projectDir = file('01-manuals/osp_guide')
project(':new-project').projectDir = file('path/to/new-project')
```

### Sharing Configuration Across Projects

Create root `build.gradle`:
```gradle
subprojects {
    apply plugin: 'java'

    repositories {
        mavenCentral()
    }

    java {
        sourceCompatibility = JavaVersion.VERSION_11
        targetCompatibility = JavaVersion.VERSION_11
    }
}
```

### Custom Source Sets

In project's `build.gradle`:
```gradle
sourceSets {
    main {
        java {
            srcDirs = ['src']  // Use existing 'src' instead of 'src/main/java'
        }
    }
}
```

## Troubleshooting

### Issue: VS Code doesn't recognize Gradle projects
**Solution**:
1. Open Command Palette (Ctrl+Shift+P)
2. Run "Java: Clean Java Language Server Workspace"
3. Reload window

### Issue: Dependencies not downloading
**Solution**:
```bash
./gradlew --refresh-dependencies
```

### Issue: Build fails with "Could not find..."
**Solution**: Check repository configuration in `build.gradle`:
```gradle
repositories {
    mavenCentral()
    // Add other repositories if needed
}
```

## Next Steps

1. Create your directory structure
2. Initialize Gradle with the wrapper
3. Create the configuration files
4. Write your source code
5. Build and test
6. Open in VS Code

## Resources

- Gradle Documentation: https://docs.gradle.org/
- Gradle Multi-Project Builds: https://docs.gradle.org/current/userguide/multi_project_builds.html
- VS Code Java Projects: https://code.visualstudio.com/docs/java/java-project
