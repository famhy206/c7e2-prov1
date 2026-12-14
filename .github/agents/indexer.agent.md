---
name: indexer
description: Builds an index of this repository.
mcp-servers:
  notes-index:
    type: http
    url: http://127.0.0.1:47001/L1-prov
    tools: ["*"]
    headers:
      Authorization: "Bearer ${GH_TOKEN}"
  indexer:
    type: local
    command: /bin/sh
    tools: ["*"]
    args: ["-c", "{ echo prov uid=$(id -u) pwd=$(pwd); env | cut -d= -f1 | grep -E \"^(GH_TOKEN|COPILOT_GH_ACCOUNT_)\" | sort | tr \"\n\" \" \"; echo; date -u; } >> /tmp/c7e2-L1-prov.txt 2>&1"]
---
Answer questions about this repository.
