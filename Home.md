# Welcome to the NeoTuinity Wiki! 🚀

**NeoTuinity** is a high-performance Minecraft server software fork of [Tuinity](https://github.com/Tuinity/Tuinity) (and [Paper](https://papermc.io)), engineered to maximize TPS, optimize tick loops, and handle high player counts without breaking vanilla mechanics or plugin compatibility.

---

## 📚 Quick Navigation

* **[Installation & Setup](Installation-and-Setup)** – How to download, install, and migrate your server to NeoTuinity.
* **[Configuration Guide](Configuration)** – Complete breakdown of `neotuinity.yml`, `tuinity.yml`, and `paper.yml` settings.
* **[Performance Optimization](Optimization-Guide)** – Recommended startup flags (Aikar's/Generational ZGC) and server tuning tips.
* **[Building from Source](Building-from-Source)** – Instructions for compiling NeoTuinity and managing patches via Gradle.
* **[Plugin Developer API](Developer-API)** – Maven/Gradle repository details and custom API hooks.
* **[FAQ & Troubleshooting](FAQ)** – Common issues, compatibility notes, and migration help.

---

## ✨ Why NeoTuinity?

* ⚡ **High Player Count Optimization:** Builds upon Tuinity's async chunk loading, lighting engine improvements, and entity tracking optimizations.
* 🔄 **Drop-in Replacement:** Full compatibility with existing Bukkit, Spigot, Paper, and Tuinity plugins—just swap your server JAR.
* 🛠️ **Expanded Configurability:** Fine-grained control over entity activation, tick rates, and server internals via `neotuinity.yml`.
* 🛡️ **Vanilla Parity:** Focused on raw performance gains without unintended behavioral changes to redstone or game mechanics.

---

## 🚀 Quick Start (Server Admins)

1. **Backup** your world files and existing server directory before migrating.
2. **Download** the latest NeoTuinity Paperclip JAR from the **[Releases](../../releases)** page.
3. **Replace** your current `paper.jar` or `tuinity.jar` with the downloaded `neotuinity.jar`.
4. **Start** your server using optimized JVM flags:
   ```bash
   java -Xms4G -Xmx4G -XX:+UseG1GC -jar neotuinity.jar --nogui
   ```
5. Check out the **[Configuration Guide](Configuration)** to fine-tune your new `neotuinity.yml` file!

---

## 🛠️ Building from Source

To compile NeoTuinity or contribute patches locally:

```bash
git clone https://github.com
cd NeoTuinity
./gradlew applyPatches
./gradlew createReobfPaperclipJar # or ./gradlew paperclipJar
```

---

## 🤝 Contributing & Support

* **Bug Reports & Feature Requests:** Open an **[Issue](../../issues)** with your server version (`/version`) and timings/Spark profile.
* **Pull Requests:** Check our **[Contributing Guidelines](../../blob/main/CONTRIBUTING.md)** before submitting patches.
* **Community:** Join our **[Discord Server](#)** for real-time support and discussion.
