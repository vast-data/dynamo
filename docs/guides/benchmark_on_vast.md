# Benchmarking Dynamo on VAST Data

Follow this guide for showcasing KV cache read and write and using Dynamo KVBM and a VAST system NFS export.


## Prerequisites

**Required Hardware:**
- NVIDIA GPU system (8x H100 80GB recommended)
- High-speed network connection (100Gbit+ recommended)
- Access to a VAST Data storage system

**Required Software:**
- Docker/container runtime
- Git
- VAST NFS client
- Access to Dynamo source code

**Required Files:**
- Input file for LLM request (LICENSE file available in Dynamo source tree)


## Inputs and expected results

Hardware:

- Client system: NVIDIA HGX H100
- GPUs: 8x NVIDIA H100 80GB HBM3
- Network link: 2x100Gbit/sec Ethernet

Model details and input:

- Software: Dynamo pre-release 0.7.0 (Nov 21, 2025, modified) + vLLM v0.11.0 modified
- Model: `clowman/Llama-3.1-405B-Instruct-AWQ-Int4`
- Run mode: Tensor parallelism across 8 GPUs
- Storage: NFS (TCP, VAST NFS multipath, VAST server)
- Prompt: 127,188 tokens

Expected results:

- TTFT with prefill compute: 62 seconds
- TTFT with KV cache load: 3.0 - KV cache read reaching network line rate.


## Dynamo

Clone and build Dynamo:

```bash
git clone https://github.com/vast-data/dynamo -b h100-0.7.0-demo
```

Follow from [KVBM development docs](https://github.com/vast-data/dynamo/blob/h100-0.7.0-demo/docs/kvbm/vllm-setup.md#developing-locally) in order to rebuild Dynamo.


## Modified vLLM

You can apply [this change](https://github.com/da-x/vllm/compare/v0.11.0...v0.11.0-sort-free-blocks) to the installed vLLM sources, or rebuild VLLM from source. This is only an optional small enhancement to make repeated invocations more consistent in performance.


## Install VAST NFS Client

Download and install the VAST NFS client from [VAST NFS website](https://vastnfs.vastdata.com/). This client provides various performance optimizations, especially multipath and NFS RDMA enablement with NVIDIA's DOCA-OFED.


## NFS mount

We will mount the VAST system using multipath mount parameters, which spread the load on cnodes.

```
sudo mkdir -p /mnt/nfs
sudo mount -t nfs -o vers=3,remoteports=<VIP-RANGE>,nconnect=16 <VAST_VIP>:/path/to/export /mnt/nfs
```

Key mount options explained:

- `spread_reads,spread_writes`: Single file IO spread across cnodes
- `vers=3`: NFS protocol version
- `nconnect=16`: Open 16 connections
- `remoteports=<VIP-RANGE>`: Allow connections to multiple IP addresses for load distribution

Replace `<VAST_VIP>` with your VAST cluster's virtual IP address range and `/path/to/export` with the appropriate NFS export path configured on your VAST system.


## Run Dynamo

Following the setup to build and run [Dynamo from source](https://github.com/vast-data/dynamo/blob/h100-0.7.0-demo/docs/kvbm/vllm-setup.md), you should have a built Dynamo container.

Inside the Dynamo container, you can run Dynamo with vLLM + KVBM.

```bash
export DYN_KVBM_CPU_CACHE_GB=50
export DYN_KVBM_DISK_CACHE_GB=300
export DYN_KVBM_DISK_CACHE_DIR=/mnt/nfs
export DYN_KVBM_DISABLE_DISK_OFFLOAD_FILTER=1 # Force KV cache write on first request
export DYN_KVBM_METRICS=1

vllm serve --kv-transfer-config \
    '{"kv_connector":"DynamoConnector","kv_role":"kv_both", "kv_connector_module_path": "kvbm.vllm_integration.connector"}' \
    --enforce-eager \
    --port 8000 \
    --gpu-memory-utilization 0.8 \
    --no-enable-prefix-caching \
    --tensor-parallel 8 \
    clowman/Llama-3.1-405B-Instruct-AWQ-Int4
```

**NOTE**: Make sure the VAST NFS mount is available inside the container.


## Driving Dynamo to read and write KV cache

Once Dynamo is up and waiting for requests, you can issue requests on another terminal.

We will use `bash` and `curl` to issue a large query to the Dynamo server.

Define the following bash function:

```bash
huge-cachable() {
    local seed="${1:-}"
    local tmp_dir=$(mktemp -d -t prefix-XXXXXXXXXX)
    filepath=$(realpath LICENSE)

    echo '{ "model": "'${MODEL}'", ' > ${tmp_dir}/data
    echo '  "messages": [ { "role": "user", "content": ' >> ${tmp_dir}/data
    (echo $seed; echo '. Can you tell me what this is?' ; echo ; for i in `seq 0 55`; do cat ${filepath} ; done; echo 'Can you tell me what this is?' ; ) | jq -Rs . \
        >> ${tmp_dir}/data
    echo '} ],' >> ${tmp_dir}/data
    echo '"stream":false, "max_tokens": 100 }' >> ${tmp_dir}/data
    cat ${tmp_dir}/data | wc -c
    curl localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d @${tmp_dir}/data | jq

    rm -rf ${tmp_dir}
}
```

The idea in this benchmark is to issue the same LLM request twice. The first request will be new and cause KV cache write. The second request will trigger Dynamo to read the KV cache from storage.

In the Dynamo source tree where the input file for LLM request (the `LICENSE` file) exists, run:

```bash
huge-cachable 0
```

This will run the query above and show its result.

We can observe the effects of the query.

Run it again, and see the metrics change. Reissuing the request multiple times, and each time it will read from KV cache.


## Observations

We can observe network traffic and storage being written and read.


### NFS statistics

In the seconds in which the request's KV cache is loaded (65 GB of data), we can see the transfers taking place using `nfsiostat 1`:

```
read:              ops/s            kB/s           kB/op         retrans    avg RTT (ms)    avg exe (ms)  avg queue (ms)          errors
               12598.000    12702072.656        1008.261        0 (0.0%)          29.946          42.887          11.961        0 (0.0%)
read:              ops/s            kB/s           kB/op         retrans    avg RTT (ms)    avg exe (ms)  avg queue (ms)          errors
               20017.000    20181763.484        1008.231        0 (0.0%)          31.013          49.027          17.453        0 (0.0%)
read:              ops/s            kB/s           kB/op         retrans    avg RTT (ms)    avg exe (ms)  avg queue (ms)          errors
               19118.000    19275344.781        1008.230        0 (0.0%)          22.584          45.147          22.048        0 (0.0%)
read:              ops/s            kB/s           kB/op         retrans    avg RTT (ms)    avg exe (ms)  avg queue (ms)          errors
               11819.000    11916130.078        1008.218        0 (0.0%)          21.392          69.215          47.380        0 (0.0%)
```


### Total data written

Observe the total amount of KV cache written so far by the current Dynamo session

```
$ du -sh /mnt/nfs
62G     /mnt/nfs
```


### Metrics

You can run the following to obtain metrics from Dynamo:

```bash
curl -s http://localhost:8000/metrics | grep -E '^(vllm:time_to_first_token_seconds_sum|vllm:request_prefill_time_seconds_sum)'; curl -s http://localhost:6680/metrics | grep ^kvbm
```

It shows how much time prefill computation took, and how much TTFT took in total from the POV of Dynamo.

On init time the output looks like this:

```
vllm:time_to_first_token_seconds_sum{engine="0",model_name="clowman/Llama-3.1-405B-Instruct-AWQ-Int4"} 0.0
vllm:request_prefill_time_seconds_sum{engine="0",model_name="clowman/Llama-3.1-405B-Instruct-AWQ-Int4"} 0.0
kvbm_disk_cache_hit_rate 0
kvbm_host_cache_hit_rate 0
kvbm_matched_tokens 0
kvbm_offload_blocks_d2d 0
kvbm_offload_blocks_d2h 0
kvbm_offload_blocks_h2d 0
kvbm_onboard_blocks_d2d 0
kvbm_onboard_blocks_h2d 0
```

After the first request, when prefill is computed and KV cache is written, you would notice the following counter changes:

```
llm:time_to_first_token_seconds_sum{engine="0",model_name="clowman/Llama-3.1-405B-Instruct-AWQ-Int4"} 62.14341187477112
vllm:request_prefill_time_seconds_sum{engine="0",model_name="clowman/Llama-3.1-405B-Instruct-AWQ-Int4"} 62.12464140600059
kvbm_offload_blocks_d2h 7944
kvbm_offload_blocks_h2d 7944
```

Offload happened from G1 to G2 (`kvbm_offload_blocks_d2h`) and then from G2 to G3 (`kvbm_offload_blocks_h2d`).

After the KV cache read in the second query, you would see changes in several counters:

```
vllm:time_to_first_token_seconds_sum{engine="0",model_name="clowman/Llama-3.1-405B-Instruct-AWQ-Int4"} 65.20323810577393
vllm:request_prefill_time_seconds_sum{engine="0",model_name="clowman/Llama-3.1-405B-Instruct-AWQ-Int4"} 62.17921665497124
kvbm_matched_tokens 127104
kvbm_onboard_blocks_d2d 7944
```

From these metrics changes we can observe the following:

- Onboard (KV cache read) happened (`kvbm_onboard_blocks_d2d` bump).
- Prefill recompute did not happen (very slight change in `prefill` counter).
- The difference in TTFT (an accumulated counter) shows a bump of about 3.5 seconds (`time_to_first_token` change).


## Dedicated monitoring script

Use the following monitoring script to obtain even nicer READ performance measurements:

```python
#!/usr/bin/env python3

import time
import subprocess
from datetime import datetime

def get_bytes_read():
    """Extract the number after 'bytes:' (4th column) from mountstats"""
    try:
        output = subprocess.check_output(
            "grep bytes: /proc/self/mountstats | awk '{print $4}' | head -n 1",
            shell=True, text=True
        )
        return int(output.strip())
    except Exception as e:
        print(f"Error reading mountstats: {e}")
        return None

def format_timestamp():
    """Returns timestamp like: 2025-11-23 18:45:32.847"""
    return datetime.now().strftime('%Y-%m-%d %H:%M:%S.%f')[:-3]  # keep milliseconds

def format_gb(bytes_val):
    return bytes_val / (1000**3)

def main():
    interval = 0.2
    prev_bytes = get_bytes_read()
    if prev_bytes is None:
        exit(1)

    prev_time = time.monotonic()
    initial_bytes = get_bytes_read()

    print("Monitoring I/O read speed → [timestamp]   speed (GB/s)   total (GB)")

    while True:
        time.sleep(interval)
        curr_bytes = get_bytes_read()
        if curr_bytes is None:
            continue

        curr_time = time.monotonic()

        delta_bytes = curr_bytes - prev_bytes
        delta_time = curr_time - prev_time
        total_read_gb = format_gb(curr_bytes - initial_bytes)

        if delta_time > 0 and delta_bytes > 0:
            speed_gbps = delta_bytes / delta_time / (1000**3 / 8)  # Gbit/s
            timestamp = format_timestamp()
            print(f"[{timestamp}]   {speed_gbps:-10.3f} Gbit/s    {total_read_gb:9.3f} GB", flush=True)
        else:
            initial_bytes = curr_bytes

        prev_bytes = curr_bytes
        prev_time = curr_time

if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        print("\nStopped.")
```

Example output:

```
[2025-11-24 14:35:03.172]      163.533 Gbit/s        4.163 GB
[2025-11-24 14:35:03.375]      198.404 Gbit/s        9.204 GB
[2025-11-24 14:35:03.579]      195.646 Gbit/s       14.199 GB
[2025-11-24 14:35:03.783]      191.666 Gbit/s       19.078 GB
[2025-11-24 14:35:03.987]      193.131 Gbit/s       24.015 GB
[2025-11-24 14:35:04.192]      194.363 Gbit/s       28.979 GB
[2025-11-24 14:35:04.396]      168.889 Gbit/s       33.285 GB
[2025-11-24 14:35:04.599]      193.953 Gbit/s       38.223 GB
[2025-11-24 14:35:04.803]      185.108 Gbit/s       42.946 GB
[2025-11-24 14:35:05.007]      179.877 Gbit/s       47.527 GB
[2025-11-24 14:35:05.211]      162.805 Gbit/s       51.674 GB
[2025-11-24 14:35:05.414]      162.758 Gbit/s       55.813 GB
[2025-11-24 14:35:05.618]      167.574 Gbit/s       60.075 GB
[2025-11-24 14:35:05.821]      140.207 Gbit/s       63.635 GB
[2025-11-24 14:35:06.024]       77.522 Gbit/s       65.598 GB
```
