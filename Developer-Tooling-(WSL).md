Tooling Home Pages

- [Homebrew](https://brew.sh/)
- [Node.js](https://nodejs.org/en/download)
- [Docker Engine](https://docs.docker.com/engine/install/ubuntu/)
- [lazyazure](https://github.com/matsest/lazyazure)

Tooling Bash Scripts

```bash
# Update Ubuntu
sudo apt update -y && sudo apt upgrade -y && sudo apt dist-upgrade -y && sudo apt autoremove -y && sudo apt auto-clean -y
```

```bash
# Azure CLI + AZD
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
curl -fsSL https://aka.ms/install-azd.sh | bash
```

```bash
# .NET + Microsoft Agent Framework
sudo apt-get update && sudo apt-get install -y dotnet-sdk-10.0
dotnet add package Microsoft.Agents.AI
```

```bash
# GitHub Copilot
npm install -g @github/copilot
```

```bash
# Claude Code
curl -fsSL https://claude.ai/install.sh | bash
```

```bash
# Python 3
sudo apt-get install python3-full python3-pip -y
```

```bash
# Update all npm packages
npm install -g npm@latest
```

```bash
# Golang
wget https://dl.google.com/go/go1.26.2.linux-amd64.tar.gz -O go1.26.2.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.26.2.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
go version
rm go1.26.2.linux-amd64.tar.gz
```
