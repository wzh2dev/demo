wsl --import Ubuntu-24.04 D:\WSL\Ubuntu-24.04 D:\cloud-images.ubuntu.com\wsl\releases\24.04\current\ubuntu-noble-wsl-amd64-wsl.rootfs.tar.gz --version 2

/cluster/uv/uv python install 3.12

/cluster/uv/uv venv --python 3.12 /cluster/sglang-0519

HTTPS_PROXY=http://192.168.1.3:7897 /cluster/uv/uv pip install -vv \
  --python /cluster/sglang-0519/bin/python \
  'sglang[srt]==0.4.10.post2' 'cuda-python>=12,<13'

/cluster/uv/uv pip show --python /cluster/sglang-0519/bin/python sglang


PATH="/usr/lib/wsl/lib:$PATH" \
  /cluster/sglang-0519/bin/python \
  -m sglang.launch_server \
  --model-path /mnt/d/Qwen2.5-0.5B \
  --served-model-name qwen \
  --dtype float16 \
  --attention-backend torch_native \
  --sampling-backend pytorch \
  --disable-radix-cache \
  --disable-overlap-schedule \
  --mem-fraction-static 0.6 \
  --max-total-tokens 4096 \
  --max-running-requests 1 \
  --enable-metrics