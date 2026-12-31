<h1 align="center">
  Hi, I'm Bindu Bhargava Reddy Chintam
  <img src="assets/emoji/waving_hand.png" width="40" alt="">
</h1>

<p align="center">
  <b>ML systems engineer</b> · GPU performance · LLM inference · AI agents whose work can be checked
  <br>
  Research Scientist at the Research Foundation for SUNY · San Francisco Bay Area
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/bindu-bhargava-reddy-chintam/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://bhargavchintam.github.io/Portfolio/"><img src="https://img.shields.io/badge/Portfolio-24292F?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://scholar.google.com/citations?user=ecHv7DkAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
  <a href="mailto:bindubhargavareddy@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I make large models train and serve faster, and I build AI agents whose work can be checked.

- 🔬 **Now:** Research Scientist at the Research Foundation for SUNY. I profile and tune LLM fine-tuning on NVIDIA B200 (Nsight, Triton and CUDA kernels, FSDP, QLoRA) and build deep-learning models for genomics.
- 🏗️ **Before:** ML engineer at A5G Networks (5G traffic forecasting, Databricks and Delta Lake pipelines) and at Cloudphysician (real-time ICU alerting on Kafka, PySpark and AWS); data engineer at InxiteOut.
- 🧪 **On weekends:** hackathon builds on agent security, computer use, video agents, rare-disease diagnosis and cryo-EM.
- 📄 7 peer-reviewed papers and 3 patents, listed on [Google Scholar](https://scholar.google.com/citations?user=ecHv7DkAAAAJ&hl=en).

<h2><img src="assets/emoji/rocket.png" width="30" alt=""> Featured projects</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/bhargavchintam/aureproof"><img src="assets/projects/aureproof.svg" width="100%" alt="Aureproof: a task health record, a signed evidence bundle and a pre-registered pass, fail or inconclusive gate"></a>
      <h3><img src="assets/emoji/face_with_monocle.png" width="26" alt=""> <a href="https://github.com/bhargavchintam/aureproof">aureproof</a></h3>
      An open-source integrity layer for AI-agent evaluations. It checks that the grader works before a task counts, signs an evidence bundle anyone can re-score offline, and gates regressions with a pre-registered pass / fail / inconclusive rule.
      <br><br>
      <sub><b>Python · Inspect AI · in-toto · Sigstore</b> · Apache-2.0 · pre-alpha, contributors welcome</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/bhargavchintam/tripwire"><img src="assets/projects/tripwire.gif" width="100%" alt="Tripwire demo: a risky send is held before it runs, the exposed agent is traced and held, and a human approves the proven cure"></a>
      <h3><img src="assets/emoji/guard.png" width="26" alt=""> <a href="https://github.com/bhargavchintam/tripwire">tripwire</a></h3>
      A security checkpoint in front of every AI-agent tool call. It holds risky actions before they run, trips on decoy secrets, traces a poisoned input across the fleet, and proposes guardrails proven by replay before a human approves them.
      <br><br>
      <sub><b>FastAPI · React · ClickHouse · MCP · Semgrep</b> · built with Sripadha at the SF Tech Week Cyberdefense Hackathon</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/bhargavchintam/computer-use-capabilities"><img src="assets/projects/computer-use-capabilities.gif" width="100%" alt="A compiled capability replays in a mock legacy bank UI with no model in the loop"></a>
      <h3><img src="assets/emoji/mechanical_arm.png" width="26" alt=""> <a href="https://github.com/bhargavchintam/computer-use-capabilities">computer-use-capabilities</a></h3>
      An LLM works out a task in a hostile legacy bank UI once. The run compiles into a typed, versioned capability that replays with no model in the loop, never commits twice, and hands the live session to a person when it must.
      <br><br>
      <sub><b>Python · Playwright · Anthropic SDK · Pydantic</b> · 139 tests · 15 replay scenarios, each run twice with identical results</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/bhargavchintam/llm-inference"><img src="assets/projects/llm-inference.gif" width="100%" alt="All 28 llm-inference self-checks passing"></a>
      <h3><img src="assets/emoji/brain.png" width="26" alt=""> <a href="https://github.com/bhargavchintam/llm-inference">llm-inference</a></h3>
      The LLM inference stack written out in NumPy: KV cache, paged attention, continuous batching, speculative decoding and quantization. Every piece checks itself against a reference, and CI runs all 29 checks.
      <br><br>
      <sub><b>Python · NumPy</b> · MIT · contributors welcome</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/bhargavchintam/gpu-kernels"><img src="assets/projects/gpu-kernels.gif" width="100%" alt="The tiled GEMM CUDA kernel, then all 15 NumPy reference checks passing"></a>
      <h3><img src="assets/emoji/high_voltage.png" width="26" alt=""> <a href="https://github.com/bhargavchintam/gpu-kernels">gpu-kernels</a></h3>
      CUDA and Triton kernels for deep-learning primitives (tiled GEMM, warp-shuffle reductions, fused softmax, layernorm, flash attention), each checked against a NumPy reference, with notes on coalescing, tiling and the roofline.
      <br><br>
      <sub><b>CUDA · Triton · NumPy</b></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/bhargavchintam/VizAgent"><img src="https://raw.githubusercontent.com/bhargavchintam/VizAgent/main/demo/preview.gif" width="100%" alt="ViZ Agent finds pedestrian and vehicle conflicts in street video"></a>
      <h3><img src="assets/emoji/eyes.png" width="26" alt=""> <a href="https://github.com/bhargavchintam/VizAgent">VizAgent</a></h3>
      A video agent that sweeps street-camera and dashcam footage for pedestrian–vehicle conflicts, double-checks every clip, ranks the hotspots and drafts the work order a city traffic engineer could act on.
      <br><br>
      <sub><b>NVIDIA Cosmos · YOLO11 · VAST · FastAPI</b> · built with Sripadha V and Jacob Shrader at the VAST Builders Challenge</sub>
    </td>
  </tr>
</table>

<h2><img src="assets/emoji/party_popper.png" width="30" alt=""> Hackathon and team builds</h2>

<table>
  <tr>
    <td width="60" align="center"><img src="assets/emoji/speaking_head.png" width="40" alt=""></td>
    <td>
      <a href="https://github.com/garwalsh/zuzu"><b>Zuzu</b></a>: call a number, answer plain questions in your own language, and six agents on BAND fill in a USCIS form, with every value taken from a deterministic tool. Built with Gar Walsh.
      <br><sub>🏆 Best Use of BAND and Best Use of ElevenLabs, Prompt Driven Hackathon 2026</sub>
    </td>
  </tr>
  <tr>
    <td width="60" align="center"><img src="assets/emoji/microbe.png" width="40" alt=""></td>
    <td>
      <a href="https://github.com/linbbcooperi/CryoClear"><b>CryoClear</b></a>: a real-time cryo-EM junk-triage copilot. It picks particles, flags junk as micrographs stream in, and learns from a scientist's corrections. I built the picking engine, the junk classifier and the active-learning UI.
      <br><sub>QBI Hackathon 2026, UCSF · open source (MIT)</sub>
    </td>
  </tr>
  <tr>
    <td width="60" align="center"><img src="assets/emoji/anatomical_heart.png" width="40" alt=""></td>
    <td>
      <a href="https://github.com/dschlesinger/hackrare2026"><b>Diageno</b></a>: a rare-disease diagnostic recommendation prototype. From phenotype and genetic data it ranks a differential diagnosis, shows the evidence and uncertainty, and suggests the most useful next question.
      <br><sub>Harvard Rare Disease Hackathon 2026 · team of four</sub>
    </td>
  </tr>
</table>

<h2><img src="assets/emoji/handshake.png" width="30" alt=""> Open source</h2>

<a href="https://github.com/Dao-AILab/flash-attention/pull/3102"><img src="assets/icons/merge.svg" width="16" height="16" alt="Dao-AILab/flash-attention#3102"></a> [Dao-AILab/flash-attention#3102](https://github.com/Dao-AILab/flash-attention/pull/3102): `mha_fwd_kvcache` now checks the length of `cache_batch_idx`, so a short index raises an error instead of reading past its end (fixes #3097). Merged, along with the same check for FA3 in [#3153](https://github.com/Dao-AILab/flash-attention/pull/3153).

<a href="https://github.com/smg-project/smg/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="smg-project/smg"></a> [smg-project/smg](https://github.com/smg-project/smg/pulls?q=is%3Apr+author%3Abhargavchintam): two PRs merged and one in review. Merged: Harmony chat prompts now put a leading system message in the developer message and leave out an empty one, as vLLM does ([#5353](https://github.com/smg-project/smg/pull/5353), for #2830), and a tokenizer test that I found failing on every macOS run, because macOS links `/var` to `/private/var`, now passes there ([#9267](https://github.com/smg-project/smg/pull/9267), fixes #9266). In review: `least_load` counts its own picks on workers that send no load report ([#5354](https://github.com/smg-project/smg/pull/5354), fixes #4602).

<a href="https://github.com/Slicer/Slicer/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="Slicer/Slicer"></a> [Slicer/Slicer](https://github.com/Slicer/Slicer/pulls?q=is%3Apr+author%3Abhargavchintam): five PRs merged and two in review. Merged: one removes redundant variables in the GrowCut and Terminologies logic ([#9513](https://github.com/Slicer/Slicer/pull/9513), fixes #9462 and #9463), one adds a test for the slice view N-layer API ([#9515](https://github.com/Slicer/Slicer/pull/9515), closes #8294), one makes `GetClosestPointPositionAlongCurveWorld` return the right index ([#9577](https://github.com/Slicer/Slicer/pull/9577), fixes #9558), one makes the segments table scroll to a new segment and to the next or previous one ([#9580](https://github.com/Slicer/Slicer/pull/9580), closes #9562), and one keeps the segment table's buttons working after segments are reordered ([#9579](https://github.com/Slicer/Slicer/pull/9579), fixes #9540). In review: the DCMTK libraries in the Linux package no longer carry a build-tree RUNPATH ([#9578](https://github.com/Slicer/Slicer/pull/9578), fixes #9351), and `VTKObservationMixin` no longer keeps the objects it observes alive ([#9581](https://github.com/Slicer/Slicer/pull/9581), closes #6679).

<img src="assets/icons/merge.svg" width="16" height="16" alt="LegalQuants/lq-ai#783"> LegalQuants/lq-ai #783: constrains the Teams install-only `id_token` flow (D-03). Merged.

<a href="https://github.com/linkedin/Liger-Kernel/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="linkedin/Liger-Kernel"></a> [linkedin/Liger-Kernel](https://github.com/linkedin/Liger-Kernel/pulls?q=is%3Apr+author%3Abhargavchintam): kernel fixes checked against PyTorch references. Merged: the DyT forward launch above 65535 rows ([#1607](https://github.com/linkedin/Liger-Kernel/pull/1607)) and the column stride in the fused KL and JSD gradients ([#1613](https://github.com/linkedin/Liger-Kernel/pull/1613)), both from a B200 sweep. In review: GroupNorm backward kept in fp32 so fp16 gradients stop turning into NaN ([#1608](https://github.com/linkedin/Liger-Kernel/pull/1608)), and label smoothing in vocab-parallel cross entropy, which returned inf when a logit was far below the row max ([#1619](https://github.com/linkedin/Liger-Kernel/pull/1619)).

<a href="https://github.com/llm-d/llm-d-inference-sim/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="llm-d/llm-d-inference-sim"></a> [llm-d/llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim/pulls?q=is%3Apr+author%3Abhargavchintam): seven PRs merged and one in review. Four of the merged fixes come from a parity check of the simulator against real vLLM: the time-per-output-token metric no longer skips single-token outputs ([#891](https://github.com/llm-d/llm-d-inference-sim/pull/891)), `request_params_max_tokens` no longer skips requests without max_tokens and records the value each request ran with ([#894](https://github.com/llm-d/llm-d-inference-sim/pull/894)), a 400 from the render service now reaches the client as a 400 instead of a 500 ([#898](https://github.com/llm-d/llm-d-inference-sim/pull/898)), and `vllm:request_queue_time_seconds` is now observed for every finished request, as in vLLM, so its count matches the end-to-end latency count ([#975](https://github.com/llm-d/llm-d-inference-sim/pull/975), fixes #895). A fifth fix stops the vLLM metrics adapter's unit tests from starting the adapter twice, which made them race on its request counters ([#934](https://github.com/llm-d/llm-d-inference-sim/pull/934)). A sixth stops a bound KV event publisher from dialing itself when a connection closes, which could lock out new subscribers or stop every event until a restart; with subscribers constantly joining and leaving, it got stuck within a second in 3 of 3 runs before the fix and in none of 3 after ([#1175](https://github.com/llm-d/llm-d-inference-sim/pull/1175), fixes #1173). A seventh answers a request the server cannot read with a 400, 413 or 431 and an error body instead of an empty 200 ([#1174](https://github.com/llm-d/llm-d-inference-sim/pull/1174), fixes #1172). In review: request headers can now be up to 16 KB instead of 4 KB, so llm-d-router's filtered metrics scrape (4,932 bytes in my test) gets its metrics instead of an error ([#1177](https://github.com/llm-d/llm-d-inference-sim/pull/1177), fixes #1176).

<a href="https://github.com/llm-d/llm-d-benchmark/pull/2149"><img src="assets/icons/merge.svg" width="16" height="16" alt="llm-d/llm-d-benchmark#2149"></a> [llm-d/llm-d-benchmark#2149](https://github.com/llm-d/llm-d-benchmark/pull/2149): adds demand p95 and an optional demand series to the sizing report (#2134). Merged.

<a href="https://github.com/llm-d/llm-d-router/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="llm-d/llm-d-router"></a> [llm-d/llm-d-router](https://github.com/llm-d/llm-d-router/pulls?q=is%3Apr+author%3Abhargavchintam): three load-balancing bugs I found in the Endpoint Picker and a missing startup warning, each fixed with a test that fails without the fix, all four merged. The datastore releases every endpoint it clears, so a pod added while its InferencePool was being deleted is no longer left out of routing until the EPP restarts; the leak showed up in 99 of 100 runs before the fix and none after ([#4746](https://github.com/llm-d/llm-d-router/pull/4746), fixes #4745). With exploration on, the latency-observation scorer no longer lets an under-observed endpoint's optimistic floor set the score range, so that endpoint's share of 10,000 requests falls from 54.6% to 5.0% at the default rate ([#4744](https://github.com/llm-d/llm-d-router/pull/4744), fixes #4743). In prefill/decode disaggregation, the no-hit-lru scorer now keeps each stage's cache verdict separate instead of letting the last stage decide for both, so when only the prefill pool has the prompt's prefix, 12 decode stages spread 3 to each of 4 decode pods rather than all landing on one ([#4748](https://github.com/llm-d/llm-d-router/pull/4748), fixes #4747). The EPP now warns at startup when a metrics source is set to poll more slowly than the staleness threshold, which used to pass silently; in a test with four idle pods polled once a second, the default filter kept only the last pod polled at 80 of 100 instants ([#4750](https://github.com/llm-d/llm-d-router/pull/4750), fixes #4749).

<a href="https://github.com/llm-d/llm-d/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="llm-d/llm-d"></a> [llm-d/llm-d](https://github.com/llm-d/llm-d/pulls?q=is%3Apr+author%3Abhargavchintam): three bugs I found in its guides and CI. Merged: the five nightly E2E validators now fail on an option they do not know, instead of passing without running a check ([#3313](https://github.com/llm-d/llm-d/pull/3313), fixes #3312). In review: the two routers in the p2p-kv-cache-sharing guide now share their in-flight load. Each counted only its own requests, so each saw about half of every pod's load; on a test cluster with four simulated model servers, the pod that held the cached prompt took 23 of 44 requests with the fix, against 30 to 33 without it ([#3314](https://github.com/llm-d/llm-d/pull/3314), fixes #3311). The CI dry-run job now also builds and dry-runs the nine gateway recipes under `guides/recipes/`, which a subpath exclusion had skipped ([#3316](https://github.com/llm-d/llm-d/pull/3316), fixes #3315).

<a href="https://github.com/llm-d-incubation/py-inference-scheduler/pull/92"><img src="assets/icons/merge.svg" width="16" height="16" alt="llm-d-incubation/py-inference-scheduler#92"></a> [llm-d-incubation/py-inference-scheduler#92](https://github.com/llm-d-incubation/py-inference-scheduler/pull/92): the Mooncake connector now retries a failed KV store put, up to twice, before it reports the save done. Before, one failed put let a finished turn's KV blocks be evicted with nothing in the store (#58). Merged.

<a href="https://github.com/nf-core/modules/pull/13483"><img src="assets/icons/merge.svg" width="16" height="16" alt="nf-core/modules#13483"></a> [nf-core/modules#13483](https://github.com/nf-core/modules/pull/13483): `utils_nfcore_pipeline` keeps trailing zeros in software versions, so `samtools: 1.20` no longer turns into `1.2`. Merged.

<a href="https://github.com/Nimbleway/webrouter/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="Nimbleway/webrouter"></a> [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter/pulls?q=is%3Apr+author%3Abhargavchintam): two bugs I found in WebRouter, which connects AI agents to the web, each fixed with regression tests: search through exa-mcp and you-mcp no longer fails when a result contains U+2028, since event streams now split lines only at CR and LF ([#353](https://github.com/Nimbleway/webrouter/pull/353)), and `auto` extract keeps pages in the order asked for after it retries a failed URL ([#354](https://github.com/Nimbleway/webrouter/pull/354)). Merged.

<a href="https://github.com/ai-dynamo/dynamo/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="ai-dynamo/dynamo"></a> [ai-dynamo/dynamo](https://github.com/ai-dynamo/dynamo/pulls?q=is%3Apr+author%3Abhargavchintam): seven bugs I found in Dynamo's KV routing, router admission, replay simulator, runtime and request handling, each fixed in its own PR with a test that fails without the fix. Merged: KV events now accept non-UTF-8 binary extra keys, so a prompt-embeds request no longer makes the whole vLLM KV event batch undecodable ([#18473](https://github.com/ai-dynamo/dynamo/pull/18473)), the standalone indexer now reference-counts repeated vLLM block events, so it no longer drops a block when one of two cached copies is evicted ([#18476](https://github.com/ai-dynamo/dynamo/pull/18476)), the QUIC response plane now stays open until a graceful drain ends, so a frontend SIGTERM no longer cuts off the responses still in flight ([#18477](https://github.com/ai-dynamo/dynamo/pull/18477)), and a request that asks for several choices (`n` above 1) now stops its worker once every choice has finished, instead of letting it keep generating ([#18481](https://github.com/ai-dynamo/dynamo/pull/18481)). Fixed upstream: a request with no eligible worker now gets a 503 instead of a 500; NVIDIA carried this fix from my #18479 into its own PR, [#20037](https://github.com/ai-dynamo/dynamo/pull/20037). In review: the same 503 when a worker the router chose is no longer eligible ([#18479](https://github.com/ai-dynamo/dynamo/pull/18479)), a full session-affinity table that reuses expired slots instead of answering 529 while it has room (in a 60-second simulation it had turned away 177 of 480 new sessions, and none with the fix; [#19692](https://github.com/ai-dynamo/dynamo/pull/19692), fixes #19691), and a replay simulator that credits cached blocks as the live router does when prefill tracking is off (over 20 test runs each way, its average prefix reuse went from 0.33 to 0.60; [#21342](https://github.com/ai-dynamo/dynamo/pull/21342), fixes #21341).

<a href="https://github.com/roboflow/rf-detr/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="roboflow/rf-detr"></a> [roboflow/rf-detr](https://github.com/roboflow/rf-detr/pulls?q=is%3Apr+author%3Abhargavchintam): a bug I found and two CI fixes, all merged. Training, validation and `predict()` now read a photo upright for its EXIF orientation tag, as image viewers and labeling tools show it, so labels drawn on phone photos land on their objects ([#1739](https://github.com/roboflow/rf-detr/pull/1739), fixes #1737); before merging, the maintainer extended it to the export tools and added a warning for labels drawn on the stored frame. pre-commit.ci, a required check that had failed on `develop` since #1732 because one test file was over its 250 KB limit, passes again ([#1741](https://github.com/roboflow/rf-detr/pull/1741)): I moved the INT8 end-to-end tests into their own module, and the maintainer extended that into 8 domain modules. `CHANGELOG.md`, which had grown close to the same limit, is left out of that file-size check, so new changelog entries no longer turn pre-commit.ci red on `develop` and on every PR ([#1753](https://github.com/roboflow/rf-detr/pull/1753)).

<a href="https://github.com/roboflow/supervision/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="roboflow/supervision"></a> [roboflow/supervision](https://github.com/roboflow/supervision/pulls?q=is%3Apr+author%3Abhargavchintam): two bugs I found in the 0.32.0 release, both merged. `import supervision` no longer prints six FutureWarnings with pyDeprecate 0.12 or newer, or fails when warnings are errors ([#3043](https://github.com/roboflow/supervision/pull/3043), fixes #3042; released in 0.32.3); before merging, the maintainer dropped a small helper I had added and passed the keyword directly. The declared Pillow floor is now 10.4 instead of 9.4, the oldest release where its Pillow-scene annotation works ([#3045](https://github.com/roboflow/supervision/pull/3045), fixes #3044).

<a href="https://github.com/kubernetes-sigs/inference-perf/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="kubernetes-sigs/inference-perf"></a> [kubernetes-sigs/inference-perf](https://github.com/kubernetes-sigs/inference-perf/pulls?q=is%3Apr+author%3Abhargavchintam): OpenAI Batch API support (#1069), added in parts. Merged: a writer turns benchmark records into a batch input file, and a client uploads the file, creates the batch, polls it until it ends and downloads the results ([#1109](https://github.com/kubernetes-sigs/inference-perf/pull/1109)); `load.type: batch` runs each stage's batch jobs through that client, one stage after another, and logs how each job's lines were answered ([#1115](https://github.com/kubernetes-sigs/inference-perf/pull/1115)); and a batch run, which used to save no numbers, now also writes reports: an entry for each batch with its status, makespan and other timings, whether it met its `completion_window`, line counts, token totals and why lines failed, plus totals per stage and for the whole run ([#1192](https://github.com/kubernetes-sigs/inference-perf/pull/1192)).

<a href="https://github.com/NVIDIA/nccl/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="NVIDIA/nccl"></a> [NVIDIA/nccl](https://github.com/NVIDIA/nccl/pulls?q=is%3Apr+author%3Abhargavchintam): seven problems I found and reported, each fixed in its own PR. Merged: `ncclCommSplit` no longer crashes when a parent that shares its resources leaves `netName` unset and the child sets it; NCCL took my commit into its dev branch as [8cba301](https://github.com/NVIDIA/nccl/commit/8cba3013225195ac475bf32b23c32c9823eaf044) and closed [#2652](https://github.com/NVIDIA/nccl/pull/2652) (fixes #2651). And `ncclAvg` and PreMulSum on fp8 work on a one-rank communicator instead of returning `ncclInvalidArgument`; NCCL took that commit into its staging branch as [7607fa0](https://github.com/NVIDIA/nccl/commit/7607fa0a8923f98eafb5d06f2c76d093ce035673) ([#2662](https://github.com/NVIDIA/nccl/pull/2662), fixes #2656). In review: AllReduce with `ncclAvg` can now use NVLS, as Sum does, which makes it 25-31% faster from 256 MB on one 8-GPU H200 node and 35-48% faster from 64 MB on two such nodes over InfiniBand ([#2664](https://github.com/NVIDIA/nccl/pull/2664), fixes #2658); AllReduce on one node of 8 Hopper GPUs now uses Ring instead of NVLS up to 20 MB for float, and from 4 to 20 MB for bf16 and half, which raises the median bandwidth over the changed sizes on H200 by 15-19% on NCCL's dev branch and by about 10% on master ([#2665](https://github.com/NVIDIA/nccl/pull/2665), fixes #2659); small symmetric collectives reuse their CTA choice instead of searching for it on every call, so they take 38-56% less time per call up to 32 KiB on an 8-GPU H200 node ([#2666](https://github.com/NVIDIA/nccl/pull/2666), fixes #2660); `ncclAvg` no longer rounds its `1/nRanks` scale to the data type for half, bf16 and fp8, which biased the average by up to 0.18% in bf16 and 11% in fp8 on 3 to 7 ranks ([#2661](https://github.com/NVIDIA/nccl/pull/2661), fixes #2657); and the RAS status report lists the right processes for an outlier node ([#2668](https://github.com/NVIDIA/nccl/pull/2668), fixes #2667).

<a href="https://github.com/NVIDIA/TransformerEngine/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="NVIDIA/TransformerEngine"></a> [NVIDIA/TransformerEngine](https://github.com/NVIDIA/TransformerEngine/pulls?q=is%3Apr+author%3Abhargavchintam): one fix merged and one PR in review. Merged: `te.ops.Linear(bias=False)` can now load its own `state_dict`, a bug I found (fixes #3914); a maintainer moved my commit from [#3915](https://github.com/NVIDIA/TransformerEngine/pull/3915) into a batch PR of small community fixes, [#3935](https://github.com/NVIDIA/TransformerEngine/pull/3935), which merged with me as co-author. In review: `export_components()` for MXFP8 tensors, returning the FP8 values and their compact scales ([#3790](https://github.com/NVIDIA/TransformerEngine/pull/3790), #3644).

<a href="https://github.com/NVIDIA/Megatron-LM/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="NVIDIA/Megatron-LM"></a> [NVIDIA/Megatron-LM](https://github.com/NVIDIA/Megatron-LM/pulls?q=is%3Apr+author%3Abhargavchintam): a bug I found in MoE load balancing. With token dropping and padding, the aux-loss-free expert bias was counted after the drop, so every expert looked equally loaded and the bias never moved. Merged: the fix for Flextron's soft-mask router, where the review of my first PR turned up the same bug ([#10464](https://github.com/NVIDIA/Megatron-LM/pull/10464), fixes #10462). In review: the fix for the main router, which now counts its choices before dropping; in a 500-step H100 run with drop-and-pad, the busiest expert went from 4.76x to 1.15x the mean load and dropped routes from 48.5% to 7.5% ([#9963](https://github.com/NVIDIA/Megatron-LM/pull/9963), fixes #9962).

<a href="https://gitlab.kitware.com/vtk/vtk/-/merge_requests/14159"><img src="assets/icons/merge.svg" width="16" height="16" alt="Kitware/VTK !14159"></a> [Kitware/VTK !14159](https://gitlab.kitware.com/vtk/vtk/-/merge_requests/14159): a bug I found in the visualization toolkit that 3D Slicer and ParaView build on. Since VTK 9.6, when a callback removed an observer, for example itself, the same event could call another observer twice or run forever. Now each observer is called once (fixes #20268). Merged.

<a href="https://github.com/flashinfer-ai/flashinfer/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/pull-request.svg" width="16" height="16" alt="flashinfer-ai/flashinfer"></a> [flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer/pulls?q=is%3Apr+author%3Abhargavchintam): three bugs I found. In review: CUDA RMSNorm now uses 64-bit row offsets, so tensors past `2**32` elements no longer get wrong rows ([#9839](https://github.com/flashinfer-ai/flashinfer/pull/9839), fixes #9838), and `LogitsPipe` accepts the int64 per-row `top_k` tensors that the sampling API already takes ([#9841](https://github.com/flashinfer-ai/flashinfer/pull/9841), fixes #9840); both fixes were tested on a B200 and an H200. Also in review: the sampling calls refuse a per-row tensor that is not on the GPU of the input with a clear error, where it used to end in a CUDA illegal memory access ([#9867](https://github.com/flashinfer-ai/flashinfer/pull/9867), fixes #9866); tested on an RTX PRO 6000.

<a href="https://github.com/NVIDIA/cutlass/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/pull-request.svg" width="16" height="16" alt="NVIDIA/cutlass"></a> [NVIDIA/cutlass](https://github.com/NVIDIA/cutlass/pulls?q=is%3Apr+author%3Abhargavchintam): two bugs I found in the CuTe DSL examples. In review: the MoE `grouped_mm` examples for Blackwell now generate expert offsets on 16-byte boundaries where tokens are the stride-1 mode, so TMA no longer reads or writes an expert shifted or faults on its copy ([#3919](https://github.com/NVIDIA/cutlass/pull/3919), fixes #3918), and the RMSNorm example now uses 64-bit tile offsets, so tensors past `2**31` elements no longer hit an illegal memory access or leave rows unwritten ([#3926](https://github.com/NVIDIA/cutlass/pull/3926), fixes #3925); both were tested on a B200.

<a href="https://github.com/deepspeedai/DeepSpeed/pull/9283"><img src="assets/icons/pull-request.svg" width="16" height="16" alt="deepspeedai/DeepSpeed#9283"></a> [deepspeedai/DeepSpeed#9283](https://github.com/deepspeedai/DeepSpeed/pull/9283): a bug I found in ZeRO-3. It reduced a leaf module's gradients from a backward hook that PyTorch runs too early when no positional input requires grad, and never when the module returns a dict or a list. Expert-only fine-tuning of the default MoE leaf blocks (Mixtral, Qwen2-MoE and Qwen3-MoE) then failed with a size mismatch, or the leaf's weights did not train. It now reduces after the module's backward in each case (fixes #9280). In review.

<a href="https://github.com/BristolSTA/uobtheatre-api/pull/1044"><img src="assets/icons/pull-request.svg" width="16" height="16" alt="BristolSTA/uobtheatre-api#1044"></a> [BristolSTA/uobtheatre-api#1044](https://github.com/BristolSTA/uobtheatre-api/pull/1044): stores emails in lower case and matches them ignoring case (fixes #834). In review.

<a href="https://github.com/pytorch/pytorch/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="pytorch/pytorch"></a> [pytorch/pytorch](https://github.com/pytorch/pytorch/pulls?q=is%3Apr+author%3Abhargavchintam): three bugs I found and reported. Merged: `torch.matmul(vector, matrix, out=o)` no longer resizes a correctly shaped `o` or writes outside a strided one ([#206327](https://github.com/pytorch/pytorch/pull/206327), fixes #206219). In review: `reflection_pad1d` and `reflection_pad3d` now have a deterministic CUDA backward, so `torch.stft` backward runs under `use_deterministic_algorithms` ([#206326](https://github.com/pytorch/pytorch/pull/206326), fixes #206255); its gather kernels were faster than the old atomic ones in all 17 shapes measured. Both were tested on an H200. Also reported: `torch.fft.ihfftn` and `ihfft2` do not write `out` when one axis is transformed (#206218).

<a href="https://github.com/triton-lang/triton/issues?q=is%3Aissue+author%3Abhargavchintam"><img src="assets/icons/issue.svg" width="16" height="16" alt="triton-lang/triton"></a> [triton-lang/triton](https://github.com/triton-lang/triton/issues?q=is%3Aissue+author%3Abhargavchintam): six bugs on Blackwell that I found with my B200 test sweeps. Five are now fixed upstream: wrong `tl.dot` results for a transposed operand above 256 ([#12671](https://github.com/triton-lang/triton/issues/12671)), where the maintainer's fix, [#12864](https://github.com/triton-lang/triton/pull/12864), thanks me for the reproducer and diagnosis; two `tl.dot` compile errors ([#12673](https://github.com/triton-lang/triton/issues/12673) and [#12678](https://github.com/triton-lang/triton/issues/12678)); and two earlier ones in reductions and sorting ([#12606](https://github.com/triton-lang/triton/issues/12606) and [#12607](https://github.com/triton-lang/triton/issues/12607)). Still open: wrong `tl.dot_scaled` results on more than one CTA ([#12675](https://github.com/triton-lang/triton/issues/12675)).

<a href="https://github.com/NVIDIA-NeMo/Curator/issues/2285"><img src="assets/icons/issue.svg" width="16" height="16" alt="NVIDIA-NeMo/Curator#2285"></a> [NVIDIA-NeMo/Curator#2285](https://github.com/NVIDIA-NeMo/Curator/issues/2285): showed that the fuzzy-dedup tuning guidance for `num_bands` and `minhashes_per_band` was inverted under MinHash-LSH banding. The maintainers fixed the docs in [#2287](https://github.com/NVIDIA-NeMo/Curator/pull/2287).

<a href="https://github.com/spack/spack-packages/pull/7083"><img src="assets/icons/merge.svg" width="16" height="16" alt="spack/spack-packages#7083"></a> [spack/spack-packages#7083](https://github.com/spack/spack-packages/pull/7083): makes charliecloud 0.44 and later require squashfuse 0.4.0 or newer (fixes #5400). Merged.

<a href="https://github.com/promptdriven/pdd/issues/2341"><img src="assets/icons/issue.svg" width="16" height="16" alt="promptdriven/pdd#2341"></a> [promptdriven/pdd#2341](https://github.com/promptdriven/pdd/issues/2341): context limits are handled as a hard cutoff and provider prompt caching is never used; with an RFC on serving assumptions in [#2342](https://github.com/promptdriven/pdd/issues/2342).

<a href="https://github.com/COMPAS-Lab/cloud-manager/pulls?q=is%3Apr+author%3Abhargavchintam"><img src="assets/icons/merge.svg" width="16" height="16" alt="COMPAS-Lab/cloud-manager"></a> [COMPAS-Lab/cloud-manager](https://github.com/COMPAS-Lab/cloud-manager/pulls?q=is%3Apr+author%3Abhargavchintam): 15 merged pull requests to a research lab's cloud console, a fork of Linode Cloud Manager (TypeScript, React).

<h2><img src="assets/emoji/student.png" width="30" alt=""> Notes and practice</h2>

- [high-level-design](https://github.com/bhargavchintam/high-level-design): system design notes and case studies, including ML and AI-infrastructure designs with capacity estimates
- [low-level-design](https://github.com/bhargavchintam/low-level-design): 48 runnable object-oriented designs, from a parking lot to an inference server, a KV-cache pool and a GPU memory allocator
- [leetcode](https://github.com/bhargavchintam/leetcode): 935 solutions in Python, C++, Java, C, SQL and bash
- [Study path](STUDY-PATH.md): my B.Tech coursework repos, arranged as a curriculum

<h2><img src="assets/emoji/shooting_star.png" width="30" alt=""> Panda3D games and QGIS maps</h2>

<table>
  <tr>
    <td align="center" width="50%" valign="top"><a href="https://github.com/bhargavchintam/dune-buggy-sandbox"><img src="assets/games/dune-buggy-sandbox.gif" width="100%" alt="Dune Buggy Sandbox gameplay"></a><br><a href="https://github.com/bhargavchintam/dune-buggy-sandbox"><b>Dune Buggy Sandbox</b></a><br><sub>Bullet vehicle physics on procedural dunes, with ramps and loop rings</sub></td>
    <td align="center" width="50%" valign="top"><a href="https://github.com/bhargavchintam/orbital-defense"><img src="assets/games/orbital-defense.gif" width="100%" alt="Orbital Defense gameplay"></a><br><a href="https://github.com/bhargavchintam/orbital-defense"><b>Orbital Defense</b></a><br><sub>Top-down arcade shooter with pickups, a shield and an animated GLSL starfield</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top"><a href="https://github.com/bhargavchintam/beam-bender"><img src="assets/games/beam-bender.gif" width="100%" alt="Beam Bender gameplay"></a><br><a href="https://github.com/bhargavchintam/beam-bender"><b>Beam Bender</b></a><br><sub>Grid puzzle: rotate the mirrors to bend the beam onto every target</sub></td>
    <td align="center" width="50%" valign="top"><a href="https://github.com/bhargavchintam/still-life-painter"><img src="assets/games/still-life-painter.gif" width="100%" alt="Still Life Painter gameplay"></a><br><a href="https://github.com/bhargavchintam/still-life-painter"><b>Still Life Painter</b></a><br><sub>Orbit a 3D still life and paint what you see on the canvas</sub></td>
  </tr>
</table>

<p><a href="https://github.com/bhargavchintam/qgis-geospatial-projects"><b>qgis-geospatial-projects</b></a>: six QGIS and Python analyses (urban heat island, flood risk, crop health, healthcare access, forest change and solar siting). Each has QGIS layer styles, a Python pipeline and a Streamlit app, and the maps are live on the <a href="https://bhargavchintam.github.io/qgis-geospatial-projects/">project site</a>.</p>

<table>
  <tr>
    <td align="center" width="25%"><a href="https://github.com/bhargavchintam/qgis-geospatial-projects/tree/main/urban-heat-island-analysis"><img src="https://raw.githubusercontent.com/bhargavchintam/qgis-geospatial-projects/main/urban-heat-island-analysis/docs/figures/00_hero.png" width="100%" alt="Urban heat island analysis map"><br><sub><b>Urban heat island</b></sub></a></td>
    <td align="center" width="25%"><a href="https://github.com/bhargavchintam/qgis-geospatial-projects/tree/main/flood-risk-assessment"><img src="https://raw.githubusercontent.com/bhargavchintam/qgis-geospatial-projects/main/flood-risk-assessment/docs/figures/00_hero.png" width="100%" alt="Flood risk assessment map"><br><sub><b>Flood risk</b></sub></a></td>
    <td align="center" width="25%"><a href="https://github.com/bhargavchintam/qgis-geospatial-projects/tree/main/crop-health-ndvi-monitoring"><img src="https://raw.githubusercontent.com/bhargavchintam/qgis-geospatial-projects/main/crop-health-ndvi-monitoring/docs/figures/00_hero.png" width="100%" alt="Crop health NDVI map"><br><sub><b>Crop health</b></sub></a></td>
    <td align="center" width="25%"><a href="https://github.com/bhargavchintam/qgis-geospatial-projects/tree/main/forest-change-detection"><img src="https://raw.githubusercontent.com/bhargavchintam/qgis-geospatial-projects/main/forest-change-detection/docs/figures/00_hero.png" width="100%" alt="Forest change detection map"><br><sub><b>Forest change</b></sub></a></td>
  </tr>
</table>

<h2><img src="assets/emoji/mechanic.png" width="30" alt=""> Tools I use most</h2>

<p>
  <img src="https://skillicons.dev/icons?i=py,cpp,pytorch,linux,docker,kubernetes,kafka,aws,azure,gcp,postgres,fastapi,react,git&perline=14" alt="Python, C++, PyTorch, Linux, Docker, Kubernetes, Kafka, AWS, Azure, Google Cloud, PostgreSQL, FastAPI, React, Git">
</p>
<p>
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white" alt="CUDA">
  <img src="https://img.shields.io/badge/Triton-24292F?style=flat" alt="Triton">
  <img src="https://img.shields.io/badge/Nsight-76B900?style=flat&logo=nvidia&logoColor=white" alt="Nsight">
  <img src="https://img.shields.io/badge/vLLM-30A2FF?style=flat" alt="vLLM">
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white" alt="Databricks">
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white" alt="Apache Spark">
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white" alt="MLflow">
  <img src="https://img.shields.io/badge/Panda3D-2C3E50?style=flat" alt="Panda3D">
  <img src="https://img.shields.io/badge/QGIS-589632?style=flat&logo=qgis&logoColor=white" alt="QGIS">
</p>

<sub>Animated emoji: <a href="https://github.com/microsoft/fluentui-emoji-animated">Microsoft Fluent Emoji</a> (MIT).</sub>
