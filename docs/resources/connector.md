---
page_title: "supermetal_connector Resource"
description: "Manages a Supermetal CDC connector."
---

# supermetal_connector (Resource)

Manages a [Supermetal CDC connector](https://docs.supermetal.io/docs/main/). A connector
replicates data from exactly one source to exactly one target.

For source and target setup guides, see the
[Supermetal documentation](https://docs.supermetal.io/docs/main/).

## Example Usage

### PostgreSQL to DuckDB

```terraform
# Minimal quickstart. Snapshot all tables from PostgreSQL into DuckDB.

resource "supermetal_connector" "quickstart" {
  id   = "quickstart"
  name = "Quickstart example"

  source = {
    postgres = {
      host     = var.pg_host
      port     = 5432
      database = var.pg_database
      user     = var.pg_user
      password = var.pg_password
      ssl_mode = "Disable"

      replication_type = {
        snapshot = {}
      }
    }
  }

  sink = {
    duckdb = {
      target_database = "analytics"
      connection = {
        quack = { url = var.duckdb_url }
      }
    }
  }
}
```

### PostgreSQL to Snowflake

```terraform
# Snowflake sink with two authentication methods

variable "gcs_service_account_key" {
  type      = string
  sensitive = true
}

# Password authentication with buffered CDC and scheduled merges
resource "supermetal_connector" "snowflake_password" {
  id   = "to_snowflake_password"
  name = "Snowflake (password auth)"

  source = {
    postgres = {
      host     = var.pg_host
      port     = 5432
      database = var.pg_database
      user     = var.pg_user
      password = var.pg_password
      ssl_mode = "Disable"

      replication_type = { logical_replication = {} }
    }
  }

  sink = {
    snowflake = {
      account_identifier = var.snowflake_account  # e.g., "xy12345.us-east-1"
      user               = var.snowflake_user
      warehouse          = "COMPUTE_WH"
      target_database    = "ANALYTICS"
      target_schema      = "RAW"

      auth = {
        password = {
          password = var.snowflake_password
        }
      }

      merge_schedule = {
        peak_window = {
          starts_at = {
            expression = "0 8 * * 1-5"
            timezone   = "America/Los_Angeles"
          }
          ends_at = {
            expression = "0 18 * * 1-5"
            timezone   = "America/Los_Angeles"
          }
        }
        peak_flush_interval_ms     = 60000
        off_peak_flush_interval_ms = 21600000
      }
    }
  }

  buffer = {
    object_store = {
      url = "gs://supermetal-staging/snowflake"
      options = {
        service_account_key = {
          value = var.gcs_service_account_key
        }
      }
    }
  }
}

# Key pair authentication (recommended for production)
resource "supermetal_connector" "snowflake_keypair" {
  id   = "to_snowflake_keypair"
  name = "Snowflake (key pair auth)"

  source = {
    postgres = {
      host     = var.pg_host
      port     = 5432
      database = var.pg_database
      user     = var.pg_user
      password = var.pg_password
      ssl_mode = "Disable"

      replication_type = { snapshot = {} }
    }
  }

  sink = {
    snowflake = {
      account_identifier = var.snowflake_account
      user               = var.snowflake_user
      warehouse          = "COMPUTE_WH"
      target_database    = "ANALYTICS"
      target_schema      = "RAW"

      auth = {
        key_pair = {
          private_key_pem      = var.snowflake_private_key
          private_key_password = var.snowflake_key_password  # omit if unencrypted
        }
      }
    }
  }
}
```

### PostgreSQL to BigQuery via GCS

```terraform
# PostgreSQL to BigQuery in merge mode. BigQuery merge writes Parquet files to
# the GCS buffer before loading and merging them into destination tables.

variable "bigquery_service_account_key" {
  type      = string
  sensitive = true
}

variable "postgres_tables" {
  description = "PostgreSQL tables to replicate from the public schema"
  type        = set(string)
}

resource "supermetal_connector" "postgres_to_bigquery_via_gcs" {
  id   = "orders_to_bigquery"
  name = "PostgreSQL to BigQuery via GCS"

  source = {
    postgres = {
      host     = var.pg_host
      port     = 5432
      database = var.pg_database
      user     = var.pg_user
      password = var.pg_password
      ssl_mode = "Require"

      replication_type = {
        logical_replication = {}
      }

      catalog = {
        name           = var.pg_database
        default_action = "Exclude"
        schemas = {
          public = {
            tables = {
              for table_name in var.postgres_tables : table_name => {}
            }
          }
        }
      }
    }
  }

  sink = {
    big_query = {
      project_id               = "analytics-project"
      dataset                  = "raw"
      max_snapshot_concurrency = 4
      snapshot_load_mode       = "AtomicSwap"

      auth = {
        service_account_key = {
          key_json = var.bigquery_service_account_key
        }
      }

      write_mode = {
        merge = {}
      }
    }
  }

  buffer = {
    object_store = {
      url = "gs://supermetal-staging/orders"
      options = {
        service_account_key = {
          value = var.bigquery_service_account_key
        }
      }
    }
  }
}
```

### PostgreSQL to ClickHouse

```terraform
# Snapshot PostgreSQL into ClickHouse. Atomic swap loads each snapshot into a
# replacement table and swaps it into place after the load completes.

variable "clickhouse_url" {
  type = string
}

variable "clickhouse_user" {
  type = string
}

variable "clickhouse_password" {
  type      = string
  sensitive = true
}

resource "supermetal_connector" "postgres_to_clickhouse" {
  id   = "orders_to_clickhouse"
  name = "PostgreSQL to ClickHouse"

  source = {
    postgres = {
      host     = var.pg_host
      port     = 5432
      database = var.pg_database
      user     = var.pg_user
      password = var.pg_password
      ssl_mode = "Require"

      replication_type = {
        snapshot = {}
      }
    }
  }

  sink = {
    clickhouse = {
      http_url           = var.clickhouse_url
      user               = var.clickhouse_user
      password           = var.clickhouse_password
      target_database    = "analytics"
      snapshot_load_mode = "StagedRename"
    }
  }
}
```

### DB2 to DuckDB

```terraform
# DB2 source with a DuckDB destination.

variable "db2_password" {
  type      = string
  sensitive = true
}

resource "supermetal_connector" "db2_to_duckdb" {
  id   = "db2_to_duckdb"
  name = "DB2 to DuckDB"

  source = {
    db2 = {
      host     = "db2.internal"
      port     = 50000
      database = "PRODUCTION"
      user     = "db2inst1"
      password = var.db2_password

      replication_type = {
        snapshot = {}
      }
    }
  }

  sink = {
    duckdb = {
      target_database = "main"
      connection = {
        quack = {
          url = var.duckdb_url
        }
      }
    }
  }
}
```

### Production setup

```terraform
# Production setup with logical replication, SSL, table selection,
# and lifecycle protection against accidental deletion.

resource "supermetal_connector" "production" {
  id   = "orders_cdc"
  name = "Orders CDC pipeline"

  source = {
    postgres = {
      host          = "postgres.internal"
      port          = 5432
      database      = "production"
      user          = "replicator"
      password      = var.pg_password
      ssl_mode      = "VerifyFull"
      ssl_root_cert = var.pg_ssl_root_cert  # PEM encoded CA certificate

      replication_type = {
        logical_replication = {
          publication_name = "supermetal_orders"
        }
      }

      catalog = {
        name           = "production"
        default_action = "Exclude"
        schemas = {
          public = {
            tables = {
              orders      = {}
              order_items = {}
              customers   = {}
            }
          }
        }
      }
    }
  }

  sink = {
    snowflake = {
      account_identifier = var.snowflake_account
      user               = var.snowflake_user
      warehouse          = "COMPUTE_WH"
      target_database    = "ANALYTICS"
      target_schema      = "RAW"

      auth = {
        key_pair = {
          private_key_pem      = var.snowflake_private_key
          private_key_password = var.snowflake_key_password
        }
      }
    }
  }

  lifecycle {
    prevent_destroy = true
  }
}
```

### SSH tunnel

```terraform
# SSH tunnel for databases behind a bastion host.
# The database host and port are as seen from the bastion, not your network.

resource "supermetal_connector" "tunneled" {
  id   = "tunneled_connector"
  name = "Database via SSH tunnel"

  source = {
    postgres = {
      # Host as seen from the bastion (private IP or localhost)
      host     = "10.0.1.50"
      port     = 5432
      database = "app"
      user     = "replicator"
      password = var.pg_password
      ssl_mode = "Disable"

      tunnel = {
        ssh = {
          bastion_host = "bastion.example.com"
          bastion_port = 22
          user         = "tunnel"
          auth = {
            bring_your_own_key = {
              private_key = var.ssh_private_key
            }
          }
        }
      }

      replication_type = { snapshot = {} }
    }
  }

  sink = {
    duckdb = {
      target_database = "warehouse"
      connection      = { quack = { url = var.duckdb_url } }
    }
  }
}

# To generate a key pair for the tunnel, use tls_private_key
# and pass private_key_openssh to the bring_your_own_key block.
#
#   resource "tls_private_key" "tunnel" {
#     algorithm = "ED25519"
#   }
#
#   output "tunnel_public_key" {
#     value       = tls_private_key.tunnel.public_key_openssh
#     description = "Add to ~/.ssh/authorized_keys on the bastion"
#   }
```

### Table selection

```terraform
# Table selection patterns
#
# The catalog block controls which tables are replicated.
# default_action sets the baseline, then schemas and tables override.

# Pattern 1. Replicate everything except specific tables
resource "supermetal_connector" "include_by_default" {
  id   = "include_by_default"
  name = "Include by default"

  source = {
    postgres = {
      host     = var.pg_host
      port     = 5432
      database = var.pg_database
      user     = var.pg_user
      password = var.pg_password
      ssl_mode = "Disable"

      replication_type = { snapshot = {} }

      catalog = {
        name           = "mydb"
        default_action = "Include"
        schemas = {
          public = {
            tables = {
              audit_log    = { action = "Exclude" }
              debug_events = { action = "Exclude" }
            }
          }
        }
      }
    }
  }

  sink = {
    duckdb = {
      target_database = "warehouse"
      connection      = { quack = { url = var.duckdb_url } }
    }
  }
}

# Pattern 2. Replicate only specific tables.
# Set schema and default to Exclude, then Include individual tables.
resource "supermetal_connector" "exclude_by_default" {
  id   = "exclude_by_default"
  name = "Exclude by default"

  source = {
    postgres = {
      host     = var.pg_host
      port     = 5432
      database = var.pg_database
      user     = var.pg_user
      password = var.pg_password
      ssl_mode = "Disable"

      replication_type = { snapshot = {} }

      catalog = {
        name           = "mydb"
        default_action = "Exclude"
        schemas = {
          public = {
            action = "Exclude"
            tables = {
              orders      = { action = "Include" }
              order_items = { action = "Include" }
              customers   = { action = "Include" }
            }
          }
        }
      }
    }
  }

  sink = {
    duckdb = {
      target_database = "warehouse"
      connection      = { quack = { url = var.duckdb_url } }
    }
  }
}

# Pattern 3. Replicate entire schemas
resource "supermetal_connector" "full_schema" {
  id   = "full_schema"
  name = "Full schema"

  source = {
    postgres = {
      host     = var.pg_host
      port     = 5432
      database = var.pg_database
      user     = var.pg_user
      password = var.pg_password
      ssl_mode = "Disable"

      replication_type = { snapshot = {} }

      catalog = {
        name           = "mydb"
        default_action = "Exclude"
        schemas = {
          analytics = { action = "Include", tables = {} }
          reporting = { action = "Include", tables = {} }
        }
      }
    }
  }

  sink = {
    duckdb = {
      target_database = "warehouse"
      connection      = { quack = { url = var.duckdb_url } }
    }
  }
}
```

### Disabled connector

```terraform
# Deploy a connector without starting it.
# Useful for pre-staging config that will be enabled later.

resource "supermetal_connector" "staged" {
  id       = "staged_connector"
  name     = "Staged pipeline"
  disabled = true

  source = {
    postgres = {
      host     = var.pg_host
      port     = 5432
      database = var.pg_database
      user     = var.pg_user
      password = var.pg_password
      ssl_mode = "Disable"

      replication_type = { snapshot = {} }
    }
  }

  sink = {
    duckdb = {
      target_database = "warehouse"
      connection      = { quack = { url = var.duckdb_url } }
    }
  }
}

# terraform apply                       creates the connector but does not start it
# set disabled = false, terraform apply  enables the connector
```

### Shared connection

```terraform
# Two connectors from the same database with different table selections
#
# Define shared connection fields once in locals. Each connector
# adds its own publication and catalog.

locals {
  pg = {
    host     = var.pg_host
    port     = 5432
    database = var.pg_database
    user     = var.pg_user
    password = var.pg_password
    ssl_mode = "Require"
  }
}

# Orders tables
resource "supermetal_connector" "orders" {
  id   = "orders_pipeline"
  name = "Orders"

  source = {
    postgres = {
      host     = local.pg.host
      port     = local.pg.port
      database = local.pg.database
      user     = local.pg.user
      password = local.pg.password
      ssl_mode = local.pg.ssl_mode

      replication_type = {
        logical_replication = { publication_name = "sm_orders" }
      }

      catalog = {
        name           = local.pg.database
        default_action = "Exclude"
        schemas = {
          public = {
            tables = {
              orders      = {}
              order_items = {}
            }
          }
        }
      }
    }
  }

  sink = {
    duckdb = {
      target_database = "warehouse"
      connection      = { quack = { url = var.duckdb_url } }
    }
  }
}

# Customer tables (same source, different publication and catalog)
resource "supermetal_connector" "customers" {
  id   = "customers_pipeline"
  name = "Customers"

  source = {
    postgres = {
      host     = local.pg.host
      port     = local.pg.port
      database = local.pg.database
      user     = local.pg.user
      password = local.pg.password
      ssl_mode = local.pg.ssl_mode

      replication_type = {
        logical_replication = { publication_name = "sm_customers" }
      }

      catalog = {
        name           = local.pg.database
        default_action = "Exclude"
        schemas = {
          public = {
            tables = {
              customers = {}
              addresses = {}
            }
          }
        }
      }
    }
  }

  sink = {
    duckdb = {
      target_database = "warehouse"
      connection      = { quack = { url = var.duckdb_url } }
    }
  }
}
```

<!-- schema generated by tfplugindocs -->
## Schema

### Required

- `id` (String) Unique identifier for this connector. Used in the API path and for import. New identifiers must contain only lowercase letters, numbers, and underscores (max 30 characters). Existing identifiers that do not match this format may remain unchanged for in-place updates; replacement requires a valid new identifier.
- `sink` (Attributes) Sink configuration. Exactly one sink type must be specified. (see [below for nested schema](#nestedatt--sink))
- `source` (Attributes) Source configuration. Exactly one source type must be specified. (see [below for nested schema](#nestedatt--source))

### Optional

- `buffer` (Attributes) (see [below for nested schema](#nestedatt--buffer))
- `disabled` (Boolean) Whether this connector is disabled.
- `identifier_naming` (Attributes) (see [below for nested schema](#nestedatt--identifier_naming))
- `limits` (Attributes) (see [below for nested schema](#nestedatt--limits))
- `name` (String) Display name for the connector.
- `schedule` (Attributes) (see [below for nested schema](#nestedatt--schedule))

<a id="nestedatt--sink"></a>
### Nested Schema for `sink`

Optional:

- `big_query` (Attributes) BigQuery destination (see [below for nested schema](#nestedatt--sink--big_query))
- `clickhouse` (Attributes) Configuration for a ClickHouse data sink (see [below for nested schema](#nestedatt--sink--clickhouse))
- `databricks` (Attributes) Databricks destination (see [below for nested schema](#nestedatt--sink--databricks))
- `doris` (Attributes) Apache Doris sink configuration (see [below for nested schema](#nestedatt--sink--doris))
- `duckdb` (Attributes) DuckDB sink (see [below for nested schema](#nestedatt--sink--duckdb))
- `file_sink` (Attributes) Writes snapshot and CDC rows as files in object storage like S3/ABS/GCS etc. (see [below for nested schema](#nestedatt--sink--file_sink))
- `iceberg` (Attributes) Iceberg destination (see [below for nested schema](#nestedatt--sink--iceberg))
- `kafka` (Attributes) Kafka destination (see [below for nested schema](#nestedatt--sink--kafka))
- `motherduck` (Attributes) DuckDB sink (see [below for nested schema](#nestedatt--sink--motherduck))
- `mysql` (Attributes) MySQL replication target (see [below for nested schema](#nestedatt--sink--mysql))
- `postgres` (Attributes) PostgreSQL destination (see [below for nested schema](#nestedatt--sink--postgres))
- `redshift` (Attributes) Amazon Redshift destination (see [below for nested schema](#nestedatt--sink--redshift))
- `snowflake` (Attributes) Snowflake destination (see [below for nested schema](#nestedatt--sink--snowflake))
- `webhook` (Attributes) Webhook destination (see [below for nested schema](#nestedatt--sink--webhook))

<a id="nestedatt--sink--big_query"></a>
### Nested Schema for `sink.big_query`

Required:

- `auth` (Attributes) Authentication method and its credentials (see [below for nested schema](#nestedatt--sink--big_query--auth))
- `dataset` (String) Target dataset. The `<dataset>` part of `<project>.<dataset>.<table>`.
- `project_id` (String) GCP project identifier containing the target dataset, for example "my-project-123"
- `write_mode` (Attributes) How the target writes data into BigQuery (see [below for nested schema](#nestedatt--sink--big_query--write_mode))

Optional:

- `disable_schema_prefix` (Boolean) Do not prefix target table names with the source schema. By default, a source table `public.users` lands as `public_users`; with this enabled it lands as `users`. Only safe when source table names are unique across schemas.
- `execution_project_id` (String) Project that runs BigQuery jobs. Defaults to the target project
- `history_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--big_query--history_mode))
- `max_snapshot_concurrency` (Number) Maximum concurrent writes to BigQuery (0 = no limit). Lower this if BigQuery reports rate limits.
- `merge_schedule` (Attributes) (see [below for nested schema](#nestedatt--sink--big_query--merge_schedule))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--big_query--migration_strategy))
- `query_priority` (String) Priority for BigQuery query jobs such as DDL, MERGE, and scripts. Load jobs are unaffected.
- `reservation` (String) Reservation that runs query jobs, for example "projects/admin-project/locations/US/reservations/prod". Defaults to the execution project's reservation assignment
- `snapshot_load_mode` (String) How initial snapshot rows are loaded into BigQuery tables

<a id="nestedatt--sink--big_query--auth"></a>
### Nested Schema for `sink.big_query.auth`

Optional:

- `application_default_credentials` (Attributes) Google Cloud identity of the workload, such as GKE Workload Identity, an attached service account, or a GOOGLE_APPLICATION_CREDENTIALS file (see [below for nested schema](#nestedatt--sink--big_query--auth--application_default_credentials))
- `service_account_key` (Attributes) Service account JSON key (see [below for nested schema](#nestedatt--sink--big_query--auth--service_account_key))

<a id="nestedatt--sink--big_query--auth--application_default_credentials"></a>
### Nested Schema for `sink.big_query.auth.application_default_credentials`


<a id="nestedatt--sink--big_query--auth--service_account_key"></a>
### Nested Schema for `sink.big_query.auth.service_account_key`

Required:

- `key_json` (String, Sensitive) Service account JSON key contents (the full JSON document inline)



<a id="nestedatt--sink--big_query--write_mode"></a>
### Nested Schema for `sink.big_query.write_mode`

Optional:

- `merge` (Attributes) Load Parquet into a staging table, then MERGE into the target (see [below for nested schema](#nestedatt--sink--big_query--write_mode--merge))

<a id="nestedatt--sink--big_query--write_mode--merge"></a>
### Nested Schema for `sink.big_query.write_mode.merge`

Optional:

- `use_transactions` (Boolean) Wrap DML across multiple tables in a BigQuery script transaction for atomicity



<a id="nestedatt--sink--big_query--history_mode"></a>
### Nested Schema for `sink.big_query.history_mode`

Optional:

- `append` (Attributes) Write events to a parallel table (see [below for nested schema](#nestedatt--sink--big_query--history_mode--append))

<a id="nestedatt--sink--big_query--history_mode--append"></a>
### Nested Schema for `sink.big_query.history_mode.append`

Optional:

- `suffix` (String) Suffix appended to the source table name to form the history table name, for example `_history` produces `orders_history`
- `table_selection` (String)



<a id="nestedatt--sink--big_query--merge_schedule"></a>
### Nested Schema for `sink.big_query.merge_schedule`

Optional:

- `off_peak_flush_interval_ms` (Number) Merge interval outside the peak window, in milliseconds
- `peak_flush_interval_ms` (Number) Merge interval during the peak window, in milliseconds
- `peak_window` (Attributes) (see [below for nested schema](#nestedatt--sink--big_query--merge_schedule--peak_window))

<a id="nestedatt--sink--big_query--merge_schedule--peak_window"></a>
### Nested Schema for `sink.big_query.merge_schedule.peak_window`

Required:

- `ends_at` (Attributes) Schedule that ends the peak window (see [below for nested schema](#nestedatt--sink--big_query--merge_schedule--peak_window--ends_at))
- `starts_at` (Attributes) Schedule that starts the peak window (see [below for nested schema](#nestedatt--sink--big_query--merge_schedule--peak_window--starts_at))

<a id="nestedatt--sink--big_query--merge_schedule--peak_window--ends_at"></a>
### Nested Schema for `sink.big_query.merge_schedule.peak_window.ends_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--sink--big_query--merge_schedule--peak_window--starts_at"></a>
### Nested Schema for `sink.big_query.merge_schedule.peak_window.starts_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.




<a id="nestedatt--sink--big_query--migration_strategy"></a>
### Nested Schema for `sink.big_query.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)



<a id="nestedatt--sink--clickhouse"></a>
### Nested Schema for `sink.clickhouse`

Required:

- `http_url` (String) HTTP(S) URL of the ClickHouse server ("http://localhost:8123" or "https://<instance_id>.<region>.aws.clickhouse.cloud:8443")
- `target_database` (String) Name of the database in ClickHouse where data will be written

Optional:

- `async_inserts` (Boolean) Enable asynchronous inserts for higher throughput
- `cluster` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--cluster))
- `compression` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--compression))
- `disable_schema_prefix` (Boolean) Do not prefix target table names with the source schema. By default, a source table `public.users` lands as `public_users`; with this enabled it lands as `users`. Only safe when source table names are unique across schemas.
- `engine` (String) ClickHouse table engine
- `history_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--history_mode))
- `insert_deduplication` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--insert_deduplication))
- `max_snapshot_concurrency` (Number) Max concurrent ClickHouse loads (0 = no limit). Lower this if ClickHouse runs out of memory.
- `merge_schedule` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--merge_schedule))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--migration_strategy))
- `non_nullable_columns` (Boolean) Create all columns as non-Nullable. NULLs from the source land as type defaults (0, '', epoch). Customize via `ALTER TABLE ... MODIFY COLUMN ... DEFAULT ...`.
- `password` (String, Sensitive) Password for ClickHouse authentication
- `preserve_source_nullability` (Boolean) Preserve NOT NULL constraints from source schema.
Default off, all non-PK columns are nullable to handle CDC edge cases with large object types.
- `snapshot_load_mode` (String) How snapshot rows are loaded into existing ClickHouse tables
- `ssl_client_cert_pem` (String, Sensitive) Client's SSL certificate content in PEM format, if client certificate authentication is required
- `ssl_client_key_pem` (String, Sensitive) Client's SSL private key content in PEM format (if separate from certificate)
- `ssl_root_cert` (String, Sensitive) SSL root certificate content to verify the server's certificate
- `ssl_verify` (Boolean) Verify the server's SSL certificate when using an HTTPS connection
- `table_name_modifier` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--table_name_modifier))
- `timestamp_timezone` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--timestamp_timezone))
- `ttl_days` (Number) Data retention in days based on sync time (0 = retain indefinitely)
- `user` (String) Username for ClickHouse authentication

<a id="nestedatt--sink--clickhouse--cluster"></a>
### Nested Schema for `sink.clickhouse.cluster`

Required:

- `name` (String) Cluster name from the server's remote_servers configuration

Optional:

- `create_distributed_table` (Boolean) Create and manage a Distributed table under the target name. Disable to write directly to the replicated table on the connected shard
- `disable_local_table_suffix` (Boolean) Name the replicated tables exactly as the targets, without a suffix. Applies only when the Distributed table is disabled
- `local_table_suffix` (String) Suffix for the replicated tables on each shard. Defaults to _local when omitted or empty


<a id="nestedatt--sink--clickhouse--compression"></a>
### Nested Schema for `sink.clickhouse.compression`

Optional:

- `overrides` (Attributes List) Codec overrides by type family, applied even with the server default policy (see [below for nested schema](#nestedatt--sink--clickhouse--compression--overrides))
- `policy` (String)

<a id="nestedatt--sink--clickhouse--compression--overrides"></a>
### Nested Schema for `sink.clickhouse.compression.overrides`

Required:

- `codec` (String) Codec list such as "DoubleDelta, ZSTD(1)". Use "Default" for the server default

Optional:

- `type_family` (String)



<a id="nestedatt--sink--clickhouse--history_mode"></a>
### Nested Schema for `sink.clickhouse.history_mode`

Optional:

- `append` (Attributes) Write events to a parallel table (see [below for nested schema](#nestedatt--sink--clickhouse--history_mode--append))

<a id="nestedatt--sink--clickhouse--history_mode--append"></a>
### Nested Schema for `sink.clickhouse.history_mode.append`

Optional:

- `suffix` (String) Suffix appended to the source table name to form the history table name, for example `_history` produces `orders_history`
- `table_selection` (String)



<a id="nestedatt--sink--clickhouse--insert_deduplication"></a>
### Nested Schema for `sink.clickhouse.insert_deduplication`

Optional:

- `content_hash` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--insert_deduplication--content_hash))

<a id="nestedatt--sink--clickhouse--insert_deduplication--content_hash"></a>
### Nested Schema for `sink.clickhouse.insert_deduplication.content_hash`



<a id="nestedatt--sink--clickhouse--merge_schedule"></a>
### Nested Schema for `sink.clickhouse.merge_schedule`

Optional:

- `off_peak_flush_interval_ms` (Number) Merge interval outside the peak window, in milliseconds
- `peak_flush_interval_ms` (Number) Merge interval during the peak window, in milliseconds
- `peak_window` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--merge_schedule--peak_window))

<a id="nestedatt--sink--clickhouse--merge_schedule--peak_window"></a>
### Nested Schema for `sink.clickhouse.merge_schedule.peak_window`

Required:

- `ends_at` (Attributes) Schedule that ends the peak window (see [below for nested schema](#nestedatt--sink--clickhouse--merge_schedule--peak_window--ends_at))
- `starts_at` (Attributes) Schedule that starts the peak window (see [below for nested schema](#nestedatt--sink--clickhouse--merge_schedule--peak_window--starts_at))

<a id="nestedatt--sink--clickhouse--merge_schedule--peak_window--ends_at"></a>
### Nested Schema for `sink.clickhouse.merge_schedule.peak_window.ends_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--sink--clickhouse--merge_schedule--peak_window--starts_at"></a>
### Nested Schema for `sink.clickhouse.merge_schedule.peak_window.starts_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.




<a id="nestedatt--sink--clickhouse--migration_strategy"></a>
### Nested Schema for `sink.clickhouse.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--sink--clickhouse--table_name_modifier"></a>
### Nested Schema for `sink.clickhouse.table_name_modifier`

Optional:

- `prefix` (Attributes) Custom prefix prepended to table name (e.g. "raw_") (see [below for nested schema](#nestedatt--sink--clickhouse--table_name_modifier--prefix))
- `suffix` (Attributes) Custom suffix appended to table name (e.g. "_log") (see [below for nested schema](#nestedatt--sink--clickhouse--table_name_modifier--suffix))

<a id="nestedatt--sink--clickhouse--table_name_modifier--prefix"></a>
### Nested Schema for `sink.clickhouse.table_name_modifier.prefix`

Required:

- `value` (String)


<a id="nestedatt--sink--clickhouse--table_name_modifier--suffix"></a>
### Nested Schema for `sink.clickhouse.table_name_modifier.suffix`

Required:

- `value` (String)



<a id="nestedatt--sink--clickhouse--timestamp_timezone"></a>
### Nested Schema for `sink.clickhouse.timestamp_timezone`

Optional:

- `named_timezone` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--timestamp_timezone--named_timezone))
- `server_timezone` (Attributes) (see [below for nested schema](#nestedatt--sink--clickhouse--timestamp_timezone--server_timezone))

<a id="nestedatt--sink--clickhouse--timestamp_timezone--named_timezone"></a>
### Nested Schema for `sink.clickhouse.timestamp_timezone.named_timezone`

Required:

- `timezone` (String) IANA timezone name, for example America/Los_Angeles


<a id="nestedatt--sink--clickhouse--timestamp_timezone--server_timezone"></a>
### Nested Schema for `sink.clickhouse.timestamp_timezone.server_timezone`




<a id="nestedatt--sink--databricks"></a>
### Nested Schema for `sink.databricks`

Required:

- `auth` (Attributes) Authentication method and its credentials for Databricks (see [below for nested schema](#nestedatt--sink--databricks--auth))
- `target_catalog` (String) Target catalog name in Databricks Unity Catalog
- `volume` (String) Path to a Unity Catalog managed volume for staging data ("/Volumes/mycatalog/myschema/my_volume")
- `warehouse` (String) Databricks SQL Warehouse ID to use for SQL execution ("0123456789abcdef")

Optional:

- `history_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--databricks--history_mode))
- `merge_schedule` (Attributes) (see [below for nested schema](#nestedatt--sink--databricks--merge_schedule))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--databricks--migration_strategy))
- `storage_credential` (String) Name of the Databricks storage credential for direct access to the object store buffer
- `table_features` (Attributes) (see [below for nested schema](#nestedatt--sink--databricks--table_features))
- `target_schema` (String) Target schema name within the specified target catalog

<a id="nestedatt--sink--databricks--auth"></a>
### Nested Schema for `sink.databricks.auth`

Optional:

- `cli` (Attributes) Databricks CLI authentication (see [below for nested schema](#nestedatt--sink--databricks--auth--cli))
- `m2m` (Attributes) OAuth M2M Service Principal authentication (see [below for nested schema](#nestedatt--sink--databricks--auth--m2m))
- `pat` (Attributes) Personal Access Token (PAT) authentication (see [below for nested schema](#nestedatt--sink--databricks--auth--pat))

<a id="nestedatt--sink--databricks--auth--cli"></a>
### Nested Schema for `sink.databricks.auth.cli`


<a id="nestedatt--sink--databricks--auth--m2m"></a>
### Nested Schema for `sink.databricks.auth.m2m`

Required:

- `client_id` (String) Client ID of the Service Principal
- `client_secret` (String, Sensitive) Client Secret of the Service Principal
- `workspace_host` (String) Databricks workspace hostname ("your-workspace.cloud.databricks.com")


<a id="nestedatt--sink--databricks--auth--pat"></a>
### Nested Schema for `sink.databricks.auth.pat`

Required:

- `personal_access_token` (String, Sensitive) Databricks Personal Access Token value ("dapi...")
- `workspace_host` (String) Databricks workspace hostname ("your-workspace.cloud.databricks.com")



<a id="nestedatt--sink--databricks--history_mode"></a>
### Nested Schema for `sink.databricks.history_mode`

Optional:

- `append` (Attributes) Write events to a parallel table (see [below for nested schema](#nestedatt--sink--databricks--history_mode--append))

<a id="nestedatt--sink--databricks--history_mode--append"></a>
### Nested Schema for `sink.databricks.history_mode.append`

Optional:

- `suffix` (String) Suffix appended to the source table name to form the history table name, for example `_history` produces `orders_history`
- `table_selection` (String)



<a id="nestedatt--sink--databricks--merge_schedule"></a>
### Nested Schema for `sink.databricks.merge_schedule`

Optional:

- `off_peak_flush_interval_ms` (Number) Merge interval outside the peak window, in milliseconds
- `peak_flush_interval_ms` (Number) Merge interval during the peak window, in milliseconds
- `peak_window` (Attributes) (see [below for nested schema](#nestedatt--sink--databricks--merge_schedule--peak_window))

<a id="nestedatt--sink--databricks--merge_schedule--peak_window"></a>
### Nested Schema for `sink.databricks.merge_schedule.peak_window`

Required:

- `ends_at` (Attributes) Schedule that ends the peak window (see [below for nested schema](#nestedatt--sink--databricks--merge_schedule--peak_window--ends_at))
- `starts_at` (Attributes) Schedule that starts the peak window (see [below for nested schema](#nestedatt--sink--databricks--merge_schedule--peak_window--starts_at))

<a id="nestedatt--sink--databricks--merge_schedule--peak_window--ends_at"></a>
### Nested Schema for `sink.databricks.merge_schedule.peak_window.ends_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--sink--databricks--merge_schedule--peak_window--starts_at"></a>
### Nested Schema for `sink.databricks.merge_schedule.peak_window.starts_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.




<a id="nestedatt--sink--databricks--migration_strategy"></a>
### Nested Schema for `sink.databricks.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--sink--databricks--table_features"></a>
### Nested Schema for `sink.databricks.table_features`

Optional:

- `deletion_vectors` (Boolean) Enable deletion vectors. Note that Databricks deletion vectors are not compatible with Delta UniForm.
- `delta_uniform` (Boolean) Enables Delta UniForm support. This also enables column mapping and upgrades the minimum Databricks protocol to reader version 2 or writer version 5. See https://docs.delta.io/latest/delta-column-mapping.html
- `type_widening` (Boolean) Enable Delta Type Widening, which promotes columns to larger integral types



<a id="nestedatt--sink--doris"></a>
### Nested Schema for `sink.doris`

Required:

- `fe_http_url` (String) Frontend HTTP or HTTPS URL such as http://fe.doris:8030.
- `target_database` (String) Target database name. Created if it doesn't exist.
- `user` (String) Username. Needs CREATE, ALTER, SELECT, INSERT, DELETE, and LOAD on the target database.

Optional:

- `binary_handling_mode` (String) Encoding for binary columns stored as Apache Doris STRING
- `disable_schema_prefix` (Boolean) Do not prefix target table names with the source schema. By default, a source table `public.users` lands as `public_users`; with this enabled it lands as `users`. Only safe when source table names are unique across schemas.
- `fe_mysql_pool_max` (Number) Max MySQL connections per connector for SQL and metadata. 0 uses the default of 32.
- `fe_mysql_port` (Number) MySQL wire protocol port for SQL and metadata. Default 9030 matches Apache Doris and all Apache Doris tiers.
- `history_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--doris--history_mode))
- `max_snapshot_concurrency` (Number) Max concurrent writes per connector. 0 leaves writes unbounded. Lower to 2 or 4 if Apache Doris backends hit memory pressure during large snapshots.
- `merge_schedule` (Attributes) (see [below for nested schema](#nestedatt--sink--doris--merge_schedule))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--doris--migration_strategy))
- `password` (String, Sensitive) Apache Doris password. Leave blank if the cluster has no authentication.
- `preserve_source_nullability` (Boolean) Carry NOT NULL from source schema. When off, only key columns are NOT NULL and the rest stay nullable to tolerate CDC edge cases.
- `ssl_client_cert_pem` (String, Sensitive) Client SSL certificate (PEM). Required for mTLS.
- `ssl_client_key_pem` (String, Sensitive) Client SSL private key (PEM).
- `ssl_root_cert` (String, Sensitive) Root CA certificate (PEM). Required when the server uses a private CA.
- `ssl_verify` (Boolean) Verify the server's TLS certificate on HTTPS endpoints.
- `table_model` (String) Apache Doris table model (Unique Key, Duplicate Key, or Auto).
- `table_name_modifier` (Attributes) (see [below for nested schema](#nestedatt--sink--doris--table_name_modifier))

<a id="nestedatt--sink--doris--history_mode"></a>
### Nested Schema for `sink.doris.history_mode`

Optional:

- `append` (Attributes) Write events to a parallel table (see [below for nested schema](#nestedatt--sink--doris--history_mode--append))

<a id="nestedatt--sink--doris--history_mode--append"></a>
### Nested Schema for `sink.doris.history_mode.append`

Optional:

- `suffix` (String) Suffix appended to the source table name to form the history table name, for example `_history` produces `orders_history`
- `table_selection` (String)



<a id="nestedatt--sink--doris--merge_schedule"></a>
### Nested Schema for `sink.doris.merge_schedule`

Optional:

- `off_peak_flush_interval_ms` (Number) Merge interval outside the peak window, in milliseconds
- `peak_flush_interval_ms` (Number) Merge interval during the peak window, in milliseconds
- `peak_window` (Attributes) (see [below for nested schema](#nestedatt--sink--doris--merge_schedule--peak_window))

<a id="nestedatt--sink--doris--merge_schedule--peak_window"></a>
### Nested Schema for `sink.doris.merge_schedule.peak_window`

Required:

- `ends_at` (Attributes) Schedule that ends the peak window (see [below for nested schema](#nestedatt--sink--doris--merge_schedule--peak_window--ends_at))
- `starts_at` (Attributes) Schedule that starts the peak window (see [below for nested schema](#nestedatt--sink--doris--merge_schedule--peak_window--starts_at))

<a id="nestedatt--sink--doris--merge_schedule--peak_window--ends_at"></a>
### Nested Schema for `sink.doris.merge_schedule.peak_window.ends_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--sink--doris--merge_schedule--peak_window--starts_at"></a>
### Nested Schema for `sink.doris.merge_schedule.peak_window.starts_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.




<a id="nestedatt--sink--doris--migration_strategy"></a>
### Nested Schema for `sink.doris.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--sink--doris--table_name_modifier"></a>
### Nested Schema for `sink.doris.table_name_modifier`

Optional:

- `prefix` (Attributes) Prefix added before the table name, for example "raw_". (see [below for nested schema](#nestedatt--sink--doris--table_name_modifier--prefix))
- `suffix` (Attributes) Suffix added after the table name, for example "_log". (see [below for nested schema](#nestedatt--sink--doris--table_name_modifier--suffix))

<a id="nestedatt--sink--doris--table_name_modifier--prefix"></a>
### Nested Schema for `sink.doris.table_name_modifier.prefix`

Required:

- `value` (String)


<a id="nestedatt--sink--doris--table_name_modifier--suffix"></a>
### Nested Schema for `sink.doris.table_name_modifier.suffix`

Required:

- `value` (String)




<a id="nestedatt--sink--duckdb"></a>
### Nested Schema for `sink.duckdb`

Required:

- `connection` (Attributes) Connection to the target DuckDB instance (see [below for nested schema](#nestedatt--sink--duckdb--connection))
- `target_database` (String) Database to write into

Optional:

- `enable_primary_keys` (Boolean) Create primary key constraints on target tables
- `history_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--duckdb--history_mode))
- `max_snapshot_concurrency` (Number) Maximum number of tables to snapshot in parallel. 0 means no limit.
- `merge_schedule` (Attributes) (see [below for nested schema](#nestedatt--sink--duckdb--merge_schedule))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--duckdb--migration_strategy))
- `preserve_source_nullability` (Boolean) Preserve NOT NULL constraints from the source schema
- `target_schema` (String) Override the target schema for all tables. When unset, each table keeps its source schema.
- `use_transactions` (Boolean) Wrap CDC batches in a multi table transaction

<a id="nestedatt--sink--duckdb--connection"></a>
### Nested Schema for `sink.duckdb.connection`

Optional:

- `pg` (Attributes) MotherDuck Postgres endpoint (https://motherduck.com/docs/sql-reference/postgres-endpoint/) (see [below for nested schema](#nestedatt--sink--duckdb--connection--pg))
- `quack` (Attributes) Quack binary protocol over HTTP (https://duckdb.org/quack/) (see [below for nested schema](#nestedatt--sink--duckdb--connection--quack))

<a id="nestedatt--sink--duckdb--connection--pg"></a>
### Nested Schema for `sink.duckdb.connection.pg`

Required:

- `database` (String) Name of the database to connect to
- `host` (String) Database server hostname or IP address ("localhost" or "mydb.123456789012.us-east-1.rds.amazonaws.com")
- `password` (String, Sensitive) Password for database authentication
- `user` (String) Username for database authentication

Optional:

- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `operation_lock_timeout_seconds` (Number) Enables fail-fast behavior for data operations (COPY, INSERT, MERGE) by setting a `lock_timeout`. This prevents operations from waiting indefinitely when tables are locked by either long running transactions, DDL or Maintenance operations. Disabled by default, operations wait indefinitely. Set to a non-zero value (e.g., '60') to let operations fail-fast. https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-LOCK-TIMEOUT
- `port` (Number) Port number for the PostgreSQL server
- `ssl_cert` (String, Sensitive) Client's SSL certificate content
- `ssl_key` (String, Sensitive) Client's private SSL key content
- `ssl_mode` (String)
- `ssl_root_cert` (String, Sensitive) SSL root certificate content for server verification
- `tunnel` (Attributes) (see [below for nested schema](#nestedatt--sink--duckdb--connection--pg--tunnel))

<a id="nestedatt--sink--duckdb--connection--pg--tunnel"></a>
### Nested Schema for `sink.duckdb.connection.pg.tunnel`

Optional:

- `ssh` (Attributes) Tunnel through an SSH bastion host (see [below for nested schema](#nestedatt--sink--duckdb--connection--pg--tunnel--ssh))

<a id="nestedatt--sink--duckdb--connection--pg--tunnel--ssh"></a>
### Nested Schema for `sink.duckdb.connection.pg.tunnel.ssh`

Required:

- `auth` (Attributes) How to authenticate against the bastion (see [below for nested schema](#nestedatt--sink--duckdb--connection--pg--tunnel--ssh--auth))
- `bastion_host` (String) Hostname or IP of the SSH bastion server
- `user` (String) SSH username on the bastion server

Optional:

- `bastion_alternates` (List of String) Fallback bastion hostnames, tried in order if the primary is unreachable
- `bastion_port` (Number) SSH port on the bastion server

<a id="nestedatt--sink--duckdb--connection--pg--tunnel--ssh--auth"></a>
### Nested Schema for `sink.duckdb.connection.pg.tunnel.ssh.auth`

Optional:

- `bring_your_own_key` (Attributes) Paste your own private key (see [below for nested schema](#nestedatt--sink--duckdb--connection--pg--tunnel--ssh--auth--bring_your_own_key))
- `generated_key` (Attributes) Supermetal generates the keypair; you install the public key on the bastion (see [below for nested schema](#nestedatt--sink--duckdb--connection--pg--tunnel--ssh--auth--generated_key))

<a id="nestedatt--sink--duckdb--connection--pg--tunnel--ssh--auth--bring_your_own_key"></a>
### Nested Schema for `sink.duckdb.connection.pg.tunnel.ssh.auth.bring_your_own_key`

Required:

- `private_key` (String, Sensitive) OpenSSH-encoded private key


<a id="nestedatt--sink--duckdb--connection--pg--tunnel--ssh--auth--generated_key"></a>
### Nested Schema for `sink.duckdb.connection.pg.tunnel.ssh.auth.generated_key`

Required:

- `private_key` (String, Sensitive) Private key (managed by Supermetal)
- `public_key` (String) Public key — add this line to ~/.ssh/authorized_keys on your bastion






<a id="nestedatt--sink--duckdb--connection--quack"></a>
### Nested Schema for `sink.duckdb.connection.quack`

Required:

- `url` (String) URL of the Quack endpoint (e.g. "http://localhost:9494")

Optional:

- `ssl` (Boolean) Verify the server's SSL certificate
- `token` (String, Sensitive) Authentication token



<a id="nestedatt--sink--duckdb--history_mode"></a>
### Nested Schema for `sink.duckdb.history_mode`

Optional:

- `append` (Attributes) Write events to a parallel table (see [below for nested schema](#nestedatt--sink--duckdb--history_mode--append))

<a id="nestedatt--sink--duckdb--history_mode--append"></a>
### Nested Schema for `sink.duckdb.history_mode.append`

Optional:

- `suffix` (String) Suffix appended to the source table name to form the history table name, for example `_history` produces `orders_history`
- `table_selection` (String)



<a id="nestedatt--sink--duckdb--merge_schedule"></a>
### Nested Schema for `sink.duckdb.merge_schedule`

Optional:

- `off_peak_flush_interval_ms` (Number) Merge interval outside the peak window, in milliseconds
- `peak_flush_interval_ms` (Number) Merge interval during the peak window, in milliseconds
- `peak_window` (Attributes) (see [below for nested schema](#nestedatt--sink--duckdb--merge_schedule--peak_window))

<a id="nestedatt--sink--duckdb--merge_schedule--peak_window"></a>
### Nested Schema for `sink.duckdb.merge_schedule.peak_window`

Required:

- `ends_at` (Attributes) Schedule that ends the peak window (see [below for nested schema](#nestedatt--sink--duckdb--merge_schedule--peak_window--ends_at))
- `starts_at` (Attributes) Schedule that starts the peak window (see [below for nested schema](#nestedatt--sink--duckdb--merge_schedule--peak_window--starts_at))

<a id="nestedatt--sink--duckdb--merge_schedule--peak_window--ends_at"></a>
### Nested Schema for `sink.duckdb.merge_schedule.peak_window.ends_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--sink--duckdb--merge_schedule--peak_window--starts_at"></a>
### Nested Schema for `sink.duckdb.merge_schedule.peak_window.starts_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.




<a id="nestedatt--sink--duckdb--migration_strategy"></a>
### Nested Schema for `sink.duckdb.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)



<a id="nestedatt--sink--file_sink"></a>
### Nested Schema for `sink.file_sink`

Required:

- `object_store` (Attributes) Object store used for output files. (see [below for nested schema](#nestedatt--sink--file_sink--object_store))

Optional:

- `output_format` (Attributes) (see [below for nested schema](#nestedatt--sink--file_sink--output_format))
- `path_template` (String) Path template used for output files. Supported variables are {connector_id}, {database}, {schema}, {table}, {year}, {month}, {day}, and {date}. Date variables use UTC and are evaluated for each output file. If omitted, files use {connector_id}/{database}/{schema}/{table}/dt={date}. Omit {connector_id} only when sharing an output namespace across connectors is intentional.
- `target_file_size_mb` (Number) Target approximate uncompressed input size in MiB. Compression does not affect splitting. Files split after an input batch or completed CDC transaction, so a large batch or transaction may exceed this value.

<a id="nestedatt--sink--file_sink--object_store"></a>
### Nested Schema for `sink.file_sink.object_store`

Required:

- `url` (String) URL: "s3://mybucket", "azure://mycontainer", "gs://mybucket", "file:///absolute/path", "gdrive:///optional/root", "dropbox:///optional/root", "sftp://host:22/optional/root"

Optional:

- `allow_http` (Boolean) Allow HTTP connections (default: false, HTTPS only)
- `allow_invalid_certificates` (Boolean) Allow invalid/self-signed certificates (default: false)
- `max_concurrent_parts` (Number) Max concurrent part uploads per file. Set to 1 for cross-region or to prevent part upload failures and timeouts due to limited bandwidth.
- `max_concurrent_requests` (Number) Max concurrent requests to the object store. 0 means no limit.
- `options` (Attributes Map) Configuration options (key-value pairs)

S3: [{"name": "region", "value": "us-east-1"}, {"name": "access_key_id", "value": "AKIA..."}, {"name": "secret_access_key", "value": "..."}]

Azure: [{"name": "account_name", "value": "myaccount"}, {"name": "access_key", "value": "..."} or {"name": "sas_token", "value": "sp=..."}]

GCS (service account): [{"name": "service_account_key", "value": "{...JSON...}"}]

GCS (Application Default Credentials): []

GCS (S3-compatible HMAC): [{"name": "access_key_id", "value": "GOOG1E..."}, {"name": "secret_access_key", "value": "..."}]

Google Drive and Dropbox access token: [{"name": "auth_type", "value": "access_token"}, {"name": "access_token", "value": "..."}]

Google Drive and Dropbox refresh token: [{"name": "auth_type", "value": "refresh_token"}, {"name": "refresh_token", "value": "..."}, {"name": "client_id", "value": "..."}, {"name": "client_secret", "value": "..."}]

SFTP key authentication: [{"name": "user", "value": "alice"}, {"name": "private_key", "value": "-----BEGIN OPENSSH PRIVATE KEY-----..."}, {"name": "server_public_key", "value": "ssh-ed25519 AAAA..."}] (see [below for nested schema](#nestedatt--sink--file_sink--object_store--options))
- `root_certificate_pem` (String, Sensitive) PEM-encoded root certificate(s) for TLS verification

<a id="nestedatt--sink--file_sink--object_store--options"></a>
### Nested Schema for `sink.file_sink.object_store.options`

Required:

- `value` (String, Sensitive) Option value



<a id="nestedatt--sink--file_sink--output_format"></a>
### Nested Schema for `sink.file_sink.output_format`

Optional:

- `avro` (Attributes) (see [below for nested schema](#nestedatt--sink--file_sink--output_format--avro))
- `csv` (Attributes) (see [below for nested schema](#nestedatt--sink--file_sink--output_format--csv))
- `json` (Attributes) (see [below for nested schema](#nestedatt--sink--file_sink--output_format--json))
- `parquet` (Attributes) (see [below for nested schema](#nestedatt--sink--file_sink--output_format--parquet))

<a id="nestedatt--sink--file_sink--output_format--avro"></a>
### Nested Schema for `sink.file_sink.output_format.avro`

Optional:

- `compression` (String)


<a id="nestedatt--sink--file_sink--output_format--csv"></a>
### Nested Schema for `sink.file_sink.output_format.csv`

Optional:

- `compression` (String)
- `date_format` (String) Date format pattern such as %Y-%m-%d. If omitted, values look like 2026-03-16.
- `datetime_format` (String) Date-time format pattern such as %Y-%m-%d %H:%M:%S. If omitted, values look like 2026-03-16T11:33:20.123.
- `delimiter` (String) Field delimiter. Must contain exactly one byte. If omitted, uses a comma.
- `double_quote` (Boolean) Escape quote characters by writing them twice.
- `encoding` (String) Character encoding for output files, such as UTF-8 or windows-1252. Empty uses UTF-8.
- `escape` (String) Escape character used when double quoting is disabled. Must contain exactly one byte. If omitted, uses a backslash.
- `has_header` (Boolean) Write column names as the first row.
- `null_value` (String) Text written for null values. If omitted, writes an empty field.
- `quote` (String) Quote character. Must contain exactly one byte. If omitted, uses a double quote.
- `terminator` (String) Line terminator. Use LF, CRLF, or a single-byte character. Empty uses LF.
- `time_format` (String) Time format pattern such as %H:%M:%S. If omitted, values look like 11:33:20.123.
- `timestamp_format` (String) Timestamp format pattern such as %Y-%m-%dT%H:%M:%S. If omitted, values look like 2026-03-16T11:33:20.123456789.
- `timestamp_tz_format` (String) Timestamp-with-time-zone format pattern such as %Y-%m-%dT%H:%M:%S%:z. If omitted, UTC values look like 2026-03-16T11:33:20.123456789Z.


<a id="nestedatt--sink--file_sink--output_format--json"></a>
### Nested Schema for `sink.file_sink.output_format.json`

Optional:

- `compression` (String)
- `flatten` (Boolean) Recursively flatten nested object fields. Arrays and maps remain nested.
- `flatten_separator` (String) Separator placed between nested field names when flattening. If omitted, uses double underscores.
- `format` (String)
- `null_fields` (String)


<a id="nestedatt--sink--file_sink--output_format--parquet"></a>
### Nested Schema for `sink.file_sink.output_format.parquet`

Optional:

- `compression` (String)
- `compression_level` (Number) Compression level. A value of 0 uses the codec default.
- `data_page_size_bytes` (Number) Target uncompressed data page size in bytes. If omitted, uses the Parquet writer default of 1,048,576 bytes.
- `dictionary_enabled` (Boolean) Enable dictionary encoding for supported columns. If omitted, dictionary encoding is enabled.
- `max_row_group_rows` (Number) Maximum rows in each row group. If omitted, uses the Parquet writer default of 1,048,576 rows.
- `statistics` (String)
- `version` (String)




<a id="nestedatt--sink--iceberg"></a>
### Nested Schema for `sink.iceberg`

Required:

- `catalog` (Attributes) Iceberg catalog connection (see [below for nested schema](#nestedatt--sink--iceberg--catalog))
- `target_namespace` (List of String) Namespace for replicated tables. By default, tables keep their source database and schema below it. Use {database}, {schema}, or {database_or_schema} to put tables directly in a namespace named after their source, such as analytics_{schema}.

Optional:

- `max_catalog_concurrency` (Number) Maximum concurrent catalog operations. 0 means unbounded.
- `metadata_compression` (String) Iceberg metadata file compression
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--migration_strategy))
- `parquet` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--parquet))
- `snapshot_distribution_mode` (String) How the initial snapshot groups rows into partition files
- `spec_version` (String) Iceberg table format version
- `storage_credentials` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--storage_credentials))
- `truncate_history_table_if_exists` (String) Whether to truncate a history table before a snapshot load
- `truncate_table_if_exists` (Boolean) Truncate existing table data before snapshot load to prevent duplicates. Old data remains in previous Iceberg snapshots for time-travel recovery. The truncation snapshot stores `sm.truncated_from_snapshot` in its summary properties, queryable via `SELECT * FROM table$snapshots`.
- `type_conversion` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--type_conversion))
- `use_nested_namespace` (Boolean) Keep each source database and schema below the target namespace. Turn this off to place tables directly in it, where source tables with the same name write to the same table.
- `vended_credentials` (Boolean) Unused, reserved for future vended credentials support
- `write_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--write_mode))

<a id="nestedatt--sink--iceberg--catalog"></a>
### Nested Schema for `sink.iceberg.catalog`

Optional:

- `glue` (Attributes) AWS Glue catalog (see [below for nested schema](#nestedatt--sink--iceberg--catalog--glue))
- `hms` (Attributes) Hive Metastore (see [below for nested schema](#nestedatt--sink--iceberg--catalog--hms))
- `rest` (Attributes) REST catalog (see [below for nested schema](#nestedatt--sink--iceberg--catalog--rest))
- `s3tables` (Attributes) AWS S3 Tables (see [below for nested schema](#nestedatt--sink--iceberg--catalog--s3tables))
- `snowflake` (Attributes) Snowflake Iceberg catalog (see [below for nested schema](#nestedatt--sink--iceberg--catalog--snowflake))
- `sql` (Attributes) SQL-based catalog (SQLite, PostgreSQL, MySQL) (see [below for nested schema](#nestedatt--sink--iceberg--catalog--sql))
- `unity` (Attributes) Databricks Unity Catalog (see [below for nested schema](#nestedatt--sink--iceberg--catalog--unity))

<a id="nestedatt--sink--iceberg--catalog--glue"></a>
### Nested Schema for `sink.iceberg.catalog.glue`

Required:

- `warehouse` (String) Warehouse location

Optional:

- `access_key_id` (String, Sensitive) AWS access key ID (alternative to profile)
- `catalog_id` (String) AWS catalog ID (optional, uses account default)
- `profile_name` (String) AWS profile name
- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--catalog--glue--properties))
- `region` (String) AWS region
- `secret_access_key` (String, Sensitive) AWS secret access key
- `session_token` (String, Sensitive) AWS session token
- `uri` (String) Glue endpoint URI (optional, uses default AWS endpoint)

<a id="nestedatt--sink--iceberg--catalog--glue--properties"></a>
### Nested Schema for `sink.iceberg.catalog.glue.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value



<a id="nestedatt--sink--iceberg--catalog--hms"></a>
### Nested Schema for `sink.iceberg.catalog.hms`

Required:

- `uri` (String) Thrift URI (e.g., "thrift://localhost:9083")
- `warehouse` (String) Warehouse location

Optional:

- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--catalog--hms--properties))
- `thrift_transport` (String) Thrift transport: "framed" or "buffered" (default: buffered)

<a id="nestedatt--sink--iceberg--catalog--hms--properties"></a>
### Nested Schema for `sink.iceberg.catalog.hms.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value



<a id="nestedatt--sink--iceberg--catalog--rest"></a>
### Nested Schema for `sink.iceberg.catalog.rest`

Required:

- `uri` (String) Catalog endpoint (e.g., "http://localhost:8181")

Optional:

- `auth` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--catalog--rest--auth))
- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--catalog--rest--properties))
- `warehouse` (String) Warehouse identifier

<a id="nestedatt--sink--iceberg--catalog--rest--auth"></a>
### Nested Schema for `sink.iceberg.catalog.rest.auth`

Optional:

- `basic` (Attributes) Basic username/password (see [below for nested schema](#nestedatt--sink--iceberg--catalog--rest--auth--basic))
- `bearer` (Attributes) Static bearer token (see [below for nested schema](#nestedatt--sink--iceberg--catalog--rest--auth--bearer))
- `oauth2` (Attributes) OAuth2 client credentials (see [below for nested schema](#nestedatt--sink--iceberg--catalog--rest--auth--oauth2))
- `sigv4` (Attributes) AWS SigV4 signing (see [below for nested schema](#nestedatt--sink--iceberg--catalog--rest--auth--sigv4))

<a id="nestedatt--sink--iceberg--catalog--rest--auth--basic"></a>
### Nested Schema for `sink.iceberg.catalog.rest.auth.basic`

Required:

- `password` (String, Sensitive) Password
- `username` (String) Username


<a id="nestedatt--sink--iceberg--catalog--rest--auth--bearer"></a>
### Nested Schema for `sink.iceberg.catalog.rest.auth.bearer`

Required:

- `token` (String, Sensitive) Bearer token value


<a id="nestedatt--sink--iceberg--catalog--rest--auth--oauth2"></a>
### Nested Schema for `sink.iceberg.catalog.rest.auth.oauth2`

Required:

- `client_id` (String) Client ID
- `client_secret` (String, Sensitive) Client secret
- `token_endpoint` (String) OAuth2 token endpoint URL

Optional:

- `scope` (String) OAuth2 scope


<a id="nestedatt--sink--iceberg--catalog--rest--auth--sigv4"></a>
### Nested Schema for `sink.iceberg.catalog.rest.auth.sigv4`

Required:

- `region` (String) AWS region for signing requests

Optional:

- `access_key_id` (String, Sensitive) AWS access key ID
- `profile_name` (String) AWS profile name (alternative to explicit credentials)
- `secret_access_key` (String, Sensitive) AWS secret access key
- `service` (String) Service name for signing (e.g., "s3tables")
- `session_token` (String, Sensitive) AWS session token



<a id="nestedatt--sink--iceberg--catalog--rest--properties"></a>
### Nested Schema for `sink.iceberg.catalog.rest.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value



<a id="nestedatt--sink--iceberg--catalog--s3tables"></a>
### Nested Schema for `sink.iceberg.catalog.s3tables`

Required:

- `table_bucket_arn` (String) S3 table bucket ARN

Optional:

- `access_key_id` (String, Sensitive) AWS access key ID
- `endpoint` (String) Custom endpoint
- `profile_name` (String) AWS profile name
- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--catalog--s3tables--properties))
- `region` (String) AWS region
- `secret_access_key` (String, Sensitive) AWS secret access key
- `session_token` (String, Sensitive) AWS session token

<a id="nestedatt--sink--iceberg--catalog--s3tables--properties"></a>
### Nested Schema for `sink.iceberg.catalog.s3tables.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value



<a id="nestedatt--sink--iceberg--catalog--snowflake"></a>
### Nested Schema for `sink.iceberg.catalog.snowflake`

Required:

- `uri` (String) Snowflake account URL
- `warehouse` (String) Snowflake warehouse

Optional:

- `database` (String) Snowflake database
- `password` (String, Sensitive) Snowflake password
- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--catalog--snowflake--properties))
- `role` (String) Snowflake role
- `schema` (String) Snowflake schema
- `username` (String) Snowflake username

<a id="nestedatt--sink--iceberg--catalog--snowflake--properties"></a>
### Nested Schema for `sink.iceberg.catalog.snowflake.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value



<a id="nestedatt--sink--iceberg--catalog--sql"></a>
### Nested Schema for `sink.iceberg.catalog.sql`

Required:

- `uri` (String) Database connection URI (e.g., "sqlite://catalog.db", "postgresql://...")
- `warehouse` (String) Warehouse location

Optional:

- `bind_style` (String) SQL bind style: "DollarNumeric" (Postgres) or "QMark" (SQLite/MySQL)
- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--catalog--sql--properties))

<a id="nestedatt--sink--iceberg--catalog--sql--properties"></a>
### Nested Schema for `sink.iceberg.catalog.sql.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value



<a id="nestedatt--sink--iceberg--catalog--unity"></a>
### Nested Schema for `sink.iceberg.catalog.unity`

Required:

- `catalog_name` (String) Catalog name
- `uri` (String) Unity Catalog endpoint

Optional:

- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--catalog--unity--properties))
- `token` (String, Sensitive) Bearer token for authentication

<a id="nestedatt--sink--iceberg--catalog--unity--properties"></a>
### Nested Schema for `sink.iceberg.catalog.unity.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value




<a id="nestedatt--sink--iceberg--migration_strategy"></a>
### Nested Schema for `sink.iceberg.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--sink--iceberg--parquet"></a>
### Nested Schema for `sink.iceberg.parquet`

Optional:

- `compression` (String)
- `compression_level` (Number) Compression level (1-22 for Zstd, 0-9 for Gzip/Brotli)
- `target_file_size_mb` (Number) Target file size in MB. Smaller files reduce snapshot memory use.
- `version` (String)


<a id="nestedatt--sink--iceberg--storage_credentials"></a>
### Nested Schema for `sink.iceberg.storage_credentials`

Optional:

- `azure` (Attributes) Azure Storage (Blob and ADLS Gen2) (see [below for nested schema](#nestedatt--sink--iceberg--storage_credentials--azure))
- `custom` (Attributes) Custom storage credentials (see [below for nested schema](#nestedatt--sink--iceberg--storage_credentials--custom))
- `gcs` (Attributes) Google Cloud Storage (see [below for nested schema](#nestedatt--sink--iceberg--storage_credentials--gcs))
- `s3` (Attributes) AWS S3 (see [below for nested schema](#nestedatt--sink--iceberg--storage_credentials--s3))

<a id="nestedatt--sink--iceberg--storage_credentials--azure"></a>
### Nested Schema for `sink.iceberg.storage_credentials.azure`

Required:

- `account_name` (String) Storage account name

Optional:

- `account_key` (String, Sensitive) Account key (for shared key auth)
- `client_id` (String) Client ID (for service principal auth)
- `client_secret` (String, Sensitive) Client secret (for service principal auth)
- `endpoint` (String) Custom endpoint
- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--storage_credentials--azure--properties))
- `tenant_id` (String) Tenant ID (for service principal auth)

<a id="nestedatt--sink--iceberg--storage_credentials--azure--properties"></a>
### Nested Schema for `sink.iceberg.storage_credentials.azure.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value



<a id="nestedatt--sink--iceberg--storage_credentials--custom"></a>
### Nested Schema for `sink.iceberg.storage_credentials.custom`

Optional:

- `properties` (Attributes List) Free-form key/value properties forwarded to the storage backend (see [below for nested schema](#nestedatt--sink--iceberg--storage_credentials--custom--properties))

<a id="nestedatt--sink--iceberg--storage_credentials--custom--properties"></a>
### Nested Schema for `sink.iceberg.storage_credentials.custom.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value



<a id="nestedatt--sink--iceberg--storage_credentials--gcs"></a>
### Nested Schema for `sink.iceberg.storage_credentials.gcs`

Optional:

- `credentials_json` (String, Sensitive) Service account key JSON (base64-encoded)
- `project_id` (String) GCS project ID
- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--storage_credentials--gcs--properties))

<a id="nestedatt--sink--iceberg--storage_credentials--gcs--properties"></a>
### Nested Schema for `sink.iceberg.storage_credentials.gcs.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value



<a id="nestedatt--sink--iceberg--storage_credentials--s3"></a>
### Nested Schema for `sink.iceberg.storage_credentials.s3`

Optional:

- `access_key_id` (String, Sensitive) AWS access key ID
- `endpoint` (String) Custom S3 endpoint for S3-compatible storage (e.g., MinIO)
- `iam_role_arn` (String) IAM role ARN to assume via STS
- `path_style_access` (Boolean) Use path-style access (for MinIO, etc.)
- `profile_name` (String) AWS profile name
- `properties` (Attributes List) Additional properties (see [below for nested schema](#nestedatt--sink--iceberg--storage_credentials--s3--properties))
- `region` (String) AWS region
- `secret_access_key` (String, Sensitive) AWS secret access key
- `session_token` (String, Sensitive) AWS session token for temporary credentials

<a id="nestedatt--sink--iceberg--storage_credentials--s3--properties"></a>
### Nested Schema for `sink.iceberg.storage_credentials.s3.properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value




<a id="nestedatt--sink--iceberg--type_conversion"></a>
### Nested Schema for `sink.iceberg.type_conversion`

Optional:

- `nanosecond` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--type_conversion--nanosecond))
- `numeric` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--type_conversion--numeric))

<a id="nestedatt--sink--iceberg--type_conversion--nanosecond"></a>
### Nested Schema for `sink.iceberg.type_conversion.nanosecond`

Optional:

- `mode` (String)


<a id="nestedatt--sink--iceberg--type_conversion--numeric"></a>
### Nested Schema for `sink.iceberg.type_conversion.numeric`

Optional:

- `mode` (String)
- `precision` (Number) Target decimal precision (Decimal mode only)
- `scale` (Number) Target decimal scale, 0 through precision (Decimal mode only)



<a id="nestedatt--sink--iceberg--write_mode"></a>
### Nested Schema for `sink.iceberg.write_mode`

Optional:

- `append` (Attributes) Append-only writes (see [below for nested schema](#nestedatt--sink--iceberg--write_mode--append))
- `merge_on_read` (Attributes) Row-level deletes using equality or positional delete files (see [below for nested schema](#nestedatt--sink--iceberg--write_mode--merge_on_read))

<a id="nestedatt--sink--iceberg--write_mode--append"></a>
### Nested Schema for `sink.iceberg.write_mode.append`


<a id="nestedatt--sink--iceberg--write_mode--merge_on_read"></a>
### Nested Schema for `sink.iceberg.write_mode.merge_on_read`

Optional:

- `delete_mode` (String)
- `history_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--write_mode--merge_on_read--history_mode))
- `index_backend` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend))
- `use_positional_deletes_only` (Boolean) Emit positional deletes only (default: false). Set true for
 readers that reject equality deletes. Requires a primary key. V2 tables
 emit positional delete files. V3 tables emit deletion vectors.

<a id="nestedatt--sink--iceberg--write_mode--merge_on_read--history_mode"></a>
### Nested Schema for `sink.iceberg.write_mode.merge_on_read.history_mode`

Optional:

- `append` (Attributes) Write events to a parallel table (see [below for nested schema](#nestedatt--sink--iceberg--write_mode--merge_on_read--history_mode--append))

<a id="nestedatt--sink--iceberg--write_mode--merge_on_read--history_mode--append"></a>
### Nested Schema for `sink.iceberg.write_mode.merge_on_read.history_mode.append`

Optional:

- `suffix` (String) Suffix appended to the source table name to form the history table name, for example `_history` produces `orders_history`
- `table_selection` (String)



<a id="nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend"></a>
### Nested Schema for `sink.iceberg.write_mode.merge_on_read.index_backend`

Optional:

- `slatedb` (Attributes) Store the index in object storage (see [below for nested schema](#nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend--slatedb))
- `sqlite` (Attributes) Store the index on local disk (see [below for nested schema](#nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend--sqlite))

<a id="nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend--slatedb"></a>
### Nested Schema for `sink.iceberg.write_mode.merge_on_read.index_backend.slatedb`

Optional:

- `cache_size_mb` (Number) Local disk cache for index reads, in MB. Each connector uses up to this much disk. The whole index fits in about 20 MB per million target rows with integer keys and 40 MB with string or UUID keys. Half that usually covers the rows a workload updates.
- `object_store` (Attributes) (see [below for nested schema](#nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend--slatedb--object_store))
- `profile` (String)

<a id="nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend--slatedb--object_store"></a>
### Nested Schema for `sink.iceberg.write_mode.merge_on_read.index_backend.slatedb.object_store`

Required:

- `url` (String) URL: "s3://mybucket", "azure://mycontainer", "gs://mybucket", "file:///absolute/path", "gdrive:///optional/root", "dropbox:///optional/root", "sftp://host:22/optional/root"

Optional:

- `allow_http` (Boolean) Allow HTTP connections (default: false, HTTPS only)
- `allow_invalid_certificates` (Boolean) Allow invalid/self-signed certificates (default: false)
- `max_concurrent_parts` (Number) Max concurrent part uploads per file. Set to 1 for cross-region or to prevent part upload failures and timeouts due to limited bandwidth.
- `max_concurrent_requests` (Number) Max concurrent requests to the object store. 0 means no limit.
- `options` (Attributes Map) Configuration options (key-value pairs)

S3: [{"name": "region", "value": "us-east-1"}, {"name": "access_key_id", "value": "AKIA..."}, {"name": "secret_access_key", "value": "..."}]

Azure: [{"name": "account_name", "value": "myaccount"}, {"name": "access_key", "value": "..."} or {"name": "sas_token", "value": "sp=..."}]

GCS (service account): [{"name": "service_account_key", "value": "{...JSON...}"}]

GCS (Application Default Credentials): []

GCS (S3-compatible HMAC): [{"name": "access_key_id", "value": "GOOG1E..."}, {"name": "secret_access_key", "value": "..."}]

Google Drive and Dropbox access token: [{"name": "auth_type", "value": "access_token"}, {"name": "access_token", "value": "..."}]

Google Drive and Dropbox refresh token: [{"name": "auth_type", "value": "refresh_token"}, {"name": "refresh_token", "value": "..."}, {"name": "client_id", "value": "..."}, {"name": "client_secret", "value": "..."}]

SFTP key authentication: [{"name": "user", "value": "alice"}, {"name": "private_key", "value": "-----BEGIN OPENSSH PRIVATE KEY-----..."}, {"name": "server_public_key", "value": "ssh-ed25519 AAAA..."}] (see [below for nested schema](#nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend--slatedb--object_store--options))
- `root_certificate_pem` (String, Sensitive) PEM-encoded root certificate(s) for TLS verification

<a id="nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend--slatedb--object_store--options"></a>
### Nested Schema for `sink.iceberg.write_mode.merge_on_read.index_backend.slatedb.object_store.options`

Required:

- `value` (String, Sensitive) Option value




<a id="nestedatt--sink--iceberg--write_mode--merge_on_read--index_backend--sqlite"></a>
### Nested Schema for `sink.iceberg.write_mode.merge_on_read.index_backend.sqlite`

Optional:

- `tombstone` (Boolean) Invalidate removed files without scanning and deleting their primary key rows. Enabled by default and can make recovery faster for large indexes.






<a id="nestedatt--sink--kafka"></a>
### Nested Schema for `sink.kafka`

Required:

- `connection` (Attributes) Connection details for the target Kafka cluster (see [below for nested schema](#nestedatt--sink--kafka--connection))
- `format` (Attributes) Message format (Debezium, Supermetal) and serialization (JSON, Avro, Protobuf) (see [below for nested schema](#nestedatt--sink--kafka--format))
- `topic_options` (Attributes) Defaults and per-topic configuration for topic creation (see [below for nested schema](#nestedatt--sink--kafka--topic_options))

Optional:

- `name` (String) A logical name for this Kafka sink instance (defaults to the connector_id if not set)
- `topic_name_template` (String) Template for generating Kafka topic names, supporting placeholders like {database}, {schema}, {table}, and {database_or_schema} ("prefix.{schema}.{table}" or "single-topic-name" or "prefix.{database}.{table}")

<a id="nestedatt--sink--kafka--connection"></a>
### Nested Schema for `sink.kafka.connection`

Required:

- `brokers` (List of String) List of Kafka broker bootstrap server addresses ("host1:port1,host2:port2")

Optional:

- `auth` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--connection--auth))
- `config` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--connection--config))

<a id="nestedatt--sink--kafka--connection--auth"></a>
### Nested Schema for `sink.kafka.connection.auth`

Optional:

- `mechanism` (String)
- `password` (String, Sensitive) Password for SASL authentication
- `protocol` (String)
- `ssl_ca_location` (String) Path to the CA certificate file on the Supermetal agent
- `ssl_ca_pem` (String, Sensitive) CA certificate in PEM format, used to verify the broker certificates
- `ssl_certificate_location` (String) Path to the client certificate file on the Supermetal agent
- `ssl_certificate_pem` (String, Sensitive) Client certificate in PEM format, for mutual TLS
- `ssl_key_location` (String) Path to the client private key file on the Supermetal agent
- `ssl_key_password` (String, Sensitive) Password for the client private key
- `ssl_key_pem` (String, Sensitive) Client private key in PEM format, for mutual TLS
- `username` (String) Username for SASL authentication


<a id="nestedatt--sink--kafka--connection--config"></a>
### Nested Schema for `sink.kafka.connection.config`

Optional:

- `acks` (String)
- `batch_size` (Number) Maximum size of a batch of messages to send in bytes
- `client_id` (String) Optional Kafka client.id to set on the producer
- `compression_type` (String)
- `enable_idempotence` (Boolean) Enable idempotent producer (enforced/normalized when transactions are enabled)
- `global_properties` (Attributes List) Additional global/base client properties (key/value) (see [below for nested schema](#nestedatt--sink--kafka--connection--config--global_properties))
- `linger_ms` (Number) Time in milliseconds to wait for messages to accumulate in the producer batch
- `message_max_bytes` (Number) Maximum Kafka protocol message size in bytes
- `message_send_max_retries` (Number) Maximum number of retries for sending a message if it fails
- `message_timeout_ms` (Number) Per-message timeout (message.timeout.ms)
- `partitioner` (String) Partitioner name (e.g., "murmur2_random", "consistent_random")
- `producer_pool_size` (Number) Maximum number of producers in the snapshot producer pool (0 for default based on CPU cores)
- `producer_preset` (String)
- `producer_properties` (Attributes List) Additional producer-specific properties (key/value) (see [below for nested schema](#nestedatt--sink--kafka--connection--config--producer_properties))
- `queue_buffering_max_kbytes` (Number) Producer queue maximum size in kilobytes
- `queue_buffering_max_messages` (Number) Producer queue maximum number of messages
- `retry_backoff_max_ms` (Number) Maximum backoff time in milliseconds for retrying failed message sends
- `retry_backoff_ms` (Number) Time in milliseconds to wait before retrying a failed message send
- `shutdown_flush_timeout_ms` (Number) Flush duration on drop/close (ms)
- `timeout_ms` (Number) Kafka client communication timeout in milliseconds
- `topic_metadata_refresh_interval_ms` (Number) Interval in milliseconds for refreshing topic metadata from the broker
- `transactions` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--connection--config--transactions))

<a id="nestedatt--sink--kafka--connection--config--global_properties"></a>
### Nested Schema for `sink.kafka.connection.config.global_properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value


<a id="nestedatt--sink--kafka--connection--config--producer_properties"></a>
### Nested Schema for `sink.kafka.connection.config.producer_properties`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value


<a id="nestedatt--sink--kafka--connection--config--transactions"></a>
### Nested Schema for `sink.kafka.connection.config.transactions`

Optional:

- `enabled` (Boolean) Enable transactions
- `op_timeout_ms` (Number) Timeout for transaction operations like commit and abort in milliseconds (client-side deadline)
- `timeout_ms` (Number) transaction.timeout.ms (broker-side expiration)
- `transactional_id` (String) Explicit transactional.id; if empty and enabled, derive from KafkaSink.name




<a id="nestedatt--sink--kafka--format"></a>
### Nested Schema for `sink.kafka.format`

Optional:

- `debezium` (Attributes) Debezium-compatible message format (see [below for nested schema](#nestedatt--sink--kafka--format--debezium))
- `supermetal` (Attributes) Supermetal native message format (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal))

<a id="nestedatt--sink--kafka--format--debezium"></a>
### Nested Schema for `sink.kafka.format.debezium`

Required:

- `format_config` (Attributes) Base format configuration shared by all formats (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config))

Optional:

- `data_types` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--data_types))
- `emit_tx_metadata` (Boolean) Emit Debezium-style transaction metadata control events. Maps to Debezium's `provide.transaction.metadata`.
- `headers` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--headers))
- `include_before` (Boolean) Include "before" field in update/delete payloads
- `skipped_operations` (String) Comma-separated list of operation types to skip emitting. Valid values: c (create/insert), u (update), d (delete), t (truncate), none (skip nothing). Maps to Debezium's `skipped.operations`.
- `tombstones_on_delete` (Boolean) Whether a delete event is followed by a tombstone event. Maps to Debezium's `tombstones.on.delete`.
- `tx_metadata_topic` (String) Name of the transaction metadata topic (joined with the connector/topic prefix). Maps to Debezium's `topic.transaction`.

<a id="nestedatt--sink--kafka--format--debezium--format_config"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config`

Required:

- `value_serde` (Attributes) Serialization format for the message payload (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde))

Optional:

- `key_serde` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde))

<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde`

Optional:

- `avro` (Attributes) Avro message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--avro))
- `json` (Attributes) JSON message format (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--json))
- `protobuf` (Attributes) Protobuf message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--protobuf))

<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--avro"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.avro`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Avro serialization/deserialization (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--avro--schema_registry))

<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--avro--schema_registry"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.avro.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--avro--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--avro--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--avro--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.avro.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--avro--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.avro.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--json"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.json`

Optional:

- `options` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--json--options))
- `schema_registry` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--json--schema_registry))

<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--json--options"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.json.options`

Optional:

- `embed_schema_in_message` (Boolean) Include schema in message payloads (only applies if no schema registry is configured)


<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--json--schema_registry"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.json.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--json--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--json--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--json--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.json.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--json--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.json.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--protobuf"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.protobuf`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Protobuf serialization/deserialization (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--protobuf--schema_registry))

<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--protobuf--schema_registry"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.protobuf.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--protobuf--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--value_serde--protobuf--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--protobuf--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.protobuf.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--debezium--format_config--value_serde--protobuf--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.value_serde.protobuf.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication





<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde`

Optional:

- `avro` (Attributes) Avro message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--avro))
- `json` (Attributes) JSON message format (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--json))
- `protobuf` (Attributes) Protobuf message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--protobuf))

<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--avro"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.avro`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Avro serialization/deserialization (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--avro--schema_registry))

<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--avro--schema_registry"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.avro.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--avro--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--avro--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--avro--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.avro.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--avro--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.avro.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--json"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.json`

Optional:

- `options` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--json--options))
- `schema_registry` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--json--schema_registry))

<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--json--options"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.json.options`

Optional:

- `embed_schema_in_message` (Boolean) Include schema in message payloads (only applies if no schema registry is configured)


<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--json--schema_registry"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.json.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--json--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--json--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--json--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.json.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--json--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.json.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--protobuf"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.protobuf`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Protobuf serialization/deserialization (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--protobuf--schema_registry))

<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--protobuf--schema_registry"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.protobuf.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--protobuf--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--debezium--format_config--key_serde--protobuf--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--protobuf--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.protobuf.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--debezium--format_config--key_serde--protobuf--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.debezium.format_config.key_serde.protobuf.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication






<a id="nestedatt--sink--kafka--format--debezium--data_types"></a>
### Nested Schema for `sink.kafka.format.debezium.data_types`

Optional:

- `binary_handling_mode` (String)
- `decimal_handling_mode` (String)
- `time_precision_mode` (String)


<a id="nestedatt--sink--kafka--format--debezium--headers"></a>
### Nested Schema for `sink.kafka.format.debezium.headers`

Optional:

- `context` (Boolean) Include __debezium.context.* headers
- `db` (Boolean) Database name header
- `db_name` (String) Header name (default: "db")
- `op` (Boolean) Operation header (c, r, u, d)
- `op_name` (String) Header name (default: "op")
- `pk_update` (Boolean) Include __debezium.newkey/__debezium.oldkey headers
- `prefix` (String) Prefix for header names
- `schema` (Boolean) Schema name header
- `schema_name` (String) Header name (default: "schema")
- `source_name` (String) Header name (default: "source")
- `source_template` (String) Templated source header. Variables: {db}, {schema}, {table}
- `tbl` (Boolean) Table name header
- `tbl_name` (String) Header name (default: "table")



<a id="nestedatt--sink--kafka--format--supermetal"></a>
### Nested Schema for `sink.kafka.format.supermetal`

Required:

- `format_config` (Attributes) Base format configuration shared by all formats (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config))

Optional:

- `data_types` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--data_types))
- `tombstones_on_delete` (Boolean) Whether a delete event is followed by a tombstone event

<a id="nestedatt--sink--kafka--format--supermetal--format_config"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config`

Required:

- `value_serde` (Attributes) Serialization format for the message payload (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde))

Optional:

- `key_serde` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde`

Optional:

- `avro` (Attributes) Avro message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--avro))
- `json` (Attributes) JSON message format (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json))
- `protobuf` (Attributes) Protobuf message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--protobuf))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--avro"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.avro`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Avro serialization/deserialization (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--avro--schema_registry))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--avro--schema_registry"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.avro.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--avro--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--avro--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--avro--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.avro.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--avro--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.avro.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.json`

Optional:

- `options` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json--options))
- `schema_registry` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json--schema_registry))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json--options"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.json.options`

Optional:

- `embed_schema_in_message` (Boolean) Include schema in message payloads (only applies if no schema registry is configured)


<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json--schema_registry"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.json.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.json.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--json--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.json.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--protobuf"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.protobuf`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Protobuf serialization/deserialization (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--protobuf--schema_registry))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--protobuf--schema_registry"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.protobuf.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--protobuf--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--value_serde--protobuf--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--protobuf--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.protobuf.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--supermetal--format_config--value_serde--protobuf--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.value_serde.protobuf.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication





<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde`

Optional:

- `avro` (Attributes) Avro message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--avro))
- `json` (Attributes) JSON message format (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json))
- `protobuf` (Attributes) Protobuf message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--protobuf))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--avro"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.avro`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Avro serialization/deserialization (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--avro--schema_registry))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--avro--schema_registry"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.avro.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--avro--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--avro--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--avro--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.avro.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--avro--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.avro.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.json`

Optional:

- `options` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json--options))
- `schema_registry` (Attributes) (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json--schema_registry))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json--options"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.json.options`

Optional:

- `embed_schema_in_message` (Boolean) Include schema in message payloads (only applies if no schema registry is configured)


<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json--schema_registry"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.json.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.json.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--json--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.json.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--protobuf"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.protobuf`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Protobuf serialization/deserialization (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--protobuf--schema_registry))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--protobuf--schema_registry"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.protobuf.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--protobuf--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--kafka--format--supermetal--format_config--key_serde--protobuf--schema_registry--confluent))

<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--protobuf--schema_registry--apicurio"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.protobuf.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--kafka--format--supermetal--format_config--key_serde--protobuf--schema_registry--confluent"></a>
### Nested Schema for `sink.kafka.format.supermetal.format_config.key_serde.protobuf.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication






<a id="nestedatt--sink--kafka--format--supermetal--data_types"></a>
### Nested Schema for `sink.kafka.format.supermetal.data_types`

Optional:

- `binary_encoding` (String)
- `decimal_encoding` (String)
- `timestamp_encoding` (String)




<a id="nestedatt--sink--kafka--topic_options"></a>
### Nested Schema for `sink.kafka.topic_options`

Optional:

- `config` (Attributes List) Optional topic-level configuration entries (see [below for nested schema](#nestedatt--sink--kafka--topic_options--config))
- `naming_mode` (String)
- `operation_timeout_ms` (Number) Broker-side operation timeout for CreateTopics in milliseconds (0 => use client defaults)
- `partitions` (Number) Default partition count when creating topics
- `replication_factor` (Number) Default replication factor when creating topics

<a id="nestedatt--sink--kafka--topic_options--config"></a>
### Nested Schema for `sink.kafka.topic_options.config`

Required:

- `key` (String) Property key
- `value` (String, Sensitive) Property value




<a id="nestedatt--sink--motherduck"></a>
### Nested Schema for `sink.motherduck`

Required:

- `connection` (Attributes) Connection to the target DuckDB instance (see [below for nested schema](#nestedatt--sink--motherduck--connection))
- `target_database` (String) Database to write into

Optional:

- `enable_primary_keys` (Boolean) Create primary key constraints on target tables
- `history_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--motherduck--history_mode))
- `max_snapshot_concurrency` (Number) Maximum number of tables to snapshot in parallel. 0 means no limit.
- `merge_schedule` (Attributes) (see [below for nested schema](#nestedatt--sink--motherduck--merge_schedule))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--motherduck--migration_strategy))
- `preserve_source_nullability` (Boolean) Preserve NOT NULL constraints from the source schema
- `target_schema` (String) Override the target schema for all tables. When unset, each table keeps its source schema.
- `use_transactions` (Boolean) Wrap CDC batches in a multi table transaction

<a id="nestedatt--sink--motherduck--connection"></a>
### Nested Schema for `sink.motherduck.connection`

Optional:

- `pg` (Attributes) MotherDuck Postgres endpoint (https://motherduck.com/docs/sql-reference/postgres-endpoint/) (see [below for nested schema](#nestedatt--sink--motherduck--connection--pg))
- `quack` (Attributes) Quack binary protocol over HTTP (https://duckdb.org/quack/) (see [below for nested schema](#nestedatt--sink--motherduck--connection--quack))

<a id="nestedatt--sink--motherduck--connection--pg"></a>
### Nested Schema for `sink.motherduck.connection.pg`

Required:

- `database` (String) Name of the database to connect to
- `host` (String) Database server hostname or IP address ("localhost" or "mydb.123456789012.us-east-1.rds.amazonaws.com")
- `password` (String, Sensitive) Password for database authentication
- `user` (String) Username for database authentication

Optional:

- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `operation_lock_timeout_seconds` (Number) Enables fail-fast behavior for data operations (COPY, INSERT, MERGE) by setting a `lock_timeout`. This prevents operations from waiting indefinitely when tables are locked by either long running transactions, DDL or Maintenance operations. Disabled by default, operations wait indefinitely. Set to a non-zero value (e.g., '60') to let operations fail-fast. https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-LOCK-TIMEOUT
- `port` (Number) Port number for the PostgreSQL server
- `ssl_cert` (String, Sensitive) Client's SSL certificate content
- `ssl_key` (String, Sensitive) Client's private SSL key content
- `ssl_mode` (String)
- `ssl_root_cert` (String, Sensitive) SSL root certificate content for server verification
- `tunnel` (Attributes) (see [below for nested schema](#nestedatt--sink--motherduck--connection--pg--tunnel))

<a id="nestedatt--sink--motherduck--connection--pg--tunnel"></a>
### Nested Schema for `sink.motherduck.connection.pg.tunnel`

Optional:

- `ssh` (Attributes) Tunnel through an SSH bastion host (see [below for nested schema](#nestedatt--sink--motherduck--connection--pg--tunnel--ssh))

<a id="nestedatt--sink--motherduck--connection--pg--tunnel--ssh"></a>
### Nested Schema for `sink.motherduck.connection.pg.tunnel.ssh`

Required:

- `auth` (Attributes) How to authenticate against the bastion (see [below for nested schema](#nestedatt--sink--motherduck--connection--pg--tunnel--ssh--auth))
- `bastion_host` (String) Hostname or IP of the SSH bastion server
- `user` (String) SSH username on the bastion server

Optional:

- `bastion_alternates` (List of String) Fallback bastion hostnames, tried in order if the primary is unreachable
- `bastion_port` (Number) SSH port on the bastion server

<a id="nestedatt--sink--motherduck--connection--pg--tunnel--ssh--auth"></a>
### Nested Schema for `sink.motherduck.connection.pg.tunnel.ssh.auth`

Optional:

- `bring_your_own_key` (Attributes) Paste your own private key (see [below for nested schema](#nestedatt--sink--motherduck--connection--pg--tunnel--ssh--auth--bring_your_own_key))
- `generated_key` (Attributes) Supermetal generates the keypair; you install the public key on the bastion (see [below for nested schema](#nestedatt--sink--motherduck--connection--pg--tunnel--ssh--auth--generated_key))

<a id="nestedatt--sink--motherduck--connection--pg--tunnel--ssh--auth--bring_your_own_key"></a>
### Nested Schema for `sink.motherduck.connection.pg.tunnel.ssh.auth.bring_your_own_key`

Required:

- `private_key` (String, Sensitive) OpenSSH-encoded private key


<a id="nestedatt--sink--motherduck--connection--pg--tunnel--ssh--auth--generated_key"></a>
### Nested Schema for `sink.motherduck.connection.pg.tunnel.ssh.auth.generated_key`

Required:

- `private_key` (String, Sensitive) Private key (managed by Supermetal)
- `public_key` (String) Public key — add this line to ~/.ssh/authorized_keys on your bastion






<a id="nestedatt--sink--motherduck--connection--quack"></a>
### Nested Schema for `sink.motherduck.connection.quack`

Required:

- `url` (String) URL of the Quack endpoint (e.g. "http://localhost:9494")

Optional:

- `ssl` (Boolean) Verify the server's SSL certificate
- `token` (String, Sensitive) Authentication token



<a id="nestedatt--sink--motherduck--history_mode"></a>
### Nested Schema for `sink.motherduck.history_mode`

Optional:

- `append` (Attributes) Write events to a parallel table (see [below for nested schema](#nestedatt--sink--motherduck--history_mode--append))

<a id="nestedatt--sink--motherduck--history_mode--append"></a>
### Nested Schema for `sink.motherduck.history_mode.append`

Optional:

- `suffix` (String) Suffix appended to the source table name to form the history table name, for example `_history` produces `orders_history`
- `table_selection` (String)



<a id="nestedatt--sink--motherduck--merge_schedule"></a>
### Nested Schema for `sink.motherduck.merge_schedule`

Optional:

- `off_peak_flush_interval_ms` (Number) Merge interval outside the peak window, in milliseconds
- `peak_flush_interval_ms` (Number) Merge interval during the peak window, in milliseconds
- `peak_window` (Attributes) (see [below for nested schema](#nestedatt--sink--motherduck--merge_schedule--peak_window))

<a id="nestedatt--sink--motherduck--merge_schedule--peak_window"></a>
### Nested Schema for `sink.motherduck.merge_schedule.peak_window`

Required:

- `ends_at` (Attributes) Schedule that ends the peak window (see [below for nested schema](#nestedatt--sink--motherduck--merge_schedule--peak_window--ends_at))
- `starts_at` (Attributes) Schedule that starts the peak window (see [below for nested schema](#nestedatt--sink--motherduck--merge_schedule--peak_window--starts_at))

<a id="nestedatt--sink--motherduck--merge_schedule--peak_window--ends_at"></a>
### Nested Schema for `sink.motherduck.merge_schedule.peak_window.ends_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--sink--motherduck--merge_schedule--peak_window--starts_at"></a>
### Nested Schema for `sink.motherduck.merge_schedule.peak_window.starts_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.




<a id="nestedatt--sink--motherduck--migration_strategy"></a>
### Nested Schema for `sink.motherduck.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)



<a id="nestedatt--sink--mysql"></a>
### Nested Schema for `sink.mysql`

Required:

- `host` (String) MySQL or MariaDB server hostname or IP address ("database.example.com" or "192.168.0.10")

Optional:

- `database` (String) Name of the database to connect to (if not specified, will discover all accessible databases)
- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--mysql--migration_strategy))
- `password` (String, Sensitive) MySQL or MariaDB password for authentication
- `port` (Number) Port number for the MySQL or MariaDB server
- `ssl_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--mysql--ssl_mode))
- `target_database` (String) Destination database. When omitted, use the source schema or source database after naming transforms.
- `tunnel` (Attributes) (see [below for nested schema](#nestedatt--sink--mysql--tunnel))
- `type_conversion` (Attributes) (see [below for nested schema](#nestedatt--sink--mysql--type_conversion))
- `user` (String) MySQL or MariaDB username for authentication

<a id="nestedatt--sink--mysql--migration_strategy"></a>
### Nested Schema for `sink.mysql.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--sink--mysql--ssl_mode"></a>
### Nested Schema for `sink.mysql.ssl_mode`

Optional:

- `disable` (Attributes) Disable SSL encryption for the connection (see [below for nested schema](#nestedatt--sink--mysql--ssl_mode--disable))
- `require` (Attributes) Require SSL encryption but do not verify the server certificate (see [below for nested schema](#nestedatt--sink--mysql--ssl_mode--require))
- `verify_ca` (Attributes) Require SSL encryption and verify the server certificate against the CA (see [below for nested schema](#nestedatt--sink--mysql--ssl_mode--verify_ca))
- `verify_identity` (Attributes) Require SSL encryption, verify the server certificate, and verify the server hostname (see [below for nested schema](#nestedatt--sink--mysql--ssl_mode--verify_identity))

<a id="nestedatt--sink--mysql--ssl_mode--disable"></a>
### Nested Schema for `sink.mysql.ssl_mode.disable`


<a id="nestedatt--sink--mysql--ssl_mode--require"></a>
### Nested Schema for `sink.mysql.ssl_mode.require`


<a id="nestedatt--sink--mysql--ssl_mode--verify_ca"></a>
### Nested Schema for `sink.mysql.ssl_mode.verify_ca`

Optional:

- `ca_file` (String, Sensitive) CA certificate content for verifying the server's SSL certificate


<a id="nestedatt--sink--mysql--ssl_mode--verify_identity"></a>
### Nested Schema for `sink.mysql.ssl_mode.verify_identity`

Optional:

- `ca_file` (String, Sensitive) CA certificate content for verifying the server's SSL certificate and hostname



<a id="nestedatt--sink--mysql--tunnel"></a>
### Nested Schema for `sink.mysql.tunnel`

Optional:

- `ssh` (Attributes) Tunnel through an SSH bastion host (see [below for nested schema](#nestedatt--sink--mysql--tunnel--ssh))

<a id="nestedatt--sink--mysql--tunnel--ssh"></a>
### Nested Schema for `sink.mysql.tunnel.ssh`

Required:

- `auth` (Attributes) How to authenticate against the bastion (see [below for nested schema](#nestedatt--sink--mysql--tunnel--ssh--auth))
- `bastion_host` (String) Hostname or IP of the SSH bastion server
- `user` (String) SSH username on the bastion server

Optional:

- `bastion_alternates` (List of String) Fallback bastion hostnames, tried in order if the primary is unreachable
- `bastion_port` (Number) SSH port on the bastion server

<a id="nestedatt--sink--mysql--tunnel--ssh--auth"></a>
### Nested Schema for `sink.mysql.tunnel.ssh.auth`

Optional:

- `bring_your_own_key` (Attributes) Paste your own private key (see [below for nested schema](#nestedatt--sink--mysql--tunnel--ssh--auth--bring_your_own_key))
- `generated_key` (Attributes) Supermetal generates the keypair; you install the public key on the bastion (see [below for nested schema](#nestedatt--sink--mysql--tunnel--ssh--auth--generated_key))

<a id="nestedatt--sink--mysql--tunnel--ssh--auth--bring_your_own_key"></a>
### Nested Schema for `sink.mysql.tunnel.ssh.auth.bring_your_own_key`

Required:

- `private_key` (String, Sensitive) OpenSSH-encoded private key


<a id="nestedatt--sink--mysql--tunnel--ssh--auth--generated_key"></a>
### Nested Schema for `sink.mysql.tunnel.ssh.auth.generated_key`

Required:

- `private_key` (String, Sensitive) Private key (managed by Supermetal)
- `public_key` (String) Public key — add this line to ~/.ssh/authorized_keys on your bastion





<a id="nestedatt--sink--mysql--type_conversion"></a>
### Nested Schema for `sink.mysql.type_conversion`

Optional:

- `nanosecond` (Attributes) (see [below for nested schema](#nestedatt--sink--mysql--type_conversion--nanosecond))
- `numeric` (Attributes) (see [below for nested schema](#nestedatt--sink--mysql--type_conversion--numeric))

<a id="nestedatt--sink--mysql--type_conversion--nanosecond"></a>
### Nested Schema for `sink.mysql.type_conversion.nanosecond`

Optional:

- `mode` (String)


<a id="nestedatt--sink--mysql--type_conversion--numeric"></a>
### Nested Schema for `sink.mysql.type_conversion.numeric`

Optional:

- `mode` (String)
- `precision` (Number) Target decimal precision (Decimal mode only)
- `scale` (Number) Target decimal scale, 0 through precision (Decimal mode only)




<a id="nestedatt--sink--postgres"></a>
### Nested Schema for `sink.postgres`

Required:

- `database` (String) Name of the database to connect to
- `host` (String) Database server hostname or IP address ("localhost" or "mydb.123456789012.us-east-1.rds.amazonaws.com")
- `password` (String, Sensitive) Password for database authentication
- `user` (String) Username for database authentication

Optional:

- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `merge_schedule` (Attributes) (see [below for nested schema](#nestedatt--sink--postgres--merge_schedule))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--postgres--migration_strategy))
- `operation_lock_timeout_seconds` (Number) Enables fail-fast behavior for data operations (COPY, INSERT, MERGE) by setting a `lock_timeout`. This prevents operations from waiting indefinitely when tables are locked by either long running transactions, DDL or Maintenance operations. Disabled by default, operations wait indefinitely. Set to a non-zero value (e.g., '60') to let operations fail-fast. https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-LOCK-TIMEOUT
- `port` (Number) Port number for the PostgreSQL server
- `ssl_cert` (String, Sensitive) Client's SSL certificate content
- `ssl_key` (String, Sensitive) Client's private SSL key content
- `ssl_mode` (String) SSL connection mode for the PostgreSQL server
- `ssl_root_cert` (String, Sensitive) SSL root certificate content for server verification
- `target_schema` (String) Target schema name within the database
- `tunnel` (Attributes) (see [below for nested schema](#nestedatt--sink--postgres--tunnel))

<a id="nestedatt--sink--postgres--merge_schedule"></a>
### Nested Schema for `sink.postgres.merge_schedule`

Optional:

- `off_peak_flush_interval_ms` (Number) Merge interval outside the peak window, in milliseconds
- `peak_flush_interval_ms` (Number) Merge interval during the peak window, in milliseconds
- `peak_window` (Attributes) (see [below for nested schema](#nestedatt--sink--postgres--merge_schedule--peak_window))

<a id="nestedatt--sink--postgres--merge_schedule--peak_window"></a>
### Nested Schema for `sink.postgres.merge_schedule.peak_window`

Required:

- `ends_at` (Attributes) Schedule that ends the peak window (see [below for nested schema](#nestedatt--sink--postgres--merge_schedule--peak_window--ends_at))
- `starts_at` (Attributes) Schedule that starts the peak window (see [below for nested schema](#nestedatt--sink--postgres--merge_schedule--peak_window--starts_at))

<a id="nestedatt--sink--postgres--merge_schedule--peak_window--ends_at"></a>
### Nested Schema for `sink.postgres.merge_schedule.peak_window.ends_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--sink--postgres--merge_schedule--peak_window--starts_at"></a>
### Nested Schema for `sink.postgres.merge_schedule.peak_window.starts_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.




<a id="nestedatt--sink--postgres--migration_strategy"></a>
### Nested Schema for `sink.postgres.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--sink--postgres--tunnel"></a>
### Nested Schema for `sink.postgres.tunnel`

Optional:

- `ssh` (Attributes) Tunnel through an SSH bastion host (see [below for nested schema](#nestedatt--sink--postgres--tunnel--ssh))

<a id="nestedatt--sink--postgres--tunnel--ssh"></a>
### Nested Schema for `sink.postgres.tunnel.ssh`

Required:

- `auth` (Attributes) How to authenticate against the bastion (see [below for nested schema](#nestedatt--sink--postgres--tunnel--ssh--auth))
- `bastion_host` (String) Hostname or IP of the SSH bastion server
- `user` (String) SSH username on the bastion server

Optional:

- `bastion_alternates` (List of String) Fallback bastion hostnames, tried in order if the primary is unreachable
- `bastion_port` (Number) SSH port on the bastion server

<a id="nestedatt--sink--postgres--tunnel--ssh--auth"></a>
### Nested Schema for `sink.postgres.tunnel.ssh.auth`

Optional:

- `bring_your_own_key` (Attributes) Paste your own private key (see [below for nested schema](#nestedatt--sink--postgres--tunnel--ssh--auth--bring_your_own_key))
- `generated_key` (Attributes) Supermetal generates the keypair; you install the public key on the bastion (see [below for nested schema](#nestedatt--sink--postgres--tunnel--ssh--auth--generated_key))

<a id="nestedatt--sink--postgres--tunnel--ssh--auth--bring_your_own_key"></a>
### Nested Schema for `sink.postgres.tunnel.ssh.auth.bring_your_own_key`

Required:

- `private_key` (String, Sensitive) OpenSSH-encoded private key


<a id="nestedatt--sink--postgres--tunnel--ssh--auth--generated_key"></a>
### Nested Schema for `sink.postgres.tunnel.ssh.auth.generated_key`

Required:

- `private_key` (String, Sensitive) Private key (managed by Supermetal)
- `public_key` (String) Public key — add this line to ~/.ssh/authorized_keys on your bastion






<a id="nestedatt--sink--redshift"></a>
### Nested Schema for `sink.redshift`

Required:

- `auth` (Attributes) Authentication method and its credentials (see [below for nested schema](#nestedatt--sink--redshift--auth))
- `database` (String) Name of the database to connect to
- `host` (String) Cluster endpoint hostname ("mycluster.abc123xyz.us-east-1.redshift.amazonaws.com")
- `user` (String) Username for database authentication

Optional:

- `history_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--redshift--history_mode))
- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for a default matched to the cluster's query concurrency)
- `merge_schedule` (Attributes) (see [below for nested schema](#nestedatt--sink--redshift--merge_schedule))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--redshift--migration_strategy))
- `port` (Number) Port number for the Redshift cluster
- `sort_dist_keys` (Boolean) Set the distribution key and sort key from the primary key when creating tables. Changing table layout later requires a table rewrite. Tables created ahead of time keep their own layout.
- `ssl_mode` (String) SSL connection mode for the Redshift cluster
- `ssl_root_cert` (String, Sensitive) SSL root certificate content for server verification
- `target_schema` (String) Target schema name within the database
- `tunnel` (Attributes) (see [below for nested schema](#nestedatt--sink--redshift--tunnel))
- `use_transactions` (Boolean) Enable transactional DML (disabled by default)

<a id="nestedatt--sink--redshift--auth"></a>
### Nested Schema for `sink.redshift.auth`

Optional:

- `iam_credentials` (Attributes) IAM authentication with temporary database credentials (see [below for nested schema](#nestedatt--sink--redshift--auth--iam_credentials))
- `password` (Attributes) Password-based authentication (see [below for nested schema](#nestedatt--sink--redshift--auth--password))

<a id="nestedatt--sink--redshift--auth--iam_credentials"></a>
### Nested Schema for `sink.redshift.auth.iam_credentials`

Optional:

- `access_key_id` (String, Sensitive) AWS access key ID. Leave unset to use the instance role or environment credentials.
- `auto_create` (Boolean) Create the database user if it does not exist. Requires the redshift:CreateClusterUser permission.
- `cluster_identifier` (String) Cluster identifier. Leave unset to derive it from the endpoint hostname.
- `region` (String) AWS region of the cluster. Leave unset to derive it from the endpoint hostname.
- `secret_access_key` (String, Sensitive) AWS secret access key
- `session_token` (String, Sensitive) AWS session token for temporary credentials


<a id="nestedatt--sink--redshift--auth--password"></a>
### Nested Schema for `sink.redshift.auth.password`

Required:

- `password` (String, Sensitive) Password for database authentication



<a id="nestedatt--sink--redshift--history_mode"></a>
### Nested Schema for `sink.redshift.history_mode`

Optional:

- `append` (Attributes) Write events to a parallel table (see [below for nested schema](#nestedatt--sink--redshift--history_mode--append))

<a id="nestedatt--sink--redshift--history_mode--append"></a>
### Nested Schema for `sink.redshift.history_mode.append`

Optional:

- `suffix` (String) Suffix appended to the source table name to form the history table name, for example `_history` produces `orders_history`
- `table_selection` (String)



<a id="nestedatt--sink--redshift--merge_schedule"></a>
### Nested Schema for `sink.redshift.merge_schedule`

Optional:

- `off_peak_flush_interval_ms` (Number) Merge interval outside the peak window, in milliseconds
- `peak_flush_interval_ms` (Number) Merge interval during the peak window, in milliseconds
- `peak_window` (Attributes) (see [below for nested schema](#nestedatt--sink--redshift--merge_schedule--peak_window))

<a id="nestedatt--sink--redshift--merge_schedule--peak_window"></a>
### Nested Schema for `sink.redshift.merge_schedule.peak_window`

Required:

- `ends_at` (Attributes) Schedule that ends the peak window (see [below for nested schema](#nestedatt--sink--redshift--merge_schedule--peak_window--ends_at))
- `starts_at` (Attributes) Schedule that starts the peak window (see [below for nested schema](#nestedatt--sink--redshift--merge_schedule--peak_window--starts_at))

<a id="nestedatt--sink--redshift--merge_schedule--peak_window--ends_at"></a>
### Nested Schema for `sink.redshift.merge_schedule.peak_window.ends_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--sink--redshift--merge_schedule--peak_window--starts_at"></a>
### Nested Schema for `sink.redshift.merge_schedule.peak_window.starts_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.




<a id="nestedatt--sink--redshift--migration_strategy"></a>
### Nested Schema for `sink.redshift.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--sink--redshift--tunnel"></a>
### Nested Schema for `sink.redshift.tunnel`

Optional:

- `ssh` (Attributes) Tunnel through an SSH bastion host (see [below for nested schema](#nestedatt--sink--redshift--tunnel--ssh))

<a id="nestedatt--sink--redshift--tunnel--ssh"></a>
### Nested Schema for `sink.redshift.tunnel.ssh`

Required:

- `auth` (Attributes) How to authenticate against the bastion (see [below for nested schema](#nestedatt--sink--redshift--tunnel--ssh--auth))
- `bastion_host` (String) Hostname or IP of the SSH bastion server
- `user` (String) SSH username on the bastion server

Optional:

- `bastion_alternates` (List of String) Fallback bastion hostnames, tried in order if the primary is unreachable
- `bastion_port` (Number) SSH port on the bastion server

<a id="nestedatt--sink--redshift--tunnel--ssh--auth"></a>
### Nested Schema for `sink.redshift.tunnel.ssh.auth`

Optional:

- `bring_your_own_key` (Attributes) Paste your own private key (see [below for nested schema](#nestedatt--sink--redshift--tunnel--ssh--auth--bring_your_own_key))
- `generated_key` (Attributes) Supermetal generates the keypair; you install the public key on the bastion (see [below for nested schema](#nestedatt--sink--redshift--tunnel--ssh--auth--generated_key))

<a id="nestedatt--sink--redshift--tunnel--ssh--auth--bring_your_own_key"></a>
### Nested Schema for `sink.redshift.tunnel.ssh.auth.bring_your_own_key`

Required:

- `private_key` (String, Sensitive) OpenSSH-encoded private key


<a id="nestedatt--sink--redshift--tunnel--ssh--auth--generated_key"></a>
### Nested Schema for `sink.redshift.tunnel.ssh.auth.generated_key`

Required:

- `private_key` (String, Sensitive) Private key (managed by Supermetal)
- `public_key` (String) Public key — add this line to ~/.ssh/authorized_keys on your bastion






<a id="nestedatt--sink--snowflake"></a>
### Nested Schema for `sink.snowflake`

Required:

- `account_identifier` (String) Snowflake account identifier ("myorg-account123")
- `auth` (Attributes) Authentication method and its credentials (see [below for nested schema](#nestedatt--sink--snowflake--auth))
- `target_database` (String) Name of the target database within Snowflake where data will be written
- `user` (String) Snowflake username for login
- `warehouse` (String) Name of the Snowflake virtual warehouse to use

Optional:

- `history_mode` (Attributes) (see [below for nested schema](#nestedatt--sink--snowflake--history_mode))
- `max_snapshot_concurrency` (Number) Maximum concurrent snapshot loads per connector. Zero allows unlimited loads. Set a positive limit if Snowflake returns 503 errors.
- `merge_schedule` (Attributes) (see [below for nested schema](#nestedatt--sink--snowflake--merge_schedule))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--sink--snowflake--migration_strategy))
- `role` (String) Snowflake role to use after establishing the connection
- `storage_integration` (String) Storage integration Snowflake uses to read the buffer. Required for Google Cloud Storage buffers and accounts that require integrations. The name is case sensitive
- `target_schema` (String) Target schema name within the specified target database
- `use_transactions` (Boolean) Enable transactional DML (disabled by default)

<a id="nestedatt--sink--snowflake--auth"></a>
### Nested Schema for `sink.snowflake.auth`

Optional:

- `key_pair` (Attributes) Key pair authentication (see [below for nested schema](#nestedatt--sink--snowflake--auth--key_pair))
- `password` (Attributes) Password-based authentication (see [below for nested schema](#nestedatt--sink--snowflake--auth--password))

<a id="nestedatt--sink--snowflake--auth--key_pair"></a>
### Nested Schema for `sink.snowflake.auth.key_pair`

Required:

- `private_key_pem` (String, Sensitive) Private key content in PEM format ("-----BEGIN ENCRYPTED PRIVATE KEY-----")

Optional:

- `private_key_password` (String, Sensitive) Passphrase to decrypt the private key (if it's encrypted)


<a id="nestedatt--sink--snowflake--auth--password"></a>
### Nested Schema for `sink.snowflake.auth.password`

Required:

- `password` (String, Sensitive) User's password for authentication



<a id="nestedatt--sink--snowflake--history_mode"></a>
### Nested Schema for `sink.snowflake.history_mode`

Optional:

- `append` (Attributes) Write events to a parallel table (see [below for nested schema](#nestedatt--sink--snowflake--history_mode--append))

<a id="nestedatt--sink--snowflake--history_mode--append"></a>
### Nested Schema for `sink.snowflake.history_mode.append`

Optional:

- `suffix` (String) Suffix appended to the source table name to form the history table name, for example `_history` produces `orders_history`
- `table_selection` (String)



<a id="nestedatt--sink--snowflake--merge_schedule"></a>
### Nested Schema for `sink.snowflake.merge_schedule`

Optional:

- `off_peak_flush_interval_ms` (Number) Merge interval outside the peak window, in milliseconds
- `peak_flush_interval_ms` (Number) Merge interval during the peak window, in milliseconds
- `peak_window` (Attributes) (see [below for nested schema](#nestedatt--sink--snowflake--merge_schedule--peak_window))

<a id="nestedatt--sink--snowflake--merge_schedule--peak_window"></a>
### Nested Schema for `sink.snowflake.merge_schedule.peak_window`

Required:

- `ends_at` (Attributes) Schedule that ends the peak window (see [below for nested schema](#nestedatt--sink--snowflake--merge_schedule--peak_window--ends_at))
- `starts_at` (Attributes) Schedule that starts the peak window (see [below for nested schema](#nestedatt--sink--snowflake--merge_schedule--peak_window--starts_at))

<a id="nestedatt--sink--snowflake--merge_schedule--peak_window--ends_at"></a>
### Nested Schema for `sink.snowflake.merge_schedule.peak_window.ends_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--sink--snowflake--merge_schedule--peak_window--starts_at"></a>
### Nested Schema for `sink.snowflake.merge_schedule.peak_window.starts_at`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.




<a id="nestedatt--sink--snowflake--migration_strategy"></a>
### Nested Schema for `sink.snowflake.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)



<a id="nestedatt--sink--webhook"></a>
### Nested Schema for `sink.webhook`

Required:

- `format` (Attributes) Message format (Debezium or Supermetal) (see [below for nested schema](#nestedatt--sink--webhook--format))
- `url` (String) Base endpoint URL

Optional:

- `auth` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--auth))
- `batch` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--batch))
- `compression` (String) Request body compression
- `headers` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--headers))
- `path_template` (String) Path template appended to URL. Supports {schema} and {table} placeholders.
- `rate_limit` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--rate_limit))
- `request_timeout_ms` (Number) Request timeout in milliseconds
- `retry` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--retry))

<a id="nestedatt--sink--webhook--format"></a>
### Nested Schema for `sink.webhook.format`

Optional:

- `debezium` (Attributes) Debezium-compatible message format (see [below for nested schema](#nestedatt--sink--webhook--format--debezium))
- `supermetal` (Attributes) Supermetal native message format (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal))

<a id="nestedatt--sink--webhook--format--debezium"></a>
### Nested Schema for `sink.webhook.format.debezium`

Required:

- `format_config` (Attributes) Base format configuration shared by all formats (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config))

Optional:

- `data_types` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--data_types))
- `emit_tx_metadata` (Boolean) Emit Debezium-style transaction metadata control events. Maps to Debezium's `provide.transaction.metadata`.
- `headers` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--headers))
- `include_before` (Boolean) Include "before" field in update/delete payloads
- `skipped_operations` (String) Comma-separated list of operation types to skip emitting. Valid values: c (create/insert), u (update), d (delete), t (truncate), none (skip nothing). Maps to Debezium's `skipped.operations`.
- `tombstones_on_delete` (Boolean) Whether a delete event is followed by a tombstone event. Maps to Debezium's `tombstones.on.delete`.
- `tx_metadata_topic` (String) Name of the transaction metadata topic (joined with the connector/topic prefix). Maps to Debezium's `topic.transaction`.

<a id="nestedatt--sink--webhook--format--debezium--format_config"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config`

Required:

- `value_serde` (Attributes) Serialization format for the message payload (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde))

Optional:

- `key_serde` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde))

<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde`

Optional:

- `avro` (Attributes) Avro message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--avro))
- `json` (Attributes) JSON message format (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--json))
- `protobuf` (Attributes) Protobuf message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--protobuf))

<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--avro"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.avro`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Avro serialization/deserialization (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--avro--schema_registry))

<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--avro--schema_registry"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.avro.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--avro--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--avro--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--avro--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.avro.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--avro--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.avro.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--json"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.json`

Optional:

- `options` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--json--options))
- `schema_registry` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--json--schema_registry))

<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--json--options"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.json.options`

Optional:

- `embed_schema_in_message` (Boolean) Include schema in message payloads (only applies if no schema registry is configured)


<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--json--schema_registry"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.json.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--json--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--json--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--json--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.json.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--json--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.json.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--protobuf"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.protobuf`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Protobuf serialization/deserialization (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--protobuf--schema_registry))

<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--protobuf--schema_registry"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.protobuf.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--protobuf--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--value_serde--protobuf--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--protobuf--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.protobuf.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--debezium--format_config--value_serde--protobuf--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.value_serde.protobuf.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication





<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde`

Optional:

- `avro` (Attributes) Avro message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--avro))
- `json` (Attributes) JSON message format (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--json))
- `protobuf` (Attributes) Protobuf message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--protobuf))

<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--avro"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.avro`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Avro serialization/deserialization (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--avro--schema_registry))

<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--avro--schema_registry"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.avro.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--avro--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--avro--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--avro--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.avro.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--avro--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.avro.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--json"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.json`

Optional:

- `options` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--json--options))
- `schema_registry` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--json--schema_registry))

<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--json--options"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.json.options`

Optional:

- `embed_schema_in_message` (Boolean) Include schema in message payloads (only applies if no schema registry is configured)


<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--json--schema_registry"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.json.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--json--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--json--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--json--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.json.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--json--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.json.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--protobuf"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.protobuf`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Protobuf serialization/deserialization (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--protobuf--schema_registry))

<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--protobuf--schema_registry"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.protobuf.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--protobuf--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--debezium--format_config--key_serde--protobuf--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--protobuf--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.protobuf.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--debezium--format_config--key_serde--protobuf--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.debezium.format_config.key_serde.protobuf.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication






<a id="nestedatt--sink--webhook--format--debezium--data_types"></a>
### Nested Schema for `sink.webhook.format.debezium.data_types`

Optional:

- `binary_handling_mode` (String)
- `decimal_handling_mode` (String)
- `time_precision_mode` (String)


<a id="nestedatt--sink--webhook--format--debezium--headers"></a>
### Nested Schema for `sink.webhook.format.debezium.headers`

Optional:

- `context` (Boolean) Include __debezium.context.* headers
- `db` (Boolean) Database name header
- `db_name` (String) Header name (default: "db")
- `op` (Boolean) Operation header (c, r, u, d)
- `op_name` (String) Header name (default: "op")
- `pk_update` (Boolean) Include __debezium.newkey/__debezium.oldkey headers
- `prefix` (String) Prefix for header names
- `schema` (Boolean) Schema name header
- `schema_name` (String) Header name (default: "schema")
- `source_name` (String) Header name (default: "source")
- `source_template` (String) Templated source header. Variables: {db}, {schema}, {table}
- `tbl` (Boolean) Table name header
- `tbl_name` (String) Header name (default: "table")



<a id="nestedatt--sink--webhook--format--supermetal"></a>
### Nested Schema for `sink.webhook.format.supermetal`

Required:

- `format_config` (Attributes) Base format configuration shared by all formats (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config))

Optional:

- `data_types` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--data_types))
- `tombstones_on_delete` (Boolean) Whether a delete event is followed by a tombstone event

<a id="nestedatt--sink--webhook--format--supermetal--format_config"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config`

Required:

- `value_serde` (Attributes) Serialization format for the message payload (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde))

Optional:

- `key_serde` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde`

Optional:

- `avro` (Attributes) Avro message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--avro))
- `json` (Attributes) JSON message format (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json))
- `protobuf` (Attributes) Protobuf message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--protobuf))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--avro"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.avro`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Avro serialization/deserialization (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--avro--schema_registry))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--avro--schema_registry"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.avro.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--avro--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--avro--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--avro--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.avro.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--avro--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.avro.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.json`

Optional:

- `options` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json--options))
- `schema_registry` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json--schema_registry))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json--options"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.json.options`

Optional:

- `embed_schema_in_message` (Boolean) Include schema in message payloads (only applies if no schema registry is configured)


<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json--schema_registry"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.json.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.json.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--json--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.json.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--protobuf"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.protobuf`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Protobuf serialization/deserialization (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--protobuf--schema_registry))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--protobuf--schema_registry"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.protobuf.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--protobuf--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--value_serde--protobuf--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--protobuf--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.protobuf.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--supermetal--format_config--value_serde--protobuf--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.value_serde.protobuf.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication





<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde`

Optional:

- `avro` (Attributes) Avro message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--avro))
- `json` (Attributes) JSON message format (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json))
- `protobuf` (Attributes) Protobuf message format (requires Schema Registry) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--protobuf))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--avro"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.avro`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Avro serialization/deserialization (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--avro--schema_registry))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--avro--schema_registry"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.avro.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--avro--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--avro--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--avro--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.avro.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--avro--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.avro.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.json`

Optional:

- `options` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json--options))
- `schema_registry` (Attributes) (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json--schema_registry))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json--options"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.json.options`

Optional:

- `embed_schema_in_message` (Boolean) Include schema in message payloads (only applies if no schema registry is configured)


<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json--schema_registry"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.json.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.json.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--json--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.json.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication




<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--protobuf"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.protobuf`

Required:

- `schema_registry` (Attributes) Schema Registry configuration for Protobuf serialization/deserialization (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--protobuf--schema_registry))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--protobuf--schema_registry"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.protobuf.schema_registry`

Optional:

- `apicurio` (Attributes) Apicurio Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--protobuf--schema_registry--apicurio))
- `confluent` (Attributes) Confluent Schema Registry (see [below for nested schema](#nestedatt--sink--webhook--format--supermetal--format_config--key_serde--protobuf--schema_registry--confluent))

<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--protobuf--schema_registry--apicurio"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.protobuf.schema_registry.apicurio`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication


<a id="nestedatt--sink--webhook--format--supermetal--format_config--key_serde--protobuf--schema_registry--confluent"></a>
### Nested Schema for `sink.webhook.format.supermetal.format_config.key_serde.protobuf.schema_registry.confluent`

Required:

- `url` (String) URL of the Schema Registry ("http://localhost:8081")

Optional:

- `password` (String, Sensitive) Password for Schema Registry basic authentication
- `username` (String) Username for Schema Registry basic authentication






<a id="nestedatt--sink--webhook--format--supermetal--data_types"></a>
### Nested Schema for `sink.webhook.format.supermetal.data_types`

Optional:

- `binary_encoding` (String)
- `decimal_encoding` (String)
- `timestamp_encoding` (String)




<a id="nestedatt--sink--webhook--auth"></a>
### Nested Schema for `sink.webhook.auth`

Optional:

- `basic` (Attributes) HTTP Basic authentication (see [below for nested schema](#nestedatt--sink--webhook--auth--basic))
- `bearer` (Attributes) Bearer token (see [below for nested schema](#nestedatt--sink--webhook--auth--bearer))
- `header` (Attributes) Custom header (e.g., X-API-Key) (see [below for nested schema](#nestedatt--sink--webhook--auth--header))

<a id="nestedatt--sink--webhook--auth--basic"></a>
### Nested Schema for `sink.webhook.auth.basic`

Required:

- `password` (String, Sensitive) Password
- `username` (String) Username


<a id="nestedatt--sink--webhook--auth--bearer"></a>
### Nested Schema for `sink.webhook.auth.bearer`

Required:

- `token` (String, Sensitive) Bearer token value


<a id="nestedatt--sink--webhook--auth--header"></a>
### Nested Schema for `sink.webhook.auth.header`

Required:

- `name` (String) Header name
- `value` (String, Sensitive) Header value (treated as a secret since it carries credentials)



<a id="nestedatt--sink--webhook--batch"></a>
### Nested Schema for `sink.webhook.batch`

Optional:

- `max_batch_size` (Number) Maximum messages per request (0 = unlimited)
- `max_payload_bytes` (Number) Maximum payload size in bytes per request


<a id="nestedatt--sink--webhook--headers"></a>
### Nested Schema for `sink.webhook.headers`

Optional:

- `idempotency_key` (Boolean) Include idempotency key header
- `idempotency_key_header` (String) Header name for idempotency key
- `source_schema` (Boolean) Include source schema header
- `source_schema_header` (String) Header name for source schema
- `source_table` (Boolean) Include source table header
- `source_table_header` (String) Header name for source table
- `static_` (Attributes Map) Additional static headers included in every request (see [below for nested schema](#nestedatt--sink--webhook--headers--static_))

<a id="nestedatt--sink--webhook--headers--static_"></a>
### Nested Schema for `sink.webhook.headers.static_`

Required:

- `value` (String, Sensitive) Header value



<a id="nestedatt--sink--webhook--rate_limit"></a>
### Nested Schema for `sink.webhook.rate_limit`

Optional:

- `max_bytes_per_second` (Number) Maximum bytes per second (0 = unlimited)
- `max_requests_per_second` (Number) Maximum requests per second (0 = unlimited)


<a id="nestedatt--sink--webhook--retry"></a>
### Nested Schema for `sink.webhook.retry`

Optional:

- `initial_backoff_ms` (Number) Initial delay between retries in milliseconds
- `max_backoff_ms` (Number) Maximum delay between retries in milliseconds
- `max_retries` (Number) Number of retry attempts (0 = unlimited)
- `max_retry_duration_ms` (Number) Maximum total retry duration in milliseconds (0 = unlimited)




<a id="nestedatt--source"></a>
### Nested Schema for `source`

Optional:

- `clickhouse` (Attributes) ClickHouse replication source (see [below for nested schema](#nestedatt--source--clickhouse))
- `db2` (Attributes) IBM Db2 for Linux, UNIX, and Windows with snapshot replication (see [below for nested schema](#nestedatt--source--db2))
- `dynamodb` (Attributes) DynamoDB replication source (see [below for nested schema](#nestedatt--source--dynamodb))
- `file_source` (Attributes) Ingest files from object stores (S3, GCS, Azure Blob) or filesystems (local, SFTP) (see [below for nested schema](#nestedatt--source--file_source))
- `mongo` (Attributes) MongoDB replication source (see [below for nested schema](#nestedatt--source--mongo))
- `mysql` (Attributes) MySQL or MariaDB replication source (see [below for nested schema](#nestedatt--source--mysql))
- `oracle` (Attributes) Oracle replication source (see [below for nested schema](#nestedatt--source--oracle))
- `postgres` (Attributes) PostgreSQL replication source (see [below for nested schema](#nestedatt--source--postgres))
- `sqlserver` (Attributes) SQL Server replication source (see [below for nested schema](#nestedatt--source--sqlserver))

<a id="nestedatt--source--clickhouse"></a>
### Nested Schema for `source.clickhouse`

Required:

- `http_url` (String) HTTP(S) URL of the ClickHouse server ("http://localhost:8123" or "https://<instance_id>.<region>.aws.clickhouse.cloud:8443")
- `source_database` (String) Name of the database in ClickHouse to replicate from

Optional:

- `catalog` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog))
- `include_system_columns` (Boolean) Include `_sm_version`, `_sm_deleted`, and `_sm_synced_at` columns managed by Supermetal in replicated tables
- `max_concurrent_export_processing_threads` (Number) Processing threads shared by exports on one physical source server. Defaults to 4. An export may use the full allowance while later exports on that server wait. Independent servers have separate allowances. Lower this for servers with limited memory.
- `max_concurrent_export_writers` (Number) Maximum concurrent export writers on one ClickHouse source server. Defaults to 16. More writers use more source memory. The measured supported ceiling is 32.
- `max_concurrent_exports` (Number) Maximum tables exported at once. Defaults to 2. Set to 0 to remove the table limit.
- `parquet_row_group_size_bytes` (Number) Maximum bytes per Parquet row group during snapshot export. Defaults to 64 MiB. Lower this to reduce encoder buffers.
- `password` (String, Sensitive) Password for ClickHouse authentication
- `ssl_client_cert_pem` (String, Sensitive) Client's SSL certificate content in PEM format, if client certificate authentication is required
- `ssl_client_key_pem` (String, Sensitive) Client's SSL private key content in PEM format (if separate from certificate)
- `ssl_root_cert` (String, Sensitive) SSL root certificate content to verify the server's certificate
- `ssl_verify` (Boolean) Verify the server's SSL certificate when using an HTTPS connection
- `user` (String) Username for ClickHouse authentication

<a id="nestedatt--source--clickhouse--catalog"></a>
### Nested Schema for `source.clickhouse.catalog`

Required:

- `name` (String)
- `schemas` (Attributes Map) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas))

Optional:

- `column_hashing` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--column_hashing))
- `default_action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--clickhouse--catalog--schemas"></a>
### Nested Schema for `source.clickhouse.catalog.schemas`

Required:

- `tables` (Attributes Map) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables))

Optional:

- `action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--clickhouse--catalog--schemas--tables"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables`

Optional:

- `action` (String)
- `columns` (Attributes Map) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--columns))
- `history_enabled` (Boolean) Include or exclude this table when history Table Selection is Catalog Opt In or Catalog Opt Out. Unset inherits the sink setting.
- `iceberg_partition_spec` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--migration_strategy))
- `on_mongo_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--on_mongo_type_conflict))
- `snapshot_filter` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--snapshot_filter))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--source_option))
- `target_option` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--target_option))
- `unlisted_action` (String)

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--columns"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.columns`

Optional:

- `action` (String)
- `hash` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--columns--hash))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--columns--source_option))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--columns--hash"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.columns.hash`

Optional:

- `hmac_sha256` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--columns--hash--hmac_sha256))
- `xxh3_128` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--columns--hash--xxh3_128))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--columns--hash--hmac_sha256"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.columns.hash.hmac_sha256`


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--columns--hash--xxh3_128"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.columns.hash.xxh3_128`



<a id="nestedatt--source--clickhouse--catalog--schemas--tables--columns--source_option"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.columns.source_option`

Optional:

- `mysql` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--columns--source_option--mysql))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--columns--source_option--mysql"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.columns.source_option.mysql`

Optional:

- `tinyint1_mode` (String)




<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec`

Required:

- `fields` (Attributes List) Partition fields, applied in order (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec.fields`

Required:

- `source_column` (String) Source column name
- `transform` (Attributes) Transform applied to the source column (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform))

Optional:

- `name` (String) Partition column name in Iceberg. Defaults to {source_column}_{transform} (e.g. created_at_day)

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec.fields.transform`

Optional:

- `bucket` (Attributes) Hash into a fixed number of buckets (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket))
- `day` (Attributes) Day of a date or timestamp (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day))
- `hour` (Attributes) Hour of a timestamp (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour))
- `identity` (Attributes) Source value, unchanged (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity))
- `month` (Attributes) Month of a date or timestamp (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month))
- `truncate` (Attributes) Truncate to a fixed width (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate))
- `year` (Attributes) Year of a date or timestamp (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec.fields.transform.bucket`

Optional:

- `num_buckets` (Number) Number of hash buckets


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec.fields.transform.day`


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec.fields.transform.hour`


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec.fields.transform.identity`


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec.fields.transform.month`


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec.fields.transform.truncate`

Optional:

- `width` (Number) Truncation width: characters for strings, bytes for binary, modulus for integers and decimals


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.iceberg_partition_spec.fields.transform.year`





<a id="nestedatt--source--clickhouse--catalog--schemas--tables--migration_strategy"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--on_mongo_type_conflict"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.on_mongo_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--on_mongo_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--on_mongo_type_conflict--widentostring))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--on_mongo_type_conflict--coerce"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.on_mongo_type_conflict.coerce`


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--on_mongo_type_conflict--widentostring"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.on_mongo_type_conflict.widentostring`



<a id="nestedatt--source--clickhouse--catalog--schemas--tables--snapshot_filter"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.snapshot_filter`

Optional:

- `string_filter` (Attributes) Raw predicate (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--snapshot_filter--string_filter))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--snapshot_filter--string_filter"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.snapshot_filter.string_filter`

Required:

- `predicate` (String) A SQL Server condition without the WHERE keyword



<a id="nestedatt--source--clickhouse--catalog--schemas--tables--source_option"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.source_option`

Optional:

- `file` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--source_option--file))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--source_option--file"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.source_option.file`

Optional:

- `primary_keys` (List of String) Primary key columns for this table. Rows are deduplicated by these keys, keeping the latest file. Leave empty to append.



<a id="nestedatt--source--clickhouse--catalog--schemas--tables--target_option"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.target_option`

Optional:

- `clickhouse` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--target_option--clickhouse))
- `file_sink` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--target_option--file_sink))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--target_option--clickhouse"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.target_option.clickhouse`

Optional:

- `order_by` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--target_option--clickhouse--order_by))
- `partitioning` (Attributes) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--target_option--clickhouse--partitioning))
- `sharding_key` (String) Sharding expression for this table. Defaults to a hash of its primary key, or rand() for a keyless table. Under Fivetran naming, use target column names

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--target_option--clickhouse--order_by"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.target_option.clickhouse.order_by`

Optional:

- `entries` (List of String) ORDER BY entries such as ["country", "created_at", "id"]. Replaces the default primary key ordering. Values must be immutable per row. Under Fivetran naming, use target column names.


<a id="nestedatt--source--clickhouse--catalog--schemas--tables--target_option--clickhouse--partitioning"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.target_option.clickhouse.partitioning`

Optional:

- `expression` (String) PARTITION BY expression such as toYYYYMM(created_at). Values must be immutable per row, or updates and deletes leave stale rows in old partitions. Under Fivetran naming, use target column names.



<a id="nestedatt--source--clickhouse--catalog--schemas--tables--target_option--file_sink"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.target_option.file_sink`

Required:

- `fields` (Attributes List) (see [below for nested schema](#nestedatt--source--clickhouse--catalog--schemas--tables--target_option--file_sink--fields))

<a id="nestedatt--source--clickhouse--catalog--schemas--tables--target_option--file_sink--fields"></a>
### Nested Schema for `source.clickhouse.catalog.schemas.tables.target_option.file_sink.fields`

Required:

- `source_column` (String) Source column used to create this partition.

Optional:

- `name` (String) Optional folder key. Defaults to the final column name plus the transform suffix.
- `transform` (String)






<a id="nestedatt--source--clickhouse--catalog--column_hashing"></a>
### Nested Schema for `source.clickhouse.catalog.column_hashing`

Optional:

- `shared_secret` (String, Sensitive) Shared secret for keyed hashes. Created automatically when left blank. Reuse the same secret to produce matching hashes across connectors.




<a id="nestedatt--source--db2"></a>
### Nested Schema for `source.db2`

Required:

- `database` (String) Database name
- `host` (String) Database server hostname or IP address ("localhost" or "mydb.123456789012.us-east-1.rds.amazonaws.com")
- `password` (String, Sensitive) Database user password
- `replication_type` (Attributes) Choose a replication type (see [below for nested schema](#nestedatt--source--db2--replication_type))
- `user` (String) Database user name. E.g. db2inst1

Optional:

- `catalog` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog))
- `keyless_table_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--db2--keyless_table_strategy))
- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `port` (Number) Database server port (default: 50000)
- `system_columns` (Attributes) (see [below for nested schema](#nestedatt--source--db2--system_columns))

<a id="nestedatt--source--db2--replication_type"></a>
### Nested Schema for `source.db2.replication_type`

Optional:

- `snapshot` (Attributes) Initial snapshot / backfill only (see [below for nested schema](#nestedatt--source--db2--replication_type--snapshot))

<a id="nestedatt--source--db2--replication_type--snapshot"></a>
### Nested Schema for `source.db2.replication_type.snapshot`

Optional:

- `max_text_size` (Number) The maximum size we are allocating for a field in a column holding text. This protects
against the driver not knowing a sensible upper bound or The schema not being sanitized.

Increase this value, if snapshots fail due to truncated values. Defaults to 10 MiB.



<a id="nestedatt--source--db2--catalog"></a>
### Nested Schema for `source.db2.catalog`

Required:

- `name` (String)
- `schemas` (Attributes Map) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas))

Optional:

- `column_hashing` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--column_hashing))
- `default_action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--db2--catalog--schemas"></a>
### Nested Schema for `source.db2.catalog.schemas`

Required:

- `tables` (Attributes Map) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables))

Optional:

- `action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--db2--catalog--schemas--tables"></a>
### Nested Schema for `source.db2.catalog.schemas.tables`

Optional:

- `action` (String)
- `columns` (Attributes Map) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--columns))
- `history_enabled` (Boolean) Include or exclude this table when history Table Selection is Catalog Opt In or Catalog Opt Out. Unset inherits the sink setting.
- `iceberg_partition_spec` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--migration_strategy))
- `on_mongo_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--on_mongo_type_conflict))
- `snapshot_filter` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--snapshot_filter))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--source_option))
- `target_option` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--target_option))
- `unlisted_action` (String)

<a id="nestedatt--source--db2--catalog--schemas--tables--columns"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.columns`

Optional:

- `action` (String)
- `hash` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--columns--hash))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--columns--source_option))

<a id="nestedatt--source--db2--catalog--schemas--tables--columns--hash"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.columns.hash`

Optional:

- `hmac_sha256` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--columns--hash--hmac_sha256))
- `xxh3_128` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--columns--hash--xxh3_128))

<a id="nestedatt--source--db2--catalog--schemas--tables--columns--hash--hmac_sha256"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.columns.hash.hmac_sha256`


<a id="nestedatt--source--db2--catalog--schemas--tables--columns--hash--xxh3_128"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.columns.hash.xxh3_128`



<a id="nestedatt--source--db2--catalog--schemas--tables--columns--source_option"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.columns.source_option`

Optional:

- `mysql` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--columns--source_option--mysql))

<a id="nestedatt--source--db2--catalog--schemas--tables--columns--source_option--mysql"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.columns.source_option.mysql`

Optional:

- `tinyint1_mode` (String)




<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec`

Required:

- `fields` (Attributes List) Partition fields, applied in order (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields))

<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec.fields`

Required:

- `source_column` (String) Source column name
- `transform` (Attributes) Transform applied to the source column (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform))

Optional:

- `name` (String) Partition column name in Iceberg. Defaults to {source_column}_{transform} (e.g. created_at_day)

<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec.fields.transform`

Optional:

- `bucket` (Attributes) Hash into a fixed number of buckets (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket))
- `day` (Attributes) Day of a date or timestamp (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day))
- `hour` (Attributes) Hour of a timestamp (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour))
- `identity` (Attributes) Source value, unchanged (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity))
- `month` (Attributes) Month of a date or timestamp (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month))
- `truncate` (Attributes) Truncate to a fixed width (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate))
- `year` (Attributes) Year of a date or timestamp (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year))

<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec.fields.transform.bucket`

Optional:

- `num_buckets` (Number) Number of hash buckets


<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec.fields.transform.day`


<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec.fields.transform.hour`


<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec.fields.transform.identity`


<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec.fields.transform.month`


<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec.fields.transform.truncate`

Optional:

- `width` (Number) Truncation width: characters for strings, bytes for binary, modulus for integers and decimals


<a id="nestedatt--source--db2--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.iceberg_partition_spec.fields.transform.year`





<a id="nestedatt--source--db2--catalog--schemas--tables--migration_strategy"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--source--db2--catalog--schemas--tables--on_mongo_type_conflict"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.on_mongo_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--on_mongo_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--on_mongo_type_conflict--widentostring))

<a id="nestedatt--source--db2--catalog--schemas--tables--on_mongo_type_conflict--coerce"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.on_mongo_type_conflict.coerce`


<a id="nestedatt--source--db2--catalog--schemas--tables--on_mongo_type_conflict--widentostring"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.on_mongo_type_conflict.widentostring`



<a id="nestedatt--source--db2--catalog--schemas--tables--snapshot_filter"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.snapshot_filter`

Optional:

- `string_filter` (Attributes) Raw predicate (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--snapshot_filter--string_filter))

<a id="nestedatt--source--db2--catalog--schemas--tables--snapshot_filter--string_filter"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.snapshot_filter.string_filter`

Required:

- `predicate` (String) A SQL Server condition without the WHERE keyword



<a id="nestedatt--source--db2--catalog--schemas--tables--source_option"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.source_option`

Optional:

- `file` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--source_option--file))

<a id="nestedatt--source--db2--catalog--schemas--tables--source_option--file"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.source_option.file`

Optional:

- `primary_keys` (List of String) Primary key columns for this table. Rows are deduplicated by these keys, keeping the latest file. Leave empty to append.



<a id="nestedatt--source--db2--catalog--schemas--tables--target_option"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.target_option`

Optional:

- `clickhouse` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--target_option--clickhouse))
- `file_sink` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--target_option--file_sink))

<a id="nestedatt--source--db2--catalog--schemas--tables--target_option--clickhouse"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.target_option.clickhouse`

Optional:

- `order_by` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--target_option--clickhouse--order_by))
- `partitioning` (Attributes) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--target_option--clickhouse--partitioning))
- `sharding_key` (String) Sharding expression for this table. Defaults to a hash of its primary key, or rand() for a keyless table. Under Fivetran naming, use target column names

<a id="nestedatt--source--db2--catalog--schemas--tables--target_option--clickhouse--order_by"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.target_option.clickhouse.order_by`

Optional:

- `entries` (List of String) ORDER BY entries such as ["country", "created_at", "id"]. Replaces the default primary key ordering. Values must be immutable per row. Under Fivetran naming, use target column names.


<a id="nestedatt--source--db2--catalog--schemas--tables--target_option--clickhouse--partitioning"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.target_option.clickhouse.partitioning`

Optional:

- `expression` (String) PARTITION BY expression such as toYYYYMM(created_at). Values must be immutable per row, or updates and deletes leave stale rows in old partitions. Under Fivetran naming, use target column names.



<a id="nestedatt--source--db2--catalog--schemas--tables--target_option--file_sink"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.target_option.file_sink`

Required:

- `fields` (Attributes List) (see [below for nested schema](#nestedatt--source--db2--catalog--schemas--tables--target_option--file_sink--fields))

<a id="nestedatt--source--db2--catalog--schemas--tables--target_option--file_sink--fields"></a>
### Nested Schema for `source.db2.catalog.schemas.tables.target_option.file_sink.fields`

Required:

- `source_column` (String) Source column used to create this partition.

Optional:

- `name` (String) Optional folder key. Defaults to the final column name plus the transform suffix.
- `transform` (String)






<a id="nestedatt--source--db2--catalog--column_hashing"></a>
### Nested Schema for `source.db2.catalog.column_hashing`

Optional:

- `shared_secret` (String, Sensitive) Shared secret for keyed hashes. Created automatically when left blank. Reuse the same secret to produce matching hashes across connectors.



<a id="nestedatt--source--db2--keyless_table_strategy"></a>
### Nested Schema for `source.db2.keyless_table_strategy`

Optional:

- `append_only` (Attributes) (see [below for nested schema](#nestedatt--source--db2--keyless_table_strategy--append_only))
- `dedup_by_row_hash` (Attributes) (see [below for nested schema](#nestedatt--source--db2--keyless_table_strategy--dedup_by_row_hash))

<a id="nestedatt--source--db2--keyless_table_strategy--append_only"></a>
### Nested Schema for `source.db2.keyless_table_strategy.append_only`


<a id="nestedatt--source--db2--keyless_table_strategy--dedup_by_row_hash"></a>
### Nested Schema for `source.db2.keyless_table_strategy.dedup_by_row_hash`



<a id="nestedatt--source--db2--system_columns"></a>
### Nested Schema for `source.db2.system_columns`

Optional:

- `lsn` (Attributes) (see [below for nested schema](#nestedatt--source--db2--system_columns--lsn))
- `op` (Attributes) (see [below for nested schema](#nestedatt--source--db2--system_columns--op))
- `source` (Attributes) (see [below for nested schema](#nestedatt--source--db2--system_columns--source))
- `synced_at` (Attributes) (see [below for nested schema](#nestedatt--source--db2--system_columns--synced_at))

<a id="nestedatt--source--db2--system_columns--lsn"></a>
### Nested Schema for `source.db2.system_columns.lsn`


<a id="nestedatt--source--db2--system_columns--op"></a>
### Nested Schema for `source.db2.system_columns.op`

Optional:

- `encoding` (String)
- `snapshot_as_read` (Boolean) Show snapshot rows as read (r/4/read) instead of insert


<a id="nestedatt--source--db2--system_columns--source"></a>
### Nested Schema for `source.db2.system_columns.source`


<a id="nestedatt--source--db2--system_columns--synced_at"></a>
### Nested Schema for `source.db2.system_columns.synced_at`




<a id="nestedatt--source--dynamodb"></a>
### Nested Schema for `source.dynamodb`

Required:

- `replication_type` (Attributes) Replication method (see [below for nested schema](#nestedatt--source--dynamodb--replication_type))

Optional:

- `access_key_id` (String, Sensitive) AWS access key ID (leave blank to use the default credential chain)
- `catalog` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog))
- `endpoint_url` (String) Custom endpoint URL
- `external_id` (String) External ID for the role, if required.
- `flatten_maps` (Boolean) Flatten nested maps into top level columns in schema mode or flattened JSON document keys in schemaless mode (address.city becomes address__city).
- `flatten_max_depth` (Number) Applies when Flatten Maps is on. Caps flattening at N nested map layers, and deeper maps stay as JSON. 0 means unlimited (default). Lists don't count toward depth.
- `iam_role_arn` (String) IAM role ARN to assume.
- `max_concurrent_exports` (Number) Maximum concurrent point in time export jobs. Set to 0 to use the default of 32. This limits export jobs, not snapshot ingestion tasks.
- `region` (String) AWS region. Leave blank to use the default AWS region chain.
- `s3_export` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--s3_export))
- `secret_access_key` (String, Sensitive) AWS secret access key
- `system_columns` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--system_columns))

<a id="nestedatt--source--dynamodb--replication_type"></a>
### Nested Schema for `source.dynamodb.replication_type`

Optional:

- `snapshot` (Attributes) Snapshot only (see [below for nested schema](#nestedatt--source--dynamodb--replication_type--snapshot))
- `streams` (Attributes) DynamoDB Streams (see [below for nested schema](#nestedatt--source--dynamodb--replication_type--streams))

<a id="nestedatt--source--dynamodb--replication_type--snapshot"></a>
### Nested Schema for `source.dynamodb.replication_type.snapshot`

Required:

- `schema_mode` (Attributes) How items are mapped to the target schema (see [below for nested schema](#nestedatt--source--dynamodb--replication_type--snapshot--schema_mode))

<a id="nestedatt--source--dynamodb--replication_type--snapshot--schema_mode"></a>
### Nested Schema for `source.dynamodb.replication_type.snapshot.schema_mode`

Optional:

- `schema_mode` (Attributes) Infer schema from items, creating typed columns per attribute (see [below for nested schema](#nestedatt--source--dynamodb--replication_type--snapshot--schema_mode--schema_mode))
- `schemaless_mode` (Attributes) Store entire items as JSON in a fixed schema (see [below for nested schema](#nestedatt--source--dynamodb--replication_type--snapshot--schema_mode--schemaless_mode))

<a id="nestedatt--source--dynamodb--replication_type--snapshot--schema_mode--schema_mode"></a>
### Nested Schema for `source.dynamodb.replication_type.snapshot.schema_mode.schema_mode`

Optional:

- `infer_typed_strings` (Boolean) Infer numeric and temporal types from string values


<a id="nestedatt--source--dynamodb--replication_type--snapshot--schema_mode--schemaless_mode"></a>
### Nested Schema for `source.dynamodb.replication_type.snapshot.schema_mode.schemaless_mode`




<a id="nestedatt--source--dynamodb--replication_type--streams"></a>
### Nested Schema for `source.dynamodb.replication_type.streams`

Required:

- `schema_mode` (Attributes) How items are mapped to the target schema (see [below for nested schema](#nestedatt--source--dynamodb--replication_type--streams--schema_mode))

Optional:

- `max_concurrent_get_records` (Number) Maximum concurrent DynamoDB Streams reads, including responses awaiting downstream durability. Set to 0 to use the default of 512. Higher values can reduce polling delay for tables with many shards but use more memory and network connections.
- `max_idle_poll_interval_seconds` (Number) Maximum polling interval in seconds after a shard has remained quiet for five minutes. Set to 0 to use the default of 10. Lower values reduce wake latency but increase billed GetRecords calls.

<a id="nestedatt--source--dynamodb--replication_type--streams--schema_mode"></a>
### Nested Schema for `source.dynamodb.replication_type.streams.schema_mode`

Optional:

- `schema_mode` (Attributes) Infer schema from items, creating typed columns per attribute (see [below for nested schema](#nestedatt--source--dynamodb--replication_type--streams--schema_mode--schema_mode))
- `schemaless_mode` (Attributes) Store entire items as JSON in a fixed schema (see [below for nested schema](#nestedatt--source--dynamodb--replication_type--streams--schema_mode--schemaless_mode))

<a id="nestedatt--source--dynamodb--replication_type--streams--schema_mode--schema_mode"></a>
### Nested Schema for `source.dynamodb.replication_type.streams.schema_mode.schema_mode`

Optional:

- `infer_typed_strings` (Boolean) Infer numeric and temporal types from string values


<a id="nestedatt--source--dynamodb--replication_type--streams--schema_mode--schemaless_mode"></a>
### Nested Schema for `source.dynamodb.replication_type.streams.schema_mode.schemaless_mode`





<a id="nestedatt--source--dynamodb--catalog"></a>
### Nested Schema for `source.dynamodb.catalog`

Required:

- `name` (String)
- `schemas` (Attributes Map) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas))

Optional:

- `column_hashing` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--column_hashing))
- `default_action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--dynamodb--catalog--schemas"></a>
### Nested Schema for `source.dynamodb.catalog.schemas`

Required:

- `tables` (Attributes Map) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables))

Optional:

- `action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--dynamodb--catalog--schemas--tables"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables`

Optional:

- `action` (String)
- `columns` (Attributes Map) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--columns))
- `history_enabled` (Boolean) Include or exclude this table when history Table Selection is Catalog Opt In or Catalog Opt Out. Unset inherits the sink setting.
- `iceberg_partition_spec` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--migration_strategy))
- `on_mongo_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--on_mongo_type_conflict))
- `snapshot_filter` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--snapshot_filter))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--source_option))
- `target_option` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--target_option))
- `unlisted_action` (String)

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--columns"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.columns`

Optional:

- `action` (String)
- `hash` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--columns--hash))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--columns--source_option))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--columns--hash"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.columns.hash`

Optional:

- `hmac_sha256` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--columns--hash--hmac_sha256))
- `xxh3_128` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--columns--hash--xxh3_128))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--columns--hash--hmac_sha256"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.columns.hash.hmac_sha256`


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--columns--hash--xxh3_128"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.columns.hash.xxh3_128`



<a id="nestedatt--source--dynamodb--catalog--schemas--tables--columns--source_option"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.columns.source_option`

Optional:

- `mysql` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--columns--source_option--mysql))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--columns--source_option--mysql"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.columns.source_option.mysql`

Optional:

- `tinyint1_mode` (String)




<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec`

Required:

- `fields` (Attributes List) Partition fields, applied in order (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec.fields`

Required:

- `source_column` (String) Source column name
- `transform` (Attributes) Transform applied to the source column (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform))

Optional:

- `name` (String) Partition column name in Iceberg. Defaults to {source_column}_{transform} (e.g. created_at_day)

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec.fields.transform`

Optional:

- `bucket` (Attributes) Hash into a fixed number of buckets (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket))
- `day` (Attributes) Day of a date or timestamp (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day))
- `hour` (Attributes) Hour of a timestamp (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour))
- `identity` (Attributes) Source value, unchanged (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity))
- `month` (Attributes) Month of a date or timestamp (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month))
- `truncate` (Attributes) Truncate to a fixed width (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate))
- `year` (Attributes) Year of a date or timestamp (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec.fields.transform.bucket`

Optional:

- `num_buckets` (Number) Number of hash buckets


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec.fields.transform.day`


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec.fields.transform.hour`


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec.fields.transform.identity`


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec.fields.transform.month`


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec.fields.transform.truncate`

Optional:

- `width` (Number) Truncation width: characters for strings, bytes for binary, modulus for integers and decimals


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.iceberg_partition_spec.fields.transform.year`





<a id="nestedatt--source--dynamodb--catalog--schemas--tables--migration_strategy"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--on_mongo_type_conflict"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.on_mongo_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--on_mongo_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--on_mongo_type_conflict--widentostring))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--on_mongo_type_conflict--coerce"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.on_mongo_type_conflict.coerce`


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--on_mongo_type_conflict--widentostring"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.on_mongo_type_conflict.widentostring`



<a id="nestedatt--source--dynamodb--catalog--schemas--tables--snapshot_filter"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.snapshot_filter`

Optional:

- `string_filter` (Attributes) Raw predicate (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--snapshot_filter--string_filter))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--snapshot_filter--string_filter"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.snapshot_filter.string_filter`

Required:

- `predicate` (String) A SQL Server condition without the WHERE keyword



<a id="nestedatt--source--dynamodb--catalog--schemas--tables--source_option"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.source_option`

Optional:

- `file` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--source_option--file))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--source_option--file"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.source_option.file`

Optional:

- `primary_keys` (List of String) Primary key columns for this table. Rows are deduplicated by these keys, keeping the latest file. Leave empty to append.



<a id="nestedatt--source--dynamodb--catalog--schemas--tables--target_option"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.target_option`

Optional:

- `clickhouse` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--target_option--clickhouse))
- `file_sink` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--target_option--file_sink))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--target_option--clickhouse"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.target_option.clickhouse`

Optional:

- `order_by` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--target_option--clickhouse--order_by))
- `partitioning` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--target_option--clickhouse--partitioning))
- `sharding_key` (String) Sharding expression for this table. Defaults to a hash of its primary key, or rand() for a keyless table. Under Fivetran naming, use target column names

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--target_option--clickhouse--order_by"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.target_option.clickhouse.order_by`

Optional:

- `entries` (List of String) ORDER BY entries such as ["country", "created_at", "id"]. Replaces the default primary key ordering. Values must be immutable per row. Under Fivetran naming, use target column names.


<a id="nestedatt--source--dynamodb--catalog--schemas--tables--target_option--clickhouse--partitioning"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.target_option.clickhouse.partitioning`

Optional:

- `expression` (String) PARTITION BY expression such as toYYYYMM(created_at). Values must be immutable per row, or updates and deletes leave stale rows in old partitions. Under Fivetran naming, use target column names.



<a id="nestedatt--source--dynamodb--catalog--schemas--tables--target_option--file_sink"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.target_option.file_sink`

Required:

- `fields` (Attributes List) (see [below for nested schema](#nestedatt--source--dynamodb--catalog--schemas--tables--target_option--file_sink--fields))

<a id="nestedatt--source--dynamodb--catalog--schemas--tables--target_option--file_sink--fields"></a>
### Nested Schema for `source.dynamodb.catalog.schemas.tables.target_option.file_sink.fields`

Required:

- `source_column` (String) Source column used to create this partition.

Optional:

- `name` (String) Optional folder key. Defaults to the final column name plus the transform suffix.
- `transform` (String)






<a id="nestedatt--source--dynamodb--catalog--column_hashing"></a>
### Nested Schema for `source.dynamodb.catalog.column_hashing`

Optional:

- `shared_secret` (String, Sensitive) Shared secret for keyed hashes. Created automatically when left blank. Reuse the same secret to produce matching hashes across connectors.



<a id="nestedatt--source--dynamodb--s3_export"></a>
### Nested Schema for `source.dynamodb.s3_export`

Required:

- `url` (String) URL: "s3://mybucket", "azure://mycontainer", "gs://mybucket", "file:///absolute/path", "gdrive:///optional/root", "dropbox:///optional/root", "sftp://host:22/optional/root"

Optional:

- `allow_http` (Boolean) Allow HTTP connections (default: false, HTTPS only)
- `allow_invalid_certificates` (Boolean) Allow invalid/self-signed certificates (default: false)
- `max_concurrent_parts` (Number) Max concurrent part uploads per file. Set to 1 for cross-region or to prevent part upload failures and timeouts due to limited bandwidth.
- `max_concurrent_requests` (Number) Max concurrent requests to the object store. 0 means no limit.
- `options` (Attributes Map) Configuration options (key-value pairs)

S3: [{"name": "region", "value": "us-east-1"}, {"name": "access_key_id", "value": "AKIA..."}, {"name": "secret_access_key", "value": "..."}]

Azure: [{"name": "account_name", "value": "myaccount"}, {"name": "access_key", "value": "..."} or {"name": "sas_token", "value": "sp=..."}]

GCS (service account): [{"name": "service_account_key", "value": "{...JSON...}"}]

GCS (Application Default Credentials): []

GCS (S3-compatible HMAC): [{"name": "access_key_id", "value": "GOOG1E..."}, {"name": "secret_access_key", "value": "..."}]

Google Drive and Dropbox access token: [{"name": "auth_type", "value": "access_token"}, {"name": "access_token", "value": "..."}]

Google Drive and Dropbox refresh token: [{"name": "auth_type", "value": "refresh_token"}, {"name": "refresh_token", "value": "..."}, {"name": "client_id", "value": "..."}, {"name": "client_secret", "value": "..."}]

SFTP key authentication: [{"name": "user", "value": "alice"}, {"name": "private_key", "value": "-----BEGIN OPENSSH PRIVATE KEY-----..."}, {"name": "server_public_key", "value": "ssh-ed25519 AAAA..."}] (see [below for nested schema](#nestedatt--source--dynamodb--s3_export--options))
- `root_certificate_pem` (String, Sensitive) PEM-encoded root certificate(s) for TLS verification

<a id="nestedatt--source--dynamodb--s3_export--options"></a>
### Nested Schema for `source.dynamodb.s3_export.options`

Required:

- `value` (String, Sensitive) Option value



<a id="nestedatt--source--dynamodb--system_columns"></a>
### Nested Schema for `source.dynamodb.system_columns`

Optional:

- `lsn` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--system_columns--lsn))
- `op` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--system_columns--op))
- `source` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--system_columns--source))
- `synced_at` (Attributes) (see [below for nested schema](#nestedatt--source--dynamodb--system_columns--synced_at))

<a id="nestedatt--source--dynamodb--system_columns--lsn"></a>
### Nested Schema for `source.dynamodb.system_columns.lsn`


<a id="nestedatt--source--dynamodb--system_columns--op"></a>
### Nested Schema for `source.dynamodb.system_columns.op`

Optional:

- `encoding` (String)
- `snapshot_as_read` (Boolean) Show snapshot rows as read (r/4/read) instead of insert


<a id="nestedatt--source--dynamodb--system_columns--source"></a>
### Nested Schema for `source.dynamodb.system_columns.source`


<a id="nestedatt--source--dynamodb--system_columns--synced_at"></a>
### Nested Schema for `source.dynamodb.system_columns.synced_at`




<a id="nestedatt--source--file_source"></a>
### Nested Schema for `source.file_source`

Required:

- `object_store` (Attributes) Object store backend (S3, GCS, Azure Blob, local filesystem) (see [below for nested schema](#nestedatt--source--file_source--object_store))

Optional:

- `catalog` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog))
- `disable_zero_copy` (Boolean) Load files through the connector instead of having the destination read them directly from the bucket. Direct reads are faster but share the bucket credentials with the destination.
- `discovery` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--discovery))
- `error_handling` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--error_handling))
- `exclude_patterns` (List of String) Glob patterns for excluding files (["**/_temporary/**", "**/.staging/**"])
- `format_details` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--format_details))
- `glob_patterns` (List of String) Glob patterns for selecting files (["**/*.csv", "data/*.parquet"])
- `post_processing` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--post_processing))
- `start_date` (Number) Ignore files with last_modified before this timestamp (unix epoch seconds)
- `system_columns` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--system_columns))
- `table_mapping` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--table_mapping))

<a id="nestedatt--source--file_source--object_store"></a>
### Nested Schema for `source.file_source.object_store`

Required:

- `url` (String) URL: "s3://mybucket", "azure://mycontainer", "gs://mybucket", "file:///absolute/path", "gdrive:///optional/root", "dropbox:///optional/root", "sftp://host:22/optional/root"

Optional:

- `allow_http` (Boolean) Allow HTTP connections (default: false, HTTPS only)
- `allow_invalid_certificates` (Boolean) Allow invalid/self-signed certificates (default: false)
- `max_concurrent_parts` (Number) Max concurrent part uploads per file. Set to 1 for cross-region or to prevent part upload failures and timeouts due to limited bandwidth.
- `max_concurrent_requests` (Number) Max concurrent requests to the object store. 0 means no limit.
- `options` (Attributes Map) Configuration options (key-value pairs)

S3: [{"name": "region", "value": "us-east-1"}, {"name": "access_key_id", "value": "AKIA..."}, {"name": "secret_access_key", "value": "..."}]

Azure: [{"name": "account_name", "value": "myaccount"}, {"name": "access_key", "value": "..."} or {"name": "sas_token", "value": "sp=..."}]

GCS (service account): [{"name": "service_account_key", "value": "{...JSON...}"}]

GCS (Application Default Credentials): []

GCS (S3-compatible HMAC): [{"name": "access_key_id", "value": "GOOG1E..."}, {"name": "secret_access_key", "value": "..."}]

Google Drive and Dropbox access token: [{"name": "auth_type", "value": "access_token"}, {"name": "access_token", "value": "..."}]

Google Drive and Dropbox refresh token: [{"name": "auth_type", "value": "refresh_token"}, {"name": "refresh_token", "value": "..."}, {"name": "client_id", "value": "..."}, {"name": "client_secret", "value": "..."}]

SFTP key authentication: [{"name": "user", "value": "alice"}, {"name": "private_key", "value": "-----BEGIN OPENSSH PRIVATE KEY-----..."}, {"name": "server_public_key", "value": "ssh-ed25519 AAAA..."}] (see [below for nested schema](#nestedatt--source--file_source--object_store--options))
- `root_certificate_pem` (String, Sensitive) PEM-encoded root certificate(s) for TLS verification

<a id="nestedatt--source--file_source--object_store--options"></a>
### Nested Schema for `source.file_source.object_store.options`

Required:

- `value` (String, Sensitive) Option value



<a id="nestedatt--source--file_source--catalog"></a>
### Nested Schema for `source.file_source.catalog`

Required:

- `name` (String)
- `schemas` (Attributes Map) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas))

Optional:

- `column_hashing` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--column_hashing))
- `default_action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--file_source--catalog--schemas"></a>
### Nested Schema for `source.file_source.catalog.schemas`

Required:

- `tables` (Attributes Map) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables))

Optional:

- `action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--file_source--catalog--schemas--tables"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables`

Optional:

- `action` (String)
- `columns` (Attributes Map) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--columns))
- `history_enabled` (Boolean) Include or exclude this table when history Table Selection is Catalog Opt In or Catalog Opt Out. Unset inherits the sink setting.
- `iceberg_partition_spec` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--migration_strategy))
- `on_mongo_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--on_mongo_type_conflict))
- `snapshot_filter` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--snapshot_filter))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--source_option))
- `target_option` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--target_option))
- `unlisted_action` (String)

<a id="nestedatt--source--file_source--catalog--schemas--tables--columns"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.columns`

Optional:

- `action` (String)
- `hash` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--columns--hash))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--columns--source_option))

<a id="nestedatt--source--file_source--catalog--schemas--tables--columns--hash"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.columns.hash`

Optional:

- `hmac_sha256` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--columns--hash--hmac_sha256))
- `xxh3_128` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--columns--hash--xxh3_128))

<a id="nestedatt--source--file_source--catalog--schemas--tables--columns--hash--hmac_sha256"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.columns.hash.hmac_sha256`


<a id="nestedatt--source--file_source--catalog--schemas--tables--columns--hash--xxh3_128"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.columns.hash.xxh3_128`



<a id="nestedatt--source--file_source--catalog--schemas--tables--columns--source_option"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.columns.source_option`

Optional:

- `mysql` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--columns--source_option--mysql))

<a id="nestedatt--source--file_source--catalog--schemas--tables--columns--source_option--mysql"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.columns.source_option.mysql`

Optional:

- `tinyint1_mode` (String)




<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec`

Required:

- `fields` (Attributes List) Partition fields, applied in order (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields))

<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec.fields`

Required:

- `source_column` (String) Source column name
- `transform` (Attributes) Transform applied to the source column (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform))

Optional:

- `name` (String) Partition column name in Iceberg. Defaults to {source_column}_{transform} (e.g. created_at_day)

<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec.fields.transform`

Optional:

- `bucket` (Attributes) Hash into a fixed number of buckets (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket))
- `day` (Attributes) Day of a date or timestamp (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day))
- `hour` (Attributes) Hour of a timestamp (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour))
- `identity` (Attributes) Source value, unchanged (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity))
- `month` (Attributes) Month of a date or timestamp (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month))
- `truncate` (Attributes) Truncate to a fixed width (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate))
- `year` (Attributes) Year of a date or timestamp (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year))

<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec.fields.transform.bucket`

Optional:

- `num_buckets` (Number) Number of hash buckets


<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec.fields.transform.day`


<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec.fields.transform.hour`


<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec.fields.transform.identity`


<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec.fields.transform.month`


<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec.fields.transform.truncate`

Optional:

- `width` (Number) Truncation width: characters for strings, bytes for binary, modulus for integers and decimals


<a id="nestedatt--source--file_source--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.iceberg_partition_spec.fields.transform.year`





<a id="nestedatt--source--file_source--catalog--schemas--tables--migration_strategy"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--source--file_source--catalog--schemas--tables--on_mongo_type_conflict"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.on_mongo_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--on_mongo_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--on_mongo_type_conflict--widentostring))

<a id="nestedatt--source--file_source--catalog--schemas--tables--on_mongo_type_conflict--coerce"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.on_mongo_type_conflict.coerce`


<a id="nestedatt--source--file_source--catalog--schemas--tables--on_mongo_type_conflict--widentostring"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.on_mongo_type_conflict.widentostring`



<a id="nestedatt--source--file_source--catalog--schemas--tables--snapshot_filter"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.snapshot_filter`

Optional:

- `string_filter` (Attributes) Raw predicate (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--snapshot_filter--string_filter))

<a id="nestedatt--source--file_source--catalog--schemas--tables--snapshot_filter--string_filter"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.snapshot_filter.string_filter`

Required:

- `predicate` (String) A SQL Server condition without the WHERE keyword



<a id="nestedatt--source--file_source--catalog--schemas--tables--source_option"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.source_option`

Optional:

- `file` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--source_option--file))

<a id="nestedatt--source--file_source--catalog--schemas--tables--source_option--file"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.source_option.file`

Optional:

- `primary_keys` (List of String) Primary key columns for this table. Rows are deduplicated by these keys, keeping the latest file. Leave empty to append.



<a id="nestedatt--source--file_source--catalog--schemas--tables--target_option"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.target_option`

Optional:

- `clickhouse` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--target_option--clickhouse))
- `file_sink` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--target_option--file_sink))

<a id="nestedatt--source--file_source--catalog--schemas--tables--target_option--clickhouse"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.target_option.clickhouse`

Optional:

- `order_by` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--target_option--clickhouse--order_by))
- `partitioning` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--target_option--clickhouse--partitioning))
- `sharding_key` (String) Sharding expression for this table. Defaults to a hash of its primary key, or rand() for a keyless table. Under Fivetran naming, use target column names

<a id="nestedatt--source--file_source--catalog--schemas--tables--target_option--clickhouse--order_by"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.target_option.clickhouse.order_by`

Optional:

- `entries` (List of String) ORDER BY entries such as ["country", "created_at", "id"]. Replaces the default primary key ordering. Values must be immutable per row. Under Fivetran naming, use target column names.


<a id="nestedatt--source--file_source--catalog--schemas--tables--target_option--clickhouse--partitioning"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.target_option.clickhouse.partitioning`

Optional:

- `expression` (String) PARTITION BY expression such as toYYYYMM(created_at). Values must be immutable per row, or updates and deletes leave stale rows in old partitions. Under Fivetran naming, use target column names.



<a id="nestedatt--source--file_source--catalog--schemas--tables--target_option--file_sink"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.target_option.file_sink`

Required:

- `fields` (Attributes List) (see [below for nested schema](#nestedatt--source--file_source--catalog--schemas--tables--target_option--file_sink--fields))

<a id="nestedatt--source--file_source--catalog--schemas--tables--target_option--file_sink--fields"></a>
### Nested Schema for `source.file_source.catalog.schemas.tables.target_option.file_sink.fields`

Required:

- `source_column` (String) Source column used to create this partition.

Optional:

- `name` (String) Optional folder key. Defaults to the final column name plus the transform suffix.
- `transform` (String)






<a id="nestedatt--source--file_source--catalog--column_hashing"></a>
### Nested Schema for `source.file_source.catalog.column_hashing`

Optional:

- `shared_secret` (String, Sensitive) Shared secret for keyed hashes. Created automatically when left blank. Reuse the same secret to produce matching hashes across connectors.



<a id="nestedatt--source--file_source--discovery"></a>
### Nested Schema for `source.file_source.discovery`

Optional:

- `poll` (Attributes) Periodic polling for new and modified files (see [below for nested schema](#nestedatt--source--file_source--discovery--poll))

<a id="nestedatt--source--file_source--discovery--poll"></a>
### Nested Schema for `source.file_source.discovery.poll`

Optional:

- `interval_seconds` (Number) Seconds between file scans (0 for one-time sync)



<a id="nestedatt--source--file_source--error_handling"></a>
### Nested Schema for `source.file_source.error_handling`

Optional:

- `on_file_error` (String)


<a id="nestedatt--source--file_source--format_details"></a>
### Nested Schema for `source.file_source.format_details`

Optional:

- `csv` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--format_details--csv))
- `json` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--format_details--json))
- `parquet` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--format_details--parquet))

<a id="nestedatt--source--file_source--format_details--csv"></a>
### Nested Schema for `source.file_source.format_details.csv`

Optional:

- `allow_jagged_rows` (Boolean) Allow rows with fewer columns than expected, fill missing with NULL
- `comment` (String) Lines starting with this character are skipped
- `delimiter` (String) Field separator (e.g., "," or "\t" or "|")
- `encoding` (String) Character encoding (e.g., "UTF8", "ISO-8859-1")
- `escape` (String) Character used to escape special characters
- `has_header` (Boolean) First row contains column names
- `null_values` (List of String) Strings treated as NULL (e.g., ["NULL", "\\N", ""])
- `quote` (String) Character used to quote field values (e.g., "\"")
- `skip_rows` (Number) Number of header rows to skip before data
- `terminator` (String) Line ending (e.g., "\n" or "\r\n")


<a id="nestedatt--source--file_source--format_details--json"></a>
### Nested Schema for `source.file_source.format_details.json`

Optional:

- `flatten` (Boolean)
- `multi_line` (Boolean) Each line contains a separate JSON object (NDJSON/JSONLines format)
- `strip_outer_array` (Boolean) Remove outer array wrapper when parsing


<a id="nestedatt--source--file_source--format_details--parquet"></a>
### Nested Schema for `source.file_source.format_details.parquet`

Optional:

- `binary_as_text` (Boolean) Interpret binary columns as text



<a id="nestedatt--source--file_source--post_processing"></a>
### Nested Schema for `source.file_source.post_processing`

Optional:

- `delete` (Attributes) Delete source file after processing (see [below for nested schema](#nestedatt--source--file_source--post_processing--delete))
- `move` (Attributes) Move source file to another path after processing (see [below for nested schema](#nestedatt--source--file_source--post_processing--move))

<a id="nestedatt--source--file_source--post_processing--delete"></a>
### Nested Schema for `source.file_source.post_processing.delete`


<a id="nestedatt--source--file_source--post_processing--move"></a>
### Nested Schema for `source.file_source.post_processing.move`

Required:

- `destination` (String) Destination path ("s3://bucket/processed/")



<a id="nestedatt--source--file_source--system_columns"></a>
### Nested Schema for `source.file_source.system_columns`

Optional:

- `lsn` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--system_columns--lsn))
- `op` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--system_columns--op))
- `source` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--system_columns--source))
- `synced_at` (Attributes) (see [below for nested schema](#nestedatt--source--file_source--system_columns--synced_at))

<a id="nestedatt--source--file_source--system_columns--lsn"></a>
### Nested Schema for `source.file_source.system_columns.lsn`


<a id="nestedatt--source--file_source--system_columns--op"></a>
### Nested Schema for `source.file_source.system_columns.op`

Optional:

- `encoding` (String)
- `snapshot_as_read` (Boolean) Show snapshot rows as read (r/4/read) instead of insert


<a id="nestedatt--source--file_source--system_columns--source"></a>
### Nested Schema for `source.file_source.system_columns.source`


<a id="nestedatt--source--file_source--system_columns--synced_at"></a>
### Nested Schema for `source.file_source.system_columns.synced_at`



<a id="nestedatt--source--file_source--table_mapping"></a>
### Nested Schema for `source.file_source.table_mapping`

Optional:

- `auto` (Attributes) Each file becomes its own table (see [below for nested schema](#nestedatt--source--file_source--table_mapping--auto))
- `dynamic` (Attributes) Extract table name from path using regex (see [below for nested schema](#nestedatt--source--file_source--table_mapping--dynamic))
- `single` (Attributes) All matched files go to one destination table (see [below for nested schema](#nestedatt--source--file_source--table_mapping--single))

<a id="nestedatt--source--file_source--table_mapping--auto"></a>
### Nested Schema for `source.file_source.table_mapping.auto`

Optional:

- `prefix` (String) Prepend to derived table name
- `suffix` (String) Append to derived table name


<a id="nestedatt--source--file_source--table_mapping--dynamic"></a>
### Nested Schema for `source.file_source.table_mapping.dynamic`

Required:

- `pattern` (String) Regex with named capture groups ("exports/(?P<entity>[^/]+)/(?P<year>[0-9]{4})/.*")
- `template` (String) Template using capture group names ("{entity}_{year}")


<a id="nestedatt--source--file_source--table_mapping--single"></a>
### Nested Schema for `source.file_source.table_mapping.single`

Required:

- `destination` (String) Destination table name ("raw_events")




<a id="nestedatt--source--mongo"></a>
### Nested Schema for `source.mongo`

Required:

- `address` (String) MongoDB connection string URI ("mongodb://host:27017" or "mongodb+srv://cluster.mongodb.net")
- `database` (String) Name of the database to replicate
- `replication_type` (Attributes) How documents are mapped to the target schema (see [below for nested schema](#nestedatt--source--mongo--replication_type))

Optional:

- `authentication_source` (String) Database to authenticate against (defaults to admin if not specified)
- `catalog` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog))
- `flatten_body` (Boolean) Flatten nested document fields to top-level columns (address.city becomes address__city)
- `flatten_max_depth` (Number) Caps flatten_body at N nested-document layers; deeper subtrees stay as JSON. 0 = unlimited (default). Arrays don't count toward depth.
- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `password` (String, Sensitive) Password for authentication (optional for X.509 or unauthenticated clusters)
- `ssl_mode` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--ssl_mode))
- `system_columns` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--system_columns))
- `user` (String) Username for authentication (optional for X.509 or unauthenticated clusters)

<a id="nestedatt--source--mongo--replication_type"></a>
### Nested Schema for `source.mongo.replication_type`

Optional:

- `change_streams` (Attributes) Use Change Streams for CDC (see [below for nested schema](#nestedatt--source--mongo--replication_type--change_streams))
- `snapshot` (Attributes) Initial snapshot only (see [below for nested schema](#nestedatt--source--mongo--replication_type--snapshot))

<a id="nestedatt--source--mongo--replication_type--change_streams"></a>
### Nested Schema for `source.mongo.replication_type.change_streams`

Required:

- `replication_mode` (Attributes) How documents are mapped to target schema (see [below for nested schema](#nestedatt--source--mongo--replication_type--change_streams--replication_mode))

Optional:

- `skip_snapshot` (Boolean) Skip the initial snapshot and start the change stream from the current cluster time

<a id="nestedatt--source--mongo--replication_type--change_streams--replication_mode"></a>
### Nested Schema for `source.mongo.replication_type.change_streams.replication_mode`

Optional:

- `schema_mode` (Attributes) Infer schema from documents, creating typed columns per field (see [below for nested schema](#nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode))
- `schemaless_mode` (Attributes) Store entire documents as JSON in a fixed schema (see [below for nested schema](#nestedatt--source--mongo--replication_type--change_streams--replication_mode--schemaless_mode))

<a id="nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode"></a>
### Nested Schema for `source.mongo.replication_type.change_streams.replication_mode.schema_mode`

Optional:

- `infer_typed_strings` (Boolean) Infer numeric and temporal types from BSON string values (e.g. "123" -> Int64, "2024-01-01" -> Date32)
- `majority_type_threshold` (Number) Use the dominant type per field when it covers at least this fraction of values (e.g. 0.95). Mismatches become null. 0 disables.
- `object_store` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--object_store))
- `on_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--on_type_conflict))

<a id="nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--object_store"></a>
### Nested Schema for `source.mongo.replication_type.change_streams.replication_mode.schema_mode.object_store`

Required:

- `url` (String) URL: "s3://mybucket", "azure://mycontainer", "gs://mybucket", "file:///absolute/path", "gdrive:///optional/root", "dropbox:///optional/root", "sftp://host:22/optional/root"

Optional:

- `allow_http` (Boolean) Allow HTTP connections (default: false, HTTPS only)
- `allow_invalid_certificates` (Boolean) Allow invalid/self-signed certificates (default: false)
- `max_concurrent_parts` (Number) Max concurrent part uploads per file. Set to 1 for cross-region or to prevent part upload failures and timeouts due to limited bandwidth.
- `max_concurrent_requests` (Number) Max concurrent requests to the object store. 0 means no limit.
- `options` (Attributes Map) Configuration options (key-value pairs)

S3: [{"name": "region", "value": "us-east-1"}, {"name": "access_key_id", "value": "AKIA..."}, {"name": "secret_access_key", "value": "..."}]

Azure: [{"name": "account_name", "value": "myaccount"}, {"name": "access_key", "value": "..."} or {"name": "sas_token", "value": "sp=..."}]

GCS (service account): [{"name": "service_account_key", "value": "{...JSON...}"}]

GCS (Application Default Credentials): []

GCS (S3-compatible HMAC): [{"name": "access_key_id", "value": "GOOG1E..."}, {"name": "secret_access_key", "value": "..."}]

Google Drive and Dropbox access token: [{"name": "auth_type", "value": "access_token"}, {"name": "access_token", "value": "..."}]

Google Drive and Dropbox refresh token: [{"name": "auth_type", "value": "refresh_token"}, {"name": "refresh_token", "value": "..."}, {"name": "client_id", "value": "..."}, {"name": "client_secret", "value": "..."}]

SFTP key authentication: [{"name": "user", "value": "alice"}, {"name": "private_key", "value": "-----BEGIN OPENSSH PRIVATE KEY-----..."}, {"name": "server_public_key", "value": "ssh-ed25519 AAAA..."}] (see [below for nested schema](#nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--object_store--options))
- `root_certificate_pem` (String, Sensitive) PEM-encoded root certificate(s) for TLS verification

<a id="nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--object_store--options"></a>
### Nested Schema for `source.mongo.replication_type.change_streams.replication_mode.schema_mode.object_store.options`

Required:

- `value` (String, Sensitive) Option value



<a id="nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--on_type_conflict"></a>
### Nested Schema for `source.mongo.replication_type.change_streams.replication_mode.schema_mode.on_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--on_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--on_type_conflict--widentostring))

<a id="nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--on_type_conflict--coerce"></a>
### Nested Schema for `source.mongo.replication_type.change_streams.replication_mode.schema_mode.on_type_conflict.coerce`


<a id="nestedatt--source--mongo--replication_type--change_streams--replication_mode--schema_mode--on_type_conflict--widentostring"></a>
### Nested Schema for `source.mongo.replication_type.change_streams.replication_mode.schema_mode.on_type_conflict.widentostring`




<a id="nestedatt--source--mongo--replication_type--change_streams--replication_mode--schemaless_mode"></a>
### Nested Schema for `source.mongo.replication_type.change_streams.replication_mode.schemaless_mode`




<a id="nestedatt--source--mongo--replication_type--snapshot"></a>
### Nested Schema for `source.mongo.replication_type.snapshot`

Required:

- `replication_mode` (Attributes) How documents are mapped to target schema (see [below for nested schema](#nestedatt--source--mongo--replication_type--snapshot--replication_mode))

<a id="nestedatt--source--mongo--replication_type--snapshot--replication_mode"></a>
### Nested Schema for `source.mongo.replication_type.snapshot.replication_mode`

Optional:

- `schema_mode` (Attributes) Infer schema from documents, creating typed columns per field (see [below for nested schema](#nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode))
- `schemaless_mode` (Attributes) Store entire documents as JSON in a fixed schema (see [below for nested schema](#nestedatt--source--mongo--replication_type--snapshot--replication_mode--schemaless_mode))

<a id="nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode"></a>
### Nested Schema for `source.mongo.replication_type.snapshot.replication_mode.schema_mode`

Optional:

- `infer_typed_strings` (Boolean) Infer numeric and temporal types from BSON string values (e.g. "123" -> Int64, "2024-01-01" -> Date32)
- `majority_type_threshold` (Number) Use the dominant type per field when it covers at least this fraction of values (e.g. 0.95). Mismatches become null. 0 disables.
- `object_store` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--object_store))
- `on_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--on_type_conflict))

<a id="nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--object_store"></a>
### Nested Schema for `source.mongo.replication_type.snapshot.replication_mode.schema_mode.object_store`

Required:

- `url` (String) URL: "s3://mybucket", "azure://mycontainer", "gs://mybucket", "file:///absolute/path", "gdrive:///optional/root", "dropbox:///optional/root", "sftp://host:22/optional/root"

Optional:

- `allow_http` (Boolean) Allow HTTP connections (default: false, HTTPS only)
- `allow_invalid_certificates` (Boolean) Allow invalid/self-signed certificates (default: false)
- `max_concurrent_parts` (Number) Max concurrent part uploads per file. Set to 1 for cross-region or to prevent part upload failures and timeouts due to limited bandwidth.
- `max_concurrent_requests` (Number) Max concurrent requests to the object store. 0 means no limit.
- `options` (Attributes Map) Configuration options (key-value pairs)

S3: [{"name": "region", "value": "us-east-1"}, {"name": "access_key_id", "value": "AKIA..."}, {"name": "secret_access_key", "value": "..."}]

Azure: [{"name": "account_name", "value": "myaccount"}, {"name": "access_key", "value": "..."} or {"name": "sas_token", "value": "sp=..."}]

GCS (service account): [{"name": "service_account_key", "value": "{...JSON...}"}]

GCS (Application Default Credentials): []

GCS (S3-compatible HMAC): [{"name": "access_key_id", "value": "GOOG1E..."}, {"name": "secret_access_key", "value": "..."}]

Google Drive and Dropbox access token: [{"name": "auth_type", "value": "access_token"}, {"name": "access_token", "value": "..."}]

Google Drive and Dropbox refresh token: [{"name": "auth_type", "value": "refresh_token"}, {"name": "refresh_token", "value": "..."}, {"name": "client_id", "value": "..."}, {"name": "client_secret", "value": "..."}]

SFTP key authentication: [{"name": "user", "value": "alice"}, {"name": "private_key", "value": "-----BEGIN OPENSSH PRIVATE KEY-----..."}, {"name": "server_public_key", "value": "ssh-ed25519 AAAA..."}] (see [below for nested schema](#nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--object_store--options))
- `root_certificate_pem` (String, Sensitive) PEM-encoded root certificate(s) for TLS verification

<a id="nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--object_store--options"></a>
### Nested Schema for `source.mongo.replication_type.snapshot.replication_mode.schema_mode.object_store.options`

Required:

- `value` (String, Sensitive) Option value



<a id="nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--on_type_conflict"></a>
### Nested Schema for `source.mongo.replication_type.snapshot.replication_mode.schema_mode.on_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--on_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--on_type_conflict--widentostring))

<a id="nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--on_type_conflict--coerce"></a>
### Nested Schema for `source.mongo.replication_type.snapshot.replication_mode.schema_mode.on_type_conflict.coerce`


<a id="nestedatt--source--mongo--replication_type--snapshot--replication_mode--schema_mode--on_type_conflict--widentostring"></a>
### Nested Schema for `source.mongo.replication_type.snapshot.replication_mode.schema_mode.on_type_conflict.widentostring`




<a id="nestedatt--source--mongo--replication_type--snapshot--replication_mode--schemaless_mode"></a>
### Nested Schema for `source.mongo.replication_type.snapshot.replication_mode.schemaless_mode`





<a id="nestedatt--source--mongo--catalog"></a>
### Nested Schema for `source.mongo.catalog`

Required:

- `name` (String)
- `schemas` (Attributes Map) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas))

Optional:

- `column_hashing` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--column_hashing))
- `default_action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--mongo--catalog--schemas"></a>
### Nested Schema for `source.mongo.catalog.schemas`

Required:

- `tables` (Attributes Map) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables))

Optional:

- `action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--mongo--catalog--schemas--tables"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables`

Optional:

- `action` (String)
- `columns` (Attributes Map) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--columns))
- `history_enabled` (Boolean) Include or exclude this table when history Table Selection is Catalog Opt In or Catalog Opt Out. Unset inherits the sink setting.
- `iceberg_partition_spec` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--migration_strategy))
- `on_mongo_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--on_mongo_type_conflict))
- `snapshot_filter` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--snapshot_filter))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--source_option))
- `target_option` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--target_option))
- `unlisted_action` (String)

<a id="nestedatt--source--mongo--catalog--schemas--tables--columns"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.columns`

Optional:

- `action` (String)
- `hash` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--columns--hash))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--columns--source_option))

<a id="nestedatt--source--mongo--catalog--schemas--tables--columns--hash"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.columns.hash`

Optional:

- `hmac_sha256` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--columns--hash--hmac_sha256))
- `xxh3_128` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--columns--hash--xxh3_128))

<a id="nestedatt--source--mongo--catalog--schemas--tables--columns--hash--hmac_sha256"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.columns.hash.hmac_sha256`


<a id="nestedatt--source--mongo--catalog--schemas--tables--columns--hash--xxh3_128"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.columns.hash.xxh3_128`



<a id="nestedatt--source--mongo--catalog--schemas--tables--columns--source_option"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.columns.source_option`

Optional:

- `mysql` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--columns--source_option--mysql))

<a id="nestedatt--source--mongo--catalog--schemas--tables--columns--source_option--mysql"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.columns.source_option.mysql`

Optional:

- `tinyint1_mode` (String)




<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec`

Required:

- `fields` (Attributes List) Partition fields, applied in order (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields))

<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec.fields`

Required:

- `source_column` (String) Source column name
- `transform` (Attributes) Transform applied to the source column (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform))

Optional:

- `name` (String) Partition column name in Iceberg. Defaults to {source_column}_{transform} (e.g. created_at_day)

<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec.fields.transform`

Optional:

- `bucket` (Attributes) Hash into a fixed number of buckets (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket))
- `day` (Attributes) Day of a date or timestamp (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day))
- `hour` (Attributes) Hour of a timestamp (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour))
- `identity` (Attributes) Source value, unchanged (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity))
- `month` (Attributes) Month of a date or timestamp (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month))
- `truncate` (Attributes) Truncate to a fixed width (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate))
- `year` (Attributes) Year of a date or timestamp (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year))

<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec.fields.transform.bucket`

Optional:

- `num_buckets` (Number) Number of hash buckets


<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec.fields.transform.day`


<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec.fields.transform.hour`


<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec.fields.transform.identity`


<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec.fields.transform.month`


<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec.fields.transform.truncate`

Optional:

- `width` (Number) Truncation width: characters for strings, bytes for binary, modulus for integers and decimals


<a id="nestedatt--source--mongo--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.iceberg_partition_spec.fields.transform.year`





<a id="nestedatt--source--mongo--catalog--schemas--tables--migration_strategy"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--source--mongo--catalog--schemas--tables--on_mongo_type_conflict"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.on_mongo_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--on_mongo_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--on_mongo_type_conflict--widentostring))

<a id="nestedatt--source--mongo--catalog--schemas--tables--on_mongo_type_conflict--coerce"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.on_mongo_type_conflict.coerce`


<a id="nestedatt--source--mongo--catalog--schemas--tables--on_mongo_type_conflict--widentostring"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.on_mongo_type_conflict.widentostring`



<a id="nestedatt--source--mongo--catalog--schemas--tables--snapshot_filter"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.snapshot_filter`

Optional:

- `string_filter` (Attributes) Raw predicate (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--snapshot_filter--string_filter))

<a id="nestedatt--source--mongo--catalog--schemas--tables--snapshot_filter--string_filter"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.snapshot_filter.string_filter`

Required:

- `predicate` (String) A SQL Server condition without the WHERE keyword



<a id="nestedatt--source--mongo--catalog--schemas--tables--source_option"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.source_option`

Optional:

- `file` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--source_option--file))

<a id="nestedatt--source--mongo--catalog--schemas--tables--source_option--file"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.source_option.file`

Optional:

- `primary_keys` (List of String) Primary key columns for this table. Rows are deduplicated by these keys, keeping the latest file. Leave empty to append.



<a id="nestedatt--source--mongo--catalog--schemas--tables--target_option"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.target_option`

Optional:

- `clickhouse` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--target_option--clickhouse))
- `file_sink` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--target_option--file_sink))

<a id="nestedatt--source--mongo--catalog--schemas--tables--target_option--clickhouse"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.target_option.clickhouse`

Optional:

- `order_by` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--target_option--clickhouse--order_by))
- `partitioning` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--target_option--clickhouse--partitioning))
- `sharding_key` (String) Sharding expression for this table. Defaults to a hash of its primary key, or rand() for a keyless table. Under Fivetran naming, use target column names

<a id="nestedatt--source--mongo--catalog--schemas--tables--target_option--clickhouse--order_by"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.target_option.clickhouse.order_by`

Optional:

- `entries` (List of String) ORDER BY entries such as ["country", "created_at", "id"]. Replaces the default primary key ordering. Values must be immutable per row. Under Fivetran naming, use target column names.


<a id="nestedatt--source--mongo--catalog--schemas--tables--target_option--clickhouse--partitioning"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.target_option.clickhouse.partitioning`

Optional:

- `expression` (String) PARTITION BY expression such as toYYYYMM(created_at). Values must be immutable per row, or updates and deletes leave stale rows in old partitions. Under Fivetran naming, use target column names.



<a id="nestedatt--source--mongo--catalog--schemas--tables--target_option--file_sink"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.target_option.file_sink`

Required:

- `fields` (Attributes List) (see [below for nested schema](#nestedatt--source--mongo--catalog--schemas--tables--target_option--file_sink--fields))

<a id="nestedatt--source--mongo--catalog--schemas--tables--target_option--file_sink--fields"></a>
### Nested Schema for `source.mongo.catalog.schemas.tables.target_option.file_sink.fields`

Required:

- `source_column` (String) Source column used to create this partition.

Optional:

- `name` (String) Optional folder key. Defaults to the final column name plus the transform suffix.
- `transform` (String)






<a id="nestedatt--source--mongo--catalog--column_hashing"></a>
### Nested Schema for `source.mongo.catalog.column_hashing`

Optional:

- `shared_secret` (String, Sensitive) Shared secret for keyed hashes. Created automatically when left blank. Reuse the same secret to produce matching hashes across connectors.



<a id="nestedatt--source--mongo--ssl_mode"></a>
### Nested Schema for `source.mongo.ssl_mode`

Optional:

- `disable` (Attributes) Disable SSL and use an unencrypted connection (see [below for nested schema](#nestedatt--source--mongo--ssl_mode--disable))
- `enable` (Attributes) Enable SSL encryption for the connection (see [below for nested schema](#nestedatt--source--mongo--ssl_mode--enable))

<a id="nestedatt--source--mongo--ssl_mode--disable"></a>
### Nested Schema for `source.mongo.ssl_mode.disable`


<a id="nestedatt--source--mongo--ssl_mode--enable"></a>
### Nested Schema for `source.mongo.ssl_mode.enable`

Optional:

- `ca_file` (String, Sensitive) PEM-encoded CA certificate content for server verification
- `cert_key_file` (String, Sensitive) PEM-encoded client certificate and private key content for mutual TLS



<a id="nestedatt--source--mongo--system_columns"></a>
### Nested Schema for `source.mongo.system_columns`

Optional:

- `lsn` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--system_columns--lsn))
- `op` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--system_columns--op))
- `source` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--system_columns--source))
- `synced_at` (Attributes) (see [below for nested schema](#nestedatt--source--mongo--system_columns--synced_at))

<a id="nestedatt--source--mongo--system_columns--lsn"></a>
### Nested Schema for `source.mongo.system_columns.lsn`


<a id="nestedatt--source--mongo--system_columns--op"></a>
### Nested Schema for `source.mongo.system_columns.op`

Optional:

- `encoding` (String)
- `snapshot_as_read` (Boolean) Show snapshot rows as read (r/4/read) instead of insert


<a id="nestedatt--source--mongo--system_columns--source"></a>
### Nested Schema for `source.mongo.system_columns.source`


<a id="nestedatt--source--mongo--system_columns--synced_at"></a>
### Nested Schema for `source.mongo.system_columns.synced_at`




<a id="nestedatt--source--mysql"></a>
### Nested Schema for `source.mysql`

Required:

- `host` (String) MySQL or MariaDB server hostname or IP address ("database.example.com" or "192.168.0.10")

Optional:

- `catalog` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog))
- `database` (String) Name of the database to connect to (if not specified, will discover all accessible databases)
- `infer_tinyint1_as_boolean` (Boolean) Map signed MySQL or MariaDB `TINYINT(1)` columns to boolean on the target. Zero becomes false and every nonzero value becomes true. Disable to preserve the values as integers. `BIT(1)` is always mapped to boolean because both databases constrain it to one bit.
- `keyless_table_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--keyless_table_strategy))
- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `parallel_snapshots_enabled` (Boolean) Read several ranges of each table or partition at once during a snapshot
- `password` (String, Sensitive) MySQL or MariaDB password for authentication
- `port` (Number) Port number for the MySQL or MariaDB server
- `skip_gtid_set` (String) CDC skips transactions in this set at every start. Their changes may be absent from the target. To skip GTIDs once, edit the checkpoint instead.
- `skip_snapshot` (Boolean) Skip the initial snapshot and start CDC from the current binlog position
- `snapshot_page_size_mb` (Number) Approximate megabytes read in one snapshot transaction (0 for the default of 512)
- `snapshot_parallel_ranges` (Number) Snapshot reads of one table or partition to run at once (0 for the connection pool size minus the planning connections). With parallel snapshots off, each partition reads on one connection
- `snapshot_planning_concurrency` (Number) Snapshot planning queries to run at once, at most a quarter of the connection pool and at least one (0 for the default of 2)
- `snapshot_planning_query_timeout_seconds` (Number) Seconds one snapshot planning query may run or wait for a lock (0 for the default of 60)
- `snapshot_planning_timeout_seconds` (Number) Seconds a partition may spend in split attempts before it reads as one range (0 for the default of 1800)
- `ssl_mode` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--ssl_mode))
- `system_columns` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--system_columns))
- `tunnel` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--tunnel))
- `user` (String) MySQL or MariaDB username for authentication

<a id="nestedatt--source--mysql--catalog"></a>
### Nested Schema for `source.mysql.catalog`

Required:

- `name` (String)
- `schemas` (Attributes Map) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas))

Optional:

- `column_hashing` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--column_hashing))
- `default_action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--mysql--catalog--schemas"></a>
### Nested Schema for `source.mysql.catalog.schemas`

Required:

- `tables` (Attributes Map) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables))

Optional:

- `action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--mysql--catalog--schemas--tables"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables`

Optional:

- `action` (String)
- `columns` (Attributes Map) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--columns))
- `history_enabled` (Boolean) Include or exclude this table when history Table Selection is Catalog Opt In or Catalog Opt Out. Unset inherits the sink setting.
- `iceberg_partition_spec` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--migration_strategy))
- `on_mongo_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--on_mongo_type_conflict))
- `snapshot_filter` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--snapshot_filter))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--source_option))
- `target_option` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--target_option))
- `unlisted_action` (String)

<a id="nestedatt--source--mysql--catalog--schemas--tables--columns"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.columns`

Optional:

- `action` (String)
- `hash` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--columns--hash))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--columns--source_option))

<a id="nestedatt--source--mysql--catalog--schemas--tables--columns--hash"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.columns.hash`

Optional:

- `hmac_sha256` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--columns--hash--hmac_sha256))
- `xxh3_128` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--columns--hash--xxh3_128))

<a id="nestedatt--source--mysql--catalog--schemas--tables--columns--hash--hmac_sha256"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.columns.hash.hmac_sha256`


<a id="nestedatt--source--mysql--catalog--schemas--tables--columns--hash--xxh3_128"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.columns.hash.xxh3_128`



<a id="nestedatt--source--mysql--catalog--schemas--tables--columns--source_option"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.columns.source_option`

Optional:

- `mysql` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--columns--source_option--mysql))

<a id="nestedatt--source--mysql--catalog--schemas--tables--columns--source_option--mysql"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.columns.source_option.mysql`

Optional:

- `tinyint1_mode` (String)




<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec`

Required:

- `fields` (Attributes List) Partition fields, applied in order (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields))

<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec.fields`

Required:

- `source_column` (String) Source column name
- `transform` (Attributes) Transform applied to the source column (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform))

Optional:

- `name` (String) Partition column name in Iceberg. Defaults to {source_column}_{transform} (e.g. created_at_day)

<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec.fields.transform`

Optional:

- `bucket` (Attributes) Hash into a fixed number of buckets (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket))
- `day` (Attributes) Day of a date or timestamp (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day))
- `hour` (Attributes) Hour of a timestamp (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour))
- `identity` (Attributes) Source value, unchanged (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity))
- `month` (Attributes) Month of a date or timestamp (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month))
- `truncate` (Attributes) Truncate to a fixed width (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate))
- `year` (Attributes) Year of a date or timestamp (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year))

<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec.fields.transform.bucket`

Optional:

- `num_buckets` (Number) Number of hash buckets


<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec.fields.transform.day`


<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec.fields.transform.hour`


<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec.fields.transform.identity`


<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec.fields.transform.month`


<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec.fields.transform.truncate`

Optional:

- `width` (Number) Truncation width: characters for strings, bytes for binary, modulus for integers and decimals


<a id="nestedatt--source--mysql--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.iceberg_partition_spec.fields.transform.year`





<a id="nestedatt--source--mysql--catalog--schemas--tables--migration_strategy"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--source--mysql--catalog--schemas--tables--on_mongo_type_conflict"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.on_mongo_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--on_mongo_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--on_mongo_type_conflict--widentostring))

<a id="nestedatt--source--mysql--catalog--schemas--tables--on_mongo_type_conflict--coerce"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.on_mongo_type_conflict.coerce`


<a id="nestedatt--source--mysql--catalog--schemas--tables--on_mongo_type_conflict--widentostring"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.on_mongo_type_conflict.widentostring`



<a id="nestedatt--source--mysql--catalog--schemas--tables--snapshot_filter"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.snapshot_filter`

Optional:

- `string_filter` (Attributes) Raw predicate (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--snapshot_filter--string_filter))

<a id="nestedatt--source--mysql--catalog--schemas--tables--snapshot_filter--string_filter"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.snapshot_filter.string_filter`

Required:

- `predicate` (String) A SQL Server condition without the WHERE keyword



<a id="nestedatt--source--mysql--catalog--schemas--tables--source_option"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.source_option`

Optional:

- `file` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--source_option--file))

<a id="nestedatt--source--mysql--catalog--schemas--tables--source_option--file"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.source_option.file`

Optional:

- `primary_keys` (List of String) Primary key columns for this table. Rows are deduplicated by these keys, keeping the latest file. Leave empty to append.



<a id="nestedatt--source--mysql--catalog--schemas--tables--target_option"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.target_option`

Optional:

- `clickhouse` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--target_option--clickhouse))
- `file_sink` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--target_option--file_sink))

<a id="nestedatt--source--mysql--catalog--schemas--tables--target_option--clickhouse"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.target_option.clickhouse`

Optional:

- `order_by` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--target_option--clickhouse--order_by))
- `partitioning` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--target_option--clickhouse--partitioning))
- `sharding_key` (String) Sharding expression for this table. Defaults to a hash of its primary key, or rand() for a keyless table. Under Fivetran naming, use target column names

<a id="nestedatt--source--mysql--catalog--schemas--tables--target_option--clickhouse--order_by"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.target_option.clickhouse.order_by`

Optional:

- `entries` (List of String) ORDER BY entries such as ["country", "created_at", "id"]. Replaces the default primary key ordering. Values must be immutable per row. Under Fivetran naming, use target column names.


<a id="nestedatt--source--mysql--catalog--schemas--tables--target_option--clickhouse--partitioning"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.target_option.clickhouse.partitioning`

Optional:

- `expression` (String) PARTITION BY expression such as toYYYYMM(created_at). Values must be immutable per row, or updates and deletes leave stale rows in old partitions. Under Fivetran naming, use target column names.



<a id="nestedatt--source--mysql--catalog--schemas--tables--target_option--file_sink"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.target_option.file_sink`

Required:

- `fields` (Attributes List) (see [below for nested schema](#nestedatt--source--mysql--catalog--schemas--tables--target_option--file_sink--fields))

<a id="nestedatt--source--mysql--catalog--schemas--tables--target_option--file_sink--fields"></a>
### Nested Schema for `source.mysql.catalog.schemas.tables.target_option.file_sink.fields`

Required:

- `source_column` (String) Source column used to create this partition.

Optional:

- `name` (String) Optional folder key. Defaults to the final column name plus the transform suffix.
- `transform` (String)






<a id="nestedatt--source--mysql--catalog--column_hashing"></a>
### Nested Schema for `source.mysql.catalog.column_hashing`

Optional:

- `shared_secret` (String, Sensitive) Shared secret for keyed hashes. Created automatically when left blank. Reuse the same secret to produce matching hashes across connectors.



<a id="nestedatt--source--mysql--keyless_table_strategy"></a>
### Nested Schema for `source.mysql.keyless_table_strategy`

Optional:

- `append_only` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--keyless_table_strategy--append_only))
- `dedup_by_row_hash` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--keyless_table_strategy--dedup_by_row_hash))

<a id="nestedatt--source--mysql--keyless_table_strategy--append_only"></a>
### Nested Schema for `source.mysql.keyless_table_strategy.append_only`


<a id="nestedatt--source--mysql--keyless_table_strategy--dedup_by_row_hash"></a>
### Nested Schema for `source.mysql.keyless_table_strategy.dedup_by_row_hash`



<a id="nestedatt--source--mysql--ssl_mode"></a>
### Nested Schema for `source.mysql.ssl_mode`

Optional:

- `disable` (Attributes) Disable SSL encryption for the connection (see [below for nested schema](#nestedatt--source--mysql--ssl_mode--disable))
- `require` (Attributes) Require SSL encryption but do not verify the server certificate (see [below for nested schema](#nestedatt--source--mysql--ssl_mode--require))
- `verify_ca` (Attributes) Require SSL encryption and verify the server certificate against the CA (see [below for nested schema](#nestedatt--source--mysql--ssl_mode--verify_ca))
- `verify_identity` (Attributes) Require SSL encryption, verify the server certificate, and verify the server hostname (see [below for nested schema](#nestedatt--source--mysql--ssl_mode--verify_identity))

<a id="nestedatt--source--mysql--ssl_mode--disable"></a>
### Nested Schema for `source.mysql.ssl_mode.disable`


<a id="nestedatt--source--mysql--ssl_mode--require"></a>
### Nested Schema for `source.mysql.ssl_mode.require`


<a id="nestedatt--source--mysql--ssl_mode--verify_ca"></a>
### Nested Schema for `source.mysql.ssl_mode.verify_ca`

Optional:

- `ca_file` (String, Sensitive) CA certificate content for verifying the server's SSL certificate


<a id="nestedatt--source--mysql--ssl_mode--verify_identity"></a>
### Nested Schema for `source.mysql.ssl_mode.verify_identity`

Optional:

- `ca_file` (String, Sensitive) CA certificate content for verifying the server's SSL certificate and hostname



<a id="nestedatt--source--mysql--system_columns"></a>
### Nested Schema for `source.mysql.system_columns`

Optional:

- `lsn` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--system_columns--lsn))
- `op` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--system_columns--op))
- `source` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--system_columns--source))
- `synced_at` (Attributes) (see [below for nested schema](#nestedatt--source--mysql--system_columns--synced_at))

<a id="nestedatt--source--mysql--system_columns--lsn"></a>
### Nested Schema for `source.mysql.system_columns.lsn`


<a id="nestedatt--source--mysql--system_columns--op"></a>
### Nested Schema for `source.mysql.system_columns.op`

Optional:

- `encoding` (String)
- `snapshot_as_read` (Boolean) Show snapshot rows as read (r/4/read) instead of insert


<a id="nestedatt--source--mysql--system_columns--source"></a>
### Nested Schema for `source.mysql.system_columns.source`


<a id="nestedatt--source--mysql--system_columns--synced_at"></a>
### Nested Schema for `source.mysql.system_columns.synced_at`



<a id="nestedatt--source--mysql--tunnel"></a>
### Nested Schema for `source.mysql.tunnel`

Optional:

- `ssh` (Attributes) Tunnel through an SSH bastion host (see [below for nested schema](#nestedatt--source--mysql--tunnel--ssh))

<a id="nestedatt--source--mysql--tunnel--ssh"></a>
### Nested Schema for `source.mysql.tunnel.ssh`

Required:

- `auth` (Attributes) How to authenticate against the bastion (see [below for nested schema](#nestedatt--source--mysql--tunnel--ssh--auth))
- `bastion_host` (String) Hostname or IP of the SSH bastion server
- `user` (String) SSH username on the bastion server

Optional:

- `bastion_alternates` (List of String) Fallback bastion hostnames, tried in order if the primary is unreachable
- `bastion_port` (Number) SSH port on the bastion server

<a id="nestedatt--source--mysql--tunnel--ssh--auth"></a>
### Nested Schema for `source.mysql.tunnel.ssh.auth`

Optional:

- `bring_your_own_key` (Attributes) Paste your own private key (see [below for nested schema](#nestedatt--source--mysql--tunnel--ssh--auth--bring_your_own_key))
- `generated_key` (Attributes) Supermetal generates the keypair; you install the public key on the bastion (see [below for nested schema](#nestedatt--source--mysql--tunnel--ssh--auth--generated_key))

<a id="nestedatt--source--mysql--tunnel--ssh--auth--bring_your_own_key"></a>
### Nested Schema for `source.mysql.tunnel.ssh.auth.bring_your_own_key`

Required:

- `private_key` (String, Sensitive) OpenSSH-encoded private key


<a id="nestedatt--source--mysql--tunnel--ssh--auth--generated_key"></a>
### Nested Schema for `source.mysql.tunnel.ssh.auth.generated_key`

Required:

- `private_key` (String, Sensitive) Private key (managed by Supermetal)
- `public_key` (String) Public key — add this line to ~/.ssh/authorized_keys on your bastion






<a id="nestedatt--source--oracle"></a>
### Nested Schema for `source.oracle`

Required:

- `connect_string` (String) Oracle connection string ("//localhost:1521/ORCLCDB")
- `password` (String, Sensitive) Oracle database password
- `replication_type` (Attributes) Replication method and its specific settings (see [below for nested schema](#nestedatt--source--oracle--replication_type))
- `user` (String) Oracle database username

Optional:

- `catalog` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog))
- `keyless_table_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--keyless_table_strategy))
- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `parallel_snapshots_enabled` (Boolean) Use parallel snapshots for initial data synchronization
- `pdb` (String) Pluggable Database (PDB) name
- `system_columns` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--system_columns))

<a id="nestedatt--source--oracle--replication_type"></a>
### Nested Schema for `source.oracle.replication_type`

Optional:

- `log_miner` (Attributes) Capture data changes using Oracle LogMiner (see [below for nested schema](#nestedatt--source--oracle--replication_type--log_miner))

<a id="nestedatt--source--oracle--replication_type--log_miner"></a>
### Nested Schema for `source.oracle.replication_type.log_miner`

Optional:

- `committed_data_only` (Boolean) Only capture committed transactions from LogMiner sessions
- `dict` (String)
- `max_buffer_memory_size_per_tx` (Number) Max memory per transaction before flushing (bytes)
- `poll_interval_secs` (Number) How often to poll for new changes (seconds)



<a id="nestedatt--source--oracle--catalog"></a>
### Nested Schema for `source.oracle.catalog`

Required:

- `name` (String)
- `schemas` (Attributes Map) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas))

Optional:

- `column_hashing` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--column_hashing))
- `default_action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--oracle--catalog--schemas"></a>
### Nested Schema for `source.oracle.catalog.schemas`

Required:

- `tables` (Attributes Map) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables))

Optional:

- `action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--oracle--catalog--schemas--tables"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables`

Optional:

- `action` (String)
- `columns` (Attributes Map) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--columns))
- `history_enabled` (Boolean) Include or exclude this table when history Table Selection is Catalog Opt In or Catalog Opt Out. Unset inherits the sink setting.
- `iceberg_partition_spec` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--migration_strategy))
- `on_mongo_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--on_mongo_type_conflict))
- `snapshot_filter` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--snapshot_filter))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--source_option))
- `target_option` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--target_option))
- `unlisted_action` (String)

<a id="nestedatt--source--oracle--catalog--schemas--tables--columns"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.columns`

Optional:

- `action` (String)
- `hash` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--columns--hash))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--columns--source_option))

<a id="nestedatt--source--oracle--catalog--schemas--tables--columns--hash"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.columns.hash`

Optional:

- `hmac_sha256` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--columns--hash--hmac_sha256))
- `xxh3_128` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--columns--hash--xxh3_128))

<a id="nestedatt--source--oracle--catalog--schemas--tables--columns--hash--hmac_sha256"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.columns.hash.hmac_sha256`


<a id="nestedatt--source--oracle--catalog--schemas--tables--columns--hash--xxh3_128"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.columns.hash.xxh3_128`



<a id="nestedatt--source--oracle--catalog--schemas--tables--columns--source_option"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.columns.source_option`

Optional:

- `mysql` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--columns--source_option--mysql))

<a id="nestedatt--source--oracle--catalog--schemas--tables--columns--source_option--mysql"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.columns.source_option.mysql`

Optional:

- `tinyint1_mode` (String)




<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec`

Required:

- `fields` (Attributes List) Partition fields, applied in order (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields))

<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec.fields`

Required:

- `source_column` (String) Source column name
- `transform` (Attributes) Transform applied to the source column (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform))

Optional:

- `name` (String) Partition column name in Iceberg. Defaults to {source_column}_{transform} (e.g. created_at_day)

<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec.fields.transform`

Optional:

- `bucket` (Attributes) Hash into a fixed number of buckets (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket))
- `day` (Attributes) Day of a date or timestamp (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day))
- `hour` (Attributes) Hour of a timestamp (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour))
- `identity` (Attributes) Source value, unchanged (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity))
- `month` (Attributes) Month of a date or timestamp (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month))
- `truncate` (Attributes) Truncate to a fixed width (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate))
- `year` (Attributes) Year of a date or timestamp (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year))

<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec.fields.transform.bucket`

Optional:

- `num_buckets` (Number) Number of hash buckets


<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec.fields.transform.day`


<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec.fields.transform.hour`


<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec.fields.transform.identity`


<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec.fields.transform.month`


<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec.fields.transform.truncate`

Optional:

- `width` (Number) Truncation width: characters for strings, bytes for binary, modulus for integers and decimals


<a id="nestedatt--source--oracle--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.iceberg_partition_spec.fields.transform.year`





<a id="nestedatt--source--oracle--catalog--schemas--tables--migration_strategy"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--source--oracle--catalog--schemas--tables--on_mongo_type_conflict"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.on_mongo_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--on_mongo_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--on_mongo_type_conflict--widentostring))

<a id="nestedatt--source--oracle--catalog--schemas--tables--on_mongo_type_conflict--coerce"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.on_mongo_type_conflict.coerce`


<a id="nestedatt--source--oracle--catalog--schemas--tables--on_mongo_type_conflict--widentostring"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.on_mongo_type_conflict.widentostring`



<a id="nestedatt--source--oracle--catalog--schemas--tables--snapshot_filter"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.snapshot_filter`

Optional:

- `string_filter` (Attributes) Raw predicate (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--snapshot_filter--string_filter))

<a id="nestedatt--source--oracle--catalog--schemas--tables--snapshot_filter--string_filter"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.snapshot_filter.string_filter`

Required:

- `predicate` (String) A SQL Server condition without the WHERE keyword



<a id="nestedatt--source--oracle--catalog--schemas--tables--source_option"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.source_option`

Optional:

- `file` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--source_option--file))

<a id="nestedatt--source--oracle--catalog--schemas--tables--source_option--file"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.source_option.file`

Optional:

- `primary_keys` (List of String) Primary key columns for this table. Rows are deduplicated by these keys, keeping the latest file. Leave empty to append.



<a id="nestedatt--source--oracle--catalog--schemas--tables--target_option"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.target_option`

Optional:

- `clickhouse` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--target_option--clickhouse))
- `file_sink` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--target_option--file_sink))

<a id="nestedatt--source--oracle--catalog--schemas--tables--target_option--clickhouse"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.target_option.clickhouse`

Optional:

- `order_by` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--target_option--clickhouse--order_by))
- `partitioning` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--target_option--clickhouse--partitioning))
- `sharding_key` (String) Sharding expression for this table. Defaults to a hash of its primary key, or rand() for a keyless table. Under Fivetran naming, use target column names

<a id="nestedatt--source--oracle--catalog--schemas--tables--target_option--clickhouse--order_by"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.target_option.clickhouse.order_by`

Optional:

- `entries` (List of String) ORDER BY entries such as ["country", "created_at", "id"]. Replaces the default primary key ordering. Values must be immutable per row. Under Fivetran naming, use target column names.


<a id="nestedatt--source--oracle--catalog--schemas--tables--target_option--clickhouse--partitioning"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.target_option.clickhouse.partitioning`

Optional:

- `expression` (String) PARTITION BY expression such as toYYYYMM(created_at). Values must be immutable per row, or updates and deletes leave stale rows in old partitions. Under Fivetran naming, use target column names.



<a id="nestedatt--source--oracle--catalog--schemas--tables--target_option--file_sink"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.target_option.file_sink`

Required:

- `fields` (Attributes List) (see [below for nested schema](#nestedatt--source--oracle--catalog--schemas--tables--target_option--file_sink--fields))

<a id="nestedatt--source--oracle--catalog--schemas--tables--target_option--file_sink--fields"></a>
### Nested Schema for `source.oracle.catalog.schemas.tables.target_option.file_sink.fields`

Required:

- `source_column` (String) Source column used to create this partition.

Optional:

- `name` (String) Optional folder key. Defaults to the final column name plus the transform suffix.
- `transform` (String)






<a id="nestedatt--source--oracle--catalog--column_hashing"></a>
### Nested Schema for `source.oracle.catalog.column_hashing`

Optional:

- `shared_secret` (String, Sensitive) Shared secret for keyed hashes. Created automatically when left blank. Reuse the same secret to produce matching hashes across connectors.



<a id="nestedatt--source--oracle--keyless_table_strategy"></a>
### Nested Schema for `source.oracle.keyless_table_strategy`

Optional:

- `append_only` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--keyless_table_strategy--append_only))
- `dedup_by_row_hash` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--keyless_table_strategy--dedup_by_row_hash))

<a id="nestedatt--source--oracle--keyless_table_strategy--append_only"></a>
### Nested Schema for `source.oracle.keyless_table_strategy.append_only`


<a id="nestedatt--source--oracle--keyless_table_strategy--dedup_by_row_hash"></a>
### Nested Schema for `source.oracle.keyless_table_strategy.dedup_by_row_hash`



<a id="nestedatt--source--oracle--system_columns"></a>
### Nested Schema for `source.oracle.system_columns`

Optional:

- `lsn` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--system_columns--lsn))
- `op` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--system_columns--op))
- `source` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--system_columns--source))
- `synced_at` (Attributes) (see [below for nested schema](#nestedatt--source--oracle--system_columns--synced_at))

<a id="nestedatt--source--oracle--system_columns--lsn"></a>
### Nested Schema for `source.oracle.system_columns.lsn`


<a id="nestedatt--source--oracle--system_columns--op"></a>
### Nested Schema for `source.oracle.system_columns.op`

Optional:

- `encoding` (String)
- `snapshot_as_read` (Boolean) Show snapshot rows as read (r/4/read) instead of insert


<a id="nestedatt--source--oracle--system_columns--source"></a>
### Nested Schema for `source.oracle.system_columns.source`


<a id="nestedatt--source--oracle--system_columns--synced_at"></a>
### Nested Schema for `source.oracle.system_columns.synced_at`




<a id="nestedatt--source--postgres"></a>
### Nested Schema for `source.postgres`

Required:

- `database` (String) Name of the database to connect to
- `host` (String) Database server hostname or IP address ("localhost" or "mydb.123456789012.us-east-1.rds.amazonaws.com")
- `password` (String, Sensitive) Password for database authentication
- `replication_type` (Attributes) Choose a replication type (see [below for nested schema](#nestedatt--source--postgres--replication_type))
- `user` (String) Username for database authentication

Optional:

- `catalog` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog))
- `keyless_table_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--keyless_table_strategy))
- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `operation_lock_timeout_seconds` (Number) Enables fail-fast behavior for data operations (COPY, INSERT, MERGE) by setting a `lock_timeout`. This prevents operations from waiting indefinitely when tables are locked by either long running transactions, DDL or Maintenance operations. Disabled by default, operations wait indefinitely. Set to a non-zero value (e.g., '60') to let operations fail-fast. https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-LOCK-TIMEOUT
- `parallel_snapshots_enabled` (Boolean) Use parallel snapshots for initial data synchronization
- `partitions_as_root` (Boolean) Sync partitioned tables as a single root table instead of one table per partition. Applies to logical replication only.
- `port` (Number) Port number for the PostgreSQL server
- `ssl_cert` (String, Sensitive) Client's SSL certificate content
- `ssl_key` (String, Sensitive) Client's private SSL key content
- `ssl_mode` (String) SSL connection mode for the PostgreSQL server
- `ssl_root_cert` (String, Sensitive) SSL root certificate content for server verification
- `system_columns` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--system_columns))
- `tunnel` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--tunnel))

<a id="nestedatt--source--postgres--replication_type"></a>
### Nested Schema for `source.postgres.replication_type`

Optional:

- `logical_replication` (Attributes) Use logical replication (see [below for nested schema](#nestedatt--source--postgres--replication_type--logical_replication))
- `query_based` (Attributes) Use xmin column for change detection without publications or replication slots (see [below for nested schema](#nestedatt--source--postgres--replication_type--query_based))
- `snapshot` (Attributes) Initial snapshot / backfill only (see [below for nested schema](#nestedatt--source--postgres--replication_type--snapshot))

<a id="nestedatt--source--postgres--replication_type--logical_replication"></a>
### Nested Schema for `source.postgres.replication_type.logical_replication`

Optional:

- `publication_name` (String) Existing publication to subscribe to. Superusers can leave this empty to create one automatically.
- `replica_identity_management` (String)
- `retry_window_seconds` (Number) Maximum time window (in seconds) to retry transient connection errors before failing. Defaults to 300 seconds.
- `skip_snapshots` (Boolean) Skip the initial snapshot/backfill and start streaming changes from the replication slot's consistent point. Use when existing data does not need to be replicated.
- `toast_mode` (String)


<a id="nestedatt--source--postgres--replication_type--query_based"></a>
### Nested Schema for `source.postgres.replication_type.query_based`

Optional:

- `delete_tracking` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--replication_type--query_based--delete_tracking))
- `max_skip_cycles` (Number) Sync cycles a table may skip while statistics show no change. After this many skips it scans anyway to catch lagging counters. Set to 0 to scan every table on every cycle.
- `poll_interval_seconds` (Number) Seconds between sync cycles for inserts and updates

<a id="nestedatt--source--postgres--replication_type--query_based--delete_tracking"></a>
### Nested Schema for `source.postgres.replication_type.query_based.delete_tracking`

Optional:

- `enabled` (Attributes) Track deletes by storing primary keys locally (see [below for nested schema](#nestedatt--source--postgres--replication_type--query_based--delete_tracking--enabled))

<a id="nestedatt--source--postgres--replication_type--query_based--delete_tracking--enabled"></a>
### Nested Schema for `source.postgres.replication_type.query_based.delete_tracking.enabled`

Optional:

- `pk_index_store` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--replication_type--query_based--delete_tracking--enabled--pk_index_store))
- `poll_interval_seconds` (Number) Seconds between delete detection cycles. Set to 0 to run every sync cycle.

<a id="nestedatt--source--postgres--replication_type--query_based--delete_tracking--enabled--pk_index_store"></a>
### Nested Schema for `source.postgres.replication_type.query_based.delete_tracking.enabled.pk_index_store`

Required:

- `url` (String) URL: "s3://mybucket", "azure://mycontainer", "gs://mybucket", "file:///absolute/path", "gdrive:///optional/root", "dropbox:///optional/root", "sftp://host:22/optional/root"

Optional:

- `allow_http` (Boolean) Allow HTTP connections (default: false, HTTPS only)
- `allow_invalid_certificates` (Boolean) Allow invalid/self-signed certificates (default: false)
- `max_concurrent_parts` (Number) Max concurrent part uploads per file. Set to 1 for cross-region or to prevent part upload failures and timeouts due to limited bandwidth.
- `max_concurrent_requests` (Number) Max concurrent requests to the object store. 0 means no limit.
- `options` (Attributes Map) Configuration options (key-value pairs)

S3: [{"name": "region", "value": "us-east-1"}, {"name": "access_key_id", "value": "AKIA..."}, {"name": "secret_access_key", "value": "..."}]

Azure: [{"name": "account_name", "value": "myaccount"}, {"name": "access_key", "value": "..."} or {"name": "sas_token", "value": "sp=..."}]

GCS (service account): [{"name": "service_account_key", "value": "{...JSON...}"}]

GCS (Application Default Credentials): []

GCS (S3-compatible HMAC): [{"name": "access_key_id", "value": "GOOG1E..."}, {"name": "secret_access_key", "value": "..."}]

Google Drive and Dropbox access token: [{"name": "auth_type", "value": "access_token"}, {"name": "access_token", "value": "..."}]

Google Drive and Dropbox refresh token: [{"name": "auth_type", "value": "refresh_token"}, {"name": "refresh_token", "value": "..."}, {"name": "client_id", "value": "..."}, {"name": "client_secret", "value": "..."}]

SFTP key authentication: [{"name": "user", "value": "alice"}, {"name": "private_key", "value": "-----BEGIN OPENSSH PRIVATE KEY-----..."}, {"name": "server_public_key", "value": "ssh-ed25519 AAAA..."}] (see [below for nested schema](#nestedatt--source--postgres--replication_type--query_based--delete_tracking--enabled--pk_index_store--options))
- `root_certificate_pem` (String, Sensitive) PEM-encoded root certificate(s) for TLS verification

<a id="nestedatt--source--postgres--replication_type--query_based--delete_tracking--enabled--pk_index_store--options"></a>
### Nested Schema for `source.postgres.replication_type.query_based.delete_tracking.enabled.pk_index_store.options`

Required:

- `value` (String, Sensitive) Option value






<a id="nestedatt--source--postgres--replication_type--snapshot"></a>
### Nested Schema for `source.postgres.replication_type.snapshot`



<a id="nestedatt--source--postgres--catalog"></a>
### Nested Schema for `source.postgres.catalog`

Required:

- `name` (String)
- `schemas` (Attributes Map) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas))

Optional:

- `column_hashing` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--column_hashing))
- `default_action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--postgres--catalog--schemas"></a>
### Nested Schema for `source.postgres.catalog.schemas`

Required:

- `tables` (Attributes Map) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables))

Optional:

- `action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--postgres--catalog--schemas--tables"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables`

Optional:

- `action` (String)
- `columns` (Attributes Map) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--columns))
- `history_enabled` (Boolean) Include or exclude this table when history Table Selection is Catalog Opt In or Catalog Opt Out. Unset inherits the sink setting.
- `iceberg_partition_spec` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--migration_strategy))
- `on_mongo_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--on_mongo_type_conflict))
- `snapshot_filter` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--snapshot_filter))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--source_option))
- `target_option` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--target_option))
- `unlisted_action` (String)

<a id="nestedatt--source--postgres--catalog--schemas--tables--columns"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.columns`

Optional:

- `action` (String)
- `hash` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--columns--hash))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--columns--source_option))

<a id="nestedatt--source--postgres--catalog--schemas--tables--columns--hash"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.columns.hash`

Optional:

- `hmac_sha256` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--columns--hash--hmac_sha256))
- `xxh3_128` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--columns--hash--xxh3_128))

<a id="nestedatt--source--postgres--catalog--schemas--tables--columns--hash--hmac_sha256"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.columns.hash.hmac_sha256`


<a id="nestedatt--source--postgres--catalog--schemas--tables--columns--hash--xxh3_128"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.columns.hash.xxh3_128`



<a id="nestedatt--source--postgres--catalog--schemas--tables--columns--source_option"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.columns.source_option`

Optional:

- `mysql` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--columns--source_option--mysql))

<a id="nestedatt--source--postgres--catalog--schemas--tables--columns--source_option--mysql"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.columns.source_option.mysql`

Optional:

- `tinyint1_mode` (String)




<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec`

Required:

- `fields` (Attributes List) Partition fields, applied in order (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields))

<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec.fields`

Required:

- `source_column` (String) Source column name
- `transform` (Attributes) Transform applied to the source column (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform))

Optional:

- `name` (String) Partition column name in Iceberg. Defaults to {source_column}_{transform} (e.g. created_at_day)

<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec.fields.transform`

Optional:

- `bucket` (Attributes) Hash into a fixed number of buckets (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket))
- `day` (Attributes) Day of a date or timestamp (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day))
- `hour` (Attributes) Hour of a timestamp (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour))
- `identity` (Attributes) Source value, unchanged (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity))
- `month` (Attributes) Month of a date or timestamp (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month))
- `truncate` (Attributes) Truncate to a fixed width (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate))
- `year` (Attributes) Year of a date or timestamp (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year))

<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec.fields.transform.bucket`

Optional:

- `num_buckets` (Number) Number of hash buckets


<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec.fields.transform.day`


<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec.fields.transform.hour`


<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec.fields.transform.identity`


<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec.fields.transform.month`


<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec.fields.transform.truncate`

Optional:

- `width` (Number) Truncation width: characters for strings, bytes for binary, modulus for integers and decimals


<a id="nestedatt--source--postgres--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.iceberg_partition_spec.fields.transform.year`





<a id="nestedatt--source--postgres--catalog--schemas--tables--migration_strategy"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--source--postgres--catalog--schemas--tables--on_mongo_type_conflict"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.on_mongo_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--on_mongo_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--on_mongo_type_conflict--widentostring))

<a id="nestedatt--source--postgres--catalog--schemas--tables--on_mongo_type_conflict--coerce"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.on_mongo_type_conflict.coerce`


<a id="nestedatt--source--postgres--catalog--schemas--tables--on_mongo_type_conflict--widentostring"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.on_mongo_type_conflict.widentostring`



<a id="nestedatt--source--postgres--catalog--schemas--tables--snapshot_filter"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.snapshot_filter`

Optional:

- `string_filter` (Attributes) Raw predicate (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--snapshot_filter--string_filter))

<a id="nestedatt--source--postgres--catalog--schemas--tables--snapshot_filter--string_filter"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.snapshot_filter.string_filter`

Required:

- `predicate` (String) A SQL Server condition without the WHERE keyword



<a id="nestedatt--source--postgres--catalog--schemas--tables--source_option"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.source_option`

Optional:

- `file` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--source_option--file))

<a id="nestedatt--source--postgres--catalog--schemas--tables--source_option--file"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.source_option.file`

Optional:

- `primary_keys` (List of String) Primary key columns for this table. Rows are deduplicated by these keys, keeping the latest file. Leave empty to append.



<a id="nestedatt--source--postgres--catalog--schemas--tables--target_option"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.target_option`

Optional:

- `clickhouse` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--target_option--clickhouse))
- `file_sink` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--target_option--file_sink))

<a id="nestedatt--source--postgres--catalog--schemas--tables--target_option--clickhouse"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.target_option.clickhouse`

Optional:

- `order_by` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--target_option--clickhouse--order_by))
- `partitioning` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--target_option--clickhouse--partitioning))
- `sharding_key` (String) Sharding expression for this table. Defaults to a hash of its primary key, or rand() for a keyless table. Under Fivetran naming, use target column names

<a id="nestedatt--source--postgres--catalog--schemas--tables--target_option--clickhouse--order_by"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.target_option.clickhouse.order_by`

Optional:

- `entries` (List of String) ORDER BY entries such as ["country", "created_at", "id"]. Replaces the default primary key ordering. Values must be immutable per row. Under Fivetran naming, use target column names.


<a id="nestedatt--source--postgres--catalog--schemas--tables--target_option--clickhouse--partitioning"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.target_option.clickhouse.partitioning`

Optional:

- `expression` (String) PARTITION BY expression such as toYYYYMM(created_at). Values must be immutable per row, or updates and deletes leave stale rows in old partitions. Under Fivetran naming, use target column names.



<a id="nestedatt--source--postgres--catalog--schemas--tables--target_option--file_sink"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.target_option.file_sink`

Required:

- `fields` (Attributes List) (see [below for nested schema](#nestedatt--source--postgres--catalog--schemas--tables--target_option--file_sink--fields))

<a id="nestedatt--source--postgres--catalog--schemas--tables--target_option--file_sink--fields"></a>
### Nested Schema for `source.postgres.catalog.schemas.tables.target_option.file_sink.fields`

Required:

- `source_column` (String) Source column used to create this partition.

Optional:

- `name` (String) Optional folder key. Defaults to the final column name plus the transform suffix.
- `transform` (String)






<a id="nestedatt--source--postgres--catalog--column_hashing"></a>
### Nested Schema for `source.postgres.catalog.column_hashing`

Optional:

- `shared_secret` (String, Sensitive) Shared secret for keyed hashes. Created automatically when left blank. Reuse the same secret to produce matching hashes across connectors.



<a id="nestedatt--source--postgres--keyless_table_strategy"></a>
### Nested Schema for `source.postgres.keyless_table_strategy`

Optional:

- `append_only` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--keyless_table_strategy--append_only))
- `dedup_by_row_hash` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--keyless_table_strategy--dedup_by_row_hash))

<a id="nestedatt--source--postgres--keyless_table_strategy--append_only"></a>
### Nested Schema for `source.postgres.keyless_table_strategy.append_only`


<a id="nestedatt--source--postgres--keyless_table_strategy--dedup_by_row_hash"></a>
### Nested Schema for `source.postgres.keyless_table_strategy.dedup_by_row_hash`



<a id="nestedatt--source--postgres--system_columns"></a>
### Nested Schema for `source.postgres.system_columns`

Optional:

- `lsn` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--system_columns--lsn))
- `op` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--system_columns--op))
- `source` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--system_columns--source))
- `synced_at` (Attributes) (see [below for nested schema](#nestedatt--source--postgres--system_columns--synced_at))

<a id="nestedatt--source--postgres--system_columns--lsn"></a>
### Nested Schema for `source.postgres.system_columns.lsn`


<a id="nestedatt--source--postgres--system_columns--op"></a>
### Nested Schema for `source.postgres.system_columns.op`

Optional:

- `encoding` (String)
- `snapshot_as_read` (Boolean) Show snapshot rows as read (r/4/read) instead of insert


<a id="nestedatt--source--postgres--system_columns--source"></a>
### Nested Schema for `source.postgres.system_columns.source`


<a id="nestedatt--source--postgres--system_columns--synced_at"></a>
### Nested Schema for `source.postgres.system_columns.synced_at`



<a id="nestedatt--source--postgres--tunnel"></a>
### Nested Schema for `source.postgres.tunnel`

Optional:

- `ssh` (Attributes) Tunnel through an SSH bastion host (see [below for nested schema](#nestedatt--source--postgres--tunnel--ssh))

<a id="nestedatt--source--postgres--tunnel--ssh"></a>
### Nested Schema for `source.postgres.tunnel.ssh`

Required:

- `auth` (Attributes) How to authenticate against the bastion (see [below for nested schema](#nestedatt--source--postgres--tunnel--ssh--auth))
- `bastion_host` (String) Hostname or IP of the SSH bastion server
- `user` (String) SSH username on the bastion server

Optional:

- `bastion_alternates` (List of String) Fallback bastion hostnames, tried in order if the primary is unreachable
- `bastion_port` (Number) SSH port on the bastion server

<a id="nestedatt--source--postgres--tunnel--ssh--auth"></a>
### Nested Schema for `source.postgres.tunnel.ssh.auth`

Optional:

- `bring_your_own_key` (Attributes) Paste your own private key (see [below for nested schema](#nestedatt--source--postgres--tunnel--ssh--auth--bring_your_own_key))
- `generated_key` (Attributes) Supermetal generates the keypair; you install the public key on the bastion (see [below for nested schema](#nestedatt--source--postgres--tunnel--ssh--auth--generated_key))

<a id="nestedatt--source--postgres--tunnel--ssh--auth--bring_your_own_key"></a>
### Nested Schema for `source.postgres.tunnel.ssh.auth.bring_your_own_key`

Required:

- `private_key` (String, Sensitive) OpenSSH-encoded private key


<a id="nestedatt--source--postgres--tunnel--ssh--auth--generated_key"></a>
### Nested Schema for `source.postgres.tunnel.ssh.auth.generated_key`

Required:

- `private_key` (String, Sensitive) Private key (managed by Supermetal)
- `public_key` (String) Public key — add this line to ~/.ssh/authorized_keys on your bastion






<a id="nestedatt--source--sqlserver"></a>
### Nested Schema for `source.sqlserver`

Required:

- `auth` (Attributes) Authentication method and its credentials (see [below for nested schema](#nestedatt--source--sqlserver--auth))
- `database` (String) Name of the database to connect to
- `host` (String) SQL Server instance hostname or IP address ("myserver.database.windows.net" or "192.168.0.10")
- `replication_type` (Attributes) Replication type: CDC for ongoing replication or Snapshot for one-time load (see [below for nested schema](#nestedatt--source--sqlserver--replication_type))

Optional:

- `application_intent` (String) Connection intent sent to SQL Server for source reads
- `catalog` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog))
- `keyless_table_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--keyless_table_strategy))
- `max_pool_size` (Number) Maximum number of connections in the connection pool (0 for default)
- `parallel_snapshots_enabled` (Boolean) Use parallel snapshots for initial data synchronization
- `port` (Number) Port number for the SQL Server instance
- `snapshot_isolation` (String) Snapshot isolation behavior during snapshot reads
- `ssl_mode` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--ssl_mode))
- `system_columns` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--system_columns))
- `tunnel` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--tunnel))

<a id="nestedatt--source--sqlserver--auth"></a>
### Nested Schema for `source.sqlserver.auth`

Optional:

- `activedirectory` (Attributes) Azure Active Directory Authentication (access token) (see [below for nested schema](#nestedatt--source--sqlserver--auth--activedirectory))
- `standard` (Attributes) SQL Server Authentication (username and password) (see [below for nested schema](#nestedatt--source--sqlserver--auth--standard))
- `windows` (Attributes) Windows Authentication (username and password) (see [below for nested schema](#nestedatt--source--sqlserver--auth--windows))

<a id="nestedatt--source--sqlserver--auth--activedirectory"></a>
### Nested Schema for `source.sqlserver.auth.activedirectory`

Required:

- `token` (String, Sensitive) Azure Active Directory access token


<a id="nestedatt--source--sqlserver--auth--standard"></a>
### Nested Schema for `source.sqlserver.auth.standard`

Required:

- `password` (String, Sensitive) SQL Server login password
- `user` (String) SQL Server login username


<a id="nestedatt--source--sqlserver--auth--windows"></a>
### Nested Schema for `source.sqlserver.auth.windows`

Required:

- `password` (String, Sensitive) Windows password
- `user` (String) Windows username (DOMAIN\\user or user@fully.qualified.domain)



<a id="nestedatt--source--sqlserver--replication_type"></a>
### Nested Schema for `source.sqlserver.replication_type`

Optional:

- `capture_table_replication` (Attributes) Use Change Data Capture (CDC) for ongoing replication (see [below for nested schema](#nestedatt--source--sqlserver--replication_type--capture_table_replication))
- `snapshot` (Attributes) Initial snapshot / backfill only (see [below for nested schema](#nestedatt--source--sqlserver--replication_type--snapshot))

<a id="nestedatt--source--sqlserver--replication_type--capture_table_replication"></a>
### Nested Schema for `source.sqlserver.replication_type.capture_table_replication`

Optional:

- `cdc_management` (String)
- `cdc_max_scans` (Number) Maximum number of scan cycles per polling interval for CDC
- `cdc_max_trans` (Number) Maximum number of transactions to process in a single polling cycle for CDC
- `cdc_poll_interval_secs` (Number) Polling interval in seconds to check for new CDC changes
- `skip_snapshot` (Boolean) Skip the initial snapshot and start CDC from the current max LSN
- `skip_tables_without_ct` (Boolean) Skip syncing tables without CDC capture instances instead of failing
- `transactional_cdc_enabled` (Boolean) Enable transactionally consistent CDC processing


<a id="nestedatt--source--sqlserver--replication_type--snapshot"></a>
### Nested Schema for `source.sqlserver.replication_type.snapshot`



<a id="nestedatt--source--sqlserver--catalog"></a>
### Nested Schema for `source.sqlserver.catalog`

Required:

- `name` (String)
- `schemas` (Attributes Map) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas))

Optional:

- `column_hashing` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--column_hashing))
- `default_action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--sqlserver--catalog--schemas"></a>
### Nested Schema for `source.sqlserver.catalog.schemas`

Required:

- `tables` (Attributes Map) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables))

Optional:

- `action` (String)
- `unlisted_action` (String)

<a id="nestedatt--source--sqlserver--catalog--schemas--tables"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables`

Optional:

- `action` (String)
- `columns` (Attributes Map) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--columns))
- `history_enabled` (Boolean) Include or exclude this table when history Table Selection is Catalog Opt In or Catalog Opt Out. Unset inherits the sink setting.
- `iceberg_partition_spec` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec))
- `migration_strategy` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--migration_strategy))
- `on_mongo_type_conflict` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--on_mongo_type_conflict))
- `snapshot_filter` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--snapshot_filter))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--source_option))
- `target_option` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--target_option))
- `unlisted_action` (String)

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--columns"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.columns`

Optional:

- `action` (String)
- `hash` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--columns--hash))
- `source_option` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--columns--source_option))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--columns--hash"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.columns.hash`

Optional:

- `hmac_sha256` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--columns--hash--hmac_sha256))
- `xxh3_128` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--columns--hash--xxh3_128))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--columns--hash--hmac_sha256"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.columns.hash.hmac_sha256`


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--columns--hash--xxh3_128"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.columns.hash.xxh3_128`



<a id="nestedatt--source--sqlserver--catalog--schemas--tables--columns--source_option"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.columns.source_option`

Optional:

- `mysql` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--columns--source_option--mysql))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--columns--source_option--mysql"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.columns.source_option.mysql`

Optional:

- `tinyint1_mode` (String)




<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec`

Required:

- `fields` (Attributes List) Partition fields, applied in order (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec.fields`

Required:

- `source_column` (String) Source column name
- `transform` (Attributes) Transform applied to the source column (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform))

Optional:

- `name` (String) Partition column name in Iceberg. Defaults to {source_column}_{transform} (e.g. created_at_day)

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec.fields.transform`

Optional:

- `bucket` (Attributes) Hash into a fixed number of buckets (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket))
- `day` (Attributes) Day of a date or timestamp (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day))
- `hour` (Attributes) Hour of a timestamp (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour))
- `identity` (Attributes) Source value, unchanged (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity))
- `month` (Attributes) Month of a date or timestamp (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month))
- `truncate` (Attributes) Truncate to a fixed width (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate))
- `year` (Attributes) Year of a date or timestamp (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--bucket"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec.fields.transform.bucket`

Optional:

- `num_buckets` (Number) Number of hash buckets


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--day"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec.fields.transform.day`


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--hour"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec.fields.transform.hour`


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--identity"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec.fields.transform.identity`


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--month"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec.fields.transform.month`


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--truncate"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec.fields.transform.truncate`

Optional:

- `width` (Number) Truncation width: characters for strings, bytes for binary, modulus for integers and decimals


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--iceberg_partition_spec--fields--transform--year"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.iceberg_partition_spec.fields.transform.year`





<a id="nestedatt--source--sqlserver--catalog--schemas--tables--migration_strategy"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.migration_strategy`

Optional:

- `allowed` (List of String)
- `disable_all` (Boolean)


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--on_mongo_type_conflict"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.on_mongo_type_conflict`

Optional:

- `coerce` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--on_mongo_type_conflict--coerce))
- `widentostring` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--on_mongo_type_conflict--widentostring))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--on_mongo_type_conflict--coerce"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.on_mongo_type_conflict.coerce`


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--on_mongo_type_conflict--widentostring"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.on_mongo_type_conflict.widentostring`



<a id="nestedatt--source--sqlserver--catalog--schemas--tables--snapshot_filter"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.snapshot_filter`

Optional:

- `string_filter` (Attributes) Raw predicate (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--snapshot_filter--string_filter))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--snapshot_filter--string_filter"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.snapshot_filter.string_filter`

Required:

- `predicate` (String) A SQL Server condition without the WHERE keyword



<a id="nestedatt--source--sqlserver--catalog--schemas--tables--source_option"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.source_option`

Optional:

- `file` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--source_option--file))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--source_option--file"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.source_option.file`

Optional:

- `primary_keys` (List of String) Primary key columns for this table. Rows are deduplicated by these keys, keeping the latest file. Leave empty to append.



<a id="nestedatt--source--sqlserver--catalog--schemas--tables--target_option"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.target_option`

Optional:

- `clickhouse` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--target_option--clickhouse))
- `file_sink` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--target_option--file_sink))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--target_option--clickhouse"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.target_option.clickhouse`

Optional:

- `order_by` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--target_option--clickhouse--order_by))
- `partitioning` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--target_option--clickhouse--partitioning))
- `sharding_key` (String) Sharding expression for this table. Defaults to a hash of its primary key, or rand() for a keyless table. Under Fivetran naming, use target column names

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--target_option--clickhouse--order_by"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.target_option.clickhouse.order_by`

Optional:

- `entries` (List of String) ORDER BY entries such as ["country", "created_at", "id"]. Replaces the default primary key ordering. Values must be immutable per row. Under Fivetran naming, use target column names.


<a id="nestedatt--source--sqlserver--catalog--schemas--tables--target_option--clickhouse--partitioning"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.target_option.clickhouse.partitioning`

Optional:

- `expression` (String) PARTITION BY expression such as toYYYYMM(created_at). Values must be immutable per row, or updates and deletes leave stale rows in old partitions. Under Fivetran naming, use target column names.



<a id="nestedatt--source--sqlserver--catalog--schemas--tables--target_option--file_sink"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.target_option.file_sink`

Required:

- `fields` (Attributes List) (see [below for nested schema](#nestedatt--source--sqlserver--catalog--schemas--tables--target_option--file_sink--fields))

<a id="nestedatt--source--sqlserver--catalog--schemas--tables--target_option--file_sink--fields"></a>
### Nested Schema for `source.sqlserver.catalog.schemas.tables.target_option.file_sink.fields`

Required:

- `source_column` (String) Source column used to create this partition.

Optional:

- `name` (String) Optional folder key. Defaults to the final column name plus the transform suffix.
- `transform` (String)






<a id="nestedatt--source--sqlserver--catalog--column_hashing"></a>
### Nested Schema for `source.sqlserver.catalog.column_hashing`

Optional:

- `shared_secret` (String, Sensitive) Shared secret for keyed hashes. Created automatically when left blank. Reuse the same secret to produce matching hashes across connectors.



<a id="nestedatt--source--sqlserver--keyless_table_strategy"></a>
### Nested Schema for `source.sqlserver.keyless_table_strategy`

Optional:

- `append_only` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--keyless_table_strategy--append_only))
- `dedup_by_row_hash` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--keyless_table_strategy--dedup_by_row_hash))

<a id="nestedatt--source--sqlserver--keyless_table_strategy--append_only"></a>
### Nested Schema for `source.sqlserver.keyless_table_strategy.append_only`


<a id="nestedatt--source--sqlserver--keyless_table_strategy--dedup_by_row_hash"></a>
### Nested Schema for `source.sqlserver.keyless_table_strategy.dedup_by_row_hash`



<a id="nestedatt--source--sqlserver--ssl_mode"></a>
### Nested Schema for `source.sqlserver.ssl_mode`

Optional:

- `disable` (Attributes) Disable SSL encryption for the connection (see [below for nested schema](#nestedatt--source--sqlserver--ssl_mode--disable))
- `enable` (Attributes) Enable SSL encryption for the connection (see [below for nested schema](#nestedatt--source--sqlserver--ssl_mode--enable))

<a id="nestedatt--source--sqlserver--ssl_mode--disable"></a>
### Nested Schema for `source.sqlserver.ssl_mode.disable`


<a id="nestedatt--source--sqlserver--ssl_mode--enable"></a>
### Nested Schema for `source.sqlserver.ssl_mode.enable`

Optional:

- `ca_file` (String, Sensitive) CA certificate content for verifying the server's SSL certificate



<a id="nestedatt--source--sqlserver--system_columns"></a>
### Nested Schema for `source.sqlserver.system_columns`

Optional:

- `lsn` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--system_columns--lsn))
- `op` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--system_columns--op))
- `source` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--system_columns--source))
- `synced_at` (Attributes) (see [below for nested schema](#nestedatt--source--sqlserver--system_columns--synced_at))

<a id="nestedatt--source--sqlserver--system_columns--lsn"></a>
### Nested Schema for `source.sqlserver.system_columns.lsn`


<a id="nestedatt--source--sqlserver--system_columns--op"></a>
### Nested Schema for `source.sqlserver.system_columns.op`

Optional:

- `encoding` (String)
- `snapshot_as_read` (Boolean) Show snapshot rows as read (r/4/read) instead of insert


<a id="nestedatt--source--sqlserver--system_columns--source"></a>
### Nested Schema for `source.sqlserver.system_columns.source`


<a id="nestedatt--source--sqlserver--system_columns--synced_at"></a>
### Nested Schema for `source.sqlserver.system_columns.synced_at`



<a id="nestedatt--source--sqlserver--tunnel"></a>
### Nested Schema for `source.sqlserver.tunnel`

Optional:

- `ssh` (Attributes) Tunnel through an SSH bastion host (see [below for nested schema](#nestedatt--source--sqlserver--tunnel--ssh))

<a id="nestedatt--source--sqlserver--tunnel--ssh"></a>
### Nested Schema for `source.sqlserver.tunnel.ssh`

Required:

- `auth` (Attributes) How to authenticate against the bastion (see [below for nested schema](#nestedatt--source--sqlserver--tunnel--ssh--auth))
- `bastion_host` (String) Hostname or IP of the SSH bastion server
- `user` (String) SSH username on the bastion server

Optional:

- `bastion_alternates` (List of String) Fallback bastion hostnames, tried in order if the primary is unreachable
- `bastion_port` (Number) SSH port on the bastion server

<a id="nestedatt--source--sqlserver--tunnel--ssh--auth"></a>
### Nested Schema for `source.sqlserver.tunnel.ssh.auth`

Optional:

- `bring_your_own_key` (Attributes) Paste your own private key (see [below for nested schema](#nestedatt--source--sqlserver--tunnel--ssh--auth--bring_your_own_key))
- `generated_key` (Attributes) Supermetal generates the keypair; you install the public key on the bastion (see [below for nested schema](#nestedatt--source--sqlserver--tunnel--ssh--auth--generated_key))

<a id="nestedatt--source--sqlserver--tunnel--ssh--auth--bring_your_own_key"></a>
### Nested Schema for `source.sqlserver.tunnel.ssh.auth.bring_your_own_key`

Required:

- `private_key` (String, Sensitive) OpenSSH-encoded private key


<a id="nestedatt--source--sqlserver--tunnel--ssh--auth--generated_key"></a>
### Nested Schema for `source.sqlserver.tunnel.ssh.auth.generated_key`

Required:

- `private_key` (String, Sensitive) Private key (managed by Supermetal)
- `public_key` (String) Public key — add this line to ~/.ssh/authorized_keys on your bastion







<a id="nestedatt--buffer"></a>
### Nested Schema for `buffer`

Optional:

- `object_store` (Attributes) Object store backend (S3, GCS, Azure Blob Storage, or local filesystem) (see [below for nested schema](#nestedatt--buffer--object_store))

<a id="nestedatt--buffer--object_store"></a>
### Nested Schema for `buffer.object_store`

Required:

- `url` (String) URL: "s3://mybucket", "azure://mycontainer", "gs://mybucket", "file:///absolute/path", "gdrive:///optional/root", "dropbox:///optional/root", "sftp://host:22/optional/root"

Optional:

- `allow_http` (Boolean) Allow HTTP connections (default: false, HTTPS only)
- `allow_invalid_certificates` (Boolean) Allow invalid/self-signed certificates (default: false)
- `max_concurrent_parts` (Number) Max concurrent part uploads per file. Set to 1 for cross-region or to prevent part upload failures and timeouts due to limited bandwidth.
- `max_concurrent_requests` (Number) Max concurrent requests to the object store. 0 means no limit.
- `options` (Attributes Map) Configuration options (key-value pairs)

S3: [{"name": "region", "value": "us-east-1"}, {"name": "access_key_id", "value": "AKIA..."}, {"name": "secret_access_key", "value": "..."}]

Azure: [{"name": "account_name", "value": "myaccount"}, {"name": "access_key", "value": "..."} or {"name": "sas_token", "value": "sp=..."}]

GCS (service account): [{"name": "service_account_key", "value": "{...JSON...}"}]

GCS (Application Default Credentials): []

GCS (S3-compatible HMAC): [{"name": "access_key_id", "value": "GOOG1E..."}, {"name": "secret_access_key", "value": "..."}]

Google Drive and Dropbox access token: [{"name": "auth_type", "value": "access_token"}, {"name": "access_token", "value": "..."}]

Google Drive and Dropbox refresh token: [{"name": "auth_type", "value": "refresh_token"}, {"name": "refresh_token", "value": "..."}, {"name": "client_id", "value": "..."}, {"name": "client_secret", "value": "..."}]

SFTP key authentication: [{"name": "user", "value": "alice"}, {"name": "private_key", "value": "-----BEGIN OPENSSH PRIVATE KEY-----..."}, {"name": "server_public_key", "value": "ssh-ed25519 AAAA..."}] (see [below for nested schema](#nestedatt--buffer--object_store--options))
- `root_certificate_pem` (String, Sensitive) PEM-encoded root certificate(s) for TLS verification

<a id="nestedatt--buffer--object_store--options"></a>
### Nested Schema for `buffer.object_store.options`

Required:

- `value` (String, Sensitive) Option value




<a id="nestedatt--identifier_naming"></a>
### Nested Schema for `identifier_naming`

Optional:

- `fivetrannaming` (Attributes) (see [below for nested schema](#nestedatt--identifier_naming--fivetrannaming))
- `sourcenaming` (Attributes) (see [below for nested schema](#nestedatt--identifier_naming--sourcenaming))

<a id="nestedatt--identifier_naming--fivetrannaming"></a>
### Nested Schema for `identifier_naming.fivetrannaming`

Optional:

- `column_conflict` (String)
- `schema_prefix` (String) Prefix prepended to schema names (e.g. "prod" produces "prod_myschema")
- `table_conflict` (String)


<a id="nestedatt--identifier_naming--sourcenaming"></a>
### Nested Schema for `identifier_naming.sourcenaming`



<a id="nestedatt--limits"></a>
### Nested Schema for `limits`

Optional:

- `cdc` (Attributes) (see [below for nested schema](#nestedatt--limits--cdc))
- `snapshot` (Attributes) (see [below for nested schema](#nestedatt--limits--snapshot))

<a id="nestedatt--limits--cdc"></a>
### Nested Schema for `limits.cdc`

Optional:

- `flush_interval_ms` (Number) Determines how frequently batched changes are flushed to the target (https://docs.supermetal.io/docs/faq/#sync-frequency)
- `max_buffer_rows` (Number) Number of rows to collect per batch, relevant for poll based CDC replication, defaults to 1024


<a id="nestedatt--limits--snapshot"></a>
### Nested Schema for `limits.snapshot`

Optional:

- `max_buffer_bytes` (Number) Maximum source bytes per snapshot batch. Omission uses the source default.
Zero disables byte batching. A batch may exceed this limit by one row.
- `max_buffer_rows` (Number) Maximum rows per snapshot batch. Zero uses the source default.



<a id="nestedatt--schedule"></a>
### Nested Schema for `schedule`

Optional:

- `cron` (Attributes) Cron schedule (see [below for nested schema](#nestedatt--schedule--cron))
- `rate` (Attributes) Fixed interval schedule (see [below for nested schema](#nestedatt--schedule--rate))

<a id="nestedatt--schedule--cron"></a>
### Nested Schema for `schedule.cron`

Required:

- `expression` (String) Five field cron expression with minute precision
- `timezone` (String) IANA timezone name used to evaluate the cron expression. Use UTC for Coordinated Universal Time.


<a id="nestedatt--schedule--rate"></a>
### Nested Schema for `schedule.rate`

Optional:

- `unit` (String)
- `value` (Number) Number of units between scheduled snapshots. The total interval cannot exceed 4294967295 minutes.

## Import

```shell
#!/bin/bash
# 1. Write the resource block with full config (including secrets)
# 2. Run the import command below
# 3. Run terraform plan (will show secrets being set)
# 4. Run terraform apply (converges state)

terraform import supermetal_connector.quickstart quickstart
```
