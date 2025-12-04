# GitHub Actions Setup

Automate workflow visualization with GitHub Actions.

## Quick Start

### 1. Create Workflow File

Create `.github/workflows/visualize.yml`:

```yaml
name: Visualize Workflows

on:
  push:
    branches: [main]
    paths:
      - '**/*.dig'
  workflow_dispatch:

jobs:
  visualize:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Generate Visualizations
        uses: anilkulkarni87/digdag-viz@v1
        with:
          workflow-path: '.'
          output-dir: 'docs/graphs'
      
      - name: Upload Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: workflow-visualizations
          path: docs/graphs/
```

### 2. Commit and Push

```bash
git add .github/workflows/visualize.yml
git commit -m "Add workflow visualization"
git push
```

### 3. View Results

Go to **Actions** tab → Click on your workflow run → Download artifacts

---

## Common Scenarios

### Auto-Deploy to GitHub Pages

```yaml
name: Deploy Visualizations

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Generate Visualizations
        uses: anilkulkarni87/digdag-viz@v1
        with:
          workflow-path: '.'
          output-dir: 'public'
      
      - name: Setup Pages
        uses: actions/configure-pages@v4
      
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: 'public'
      
      - name: Deploy to GitHub Pages
        uses: actions/deploy-pages@v4
```

**Setup Required:**
1. Go to Settings → Pages
2. Source: **GitHub Actions**
3. Your docs will be at: `https://yourusername.github.io/your-repo/`

---

### Auto-Commit Generated Graphs

```yaml
- name: Generate Visualizations
  uses: anilkulkarni87/digdag-viz@v1
  with:
    workflow-path: '.'
    output-dir: 'docs/graphs'

- name: Commit Changes
  run: |
    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"
    git add docs/graphs/
    git diff --staged --quiet || git commit -m "docs: update visualizations [skip ci]"
    git push
```

**Note:** Add `[skip ci]` to avoid infinite loops!

---

### PR Comments with Preview

```yaml
- name: Generate Visualizations
  uses: anilkulkarni87/digdag-viz@v1
  with:
    workflow-path: '.'
    output-dir: 'graphs'

- name: Comment on PR
  if: github.event_name == 'pull_request'
  uses: actions/github-script@v7
  with:
    script: |
      const fs = require('fs');
      const files = fs.readdirSync('graphs').filter(f => f.endsWith('.html'));
      const comment = `## 📊 Workflow Visualizations Generated
      
      ${files.length} workflow(s) visualized.
      
      [Download artifacts](https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}) to view.`;
      
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: comment
      });
```

---

## Advanced Configuration

### Multiple Projects

```yaml
strategy:
  matrix:
    project: [project-a, project-b, project-c]

steps:
  - uses: actions/checkout@v4
  
  - name: Visualize ${{ matrix.project }}
    uses: anilkulkarni87/digdag-viz@v1
    with:
      workflow-path: './${{ matrix.project }}'
      output-dir: 'docs/${{ matrix.project }}'
```

### Scheduled Generation

```yaml
on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly on Sunday
  workflow_dispatch:
```

### With Filtering

```yaml
- uses: anilkulkarni87/digdag-viz@v1
  with:
    workflow-path: '.'
    output-dir: 'docs/graphs'
    exclude-patterns: '**/test_*.dig,**/.archive/**'
    include-patterns: '**/prod_*.dig'
```

---

## Troubleshooting

### Action Not Found

Ensure you're using the correct marketplace name:

```yaml
uses: anilkulkarni87/digdag-viz@v1  # ✅ Correct
uses: anilkulkarni87/digdag-graph@v1  # ❌ Old name
```

### Permission Denied (Auto-commit)

Add write permissions:

```yaml
permissions:
  contents: write
```

### Large Repositories

Use filtering to reduce processing time:

```yaml
with:
  exclude-patterns: '**/test_*.dig,**/backup/**'
  max-depth: '5'
```

---

## Full Example

See [`.github/workflows/visualize-workflows.yml`](https://github.com/anilkulkarni87/digdag-viz/blob/main/.github/workflows/visualize-workflows.yml) in the repository for a complete working example.

---

[← Examples Gallery](Examples-Gallery) | [GitLab CI Setup →](GitLab-CI-Setup)
