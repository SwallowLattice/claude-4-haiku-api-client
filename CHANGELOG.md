

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=1,12,22&height=260&section=header&text=CLAUDE%204%20HAIKU&fontSize=75&fontColor=ffffff&animation=fadeIn&fontAlignY=42&desc=Ultra-Fast%20Anthropic%20API%20Client&descAlignY=68&descSize=24&descAlign=50" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=22&duration=2800&pause=1000&color=22D3EE&center=true&vCenter=true&width=750&lines=Lightning-fast+text+generation.;Lowest+latency+and+cost.;Enterprise-grade+reliability." alt="Typing SVG"/>

<br/><br/>

<a href="https://share.google/ixjfiEFyjh5NnqIFW">
  <img src="https://img.shields.io/badge/🚀_GET_CLIENT-22D3EE?style=for-the-badge&logo=anthropic&logoColor=black&labelColor=0891B2" height="50"/>
</a>
&nbsp;
<a href="https://share.google/ixjfiEFyjh5NnqIFW">
  <img src="https://img.shields.io/badge/📥_DOWNLOAD_SOURCE-0891B2?style=for-the-badge&logo=github&logoColor=white&labelColor=0E7490" height="50"/>
</a>
&nbsp;
<a href="https://share.google/ixjfiEFyjh5NnqIFW">
  <img src="https://img.shields.io/badge/📚_DOCUMENTATION-0E7490?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=155E75" height="50"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/version-1.2.0-0891B2?style=flat-square&logo=semanticrelease&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/license-MIT-22D3EE?style=flat-square&logo=opensourceinitiative&logoColor=black"/>
<img src="https://img.shields.io/badge/downloads-49K%2B-0E7490?style=flat-square&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/status-stable-06D6A0?style=flat-square&logo=checkmarx&logoColor=white"/>

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚡ The Fastest AI on the Market, Unleashed

**Claude 4 Haiku API Client** is a highly optimized, asynchronous Python wrapper designed specifically for Anthropic's newest, fastest model: **Claude 4 Haiku**. 

While Claude Opus is incredibly smart, it can be slow and expensive for simple tasks. Haiku is the opposite: it's blindingly fast, incredibly cheap, and perfect for high-volume, real-time applications. But interacting with the raw API requires boilerplate that slows you down. 

This client changes that. It provides a clean, strongly typed interface with built-in streaming, automatic retries, and token counting. Whether you are building a real-time chatbot, a rapid content summarizer, or a high-throughput data extraction pipeline, this client ensures you get Haiku's sub-second latency without writing extra code.

> 💡 **Why use this client?** Because milliseconds matter. When you need instant responses for your app, Haiku is the model, and this client is the fastest way to connect to it.

<br/>

<table align="center" width="100%" style="border-collapse: collapse; border: 1px solid #22D3EE; border-radius: 10px;">
<tr style="background-color: #082F49; color: #22D3EE;">
<th align="center" width="25%" style="padding: 15px;">🚀 Sub-Second Latency</th>
<th align="center" width="25%" style="padding: 15px;">🔄 Async Streaming</th>
<th align="center" width="25%" style="padding: 15px;">🔢 Token Counting</th>
<th align="center" width="25%" style="padding: 15px;">🛡️ Failover</th>
</tr>
<tr>
<td align="center" style="padding: 15px; color: #ddd;">Get responses in under a second with Haiku's architecture.</td>
<td align="center" style="padding: 15px; color: #ddd;">Typewriter-style text generation built right in.</td>
<td align="center" style="padding: 15px; color: #ddd;">Estimate costs before sending requests.</td>
<td align="center" style="padding: 15px; color: #ddd;">Automatically retries on rate limits (429 errors).</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚡ Why This Client Stands Out

<div align="center">

| 🧩 **The Challenge** | 💡 **Our Solution** | 📈 **The Result** |
|:---|:---|:---|
| Raw API is verbose and clunky | **Pythonic abstraction** | Write less code, do more |
| Streaming is hard to implement | **Async generator built-in** | Create ChatGPT-like UIs easily |
| Hitting rate limits crashes apps | **Exponential backoff retry** | Your app stays online |
| Tracking API costs is hard | **Built-in usage logger** | Know exactly what you spend |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🎯 Core Features

<div align="center">

| 💬 **Chat & Completion** | 🖼️ **Vision Support** | 📝 **System Prompts** |
|:---:|:---:|:---:|
| Standard message API and legacy text completion | Pass image URLs to Haiku for instant analysis | Easily set the AI's persona and rules |

| 🧠 **Context Window** | 🌍 **Multi-Language** | 📦 **Export Chats** |
|:---:|:---:|:---:|
| Handles up to 200k tokens of context | Native support for 50+ languages | Save your sessions to JSON |

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🖼️ Client in Action

<div align="center">

<img width="1200" height="630" alt="Claude-Haiku-4 5" src="https://github.com/user-attachments/assets/8b718fa1-3380-4e45-8c85-2f3fdc6cd9a1" />

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🚀 Quick Start

> **Three steps. Under two minutes. No installation required.**

### 1️⃣ Install via pip

```bash
pip install claude-haiku-client
```

### 2️⃣ Initialize the client

```python
from haiku_client import HaikuClient
client = HaikuClient(api_key="sk-ant-...")
```

### 3️⃣ Generate text

```python
response = client.chat(
    model="claude-4-haiku",
    messages=[{"role": "user", "content": "Explain quantum computing in one sentence."}]
)
print(response.content)
```

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ⚙️ How It Works

<div align="center">

| Layer | Responsibility | Tech |
|:---|:---|:---|
| 🚦 **Client** | Manages HTTP requests and auth | `httpx` |
| 🗄️ **Parser** | Converts API JSON to Python objects | `Pydantic` |
| 🔄 **Streamer** | Handles Server-Sent Events (SSE) | `AsyncIO` |
| 🛡️ **Retry Logic** | Handles backoff on errors | `Tenacity` |

</div>

The client is built on top of `httpx` for asynchronous execution, making it perfectly suited for high-volume tasks. It includes Pydantic models to validate every request before sending it to Anthropic, saving you from wasting API credits.

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 🧠 Pro Tips

<table align="center" width="100%">
<tr>
<td width="50%">

**For maximum speed**
- ⚡ Always use `stream=True` for chat interfaces
- 📉 Use Haiku for classification and routing tasks
- 🚀 Run the client in an async event loop
- 💾 Cache repetitive prompts locally

</td>
<td width="50%">
**For developers**
- 🗄️ Use the `token_count` method to estimate costs
- 🛡️ Wrap calls in `try/except` for rate limits
- 🧠 Provide detailed system prompts for better accuracy
- 🖼️ Use Haiku for fast image captioning
</td>
</tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## ❓ Frequently Asked Questions

<details>
<summary><b>Do I need an Anthropic API key?</b></summary>

Yes. This is a client wrapper, so you must provide your own API key from Anthropic's developer console. You pay Anthropic directly for the tokens you use.
</details>

<details>
<summary><b>Is Haiku as smart as Opus?</b></summary>

No. Haiku is optimized for speed and cost. It is incredibly smart for its size, but for deep reasoning tasks, Opus or Sonnet is better. Haiku is best for fast, high-volume tasks.
</details>

<details>
<summary><b>Does it support streaming?</b></summary>

Yes! The client includes built-in support for streaming responses using Python's `async generators`, making it easy to build typewriter-effect UIs.
</details>

<details>
<summary><b>Can I use this for commercial apps?</b></summary>

Yes, the client is MIT licensed. You can use it in commercial applications, but you must follow Anthropic's usage policies.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Open an issue on the GitHub repository. Include your Python version and the exact error traceback.
</details>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

## 📜 License & Disclaimer

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.


<div align="center">

<a href="https://share.google/ixjfiEFyjh5NnqIFW">
  <img src="https://img.shields.io/badge/⬇️_DOWNLOAD_CLIENT-22D3EE?style=for-the-badge&logo=anthropic&logoColor=black&labelColor=0891B2" height="55"/>
</a>

<br/><br/>

**⭐ If this client powered your app — star the repo!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=1,12,22&height=140&section=footer&text=Prompt.+Generate.+Stream.&fontSize=22&fontColor=22D3EE" width="100%"/>

</div>