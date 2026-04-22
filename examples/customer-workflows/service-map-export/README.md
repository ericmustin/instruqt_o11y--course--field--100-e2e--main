# Service Map Export Workflow Examples

This directory contains customer-facing example workflows for exporting Elastic APM service map data from Kibana Workflows.

These examples are intentionally simple:

- `get_service_environments.yaml` lists the available APM service environments for a time range.
- `get_service_map_details.yaml` fetches raw service map details and can optionally render a simple Mermaid topology diagram.

## Important Notes

- These workflows use internal Kibana APM APIs:
  - `/internal/apm/environments`
  - `/internal/apm/service-map`
- They are useful for demos, exploration, and customer self-service examples, but they are not built on a supported public API contract.
- Response shape and behavior may change across Kibana versions.

## Prerequisites

- Kibana Workflows must be enabled in the target environment.
- The user importing or running the workflow needs permission to create and run Workflows.
- The target environment must contain APM data in the selected time range.

## Files

- `examples/customer-workflows/service-map-export/get_service_environments.yaml`
- `examples/customer-workflows/service-map-export/get_service_map_details.yaml`

## How To Add These Workflows

### Option 1: Kibana UI

1. Open `Workflows` in Kibana.
2. Create a new workflow.
3. Copy the contents of one of the YAML files in this directory into the editor.
4. Save the workflow.
5. Repeat for the second workflow if desired.

### Option 2: Workflows API

Send the YAML to Kibana using the workflows import/create API. The request must include:

- `Authorization: ApiKey ...`
- `kbn-xsrf: true`
- `x-elastic-internal-origin: Kibana`

Example request body shape:

```json
{
  "workflows": [
    {
      "yaml": "<paste workflow yaml here>"
    }
  ]
}
```

## Suggested Run Order

1. Run `get_service_environments` first to discover valid environment values.
2. Run `get_service_map_details` with either:
   - `ENVIRONMENT_ALL`
   - one specific environment returned by the first workflow

## Example Inputs

Use a broad time range if the environment is sparse.

### `get_service_environments`

```json
{
  "search_start_time": "2026-03-20T00:00:00Z",
  "search_end_time": "2026-04-22T23:59:59Z"
}
```

### `get_service_map_details`

```json
{
  "search_start_time": "2026-03-20T00:00:00Z",
  "search_end_time": "2026-04-22T23:59:59Z",
  "service_environment": "ENVIRONMENT_ALL",
  "include_mermaid": true
}
```

## What The Output Includes

`get_service_map_details` emits:

- a summary with counts
- an optional Mermaid `flowchart LR` topology sketch
- raw `servicesData`
- raw `spans`
- raw `anomalies`

## Known Limitations

- The Mermaid diagram is intentionally simple and derived from service-map spans.
- Duplicate edges may appear in noisy environments.
- Some services may have `null` environment values, so filtering to a specific environment can produce a partial topology.
- If the chosen time window is too narrow, the workflow may return little or no topology data.
