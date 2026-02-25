# Agent in a Day - DOCX Report Server

Build and deploy a standalone MCP server that generates professional DOCX reports
using OCI Generative AI. Everything is created from scratch by Terraform — one
agent, one Knowledge Base, one VM, no dependencies on any other project.

**Time:** ~45 minutes
**Cost:** Under $5 if you tear down the same day

---

## What You'll Build

A single MCP server running on an OCI VM that:

1. Accepts a report request (title + query)
2. Plans 3-6 report sections using an LLM
3. For each section, searches a Knowledge Base for targeted data
4. Writes each section with tables and charts
5. Generates an executive summary and conclusion
6. Assembles a branded DOCX document
7. Uploads it to Object Storage and returns the URL

```
You upload documents
        |
        v
  Documents Bucket --> Knowledge Base (hybrid search)
                            |
                            | searched by
                            v
  OCI Agent Hub -----> MCP Server (port 8000)
  (orchestrator)            |
                            +-- Plans sections (LLM)
                            +-- Searches KB per section
                            +-- Writes each section (LLM)
                            +-- Assembles DOCX
                            +-- Uploads to Reports Bucket
                            |
                            v
                      Download URL
```

There is **one agent** in this solution. The MCP server uses it as a search
engine for document retrieval. OCI Agent Hub (if you register the tool there)
acts as the orchestrator that decides when to call the tool.

---

## Prerequisites

- An **OCI tenancy** with access to OCI Generative AI (Frankfurt region)
- **OCI CLI** installed and configured (`~/.oci/config`)
- **Terraform** installed (v1.5+)
- A **compartment** where you can create resources
- Some **documents** to upload (PDFs, DOCX, text files — the source data for reports)

### Check Your Region

This tutorial uses **Frankfurt** (`eu-frankfurt-1`). OCI GenAI Agents are available
in Frankfurt, Chicago, Ashburn, and other regions. Check the
[OCI GenAI docs](https://docs.oracle.com/en-us/iaas/Content/generative-ai/overview.htm)
for the latest list.

### Knowledge Base Limits

Each region has a limited number of KB slots (typically 15-18). If you hit the
limit, clean up unused KBs in the OCI Console or try another region.

---

## Step 1: Get the Code

```bash
cd ~/dev
git clone <repo-url> agent-day-doc-report
cd agent-day-doc-report
```

### What's in the Repo

```
agent-day-doc-report/
+-- server.py              # MCP server (FastMCP, port 8000, one tool)
+-- docx_report.py         # Report engine (plan, write, style, chart, assemble)
+-- oci_auth.py            # OCI auth + LLM chat + KB search
+-- requirements.txt       # Python dependencies
+-- sample_docs/           # Put your source documents here
+-- terraform/
    +-- terraform.tfvars   # <-- EDIT THIS (2 values)
    +-- variables.tf       # Input variables with defaults
    +-- provider.tf        # OCI provider
    +-- datasource.tf      # Image lookup, shape/AD discovery
    +-- network.tf         # VCN + public subnet
    +-- compute.tf         # VM + IAM dynamic group + policy
    +-- agent.tf           # GenAI Agent + KB + RAG tool + endpoint
    +-- storage.tf         # Documents bucket + reports bucket
    +-- cloud-init.yaml    # VM bootstrap (Python, deps, systemd)
    +-- outputs.tf         # IPs, OCIDs, helper commands
```

---

## Step 2: Add Your Documents

Put the documents you want searchable into a `sample_docs/` folder at the
project root. These will be uploaded to Object Storage and ingested into the
Knowledge Base.

```bash
mkdir -p sample_docs

# Copy your files (PDFs, DOCX, TXT, etc.)
cp ~/Downloads/oracle_fy2025_report.pdf sample_docs/
cp ~/Downloads/company_overview.docx sample_docs/
```

The more relevant data you provide, the better the reports will be. The KB
search retrieves context per-section, so having multiple documents covering
different topics works well.

---

## Step 3: Configure terraform.tfvars

Edit `terraform/terraform.tfvars`. You only need to set **two values**:

### 3.1 `compartment_ocid`

Where all resources will be created.

**How to find it:**
1. Log into the [OCI Console](https://cloud.oracle.com)
2. Hamburger menu > **Identity & Security** > **Compartments**
3. Click your compartment (or create a new one like `doc-report-workshop`)
4. Copy the **OCID**

### 3.2 `prefix` (optional)

A short label prepended to every resource name. Default is `docreport`.
Change it if you want to avoid name collisions.

### Example

```hcl
prefix           = "docreport"
region           = "eu-frankfurt-1"
compartment_ocid = "ocid1.compartment.oc1..aaaaaaa..."
genai_model      = "meta.llama-3.3-70b-instruct"
```

That's it. Terraform creates everything else.

---

## Step 4: Deploy with Terraform

```bash
cd terraform
terraform init
terraform plan
```

Review the plan. You should see ~15 resources. Then:

```bash
terraform apply
```

Type `yes`. This takes 3-5 minutes.

### What Gets Created

| Resource | Name | Purpose |
|----------|------|---------|
| VCN | `docreport-vcn` | Network (10.1.0.0/16) |
| Public Subnet | `docreport-subnet` | VM lives here |
| Security List | `docreport-seclist` | Opens SSH (22) + MCP (8000) |
| Compute Instance | `docreport-mcp-server` | Oracle Linux 8, 1 OCPU, 8GB RAM |
| Documents Bucket | `docreport-documents` | Upload source documents here |
| Reports Bucket | `docreport-reports` | Generated DOCX reports land here |
| Knowledge Base | `docreport-kb` | Hybrid search over your documents |
| Data Source | `docreport-datasource` | Links KB to the documents bucket |
| Ingestion Job | `docreport-initial-ingestion` | First indexing run |
| Agent | `docreport-agent` | GenAI Agent with RAG tool |
| Agent Endpoint | `docreport-endpoint` | API endpoint for KB search |
| RAG Tool | `rag-tool` | Connects KB to the agent |
| Dynamic Group | `docreport-mcp-dyn-group` | IAM identity for the VM |
| IAM Policy | `docreport-mcp-policy` | Grants GenAI + Object Storage access |

### Cost

| Resource | Cost |
|----------|------|
| Compute (1 OCPU, 8 GB) | ~$30/month if left running |
| Everything else | Pennies (pay-per-API-call, per-GB storage) |

> Destroy the same day = well under $5.

---

## Step 5: Upload Documents

After Terraform finishes, upload your documents to the documents bucket:

```bash
oci os object bulk-upload \
  -ns $(terraform output -raw object_storage_namespace) \
  -bn $(terraform output -raw documents_bucket) \
  --src-dir ../sample_docs --overwrite --content-type auto
```

Then trigger a KB ingestion so the agent can search them:

**Option A: OCI Console**
1. Go to **AI Services** > **Generative AI Agents** > **Knowledge Bases**
2. Click `docreport-kb` > **Data Sources** > `docreport-datasource`
3. Click **Create Ingestion Job**
4. Wait for it to complete (1-3 minutes depending on document count)

**Option B: OCI CLI**
```bash
oci generative-ai-agent data-ingestion-job create \
  --compartment-id $(terraform output -raw compartment_ocid 2>/dev/null || grep compartment_ocid terraform.tfvars | cut -d'"' -f2) \
  --data-source-id $(terraform output -raw datasource_ocid 2>/dev/null || echo "check OCI console") \
  --display-name "manual-ingestion"
```

> **Note:** Terraform runs an initial ingestion job at deploy time, but the
> documents bucket is empty then. You need to re-ingest after uploading files.

---

## Step 6: Deploy App Code to the VM

Terraform creates the VM and installs dependencies via cloud-init, but the
Python files need to be copied over:

```bash
# Save the SSH key
terraform output -raw ssh_private_key > /tmp/docreport_key
chmod 600 /tmp/docreport_key

# Get the IP
IP=$(terraform output -raw mcp_server_public_ip)
echo "Server IP: $IP"

# Copy the app files
scp -i /tmp/docreport_key \
  ../oci_auth.py ../docx_report.py ../server.py \
  opc@$IP:/home/opc/agent-day-doc-report/

# Restart the service
ssh -i /tmp/docreport_key opc@$IP 'sudo systemctl restart mcp-server'
```

### Verify

```bash
# Check service status
ssh -i /tmp/docreport_key opc@$IP 'sudo systemctl status mcp-server'

# Watch logs
ssh -i /tmp/docreport_key opc@$IP 'sudo journalctl -u mcp-server -f'
```

You should see:
```
INFO:     Uvicorn running on http://0.0.0.0:8000
```

---

## Step 7: Test

### List available tools

```bash
IP=$(terraform output -raw mcp_server_public_ip)

curl -X POST http://$IP:8000/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

You should see `generate_docx_report` in the response.

### Generate a report

```bash
curl -X POST http://$IP:8000/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "generate_docx_report",
      "arguments": {
        "title": "Oracle FY2025 Analysis",
        "query": "Analyze Oracle fiscal year 2025 financial results"
      }
    }
  }'
```

This takes 2-3 minutes (multiple LLM + KB calls). The response includes an
Object Storage URL where you can download the DOCX.

---

## Step 8: Register in OCI Agent Hub (Optional)

To let OCI Agent Hub call this tool automatically:

1. **OCI Console** > **AI Services** > **Agent Hub**
2. Create or edit an agent
3. Add a **Custom MCP Tool**
4. Set the endpoint URL:
   ```
   http://<your-server-ip>:8000/mcp
   ```
   (Get this from `terraform output mcp_endpoint`)
5. Users can now say "Generate a report on X" and the agent will call your tool

---

## How It Works

When `generate_docx_report` is called:

```
1. PLAN (1 LLM call)
   "What sections should this report have?"
   --> ["Revenue Performance", "Cloud Growth", "Profitability", "Outlook"]

2. WRITE EACH SECTION (1 KB search + 1 LLM call per section)
   For "Revenue Performance":
     KB: "Analyze Oracle FY2025 Revenue Performance" --> relevant paragraphs
     LLM: write heading + text + data table + chart_data as JSON

   For "Cloud Growth":
     KB: "Analyze Oracle FY2025 Cloud Growth" --> different relevant paragraphs
     LLM: write section JSON
     ... repeat for each section

3. EXECUTIVE SUMMARY (1 LLM call)
   Combines all section summaries into a 2-3 paragraph overview

4. CONCLUSION (1 LLM call)
   Recommendations and areas for further analysis

5. ASSEMBLE DOCX
   Oracle-branded styling, data tables, bar charts, centered title page

6. UPLOAD
   PUT to reports bucket, return download URL
```

For a 5-section report: **13 API calls** = 1 plan + 5 KB + 5 writes + 1 summary + 1 conclusion.

The key insight: each section gets its **own KB search** with a targeted query.
A section about cloud growth searches for cloud-specific data, not the same
generic blob used for revenue analysis. This is what makes the reports good.

---

## Local Development

Run the server locally with `~/.oci/config` credentials:

```bash
pip install -r requirements.txt

# Set env vars (get values from terraform output)
export OCI_REGION=eu-frankfurt-1
export AGENT_REGION=eu-frankfurt-1
export AGENT_ENDPOINT_OCID=$(cd terraform && terraform output -raw agent_endpoint_ocid)
export COMPARTMENT_OCID=ocid1.compartment.oc1..aaaaaaa...
export GENAI_MODEL=meta.llama-3.3-70b-instruct
export OBJECT_STORAGE_NAMESPACE=$(cd terraform && terraform output -raw object_storage_namespace)
export REPORTS_BUCKET=$(cd terraform && terraform output -raw reports_bucket)

# Optional: specify OCI config profile
export OCI_CLI_PROFILE=FRANKFURT

python server.py
```

### Quick Syntax Check (No OCI Needed)

```bash
python -c "
import ast
for f in ['oci_auth.py', 'docx_report.py', 'server.py']:
    with open(f) as fh:
        ast.parse(fh.read())
    print(f'{f}: syntax OK')
"
```

---

## Troubleshooting

### "Connection refused" on port 8000

Cloud-init takes 2-3 minutes after the instance starts. Check:
```bash
ssh -i /tmp/docreport_key opc@$IP 'sudo journalctl -u mcp-server --no-pager -n 50'
```

### KB search returns empty

- Did you upload documents? (Step 5)
- Did you re-run ingestion after uploading? The initial ingestion runs on an empty bucket.
- Check the KB in OCI Console: does it show ingested documents?

### "No module named 'oci'"

SSH in and install manually:
```bash
ssh -i /tmp/docreport_key opc@$IP
cd /home/opc/agent-day-doc-report
python3.11 -m pip install --user -r requirements.txt
sudo systemctl restart mcp-server
```

### Report generation is slow

Each report makes 10-15 API calls. Normal time is 2-3 minutes. If it's slower,
the LLM endpoint might be under load — this is expected with on-demand models.

### Knowledge Base limit reached

Each region has ~15-18 KB slots. Delete unused KBs in OCI Console or use
a different region.

### Instance Principals not working

Dynamic group + policy take a few minutes to propagate after `terraform apply`.
Wait 5 minutes and restart:
```bash
ssh -i /tmp/docreport_key opc@$IP 'sudo systemctl restart mcp-server'
```

---

## Teardown

Destroy everything when you're done:

```bash
cd terraform
terraform destroy
```

Type `yes`. This removes all ~15 resources: VM, Agent, KB, buckets, networking,
IAM policy — everything.

**Double-check:** OCI Console > your compartment > look for anything with
`docreport-*`. Delete any stragglers manually.

> Do this the same day to avoid ongoing compute charges.
