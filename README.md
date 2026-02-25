# agent-day-doc-report

Standalone MCP server that generates professional DOCX reports using OCI Generative AI. Fully self-contained — Terraform creates everything: Agent, Knowledge Base, document storage, compute, networking, IAM.

Exposes a single `generate_docx_report` tool designed to be registered as a custom MCP tool in OCI Agent Hub.

## Architecture

```
OCI Agent Hub (orchestrator)
    |
    +-- Custom MCP tool --HTTP--> MCP Server (port 8000)
                                      |
                                      +-- generate_docx_report tool
                                      |     +-- Plans sections (LLM call)
                                      |     +-- Per-section KB search (same Agent)
                                      |     +-- Writes each section (LLM call)
                                      |     +-- Executive summary + conclusion
                                      |     +-- Assembles DOCX + uploads to Object Storage
                                      |
                                      +-- OCI Auth (Instance Principals)
```

## What Terraform Creates

| Resource | Purpose |
|----------|---------|
| VCN + public subnet | Networking with ports 22 and 8000 open |
| Compute instance | Oracle Linux 8 VM running the MCP server |
| Documents bucket | Upload your source documents here |
| Reports bucket | Generated DOCX reports go here |
| Knowledge Base | Hybrid search over ingested documents |
| GenAI Agent + endpoint | Single agent with RAG tool for KB search |
| IAM policy | Instance Principals auth — grants the VM access to GenAI + Object Storage by instance OCID |

## How Deployment Works

Terraform creates the **infrastructure and runtime environment** (VM, Python 3.11, pip packages, systemd service, firewall rules) via cloud-init. However, the **application code** (`server.py`, `docx_report.py`, `oci_auth.py`) is deployed separately via SCP. This is by design — you can update app code without re-running Terraform. The `deploy_command` Terraform output gives you the one-liner.

## Quick Start

```bash
# 1. Edit terraform.tfvars with your tenancy OCID and compartment OCID
cd terraform
vim terraform.tfvars

# 2. Deploy infrastructure
terraform init && terraform apply

# 3. Upload documents to the KB bucket
oci os object bulk-upload \
  -ns $(terraform output -raw object_storage_namespace) \
  -bn $(terraform output -raw documents_bucket) \
  --src-dir ../sample_docs --overwrite --content-type auto

# 4. Re-ingest (after uploading new documents)
# Use OCI Console: AI Services > GenAI Agents > Knowledge Bases > Create Ingestion Job

# 5. Deploy app code
terraform output -raw ssh_private_key > /tmp/docreport_key && chmod 600 /tmp/docreport_key
IP=$(terraform output -raw mcp_server_public_ip)
scp -i /tmp/docreport_key ../oci_auth.py ../docx_report.py ../server.py opc@$IP:/home/opc/agent-day-doc-report/
ssh -i /tmp/docreport_key opc@$IP 'sudo systemctl restart mcp-server'

# 6. Test
curl -X POST http://$IP:8000/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Registering the Report Tool on the OCI Agent

The server exposes a REST endpoint at `/api/generate_report` alongside the MCP endpoint. To let the OCI Agent call it, register it as a custom **API endpoint calling** tool.

### Option A: OCI Console (manual)

1. Go to **AI Services > Generative AI Agents > your agent > Tools > Create Tool**
2. Select **Custom tool** > **API endpoint calling (agent execution)**
3. Paste the OpenAPI schema (see `openapi.json` in this repo)
4. Auth: **None** (or configure as needed)
5. Select the VCN and subnet created by Terraform
6. **Note**: OCI requires HTTPS. You'll need an API Gateway or Load Balancer with TLS in front of the VM.

### Option B: OCI API Gateway (terraform)

Add an API Gateway with TLS termination in front of the VM. This gives you an HTTPS URL that the OCI Agent can call. See `terraform/apigateway.tf` (if present).

### Option C: LangGraph orchestrator

Skip the OCI Agent tool registration entirely. Use a LangGraph agent (like the reference `oci-report-agent` project) that connects to the MCP server as a client and orchestrates the RAG + report flow itself. The OCI Agent is used only for KB search via its endpoint.

### HTTPS Requirement

OCI Agent API endpoint tools **require HTTPS**. The MCP server runs plain HTTP on port 8000. To bridge this gap, put an OCI API Gateway or Load Balancer with TLS in front of the VM, or use Option C which avoids this requirement.

## Teardown

```bash
cd terraform
terraform destroy
```
