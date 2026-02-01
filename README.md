# Flash Attention Windows Wheel

Pre-compiled Flash Attention wheel for Windows with CUDA 13.0 and PyTorch 2.10.

## Environment

| Component | Version |
|-----------|---------|
| **Flash Attention** | 2.8.3 |
| **PyTorch** | 2.10.0+cu130 |
| **CUDA** | 13.0 |
| **Python** | 3.11 |
| **Platform** | Windows x64 |
| **GPU Architecture** | sm_120 (Blackwell) |

## Installation

```bash
# Direct install from release
pip install https://github.com/GarfieldHuang/flash-attention-windows-wheel/releases/download/v2.8.3/flash_attn-2.8.3-cp311-cp311-win_amd64.whl
```

Or download the wheel from [Releases](https://github.com/GarfieldHuang/flash-attention-windows-wheel/releases) and install manually:

```bash
pip install flash_attn-2.8.3-cp311-cp311-win_amd64.whl
```

## Requirements

- Windows 10/11
- NVIDIA GPU with Blackwell architecture (RTX 50 series) or compatible
- CUDA 13.0 runtime
- PyTorch 2.10.0+cu130
- Python 3.11

## Verification

```python
import torch
from flash_attn import flash_attn_func
import flash_attn

print(f'PyTorch: {torch.__version__}')
print(f'CUDA: {torch.version.cuda}')
print(f'Flash Attention: {flash_attn.__version__}')
```

## Build Information

This wheel was compiled from [Dao-AILab/flash-attention](https://github.com/Dao-AILab/flash-attention) v2.8.3 with the following settings:

```
CUDA_HOME=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0
FLASH_ATTENTION_FORCE_CXX11_ABI=TRUE
FLASH_ATTN_CUDA_ARCHS=120
```

Built with:
- Visual Studio 2022
- CUDA Toolkit 13.0
- ninja build system

## Other Wheels

For other Python/PyTorch/CUDA combinations, check:
- [flashattn.dev](https://flashattn.dev) - Wheel finder
- [woct0rdho/SageAttention](https://github.com/woct0rdho/SageAttention/releases) - SageAttention wheels
- [mjun0812/flash-attention-prebuild-wheels](https://github.com/mjun0812/flash-attention-prebuild-wheels)
- [Wildminder/AI-windows-whl](https://huggingface.co/Wildminder/AI-windows-whl)

## License

Flash Attention is licensed under BSD-3-Clause. See [original repository](https://github.com/Dao-AILab/flash-attention) for details.
