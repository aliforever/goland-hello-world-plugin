# 🧩 GoLand Plugin Example — "My Hello Plugin"

This is a minimal, fully working example of a **GoLand plugin** built with **Gradle**, **Kotlin**, and the **IntelliJ Platform SDK**.

It adds a simple **Tool Window** to the right sidebar that says:  
> 👋 Hello from My GoLand Plugin!

---

## 🏗️ Requirements

| Tool | Version |
|------|----------|
| GoLand | 2025.2.4 |
| Gradle | 8.7+ |
| JDK | 17 |
| Kotlin | 2.2.0 |
| Plugin | `org.jetbrains.intellij` 1.17.3 |

---

## 📁 Folder Structure

```
my-hello-plugin/
├─ build.gradle.kts
├─ settings.gradle.kts
└─ src/
   └─ main/
      ├─ kotlin/com/example/MyToolWindowFactory.kt
      └─ resources/
         ├─ META-INF/plugin.xml
         └─ icons/hello.svg   ← optional
```

---

## ⚙️ build.gradle.kts

```kotlin
plugins {
    id("org.jetbrains.intellij") version "1.17.3"
    id("org.jetbrains.kotlin.jvm") version "2.2.0"
}

group = "com.example"
version = "1.0.0"

repositories {
    mavenCentral()
}

intellij {
    type.set("GO") // GoLand
    version.set("2025.2.4")
    plugins.set(listOf()) // no bundled dependencies
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }
}

tasks.withType<org.jetbrains.kotlin.gradle.tasks.KotlinCompile>().configureEach {
    compilerOptions {
        jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17)
    }
}

// Ensure plugin.xml is packaged
tasks.jar {
    from("src/main/resources") {
        include("META-INF/**")
    }
}

// Optional: Disable buildSearchableOptions
tasks.named("buildSearchableOptions") {
    enabled = false
}
```

---

## ⚙️ settings.gradle.kts

```kotlin
rootProject.name = "my-hello-plugin"
```

---

## 🧠 Plugin Descriptor

**`src/main/resources/META-INF/plugin.xml`**
```xml
<idea-plugin>
    <id>com.example.myhello</id>
    <name>My Hello Plugin</name>
    <version>1.0.0</version>
    <vendor email="you@example.com">Example</vendor>

    <description>
        Simple GoLand plugin that adds a "Hello" tool window.
    </description>

    <depends>com.intellij.modules.platform</depends>

    <extensions defaultExtensionNs="com.intellij">
        <toolWindow id="HelloTool"
                    anchor="right"
                    factoryClass="com.example.MyToolWindowFactory"
                    icon="/icons/hello.svg" />
    </extensions>
</idea-plugin>
```

---

## 🧩 Kotlin Tool Window Factory

**`src/main/kotlin/com/example/MyToolWindowFactory.kt`**
```kotlin
package com.example

import com.intellij.openapi.project.Project
import com.intellij.openapi.wm.ToolWindow
import com.intellij.openapi.wm.ToolWindowFactory
import com.intellij.ui.content.ContentFactory
import javax.swing.JLabel
import javax.swing.JPanel

class MyToolWindowFactory : ToolWindowFactory {
    override fun createToolWindowContent(project: Project, toolWindow: ToolWindow) {
        val panel = JPanel()
        panel.add(JLabel("👋 Hello from My GoLand Plugin!"))
        val content = ContentFactory.getInstance().createContent(panel, "", false)
        toolWindow.contentManager.addContent(content)
    }
}
```

---

## 🧰 Optional Icon

If you want a sidebar icon, add:
```
src/main/resources/icons/hello.svg
```

Then reference it in `plugin.xml`:
```xml
icon="/icons/hello.svg"
```

---

## 🧱 Build the Plugin

Run in terminal:

```bash
./gradlew clean buildPlugin
```

Result:
```
build/distributions/my-hello-plugin-1.0.0.zip
```

---

## 🚀 Install in GoLand

1. Open GoLand → **Settings → Plugins → ⚙ → Install Plugin from Disk**
2. Select `my-hello-plugin-1.0.0.zip`
3. Restart GoLand
4. Open via  
   **View → Tool Windows → HelloTool**

You should now see the “Hello” window with your message!

---

## 🧩 Debug in Sandbox (optional)

```bash
./gradlew runIde
```

This launches a sandboxed GoLand instance with your plugin automatically loaded.

---

## 🧼 Clean Build Artifacts

```bash
./gradlew clean
```

---

## 🧾 License

MIT License © 2025 Example Developer
