# OpenAI-compatible provider

The **`nucleusiq-openai-compatible`** package runs NucleusIQ agents against **any server that speaks the OpenAI Chat Completions protocol**. Your GPU, your model, your key.

Use it for **vLLM**, **SGLang**, **TGI**, **llama.cpp**, **LM Studio**, **NVIDIA NIM**, Ollama's `/v1` shim, and OpenAI-compatible clouds (OpenRouter, Together, Fireworks, DeepInfra, Databricks, LiteLLM, **Azure OpenAI / Microsoft Foundry v1**).

!!! success "🟢 `nucleusiq-openai-compatible` 0.2.0 (v0.7.16)"

    Requires **`nucleusiq>=0.7.13`** and **Python ≥3.12**. **0.2.0** adds a working Azure / Foundry Chat Completions path, optional Entra ID via `[azure]`, and constructor-only credentials.

    This is a **separate package** from [`nucleusiq-openai`](openai-provider.md). The cloud OpenAI adapter owns Responses API, hosted tools, and tiktoken. This package owns self-hosted and third-party Chat Completions servers. It does **not** depend on `nucleusiq-openai`.

!!! warning "Not the Azure SDK"

    Azure / Foundry is supported on the **v1 Chat Completions URL** (`https://{resource}.openai.azure.com/openai/v1` or `https://{resource}.services.ai.azure.com/openai/v1`). A bare portal host is rewritten to `/openai/v1`. Classic deployment URLs (`/openai/deployments/{name}/...?api-version=...`) and the `AzureOpenAI` client are **not** used. See [Azure OpenAI and Foundry](#azure-openai-and-foundry).

## Why a separate package

Pointing `BaseOpenAI(base_url=...)` at a self-hosted server looks tempting and produces tokens, but NucleusIQ's context engine reads provider metadata. The cloud adapter then:

- requires `OPENAI_API_KEY` (a local vLLM with no `--api-key` needs a fake key)
- assumes a **128K** window for unknown models (Gemma at `--max-model-len 32768` never compact)
- counts tokens with **tiktoken** (wrong family for Llama / Qwen / Gemma)
- routes native tools to the **Responses API** (self-hosted servers have no `/v1/responses`)
- guesses capabilities from the **model name string**

This package declares capabilities. Nothing is inferred from `my-finetune-v3`.

## Installation

```bash
pip install "nucleusiq>=0.7.16" nucleusiq-openai-compatible
```

Optional extras:

```bash
pip install "nucleusiq-openai-compatible[tokenizer]"   # exact token counts
pip install "nucleusiq-openai-compatible[azure]"       # Microsoft Entra ID only
```

`pip install nucleusiq-openai-compatible` does **not** install Azure packages. `azure-identity` is an optional extra.

| Install | What is installed | Use for |
|---------|-------------------|---------|
| `pip install nucleusiq-openai-compatible` | base package only | vLLM, SGLang, OpenRouter, Azure / Foundry **API key** |
| `pip install 'nucleusiq-openai-compatible[azure]'` | base + `azure-identity` | Azure / Foundry **Microsoft Entra ID** via `entra_token_provider()` |
| `pip install 'nucleusiq-openai-compatible[tokenizer]'` | base + `tokenizers` | exact Hugging Face token counts |

Azure API-key auth needs no extra. Pass the key as `api_key=`. The `[azure]` extra is required only when you call `entra_token_provider()`.

`azure_auth.py` always ships with the package. Importing `nucleusiq_openai_compatible` does **not** import `azure.identity`. That import runs only inside `entra_token_provider()`. Package import, vLLM, and Azure API-key use do not raise `ImportError`.

## Quick start

```python
import asyncio

from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.agents.task import Task
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq_openai_compatible import OpenAICompatibleLLM


async def main() -> None:
    llm = OpenAICompatibleLLM(
        base_url="http://gpu-node-1:8000/v1",
        model="gemma-4-27b-it",       # your --served-model-name
        api_key="token-abc123",       # omit entirely if the server has no key
        context_window=32_768,        # must match --max-model-len
        engine="vllm",
    )

    agent = Agent(
        name="analyst",
        prompt=ZeroShotPrompt().configure(
            system="You are a concise data analyst.",
        ),
        llm=llm,
        config=AgentConfig(execution_mode=ExecutionMode.DIRECT),
    )
    await agent.initialize()
    result = await agent.execute(
        Task(id="q1", objective="What is 17% of 4,830?"),
    )
    print(result.output)


asyncio.run(main())
```

`BaseOpenAICompatible` is an alias for `OpenAICompatibleLLM`.

### Environment variables

| Variable | Purpose |
|----------|---------|
| **`OPENAI_COMPATIBLE_BASE_URL`** | Server root. `/v1` is appended if missing. Azure / Foundry hosts are rewritten to `/openai/v1`. |
| **`OPENAI_COMPATIBLE_MODEL`** | Served model / deployment name. |
| **`OPENAI_COMPATIBLE_API_KEY`** | Optional. Omit for an unauthenticated server. |

Pass Azure values as constructor arguments: `base_url=`, `model=`, and `api_key=`. This package does **not** read `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_KEY`, or `AZURE_OPENAI_DEPLOYMENT`. You may keep those names in your own `.env` and pass them in.

Pass `context_window` if you know it. Without it the provider probes `/v1/models` for `max_model_len`, then falls back to **8192** with a warning. Over-reporting the window is the dangerous direction: compaction never fires and the server rejects the request.

## One instance, one model

An `OpenAICompatibleLLM` describes **exactly one model on exactly one endpoint**. Passing a different `model=` to `call()` raises.

NucleusIQ reads `BaseLLM.get_context_window()` once, with no model argument, to size the whole context budget. A per-call model switch would size that budget for the wrong window.

Serving several models from one node? Build several instances.

## Check the server before an agent run

`validate()` is explicit and never called from the constructor (a constructor must not do I/O):

```python
report = await llm.validate()
print(report.render())
```

The report checks reachability, auth, whether `model` appears in `/v1/models`, and the claimed context window. A typo becomes a list of served names instead of a mid-run `404`.

## Engine presets

Pass `engine=` so tools, JSON schema, parallel tool calls, streamed usage, and reasoning defaults match the server. Override any flag if your build differs.

| Engine | Tools | JSON schema | Notes |
|--------|-------|-------------|-------|
| `vllm` | yes | yes | Do not send `response_format` together with `tools` + `tool_choice="auto"` — vLLM then returns JSON and **no** tool calls. This package routes that case through the policy layer. |
| `sglang` | yes | yes | Tool calling needs `--tool-call-parser`. |
| `tgi` | yes | **no** (varies by version) | Verify before relying on schema enforcement. |
| `llamacpp` | yes | no | Grammar / tool-parser depend on the build. |
| `lmstudio` | yes | yes | Desktop; unauthenticated by default. |
| `ollama` | yes | **no** | The `/v1` shim accepts `json_schema` and ignores it. Schema is prompt-injected. For Ollama's **native** `format`, use [`nucleusiq-ollama`](ollama-provider.md). |
| `nim` | yes | yes | NVIDIA NIM. Bearer `NVIDIA_API_KEY` when hosted. |
| `azure` | yes | yes | v1 URL only. Azure / Foundry hosts auto-select this preset. `model=` is the **deployment name**. |
| `litellm` | yes | yes | Follows the routed backend. |
| `openrouter` / `together` / `fireworks` / `deepinfra` / `databricks` | yes | yes | Cloud shims; capabilities vary per model. |
| `generic` | conservative | no | Default when you do not know the engine. |

```python
llm = OpenAICompatibleLLM(
    base_url="http://127.0.0.1:11434/v1",
    model="llama3.2",
    engine="ollama",
    supports_json_schema=False,   # already the ollama preset
)
```

## Auth (bring your own key)

| Strategy | Sends | Use for |
|----------|-------|---------|
| `NoAuth()` *(default)* | nothing | local vLLM / SGLang / llama.cpp / LM Studio without `--api-key` |
| `BearerAuth(v)` or `api_key=v` | `Authorization: Bearer v` | vLLM `--api-key`, most clouds |
| `HeaderAuth(name, v)` | `name: v` | Azure `api-key`, gateways `X-API-Key` |

`api_key=` and `auth=` together are rejected as ambiguous.

Credentials may be a literal, an env-var name, or a **callable**. A callable is resolved **once per request** and shared between headers and the SDK key, so a token-minting hook is not billed twice.

```python
import os

from nucleusiq_openai_compatible import HeaderAuth, OpenAICompatibleLLM

llm = OpenAICompatibleLLM(
    base_url="https://my-resource.openai.azure.com/openai/v1",
    model="my-deployment",
    engine="azure",
    auth=HeaderAuth("api-key", os.environ["AZURE_OPENAI_API_KEY"]),
)
```

Secrets never appear in `repr()`, logs, or mapped exception messages.

mTLS, SigV4, or a corporate proxy: pass a configured `httpx.AsyncClient` as `http_client=`.

## Azure OpenAI and Foundry

Azure OpenAI and Microsoft Foundry use the same Chat Completions path as the OpenAI SDK. Foundry accepts the Azure API key as a Bearer token, so `api_key=` is enough. `HeaderAuth("api-key", ...)` still works for gateways that want the classic Azure header.

This is a **lightweight engine path**, not native Foundry. Chat Completions, local tools, streaming, and structured output work. Hosted Foundry / Azure `web_search` is a Responses API tool and is **not** called here.

### API key (base install)

```python
import os

from nucleusiq_openai_compatible import OpenAICompatibleLLM

llm = OpenAICompatibleLLM(
    base_url=os.environ["AZURE_OPENAI_ENDPOINT"],  # .../openai/v1
    model=os.environ["AZURE_OPENAI_DEPLOYMENT"],   # deployment name
    api_key=os.environ["AZURE_OPENAI_API_KEY"],
    engine="azure",
    context_window=131_072,
    is_reasoning_model=True,  # set for reasoning deployments such as gpt-oss-120b
)
```

Foundry `/models` often omits `max_model_len`. Pass `context_window=` yourself. For `gpt-oss-120b`, `131072` matched the live deployment.

This path does **not** need `[azure]` and does **not** raise `ImportError`.

### Optional extra: when `ImportError` happens

| What you want | Install | Calls `entra_token_provider()` | `ImportError` |
|---------------|---------|--------------------------------|---------------|
| No Azure packages | base package | no | no |
| Azure with API key | base package | no | no |
| Azure with Entra ID | `[azure]` extra | yes | only if the extra is missing |

Calling the helper without the extra is the only case that raises:

```python
from nucleusiq_openai_compatible import entra_token_provider

entra_token_provider()
```

```text
ImportError: Microsoft Entra ID auth needs the azure extra. Install
nucleusiq-openai-compatible[azure] (azure-identity) ...
```

### Microsoft Entra ID

`entra_token_provider()` builds the token callable the OpenAI SDK already accepts as `api_key=`. On every request, NucleusIQ asks that callable for a fresh Microsoft Entra access token and sends it as `Authorization: Bearer ...`. The helper imports `azure.identity` only when it is called.

Use this path when you do not want to put an Azure API key in the app.

#### What you must configure

Do these steps in order. Skipping the role assignment is the usual cause of `401` / `403`.

1. **Create the Azure resource and deploy a model.** Use an Azure OpenAI or Microsoft Foundry resource with a custom subdomain. Deploy the model you will call. `model=` is the **deployment name**, which can differ from the base model name.

2. **Copy the endpoint.** Use the OpenAI v1 URL:
   `https://YOUR-RESOURCE.openai.azure.com/openai/v1`
   or
   `https://YOUR-RESOURCE.services.ai.azure.com/openai/v1`.
   A bare portal host is rewritten to `/openai/v1`.

3. **Install the optional extra.**

    ```bash
    pip install 'nucleusiq-openai-compatible[azure]'
    ```

    This installs `azure-identity`. The base package does not.

4. **Choose the identity that will call the model.**

    | Where the code runs | Identity | What you configure |
    |---------------------|----------|--------------------|
    | Local machine | Your user, after Azure CLI login | `az login` |
    | CI, server, or laptop without Azure CLI | Service principal | `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET` |
    | Azure VM / App Service / Container App | Managed identity | Enable the identity on that host |

    `entra_token_provider()` uses `DefaultAzureCredential`. That looks for environment credentials, then managed identity, then Azure CLI. A browser or Edge portal login is **not** enough. Sign in with `az login`, or set the service-principal variables.

5. **Assign a data-plane role to that same identity.** On the Azure OpenAI / Foundry resource, grant one of:
    - **Cognitive Services OpenAI User**
    - **Foundry User** (formerly Azure AI User)

    Assign the role to the identity from step 4. If you use a service principal, assign the role to the **app registration**, not only to your own user account. Role changes can take up to five minutes.

6. **Pass endpoint, deployment, and the token provider in code.**

    ```python
    import os

    from nucleusiq_openai_compatible import OpenAICompatibleLLM, entra_token_provider

    llm = OpenAICompatibleLLM(
        base_url=os.environ["AZURE_OPENAI_ENDPOINT"],
        model=os.environ["AZURE_OPENAI_DEPLOYMENT"],
        api_key=entra_token_provider(),
        engine="azure",
    )
    ```

    `api_key=` accepts this callable. NucleusIQ calls it per request. No API key is stored.

#### Local user login

```bash
az login
# if you belong to more than one tenant:
az login --tenant YOUR-TENANT-ID
```

Then run the Python snippet above. Your user account must have the role from step 5.

#### Service principal

Create an app registration, create a client secret, then set:

```bash
AZURE_TENANT_ID=...
AZURE_CLIENT_ID=...
AZURE_CLIENT_SECRET=...
AZURE_OPENAI_ENDPOINT=https://YOUR-RESOURCE.services.ai.azure.com/openai/v1
AZURE_OPENAI_DEPLOYMENT=your-deployment-name
```

Assign **Cognitive Services OpenAI User** or **Foundry User** to that app's service principal on the Foundry / Azure OpenAI resource. Then use the same Python snippet. `DefaultAzureCredential` reads the three `AZURE_*` identity variables automatically.

#### Common Entra failures

| Symptom | Cause | Fix |
|---------|-------|-----|
| `ImportError` mentioning `[azure]` | extra not installed | `pip install 'nucleusiq-openai-compatible[azure]'` |
| `DefaultAzureCredential failed to retrieve a token` | no CLI login and no `AZURE_TENANT_ID` / `AZURE_CLIENT_ID` / `AZURE_CLIENT_SECRET` | `az login`, or set the service-principal variables |
| `401` / `403` / `PermissionDenied` | role missing, or assigned to the wrong identity | assign the role to the service principal or managed identity that is actually calling |
| Works in the portal, fails in Python | portal uses your browser session | Python uses `DefaultAzureCredential`, not Edge |
| `404` | wrong deployment name | pass the deployment name as `model=` |

### Web search on Azure and vLLM

This package stays on Chat Completions. Function tools work. Hosted `{"type": "web_search"}` needs the Responses API, which this package does not call. Use the local search tool instead:

```python
from nucleusiq.tools import WebSearchProvider, WebSearchTool

tools = [WebSearchTool(provider=WebSearchProvider.SERPAPI, max_results=3)]
```

`SERPAPI_API_KEY` must be set. The same tool works on vLLM and the other Chat Completions engines. See [Web search](../tools/overview.md#web-search).

## Standard mode + tools

Same `@tool` / `BaseTool` surface as every other provider:

```python
from nucleusiq.agents import Agent
from nucleusiq.agents.config import AgentConfig, ExecutionMode
from nucleusiq.agents.task import Task
from nucleusiq.prompts.zero_shot import ZeroShotPrompt
from nucleusiq.tools.decorators import tool
from nucleusiq_openai_compatible import OpenAICompatibleLLM


@tool
def add(a: int, b: int) -> str:
    """Add two integers."""
    return str(a + b)


llm = OpenAICompatibleLLM(
    base_url="http://gpu-node-1:8000/v1",
    model="gemma-4-27b-it",
    context_window=32_768,
    engine="vllm",
)

agent = Agent(
    name="compat-tools",
    prompt=ZeroShotPrompt().configure(
        system="Use tools when arithmetic is needed.",
    ),
    llm=llm,
    tools=[add],
    config=AgentConfig(execution_mode=ExecutionMode.STANDARD),
)
```

## Structured output

Core still hands the schema to the adapter (`OutputMode.AUTO` → NATIVE). **This** adapter decides whether the server can enforce it.

- Engines with `supports_json_schema=True` send `response_format`.
- Engines that cannot (Ollama `/v1`, `generic`) use `json_object` plus a prompt-injected schema (`PromptPolicy`).
- Combined `tools` + `response_format` on vLLM is rewritten so tool calls are not suppressed.

```python
from pydantic import BaseModel

from nucleusiq_openai_compatible import OpenAICompatibleLLM


class MovieReview(BaseModel):
    title: str
    rating: float
    summary: str


llm = OpenAICompatibleLLM(
    base_url="http://gpu-node-1:8000/v1",
    model="gemma-4-27b-it",
    engine="vllm",
    context_window=32_768,
)

review = await llm.call(
    messages=[{"role": "user", "content": "Review Inception"}],
    response_format=MovieReview,
)
print(review.title, review.rating)
```

Policies: `DropPolicy`, `ErrorPolicy`, `PromptPolicy`.

## Which package should I use?

| Situation | Package |
|-----------|---------|
| OpenAI cloud (Responses API, hosted tools, tiktoken) | [`nucleusiq-openai`](openai-provider.md) |
| Groq official SDK | [`nucleusiq-groq`](groq-provider.md) |
| Ollama **native** API (`/api/chat`, `format`, vision) | [`nucleusiq-ollama`](ollama-provider.md) |
| Your vLLM / SGLang / TGI / llama.cpp / LM Studio | **this package** |
| OpenAI-compatible cloud with no first-party adapter | **this package** |
| Azure OpenAI / Foundry **v1** Chat Completions | **this package** |

## Not in 0.2.0

`/v1/embeddings`, vision content parts, and engine auto-detection from `/v1/models` are still planned. Hosted Azure / Foundry Responses API tools, including `web_search`, are also out of this package. A later native Azure / Foundry provider can own that path.

## See also

- [OpenAI-compatible quickstart](../examples/openai-compatible-quickstart.md)
- [OpenAI cloud provider](openai-provider.md)
- [Ollama native provider](ollama-provider.md)
- Monorepo examples: [`src/providers/inference/openai_compatible/examples`](https://github.com/nucleusbox/NucleusIQ/tree/main/src/providers/inference/openai_compatible/examples)
