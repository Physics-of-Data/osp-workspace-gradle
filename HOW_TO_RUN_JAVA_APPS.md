# How to Run Java Applications with Gradle

A comprehensive guide based on setting up the OSP workspace with Gradle.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Project Structure](#project-structure)
3. [Configuring build.gradle](#configuring-buildgradle)
4. [Running Applications](#running-applications)
5. [Running Multiple Applications](#running-multiple-applications)
6. [VS Code Integration](#vs-code-integration)
7. [Troubleshooting](#troubleshooting)

---

## Prerequisites

- Java JDK 21 (or 11+)
- Gradle wrapper initialized (`gradle wrapper --gradle-version 8.5+`)
- VS Code with Extension Pack for Java (optional, for UI integration)

Check your Java version:
```bash
java -version
```

## Project Structure

```
osp-workspace-gradle/
├── settings.gradle              # Multi-project configuration
├── gradlew                      # Gradle wrapper (Unix/Linux)
├── gradlew.bat                  # Gradle wrapper (Windows)
├── 00-core/
│   └── osp/
│       ├── build.gradle         # Core library configuration
│       └── src/
├── 01-manuals/
│   ├── csm/
│   │   ├── build.gradle         # CSM application
│   │   └── src/
│   └── osp_guide/
│       ├── build.gradle         # OSP Guide application
│       └── src/
└── workspace.code-workspace     # VS Code multi-root workspace
```

---

## Configuring build.gradle

### For Library Projects (e.g., osp core)

**File: `00-core/osp/build.gradle`**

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
            srcDirs = ['src']  // Your existing 'src' directory
        }
        resources {
            srcDirs = ['src']  // Include resources (.properties, .xml, etc.)
        }
    }
}

dependencies {
    // Add external dependencies here
}

java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}
```

**Important:** The `resources` configuration is crucial! It ensures `.properties` files and other resources are included in the JAR.

### For Application Projects (e.g., osp_guide, csm)

**File: `01-manuals/osp_guide/build.gradle`**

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
            srcDirs = ['src']  // Include resources from src
        }
    }
}

dependencies {
    // Depend on the core library
    implementation project(':osp')

    // If you have JAR files in lib/
    implementation fileTree(dir: 'lib', include: ['*.jar'])
}

java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}

// Configure the main class
application {
    mainClass = 'org.opensourcephysics.manual.ch02.SHOApp'
}
```

---

## Running Applications

### Method 1: Using Gradle Wrapper (Terminal)

**Run the default application:**
```bash
./gradlew :osp_guide:run
```

**Run with arguments:**
```bash
./gradlew :osp_guide:run --args="arg1 arg2"
```

**Run a different class (requires configuration - see "Running Multiple Applications" below):**
```bash
# This only works after configuring build.gradle to accept the property
./gradlew :osp_guide:run -PmainClass=org.opensourcephysics.manual.ch02.Ball3DApp
```

### Method 2: VS Code Gradle Panel

1. Open the **GRADLE PROJECTS** panel
2. Expand: **osp_guide → Tasks → application**
3. Click **run**

### Method 3: VS Code Run Button

1. Open any `.java` file with a `main()` method
2. Click the **"Run | Debug"** link above the `main()` method
3. Select **"Run Java"**

Note: This uses VS Code's classpath, not Gradle's. For production, always test with Gradle.

---

## Running Multiple Applications

You have several options when you need to run different Java applications from the same project.

### Option 1: Command Line Override (Flexible)

**First, configure build.gradle to accept the mainClass property:**

Edit `01-manuals/osp_guide/build.gradle`:

```gradle
// Configure application to accept -PmainClass from command line
application {
    // Use -PmainClass property if provided, otherwise use default
    mainClass = project.hasProperty('mainClass') ?
        project.property('mainClass') :
        'org.opensourcephysics.manual.ch02.SHOApp'
}
```

**Then you can run different classes from the command line:**

```bash
# Run SHOApp (default)
./gradlew :osp_guide:run

# Run Ball3DApp
./gradlew :osp_guide:run -PmainClass=org.opensourcephysics.manual.ch02.Ball3DApp

# Run InteractionApp
./gradlew :osp_guide:run -PmainClass=org.opensourcephysics.manual.ch02.InteractionApp

# Run PlotFrameApp
./gradlew :osp_guide:run -PmainClass=org.opensourcephysics.manual.ch02.PlotFrameApp
```

**Note:** Without the build.gradle configuration above, the `-PmainClass` parameter will not work and you'll get an error: "No main class specified and classpath is not an executable jar."

### Option 2: Create Custom Tasks (Recommended for Frequent Use)

Add to your `build.gradle`:

```gradle
// Keep your default main class
application {
    mainClass = 'org.opensourcephysics.manual.ch02.SHOApp'
}

// Create custom tasks for other apps
task runBall3D(type: JavaExec) {
    group = 'application'
    description = 'Run Ball3DApp - 3D ball animation'
    classpath = sourceSets.main.runtimeClasspath
    mainClass = 'org.opensourcephysics.manual.ch02.Ball3DApp'
}

task runInteraction(type: JavaExec) {
    group = 'application'
    description = 'Run InteractionApp - Interactive physics'
    classpath = sourceSets.main.runtimeClasspath
    mainClass = 'org.opensourcephysics.manual.ch02.InteractionApp'
}

task runPlotFrame(type: JavaExec) {
    group = 'application'
    description = 'Run PlotFrameApp - Data plotting'
    classpath = sourceSets.main.runtimeClasspath
    mainClass = 'org.opensourcephysics.manual.ch02.PlotFrameApp'
}

task runPlotter(type: JavaExec) {
    group = 'application'
    description = 'Run PlotterApp - Advanced plotting'
    classpath = sourceSets.main.runtimeClasspath
    mainClass = 'org.opensourcephysics.manual.ch02.PlotterApp'
}
```

After saving, refresh Gradle and you'll see these tasks:

**From Terminal:**
```bash
./gradlew :osp_guide:runBall3D
./gradlew :osp_guide:runInteraction
./gradlew :osp_guide:runPlotFrame
```

**From VS Code:**
- Tasks → application → runBall3D
- Tasks → application → runInteraction
- Tasks → application → runPlotFrame

### Option 3: Switch Default mainClass

Edit `build.gradle` to change which app runs by default:

```gradle
application {
    mainClass = 'org.opensourcephysics.manual.ch02.Ball3DApp'  // Changed
}
```

Then `./gradlew :osp_guide:run` will run the new app.

---

## VS Code Integration

### Setting Up the Workspace

1. **Open the workspace:**
   ```bash
   code workspace.code-workspace
   ```

2. **Wait for Gradle import** (watch bottom-right corner)

3. **Verify Gradle tasks appear** in the GRADLE PROJECTS panel

### Required Extensions

- **Extension Pack for Java** (Microsoft)
- **Gradle for Java** (Microsoft)

Install via: `Ctrl+Shift+P` → "Extensions: Install Extensions"

### Workspace Configuration

**File: `workspace.code-workspace`**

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

### Creating VS Code Tasks (Optional)

**File: `.vscode/tasks.json`**

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Run SHOApp",
            "type": "shell",
            "command": "./gradlew :osp_guide:run",
            "group": "build",
            "problemMatcher": []
        },
        {
            "label": "Run Ball3DApp",
            "type": "shell",
            "command": "./gradlew :osp_guide:runBall3D",
            "group": "build",
            "problemMatcher": []
        }
    ]
}
```

Run via: `Ctrl+Shift+P` → "Tasks: Run Task"

---

## Troubleshooting

### Issue 1: Application Tasks Not Showing in VS Code

**Symptoms:**
- Gradle panel shows "help", "build setup", "other" but no "application"
- Terminal commands work, but UI doesn't show tasks

**Solutions:**

1. **Check Java Version**
   - Java 21 works best with modern Gradle
   - Java 11 may have display issues in VS Code
   ```bash
   java -version
   ```

2. **Refresh Gradle Project**
   - Click refresh icon in GRADLE PROJECTS panel
   - Or: Right-click project → "Reload Gradle Project"

3. **Clean Java Language Server**
   - `Ctrl+Shift+P` → "Java: Clean Java Language Server Workspace"
   - Restart VS Code

4. **Delete Cache and Reopen**
   ```bash
   rm -rf .gradle .vscode
   code workspace.code-workspace
   ```

5. **Verify build.gradle has application plugin**
   ```gradle
   plugins {
       id 'java'
       id 'application'  // Must be present
   }
   ```

### Issue 2: Resources Not Found (Properties Files)

**Error:**
```
java.util.MissingResourceException: Can't find bundle
```

**Solution:**
Add resources to sourceSets in your library's build.gradle:

```gradle
sourceSets {
    main {
        java {
            srcDirs = ['src']
        }
        resources {
            srcDirs = ['src']  // This is crucial!
        }
    }
}
```

Then rebuild:
```bash
./gradlew :osp:clean :osp:build
./gradlew :osp_guide:run
```

### Issue 3: "No main class specified" with -PmainClass

**Error:**
```
FAILURE: Build failed with an exception.
* What went wrong:
Execution failed for task ':osp_guide:run'.
> No main class specified and classpath is not an executable jar.
```

**Cause:**
You tried to use `-PmainClass` parameter without configuring build.gradle to accept it:
```bash
./gradlew :osp_guide:run -PmainClass=org.opensourcephysics.manual.ch02.Ball3DApp
```

**Solution:**
Configure your `build.gradle` to use the property. Edit `01-manuals/osp_guide/build.gradle`:

```gradle
application {
    // Accept -PmainClass from command line
    mainClass = project.hasProperty('mainClass') ?
        project.property('mainClass') :
        'org.opensourcephysics.manual.ch02.SHOApp'  // Default
}
```

Now the `-PmainClass` parameter will work.

**Alternative:** Use custom tasks instead (see "Running Multiple Applications" → Option 2).

### Issue 4: Class Not Found

**Error:**
```
Error: Could not find or load main class org.opensourcephysics.manual.ch02.SHOApp
```

**Solutions:**

1. **Verify the fully qualified class name:**
   - Package path: `org/opensourcephysics/manual/ch02/`
   - File: `SHOApp.java`
   - Full name: `org.opensourcephysics.manual.ch02.SHOApp`
   - Note the dots (`.`) not slashes!

2. **Build the project first:**
   ```bash
   ./gradlew :osp_guide:build
   ./gradlew :osp_guide:run
   ```

3. **Check the package declaration in your Java file:**
   ```java
   package org.opensourcephysics.manual.ch02;  // Must match directory
   ```

### Issue 5: Dependency Not Found

**Error:**
```
error: package org.opensourcephysics.controls does not exist
```

**Solution:**
Add project dependency in build.gradle:

```gradle
dependencies {
    implementation project(':osp')  // Add this
}
```

Rebuild:
```bash
./gradlew :osp:build
./gradlew :osp_guide:build
```

### Issue 6: Gradle Wrapper Not Found

**Error:**
```
bash: ./gradlew: No such file or directory
```

**Solution:**
Initialize the Gradle wrapper:

```bash
# Install gradle first (one-time)
sudo pacman -S gradle  # On Arch/CachyOS
# or: sudo apt install gradle  # On Ubuntu/Debian

# Create wrapper
gradle wrapper --gradle-version 8.11

# Now you can use gradlew
./gradlew --version
```

---

## Common Gradle Commands

```bash
# Build all projects
./gradlew build

# Build specific project
./gradlew :osp:build
./gradlew :osp_guide:build

# Run application
./gradlew :osp_guide:run

# Run with arguments
./gradlew :osp_guide:run --args="arg1 arg2"

# Run specific class
./gradlew :osp_guide:run -PmainClass=org.opensourcephysics.manual.ch02.Ball3DApp

# Clean build artifacts
./gradlew clean

# Clean and rebuild
./gradlew clean build

# See all tasks
./gradlew tasks

# See all tasks for specific project
./gradlew :osp_guide:tasks --all

# Refresh dependencies
./gradlew --refresh-dependencies

# Build with verbose output
./gradlew build --info

# Build with debug output
./gradlew build --debug
```

---

## Best Practices

### 1. Always Use the Wrapper

Use `./gradlew` instead of `gradle`:
- ✅ `./gradlew build`
- ❌ `gradle build`

The wrapper ensures everyone uses the same Gradle version.

### 2. Test with Gradle Before Deploying

VS Code's "Run" button uses a different classpath than Gradle. Always test with:
```bash
./gradlew :osp_guide:run
```

### 3. Keep Java Versions Consistent

Use the same Java version in all build.gradle files:
```gradle
java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}
```

### 4. Include Resources in Build

Always configure resources in your sourceSets:
```gradle
sourceSets {
    main {
        java {
            srcDirs = ['src']
        }
        resources {
            srcDirs = ['src']  // Don't forget this!
        }
    }
}
```

### 5. Use Custom Tasks for Common Apps

Create named tasks for apps you run frequently:
```gradle
task runMyApp(type: JavaExec) {
    group = 'application'
    description = 'Run My Favorite App'
    classpath = sourceSets.main.runtimeClasspath
    mainClass = 'com.example.MyApp'
}
```

### 6. Document Your mainClass Options

Add comments to your build.gradle:
```gradle
// Available main classes:
// - org.opensourcephysics.manual.ch02.SHOApp
// - org.opensourcephysics.manual.ch02.Ball3DApp
// - org.opensourcephysics.manual.ch02.InteractionApp

application {
    mainClass = 'org.opensourcephysics.manual.ch02.SHOApp'
}
```

---

## Quick Reference

### Running Different Apps

```bash
# Default app (configured in build.gradle)
./gradlew :osp_guide:run

# Override with specific class (requires build.gradle configuration - see Issue 3)
./gradlew :osp_guide:run -PmainClass=org.opensourcephysics.manual.ch02.Ball3DApp

# Custom task (if configured - recommended approach)
./gradlew :osp_guide:runBall3D

# With arguments
./gradlew :osp_guide:run --args="param1 param2"
```

### Building Projects

```bash
# Build everything
./gradlew build

# Build just core library
./gradlew :osp:build

# Build just one application
./gradlew :osp_guide:build

# Clean and rebuild
./gradlew clean build
```

### Troubleshooting Commands

```bash
# See all available tasks
./gradlew :osp_guide:tasks --all

# Check dependencies
./gradlew :osp_guide:dependencies

# Build with more info
./gradlew :osp_guide:run --info

# Refresh everything
./gradlew --refresh-dependencies build
```

---

## Summary

✅ **Configured:** Multi-project Gradle workspace with custom source directories
✅ **Library:** OSP core with resources properly included
✅ **Applications:** CSM and OSP Guide with project dependencies
✅ **Running:** Multiple methods (terminal, VS Code, custom tasks)
✅ **Multiple Apps:** Can run different main classes easily
✅ **VS Code:** Full integration with Gradle tasks panel

**Main takeaway:** The key to success is properly configuring both `java` and `resources` in your `sourceSets`, and using Java 21 for best VS Code compatibility.

---

## Additional Resources

- Gradle Documentation: https://docs.gradle.org/
- Gradle Multi-Project Builds: https://docs.gradle.org/current/userguide/multi_project_builds.html
- VS Code Java Projects: https://code.visualstudio.com/docs/java/java-project
- Gradle Application Plugin: https://docs.gradle.org/current/userguide/application_plugin.html

---

**Document Version:** 1.0
**Last Updated:** November 2024
**Based on:** OSP Workspace Gradle Setup
