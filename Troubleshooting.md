# Troubleshooting Guide

Common issues and solutions for Digdag Viz.

## Installation Issues

### "Command not found: digdag-viz"

**Cause:** Python's bin directory not in PATH

**Solution:**
```bash
# Find where pip installed it
pip show digdag-viz

# Add to PATH (add to ~/.bashrc or ~/.zshrc)
export PATH="$HOME/.local/bin:$PATH"

# Or use full path
python -m digdaggraph.cli --help
```

---

### "Graphviz not found"

**Cause:** Graphviz system package not installed

**Solution:**
```bash
# macOS
brew install graphviz

# Ubuntu/Debian
sudo apt-get update
sudo apt-get install graphviz graphviz-dev

# RHEL/CentOS
sudo yum install graphviz graphviz-devel

# Verify installation
dot -V
```

---

## Visualization Issues

### "No workflow documents found"

**Cause:** No `.dig` files in the specified path

**Solution:**
```bash
# Check for .dig files
find /path/to/workflows -name "*.dig"

# Ensure you're pointing to the right directory
digdag-viz ./correct-path --verbose
```

---

### "Failed to render graph"

**Cause:** Invalid workflow syntax or missing dependencies

**Solution:**
```bash
# Run with verbose mode to see details
digdag-viz ./workflows --verbose

# Check for syntax errors in .dig files
# Common issues:
# - Missing colons after task names
# - Incorrect indentation
# - Invalid YAML syntax
```

---

### Graphs Look Distorted

**Cause:** Graph direction or complexity

**Solution:**
```bash
# Try different direction
digdag-viz ./workflows --direction TB  # Top to Bottom

# Limit depth for complex workflows
digdag-viz ./workflows --max-depth 5

# Use PNG for better rendering
digdag-viz ./workflows --format png
```

---

## Performance Issues

### Slow Generation for Large Repositories

**Solutions:**

1. **Use Filtering:**
```bash
digdag-viz ./workflows \
  --exclude "**/test_*.dig" \
  --exclude "**/.archive/**" \
  --exclude "**/backup/**"
```

2. **Limit Depth:**
```bash
digdag-viz ./workflows --max-depth 3
```

3. **Process in Batches:**
```bash
# Process one project at a time
digdag-viz ./workflows/project-a --outdir output/project-a
digdag-viz ./workflows/project-b --outdir output/project-b
```

---

### Memory Issues

**Cause:** Very large or complex workflows

**Solutions:**

1. **Reduce Depth:**
```bash
digdag-viz ./workflows --max-depth 3
```

2. **Use PNG Instead of SVG:**
```bash
digdag-viz ./workflows --format png
```

3. **Increase System Memory:**
```bash
# Docker
docker run -m 4g ... digdag-viz ...
```

---

## CI/CD Issues

### GitHub Actions: "Action not found"

**Cause:** Incorrect action reference

**Solution:**
```yaml
# ✅ Correct
uses: anilkulkarni87/digdag-viz@v1

# ❌ Wrong
uses: treasure-data/digdag-graph@v2
```

---

### GitLab CI: "pip install failed"

**Cause:** Missing build dependencies

**Solution:**
```yaml
before_script:
  - apt-get update
  - apt-get install -y graphviz graphviz-dev python3-dev
  - pip install .
```

---

### Docker: "Permission denied"

**Cause:** Output directory permissions

**Solution:**
```bash
# Create output directory first
mkdir -p ./output

# Run with user permissions
docker run -u $(id -u):$(id -g) \
  -v $(pwd)/workflows:/workflows \
  -v $(pwd)/output:/output \
  digdag-viz /workflows --outdir /output
```

---

## Output Issues

### SQL Queries Not Showing

**Cause:** SQL files not in expected location

**Solution:**
```bash
# Ensure SQL files are relative to .dig file
workflows/
├── my_workflow.dig
└── queries/
    └── my_query.sql  # Referenced as queries/my_query.sql

# Check verbose output for file resolution
digdag-viz ./workflows --verbose
```

---

### Broken Links in HTML

**Cause:** Files moved after generation

**Solution:**
- Keep generated HTML files in the same directory structure
- Don't move individual HTML files without their dependencies
- Regenerate if you need to reorganize

---

## Special Cases

### Workflows with `!include`

**Status:** ✅ Supported

**Note:** Ensure included files are in the correct relative path.

---

### Workflows with `_error` Blocks

**Status:** ✅ Supported (as of v2.0.0)

**Features:**
- Inline visualization
- Red color coding
- Dashed connection lines

---

### Workflows with `_do` / `_else_do`

**Status:** ✅ Supported (as of v2.0.0)

**Features:**
- Green for `_do` blocks
- Orange for `_else_do` blocks
- Conditional flow visualization

---

## Getting Help

If your issue isn't listed here:

1. **Check Existing Issues:** [GitHub Issues](https://github.com/anilkulkarni87/digdag-viz/issues)
2. **Search Discussions:** [GitHub Discussions](https://github.com/anilkulkarni87/digdag-viz/discussions)
3. **Create New Issue:** Include:
   - Digdag Viz version (`digdag-viz --version`)
   - Python version (`python --version`)
   - Graphviz version (`dot -V`)
   - Error message (with `--verbose`)
   - Sample `.dig` file (if possible)

---

[← GitHub Actions Setup](GitHub-Actions-Setup) | [Home](Home)
