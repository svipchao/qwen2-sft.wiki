Welcome to the qwen2-sft wiki!

conda remove --name unsloth --all


conda create -n unsloth10 python=3.10


conda activate unsloth10

conda deactivate

deepspeed --num_gpus=1 train.py --train_args_file train_args/pretrain/full/qwen-7b-pretrain-full.json


conda create --name unsloth_env python=3.11 pytorch-cuda=12.1 pytorch cudatoolkit xformers -c pytorch -c nvidia -c xformers -y
conda activate unsloth_env

pip install "unsloth[colab-new] @ git+https://github.com/unslothai/unsloth.git"
pip install --no-deps trl peft accelerate bitsandbytes


pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118