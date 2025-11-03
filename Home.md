<html><head></head><body><h1>LaTeX Docker Ubuntu - Complete Documentation</h1>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#quick-start">Quick Start</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#installation">Installation</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#image-variants">Image Variants</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#basic-usage">Basic Usage</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#advanced-usage">Advanced Usage</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#latex-engines">LaTeX Engines</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#package-management">Package Management</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#cicd-integration">CI/CD Integration</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#file-organization">File Organization</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#examples">Examples</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#performance-optimization">Performance Optimization</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#faq">FAQ</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#development">Development</a></li>
<li><a href="https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#reference">Reference</a></li>
</ol>
<hr>
<h2>Overview</h2>
<p><strong>latex-docker-ubuntu</strong> provides Docker images for LaTeX compilation built on Ubuntu 22.04 LTS. These images are designed for CI/CD workflows, local development, and reproducible builds.</p>
<h3>Key Features</h3>
<ul>
<li><strong>Ubuntu-based</strong>: Better compatibility with system packages and fonts</li>
<li><strong>5 variants</strong>: From minimal (66MB) to full (2.1GB) installations</li>
<li><strong>Layered architecture</strong>: Each variant extends the previous one</li>
<li><strong>TeX Live support</strong>: Current and historical versions (2008-2025)</li>
<li><strong>CI/CD ready</strong>: Pre-configured for GitHub Actions, GitLab CI, and more</li>
<li><strong>Multi-registry</strong>: Available on Docker Hub and GitHub Container Registry</li>
</ul>
<h3>Why Ubuntu?</h3>
<p>Ubuntu provides:</p>
<ul>
<li>Better compatibility with certain LaTeX packages</li>
<li>Easier system package installation via <code>apt-get</code></li>
<li>More familiar environment for most developers</li>
<li>Long-term support (LTS) stability</li>
</ul>
<h3>Project Structure</h3>
<pre><code>latex-docker-ubuntu/
├── Dockerfile              # Main build file
├── Makefile               # Build automation
├── MIRRORS                # TeX Live mirror URLs
├── .github/workflows/     # CI/CD automation
├── test.compose.yaml      # Testing configuration
└── README.md             # Quick reference
</code></pre>
<hr>
<h2>Quick Start</h2>
<h3>Pull the Image</h3>
<pre><code class="language-bash"># Latest full version
docker pull dmgiulioromano/latex-docker-ubuntu:latest

# Or a specific variant
docker pull dmgiulioromano/latex-docker-ubuntu:latest-small
</code></pre>
<h3>Compile Your First Document</h3>
<pre><code class="language-bash"># Navigate to your LaTeX project directory
cd /path/to/your/project

# Compile main.tex to PDF
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf main.tex
</code></pre>
<p>Your compiled PDF will be in the same directory as your source file.</p>
<hr>
<h2>Installation</h2>
<h3>Prerequisites</h3>
<ul>
<li><strong>Docker</strong>: Install from <a href="https://www.docker.com/get-started">docker.com</a></li>
<li><strong>Docker Compose</strong> (optional): For complex workflows</li>
<li><strong>Basic LaTeX knowledge</strong>: Understanding of LaTeX compilation process</li>
</ul>
<h3>Verify Installation</h3>
<pre><code class="language-bash"># Check Docker is installed
docker --version

# Test the image
docker run --rm dmgiulioromano/latex-docker-ubuntu:latest pdflatex --version
</code></pre>
<h3>Choosing an Image Variant</h3>
<p>Consider your needs:</p>
<ul>
<li><strong>Minimal</strong>: CI/CD with specific packages installed separately</li>
<li><strong>Basic</strong>: Simple documents, articles, letters</li>
<li><strong>Small</strong>: Academic papers with math and bibliography</li>
<li><strong>Medium</strong>: Presentations, complex graphics</li>
<li><strong>Full</strong>: Everything included, maximum compatibility</li>
</ul>
<hr>
<h2>Image Variants</h2>
<h3>Comparison Table</h3>

Variant | Size | Scheme | Best For | Includes
-- | -- | -- | -- | --
minimal | ~66 MB | scheme-minimal | CI optimization, custom builds | Core LaTeX only
basic | ~103 MB | scheme-basic | Simple documents | Common classes, basic fonts
small | ~162 MB | scheme-small | Academic writing | Math, bibliography, AMS packages
medium | ~500 MB | scheme-medium | Presentations, graphics | Beamer, TikZ, advanced fonts
full | ~2.1 GB | scheme-full | Production, publishing | All TeX Live packages


<h3>Support Resources</h3>
<ul>
<li><strong>Documentation</strong>: https://github.com/DMGiulioRomano/latex-docker-ubuntu/wiki</li>
<li><strong>Issues</strong>: https://github.com/DMGiulioRomano/latex-docker-ubuntu/issues</li>
<li><strong>Discussions</strong>: https://github.com/DMGiulioRomano/latex-docker-ubuntu/discussions</li>
<li><strong>Docker Hub</strong>: https://hub.docker.com/r/dmgiulioromano/latex-docker-ubuntu</li>
<li><strong>LaTeX Documentation</strong>: https://www.latex-project.org/help/documentation/</li>
<li><strong>TeX Live</strong>: https://www.tug.org/texlive/</li>
</ul>
<hr>
<h2>License</h2>
<p>This project is licensed under the MIT License. See the <a href="https://claude.ai/chat/LICENSE">LICENSE</a> file for details.</p>
<h2>Acknowledgments</h2>
<p>Based on <a href="https://github.com/kjarosh/latex-docker">kjarosh/latex-docker</a>, adapted for Ubuntu environments.</p>
<hr>
<p><em>Last updated: November 2025</em></p></body></html># LaTeX Docker Ubuntu - Complete Documentation

## Table of Contents

1. [[Overview](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#overview)](#overview)
2. [[Quick Start](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#quick-start)](#quick-start)
3. [[Installation](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#installation)](#installation)
4. [[Image Variants](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#image-variants)](#image-variants)
5. [[Basic Usage](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#basic-usage)](#basic-usage)
6. [[Advanced Usage](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#advanced-usage)](#advanced-usage)
7. [[LaTeX Engines](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#latex-engines)](#latex-engines)
8. [[Package Management](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#package-management)](#package-management)
9. [[CI/CD Integration](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#cicd-integration)](#cicd-integration)
10. [[File Organization](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#file-organization)](#file-organization)
11. [[Examples](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#examples)](#examples)
12. [[Performance Optimization](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#performance-optimization)](#performance-optimization)
13. [[Troubleshooting](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#troubleshooting)](#troubleshooting)
14. [[FAQ](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#faq)](#faq)
15. [[Development](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#development)](#development)
16. [[Reference](https://claude.ai/chat/bf8fc998-053a-41a4-ad96-e08911fca0eb#reference)](#reference)

---

## Overview

**latex-docker-ubuntu** provides Docker images for LaTeX compilation built on Ubuntu 22.04 LTS. These images are designed for CI/CD workflows, local development, and reproducible builds.

### Key Features

- **Ubuntu-based**: Better compatibility with system packages and fonts
- **5 variants**: From minimal (66MB) to full (2.1GB) installations
- **Layered architecture**: Each variant extends the previous one
- **TeX Live support**: Current and historical versions (2008-2025)
- **CI/CD ready**: Pre-configured for GitHub Actions, GitLab CI, and more
- **Multi-registry**: Available on Docker Hub and GitHub Container Registry

### Why Ubuntu?

Ubuntu provides:
- Better compatibility with certain LaTeX packages
- Easier system package installation via `apt-get`
- More familiar environment for most developers
- Long-term support (LTS) stability

### Project Structure

```
latex-docker-ubuntu/
├── Dockerfile              # Main build file
├── Makefile               # Build automation
├── MIRRORS                # TeX Live mirror URLs
├── .github/workflows/     # CI/CD automation
├── test.compose.yaml      # Testing configuration
└── README.md             # Quick reference
```

---

## Quick Start

### Pull the Image

```bash
# Latest full version
docker pull dmgiulioromano/latex-docker-ubuntu:latest

# Or a specific variant
docker pull dmgiulioromano/latex-docker-ubuntu:latest-small
```

### Compile Your First Document

```bash
# Navigate to your LaTeX project directory
cd /path/to/your/project

# Compile main.tex to PDF
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf main.tex
```

Your compiled PDF will be in the same directory as your source file.

---

## Installation

### Prerequisites

- **Docker**: Install from [[docker.com](https://www.docker.com/get-started)](https://www.docker.com/get-started)
- **Docker Compose** (optional): For complex workflows
- **Basic LaTeX knowledge**: Understanding of LaTeX compilation process

### Verify Installation

```bash
# Check Docker is installed
docker --version

# Test the image
docker run --rm dmgiulioromano/latex-docker-ubuntu:latest pdflatex --version
```

### Choosing an Image Variant

Consider your needs:

- **Minimal**: CI/CD with specific packages installed separately
- **Basic**: Simple documents, articles, letters
- **Small**: Academic papers with math and bibliography
- **Medium**: Presentations, complex graphics
- **Full**: Everything included, maximum compatibility

---

## Image Variants

### Comparison Table

| Variant | Size | Scheme | Best For | Includes |
|---------|------|--------|----------|----------|
| **minimal** | ~66 MB | scheme-minimal | CI optimization, custom builds | Core LaTeX only |
| **basic** | ~103 MB | scheme-basic | Simple documents | Common classes, basic fonts |
| **small** | ~162 MB | scheme-small | Academic writing | Math, bibliography, AMS packages |
| **medium** | ~500 MB | scheme-medium | Presentations, graphics | Beamer, TikZ, advanced fonts |
| **full** | ~2.1 GB | scheme-full | Production, publishing | All TeX Live packages |

### Variant Details

#### Minimal (`latest-minimal`)
```bash
docker pull dmgiulioromano/latex-docker-ubuntu:latest-minimal
```

**Includes:**
- Basic LaTeX engine (pdftex, tex)
- Core packages only
- `tlmgr` for installing additional packages

**Use when:**
- You need the smallest possible image
- You're building custom images with specific packages
- CI/CD with explicit package installation

#### Basic (`latest-basic`)
```bash
docker pull dmgiulioromano/latex-docker-ubuntu:latest-basic
```

**Includes:**
- Article, report, book classes
- Basic fonts (Latin Modern)
- Common packages (graphicx, color)
- `latexmk` compilation tool

**Use when:**
- Writing simple articles or letters
- Basic document formatting needs
- No complex math or graphics

#### Small (`latest-small`)
```bash
docker pull dmgiulioromano/latex-docker-ubuntu:latest-small
```

**Includes:**
- All from basic
- AMS math packages
- BibTeX and bibliography tools
- More fonts and language support

**Use when:**
- Writing academic papers
- Need math typesetting
- Using bibliography management
- Multiple language support

#### Medium (`latest-medium`)
```bash
docker pull dmgiulioromano/latex-docker-ubuntu:latest-medium
```

**Includes:**
- All from small
- Beamer presentation class
- TikZ graphics package
- Advanced fonts
- More graphics packages

**Use when:**
- Creating presentations
- Complex diagrams and graphics
- Professional typography
- Multiple font families

#### Full (`latest` or `latest-full`)
```bash
docker pull dmgiulioromano/latex-docker-ubuntu:latest
```

**Includes:**
- Complete TeX Live distribution
- All packages and fonts
- Maximum compatibility

**Use when:**
- You need guaranteed compatibility
- Working with templates from unknown sources
- Publishing-grade documents
- Storage is not a constraint

---

## Basic Usage

### Simple Compilation

```bash
# Compile to PDF
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  pdflatex main.tex
```

### Using latexmk (Recommended)

```bash
# Compile with latexmk (handles multiple passes automatically)
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf main.tex
```

### Output Directories

```bash
# Organize output files
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf -outdir=out -auxdir=out/aux main.tex
```

This creates:
- `out/main.pdf` - Your compiled document
- `out/aux/` - Auxiliary files (.aux, .log, etc.)

### Live Compilation (Watch Mode)

```bash
# Auto-recompile on file changes
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf -pvc main.tex
```

Press `Ctrl+C` to stop watching.

### Interactive Shell

```bash
# Enter container for debugging
docker run -it --rm -v "$PWD:/src" -w /src \
  dmgiulioromano/latex-docker-ubuntu:latest bash
```

Inside the container:
```bash
# Now you can run multiple commands
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

---

## Advanced Usage

### Multi-Stage Docker Builds

Create optimized production images:

```dockerfile
# Dockerfile
FROM dmgiulioromano/latex-docker-ubuntu:medium AS builder

WORKDIR /workspace
COPY . .

# Compile document
RUN latexmk -pdf -outdir=out main.tex

# Final minimal image
FROM ubuntu:22.04
COPY --from=builder /workspace/out/main.pdf /output/
CMD ["cat", "/output/main.pdf"]
```

Build and extract PDF:
```bash
docker build -t my-latex-doc .
docker run --rm my-latex-doc > output.pdf
```

### Custom Image with Additional Packages

```dockerfile
FROM dmgiulioromano/latex-docker-ubuntu:small

# Install additional LaTeX packages
RUN tlmgr install \
    algorithm2e \
    listings \
    minted

# Install system dependencies
RUN apt-get update && apt-get install -y \
    python3-pygments \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
```

### Using Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  latex:
    image: dmgiulioromano/latex-docker-ubuntu:latest
    volumes:
      - .:/workspace
    working_dir: /workspace
    user: "${UID}:${GID}"
    command: latexmk -pdf -pvc main.tex
```

Run:
```bash
UID=$(id -u) GID=$(id -g) docker-compose up
```

### Makefile Integration

Create `Makefile` in your project:

```makefile
LATEX_IMAGE := dmgiulioromano/latex-docker-ubuntu:latest
DOCKER_RUN := docker run --rm -v "$$PWD:/src" -w /src -u "$$(id -u):$$(id -g)"

.PHONY: build clean watch shell

build:
	$(DOCKER_RUN) $(LATEX_IMAGE) latexmk -pdf -outdir=out main.tex

clean:
	$(DOCKER_RUN) $(LATEX_IMAGE) latexmk -C -outdir=out main.tex
	rm -rf out/

watch:
	$(DOCKER_RUN) $(LATEX_IMAGE) latexmk -pdf -pvc -outdir=out main.tex

shell:
	$(DOCKER_RUN) -it $(LATEX_IMAGE) bash
```

Usage:
```bash
make build    # Compile document
make watch    # Live compilation
make clean    # Remove generated files
make shell    # Enter container
```

### Custom Fonts

#### System Fonts
```bash
# Install font package
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  sh -c "apt-get update && apt-get install -y fonts-liberation && fc-cache -fv && xelatex main.tex"
```

#### Custom Font Files
Create a Dockerfile:

```dockerfile
FROM dmgiulioromano/latex-docker-ubuntu:medium

# Copy custom fonts
COPY fonts/ /usr/share/fonts/custom/

# Update font cache
RUN fc-cache -fv

# Verify fonts
RUN fc-list | grep "YourFont"
```

### Parallel Compilation

For projects with multiple documents:

```bash
# Using GNU parallel
parallel docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf ::: chapter*.tex

# Using make -j
make -j4 build
```

### Automated Cleanup

```bash
# Compile and clean auxiliary files
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  sh -c "latexmk -pdf main.tex && latexmk -c"
```

---

## LaTeX Engines

### pdfLaTeX (Default)

Standard LaTeX engine, best for most documents.

```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  pdflatex main.tex

# Or with latexmk
latexmk -pdf main.tex
```

**Use when:**
- Standard LaTeX documents
- Legacy compatibility needed
- Fastest compilation

### XeLaTeX

Unicode-aware, supports system fonts.

```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  xelatex main.tex

# Or with latexmk
latexmk -xelatex main.tex
```

**Use when:**
- Using OpenType/TrueType fonts
- Multilingual documents (UTF-8)
- Modern font features needed

Document setup:
```latex
\documentclass{article}
\usepackage{fontspec}
\setmainfont{Times New Roman}
\begin{document}
UTF-8 text: café, 日本語, Ελληνικά
\end{document}
```

### LuaLaTeX

Modern engine with Lua scripting.

```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  lualatex main.tex

# Or with latexmk
latexmk -lualatex main.tex
```

**Use when:**
- Need Lua scripting capabilities
- Complex font handling
- Modern LaTeX packages

### Engine Comparison

| Feature | pdfLaTeX | XeLaTeX | LuaLaTeX |
|---------|----------|---------|----------|
| Speed | ⚡ Fastest | 🐢 Slower | 🐢 Slower |
| UTF-8 Support | ⚠️ Limited | ✅ Native | ✅ Native |
| System Fonts | ❌ No | ✅ Yes | ✅ Yes |
| Scripting | ❌ No | ❌ No | ✅ Lua |
| Compatibility | ✅ Best | ⚠️ Good | ⚠️ Good |
| Microtypography | ✅ Excellent | ⚠️ Limited | ✅ Good |

---

## Package Management

### Installing Packages with tlmgr

#### Install Single Package
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  sh -c "tlmgr install algorithm2e && latexmk -pdf main.tex"
```

#### Install Multiple Packages
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  sh -c "tlmgr install listings minted tikz-cd && latexmk -pdf main.tex"
```

#### Search for Packages
```bash
docker run --rm dmgiulioromano/latex-docker-ubuntu:latest \
  tlmgr search --global algorithm
```

#### List Installed Packages
```bash
docker run --rm dmgiulioromano/latex-docker-ubuntu:latest \
  tlmgr list --only-installed
```

#### Update Packages
```bash
docker run --rm dmgiulioromano/latex-docker-ubuntu:latest \
  tlmgr update --all
```

### Installing System Packages

Ubuntu packages via `apt-get`:

```bash
docker run --rm -v "$PWD:/src" -w /src -u "0:0" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  sh -c "apt-get update && apt-get install -y python3-pygments make && latexmk -pdf main.tex"
```

**Note:** Need `root` user (`-u "0:0"`) for `apt-get`.

### Common Package Combinations

#### For Code Listings
```bash
tlmgr install listings minted fancyvrb
apt-get install -y python3-pygments
```

#### For Algorithms
```bash
tlmgr install algorithm2e algorithmicx algorithms
```

#### For Advanced Math
```bash
tlmgr install mathtools physics unicode-math
```

#### For Graphics
```bash
tlmgr install tikz-cd pgfplots circuitikz
```

#### For Bibliography
```bash
tlmgr install biblatex biber
```

### Creating a Custom Base Image

For repeated use with same packages:

```dockerfile
FROM dmgiulioromano/latex-docker-ubuntu:small

# Install LaTeX packages
RUN tlmgr install \
    algorithm2e \
    listings \
    minted \
    biblatex \
    biber

# Install system packages
RUN apt-get update && apt-get install -y \
    python3-pygments \
    make \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /workspace
```

Build and use:
```bash
docker build -t my-latex:latest .
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  my-latex:latest latexmk -pdf main.tex
```

---

## CI/CD Integration

### GitHub Actions

#### Simple Build

`.github/workflows/latex.yml`:

```yaml
name: Build LaTeX Document

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Compile LaTeX
        uses: docker://dmgiulioromano/latex-docker-ubuntu:latest
        with:
          args: latexmk -pdf -outdir=out main.tex

      - name: Upload PDF
        uses: actions/upload-artifact@v4
        with:
          name: document
          path: out/main.pdf
```

#### Multi-Document Build

```yaml
name: Build All Documents

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    container: dmgiulioromano/latex-docker-ubuntu:latest
    
    strategy:
      matrix:
        document: [paper, slides, appendix]
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Compile ${{ matrix.document }}
        run: latexmk -pdf -outdir=out ${{ matrix.document }}.tex
      
      - name: Upload ${{ matrix.document }}
        uses: actions/upload-artifact@v4
        with:
          name: ${{ matrix.document }}
          path: out/${{ matrix.document }}.pdf
```

#### With Custom Packages

```yaml
name: Build with Custom Packages

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    container: dmgiulioromano/latex-docker-ubuntu:small
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Install additional packages
        run: tlmgr install algorithm2e minted
      
      - name: Compile document
        run: latexmk -pdf -outdir=out main.tex
      
      - name: Upload PDF
        uses: actions/upload-artifact@v4
        with:
          name: document
          path: out/main.pdf
```

#### Release on Tag

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    container: dmgiulioromano/latex-docker-ubuntu:latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Compile
        run: latexmk -pdf -outdir=out main.tex
      
      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          files: out/main.pdf
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### GitLab CI

#### Basic Pipeline

`.gitlab-ci.yml`:

```yaml
stages:
  - build
  - deploy

build_pdf:
  stage: build
  image: dmgiulioromano/latex-docker-ubuntu:latest
  script:
    - latexmk -pdf -outdir=out main.tex
  artifacts:
    paths:
      - out/main.pdf
    expire_in: 1 week

pages:
  stage: deploy
  dependencies:
    - build_pdf
  script:
    - mkdir public
    - cp out/main.pdf public/
  artifacts:
    paths:
      - public
  only:
    - main
```

#### Multi-Stage with Testing

```yaml
stages:
  - validate
  - build
  - test

validate:
  stage: validate
  image: dmgiulioromano/latex-docker-ubuntu:minimal
  script:
    - chktex main.tex
  allow_failure: true

build:
  stage: build
  image: dmgiulioromano/latex-docker-ubuntu:medium
  script:
    - latexmk -pdf -outdir=out main.tex
  artifacts:
    paths:
      - out/
    expire_in: 1 day

test:
  stage: test
  image: ubuntu:22.04
  dependencies:
    - build
  script:
    - apt-get update && apt-get install -y file
    - file out/main.pdf | grep -q "PDF document"
```

### Jenkins

```groovy
pipeline {
    agent {
        docker {
            image 'dmgiulioromano/latex-docker-ubuntu:latest'
        }
    }
    
    stages {
        stage('Build') {
            steps {
                sh 'latexmk -pdf -outdir=out main.tex'
            }
        }
        
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'out/main.pdf'
            }
        }
    }
}
```

### Azure Pipelines

`azure-pipelines.yml`:

```yaml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

container: dmgiulioromano/latex-docker-ubuntu:latest

steps:
  - script: latexmk -pdf -outdir=out main.tex
    displayName: 'Compile LaTeX'
  
  - task: PublishBuildArtifacts@1
    inputs:
      pathToPublish: 'out/main.pdf'
      artifactName: 'document'
```

### CircleCI

`.circleci/config.yml`:

```yaml
version: 2.1

jobs:
  build:
    docker:
      - image: dmgiulioromano/latex-docker-ubuntu:latest
    steps:
      - checkout
      - run:
          name: Compile LaTeX
          command: latexmk -pdf -outdir=out main.tex
      - store_artifacts:
          path: out/main.pdf

workflows:
  build-workflow:
    jobs:
      - build
```

---

## File Organization

### Basic Structure

```
my-latex-project/
├── main.tex                 # Main document
├── references.bib           # Bibliography
├── figures/                 # Images and graphics
│   ├── diagram.pdf
│   └── photo.jpg
├── chapters/                # Content files
│   ├── introduction.tex
│   ├── methods.tex
│   └── results.tex
├── styles/                  # Custom styles
│   └── mystyle.sty
└── out/                     # Compiled output
    ├── main.pdf
    └── aux/                 # Auxiliary files
```

### Docker Compose Setup

`docker-compose.yml`:

```yaml
version: '3.8'

services:
  latex:
    image: dmgiulioromano/latex-docker-ubuntu:medium
    volumes:
      - .:/workspace
    working_dir: /workspace
    user: "${UID}:${GID}"
    environment:
      - TEXINPUTS=./styles//:
    command: tail -f /dev/null  # Keep running

  compile:
    extends: latex
    command: latexmk -pdf -outdir=out main.tex

  watch:
    extends: latex
    command: latexmk -pdf -pvc -outdir=out main.tex
```

Usage:
```bash
# One-time compile
UID=$(id -u) GID=$(id -g) docker-compose run --rm compile

# Watch mode
UID=$(id -u) GID=$(id -g) docker-compose run --rm watch
```

### Multi-Document Projects

```
project/
├── common/                  # Shared resources
│   ├── preamble.tex
│   ├── references.bib
│   └── figures/
├── paper/
│   ├── main.tex
│   └── sections/
├── slides/
│   ├── presentation.tex
│   └── graphics/
└── Makefile
```

`Makefile`:

```makefile
LATEX_IMAGE := dmgiulioromano/latex-docker-ubuntu:medium
DOCKER_RUN := docker run --rm -v "$$PWD:/workspace" -w /workspace -u "$$(id -u):$$(id -g)"

.PHONY: all paper slides clean

all: paper slides

paper:
	$(DOCKER_RUN) $(LATEX_IMAGE) \
	  latexmk -pdf -outdir=paper/out paper/main.tex

slides:
	$(DOCKER_RUN) $(LATEX_IMAGE) \
	  latexmk -pdf -outdir=slides/out slides/presentation.tex

clean:
	$(DOCKER_RUN) $(LATEX_IMAGE) \
	  sh -c "latexmk -C -outdir=paper/out && latexmk -C -outdir=slides/out"
	rm -rf paper/out slides/out
```

### Environment Variables

Set custom paths and options:

```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  -e TEXINPUTS="./styles//:" \
  -e BIBINPUTS="./bib//:" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf main.tex
```

---

## Examples

### Simple Article

`main.tex`:
```latex
\documentclass[12pt]{article}
\usepackage{graphicx}
\usepackage{hyperref}

\title{My Article}
\author{Your Name}
\date{\today}

\begin{document}
\maketitle

\section{Introduction}
This is a simple article.

\section{Conclusion}
End of article.

\end{document}
```

Compile:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:basic \
  latexmk -pdf main.tex
```

### Academic Paper with Bibliography

`paper.tex`:
```latex
\documentclass[12pt]{article}
\usepackage{amsmath,amssymb}
\usepackage{graphicx}
\usepackage[style=numeric,sorting=none]{biblatex}
\addbibresource{references.bib}

\title{Research Paper}
\author{Researcher Name}

\begin{document}
\maketitle

\section{Introduction}
According to \cite{author2023}, this is important.

\printbibliography
\end{document}
```

`references.bib`:
```bibtex
@article{author2023,
  author = {Author, A.},
  title = {Important Work},
  journal = {Journal Name},
  year = {2023}
}
```

Compile:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:small \
  latexmk -pdf paper.tex
```

### Beamer Presentation

`slides.tex`:
```latex
\documentclass{beamer}
\usetheme{Madrid}

\title{My Presentation}
\author{Your Name}
\date{\today}

\begin{document}

\frame{\titlepage}

\begin{frame}
\frametitle{Introduction}
\begin{itemize}
  \item Point one
  \item Point two
  \item Point three
\end{itemize}
\end{frame}

\begin{frame}
\frametitle{Conclusion}
Thank you!
\end{frame}

\end{document}
```

Compile:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:medium \
  latexmk -pdf slides.tex
```

### Document with Code Listings

`code-doc.tex`:
```latex
\documentclass{article}
\usepackage{listings}
\usepackage{xcolor}

\lstset{
  language=Python,
  basicstyle=\ttfamily,
  keywordstyle=\color{blue},
  commentstyle=\color{green},
  numbers=left
}

\begin{document}

\section{Code Example}

\begin{lstlisting}
def hello_world():
    print("Hello, World!")

hello_world()
\end{lstlisting}

\end{document}
```

Compile:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:small \
  latexmk -pdf code-doc.tex
```

### Multi-File Project

Project structure:
```
thesis/
├── main.tex
├── chapters/
│   ├── intro.tex
│   ├── literature.tex
│   └── conclusion.tex
└── references.bib
```

`main.tex`:
```latex
\documentclass[12pt]{book}
\usepackage[style=authoryear]{biblatex}
\addbibresource{references.bib}

\begin{document}

\tableofcontents

\include{chapters/intro}
\include{chapters/literature}
\include{chapters/conclusion}

\printbibliography

\end{document}
```

`chapters/intro.tex`:
```latex
\chapter{Introduction}
This is the introduction.
```

Compile:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:medium \
  latexmk -pdf main.tex
```

### TikZ Graphics

`diagram.tex`:
```latex
\documentclass{standalone}
\usepackage{tikz}
\usetikzlibrary{shapes,arrows}

\begin{document}
\begin{tikzpicture}[node distance=2cm]
  \node (start) [circle, draw] {Start};
  \node (process) [rectangle, draw, right of=start] {Process};
  \node (end) [circle, draw, right of=process] {End};
  
  \draw [->] (start) -- (process);
  \draw [->] (process) -- (end);
\end{tikzpicture}
\end{document}
```

Compile:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:medium \
  latexmk -pdf diagram.tex
```

---

## Performance Optimization

### Minimize Image Size

Choose the smallest variant that meets your needs:

```bash
# Instead of
docker pull dmgiulioromano/latex-docker-ubuntu:full

# Use if possible
docker pull dmgiulioromano/latex-docker-ubuntu:small
```

### Cache Dependencies

Build a custom image with pre-installed packages:

```dockerfile
FROM dmgiulioromano/latex-docker-ubuntu:small
RUN tlmgr install algorithm2e listings minted
```

Build once, use many times:
```bash
docker build -t my-latex:cached .
```

### Parallel Compilation

For multiple documents:

```makefile
.PHONY: parallel
parallel:
	$(MAKE) -j4 paper slides appendix
```

### Layer Caching in CI/CD

GitHub Actions example:

```yaml
- name: Cache Docker layers
  uses: actions/cache@v3
  with:
    path: /tmp/.buildx-cache
    key: ${{ runner.os }}-buildx-${{ github.sha }}
    restore-keys: |
      ${{ runner.os }}-buildx-
```

### Incremental Builds

Use `latexmk` for smart recompilation:

```bash
# Only recompiles what changed
latexmk -pdf main.tex
```

### Reduce Output Files

```bash
# Keep only PDF, delete aux files after
latexmk -pdf -outdir=out main.tex && latexmk -c -outdir=out
```

### Docker Build Cache

When building custom images:

```dockerfile
# Install packages in one layer
RUN tlmgr install \
    package1 \
    package2 \
    package3

# Group apt-get commands
RUN apt-get update && apt-get install -y \
    tool1 \
    tool2 \
    && rm -rf /var/lib/apt/lists/*
```

---

## Troubleshooting

### Permission Errors

**Problem:** Files created by Docker are owned by root.

**Solution:** Run with your user ID:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$(id -u):$(id -g)" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf main.tex
```

On Windows (PowerShell):
```powershell
docker run --rm -v "${PWD}:/src" -w /src `
  dmgiulioromano/latex-docker-ubuntu:latest `
  latexmk -pdf main.tex
```

### Missing Packages

**Problem:** `! LaTeX Error: File 'package.sty' not found.`

**Solution 1:** Use larger variant:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:full \
  latexmk -pdf main.tex
```

**Solution 2:** Install specific package:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  sh -c "tlmgr install package-name && latexmk -pdf main.tex"
```

**Solution 3:** Create custom image (see Package Management).

### Font Issues

**Problem:** Font not found or incorrect rendering.

**Solution for system fonts:**
```bash
docker run --rm -v "$PWD:/src" -w /src -u "0:0" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  sh -c "apt-get update && apt-get install -y fonts-liberation && fc-cache -fv && xelatex main.tex"
```

**Solution for custom fonts:**
```dockerfile
FROM dmgiulioromano/latex-docker-ubuntu:medium
COPY fonts/ /usr/share/fonts/custom/
RUN fc-cache -fv
```

### Bibliography Not Updating

**Problem:** Citations show as `[?]` or bibliography doesn't appear.

**Solution:** Use `latexmk` (handles multiple passes):
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf main.tex
```

Or manually:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  sh -c "pdflatex main && bibtex main && pdflatex main && pdflatex main"
```

### Out of Memory

**Problem:** Docker container runs out of memory.

**Solution:** Increase Docker memory limit:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  --memory=4g \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf main.tex
```

### Compilation Hangs

**Problem:** Compilation seems stuck.

**Solution:** Add non-interactive mode:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  pdflatex -interaction=nonstopmode main.tex
```

Or force with `latexmk`:
```bash
latexmk -pdf -interaction=nonstopmode main.tex
```

### Windows Path Issues

**Problem:** Volume mounting doesn't work on Windows.

**Solution (PowerShell):**
```powershell
docker run --rm -v "${PWD}:/src" -w /src `
  dmgiulioromano/latex-docker-ubuntu:latest `
  latexmk -pdf main.tex
```

**Solution (CMD):**
```cmd
docker run --rm -v "%cd%:/src" -w /src ^
  dmgiulioromano/latex-docker-ubuntu:latest ^
  latexmk -pdf main.tex
```

### Network Issues (tlmgr)

**Problem:** `tlmgr: cannot setup TLPDB`

**Solution:** Update repository:
```bash
docker run --rm dmgiulioromano/latex-docker-ubuntu:latest \
  tlmgr option repository https://mirror.ctan.org/systems/texlive/tlnet
```

### Graphics Path Issues

**Problem:** Images not found.

**Solution:** Use relative paths and ensure files are in mounted volume:
```latex
\includegraphics{./figures/image.pdf}
```

Check your mount:
```bash
docker run --rm -v "$PWD:/src" -w /src \
  dmgiulioromano/latex-docker-ubuntu:latest \
  ls -la figures/
```

---

## FAQ

### General Questions

**Q: Which image variant should I use?**

A: Start with `small` for most academic documents. Use `minimal` for CI/CD optimization where you know exactly which packages you need. Use `full` when compatibility is more important than image size.

**Q: Can I use this for production documents?**

A: Yes! The `full` variant contains the complete TeX Live distribution suitable for production use.

**Q: How do I keep my compilation reproducible?**

A: Use versioned tags instead of `latest`:
```bash
docker pull dmgiulioromano/latex-docker-ubuntu:2025.1
```

**Q: Does this work on ARM/Apple Silicon?**

A: The images are built for x86_64. For ARM, you may need to enable emulation or build from source. Check the Dockerfile for ARM-specific PATH settings (commented out).

### Technical Questions

**Q: Why Ubuntu instead of Alpine?**

A: Ubuntu provides:
- Better package availability
- More familiar environment
- Easier system package installation
- Better font support

**Q: Can I use this offline?**

A: Yes, once the image is pulled. However, `tlmgr install` requires internet. For offline use, create a custom image with all packages pre-installed.

**Q: How do I debug compilation errors?**

A: Run interactively:
```bash
docker run -it --rm -v "$PWD:/src" -w /src \
  dmgiulioromano/latex-docker-ubuntu:latest bash
```

Then run LaTeX commands manually to see detailed output.

**Q: Can I use this with Overleaf projects?**

A: Yes! Download your Overleaf project and compile locally:
```bash
unzip overleaf-project.zip
cd overleaf-project
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf main.tex
```

**Q: How do I handle external bibliography files?**

A: Mount the directory containing your `.bib` files:
```bash
docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  -e BIBINPUTS=./bibliography//: \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf main.tex
```

**Q: Can I compile multiple documents in parallel?**

A: Yes! Use GNU parallel or make with `-j` flag:
```bash
# With parallel
parallel docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" \
  dmgiulioromano/latex-docker-ubuntu:latest \
  latexmk -pdf ::: paper.tex slides.tex appendix.tex

# With make
make -j4 all
```

### CI/CD Questions

**Q: How do I cache Docker layers in CI/CD?**

A: See the CI/CD Integration section for platform-specific examples. Generally, use your CI platform's caching mechanism for Docker layers or build a custom base image.

**Q: Can I use this with GitLab Container Registry?**

A: Yes! Pull from the GitHub Container Registry or Docker Hub, or mirror to your own registry:
```bash
docker pull dmgiulioromano/latex-docker-ubuntu:latest
docker tag dmgiulioromano/latex-docker-ubuntu:latest registry.gitlab.com/youruser/project:latest
docker push registry.gitlab.com/youruser/project:latest
```

**Q: How do I handle secrets in CI/CD?**

A: Use your CI platform's secret management. Never put secrets in the document or Dockerfile.

### Performance Questions

**Q: Why is compilation slow?**

A: First run includes image pull. Subsequent runs are faster. For better performance:
- Use smaller variant if possible
- Cache Docker layers
- Use `latexmk` for incremental builds
- Consider building a custom image with pre-installed packages

**Q: How can I speed up CI/CD builds?**

A:
1. Use the smallest variant needed
2. Cache Docker layers
3. Use `-interaction=nonstopmode`
4. Parallelize multiple document builds
5. Build custom image with all packages pre-installed

**Q: What's the difference between image variants in build time?**

A: Larger variants take longer to pull but include more packages. If you need to install many packages anyway, starting with a larger variant may be faster than installing packages individually.

---

## Development

### Building Locally

Clone the repository:
```bash
git clone https://github.com/DMGiulioRomano/latex-docker-ubuntu.git
cd latex-docker-ubuntu
```

Build all variants:
```bash
make all
```

Build specific variant:
```bash
make minimal
make basic
make small
make medium
make full
```

### Testing

Run tests for all variants:
```bash
make test
```

Test specific variant:
```bash
make test-minimal
make test-basic
```

### Custom Builds

#### Change TeX Live Mirror

```bash
make full TL_MIRROR=https://mirror.example.com/CTAN/systems/texlive/tlnet
```

#### Change Image Name

```bash
make full IMAGE_ID=myuser/my-latex VERSION=custom
```

#### Build for Specific TeX Live Version

```bash
# For TeX Live 2024
make full TL_MIRROR=https://ftp.math.utah.edu/pub/tex/historic/systems/texlive/2024/tlnet-final/ VERSION=2024.1
```

### Dockerfile Structure

The Dockerfile uses build arguments for flexibility:

```dockerfile
ARG TL_MIRROR="..."       # TeX Live repository
ARG TL_SCHEME_BASIC="y"   # Install scheme-basic
ARG TL_SCHEME_SMALL="y"   # Install scheme-small
ARG TL_SCHEME_MEDIUM="y"  # Install scheme-medium
ARG TL_SCHEME_FULL="y"    # Install scheme-full
```

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test your changes
5. Submit a pull request

### Release Process

Releases are automated via GitHub Actions when tags are pushed:

```bash
# Create and push tag
git tag -a v2025.1 -m "Release 2025.1"
git push origin v2025.1
```

The workflow will:
1. Build all variants
2. Run tests
3. Push to Docker Hub and GHCR
4. Create GitHub release

---

## Reference

### latexmk Options

| Option | Description |
|--------|-------------|
| `-pdf` | Generate PDF via pdflatex |
| `-xelatex` | Use XeLaTeX |
| `-lualatex` | Use LuaLaTeX |
| `-pvc` | Preview continuously (watch mode) |
| `-c` | Clean auxiliary files |
| `-C` | Clean all generated files |
| `-g` | Force compilation |
| `-f` | Force even after errors |
| `-silent` | Minimize output |
| `-interaction=nonstopmode` | Don't pause on errors |
| `-outdir=DIR` | Output directory |
| `-auxdir=DIR` | Auxiliary files directory |

Full documentation: https://ctan.org/pkg/latexmk

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `TEXINPUTS` | Search path for input files | `./styles//:` |
| `BIBINPUTS` | Search path for bib files | `./bib//:` |
| `TEXMFHOME` | User texmf tree | `~/.texmf` |

### Docker Run Options

| Option | Description | Example |
|--------|-------------|---------|
| `--rm` | Remove container after exit | `--rm` |
| `-v` | Mount volume | `-v "$PWD:/src"` |
| `-w` | Working directory | `-w /src` |
| `-u` | User ID | `-u "$UID:$GID"` |
| `-it` | Interactive terminal | `-it` |
| `--memory` | Memory limit | `--memory=4g` |
| `-e` | Environment variable | `-e TEXINPUTS=./styles//:` |

### Common Packages by Category

#### Math
- `amsmath`, `amssymb`, `amsfonts`
- `mathtools`
- `physics`
- `unicode-math` (XeLaTeX/LuaLaTeX)

#### Graphics
- `graphicx`
- `tikz`, `pgfplots`
- `circuitikz`
- `tikz-cd`

#### Code
- `listings`
- `minted` (requires pygments)
- `fancyvrb`
- `algorithmicx`, `algorithm2e`

#### Bibliography
- `biblatex` + `biber`
- `natbib`

#### Fonts
- `fontspec` (XeLaTeX/LuaLaTeX)
- `lmodern`
- `libertine`

#### Formatting
- `geometry`
- `fancyhdr`
- `hyperref`
- `xcolor`

### Image Tags

| Tag Pattern | Example | Description |
|-------------|---------|-------------|
| `latest` | `latest` | Latest full variant |
| `latest-VARIANT` | `latest-small` | Latest specific variant |
| `VERSION` | `2025.1` | Specific version (full) |
| `VERSION-VARIANT` | `2025.1-small` | Specific version and variant |

### Registry Locations

- **Docker Hub**: `docker.io/dmgiulioromano/latex-docker-ubuntu`
- **GitHub Container Registry**: `ghcr.io/dmgiulioromano/latex-docker-ubuntu`

Both registries contain identical images.

### File Paths in Container

| Path | Description |
|------|-------------|
| `/opt/texlive/` | TeX Live installation |
| `/opt/texlive/bin/x86_64-linux/` | LaTeX binaries |
| `/usr/share/fonts/` | System fonts |
| `/workspace` | Recommended working directory |

### Useful Shell Aliases

Add to your `~/.bashrc` or `~/.zshrc`:

```bash
# Simple compilation
alias dlatex='docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" dmgiulioromano/latex-docker-ubuntu:latest latexmk -pdf'

# Watch mode
alias dlatex-watch='docker run --rm -v "$PWD:/src" -w /src -u "$UID:$GID" dmgiulioromano/latex-docker-ubuntu:latest latexmk -pdf -pvc'

# Shell access
alias dlatex-shell='docker run -it --rm -v "$PWD:/src" -w /src dmgiulioromano/latex-docker-ubuntu:latest bash'
```

Usage:
```bash
dlatex main.tex
dlatex-watch main.tex
```

### Version History

| Version | TeX Live | Release Date | Notes |
|---------|----------|--------------|-------|
| 2025.1 | 2025 | 2025-01 | Current stable |
| 2024.1 | 2024 | 2024-01 | Previous stable |

### Support Resources

- **Documentation**: https://github.com/DMGiulioRomano/latex-docker-ubuntu/wiki
- **Issues**: https://github.com/DMGiulioRomano/latex-docker-ubuntu/issues
- **Discussions**: https://github.com/DMGiulioRomano/latex-docker-ubuntu/discussions
- **Docker Hub**: https://hub.docker.com/r/dmgiulioromano/latex-docker-ubuntu
- **LaTeX Documentation**: https://www.latex-project.org/help/documentation/
- **TeX Live**: https://www.tug.org/texlive/

---

## License

This project is licensed under the MIT License. See the [[LICENSE](https://claude.ai/chat/LICENSE)](LICENSE) file for details.

## Acknowledgments

Based on [[kjarosh/latex-docker](https://github.com/kjarosh/latex-docker)](https://github.com/kjarosh/latex-docker), adapted for Ubuntu environments.

---

*Last updated: November 2025*