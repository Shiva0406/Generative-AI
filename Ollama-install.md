Update EC2 Linux
sudo apt update -y
sudo apt upgrade -y
sudo apt install curl wget git -y


Install Ollama on EC2
curl -fsSL https://ollama.com/install.sh | sh


Verify:
ollama --version


Check service:
sudo systemctl status ollama


Enable automatic startup:
sudo systemctl enable ollama


Configure Ollama to accept external connections
Important step
By default, Ollama listens only on 127.0.0.1:11434.

We need to change this to 0.0.0.0:11434.

Run:
sudo systemctl edit ollama


An editor will open.

Add:
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"


Save and exit.

If you are using nano:
- CTRL + O → Save
- Enter
- CTRL + X → Exit
Reload systemd:
sudo systemctl daemon-reload


Restart Ollama:
sudo systemctl restart ollama


This configuration follows Ollama's Linux service configuration guidance. 
GitHub+1

Verify the listening address
Run:
sudo ss -tulnp | grep 11434


Expected output should contain:
0.0.0.0:11434


Meaning:
Address	Meaning
127.0.0.1:11434	Only EC2 itself can access
0.0.0.0:11434	Other network devices can connect
