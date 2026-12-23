<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="comfyui-deterministic-toolkit" width="480">
  </picture>
</p>

# Make ComfyUI renders easier to repeat.

These nodes switch PyTorch to its repeatable settings, and give each result a checksum so you can prove two runs match.

<br>

<a href="#01-install"><img src="assets/readme/install-the-nodes.svg" alt="Install the nodes" height="64"></a>

<sub>v4.1.0 · Beta · Needs ComfyUI, Python 3.10 or newer and PyTorch 2.1 or newer.</sub>

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Add the nodes to ComfyUI |
| **[02 Use it](#02-use-it)** | Repeat a render and check it |
| **[03 Limits](#03-limits)** | Know what it can and can't promise |
| **[04 When you get stuck](#04-when-you-get-stuck)** | Fix something that isn't working |
| **[05 Reference](#05-reference)** | Look up nodes, research and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

**1. Copy the nodes into ComfyUI**

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/JosephOIbrahim/comfyui-deterministic-toolkit.git
```

**2. Restart ComfyUI**

Look for **Deterministic** in the node menu. ComfyUI already has the libraries it needs.

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 Use it

**1. Swap your KSampler** for **Deterministic Sampler (v4)**. It adds one input, `determinism_level`. **Don't use it for inpainting,** because it ignores the mask.

**2. Connect `checksum`** to a node that shows text, then run it and note the value.

**3. Run it again** with the same seed. **If the checksums match, the sampled results are identical.** The check happens before the VAE, so use the same VAE too.

<br>

```mermaid
flowchart TD
    accTitle: How a repeatable render works
    accDescr: You set a seed. The sampler sets PyTorch to repeatable settings, samples one image at a time, and returns a checksum. You compare two runs.
    A["You set<br/>a seed"] --> B["Repeatable<br/>settings on"]
    B --> C["One image<br/>at a time"]
    C --> D["Checksum<br/>made"]
    D --> E["You compare<br/>two runs"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is the toolkit. Gray is you.</sub>

<br>

| Node | Use it to |
|:---|:---|
| **Deterministic Sampler** | Sample one image at a time and get a checksum |
| **Universal Determinism** | Turn on the settings, but keep your own sampler |
| **Deterministic Mode Switch** | Turn on the settings without wiring in a model |
| **Hybrid Architecture Profiler** | See what kinds of layers a model has |

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Limits

| Limit | What it means for you |
|:---|:---|
| **Some GPU operations can still vary** | PyTorch warns about them and carries on. Trust the checksum |
| **All levels use the same settings** | In v4.1.0, `speed`, `balanced` and `strict` set PyTorch the same way |
| **The settings stay on** | They affect all of ComfyUI until you restart it |
| **Your model isn't rebuilt** | The custom operators in this repo aren't swapped into image models |
| **Nemotron support is partial** | Only Mamba-2 layers are replaced. The other parts are placeholders |

<br>

**Expect slower renders.** Repeatable settings and one image at a time both cost speed.

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 When you get stuck

| What you see | Try this first |
|:---|:---|
| **Checksums don't match** | Use the same seed, settings and GPU, then check the console for PyTorch warnings |
| **Renders got slower** | Restart ComfyUI to clear the settings |
| **No nodes in the menu** | Look for `Deterministic Toolkit` in the ComfyUI console |

**[Report a problem](https://github.com/JosephOIbrahim/comfyui-deterministic-toolkit/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Every node input, example workflows and the Python API |
| **[The research behind it](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)** | Why the same seed can give different results, by Thinking Machines |

<br>

### License

**[Apache 2.0](LICENSE).**

### Credits

Made by Joseph Ibrahim. It draws on Thinking Machines' work on batch invariance and NVIDIA's Nemotron 3 design.
