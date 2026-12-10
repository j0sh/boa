# Parameters and Struct Tags

This page is the canonical reference for BOA fields: supported shapes, struct tags, validation, source precedence, enrichment, and programmatic configuration.

## Source precedence

When more than one source sets a field, the highest source wins:

1. CLI flags and positional arguments
2. environment variables
3. root config files
4. nested-struct config files
5. defaults
6. Go zero values

`ctx.HasInput(&p.Field)` reports CLI, environment, or automatic config input, including explicit zero and default-equivalent values. Empty CLI/config strings count as input; empty environment variables are ignored. `ctx.HasValue(&p.Field)` also includes defaults and application-generated values.

## Tag reference

| Tag | Meaning | Example |
|---|---|---|
| `descr` | Help description | `descr:"server port"` |
| `name` | Override the long flag name | `name:"listen-port"` |
| `short` | Set a one-character shorthand | `short:"p"` |
| `env` | Bind an environment variable | `env:"PORT"` |
| `default` | Parse and install a default | `default:"8080"` |
| `required` | Explicitly require or unrequire | `required:"true"` |
| `optional` | Explicitly make optional or required | `optional:"true"` |
| `positional` | Consume a positional argument | `positional:"true"` |
| `persistent` | Inherit the flag in child commands | `persistent:"true"` |
| `alts` | Comma-separated completion/validation values | `alts:"debug,info,warn"` |
| `strict` | Enforce alternatives; defaults to true | `strict:"false"` |
| `min`, `max` | Numeric bound or collection/string length | `min:"1" max:"65535"` |
| `pattern` | Regular expression for a string | `pattern:"^[a-z][a-z0-9-]*$"` |
| `file` | Validate a regular-file path; optionally allow missing files | `file:"true"` |
| `basedir` | Supply the base for relative file paths | `basedir:"required,autocreate"` |
| `basepath` | Choose how relative paths are resolved | `basepath:"source"` |
| `secret` | Hide and exclude a secret value from config | `secret:"true"` |
| `secretfor` | Read a file into a sibling secret field | `secretfor:"Token"` or `secretfor:"Token,trim"` |
| `collection` | Slice occurrence mode: `slice` or `array` | `collection:"array"` |
| `configfile` | Load path(s) into the enclosing struct | `configfile:"true"` |
| `boa` | Processing directives | `boa:"configonly"` |

Tag values are applied before flags are bound and environment variables are read. Invalid bounds, defaults, or tag combinations fail command construction.

## Required and optional

Plain scalar and flat-slice fields are required by default. These field shapes default to optional:

- pointers, because `nil` represents absence;
- maps;
- interfaces;
- nested slices such as `[][]int`.

`required:"true"` and `optional:"true"` override the default. For commands, a declared default also satisfies a required field; `boa.Validate` checks the value itself.

```go
type Params struct {
    Host    string `default:"localhost"`
    Port    int
    Debug   bool `optional:"true"`
    Retries *int
    Labels  map[string]string
}
```

To make plain fields optional throughout an application, call this before creating commands:

```go
boa.Init(boa.WithDefaultOptional())
```

Explicit `required` and `optional` tags still win over the global setting.

## Flags and positional arguments

BOA normally derives a kebab-case flag name from the field name and attempts to assign the first non-conflicting character as a shorthand. `HTTPPort` becomes `--http-port`; `-h` remains reserved for help.

Use `positional:"true"` for arguments without flag names:

```go
type Params struct {
    Input  string   `positional:"true"`
    Output string   `positional:"true" optional:"true" default:"stdout"`
    Extra  []string `positional:"true" optional:"true"`
}
```

Required positionals must precede optional positionals. A positional slice must be last. Positional fields cannot be combined with `boa:"noflag"` or `boa:"ignore"`.

`persistent:"true"` registers a flag on Cobra's persistent flag set so descendant commands inherit it. BOA suppresses auto-generated shorthand characters that would collide in the assembled subtree.

## Environment variables and enrichers

An `env` tag binds one field directly:

```go
type Params struct {
    Host string `env:"APP_HOST" default:"localhost"`
}
```

Environment names are not derived by default. To derive them for all fields, compose the environment enricher with the default chain:

```go
boa.Cmd[Params]{
    Use: "app",
    ParamEnrich: boa.ParamEnricherCombine(
        boa.ParamEnricherDefault,
        boa.ParamEnricherEnv,
        boa.ParamEnricherEnvPrefix("MYAPP"),
    ),
}
```

The built-in enrichers are:

| Enricher | Behavior |
|---|---|
| `ParamEnricherDefault` | Name + shorthand + Boolean false default |
| `ParamEnricherName` | Derive a kebab-case flag name |
| `ParamEnricherShort` | Assign a non-conflicting shorthand |
| `ParamEnricherEnv` | Derive `UPPER_SNAKE_CASE` from the flag name |
| `ParamEnricherEnvPrefix(prefix)` | Prefix an existing environment name |
| `ParamEnricherBool` | Give Boolean fields a false default |
| `ParamEnricherNone` | Disable enrichment |

Explicit tags take precedence over enrichers.

## Collections and complex values

Flat slices use Cobra's slice semantics by default, including comma splitting:

```go
type Params struct {
    Tags []string `default:"[red,blue]"`
}
// --tags red,blue
```

Use `collection:"array"` when each flag occurrence should be one scalar value without CSV splitting:

```go
type Params struct {
    Label []string `collection:"array"`
}
// --label 'one,opaque' --label two
```

Simple string-keyed maps accept `key=value` pairs:

```go
type Params struct {
    Labels map[string]string // --labels env=prod,team=platform
    Limits map[string]int    // --limits cpu=4,memory=8192
}
```

Nested slices, complex maps, and other values without a native flag handler use JSON:

```go
type Params struct {
    Matrix [][]int             `optional:"true"`
    Meta   map[string][]string `optional:"true"`
}
// --matrix '[[1,2],[3,4]]' --meta '{"owners":["ada"]}'
```

## Validation

`alts` supplies completion candidates and, by default, restricts the value:

```go
type Params struct {
    Level string `alts:"debug,info,warn,error"`
    Color string `alts:"red,green,blue" strict:"false"` // suggestions only
}
```

`min` and `max` constrain numeric values and the length of strings, slices, and maps. `pattern` applies a regular expression to strings:

```go
type Params struct {
    Port int      `min:"1" max:"65535"`
    Name string   `min:"3" max:"20" pattern:"^[a-z][a-z0-9-]*$"`
    Tags []string `min:"1" max:"5"`
    Input string  `file:"true"`
}
```

CLI validation and `boa.Validate` check nested structs and collections. Fields with a registered parser or text unmarshaler are treated as single values; ignored and disabled fields are skipped. Custom validators receive copies; bounds, patterns, and nested fields are checked on original values.

| Shape | Rules |
|---|---|
| String, slice, map | Min/max constrain length |
| Slice | Alternatives check each element; nested structs are traversed |
| Array | Nested structs are traversed; min/max are ignored; alternatives check the whole formatted value |
| Map | Nested structs are traversed; non-nil maps with non-string keys produce `boa.CodeSchema` |

For example, a `Port int` field tagged `min:"1"` rejects `Rows[0].Port = 0`, and an enum rule on `Mode` also applies at `Groups["west"].Mode`.

### Validating existing values

```go
err := boa.Validate(cfg)
```

`Validate` accepts a struct or non-nil pointer to one without applying defaults or changing the input. To load defaults and decode first, see [Loading from bytes](configuration.md#loading-from-bytes).

| Go value | Presence |
|---|---|
| Scalar, including `0`, `false`, or `""` | Present |
| Nil pointer, map, slice, or interface | Absent |
| Non-nil pointer or collection, including an empty collection | Present |
| Value struct | Present; fields are traversed |

`required` checks presence; it cannot distinguish an omitted scalar from an explicit zero. Use bounds, patterns, or custom validators to reject empty values. Default tags do not make absent values present. Absent optional values skip other rules and traversal. Commands use source presence instead, so an explicitly supplied nil secret counts as supplied.

### Structured errors and limits

CLI errors display the first failure; `errors.As` retrieves the full `*boa.ValidationError` from either entry point:

```go
var validation *boa.ValidationError
if errors.As(err, &validation) {
    for _, field := range validation.Fields {
        fmt.Println(field.Path, field.Code, field.Err)
    }
}
```

Paths use Go field names, dots, indices, and quoted map keys: `Apps[2].HTTP.Port`, `Groups["west"].Port`. Custom causes support `errors.Is`. Both entry points report the first failed rule per field.

| Code | Meaning |
|---|---|
| `boa.CodeRequired` | Required value is absent |
| `boa.CodeAlternatives` | Value is not an allowed alternative |
| `boa.CodeMin`, `boa.CodeMax` | Value or length is out of bounds |
| `boa.CodePattern` | Pattern check failed |
| `boa.CodeCustom` | Custom validator failed |
| `boa.CodeSchema` | Invalid metadata or input shape |
| `boa.CodeLimit` | Traversal or copying exceeded a limit |

| Shared limit | Purpose |
|---|---|
| 100 errors | Bounds diagnostics; `Truncated` marks the cap |
| 128 recursive traversal or copy steps | Bounds stack growth, including pointer/interface dereferences |
| 10,000 structural visits | Bounds repeated visits to shared graphs |

Cycles are skipped on the active branch; separate aliases are checked independently. Scalar leaves and scalar-only `[]any` values are not traversed. The visit limit does not bound copying width, map sorting, alternatives scans, decoding, or application callbacks. Field-local depth and schema errors allow sibling checks to continue.

### Command-only checks

`boa.Validate` performs no automatic environment or filesystem access, path or secret resolution, command HTTPBind policy checks, or lifecycle hooks. Application callbacks may have their own side effects.

`file:"true"` requires string paths to resolve to existing regular files; `file:"optional"` also accepts missing paths. Symlinks are followed, and other filesystem errors still fail. An absent optional pointer skips validation; a present pointer is validated normally. Paths are preserved except for [base-directory resolution](#base-directories), and validation does not create files. `secretfor` remains strict even with `file:"optional"`.

Both `file` and [`configfile`](configuration.md#automatic-loading) accept `true`, `false` (disabled), or `optional`; `true,optional` is equivalent to `optional`. `configfile` also accepts [`optional-default`](configuration.md#automatic-loading), optionally combined with `true`. Unknown or repeated options, combining `false` with other options, or combining `optional` with `optional-default` are setup errors. These options do not change [whether a parameter is required](#required-and-optional). When both file tags are present, both constraints apply, so `file:"true"` still requires existence with `configfile:"optional"`.

## Base directories

Mark one string field per command with `basedir`. Relative `file`, `configfile`, and `secretfor` paths resolve against it:

```go
type Params struct {
    DataDir    string `basedir:"true" default:"." env:"APP_DATA_DIR"`
    ConfigFile string `configfile:"true" default:"config.json"`
    Input      string `file:"true" default:"input.txt"`
}
```

`--data-dir /srv/app` makes those defaults `/srv/app/config.json` and `/srv/app/input.txt`. Paths read from config files use the same base unless `basepath:"source"` selects their input source. Absolute paths are unchanged.

| Value | Behavior |
|---|---|
| `true` | Use the directory without checking that it exists |
| `required` | Require an existing directory |
| `autocreate` | Create `basedir` and missing parents after loading config |
| `false` | Disable the tag |

Combine options as `basedir:"required,autocreate"`. Directory creation runs only during command execution; help, completion, `Cmd.Validate()`, and reload never create directories. With `required`, validation and reload fail if the directory is missing.

A config file can set `basedir` with normal [source precedence](#source-precedence). Config filenames use the `basedir` set before config loading. Changing `basedir` through config applies to other paths and does not trigger another config load. Directory checks and creation happen after config loading succeeds.

A relative `basedir` resolves against the original working directory; an empty value means that directory. Add `basepath:"source"` to resolve `basedir` from config relative to the config file. BOA never changes the working directory. Use [config hooks](lifecycle.md#config-hooks-derive-directories-and-defaults) to set `basedir`; changing it in PreValidate is an error.

Add `persistent:"true"` to share `basedir` with children. A child's own `basedir` overrides it. Managed dumps include `basedir` unless excluded with `boa:"noconfig"`.

See the [runnable example](https://github.com/j0sh/boa/tree/main/internal/example_basedir) and [programmatic equivalents](external-structs.md#tag-to-method-mapping).

## Source-relative paths

Use `basepath:"source"` for credential files, runner files, or other paths that should resolve relative to their config file or working directory:

```go
type Params struct {
    DataDir    string `basedir:"true" default:"."`
    Database   string `basepath:"basedir" default:"database.db"`
    RunnerFile string `file:"true" basepath:"source" optional:"true"`
    Token      string `secret:"true" optional:"true"`
    TokenFile  string `secretfor:"Token" basepath:"source"`
}
```

| Input source | Relative paths resolve against |
|---|---|
| CLI or environment | Original working directory |
| Automatic config | Directory containing the config file |
| Default or application-generated value | `basedir`, or the original working directory if no `basedir` is set |

Config-file defaults use `basedir` as set before config loading. An overlay becomes a path's source only when it assigns a value; an absent key or JSON `null` on a `string` field preserves its previous path and source. Empty paths stay empty; absolute paths stay absolute.

`basepath` accepts `source` and `basedir` on strings, string slices, and supported named/pointer equivalents. The tag itself does not require files to exist. By default, `file`, `configfile`, and `secretfor` paths use `basedir`. For external structs, call `SetBasePath(boa.BasePathSource)` or `SetBasePath(boa.BasePathDir)` during Init.

Standalone `LoadConfig*` helpers decode values without resolving paths.

## Secrets and secret files

`secret:"true"` marks a secret and implies `boa:"noflag,noconfig"`. Secret values can come from environment variables or code, but not flags or config files. Secrets need to be represented as strings, but these can decode to Go types including built-in scalars such as `*url.URL` and `time.Duration`, `boa.Text[T]`, types implementing `encoding.TextUnmarshaler`, and `boa.RegisterType` registrations. Enabled environment bindings (including implicit bindings derived by `ParamEnricherEnv` when enabled) appear under `Environment Variables` in help:

```go
type Params struct {
    Token string `secret:"true" env:"TOKEN"`
}
```

To accept the value through a file, declare a real sibling path field and point it at the secret by its exact exported Go field name:

```go
type Params struct {
    Token     string `secret:"true" env:"TOKEN"`
    TokenFile string `secretfor:"Token" env:"TOKEN_FILE"`
}
```

`secretfor` implies `file:"true"` and makes the path field optional. Do not combine it with `required:"true"` or `optional:"false"`. The path remains an ordinary BOA field: `TokenFile` derives `--token-file`, uses an explicit or enriched environment binding, and follows its format-specific struct tag for config decoding. Targets resolve only among direct siblings in the same struct; nested groups declare their own pairs.

`secret:"false"` disables the tag. Other values are rejected during command construction.

When a secret file path is supplied, BOA checks that it names a regular file and parses its contents before `PreValidate`:

- **String secrets** receive the file's exact bytes by default, including whitespace, trailing newlines, invalid UTF-8, and empty files.
- **Typed secrets** use the same parser as environment variables and defaults. For example, the URL parser rejects a trailing newline.
- **Required checks** are satisfied by supplying a secret file whose contents parse successfully. To reject an empty secret field, add a validator.
- **Parser errors** will identify the secret and source without exposing the input or underlying error.
- **Conflicting sources** cause an error. Supply either the secret value or its file path; setting `TOKEN` and passing `--token-file` together is invalid. A default secret value also conflicts with a supplied file path.

A `PreValidate` hook can set or change a secret file path; BOA loads that file before validation. Disabled or ignored secret fields are skipped.

For a typed secret URL, declare the file path as a sibling string field.

```go
type Params struct {
    Endpoint     *url.URL `secret:"true" env:"API_URL"`
    EndpointFile string   `secretfor:"Endpoint" env:"API_URL_FILE"`
}
```

See the [runnable example](https://github.com/j0sh/boa/tree/main/internal/example_secret) for more usage details.

Source-aware dumps include the secret file path when supplied and omit the secret value. Reload rereads the secret file when invoked. Secret files are deliberately not added to `WatchedConfigFiles`; applications that want edits to trigger reload should watch or register them explicitly.

For application logic, install typed validators in `InitFuncCtx`:

```go
InitFuncCtx: func(ctx *boa.HookContext, p *Params, _ *cobra.Command) error {
    boa.Param(ctx, &p.Port).SetCustomValidator(func(port int) error {
        if port < 1024 && port != 80 && port != 443 {
            return fmt.Errorf("unsupported privileged port %d", port)
        }
        return nil
    })
    return nil
},
```

Conditional requirements and visibility use functions evaluated at runtime:

```go
field := boa.Param(ctx, &p.Token)
field.SetRequiredFn(func() bool { return p.Environment == "production" })
field.SetIsEnabledFn(func() bool { return p.AuthMode != "none" })
```

## BOA processing directives

The `boa` tag accepts comma-separated directives:

| Directive | CLI | Environment | Config decode | Validation/mirror |
|---|---:|---:|---:|---:|
| `noflag` | no | yes | yes | yes |
| `noenv` | yes | no | yes | yes |
| `noconfig` | yes | yes | explicit key rejected | yes |
| `configonly` | no | no | yes | yes |
| `ignore` | no | no | raw decoder only | no |

Use `configonly` for validated config without CLI or environment input. Use `ignore` to skip BOA traversal and validation. Enabled environment bindings for `noflag` fields appear under `Environment Variables` in help.

Use `noconfig` when a field may come from flags, environment variables, defaults, or application code but must not appear in a config file. The check runs before decoding and rejects the whole file even if a higher-precedence source already supplied the field. Combine it with `noflag` for an environment-only secret:

```go
type Params struct {
    WebhookToken string `boa:"noflag,noconfig" env:"TOP_SECRET_WEBHOOK_TOKEN"`
}
```

On a struct group, `noconfig` also excludes its descendants, including embedded fields. Managed dumps omit excluded fields and groups; if nothing remains, they produce an empty object.

Custom decoders need [key inspection](configuration.md#registering-formats) to enforce `noconfig`; an unavailable probe rejects the load.

```go
type Params struct {
    ConfigFile string         `configfile:"true" optional:"true"`
    Secret     string         `boa:"noflag" env:"APP_SECRET" min:"20"`
    EnvOnly    string         `boa:"noflag,noconfig" env:"ENV_ONLY_SECRET"`
    InternalID string         `boa:"configonly" min:"8"`
    PluginData map[string]any `boa:"ignore"`
}
```

## Struct composition and prefixes

Anonymous embedded structs stay flat. Named structs prefix every descendant:

```go
type Server struct {
    Host string `env:"HOST" default:"localhost"`
    Port int    `name:"port" default:"8080"`
}

type Params struct {
    Primary Server // --primary-host, --primary-port; PRIMARY_HOST
    Replica Server // --replica-host, --replica-port; REPLICA_HOST
}
```

Explicit `name` and `env` tags are also prefixed. Deep nesting chains: `Infra.Primary.Host` becomes `--infra-primary-host`.

Optional struct pointers are temporarily allocated so BOA can discover their fields. After sourcing and validation, an untouched group returns to `nil`. A child default alone does not keep the pointer alive; a CLI, environment, or config value does.

## Programmatic field configuration

Use `boa.Param(ctx, &p.Field)` inside `InitFuncCtx` or an `InitCtx` struct method. It returns `*boa.Field[T]`, embedding the general `boa.Parameter` metadata API.

```go
InitFuncCtx: func(ctx *boa.HookContext, p *Params, _ *cobra.Command) error {
    port := boa.Param(ctx, &p.Port)
    port.SetDefault(8080)
    port.SetMin(1)
    port.SetMax(65535)
    port.SetEnv("PORT")
    return nil
},
```

Typed methods catch the common type errors at compile time:

| Method | Applies to |
|---|---|
| `SetDefault(T)` | every field |
| `SetCustomValidator(func(T) error)` | every field |
| `SetMin(T)`, `SetMax(T)` | numeric fields |
| `SetMinLen(int)`, `SetMaxLen(int)` | strings, slices, maps |

The embedded `Parameter` also exposes name, shorthand, environment, alternatives, collection mode, required/enabled functions, processing directives, pattern, persistence, config-file status, and untyped min/max controls.

For standalone field configuration, pass a `boa.ConfigureField` callback to `Defaults` or `Validate`. Paths use Go field names, including collection indices:

```go
err := boa.Validate(cfg, func(path string, p boa.Parameter) {
    if path == "Port" {
        p.SetMin(1024)
    }
})
```

Tags establish defaults and rules; callback and `Init` settings override them. In commands, programmatic collection settings apply to the whole collection; fields inside its elements use their tags. Wrap a callback's `Parameter` in `boa.Field[T]` for typed validators.

For commands, set metadata during initialization; later hooks cannot add flags or environment bindings.

`ctx.HasValue(&p.Field)` reports whether any source supplied a value. `ctx.AllMirrors()` supports bulk inspection and custom enrichers.

## Custom scalar types

For types you own, implement `encoding.TextUnmarshaler` and preferably `encoding.TextMarshaler`. For types you cannot change, use `boa.RegisterType`. See [Config Decoding](config-decoding.md) for sharing the same textual behavior across flags, environment variables, JSON, YAML, and TOML.

`boa.HTTPBind` embeds `netip.AddrPort` and accepts `IP:port`, `[IPv6]:port`, or `:port` (127.0.0.1), with ports 1–65535; hostnames are rejected. Empty text clears the address; `IsValid()` reports whether it is set. Use `optional:"true"` for an omitted listener.

Command validation requires `unsafe@` for non-loopback addresses, including wildcard and private IPs (for example, `unsafe@0.0.0.0:8080`). Set `Cmd.UnsafeHTTPBind` to permit unmarked addresses. During initialization, `boa.Param(ctx, &p.Metrics).SetUnsafeHTTPBind(false)` can guard one field while the command permits public listeners; `true` permits a field under a strict command. Overrides also cover collection elements.

Enforcement covers every input source, collections, `Cmd.Validate()`, and reload, after `PreValidate` hooks. `ParseConfigBytes` and `Validate` do not enforce command exposure policy. Applications that start servers without a Boa command must enforce that policy themselves.

`String()` returns the plain listener address. Text serialization preserves an explicit `unsafe@` prefix and never adds acknowledgment.
