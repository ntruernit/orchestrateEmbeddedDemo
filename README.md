# watsonx Orchestrate Embedded Chat Demo

A minimal HTML page that embeds a watsonx Orchestrate chat widget.

## Prerequisites

- Python 3 (for the local server)
- A watsonx Orchestrate instance with embed access

## Setup

### 1. Disable Embed Security in watsonx Orchestrate

In your watsonx Orchestrate settings, disable the **embed security** option. This allows the widget to load from `localhost` without origin restrictions.

### 2. Add Your Embed Snippet

Open `index.html` and replace the `<script>` block at the bottom of `<body>` with your own configuration snippet from the watsonx Orchestrate console. It should look like this:

```html
  window.wxOConfiguration = {
    orchestrationID: "<your-orchestration-id>",
    hostURL: "https://<your-region>.watson-orchestrate.cloud.ibm.com",
    rootElementID: "root",
    deploymentPlatform: "ibmcloud",
    crn: "crn:v1:bluemix:public:watsonx-orchestrate:<region>:a/<account-id>:<instance-id>::",
    chatOptions: {
        agentId: "<your-agent-id>",
    }
  };
```

### 3. Start the Local Server

```bash
python3 -m http.server 8080
```

### 4. Open in Browser

Navigate to [http://localhost:8080](http://localhost:8080).

The chat widget launcher will appear on the page. Click it to open the assistant.
