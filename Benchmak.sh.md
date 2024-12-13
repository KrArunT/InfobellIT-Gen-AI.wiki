### First Run
* Edit `SystemName` with the name of system for your convenience. 

```bash
git clone https://github.com/mlcommons/inference_results_v4.1.git
cd inference_results_v4.1/closed/NVIDIA
export MLPERF_SCRATCH_PATH=/mnt/Scratch_space/Arun/attached_folder/
mkdir $MLPERF_SCRATCH_PATH/data $MLPERF_SCRATCH_PATH/models $MLPERF_SCRATCH_PATH/preprocessed_data 

# Downloaded model path
MODEL_PATH=/mnt/Scratch_space/ajith/Llama-2-70b-hf/
make prebuild DOCKER_ARGS="-v $MLPERF_SCRATCH_PATH:/home -v $MODEL_PATH:/home/models/Llama-2-70b-hf" 

## Below commands to be executed inside docker container: 
export MLPERF_SCRATCH_PATH=/home
make link_dirs  
cd build/data
sudo -v ; curl https://rclone.org/install.sh | sudo bash 
rclone config create mlc-inference s3 provider=Cloudflare access_key_id=f65ba5eef400db161ea49967de89f47b secret_access_key=fbea333914c292b854f14d3fe232bad6c5407bf0ab1bebf78833c2b359bdfd2b endpoint=https://c2686074cb2caf5cbaf6d134bdba8b47.r2.cloudflarestorage.com 
rclone copy mlc-inference:mlcommons-inference-wg-public/open_orca ./open_orca -P 
gunzip open_orca/*.gz

cd /work
make clean
make link_dirs  
make preprocess_data BENCHMARKS="llama2-70b" 
python3 -m scripts.custom_systems.add_custom_system SystemName -y 
make build 
python3 /work/build/TRTLLM/examples/quantization/quantize.py \
    --dtype float16 \
    --qformat fp8 \
    --kv_cache_dtype fp8 \
    --output_dir=/work/build/models/Llama2/fp8-quantized-ammo/llama2-70b-chat-hf-tp1pp1-fp8 \
    --model_dir=/work/build/models/Llama2/Llama2-70b-chat-hf/  \
    --calib_size 1024  \
    --tp_size 1 \
    --calib_dataset /work/build/preprocessed_data/open_orca/mlperf_llama2_openorca_calibration_1k/  

rm -rf build/TRTLLM && make clone_trt_llm && make build_trt_llm  
make generate_engines RUN_ARGS="--benchmarks=llama2-70b --scenarios=Offline --config_ver=high_accuracy" 
make run_harness RUN_ARGS="--benchmarks=llama2-70b --scenarios=Offline --config_ver=high_accuracy"
```

### Post setup re-run of docker container if required. 
```sh
export MLPERF_SCRATCH_PATH=/home
cd /work
make clean
make link_dirs  
make preprocess_data BENCHMARKS="llama2-70b" 
python3 -m scripts.custom_systems.add_custom_system SystemName -y 
make build 
python3 /work/build/TRTLLM/examples/quantization/quantize.py \
    --dtype float16 \
    --qformat fp8 \
    --kv_cache_dtype fp8 \
    --output_dir=/work/build/models/Llama2/fp8-quantized-ammo/llama2-70b-chat-hf-tp1pp1-fp8 \
    --model_dir=/work/build/models/Llama2/Llama2-70b-chat-hf/  \
    --calib_size 1024  \
    --tp_size 1 \
    --calib_dataset /work/build/preprocessed_data/open_orca/mlperf_llama2_openorca_calibration_1k/  

#rm -rf build/TRTLLM && make clone_trt_llm && make build_trt_llm  
make generate_engines RUN_ARGS="--benchmarks=llama2-70b --scenarios=Offline --config_ver=high_accuracy" 
make run_harness RUN_ARGS="--benchmarks=llama2-70b --scenarios=Offline --config_ver=high_accuracy"
```
### Rerun inside conctainer
* For existing container `container_id.`
`docker exec -it 4a4abec8eb35 /bin/bash`
* To run with docker image `image_id/name.`
`docker exec -it d8ea788c759e  /bin/bash`

```sh
cd /work
python3 /work/build/TRTLLM/examples/quantization/quantize.py \
    --dtype float16 \
    --qformat fp8 \
    --kv_cache_dtype fp8 \
    --output_dir=/work/build/models/Llama2/fp8-quantized-ammo/llama2-70b-chat-hf-tp1pp1-fp8 \
    --model_dir= /work/build/models/Llama2/Llama2-70b-chat-hf/  \
    --calib_size 1024  \
    --tp_size 1 \
    --calib_dataset /work/build/preprocessed_data/open_orca/mlperf_llama2_openorca_calibration_1k/  

rm -rf build/TRTLLM && make clone_trt_llm && make build_trt_llm  
make generate_engines RUN_ARGS="--benchmarks=llama2-70b --scenarios=Offline --config_ver=high_accuracy" 
make run_harness RUN_ARGS="--benchmarks=llama2-70b --scenarios=Offline --config_ver=high_accuracy"
```