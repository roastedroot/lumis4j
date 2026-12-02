# Lumis4J

> [!IMPORTANT]
> Lumis4J has moved into [Lumis](https://github.com/leandrocp/lumis). It is maintained there and
> published as [`sh.lumis:lumis`](https://central.sonatype.com/artifact/sh.lumis/lumis).
>
> This repository is archived. `io.roastedroot:lumis4j` 0.0.10 is its last release and stays on
> Maven Central.
>
> - [Java guide](https://docs.lumis.sh/usage/java)
> - [Migrating from Lumis4J](https://docs.lumis.sh/migrate/lumis4j)
> - [Source](https://github.com/leandrocp/lumis/tree/main/packages/java/lumis)

**Syntax Highlighter powered by Tree-sitter and Neovim themes - Java Edition**

**110+ languages. 250+ themes. Pure Java execution via WebAssembly.**

[![Maven Central](https://img.shields.io/maven-central/v/io.roastedroot/lumis4j)](https://central.sonatype.com/artifact/io.roastedroot/lumis4j)

---

## Features

* **110+ Tree-sitter languages** - Fast and accurate syntax parsing
* **250+ Neovim themes** - Updated and curated themes from the Neovim community
* **Multiple outputs** - HTML (inline/linked), Terminal (ANSI)
* **Language auto-detection** - File extension and shebang support
* **Pure Java execution** - Tree-sitter runs in Java via WebAssembly (WASM) using [Endive](https://endive.run)
* **Zero config** - Works out of the box
* **No native dependencies** - Everything runs in the JVM

## Quick Start

### JBang

Install as tool:
`jbang app install lumis4j@roastedroot/lumis4j`

`lumis4j --help`

`lumis4j --theme dracula *.java`

Dependency:

`//DEPS io.roastedroot:lumis4j:LATEST`

### Maven

```xml
<dependency>
    <groupId>io.roastedroot</groupId>
    <artifactId>lumis4j</artifactId>
    <version>latest</version>
</dependency>
```

### Gradle

```groovy
implementation 'io.roastedroot:lumis4j:0.0.10'
```

### Basic Usage

```java
import io.roastedroot.lumis4j.core.Lumis;
import io.roastedroot.lumis4j.core.Lang;
import io.roastedroot.lumis4j.core.Theme;

var lumis = Lumis.builder().build();

var highlighter = lumis.highlighter()
    .withLang(Lang.JAVASCRIPT)
    .withTheme(Theme.DRACULA)
    .build();

var result = highlighter.highlight("console.log('Hello, World!');");
System.out.println(result.string());

lumis.close();
```

### HTML Inline Formatter

```java
import io.roastedroot.lumis4j.core.Lumis;
import io.roastedroot.lumis4j.core.Lang;
import io.roastedroot.lumis4j.core.Theme;
import io.roastedroot.lumis4j.core.Formatter;

var lumis = Lumis.builder().build();

var htmlHighlighter = lumis.highlighter()
    .withLang(Lang.JAVA)
    .withTheme(Theme.CATPPUCCIN_FRAPPE)
    .withFormatter(Formatter.HTML_INLINE)
    .build();

var htmlResult = htmlHighlighter.highlight("public class Hello { }");
System.out.println(htmlResult.string());

lumis.close();
```

### HTML Linked Formatter

```java
import io.roastedroot.lumis4j.core.Lumis;
import io.roastedroot.lumis4j.core.Lang;
import io.roastedroot.lumis4j.core.Formatter;

var lumis = Lumis.builder().build();

var linkedHighlighter = lumis.highlighter()
    .withLang(Lang.RUST)
    .withFormatter(Formatter.HTML_LINKED)
    .build();

var linkedResult = linkedHighlighter.highlight("fn main() {}");
System.out.println(linkedResult.string());

lumis.close();
```

## How It Works

Lumis4J brings the power of [lumis](https://github.com/leandrocp/lumis) to the Java ecosystem by:

1. **Compiling lumis to WebAssembly** - The Rust-based lumis library is compiled to WASM
2. **Running WASM in Java** - Using [Endive](https://endive.run), a pure Java WebAssembly runtime
3. **No native dependencies** - Everything runs entirely within the JVM, no JNI or native libraries required

This approach gives you:
- ✅ Cross-platform compatibility (works anywhere Java runs)
- ✅ No native library management
- ✅ Fast execution (WASM is optimized and JIT-compiled)
- ✅ Memory safety (WASM's sandboxed execution model)

## Supported Languages

110+ languages including:
- JavaScript, TypeScript, TSX
- Java, Kotlin, Scala
- Rust, C, C++, C#
- Python, Ruby, Go
- HTML, CSS, JSON, YAML
- And many more...

See the [`Lang`](core/src/main/java/io/roastedroot/lumis4j/core/Lang.java) enum for the complete list.

## Supported Themes

250+ themes from popular Neovim colorschemes:
- GitHub Dark/Light
- Dracula
- Catppuccin (Mocha, Macchiato, Frappe, Latte)
- OneDark, OneLight
- Nord
- Gruvbox
- And many more...

See the [`Theme`](core/src/main/java/io/roastedroot/lumis4j/core/Theme.java) enum for the complete list.

## Formatters

Three output formats are supported:

| Formatter | Output | Use Case |
|-----------|--------|----------|
| `TERMINAL` | ANSI escape codes | CLI tools, terminal output, logs |
| `HTML_INLINE` | HTML with inline styles | Standalone HTML, email, no external CSS |
| `HTML_LINKED` | HTML with CSS classes | Multiple code blocks, custom styling |

## Building from Source

```bash
# Build the Java library (downloads pre-built WASM from GitHub Release)
mvn clean install
```

### Updating the lumis crate

When a new version of [lumis](https://github.com/leandrocp/lumis) is released:

1. Update the version in `wasm-build/Cargo.toml`
2. Rebuild and upload the WASM binary:
   ```bash
   cd wasm-build
   make all-and-upload
   ```
3. Update the Java sources if needed (new languages, themes, etc.)
4. Run the tests: `mvn clean install`

## Acknowledgements

This project is a Java wrapper of [lumis](https://github.com/leandrocp/lumis) by [leandrocp](https://github.com/leandrocp).

Special thanks to:
- **[lumis](https://github.com/leandrocp/lumis)** - The original Rust implementation that powers this library
- **[Endive](https://endive.run)** - Pure Java WebAssembly runtime that makes this possible
- **Tree-sitter** - The parsing library that provides fast and accurate syntax highlighting
- **Neovim theme authors** - For the beautiful color schemes

## Contributing

This repository is archived. Issues and pull requests are welcome in
[leandrocp/lumis](https://github.com/leandrocp/lumis).
