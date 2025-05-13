# Training with YOLOv8: Complete Guide

## 1. Install PyTorch with CUDA Support

To leverage GPU acceleration for training, you **must install PyTorch with CUDA support** inside your virtual environment.

- **Check your CUDA version:**  
  If you have an NVIDIA GPU, you can check your CUDA version with:
  ```sh
  nvidia-smi
  ```

- **If you do not have CUDA Toolkit installed:**
  Download and install it from [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit-archive).

- **Install the correct PyTorch version:**
  - Go to https://pytorch.org/get-started/locally/ and select your OS, Python version, and CUDA version.
  - For example, for CUDA 12.1:
    ```sh
    pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
    ```
    (Replace `cu121` with your CUDA version if different.)

- **Verify CUDA support in Python:**
  ```python
  import torch
  print(torch.cuda.is_available())
  print(torch.version.cuda)
  print(torch.cuda.device_count())
  ```
  You should see `True`, your CUDA version, and your GPU count.

## 2. Logging Options: TensorBoard Integration

During the requirements installation step in the main menu, you can choose to install logging extras (such as tensorboard, wandb, or mlflow).

If you select the logging extra, TensorBoard will be installed and enabled for logging your training runs.

## 3. Running Training

1. Activate your environment and launch the main menu (using the activation script or post_activate.bat/.sh).
2. Select the "Train" option from the menu.
3. Fill in the training configuration form (dataset path, model, epochs, batch size, etc.).
4. Start the training process.

## 4. Monitoring Training with TensorBoard

After training starts, you can monitor logs and metrics in real time using TensorBoard.

1. Open a secondary terminal/command prompt.
2. Activate the same environment if needed.
3. Run the following command (replace `{number}` with your actual run number or leave as `train` to see all):
   ```sh
   tensorboard --logdir venvs/wv-venv_yolov8/runs/train
   ```
4. Open the provided URL (usually http://localhost:6006) in your browser to view live training metrics, graphs, and more.

## 5. Example Workflow

1. Clone the repository and Ultralytics into `third_party`.
2. Run the setup script to create environments and directories.
3. Activate the YOLOv8 environment using the activation script.
4. From the main menu, choose "Install Requirements" and select any extras you want (including logging for TensorBoard).
5. After requirements are installed, exit to the environment prompt.
6. Install Ultralytics:
   ```sh
   pip install ultralytics
   ```
7. Re-enter the main menu using the post-activation script (`post_activate.bat` or `post_activate.sh`).
8. Choose "Train" and configure your training.
9. While training is running, open a second terminal and run TensorBoard as described above.

## 6. Notes

- The main menu and environment logic are defined in `config.json` and managed by the setup scripts.
- Each environment is set up to launch its own `main.py` for easy workflow management.
- You can always re-run the activation or post-activation scripts to return to the main menu or switch environments.
- For advanced logging, select the appropriate extras during requirements installation.