# Examples Gallery

Real-world examples of Digdag workflows visualized with Digdag Viz.

## Basic Workflows

### Simple ETL Pipeline

A basic Extract-Transform-Load workflow:

```yaml
# daily_etl.dig
timezone: UTC

+extract:
  td>: queries/extract.sql

+transform:
  td>: queries/transform.sql

+load:
  td>: queries/load.sql
```

**Features Demonstrated:**
- Linear task flow
- SQL query integration
- Simple dependencies

---

### Scheduled Data Processing

Daily scheduled workflow with error handling:

```yaml
# scheduled_processing.dig
timezone: UTC

_schedule:
  cron: "0 2 * * *"

+process_data:
  td>: queries/process.sql
  
_error:
  +notify:
    sh>: curl -X POST https://hooks.slack.com/...
```

**Features Demonstrated:**
- Schedule configuration
- Error handling (`_error` block)
- External notifications

---

## Advanced Workflows

### Conditional Execution

Using `if>` with `_do` and `_else_do`:

```yaml
+check_data:
  td>: queries/check_volume.sql
  store_last_results: true

+conditional_process:
  if>: ${td.last_results.volume > 1000}
  _do:
    +high_volume_process:
      td>: queries/high_volume.sql
  _else_do:
    +low_volume_process:
      td>: queries/low_volume.sql
```

**Features Demonstrated:**
- Conditional branching
- Variable usage
- Different execution paths

---

### Parallel Processing

Processing multiple datasets in parallel:

```yaml
+prepare:
  td>: queries/prepare.sql

+parallel_processing:
  _parallel: true
  
  +process_region_us:
    td>: queries/process_us.sql
  
  +process_region_eu:
    td>: queries/process_eu.sql
  
  +process_region_asia:
    td>: queries/process_asia.sql

+aggregate:
  td>: queries/aggregate.sql
```

**Features Demonstrated:**
- Parallel execution
- Multiple branches
- Aggregation after parallel tasks

---

### Complex Multi-Stage Pipeline

Production-grade workflow with multiple stages:

```yaml
timezone: UTC

_schedule:
  cron: "0 1 * * *"

+stage1_extract:
  _parallel: true
  +extract_users:
    td>: queries/extract_users.sql
  +extract_events:
    td>: queries/extract_events.sql

+stage2_transform:
  +join_data:
    td>: queries/join.sql
  +enrich:
    td>: queries/enrich.sql

+stage3_load:
  if>: ${td.last_results.row_count > 0}
  _do:
    +load_to_warehouse:
      td>: queries/load.sql
    +update_metadata:
      td>: queries/metadata.sql

_error:
  +alert_team:
    sh>: ./scripts/alert.sh
```

**Features Demonstrated:**
- Multi-stage pipeline
- Parallel extraction
- Conditional loading
- Error handling
- Shell script integration

---

## Visualization Features

### What Digdag Viz Shows

For each workflow, you'll see:

1. **Color-Coded Tasks**
   - 🟦 `td>` - Treasure Data queries (teal)
   - 🟨 `sh>` - Shell commands (blue)
   - 🟩 `py>` - Python scripts (orange)
   - 🟥 `_error` - Error handlers (red)

2. **Interactive Elements**
   - Click tasks to view details
   - Hover to highlight dependencies
   - Click SQL queries to view full code

3. **Special Blocks**
   - `_parallel` - Grouped with visual indicator
   - `_error` - Dashed red connection
   - `_do` / `_else_do` - Conditional branches

---

## Industry Examples

### E-Commerce: Daily Sales Report

```yaml
+extract_orders:
  td>: queries/extract_orders.sql

+calculate_metrics:
  _parallel: true
  +revenue:
    td>: queries/revenue.sql
  +conversion:
    td>: queries/conversion.sql
  +inventory:
    td>: queries/inventory.sql

+generate_report:
  td>: queries/final_report.sql
```

### Gaming: Player Analytics

```yaml
+extract_events:
  td>: queries/player_events.sql

+calculate_engagement:
  td>: queries/engagement_metrics.sql

+segment_players:
  if>: ${session_date_hour == 0}
  _do:
    +daily_segmentation:
      td>: queries/segment.sql
```

---

## Contributing Examples

Have a cool workflow to share? [Submit it here](https://github.com/anilkulkarni87/digdag-viz/discussions)!

---

[← Getting Started](Getting-Started) | [GitHub Actions Setup →](GitHub-Actions-Setup)
