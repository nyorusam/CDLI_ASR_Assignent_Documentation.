# 🚀 Win + Git Bash: End-to-End Modal + HF + Whisper ASR Workflow

This guide walks you from **cloning repos** → **venv setup** → **Hugging Face secret** → **Modal CLI** → **Whisper ASR deploy & test** → **Modal Tooling kernel** → **Nairobi Innovation Sprint** datasets, eval, inference.

---

## 🔑 Conventions & Placeholders

- Replace:
  - `YOUR_GH_USERNAME`, `YOUR_REPO`, `YOUR_BRANCH`, `YOUR_MODAL_APP.py`, `YOUR_FUNCTION`, etc.
  - `hf_xxx...` with your **Hugging Face access token**.
- Use **PowerShell blocks** if working in Windows Terminal / VS Code’s default shell.
- Use **Git Bash blocks** if running inside *Git Bash*.

---

## 0) 📦 Prerequisites

- Python 3.10+ installed (you have 3.13).
- Git for Windows installed.
- GitHub account with repo access.
- Hugging Face account + token (`read` + optionally `write`).
- Modal account.

---

## 1) Clone the first project (Voice on Modal)

**Git Bash**

```bash
cd ~/Desktop/CDLI
git clone git@github.com:YOUR_GH_USERNAME/voiceai_on_modal.git
cd voiceai_on_modal
```

**PowerShell**

```powershell
cd $env:USERPROFILE\Desktop\CDLI
git clone git@github.com:YOUR_GH_USERNAME/voiceai_on_modal.git
cd voiceai_on_modal
```

---

## 2) Create & activate a Python virtual environment

**PowerShell**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install --upgrade pip wheel
pip install -r requirements.txt
```

**Git Bash**

```bash
python -m venv venv
source venv/Scripts/activate
pip install --upgrade pip wheel
pip install -r requirements.txt
```

---

## 3) Install Modal CLI

```bash
pip install -U modal
modal --version
modal setup
```

---

## 4) Set your Hugging Face token

### Local login
```bash
pip install -U huggingface_hub
huggingface-cli login   # paste hf_xxx...
```

### Environment variable

**PowerShell**

```powershell
$env:HUGGINGFACE_HUB_TOKEN = "hf_xxxxxxxxxxxxxxxxxx"
```

**Git Bash**

```bash
export HUGGINGFACE_HUB_TOKEN="hf_xxxxxxxxxxxxxxxxxx"
```

### Modal secret
```bash
modal secret create hf-token --from-env HUGGINGFACE_HUB_TOKEN
```

---

## 5) Run "Voice on Modal"

```bash
modal run YOUR_MODAL_APP.py::YOUR_FUNCTION
modal deploy YOUR_MODAL_APP.py
```

---

## 6) Deploy Whisper ASR & test

```bash
modal deploy whisper_asr.py
```

After deploy, test:
```bash
curl -X POST -F "file=@sample.wav" https://YOUR-SUBDOMAIN--whisper-asr.modal.run/transcribe
```

---

## 7) Clone the Modal Tooling project

**PowerShell**

```powershell
cd $env:USERPROFILE\Desktop\CDLI
git clone git@github.com:YOUR_GH_USERNAME/modal-tooling.git
cd modal-tooling
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -U pip wheel
pip install -r requirements.txt
python start_jupyter_kernel.py
```

**Git Bash**

```bash
cd ~/Desktop/CDLI
git clone git@github.com:YOUR_GH_USERNAME/modal-tooling.git
cd modal-tooling
python -m venv venv
source venv/Scripts/activate
pip install -U pip wheel
pip install -r requirements.txt
python start_jupyter_kernel.py
```

---

## 8) Test Modal Tooling endpoints

```bash
curl https://YOUR-SUBDOMAIN--tooling.modal.run/health
curl -X POST -H "Content-Type: application/json" -d '{"op":"ping"}' https://YOUR-SUBDOMAIN--tooling.modal.run/ops
```

---

## 9) Clone the Nairobi Innovation Sprint project

**PowerShell**

```powershell
cd $env:USERPROFILE\Desktop\CDLI
git clone git@github.com:YOUR_GH_USERNAME/nairobi_innovation_sprint.git
cd nairobi_innovation_sprint
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -U pip wheel
pip install -r requirements.txt
```

**Git Bash**

```bash
cd ~/Desktop/CDLI
git clone git@github.com:YOUR_GH_USERNAME/nairobi_innovation_sprint.git
cd nairobi_innovation_sprint
python -m venv venv
source venv/Scripts/activate
pip install -U pip wheel
pip install -r requirements.txt
```

---

## 10) Connect to Modal Jupyter kernel

If `start_jupyter_kernel.py` outputs a JSON path (e.g., `kernel-abc123.json`), use VS Code:

1. **Ctrl+Shift+P** → **Jupyter: Specify Jupyter server** → **Existing** → paste path/URL.

If it outputs a direct URL, paste that instead.

---

## 11) Datasets → Evaluation → Inference

```bash
python scripts/load_datasets.py
python scripts/evaluate.py --model whisper-medium --dataset data/val_manifest.json
python scripts/infer.py --model whisper-medium --input data/test_audio --out results/
```

---

## 12) 🛠️ Troubleshooting

### Common Issues

- **`source: command not found` in PowerShell** → use `.\venv\Scripts\Activate.ps1`.

- **`modal: command not found`** → open new terminal, or reload PATH:

```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + `
            [System.Environment]::GetEnvironmentVariable("Path","User")
```

### Check tools:

```bash
where python
where pip
where git
where modal
```

### PowerShell execution policy:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

---

## 13) Quick Cheat-Sheet

### PowerShell

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install -U modal huggingface_hub
modal setup
$env:HUGGINGFACE_HUB_TOKEN = "hf_xxx"
modal secret create hf-token --from-env HUGGINGFACE_HUB_TOKEN
modal run YOUR_MODAL_APP.py::YOUR_FUNCTION
modal deploy whisper_asr.py
```

### Git Bash

```bash
python -m venv venv
source venv/Scripts/activate
pip install -r requirements.txt
pip install -U modal huggingface_hub
modal setup
export HUGGINGFACE_HUB_TOKEN="hf_xxx"
modal secret create hf-token --from-env HUGGINGFACE_HUB_TOKEN
modal run YOUR_MODAL_APP.py::YOUR_FUNCTION
modal deploy whisper_asr.py
```