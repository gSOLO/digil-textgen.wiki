## Unable to Run on GPU

### Torch not compiled with CUDA enabled

Fix at https://github.com/oobabooga/text-generation-webui/issues/791

`python -m pip install https://download.pytorch.org/whl/cu117/torch-2.0.0%2Bcu117-cp310-cp310-win_amd64.whl --force-reinstall`

### CUDA Setup failed despite GPU being available.

Fix at https://github.com/oobabooga/text-generation-webui/issues/614

- Download [libbitsandbytes_cuda116.dll](https://github.com/DeXtmL/bitsandbytes-win-prebuilt) and put it in C:\Users\gSOLO\\.conda\envs\textgen\Lib\site-packages\bitsandbytes

- In \bitsandbytes\cuda_setup\main.py search for: `if not torch.cuda.is_available(): return 'libsbitsandbytes_cpu.so', None, None, None, None` and replace with: `if torch.cuda.is_available(): return 'libbitsandbytes_cuda116.dll', None, None, None, None`

- In \bitsandbytes\cuda_setup\main.py search for this twice: `self.lib = ct.cdll.LoadLibrary(binary_path)` and replace with: `self.lib = ct.cdll.LoadLibrary(str(binary_path))`

## Vicuna Installation (GPTQ-for-LLaMa)

### No module named 'llama_inference_offload'

```
conda activate textgen
conda install -c conda-forge cudatoolkit-dev
mkdir repositories
cd repositories
git clone https://github.com/oobabooga/GPTQ-for-LLaMa.git -b cuda
cd GPTQ-for-LLaMa
python setup_cuda.py install
