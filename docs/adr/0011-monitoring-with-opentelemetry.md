# Monitor the app with OpenTelemetry, off by default

Owners can turn on metrics, which show that something is wrong, and traces, which show where a request spent its time. Both are off by default, because most owners don't run monitoring tools. Our code uses OpenTelemetry for both, because its add-ons for Connect (`otelconnect`) and PostgreSQL (`otelpgx`) already do most of the measuring.

**Metrics** are on a `/metrics` page that Prometheus can collect from. It has its own port, because the app's normal port is usually open to the internet through the owner's proxy. We measure:

- API calls: how many, how long they take, and which fail
- expected errors, by name, because they count as successful requests
- database connections: in use, idle, the maximum, and time spent waiting for one
- the Go program's memory and goroutines
- the app's version

**Traces** are sent to one address, using OpenTelemetry's standard format, OTLP, over HTTP. Many tools accept it, so we need no code for any one product. Every API request is traced, because an installation has few users and the slow request might be one we skipped. Live updates will be the exception: a connection stays open as long as its page, so its trace could last for hours.

**Settings:** giving an address turns each one on. They are set like any other setting, in the file, an environment variable or a flag.

| Setting | Environment variable | Example |
| --- | --- | --- |
| `metrics.address` | `OPENCASHBOOK_METRICS_ADDRESS` | `127.0.0.1:9464` |
| `traces.endpoint` | `OPENCASHBOOK_TRACES_ENDPOINT` | `http://jaeger:4318/v1/traces` |

With `127.0.0.1`, only the server itself can reach the metrics. In Docker, other containers can only reach them with `:9464`, and the port must not be published.

**Logs:** every API request gets a trace ID, even with traces off, so its log lines can always be matched. `internal/logging` adds `trace_id` and `span_id` to them, so the code that logs doesn't change. The app makes its own IDs and doesn't use one sent by the caller, because a stranger could otherwise choose the IDs in our logs.

**Privacy:** monitoring data often goes to another system. Like logs, traces may contain IDs but never financial or personal data. Metrics contain no company, user or record IDs, because each ID adds another series to store, and would show how active each company is. We don't measure business activity, such as how many expenses were created.

**When something goes wrong:** an invalid address, or a metrics port already in use, stops the app at startup with a clear message. The traces address must have `http` or `https`, a host and a path. If the path is missing, the message suggests `/v1/traces`. We check this ourselves, because OpenTelemetry only logs an address it can't read, and carries on. If the traces can't be delivered, at startup or later, the app carries on, drops them and logs a warning without repeating it constantly.

## Considered Options

- **Prometheus's own library for metrics**: simpler and stable, and the better choice without traces. But the add-ons don't work with it, so we would write and test their measurements ourselves, and use two libraries.
- **Metrics only**: fewer dependencies, but metrics can't show which step of a request was slow.
- **`/metrics` on the app's normal port**: one port less, but easy to publish by accident.
- **Sending metrics instead of having them collected**: suits some online services, but isn't how Prometheus is normally used.
- **A separate `enabled` setting**: more explicit, but allows "enabled, with no address".
- **Sending logs through OpenTelemetry**, with `otelslog`: not needed to match logs with traces, and can be added later.
- **Monitoring the browser**: a page that crashes there is invisible to the Go program, so browser errors are worth a decision of their own. Tracing in the browser is still experimental in OpenTelemetry.

## Consequences

`otelconnect` counts an expected error as a success, so the code that returns one must also record its name for the metrics. It's easy to forget, so each expected error needs a test that it's counted.

Both add-ons copy error text into traces, and it can contain something a user typed. One step cleans every trace just before it is sent, removing the text and keeping the error code. A test puts a made-up private value in an error and fails if it comes out, so updating an add-on can't silently undo this.

Traces include the text of database queries, but not their values. This is only safe while queries use placeholders such as `$1`, and never have values pasted into them.

`/metrics` has no password, so the guide for owners must say that its port must not be open to the internet.

OpenTelemetry also reads its own environment variables. Our code sets everything decided here, so they can't turn traces on, change the address or change which requests are traced. The one we support is `OTEL_EXPORTER_OTLP_HEADERS`, which holds the key that online services usually need. It saves us a secret setting of our own, but unlike the database password, the key can't come from a file.

A small part of OpenTelemetry always runs, to create the trace IDs, but nothing leaves the server unless an owner turns it on.

The add-ons and the part that produces the `/metrics` page are still version 0.x, so an update could rename a metric and break an owner's charts.

`otelconnect` only sees calls made through Connect. Downloads use ordinary web addresses, so they need their own measuring when they are built.
