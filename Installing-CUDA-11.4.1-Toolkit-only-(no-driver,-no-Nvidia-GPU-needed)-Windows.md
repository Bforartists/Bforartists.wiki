1.  Download installer:
    [cuda_11.4.1_471.41_win10.exe](https://developer.download.nvidia.com/compute/cuda/11.4.1/local_installers/cuda_11.4.1_471.41_win10.exe)

2.  Double click the installer, wait for it to extract and load, approve
    any popups, when asked choose **Custom (Advanced)** <img
    src="https://github.com/Bforartists/Bforartists/assets/25552173/e6be8863-67b6-4ead-96d4-5a2471587cc3"
    width = "30.0%" />

3.  <div>

    Uncheck driver components

    </div>

    <img
    src="https://github.com/Bforartists/Bforartists/assets/25552173/6b2ade38-e569-4103-88ba-93a6ae1a277b"
    width = "30.0%" />

4.  Continue and finish installation
5.  Save your work and reboot your computer for good measure

if you want to use cmd instead here's the command
```cmd
cuda_11.4.1_471.41_win10.exe -s ^
cudart_11.4 ^
cuobjdump_11.4 ^
cupti_11.4 ^
cuxxfilt_11.4 ^
demo_suite_11.4 ^
documentation_11.4 ^
memcheck_11.4 ^
nvcc_11.4 ^
nvdisasm_11.4 ^
nvml_dev_11.4 ^
nvprof_11.4 ^
nvprune_11.4 ^
nvrtc_11.4 ^
nvrtc_dev_11.4 ^
nvtx_11.4 ^
visual_profiler_11.4 ^
sanitizer_11.4 ^
thrust_11.4 ^
cublas_11.4 ^
cublas_dev_11.4 ^
cufft_11.4 ^
cufft_dev_11.4 ^
curand_11.4 ^
curand_dev_11.4 ^
cusolver_11.4 ^
cusolver_dev_11.4 ^
cusparse_11.4 ^
cusparse_dev_11.4 ^
npp_11.4 ^
npp_dev_11.4 ^
nvjpeg_11.4 ^
nvjpeg_dev_11.4 ^
nsight_compute_11.4 ^
nsight_nvtx_11.4 ^
nsight_systems_11.4 ^
nsight_vse_11.4 ^
visual_studio_integration_11.4 ^
occupancy_calculator_11.4
```
or PowerShell
```pwsh
cuda_11.4.1_471.41_win10.exe -s `
cudart_11.4 `
cuobjdump_11.4 `
cupti_11.4 `
cuxxfilt_11.4 `
demo_suite_11.4 `
documentation_11.4 `
memcheck_11.4 `
nvcc_11.4 `
nvdisasm_11.4 `
nvml_dev_11.4 `
nvprof_11.4 `
nvprune_11.4 `
nvrtc_11.4 `
nvrtc_dev_11.4 `
nvtx_11.4 `
visual_profiler_11.4 `
sanitizer_11.4 `
thrust_11.4 `
cublas_11.4 `
cublas_dev_11.4 `
cufft_11.4 `
cufft_dev_11.4 `
curand_11.4 `
curand_dev_11.4 `
cusolver_11.4 `
cusolver_dev_11.4 `
cusparse_11.4 `
cusparse_dev_11.4 `
npp_11.4 `
npp_dev_11.4 `
nvjpeg_11.4 `
nvjpeg_dev_11.4 `
nsight_compute_11.4 `
nsight_nvtx_11.4 `
nsight_systems_11.4 `
nsight_vse_11.4 `
visual_studio_integration_11.4 `
occupancy_calculator_11.4
```
