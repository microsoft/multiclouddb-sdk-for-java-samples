# Complex POJO serialization: live accounts

This is customer code for evaluating the **existing** Map-based public API in
[microsoft/multiclouddb-sdk-for-java#122](https://github.com/microsoft/multiclouddb-sdk-for-java/pull/122).
It does not change the SDK, promise a new numeric contract, or implement partial updates.
Only synthetic orders are used. **The app is live-only and requires an explicit
provider and configured test target. Running it performs real database operations
without an additional confirmation flag. Building does not run the live app.**
Startup creates a unique per-run database/container or table in the configured account.
The Java sample removes its test documents; resource deletion is a **separate, manually
invoked script**, not automatic on app/debugger exit. See [resource cleanup](#delete-this-runs-resources-separate-script).

**App name:** Complex POJO Serialization. **Main class:**
[`com.multiclouddb.samples.serialization.ComplexPojoSample`](src/main/java/com/multiclouddb/samples/serialization/ComplexPojoSample.java).
The `public static void main(String[] args)` method is in
`src/main/java/com/multiclouddb/samples/serialization/ComplexPojoSample.java`.

## Team review: start with these three customer files

| Read in order | Review focus |
| --- | --- |
| [Order.java](src/main/java/com/multiclouddb/samples/serialization/Order.java) | What the application owns: nested POJOs and Java field types |
| [ComplexPojoSample.java](src/main/java/com/multiclouddb/samples/serialization/ComplexPojoSample.java) | Visible `ORDER_JSON` at the top, Jackson setup, direct mapping and SDK calls in `exercise`; small supporting methods in the same file |
| [ConfigLoader.java](src/main/java/com/multiclouddb/samples/ConfigLoader.java) | Existing shared properties loader used by the other samples |

Short walkthrough: configure your live test target, follow one original order into
`MAPPER.convertValue`, and compare its returned Map and restored POJO to the
original input. Follow `exercise` from top to bottom:
`create`, `read`/restore, POJO-based `update`, direct Map `update`, full `upsert`,
partition-scoped `query`/restore, and owned-key cleanup.
There are no deliberate error probes or separate helper classes. Each query page
prints its public SDK diagnostics without native details or token contents.
`run` names the command argument `provider`; input creation, required-property checks
and comparisons are methods in the same file.
Jackson's tree comparison handles nested structure; a small numeric comparator
accepts equal values across Java number types without rounding or tolerance.

The intent is a small review surface for the team's typical application workflow,
not a claim that review is complete, the API is approved for customer delivery,
or three-year compatibility has been proven. PR merge/release and human review
remain separate decisions.

## Find and edit the inputs

| File under `src/main/` | Purpose |
| --- | --- |
| `java/com/multiclouddb/samples/serialization/Order.java` | Mutable POJOs with getters/setters: order, customer/address, line items and enum |
| `java/com/multiclouddb/samples/serialization/ComplexPojoSample.java` | Edit the `ORDER_JSON` text block at the top; direct Jackson mapping and public SDK create/read/update/upsert/query/delete workflow |

The sample uses **two complex orders derived from one JSON input with Jackson (one run)**.
Both are created before the first read, in the same run partition: `jackson-baseline`
starts as `NEW`, while `jackson-paid` has a distinct order ID and status `PAID`.
The purpose is complex POJO mapping and public SDK CRUD/query. The order contains a nested
customer/address, `List<LineItem>`, string and nullable Maps, enum, nanosecond
`Instant`, `LocalDate`, null `note`/`giftMessage`, deliberately **absent** `coupon`,
an empty list, `long`, `BigInteger`, and `BigDecimal`. Baseline numeric values are
`12345`, `42`, and `125.50`; line-item prices are `50.25` and `25.00`.
`createOrder(runId, revision)` reads `ORDER_JSON`, sets the runtime run ID and
revision, and converts it to `Order`. The source JSON makes the nested input
easy to review; how a real application originally creates its POJO is not an SDK concern.
There are no serializer interfaces/factories, scenario selectors, numeric-limit
probes, or numeric string-workaround fields.

There is one hand-authored JSON input, not a separate expected-data file or
duplicate constructor literals. The live sample compares returned Maps and POJOs
with the corresponding original inputs.

## Build the exact SDK and sample (Windows PowerShell)

Install **JDK 17**, Maven 3.9+, and Git; set `JAVA_HOME` to that JDK and add their
executables to `PATH`. Start in this sample repository's root. The build downloads
dependencies, but needs no cloud credentials.

The pinned PR head was checked on 2026-11-16: **open, unmerged**,
`ef339fb6529a1b367987bff0b4884c4127708fd9`, from
`allenkim0129/multiclouddb-sdk-for-java`, branch
`allenkim0129-customer-serialization-squashed`. Moving PR heads are not followed.

```powershell
java -version
mvn -version
.\scripts\build-serialization-sample.ps1
```

The script checks out that SHA beneath `.local/serialization-sdk`, refuses modified
or differently pinned source and local `.mvn/maven.config` overrides, and installs
the SDK into **`.local/m2-ef339fb6529a1b367987bff0b4884c4127708fd9`**, not `~/.m2`.
It reads the actual versions from the pinned SDK POM:

| Artifact | Actual version |
| --- | --- |
| API, Cosmos provider, Dynamo provider | `0.1.0-beta.2-SNAPSHOT` |
| Spanner provider (existing samples' compilation/runtime dependency only) | `0.1.0-beta.1-SNAPSHOT` |
| Parent POM | `1-SNAPSHOT` |

It builds installed **JAR/POM artifacts**, compiles all samples,
and creates the executable fat JAR using the existing service-merging configuration.
It does not launch the live app. It checks SHA256 equality of SDK build JARs, installed JARs, and sample-resolved
JARs, plus installed flattened POMs. Evidence is written to
`target/serialization-build-evidence.txt`; the complete dependency mediation tree is
`target/serialization-dependencies.txt`. No SDK source/test directory is put on the
sample runtime classpath. Merely selecting a SNAPSHOT version without this preparation
does **not** establish provenance.

Hash verification uses .NET SHA-256 directly; the `Get-FileHash` PowerShell cmdlet
is not required. A Maven `BUILD SUCCESS` is not the final result: the script must
also complete its artifact verification and print `Built and checked offline`.

The build uses Cosmos **4.82.0**, AWS **2.34.0**, and the Jackson **2.18.9 BOM**
to match the pinned SDK's dependencies.
No SDK shading or relocation changes are made.

For subsequent edits to **sample code only**, rebuild with the same isolated repository:

```powershell
$sha = 'ef339fb6529a1b367987bff0b4884c4127708fd9'
$repo = Join-Path $PWD ".local\m2-$sha"
mvn "-Pserialization-pr" "-Dmaven.repo.local=$repo" clean package
if ($LASTEXITCODE -ne 0) { throw 'Sample build failed' }
```

Quote each PowerShell `"-Dname=value"` argument. Do not copy the repository's older
`0.2.0-SNAPSHOT` override example for this experiment. SDK modifications require a
separately reviewed pin and a fresh provenance build.

All samples now target this pinned SDK; the older released-SDK build mode is not
supported. Small customer-side Map-to-JSON conversions preserve the existing
applications' JSON interfaces. The change-feed samples call `cursor.toToken(...)`
and `ChangeFeedCursor.fromToken(...)` directly, with Jackson JSON callbacks visible
at each call site rather than hidden behind a helper. Each callback catches only
Jackson's checked `JsonProcessingException` and immediately rethrows it as
`UncheckedIOException`, because the SDK's `Function`/`BiFunction` callbacks cannot
declare checked exceptions. No error is swallowed or replaced with a default;
the SDK's existing callback-error normalization still applies.
There are no alternate SDK source roots.
The `serialization-pr` profile is active by default, includes all samples and uses
`src/main/resources/serialization/logback.xml` as its root logging config
to suppress potentially sensitive native diagnostics. The other apps' default logging
configuration files remain external and can be selected explicitly at runtime.

## Run the live sample

First configure your test account using the Cosmos or DynamoDB instructions below.
Then run from the repository root (Cosmos example):

```powershell
$jar = 'target\multiclouddb-samples-1.0.0-SNAPSHOT-jar-with-dependencies.jar'
$main = 'com.multiclouddb.samples.serialization.ComplexPojoSample'
$cp = "$jar;src/main/resources"
java -cp $cp $main cosmos
$LASTEXITCODE
```

The app prints the generated `RESOURCE database=... collection=...` names before connecting,
test `PASS` statements, per-page query diagnostics and errors. It does not dump POJOs,
Maps or runtime types. Inputs remain visible and editable in
`Order.java` and the `ORDER_JSON` text block in `ComplexPojoSample.java`.
There is no preview mode. Missing arguments fail with usage instead of connecting.
Use the terminal build and run commands above; no repository-provided IDE launch
configuration is required. Running the sample performs real resource provisioning
and database operations. Let execution finish so `finally` can delete its documents;
forcibly stopping the process can leave them behind. The generated database/table
remains until you run the separate cleanup script below.

Personal VS Code F5 settings can be kept in `.vscode/`, which is Git-ignored.
The build still generates `.local/serialization-maven-settings.xml` for optional
local IDE imports using the pinned SDK profile and isolated Maven repository.
Local launch configurations should run the terminal build script before launching
the generated JAR; F5 starts the same live operations as the terminal command.

`ComplexPojoSample.java` configures one Jackson `ObjectMapper` at the top of the
class: `JavaTimeModule` handles Java dates, ISO strings replace date timestamps,
and untyped decimal values use `BigDecimal`. Null fields retain Jackson's default
inclusion behavior. Mapping uses Jackson directly, beside the SDK calls:

```java
Map<String, Object> document = MAPPER.convertValue(original, MAP_TYPE);
client.create(address, key, document);
// After reading and removing provider-owned fields:
Order restored = MAPPER.convertValue(payload, Order.class);
```

`MAP_TYPE` is a Jackson `TypeReference<Map<String, Object>>`, not an SDK type.
There is no custom `Codec`, `toDocument`, or `fromDocument` layer.

Comparisons remain strict: there is no blanket stringify/normalization,
floating-point tolerance, or automatic fallback. The comparator accepts numerically equivalent
Java number classes and decimal scale differences (`125.50` versus `125.5`); it
does not guarantee decimal scale preservation. Missing keys differ from explicit nulls.

## Live prerequisites and safety

**You choose the account, database prefix and collection name in properties.**
The configured database name is now a **prefix**, never the actual target:
each run uses `<configured-database>-pojo-<UUID>`. The same UUID makes its document
partition unique. Cosmos gets a dedicated database containing the configured container;
Dynamo gets the physical table `<configured-database>-pojo-<UUID>__<collection>`.
The original configured database/table is not touched. Startup calls
`client.ensureDatabase(address.database())` followed by `client.ensureContainer(address)`.
Cosmos creates missing databases/containers; DynamoDB's database call is a no-op,
and its container call creates `<database>__<collection>` with on-demand billing
and waits for the table to become active. The SDK's ensure calls remain idempotent;
UUID naming provides isolation, not a create-only ownership guarantee.

Use disposable test accounts, not production data. **Java cleanup deletes only this run's
documents.** Resources remain even after a successful run or failed initialization.
The separate cleanup script deletes exactly one generated database/table after showing
its full resource ID and requiring confirmation; it never lists or deletes by prefix.
Never put unrelated data in these disposable resources. Provisioning can incur
ongoing resource charges; live calls also cost RU/request capacity and require networking/firewall
access. There is no unlimited polling or unscoped table scan, but SDK retries and
network timeouts can add latency/requests; this is not a hard monetary/time budget.

| Provider | Created schema | Java sample permissions |
| --- | --- | --- |
| Cosmos DB for NoSQL | Database + container, partition key path **`/partitionKey`**, normal `id` | Account key authorized for database/container creation and item CRUD/query; account metadata-write restrictions must permit provisioning |
| DynamoDB | Physical table **`<generated-database>__<collection>`**, String hash key **`partitionKey`**, String range key **`sortKey`**, `PAY_PER_REQUEST` | `dynamodb:DescribeTable`, `CreateTable`, `PutItem`, `GetItem`, `DeleteItem`, and query permissions (`PartiQLSelect` for the translated query path) |

Initialization errors propagate immediately, before document writes. Resource creation
uses the pinned SDK's provider defaults; it does not create cloud accounts or configure
custom throughput, indexes or networking.

The POJO sample uses the same **`ConfigLoader` and `.properties` format as the other
samples**, with no separate settings class or `MCDB_*` environment mapping.
Filled `src/main/resources/serialization-*-cloud.properties` files are gitignored
and excluded from both builds' JARs. Put `src/main/resources` on the runtime
classpath **after the JAR** to load these files without packaging secrets.
Keeping the JAR first also preserves its safe logging configuration.
On Windows separate classpath entries with `;`; on Linux/macOS use `:`.
The shared loader no longer prints a successful configuration-load banner.
Never paste account keys into source, commands recorded in shell history, chat, logs,
or a JAR. Provider diagnostic logging is disabled in this profile. Errors print
exception type, SDK error category and status code, not native messages/causes that
could expose credentials. Diagnose access errors privately in your cloud tooling.

The sample checks for missing required properties and a provider/argument mismatch.
It does not impose its own name lengths, character restrictions, endpoint syntax or
region format rules; the SDK/provider validates those. Choose short database prefixes
and collection names using letters, digits, dot, underscore or hyphen so the cleanup
script can accept them. Allow space in provider name limits for `-pojo-` plus the
36-character UUID (and `__<collection>` for Dynamo). A fresh UUID is also appended to
`multiclouddb.runPrefix` on every run; queries are partition-scoped to that unique run.

## Cosmos live (PowerShell)

To configure the target interactively, run in your current PowerShell terminal:

```powershell
.\scripts\configure-cosmos-sample.ps1
```

It asks for endpoint, database prefix, container, and a **hidden primary key**, with no
authentication selection menu. It writes:

```text
src/main/resources/serialization-cosmos-cloud.properties
```

This sits alongside the other sample configs. The committed
[`serialization-cosmos-cloud.properties.template`](src/main/resources/serialization-cosmos-cloud.properties.template)
shows the expected fields; you can also copy and fill it in locally:

```properties
multiclouddb.provider=cosmos
multiclouddb.connection.endpoint=https://YOUR-ACCOUNT.documents.azure.com/
multiclouddb.connection.key=YOUR-PRIMARY-KEY
multiclouddb.database=your-test-db
multiclouddb.collection=YOUR-CONTAINER
multiclouddb.runPrefix=pojo-test
```

The filled file contains a **plaintext primary key**. It is gitignored via
`*-cloud.properties` and explicitly excluded from the JAR. The script prints
the full path, not the contents. Gitignore is not encryption or an absolute
guarantee: never force-add, upload, share, or paste the filled file. Protect access
to your local checkout and backups. Only the empty template belongs in Git.
Paste using right-click or Shift+Insert if Ctrl+V does not work.
Use the primary key, not the connection string. Empty keys are rejected.
The script does **not** export credentials to environment variables, rebuild the
JAR, provision resources, or run tests. Existing properties are replaced only after
typing `YES`. Run the Java command below directly in future terminals; there is no
per-terminal configuration step.

**Already used the earlier JSON setup?** Migrate its values and key once:

```powershell
.\scripts\configure-cosmos-sample.ps1 -Load
```

If the properties file already exists, `-Load` leaves it unchanged and reports its
location; Java validates it before connecting. Otherwise it migrates
`.local/cosmos-sample.json`. A keyless old JSON prompts for the key once. The old
JSON is deliberately not deleted and may still contain a secret; remove that
specific file yourself after checking the new configuration.

**Rebuild once after pulling the shared-loader update** using the pinned build
script or the sample-only Maven command above. Later properties edits require
no rebuild. **`az login` is not needed** for primary-key authentication.
Run from the repository root:

```powershell
$jar = 'target\multiclouddb-samples-1.0.0-SNAPSHOT-jar-with-dependencies.jar'
$main = 'com.multiclouddb.samples.serialization.ComplexPojoSample'
$cp = "$jar;src/main/resources"
java -cp $cp $main cosmos
$LASTEXITCODE
```

To select another properties resource in that directory:

```powershell
java "-Dmulticlouddb.config=serialization-other-cloud.properties" `
    -cp $cp $main cosmos
```

`multiclouddb.config` is now a **classpath resource name**, just like the other apps,
not a filesystem path. The default name is `serialization-cosmos-cloud.properties`
for Cosmos and `serialization-dynamo-cloud.properties` for Dynamo. For a different
directory, add that directory after the JAR on the classpath.
The shared loader uses Java `.properties` escaping rules (ASCII/ISO-8859-1, no BOM;
use Unicode escapes for other characters). Existing files generated by the setup
script contain ASCII properties and can be reused without changes.

The shared loader supports `-Dmulticlouddb.*` property overrides. Do not pass keys
on the command line; keep them in the ignored properties file. The sample checks
the provider matches the command and requires the target, run prefix and connection
properties before creating a client. Missing configuration does not fall back to
emulator targets or legacy `MCDB_*` environment values.

Remove any old `MCDB_COSMOS_KEY` environment value if you used the previous setup:
`Remove-Item Env:MCDB_COSMOS_KEY -ErrorAction SilentlyContinue`. This does not erase
the primary key stored in either local config file.

## DynamoDB live (PowerShell)

Copy the [Dynamo template](src/main/resources/serialization-dynamo-cloud.properties.template)
to `src/main/resources/serialization-dynamo-cloud.properties` and fill in the
region, database prefix, collection and run prefix:

```powershell
Copy-Item src/main/resources/serialization-dynamo-cloud.properties.template `
    src/main/resources/serialization-dynamo-cloud.properties
```

```properties
multiclouddb.provider=dynamo
multiclouddb.connection.region=us-east-1
multiclouddb.database=your-test-db
multiclouddb.collection=your-test-orders
multiclouddb.runPrefix=pojo-review
```

The SDK uses the AWS default credential chain. These commands use temporary
environment credentials exported from an already configured SSO profile, so the
Java sample does not need additional AWS SSO modules on its classpath. AWS CLI v2
is required for this option; an IAM role or securely injected temporary environment
credentials work too. No endpoint override or dummy credentials are installed.

```powershell
$jar = 'target\multiclouddb-samples-1.0.0-SNAPSHOT-jar-with-dependencies.jar'
$main = 'com.multiclouddb.samples.serialization.ComplexPojoSample'
$cp = "$jar;src/main/resources"
aws sso login --profile YOUR-TEST-PROFILE
if ($LASTEXITCODE -ne 0) { throw 'AWS login failed' }
$session = aws configure export-credentials --profile YOUR-TEST-PROFILE --format process | ConvertFrom-Json
if ($LASTEXITCODE -ne 0) { throw 'Credential export failed' }
$env:AWS_ACCESS_KEY_ID = $session.AccessKeyId
$env:AWS_SECRET_ACCESS_KEY = $session.SecretAccessKey
$env:AWS_SESSION_TOKEN = $session.SessionToken
$session = $null
# Physical table for this run: your-test-db-pojo-<UUID>__your-test-orders
try {
    java -cp $cp $main dynamo
    $result = $LASTEXITCODE
} finally {
    Remove-Item Env:AWS_ACCESS_KEY_ID, Env:AWS_SECRET_ACCESS_KEY, Env:AWS_SESSION_TOKEN -ErrorAction SilentlyContinue
}
$result
```

Do not echo `$session` or credential environment variables. Use a fresh terminal
for this example so temporary credentials do not overwrite another workflow's
environment.

## Read results and clean up

The sample calls the public SDK:
**ensure database/container -> create two orders -> read one by key -> POJO update -> read -> Map update -> read -> upsert -> query one by status -> delete both documents**.
It compares reads, queries and restored POJOs to the corresponding original inputs.
Successful checks print `PASS`; document values are included only in mismatch errors.

The sample calls `restored.setStatus(Order.Status.PAID)` and `restored.setRevision(2)`,
then converts that complete POJO to a Map for `update()`. `Order` and its nested
models are regular mutable POJOs with getters/setters, not records.
**Current Cosmos/Dynamo update replaces the entire document**, not selected fields;
the readback verifies that all other fields are preserved.

The second update edits the returned Map directly, without restoring a POJO:
`payload(afterUpdate)` copies the application fields into a mutable Map without
provider metadata, then `put` changes `note` and revision to `3` before `update()`.
Both approaches send the complete document and preserve unedited fields.
The following upsert writes a fresh order from the JSON input (`NEW`, revision `4`).
Point reads use the `jackson-baseline` key and return only that order even though
both documents exist. The query stays in the same partition and sends
`status = @status` with `status = PAID` to the SDK. It must return exactly the
second, `PAID` order and exclude the first, `NEW` order; no client-side status filter
is used.
Known root provider fields (`id`, keys, Cosmos metadata) are excluded from
POJO comparison; unexpected application fields still fail.

Point reads call `client.read()` once, without waiting or retrying. Missing or stale
data fails the check immediately. The query block is directly in `exercise`, beside
the other SDK operations: it builds the request, calls `client.query()`, prints
diagnostics and follows continuation tokens up to ten pages without waiting or retrying.
Empty or stale query results fail the subsequent comparisons.
An unexpected operation error or failed comparison throws immediately.
There is no failure accumulation or continuation after a mismatch.
Cleanup is still attempted for a confirmed create.

Each query page prints `QueryPage.diagnostics()`: provider, operation, duration,
request ID, status code, request charge and item count. Missing diagnostics prints
`diagnostics=<unavailable>`; optional fields are not fabricated. Request charge is
provider-specific (Cosmos RU / Dynamo capacity), and `0.0` can mean unavailable
or not opted-in rather than zero cost. Duration is the SDK-reported duration,
not a separate benchmark.

ETags and session tokens are shown only as `etagPresent`/`sessionTokenPresent`.
Continuation tokens and native diagnostics are not printed. Request IDs and
operation names are length-limited and restricted to identifier characters.

Exit **0** means all executed checks passed. Exit **1** means at least one operation,
comparison, or cleanup failed. An exception or assertion failure stops the workflow's later
steps, so do not infer those steps ran from the overall command completing.

Each **confirmed successful create** enters its own `try/finally` cleanup scope,
deleting only that exact partitionKey + sortKey/id on success or failure.
If the second create fails, only the first document is deleted. If a later operation
fails, deletion is attempted for both, even if the second document's deletion throws.
`PASS delete` means both SDK delete calls completed; the sample does not add a separate
post-delete polling loop.
If both the workflow and deletion fail, the deletion exception replaces the original
exception under normal Java `finally` semantics. The client is still closed by
`try-with-resources`.
A conflict or otherwise
unconfirmed create is never blindly deleted. Ambiguous writes, failed cleanup,
Ctrl+C, process termination, or machine loss can leave data. On a caught workflow
failure, the error output includes the generated database/collection, partition key and document keys
`jackson-baseline` and `jackson-paid`. In the portal/your own tooling inspect only
those exact keys and delete documents you confirm belong to that run. If abrupt termination prevents
that error output, establish ownership from the document's run ID and synthetic
contents before deleting anything. Do not delete shared resources or delete by prefix.
The separate script below can remove the entire disposable resource, including leftover
documents, once you confirm it belongs to that run.

### Delete this run's resources (separate script)

The pinned public SDK has no database/container deletion API. Instead of adding native
SDK calls to the Java walkthrough, use
[`scripts/cleanup-serialization-sample.ps1`](scripts/cleanup-serialization-sample.ps1)
after the run. This is **manual**. It does not read or print your
properties file or primary key.

Copy the **full generated database name**, including `-pojo-<UUID>`, from the
`RESOURCE` output (not the prefix in properties). Each invocation deletes only one
exact resource. The script refuses bare prefixes and wildcards. It displays the
Azure resource ID or Dynamo table ARN so you can verify the account and target, then
requires typing `DELETE <exact-database-or-table-name>`. A name pattern is not proof
of ownership: stop if the displayed resource is not this run's disposable target.

For Cosmos, install Azure CLI and sign in to the subscription containing the account.
The Java primary key is **not** used by the cleanup script. Your Azure identity needs
permission to read and delete SQL databases in that account.

```powershell
az login
if ($LASTEXITCODE -ne 0) { throw 'Azure login failed' }
$database = 'COPY-FULL-GENERATED-DATABASE-NAME-FROM-RESOURCE-OUTPUT'
.\scripts\cleanup-serialization-sample.ps1 -Provider cosmos -Database $database `
    -Subscription 'YOUR-SUBSCRIPTION-ID' -ResourceGroup 'YOUR-RESOURCE-GROUP' `
    -CosmosAccount 'YOUR-ACCOUNT'
```

For Dynamo, install AWS CLI v2 and use the same test account/region as the Java run.
There is no Dynamo database resource; only the exact `<generated-database>__<collection>`
table is deleted. Cleanup needs `dynamodb:DescribeTable` and `dynamodb:DeleteTable`.
An explicit `-Profile` works after the temporary environment credentials above have
been cleared; omit it when intentionally using your current environment/role.

```powershell
$database = 'COPY-FULL-GENERATED-DATABASE-NAME-FROM-RESOURCE-OUTPUT'
.\scripts\cleanup-serialization-sample.ps1 -Provider dynamo -Database $database `
    -Collection 'your-test-orders' -Region 'us-east-1' -Profile 'YOUR-TEST-PROFILE'
```

Cosmos deletion includes all containers inside that generated database. Dynamo cleanup
waits for that one table to disappear using the CLI's bounded waiter. Lookup, permission,
deletion and waiter failures terminate the script; do not treat them as success.
Interrupted or ambiguous provisioning can still leave resources. Inspect the printed
target in the correct account before retrying cleanup. Previously created resources
without the run suffix are deliberately not accepted by this script.

## Failures

The workflow throws on an SDK error, mapping error or failed comparison.
Only `main` replaces the failure with a sanitized exception for console output.
For SDK failures it shows the category and nullable status code, not native
messages, causes, provider details or diagnostics. Additional cleanup/client-close
failures are reported by count; inspect only the printed run-specific resource and document keys.

Sample assertion messages include the expected/actual synthetic values or the
missing property's name, never a configured credential. There is no failure counter,
catch-and-continue loop, or sample-level retry of writes, point reads or queries.
Query pagination only fetches the next page; it does not poll for data.
Error-contract and point-read metadata demonstrations are outside this POJO walkthrough.

## Existing apps: migration and manual verification

The [Risk Platform](src/main/java/com/multiclouddb/samples/riskplatform/RiskPlatformApp.java)
is the existing customer-facing scenario, not replaced by a new demo framework.
Its `Models -> TenantManager -> SDK Map -> JSON HTTP/UI` path and the
[TODO app](src/main/java/com/multiclouddb/samples/todo/TodoApp.java) retain their
existing main-method startup behavior.

Direct migration corrections: Map readbacks remain application JSON, cursor JSON
callbacks are customer-owned, `Models` no longer calls JsonNode the portable SDK
format, and shipped Cosmos configs/templates no longer pass the PR-rejected
`connectionMode` setting. The profile now includes **only `static/**`** from the old
resource tree, restoring both apps' HTML without packaging account configs.

Compilation and artifact checks do not establish native provider behavior.
Use the optional emulator runbook below to exercise the migrated apps.

### Optional emulator smoke runbook (not executed here)

Use only a **disposable local emulator** that you deliberately started. The legacy
apps' `main` methods auto-provision and/or seed fixed demo targets; they **do not
inherit the POJO sample's owned-key cleanup safeguards**. Do not point these commands
at cloud accounts or shared production data. Account/permissions/cost approval
is still required before any later live experiment.

After running the pinned build script, keep the JAR first on the classpath; add
the shipped local configs externally, never rebuild with secrets in resources:

```powershell
$jar = 'target\multiclouddb-samples-1.0.0-SNAPSHOT-jar-with-dependencies.jar'
$cp = "$jar;src\main\resources"
# Verify the selected *-dynamo.properties endpoint is http://localhost:8000.
# Separate terminals; start your disposable DynamoDB Local instance first.
java "-Dmulticlouddb.config=todo-app-dynamo.properties" -cp $cp com.multiclouddb.samples.todo.TodoApp
java "-Drisk.config=risk-platform-dynamo.properties" -cp $cp com.multiclouddb.samples.riskplatform.RiskPlatformApp
```

In another terminal:

```powershell
$todo = 'http://localhost:8080/api/todos'
$id = 'smoke-' + [guid]::NewGuid().ToString()
$body = @{ id = $id; title = 'Synthetic smoke task' } | ConvertTo-Json
Invoke-RestMethod $todo -Method Post -ContentType 'application/json' -Body $body
Invoke-RestMethod "$todo/$id"
Invoke-RestMethod "$todo/$id" -Method Put -ContentType 'application/json' -Body '{"completed":true}'
Invoke-RestMethod $todo
Invoke-RestMethod "$todo/$id" -Method Delete
# Final GET should report HTTP 404. This deletes only the selected smoke item.
Invoke-RestMethod 'http://localhost:8090/api/tenants'
Invoke-RestMethod 'http://localhost:8090/api/dashboard?tenant=acme-capital'
```

Open the two UIs (`8080`, `8090`). In Risk Platform select the seeded tenant, inspect
portfolios/positions, and acknowledge an alert. Check that the alert's original
message/severity survive and open-alert count decreases. This is the customer
scenario to review; compilation alone does not establish it works natively.
Stop each foreground app with Ctrl+C. Do not use database/table-wide cleanup
against live targets; dispose of only your dedicated local emulator when finished.

Change Feed additionally needs a Streams-capable local Dynamo endpoint (not every
DynamoDB Local setup exposes the required Streams API). If unavailable, record
the smoke as **blocked**, not passed; do not silently switch to a live account:

```powershell
# Only for the disposable local endpoint. Enable existing sample logs for this local run.
java "-Dmulticlouddb.config=change-feed-dynamo.properties" `
    "-Dlogback.configurationFile=src/main/resources/logback.xml" `
    -cp $cp com.multiclouddb.samples.changefeed.ChangeFeedSample
```

Check actual create/update/delete events and the token round-trip, not just exit
or compile status. For Cosmos emulator use the corresponding `*-cosmos.properties`
and your emulator truststore (`"-Djavax.net.ssl.trustStore=C:\path\to\truststore"`);
feed smoke additionally requires an emulator version supporting AVAD. The native
SDK helper may provision its test container. Extended retention needs a suitable
live account and is intentionally not part of this offline/local verification.

### Record friction, not automatic design decisions

| Observation | Current sample/application approach | Team/SDK follow-up to evaluate (not implemented or approved) |
| --- | --- | --- |
| Mapping/date/null policy is customer boilerplate | Explicit Jackson settings and direct calls, one visible fixture and exact comparisons | Documentation/usability review; no automatic serializer redesign |
| Cosmos/Dynamo `update` replaces; existing TODO edits and Risk alert acknowledgement merge client-side then upsert | Keep current business behavior and verify preserved fields | Concurrent lost-update risk remains. Any partial-update work would improve the existing update API; a separate API is not agreed |
| Missing read is null; writes can throw | Read once and fail if absent or mismatched; propagate errors and display only category/status at the console boundary | Detailed error-contract evaluation is outside this simplified walkthrough; query diagnostics show only available public fields, with no new API or overhead claim |
| Existing app HTTP error policies are simplistic | TODO retains its category-bearing 500 and Risk its generic 500; no redesign of all handlers | Existing handlers may echo exception messages, and do not surface diagnostics. Harden before customer deployment; do not treat legacy app logs/HTTP as sanitized |
| Existing list methods consume one QueryPage; watcher/consumer failure policies are not a full resilient feed processor | Existing behavior retained; actual feed/thread behavior needs native verification | Review pagination, resumability, terminal cursors and error policy with realistic data |
| Native configuration and resources matter after compile succeeds | Remove rejected transport config; include static assets without credentials | Run actual local/native smoke and Windows checks before declaring apps migration-complete |

### Team review checklist

- Follow the visible JSON input into a POJO, through customer Map conversion and each public CRUD/query call, then compare the restored POJO with the original.
- Review required setup/boilerplate and failure-path code in the three linked files; note unclear ownership or surprising defaults.
- Inspect nested objects/lists/maps, enums, dates, and null versus missing. Numeric limits are outside this sample's scope; do not accept coercion as a hidden fix.
- Confirm replacement `update` versus app-side read/merge/upsert, including concurrency limitations.
- Review missing/stale reads, immediate failure on errors, and exact-key cleanup.
- Record provider/runtime, pinned SHA, exact input, observed behavior, current workaround, and a separate proposed follow-up. Human review, live/Windows verification and release approval remain open.

## Evidence and limits

The terminal build compiles the samples and verifies installed/resolved SDK artifact
hashes. It does not include a serialization JUnit suite or run the live sample.
The sample itself retains its value comparisons, bounded pagination and
document-cleanup checks.

Build and artifact checks do **not access a Cosmos or Dynamo live account**.
Run against your own test targets to evaluate native provider behavior. This sample
does not establish a portable numeric-limit contract, and includes no SDK
implementation or product-policy changes.
