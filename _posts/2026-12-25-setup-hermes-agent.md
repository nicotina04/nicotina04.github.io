---
title: "Hermes Agent 설치 및 Muse Glimmer 1.5 세팅하기"
date: 2026-12-25
categories: [AI Agent]
tags: [LLM, Hermes Agent, Muse]
---

![AAII](/assets/img/posts/2026-12-25-setup-hermes-agent/1.png)

12월 18일에 메타에서 Muse Glimmer 1.5(이하 글리머)라는 30B 크기의 LLM을 오픈 라이선스로 공개했는데, AAII 벤치마크에서 GPT-6 루나를(31 vs 24) 이긴 모습을 보여줘 큰 충격을 주고있다. 그래서 글리머를 받아보고 이를 Hermes Agent에 연동해보는 시간을 가져봤다.

## PC 사양
글리머를 구동하기 위해 사용한 PC 사양은 다음과 같다.

CPU - i7 12700K  
GPU - RTX 5070Ti 16GB  
RAM - DDR5 32GB 4800Mhz  

## 모델 다운로드

글리머는 현재 양자화를 하면 16GB VRAM의 그래픽카드에도 탑재할 수 있는 가중치 용량을 가진 것으로 알려져있다. 나는 블랙웰 아키텍처 그래픽카드를 쓰고 주로 코딩에 사용할 것이기 때문에 해당 아키텍쳐에 최적화 되어있으면서 256k 컨텍스트 용량을 확보할 수 있는 12GB VRAM 모델을 [링크](https://huggingface.co/karwin7664/BX-Muse-Glimmer-1.5-30B-Win12G-NVFP4-VTQ)에서 받았다. VRAM 여유에 따라 16GB용 모델을 받거나 디코드를 빠르게 해주는 dflash2를 추가로 로드할 수 있다.

## 추론 엔진 다운로드 및 실행

보통 LLM 모델을 실행하기 위해서는 추론 엔진 위에 올린다. 이 포스트에서는 BlackwellXceed-Dense라는 밀집 모델 특화 엔진에서 굴리기로 했다. 공식 [깃허브](https://github.com/wjsghk7664/BlackwellXceed-Dense)에 있는 릴리즈에서 운영체제에 맞는 실행 바이너리를 받을 수 있다. 추론 엔진을 실행하는 명령어는 언급한 공식 깃허브를 참고하면 된다.  

구동을 정상적으로 성공하면 다과 같이 VRAM, RAM 점유 정보와 예측 벤치마크 정보가 나온다.

```sh
[BUNDLE] id='muse_glimmer_1_5_30b_uncensored_blackwell_win12g' | main=muse_glimmer_1_5_30b_uncensored_blackwell_win12g.gguf (10.44 GiB) | drafter=muse_glimmer_1_5_30b_dflash2_vtq_t3.gguf | vision=muse_glimmer_1_5_vision_qat_mxfp8_nvfp4.gguf
[SERVER] BlackwellXceed-Dense v0.4.0 Multi-Protocol Server listening on http://0.0.0.0:9999 (slots=1, pf_chunk=512, kv=loading)
[SERVER]   * WebUI Playground : http://0.0.0.0:9999/
[SERVER]   * OpenAI APIs      : /v1/chat/completions, /v1/responses, /v1/completions, /v1/embeddings, /v1/models
[SERVER]   * Anthropic API    : /v1/messages, /v1/messages/count_tokens (Claude Code zero-proxy)
[SERVER]   * Ollama API       : /api/chat, /api/generate, /api/tags, /api/ps, /api/show, /api/version
[SERVER]   * Ops & Telemetry  : /health, /props, /slots, /metrics, /tokenize, /detokenize
================================================================================
 BlackwellXceed-Dense v0.4.0 (`bxd`) sm_120a / sm_121a Full-VRAM & Hybrid Plan
================================================================================
 Model          : Muse-Glimmer-1.5-30B-Uncensored-Blackwell-win12g (MuseGlimmer, SwiGLU, 27.85B params, 52 layers)
 Attention Topo : 39 Local SWA + 13 Global (0 K==V unified) | Tied Head: no
 Weight Recipe  : [VTQ (100% VTQ 1.0)] Attn=VTQ_T3 | LocalFFN=VTQ_T3 | GlobalFFN=VTQ_T3 | Eff=3.22 bpw (10.43 GiB)
 Target GPU     : NVIDIA GeForce RTX 5070 Ti (sm_120) | Usable 12.72 / 15.92 GiB (WDDM Guard)
 Bandwidths     : HBM/GDDR 763.0 GB/s | PCIe H2D 39.57 GB/s | NUMA[0] INT8-AVX2 37.3 GB/s (8 cores)
--------------------------------------------------------------------------------
 VRAM Allocation Ledger (12.72 / 12.72 GiB used):
   - NVFP4+FWHT KV (ctx=262144, c=1) :  964.0 MiB  [Saved 12.06 GiB vs naive 13.00 GiB FP16 KV!]
   - Workspace + PingPong   :  797.1 MiB  (Exact 2-layer DMA ring: 21.1 MiB)
   - VRAM Drafter (M=16)    : 1423.7 MiB
   - Pinned Head + Norms    :   0.57 GiB
   - Pinned Attention       :   1.61 GiB  (52/52 layers 100% in VRAM)
   - Static VRAM FFN        :   7.43 GiB  ( 98.5% of FFN 128-blocks)
 Host Memory-Controller NUMA RAM Ledger:
   - Async PCIe DMA FFN     :   0.12 GiB  (  1.5% of FFN 128-blocks -> Stream 1 H2D)
   - Dual-NUMA INT8-AVX2    :   0.00 GiB  (  0.0% of FFN -> Active read 0.00 GiB/step!)
   - Host TokenEmbd / PLE   :   0.70 GiB  (O(1) row gather)
--------------------------------------------------------------------------------
 Roofline Timing & Throughput Projection:
   - Step Overlap           : GPU 14.0 ms || PCIe DMA 3.1 ms || CPU AVX2 0.0 ms (+Draft 6.7 ms)
   - Pure AR Decode (M=1)   :   70.5 tok/s  (14.2 ms/tok)
   - SpecDecode Prose       :  209.7 tok/s  (E[tau] = 4.5, M = 16)
   - SpecDecode Code/JSON   :  396.2 tok/s  (E[tau] = 8.5, M = 16)
   - Pure Prefill (4K)      :   2732 tok/s  (Blackwell sm_120a NVFP4 W4A4 / MXFP8 / FP16 Tensor Core)
================================================================================
[ENGINE] Ready 'muse_glimmer_1_5_30b_uncensored_blackwell_win12g' in 9.09 s (kv=nvfp4_fwht, paged=no, slots=1, devs=1, max_batch=512, pf_pinned=0/52)
[DFLASH] Ready 'muse_dflash_nvfp4-VTQ_T3' (5L, B=16, slots=1, reserve=1423.7 MiB) in 1.02 s
[VISION] Ready 'Muse-Glimmer-1.5-Vision-QAT-MXFP8-NVFP4' (50L, MXFP8, 1652.8 MiB): mode=RAM-STREAM (0/50 VRAM=142.8 MiB, 50/50 RAM-stream=1510.0 MiB, pingpong=60.4 MiB, scratch=41.1 MiB, free_after=1117.6 MiB) (1.55 s)
```

실행에 딱히 문제가 보이지 않는다면 서버 포트에 접속해서 대화를 걸어 테스트 해보자.

### 주의할 점
dflash나 비전 인코더를 로드하기 전 순수 모델 가중치만 가동해서 `Async PCIe DMA FFN` 수치가 0으로 나오는지 확인해야 한다. 모델만 로드했는데 0으로 나오지 않으면 가중치 중 일부가 RAM으로 할당됐다는 뜻이며, 속도가 매우 느려진다. 첨부한 로그는 비전 인코더까지 탑재했기 때문에 비전 인코더 가중치가 RAM으로 할당되었음을 볼 수 있다.

## Hermes Agent 설치, 연동, 세팅

### 설치

![hermes](/assets/img/posts/2026-12-25-setup-hermes-agent/2.png)

윈도우 기준 MS 스토어에서 바로 검색 후 설치가 가능하다.

### 설정

![locally](/assets/img/posts/2026-12-25-setup-hermes-agent/3.png)

Hermes Agent를 처음 실행하면 로컬 모델을 쓸건지 아니면 Nous Portal의 서비스를 이용할건지 선택하는데 우리는 로컬 모델을 쓸 거니까 `Run Models locally` 클릭

![provider](/assets/img/posts/2026-12-25-setup-hermes-agent/4.png)

`Use free model`은 사용할 수 LLM을 알려주는 건데 우리는 이미 받아뒀으니 `Connect a provider` 클릭

![setup-agent](/assets/img/posts/2026-12-25-setup-hermes-agent/5.png)

여기서 `Custom Endpoints`를 선택하고 다음과 같이 채우면 된다. 
- Name: 적당한 이름으로
- Provider ID: 적당한 이름으로
- Endpoint URL: `<현재 가동 중인 엔드포인트>/v1`
- API MODE: Chat Completions
- Default Model: 뒤에서 설명

항목을 채운 다음 `Test` 버튼을 눌러주면 모델 이름이 인식되어 `Default Model`에서 선택할 수 있게 된다. 드롭다운 메뉴에서 선택하고 `Save`를 누르면 완료

### MCP 연결

당연히 MCP도 연결할 수 있는데, 이거는 CLI로 하는게 편하다. 다음 명령어처럼 사용해 MCP를 추가할 수 있다.  

```sh
hermes mcp add <mcp이름> --옵션
```

다음은 공식 docs를 쉽게 찾을 수 있게 해주는 context7 MCP를 연결하는 예시이다.

```sh
hermes mcp add context7 --url https://mcp.context7.com/mcp/oauth --auth oauth

  Starting OAuth flow for 'context7'...
  ✓ OAuth configured (tokens will be acquired on first connection)

  Connecting to 'context7'...

  MCP OAuth: authorization required.
  Open this URL in your browser:

    <auth-link>

  (Browser opened automatically.)


  Or paste the redirect URL here (or the ``?code=...&state=...`` portion) and press Enter. Type ``skip`` + Enter to continue without this server:

  ✓ Connected! Found 2 tool(s) from 'context7':

    resolve-library-id              Call this before query-docs to get the library ID. Call it o...
    query-docs                      Retrieves up-to-date documentation and code examples from Co...

  Enable all 2 tools? [Y/n/select]: y


  ✓ Saved 'context7' to ~/AppData/Local/hermes/config.yaml (2/2 tools enabled)
  Open sessions reconcile MCP server changes automatically.
```

![context7](/assets/img/posts/2026-12-25-setup-hermes-agent/7.png)

연동이 끝난 MCP는 Connections 메뉴에서 확인할 수 있다.

### 에이전트 커스터마이징

![soul](/assets/img/posts/2026-12-25-setup-hermes-agent/8.png)

Agents 메뉴를 들어가면 에이전트의 프로필을 꾸밀 수 있다. 특히 Instructions 메뉴에서 에이전트의 성격 하네스인 `SOUL.md`를 작성할 수 있는데 본인의 취향에 따라 적절히 채워주면 되겠다.

## 에이전트 사용

![use](/assets/img/posts/2026-12-25-setup-hermes-agent/9.png)

새 세션을 열고 마음껏 일을 시키면 된다.

### 참고

![chat-agent](/assets/img/posts/2026-12-25-setup-hermes-agent/10.png)

Hermes Agent는 세션별 채팅과 에이전트 채팅이 따로 나뉘어있는데 에이전트 채팅을 걸면 나중에 지우기가 다소 귀찮다. 특별한 애정으로 대하는 주제가 아니면 가능하면 세션별 채팅으로 하는게 관리하기 좋다.