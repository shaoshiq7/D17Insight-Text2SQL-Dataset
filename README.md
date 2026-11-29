# D17Insight Text2SQL Dataset

A Spider 1.0–derived dataset for SQL generation from **structured query intent, semantic configuration, and database schema**.

This repository contains **5,015 source-question records**, **2,831 distinct SQL queries**, **112 databases**, and **26 custom business domains**. It provides structured QuerySpec annotations, database-level semantic catalogs, SQLite schemas, conversation-format training data, source provenance, and reproducible validation scripts.

The dataset supports the SQL generation component of [D17Insight](https://github.com/shaoshiq7/D17Insight), a multi-agent platform for business data analysis.

---

## Contents

- [Overview](#overview)
- [Task Definition](#task-definition)
- [Dataset Statistics](#dataset-statistics)
- [Repository Structure](#repository-structure)
- [Understanding the Three Input Components](#understanding-the-three-input-components)
- [Data Formats](#data-formats)
- [Construction Pipeline](#construction-pipeline)
- [Splits and Deduplication](#splits-and-deduplication)
- [Domain Coverage](#domain-coverage)
- [Quick Start](#quick-start)
- [Supervised Fine-Tuning](#supervised-fine-tuning)
- [Validation and Evaluation](#validation-and-evaluation)
- [Integration with D17Insight](#integration-with-d17insight)
- [Dataset Characteristics](#dataset-characteristics)
- [License and Attribution](#license-and-attribution)
- [Citation](#citation)

## Overview

Traditional Text-to-SQL systems commonly translate a natural-language question and a database schema directly into SQL:

```text
Natural-language question + Schema → SQL
```

D17Insight separates business understanding from SQL generation. An upstream component identifies the relevant dataset, resolves business terminology, and produces a structured query request. The SQL generation component then translates that request into an executable query:

```text
QuerySpec + Semantic Configuration + Schema → SQL
```

This dataset supports that separation by pairing Spider SQL annotations with a structured logical request and its associated database context.

Each source record preserves the original question and SQL for traceability. The model-facing training input contains the structured request, a relevant projection of the semantic catalog, and schema DDL. The assistant response contains the target SQL.

The release includes:

- Original questions and SQL annotations with source identifiers.
- Extended QuerySpec representations of query logic.
- Semantic catalogs for 112 databases.
- JSON schemas and SQLite DDL.
- Training and validation conversations.
- A deduplicated SQL catalog.
- Database and domain mappings.
- Dataset construction, validation, and token-counting scripts.

## Task Definition

### Input

A model receives three components:

1. **QuerySpec** — the logical query request.
2. **Semantic Configuration** — entity, field, relationship, and aggregation definitions.
3. **Schema** — the database structure expressed as SQLite DDL.

### Output

The model produces a SQL statement implementing the supplied request.

```text
Input
├── QuerySpec
├── Semantic Configuration
└── Schema
        ↓
SQL Generation Model
        ↓
Target SQL
```

### Scope of the task

The QuerySpec annotations are derived from the reference SQL. They contain explicit query structure, including projections, filters, aggregation, joins, and nested expressions where applicable.

This makes the dataset suitable for studying **structured-request-to-SQL translation** and for training SQL generation components within larger agent systems.

The original natural-language question remains available in the source record, but it is not included in the released conversation prompt.

## Dataset Statistics

Statistics are recorded in [`statistics.json`](statistics.json) and checked by [`validation_report.json`](validation_report.json).

| Statistic | Value |
|---|---:|
| Source-question records | 5,015 |
| Unique sample IDs | 5,015 |
| Unique database–question pairs | 5,015 |
| Unique question strings across all databases | 5,011 |
| Distinct original SQL strings | 2,831 |
| Distinct normalized SQL queries | 2,831 |
| Distinct database–SQL pairs | 2,831 |
| Distinct structured input–output pairs | 2,831 |
| Databases | 112 |
| Custom business domains | 26 |
| Training records | 4,413 |
| Internal validation records | 602 |
| Training databases | 100 |
| Internal validation databases | 12 |
| Training–validation database overlap | 0 |
| Database overlap with Spider official dev | 0 |

### Interpreting the counts

**5,015** counts source-question records. Each record preserves an original question, its database identity, and its reference SQL.

**2,831** counts distinct SQL queries. In this release, it also equals the number of distinct structured input–output pairs.

Different natural-language questions can correspond to the same SQL. Once those questions are converted into structured requests, their complete model-facing inputs may also become identical.

**112** counts databases, each identified by a `db_id` and its own schema.

**26** counts custom business-domain categories used to organize those databases. These categories are defined by this project rather than copied from Spider's original domain taxonomy.

The difference between 5,015 source records and 5,011 globally unique question strings comes from identical question text appearing in different databases.

## Repository Structure

```text
D17Insight-Text2SQL-Dataset/
├── README.md
├── LICENSE
│
├── samples.jsonl
├── train.json
├── valid.json
├── unique_sql.jsonl
├── examples_10.json
│
├── schemas/
│   ├── <db_id>.json
│   └── <db_id>.sql
│
├── semantic_configs/
│   └── <db_id>.json
│
├── queryspec_contract.json
├── source_tables.json
├── source_manifest.json
├── selection.json
├── split_ids.json
│
├── domain_mapping.json
├── domain_taxonomy.json
├── domain_statistics.json
│
├── statistics.json
├── validation_report.json
├── token_lengths.json
├── manifest.sha256.json
│
├── raw/
├── scripts/
├── tokenizer/
├── requirements-build.txt
└── 数据说明.txt
```

### Main files

| File or directory | Purpose |
|---|---|
| `samples.jsonl` | Complete sample records with QuerySpec, target SQL, references, and provenance |
| `train.json` | Training conversations containing 4,413 source records |
| `valid.json` | Internal validation conversations containing 602 source records |
| `unique_sql.jsonl` | SQL catalog grouping source records by normalized query identity |
| `examples_10.json` | Ten expanded examples with semantic configuration and DDL |
| `schemas/` | Database schema metadata and SQLite DDL |
| `semantic_configs/` | Database-level technical semantic catalogs |
| `queryspec_contract.json` | QuerySpec version, required fields, operators, and node grammar |
| `selection.json` | Deterministic source-record selection |
| `split_ids.json` | Sample membership for training and internal validation |
| `domain_mapping.json` | Custom domain membership |
| `domain_taxonomy.json` | Domain definitions and classification metadata |
| `domain_statistics.json` | Per-domain database, sample, and SQL counts |
| `source_manifest.json` | Source revision, download locations, and hashes |
| `source_tables.json` | Source Spider schema annotations |
| `statistics.json` | Dataset counts and construction metadata |
| `validation_report.json` | Dataset consistency and compilation checks |
| `token_lengths.json` | Sequence-length statistics using the bundled Qwen tokenizer |
| `manifest.sha256.json` | File checksums for integrity inspection |
| `raw/` | Source annotations used by the construction scripts |
| `scripts/` | Construction, conversion, validation, and token-counting utilities |
| `tokenizer/` | Tokenizer assets used for reproducible length analysis |

## Understanding the Three Input Components

### QuerySpec

QuerySpec describes **what the current request asks the SQL generator to compute**.

The extended representation can express:

- Selected fields and expressions.
- Parameterized aggregation.
- Source entities.
- Filtering conditions.
- Joins and aliases.
- Grouping and aggregate filters.
- Sorting and row limits.
- Nested queries.
- Set operations.

The contract version is:

```text
spider_semantic_v1
```

Required top-level fields are:

```json
{
  "version": "spider_semantic_v1",
  "dataset_id": "<database_id>",
  "semantic_version": "1.0",
  "request": {}
}
```

See [`queryspec_contract.json`](queryspec_contract.json) for the complete operator mapping.

### Semantic Configuration

The semantic configuration describes the entities and operations available within a database.

It includes information such as:

- Entity identifiers and labels.
- Field identifiers, names, and types.
- Primary-key annotations.
- Foreign-key relationships.
- Parameterized aggregate definitions.
- Dataset identity and configuration version.
- SQL dialect and policy metadata.

The full catalog is stored in:

```text
semantic_configs/<db_id>.json
```

Training prompts contain a compact projection of the relevant catalog rather than every entity in the database.

These catalogs are automatically derived technical semantics. Organization-specific definitions such as recognized revenue, business time zones, currency conversions, or approved payment-status rules require explicit configuration in a production semantic layer.

### Schema

The schema describes the database structure used to generate SQL.

Each database has:

```text
schemas/<db_id>.json
schemas/<db_id>.sql
```

The JSON file provides structured schema metadata. The SQL file provides SQLite DDL.

Prompt DDL is reconstructed from Spider schema annotations. Numeric fields are represented using SQLite-compatible numeric types, while other fields use text representations.

These schemas support query construction and compilation checks; they are not exports of the original populated database contents.

### How they work together

For the question:

```text
How many farms are there?
```

The three components provide different information:

| Component | Information supplied |
|---|---|
| QuerySpec | Count records from the `farm` entity |
| Semantic configuration | Resolve the counting operation and entity metadata |
| Schema | Describe the `farm` table and its fields |

The target SQL is:

```sql
SELECT count(*) FROM farm
```

## Data Formats

### Complete sample record

The following record illustrates the structure of `samples.jsonl`:

```json
{
  "id": "spider_train_00016",
  "db_id": "farm",
  "domain_id": "agriculture_food_and_dining",
  "original_question": "How many farms are there?",
  "query_spec": {
    "version": "spider_semantic_v1",
    "dataset_id": "farm",
    "semantic_version": "1.0",
    "request": {
      "op": "query",
      "outputs": [
        {
          "metric": "agg_count",
          "arguments": {
            "this": {
              "op": "star"
            },
            "expressions": [],
            "big_int": true
          }
        }
      ],
      "source": {
        "op": "from",
        "this": {
          "op": "entity",
          "name": {
            "op": "name",
            "text": "farm",
            "quoted": false
          }
        }
      }
    }
  },
  "semantic_config_ref": "semantic_configs/farm.json",
  "schema_ref": "schemas/farm.json",
  "schema_ddl_ref": "schemas/farm.sql",
  "target_sql": "SELECT count(*) FROM farm",
  "sql_id": "95d518dd02348c8dd8fe",
  "provenance": {
    "dataset": "Spider 1.0",
    "split": "train_spider",
    "source_index": 16,
    "queryspec_origin": "gold_sql_derived",
    "question_is_original": true,
    "sql_is_original": true
  }
}
```

### Record fields

| Field | Description |
|---|---|
| `id` | Stable sample identifier |
| `db_id` | Source database identifier |
| `domain_id` | Custom domain category |
| `original_question` | Original Spider question |
| `query_spec` | Structured logical request |
| `semantic_config_ref` | Relative path to the database semantic catalog |
| `schema_ref` | Relative path to the JSON schema |
| `schema_ddl_ref` | Relative path to the SQLite DDL |
| `target_sql` | Original reference SQL |
| `sql_id` | Query-group identifier |
| `provenance` | Source dataset, split, index, and transformation metadata |

### Conversation format

`train.json` and `valid.json` contain JSON arrays.

Each entry has the following structure:

```json
{
  "id": "spider_train_00016",
  "db_id": "farm",
  "conversations": [
    {
      "role": "user",
      "content": "<translation instruction>\n\nQuerySpec:\n<JSON>\n\nSemanticConfig:\n<JSON>\n\nSchema:\n<SQLite DDL>"
    },
    {
      "role": "assistant",
      "content": "SELECT count(*) FROM farm"
    }
  ]
}
```

The example above abbreviates the user content for readability. The released files contain the complete serialized input.

The translation instruction is included in the user content. The stored conversation contains one user message and one assistant message; the model's chat template is applied during preprocessing.

### SQL catalog

`unique_sql.jsonl` groups source records that share a query identity.

Each entry contains:

- `sql_id`
- `db_id`
- `sql`
- `normalized_sql`
- `sample_ids`

This supports query-level inspection, duplicate analysis, and tracing a SQL target back to its original question records.

## Construction Pipeline

The construction workflow is:

```text
Spider annotations
        ↓
Deterministic source selection
        ↓
Database schema extraction
        ↓
Database-level semantic catalog generation
        ↓
Reference SQL parsing
        ↓
Extended QuerySpec encoding
        ↓
QuerySpec-to-SQL round-trip verification
        ↓
Database-disjoint split
        ↓
Conversation construction
        ↓
Dataset validation and token analysis
```

### 1. Source selection

Samples are selected from Spider's `train_spider` annotations.

The release uses a deterministic, count-constrained subset. The source selection is preserved in `selection.json`.

### 2. Schema and catalog generation

Spider schema annotations supply table names, field names, types, primary keys, and foreign keys.

The construction scripts produce database schemas and reusable technical semantic catalogs.

### 3. QuerySpec conversion

Reference SQL is parsed into a structured representation.

The conversion preserves query structure and resolves aggregate operations through the semantic catalog.

### 4. Round-trip verification

The structured representation is decoded back into SQL and checked for normalized equivalence to the source query.

This verifies conversion consistency.

### 5. Prompt construction

Each prompt combines:

```text
Translation instruction
QuerySpec
Relevant semantic catalog projection
Relevant schema DDL
```

The relevant table selection is derived from tables referenced by the reference SQL. This provides controlled schema context for the SQL translation task.

### 6. Split and release

Samples are partitioned by database, converted to conversation records, and released with provenance and validation metadata.

## Splits and Deduplication

### Database-disjoint splits

| Split | Source records | Databases |
|---|---:|---:|
| Training | 4,413 | 100 |
| Internal validation | 602 | 12 |
| Total | 5,015 | 112 |

The release has:

- No shared databases between training and internal validation.
- No shared normalized SQL between those splits.
- No database overlap with Spider official dev.

`valid.json` is the internal validation split of this derived dataset. It is separate from Spider's official development split.

### Source records versus unique training pairs

The released conversation files preserve source-record multiplicity.

Consequently:

```text
len(train.json) + len(valid.json) = 5,015
```

This differs from the number of unique model-facing tasks:

```text
Unique serialized input–output pairs = 2,831
```

For experiments that should assign equal weight to each independent structured task, deduplicate the complete conversation pair within each split.

Do not deduplicate solely by natural-language question text: the original question is not the model-facing input in this task.

### SQL normalization

SQL identities are checked using:

- Exact SQL text.
- SQLGlot-normalized SQLite SQL.
- Database identity combined with SQL.

Normalization preserves literal values. Queries with different constants should remain different queries.

All three SQL-counting methods produce 2,831 distinct queries in this release. This agreement is a property of this dataset version, not a general assumption about SQL datasets.

## Domain Coverage

The release organizes 112 databases into 26 custom domains.

| Domain | Databases | Samples | Distinct SQL |
|---|---:|---:|---:|
| Education and campus management | 14 | 965 | 539 |
| Scientific research | 5 | 190 | 110 |
| Healthcare and medicine | 3 | 207 | 118 |
| Banking and investment | 4 | 177 | 98 |
| Insurance | 3 | 108 | 62 |
| Commerce and customer operations | 12 | 668 | 376 |
| Industrial assets and maintenance | 3 | 92 | 52 |
| Software and electronics | 3 | 48 | 27 |
| Aviation | 4 | 182 | 104 |
| Ground transport | 3 | 87 | 50 |
| Maritime operations | 2 | 63 | 37 |
| Hospitality and tourism | 3 | 204 | 114 |
| Agriculture, food, and dining | 3 | 104 | 57 |
| Energy distribution | 1 | 42 | 22 |
| Sports and competitions | 15 | 572 | 325 |
| Film and television | 4 | 172 | 98 |
| Music and performing arts | 5 | 328 | 183 |
| Arts, exhibitions, and publishing | 4 | 71 | 40 |
| Public administration | 1 | 34 | 19 |
| Politics and elections | 5 | 182 | 105 |
| Justice and public safety | 2 | 34 | 21 |
| Social networks and reviews | 3 | 75 | 43 |
| Personal events and ceremonies | 2 | 26 | 15 |
| Enterprise organization and HR | 3 | 170 | 94 |
| Document and records management | 4 | 181 | 103 |
| Weather and disasters | 1 | 33 | 19 |
| **Total** | **112** | **5,015** | **2,831** |

See [`domain_statistics.json`](domain_statistics.json) for machine-readable counts and [`domain_taxonomy.json`](domain_taxonomy.json) for category definitions.

## Quick Start

### Clone the repository

```bash
git clone https://github.com/shaoshiq7/D17Insight-Text2SQL-Dataset.git
cd D17Insight-Text2SQL-Dataset
```

### Load a sample and its context

The following example uses only Python's standard library:

```python
import json
from pathlib import Path

root = Path(".")

with (root / "samples.jsonl").open(encoding="utf-8") as stream:
    sample = json.loads(next(stream))

semantic_config = json.loads(
    (root / sample["semantic_config_ref"]).read_text(encoding="utf-8")
)

schema = json.loads(
    (root / sample["schema_ref"]).read_text(encoding="utf-8")
)

schema_ddl = (
    root / sample["schema_ddl_ref"]
).read_text(encoding="utf-8")

print("Sample:", sample["id"])
print("Database:", sample["db_id"])
print("Original question:", sample["original_question"])

print("\nQuerySpec:")
print(json.dumps(sample["query_spec"], ensure_ascii=False, indent=2))

print("\nSemantic configuration:")
print(json.dumps(semantic_config, ensure_ascii=False, indent=2))

print("\nSchema DDL:")
print(schema_ddl)

print("\nTarget SQL:")
print(sample["target_sql"])
```

The complete files loaded above provide inspection context. For training, use the released conversation prompt, which already contains the relevant compact projection.

### Load training conversations

```python
import json
from pathlib import Path

train = json.loads(Path("train.json").read_text(encoding="utf-8"))
valid = json.loads(Path("valid.json").read_text(encoding="utf-8"))

print("Training records:", len(train))
print("Validation records:", len(valid))

example = train[0]

print("\nUser input:")
print(example["conversations"][0]["content"])

print("\nAssistant target:")
print(example["conversations"][1]["content"])
```

### Create deduplicated conversation files

```python
import json
from pathlib import Path


def deduplicate(rows):
    seen = set()
    result = []

    for row in rows:
        key = json.dumps(
            {
                "db_id": row["db_id"],
                "conversations": row["conversations"],
            },
            ensure_ascii=False,
            sort_keys=True,
            separators=(",", ":"),
        )

        if key in seen:
            continue

        seen.add(key)
        result.append(row)

    return result


for split in ("train", "valid"):
    source = Path(f"{split}.json")
    rows = json.loads(source.read_text(encoding="utf-8"))
    unique_rows = deduplicate(rows)

    destination = Path(f"{split}_unique.json")
    destination.write_text(
        json.dumps(unique_rows, ensure_ascii=False, indent=2),
        encoding="utf-8",
    )

    print(f"{split}: {len(rows)} → {len(unique_rows)}")
```

This creates new files without changing the source-preserving release files.

### Install construction dependencies

```bash
python -m pip install -r requirements-build.txt
```

### Validate the dataset

Run from the repository root:

```bash
python scripts/validate_dataset.py --dataset . --raw raw
```

The validator writes its results to `validation_report.json`.

### Rebuild into a separate directory

```bash
python scripts/build_dataset.py --raw raw --selection selection.json --output rebuilt
```

Then validate the rebuilt release:

```bash
python scripts/validate_dataset.py --dataset rebuilt --raw raw
```

### Reproduce token-length analysis

```bash
python scripts/count_tokens.py --dataset . --tokenizer-dir tokenizer
```

The command writes `token_lengths.json`.

## Supervised Fine-Tuning

The conversation files support causal language model supervised fine-tuning, including PEFT-LoRA training with Qwen2.5-Instruct models.

### Training objective

```text
User:
    Translation instruction
    QuerySpec
    Semantic configuration
    Schema

Assistant:
    Target SQL
```

For assistant-only SFT:

- Apply the model's chat template consistently.
- Mask input and padding labels with `-100`.
- Compute loss on the assistant SQL and its appropriate ending tokens.
- Preserve complete target SQL.
- Use the same input contract during inference.

This dataset supervises SQL generation. Tool selection, multi-agent routing, and report writing belong to separate components.

### Sequence lengths

The bundled token analysis uses the Qwen2.5-1.5B-Instruct tokenizer and includes the complete conversation with assistant SQL and ending tokens.

| Split | Minimum | Median | P95 | Maximum |
|---|---:|---:|---:|---:|
| Training | 244 | 472 | 1,010 | 2,301 |
| Internal validation | 251 | 471.5 | 1,135 | 1,654 |

All 5,015 released conversations fit within a **4,096-token** sequence under this tokenizer and rendering configuration.

Recalculate lengths if you change the tokenizer, chat template, prompt content, or tool definitions.

### Related training implementation

The companion [D17Insight repository](https://github.com/shaoshiq7/D17Insight) contains the broader agent application and its fine-tuning utilities.

Dataset construction dependencies are listed in this repository. GPU training and inference require their own model-runtime dependencies.

## Validation and Evaluation

### Included dataset validation

The released validation report records a successful validation run with zero reported errors.

| Check | Result |
|---|---:|
| Source records checked | 5,015 |
| QuerySpec codec round trips | 5,015 |
| SQLite compilation checks | 5,015 |
| Distinct database–SQL compilation checks | 2,831 |
| Conversation prompts checked | 5,015 |
| Database DDL schemas created | 112 |
| Complete target SQL strings found in user inputs | 0 |
| Training–validation database overlap | 0 |
| Training–validation normalized SQL overlap | 0 |

Validation checks cover:

- Source-record identity.
- Sample and SQL counts.
- Database and split isolation.
- Semantic and schema references.
- QuerySpec encoding and decoding.
- Prompt consistency.
- SQL compilation against reconstructed empty SQLite schemas.

### Execution accuracy

Dataset consistency checks and model execution accuracy answer different questions.

Compilation checks establish that queries can be planned against the reconstructed schema. Execution accuracy requires running predicted and reference SQL on the original populated databases and comparing their results.

For model evaluation, record:

- Dataset and split.
- Evaluated sample count.
- Input construction protocol.
- Model and adapter versions.
- Decoding configuration.
- Database files.
- Evaluation implementation and revision.
- Treatment of invalid SQL, timeouts, and execution failures.

Useful upstream resources include:

- [Spider repository and evaluation code](https://github.com/taoyds/spider)
- [Test Suite SQL Evaluation](https://github.com/taoyds/test-suite-sql-eval)

### Evaluation protocol

This release supplies gold-derived QuerySpec structure and gold-referenced schema context. Scores under this input protocol measure the SQL translation component.

An end-to-end natural-language evaluation must instead begin with the original question and obtain its structured request and schema context through the system's own understanding and retrieval components.

Report those two evaluation settings separately.

## Integration with D17Insight

The dataset supports the SQL generation stage in the following application workflow:

```text
User question
      ↓
Business dataset retrieval
      ↓
Formal semantic configuration and schema lookup
      ↓
QuerySpec generation and validation
      ↓
SQL generation model
      ↓
Backend SQL validation
      ↓
Read-only database execution
      ↓
Statistical analysis
      ↓
Visualization and report
```

The upstream agent resolves the user's intent. The SQL model translates an approved request. The backend validates and executes the generated query.

The extended QuerySpec in this dataset is a logical representation of Spider queries. A production agent may use a narrower business QuerySpec, so integration should define an explicit mapping between the application request and the model-facing contract.

The dataset uses SQLite. Applications using PostgreSQL or another database should apply target-dialect adaptation and database-specific validation.

## Dataset Characteristics

### Traceable source records

Original question text, reference SQL, database identity, and source indices are retained so that transformed records can be traced back to their annotations.

### Explicit logical structure

QuerySpec provides a detailed logical request, allowing experiments to isolate SQL expression and generation from upstream natural-language understanding.

### Reusable database catalogs

Semantic configuration is maintained at the database level. Prompts use relevant projections from those catalogs rather than inventing unrelated definitions for each sample.

### Preserved source multiplicity

The source-preserving files retain multiple question records associated with the same structured task. The SQL catalog and deduplication workflow make that relationship explicit.

### Deterministic selection

The subset is selected using a fixed, count-constrained procedure. Domain frequencies and query patterns reflect that selection procedure rather than a random sample of Spider.

## License and Attribution

Repository code and documentation are provided under the [MIT License](LICENSE).

Spider-derived questions, SQL annotations, schemas, and bundled tokenizer assets retain their upstream attribution and applicable terms. The repository's software license does not replace upstream data or model licenses.

Source revisions and file hashes are documented in [`source_manifest.json`](source_manifest.json).

Please acknowledge both this repository and Spider when using the dataset in research or applications.

### Upstream resources

- [Spider official repository](https://github.com/taoyds/spider)
- [Spider paper](https://aclanthology.org/D18-1425/)
- [Spider dataset on Hugging Face](https://huggingface.co/datasets/xlangai/spider)
- [D17Insight application](https://github.com/shaoshiq7/D17Insight)

## Citation

To acknowledge this derived dataset:

```bibtex
@misc{d17insight_text2sql_dataset,
  author       = {Shaoshiqi},
  title        = {D17Insight Text2SQL Dataset},
  year         = {2026},
  howpublished = {\url{https://github.com/shaoshiq7/D17Insight-Text2SQL-Dataset}}
}
```

Please also cite the original Spider paper:

> Tao Yu et al. 2018. *Spider: A Large-Scale Human-Labeled Dataset for Complex and Cross-Domain Semantic Parsing and Text-to-SQL Task.* Proceedings of EMNLP 2018.

[Read the paper and obtain its official citation](https://aclanthology.org/D18-1425/).
