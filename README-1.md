# Ollama on AWS EC2 -- Chatbot Setup

Deploy Ollama on an AWS EC2 Ubuntu instance and connect it to a Python
Streamlit chatbot using the Ollama REST API.

## Architecture

``` text
User Browser
     |
     v
Streamlit Chatbot (Python)
     |
     | HTTP API – Port 11434
     v
AWS EC2 – Ubuntu Linux
     |
     v
Ollama Service
     |
     v
Llama 3.2 Model
```

## 1. Launch AWS EC2

-   Launch an Ubuntu EC2 instance.
-   Recommended starting point: 8 GB RAM (for example, `t3.large`).
-   Allocate sufficient EBS storage for Ubuntu and the model files.

Configure these inbound Security Group rules:

  Port    Protocol   Source    Purpose
  ------- ---------- --------- --------------------------------
  22      TCP        Your IP   SSH access
  11434   TCP        Your IP   Ollama API
  8501    TCP        Your IP   Streamlit UI, if hosted on EC2

**Security:** Do not expose port 11434 to everyone (`0.0.0.0/0`).

## 2. Connect to EC2

``` bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Update Ubuntu:

``` bash
sudo apt update && sudo apt upgrade -y
```

## 3. Install Ollama

``` bash
curl -fsSL https://ollama.com/install.sh | sh
```

Verify installation and service:

``` bash
ollama --version
sudo systemctl status ollama
```

## 4. Configure Ollama for Remote Access

Create a systemd override directory:

``` bash
sudo mkdir -p /etc/systemd/system/ollama.service.d
```

Create the override file:

``` bash
sudo tee /etc/systemd/system/ollama.service.d/override.conf <<'EOF'
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
EOF
```

Reload systemd and restart Ollama:

``` bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Verify the configuration and listening port:

``` bash
sudo systemctl cat ollama
sudo systemctl show ollama --property=Environment
sudo ss -tulnp | grep 11434
```

The listener should show `0.0.0.0:11434`.

## 5. Download an AI Model

Download a lightweight model:

``` bash
ollama pull llama3.2:1b
```

List downloaded models and test the model:

``` bash
ollama list
ollama run llama3.2:1b
```

## 6. Test the Ollama API

Run this on EC2:

``` bash
curl http://localhost:11434/api/tags
```

To test remote access from your laptop:

``` bash
curl http://<EC2-PUBLIC-IP>:11434/api/tags
```

Replace `<EC2-PUBLIC-IP>` with the actual public IPv4 address shown in
the EC2 console.

## 7. Install Python and Create a Virtual Environment

Install Python tools:

``` bash
sudo apt install python3 python3-pip python3-venv -y
```

Go to your project directory:

``` bash
cd ~/Generative-AI
```

Create and activate a virtual environment:

``` bash
python3 -m venv venv
source venv/bin/activate
```

Upgrade pip and install project dependencies:

``` bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Example `requirements.txt`:

``` text
streamlit>=1.36.0
requests>=2.32.0
```

## 8. Configure the Ollama URL in Python

In `app.py`, set the base URL according to where Streamlit runs.

If Streamlit runs on your laptop or another machine:

``` python
OLLAMA_URL = "http://<EC2-PUBLIC-IP>:11434"
```

If Streamlit and Ollama both run on the same EC2 instance:

``` python
OLLAMA_URL = "http://localhost:11434"
```

Use the Ollama chat endpoint `/api/chat` in your application.

**Important:** Use the dotted IPv4 format, such as
`http://54.163.53.58:11434`, not a hyphenated address.

## 9. Run Streamlit

If Streamlit runs on EC2:

``` bash
streamlit run app.py --server.address 0.0.0.0 --server.port 8501
```

Open the application:

``` text
http://<EC2-PUBLIC-IP>:8501
```

Allow inbound TCP port 8501 from your IP in the EC2 Security Group.

If Streamlit runs on your laptop, start it locally instead. In that
setup, EC2 only needs port 11434 accessible from your laptop.

## 10. Useful Commands

  Command                                  Purpose
  ---------------------------------------- ---------------------------
  `ollama --version`                       Check Ollama version
  `ollama list`                            List downloaded models
  `ollama pull llama3.2:1b`                Download a model
  `ollama run llama3.2:1b`                 Run a model interactively
  `sudo systemctl status ollama`           Check Ollama service
  `sudo systemctl restart ollama`          Restart Ollama
  `sudo systemctl stop ollama`             Stop Ollama
  `sudo journalctl -u ollama -f`           Follow Ollama logs
  `sudo ss -tulnp \| grep 11434`           Check API listening port
  `curl http://localhost:11434/api/tags`   Test local Ollama API

## Troubleshooting

-   **Connection refused:** Check that Ollama is running and listening
    on port 11434.
-   **Connection timeout:** Check the EC2 Security Group and network
    access.
-   **Name resolution error:** Verify the EC2 public IPv4 address; use
    dots, not hyphens.
-   **Model not found:** Download it with `ollama pull <model-name>`.
-   **Python package error:** Activate the virtual environment and run
    `pip install -r requirements.txt`.

## Final Result

-   Ollama installed and running on AWS EC2 Ubuntu.
-   Llama 3.2 model downloaded.
-   Ollama API configured for remote access.
-   Python virtual environment created.
-   Streamlit chatbot connected to Ollama through its REST API.

## Security Note

Ollama's API does not provide built-in authentication. Restrict port
11434 to trusted IP addresses. For production use, put Ollama behind an
authenticated HTTPS reverse proxy or a VPN.
