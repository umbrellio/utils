# Umbrellio Utils [![Gem Version](https://badge.fury.io/rb/umbrellio-utils.svg)](https://badge.fury.io/rb/umbrellio-utils) [![Coverage Status](https://coveralls.io/repos/github/umbrellio/utils/badge.svg?branch=main)](https://coveralls.io/github/umbrellio/utils?branch=main)

## Installation

Add this line to your application's Gemfile:

```ruby
gem "umbrellio-utils"
```

And then execute:

```bash
$ bundle install
```

Or install it yourself as:

```bash
$ gem install umbrellio-utils
```

## Usage

### Quick Start

You can use modules and classes directly by accessing modules and classes
under namespace `UmbrellioUtils`. Or you can `include UmbrellioUtils` to other
module with name you like.

```ruby
# Direct using
UmbrellioUtils::Constants.get_class!(:object) #=> Object

# Aliasing to shorter name.

module Utils
  include UmbrellioUtils
end

Utils::Constants.get_class!(:object) #=> Object
Utils::Constants #=> UmbrellioUtils::Constants
```

### Configuration

Some modules and classes are configurable. Here's the full list of settings and what they do:

- `store_table_name` — table which is used by `UmbrellioUtils::Store` module.
  Defaults to `:store`
- `http_client_name` — fiber-local variable name for http client instance in
  `UmbrellioUtils::HTTPClient`. Defaults to `:application_httpclient`

You can change config in two ways. Firstly, you can change values by accessing configuration
directly. Secondly, you can use `UmbrellioUtils::configure` method which accepts a block.

```ruby

# First method

UmbrellioUtils.config.store_table_name = :cool_name

# Second method

module Utils
  include UmbrellioUtils

  configure do |config|
    config.store_table_name = :cool_name
  end
end
```

Keep in mind that the config is common to all modules: if you use multiple modules that include
`UmbrellioUtils`, then all modules will use the same configuration object.

### Extension

You can extend module with you own project specific methods
via `UmbrellioUtils::extend_util!`.

```ruby
module Utils
  include UmbrellioUtils

  configure do |config|
    config.store_table_name = :cool_name
  end

  extend_util!(:Constants) do
    def useful_method
      "Just string"
    end
  end
end

Utils::Constants.useful_method #=> "Just string"
```

Or you can define methods in your module and then extend the desired module.

```ruby
module MyHelpers
  def useful_method
    "Just string"
  end
end

module Utils
  include UmbrellioUtils

  extend_util!(:Constants) { extend MyHelpers }
end

Utils::Constants.useful_method #=> "Just string"
```

### ClickHouse deduplication

Datasets built with `CH.from` understand ClickHouse's `LIMIT n BY`:

```ruby
CH.from(:events).order(Sequel.desc(:version)).limit_by(:user_id, rows: 3)
#=> SELECT * FROM "events" ORDER BY "version" DESC LIMIT 3 BY "user_id"
```

On a `ReplacingMergeTree` table, `#deduplicate` uses that to collapse row versions by hand rather than relying on the `final` setting, which merges the entire table even for a point lookup:

```ruby
CH.from(:external_operations_distributed)
  .where(order_id: 42)   # inside the dedup subquery
  .deduplicate           # boundary
  .order(:created_at)    # outside
```

The sorting key, version column and `is_deleted` column are read from `system.tables` and cached per process; `Distributed` tables are resolved through to the local table they wrap. Deduplicated datasets are sent with `final: 0` automatically, since running FINAL inside the subquery would be both slow and redundant. An explicit `final:` passed to `query` / `count` always wins.

`#deduplicate` is a boundary, and which side a filter lands on matters:

- **Before it — immutable selectors only** (primary keys, foreign keys). Filtering a *mutable* column first can match a superseded row version and resurrect a row that FINAL would have dropped.
- **After it — everything else**, including any filter on a column that changes over a row's lifetime.

`is_deleted` is applied after the boundary for exactly that reason, and is omitted when the engine declares no such column.

Two chain methods are handled rather than passed through, because the dedup subquery has to control them: the subquery always projects `SELECT *` (so the outer query can still filter on `is_deleted` and on columns you did not select) and any projection you set is re-applied outside it; and the version ordering leads the subquery's `ORDER BY`, since it decides which row survives. Equal versions are resolved as FINAL resolves them: the greater partition ID wins (`_partition_id DESC`), then the last inserted row within a partition (`_block_number DESC`), and any ordering you set comes last. The `_block_number` virtual column needs ClickHouse 23.9 or later.

`#deduplicate` raises on a table it cannot collapse — a non-Replacing engine, a Replacing engine declared without a version argument, or a dataset that is not a single table source (joined, multi-source, or a subquery).

### Instrumentation

The gem ships a set of opt-in files for collecting GVL and allocation stats
(they are not loaded by default and require the `gvltools` gem in your app):

```ruby
# Extends ActiveSupport::Notifications::Event with #gvl_time and #malloc_increase_bytes
require "umbrellio_utils/patches/active_support_event"

# Enriches the "Completed" action controller log entry (rails_semantic_logger)
# with GC, GVL and allocation stats
require "umbrellio_utils/patches/rails_semantic_logger"

# Logs Sidekiq job completion with the same stats. Relies on the
# "perform.sidekiq_job" notification published by the umbrellio fork of yabeda-sidekiq
require "umbrellio_utils/semantic_logger/sidekiq_job_metrics"
UmbrellioUtils::SemanticLogger::SidekiqJobMetrics.subscribe!
```

Don't forget to enable the GVL timer as early as possible (e.g. right after
`Bundler.require` in `config/application.rb`):

```ruby
GVLTools::LocalTimer.enable
```

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/umbrellio/utils.

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).

## Authors

Created by Umbrellio's Ruby developers

<a href="https://github.com/umbrellio/">
<img style="float: left;" src="https://umbrellio.github.io/Umbrellio/supported_by_umbrellio.svg" alt="Supported by Umbrellio" width="439" height="72">
</a>
