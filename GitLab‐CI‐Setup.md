# GitLab CI Setup

Automate workflow visualization with GitLab CI/CD.

## Quick Start

### 1. Create CI Configuration

Add to `.gitlab-ci.yml`:

```yaml
visualize-workflows:
  image: python:3.11-slim
  
  before_script:
    - apt-get update && apt-get install -y graphviz
    - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
  
  script:
    - digdag-viz . --outdir public
  
  artifacts:
    paths:
      - public
    expire_in: 30 days
  
  only:
    - main
```

### 2. Commit and Push

```bash
git add .gitlab-ci.yml
git commit -m "Add workflow visualization"
git push
```

### 3. View Results

Go to **CI/CD → Pipelines** → Click on your pipeline → **Browse** artifacts

---

## Deploy to GitLab Pages

```yaml
pages:
  image: python:3.11-slim
  
  before_script:
    - apt-get update && apt-get install -y graphviz
    - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
  
  script:
    - digdag-viz . --outdir public
  
  artifacts:
    paths:
      - public
  
  only:
    - main
```

**Your visualizations will be available at:**
`https://yourusername.gitlab.io/your-project/`

---

## Common Scenarios

### With Environment Variables

```yaml
variables:
  WORKFLOW_PATH: "."
  OUTPUT_DIR: "public"
  GRAPH_FORMAT: "svg"
  GRAPH_DIRECTION: "LR"
  EXCLUDE_PATTERNS: "**/test_*.dig,**/.archive/**"

visualize:
  image: python:3.11-slim
  
  before_script:
    - apt-get update && apt-get install -y graphviz
    - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
  
  script:
    - |
      digdag-viz $WORKFLOW_PATH \
        --outdir $OUTPUT_DIR \
        --format $GRAPH_FORMAT \
        --direction $GRAPH_DIRECTION \
        --exclude "$EXCLUDE_PATTERNS"
  
  artifacts:
    paths:
      - public
```

---

### Multiple Projects

```yaml
visualize:
  image: python:3.11-slim
  
  before_script:
    - apt-get update && apt-get install -y graphviz
    - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
  
  parallel:
    matrix:
      - PROJECT: [project-a, project-b, project-c]
  
  script:
    - digdag-viz ./$PROJECT --outdir public/$PROJECT
  
  artifacts:
    paths:
      - public
```

---

### Scheduled Pipeline

```yaml
visualize:
  image: python:3.11-slim
  
  before_script:
    - apt-get update && apt-get install -y graphviz
    - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
  
  script:
    - digdag-viz . --outdir public
  
  artifacts:
    paths:
      - public
  
  only:
    - schedules
    - main
```

**Setup Schedule:**
1. Go to **CI/CD → Schedules**
2. Click **New schedule**
3. Set interval (e.g., weekly)

---

### With Docker Cache

Speed up builds by caching dependencies:

```yaml
visualize:
  image: python:3.11-slim
  
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - .cache/pip
  
  before_script:
    - export PIP_CACHE_DIR=.cache/pip
    - apt-get update && apt-get install -y graphviz
    - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
  
  script:
    - digdag-viz . --outdir public
  
  artifacts:
    paths:
      - public
```

---

### Merge Request Pipelines

Generate visualizations for merge requests:

```yaml
visualize-mr:
  image: python:3.11-slim
  
  before_script:
    - apt-get update && apt-get install -y graphviz
    - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
  
  script:
    - digdag-viz . --outdir public
  
  artifacts:
    paths:
      - public
    expire_in: 7 days
  
  only:
    - merge_requests
```

---

## Advanced Configuration

### Multi-Stage Pipeline

```yaml
stages:
  - validate
  - visualize
  - deploy

validate-workflows:
  stage: validate
  image: python:3.11-slim
  script:
    - pip install pyyaml
    - python -c "import yaml; [yaml.safe_load(open(f)) for f in $(find . -name '*.dig')]"

visualize-workflows:
  stage: visualize
  image: python:3.11-slim
  
  before_script:
    - apt-get update && apt-get install -y graphviz
    - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
  
  script:
    - digdag-viz . --outdir public
  
  artifacts:
    paths:
      - public

deploy-pages:
  stage: deploy
  dependencies:
    - visualize-workflows
  script:
    - echo "Deploying to GitLab Pages"
  artifacts:
    paths:
      - public
  only:
    - main
```

---

### With Filtering

```yaml
visualize-production:
  image: python:3.11-slim
  
  before_script:
    - apt-get update && apt-get install -y graphviz
    - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
  
  script:
    - |
      digdag-viz . \
        --outdir public \
        --include-only "**/prod_*.dig" \
        --exclude "**/test_*.dig,**/.archive/**" \
        --max-depth 5
  
  artifacts:
    paths:
      - public
```

---

## Using Docker Image

If you prefer using a Docker image:

```yaml
visualize:
  image: docker:latest
  
  services:
    - docker:dind
  
  script:
    - docker build -t digdag-viz .
    - docker run -v $(pwd):/workspace digdag-viz /workspace --outdir /workspace/public
  
  artifacts:
    paths:
      - public
```

---

## Troubleshooting

### "Graphviz not found"

Ensure Graphviz is installed in `before_script`:

```yaml
before_script:
  - apt-get update
  - apt-get install -y graphviz graphviz-dev
```

---

### "pip install failed"

Add build dependencies:

```yaml
before_script:
  - apt-get update
  - apt-get install -y graphviz python3-dev build-essential
  - pip install git+https://github.com/anilkulkarni87/digdag-viz.git
```

---

### Slow Pipeline

Use caching and filtering:

```yaml
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - .cache/pip

script:
  - digdag-viz . --outdir public --exclude "**/test_*.dig"
```

---

### Artifacts Too Large

Reduce artifact size:

```yaml
script:
  - digdag-viz . --outdir public --format png  # Smaller than SVG
  
artifacts:
  paths:
    - public
  expire_in: 7 days  # Auto-cleanup
```

---

## Complete Example

See [`.gitlab-ci.yml`](https://github.com/anilkulkarni87/digdag-viz/blob/main/.gitlab-ci.yml) in the repository for a working example.

---

## Environment-Specific Configuration

### Development

```yaml
visualize-dev:
  script:
    - digdag-viz . --outdir public --verbose
  only:
    - develop
```

### Production

```yaml
visualize-prod:
  script:
    - digdag-viz . --outdir public --include-only "**/prod_*.dig"
  only:
    - main
```

---

[← GitHub Actions Setup](GitHub-Actions-Setup) | [Docker Usage →](Docker-Usage)
