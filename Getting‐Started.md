# Getting Started with Digdag Viz

This guide will help you create your first workflow visualization in under 5 minutes.

## Prerequisites

- Python 3.11 or higher
- Graphviz installed on your system
- Access to `.dig` workflow files

## Installation

### Step 1: Install Graphviz

```bash
# macOS
brew install graphviz

# Ubuntu/Debian
sudo apt-get install graphviz

# Windows
# Download from https://graphviz.org/download/
```

### Step 2: Install Digdag Viz

```bash
# From GitHub
pip install git+https://github.com/anilkulkarni87/digdag-viz.git

# Or clone and install locally
git clone https://github.com/anilkulkarni87/digdag-viz.git
cd digdag-viz
pip install -e .
```

### Step 3: Verify Installation

```bash
digdag-viz --version
```

## Your First Visualization

### 1. Prepare Your Workflows

Ensure you have `.dig` files in a directory:

```
my-workflows/
├── daily_import.dig
├── weekly_report.dig
└── queries/
    ├── extract.sql
    └── transform.sql
```

### 2. Generate Visualizations

```bash
digdag-viz ./my-workflows --outdir output
```

### 3. View Results

```bash
# macOS
open output/index.html

# Linux
xdg-open output/index.html

# Windows
start output/index.html
```

## What You'll See

The generated output includes:

- **`index.html`** - Main dashboard with all workflows
- **`scheduled_workflows.html`** - Table of scheduled workflows
- **`unscheduled_workflows.html`** - Unscheduled workflows
- **`[workflow-name].html`** - Interactive graph for each workflow
- **`queries/`** - SQL query viewers

## Common Options

### Change Output Format

```bash
# Generate PNG instead of SVG
digdag-viz ./workflows --outdir output --format png
```

### Exclude Test Workflows

```bash
digdag-viz ./workflows --outdir output \
  --exclude "**/test_*.dig" \
  --exclude "**/.archive/**"
```

### Verbose Output

```bash
digdag-viz ./workflows --outdir output --verbose
```

## Next Steps

- [Configure with `.digdag-graph.yml`](https://github.com/anilkulkarni87/digdag-viz/blob/main/docs/configuration.md)
- [Set up GitHub Actions](GitHub-Actions-Setup)
- [Explore Examples](Examples-Gallery)

## Troubleshooting

### "Command not found: digdag-viz"

Ensure Python's bin directory is in your PATH:

```bash
# Add to ~/.bashrc or ~/.zshrc
export PATH="$HOME/.local/bin:$PATH"
```

### "Graphviz not found"

Install Graphviz system package (see Step 1 above).

### "No workflow documents found"

Ensure you're pointing to a directory with `.dig` files:

```bash
# Check for .dig files
find ./workflows -name "*.dig"
```

---

[← Back to Home](Home) | [Examples Gallery →](Examples-Gallery)
