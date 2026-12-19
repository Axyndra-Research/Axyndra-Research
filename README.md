<p align="center">
  <a href="https://axyndra-research.org/"><img src="https://raw.githubusercontent.com/Axyndra-Research/Axyndra-Research/main/logo-banner.png" width="192" alt="Axyndra Research | Intelligence without brute force." /></a>
</p>

<p align="center">
  <a href="https://axyndra-research.org/">Lab</a> ·
  <a href="https://github.com/Axyndra-Research/axyndra-ttt">Q-Intelligence</a> ·
  <a href="https://axyndra-research.org/q-genesis/">Q-Genesis</a> ·
  <a href="https://github.com/Axyndra-Research/axyndra-papers">Preprints</a>
</p>

# Axyndra Research

**Can a smaller model learn more from the same amount of computation?**

We’re an independent lab studying efficient machine learning and computational physics. We look for structure that lets a computer do less work, then test where that advantage disappears.

## Q-Intelligence

Our current focus is **Geometric Learning Theory**. We’re testing whether patterns inside a model can predict what it will learn, which updates it will retain, and when more training is worth the cost. Our longer-term goal is to train smaller models that solve harder problems with less computation.

Two experiments in [axyndra-ttt](https://github.com/Axyndra-Research/axyndra-ttt) give us a starting point.

- **When does compression save time?** On one DGX Spark with 131,072 synthetic input tokens, Qwen4 decoded at 22.94 tokens/s with CD-KV versus 13.28 with BF16. CD-KV took 76.3 seconds longer to process the prompt. Each rate is the median of three runs with 512 timed decode steps per run. [Inspect the timing runs](https://github.com/Axyndra-Research/axyndra-ttt/blob/main/results/T2B-A10-EXTREME-128K-256K-35B.json).
- **Which puzzles deserve extra training?** On 99 ARC-AGI-1 development puzzles, selective training solved 21 versus 15 for uniform training with hybrid ranking. The two approaches used 294 and 297 training steps respectively. With majority voting, the scores were 18 and 17. [Compare the scoring rules](https://github.com/Axyndra-Research/axyndra-ttt#selective-adaptation).

Both are lab results. Whether the same geometry helps a smaller model learn more efficiently remains an open question.

## Q-Genesis

We study when the structure of an optimization problem can help a classical solver find a better solution.

| If you want to… | Start here |
| --- | --- |
| Fit useful passages into a fixed prompt budget | [Try a three-passage example on CPU](https://github.com/Axyndra-Research/axyndra-opt#try-it-on-a-cpu) |
| Test a GPU solver on a spin system | [Run one graph with RG-Ising](https://github.com/Axyndra-Research/axyndra-rg-ising#start-with-one-graph) |
| Read the methods or check a published figure | [Browse three preprints and their sources](https://github.com/Axyndra-Research/axyndra-papers) |

Our QOBLIB submissions cover 395 problem instances. Inspect the upstream reviews for [network design](https://github.com/ZIB-AOPT/QOBLIB/pull/109), [portfolio selection](https://github.com/ZIB-AOPT/QOBLIB/pull/110) and [Steiner tree packing](https://github.com/ZIB-AOPT/QOBLIB/pull/111).

## Replicate a result

One question we’d like another lab to test is whether the faster decoder finishes a full request sooner on its hardware. Test both caches at a short and a long output length on the same prompt. Start with the [replication notes and current limits](https://github.com/Axyndra-Research/axyndra-ttt#replicate-a-result). Report time to first token, total time and answer quality.

Share a result or a counterexample in the relevant repository’s Issues tab. Include the commit, hardware, command and baseline so we can compare runs. Leave private prompts and credentials out of public logs.

[Contact Chris](mailto:chris@axyndra-research.org) · [Follow Axyndra on X](https://x.com/axyndraresearch)
