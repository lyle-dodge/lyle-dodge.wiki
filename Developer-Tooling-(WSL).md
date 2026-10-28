Tooling Home Pages

- [Visual Studio Code](https://code.visualstudio.com/download)
- [GitHub Copilot App](https://github.com/github/app)
- [Docker Engine](https://docs.docker.com/engine/install/ubuntu/)

Tooling Bash Scripts

```bash
# Update Ubuntu
sudo apt update -y && sudo apt upgrade -y && sudo apt dist-upgrade -y && sudo apt autoremove -y && sudo apt auto-clean -y
```

```bash
# Homebrew - don't forget commands at end to run
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

```bash
# Node.js
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.4/install.sh | bash
# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"
# Download and install Node.js:
nvm install 25
# Verify the Node.js version:
node -v # Should print "v25.9.0".
# Verify npm version:
npm -v # Should print "11.12.1".
```



```bash
# Azure CLI + AZD + Aspire
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
curl -fsSL https://aka.ms/install-azd.sh | bash
curl -sSL https://aspire.dev/install.sh | bash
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
# GitHub CLI - from https://cli.github.com/
(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
	&& sudo mkdir -p -m 755 /etc/apt/keyrings \
	&& out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
	&& cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
	&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
	&& sudo mkdir -p -m 755 /etc/apt/sources.list.d \
	&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
	&& sudo apt update \
	&& sudo apt install gh -y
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
wget https://dl.google.com/go/go1.27.3.linux-amd64.tar.gz -O go1.27.3.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.27.3.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
go version
rm go1.27.3.linux-amd64.tar.gz
```

```bash
# Kubectx
sudo apt-get install kubectx
```

```bash
# k9s
wget https://github.com/derailed/k9s/releases/latest/download/k9s_linux_amd64.deb
sudo apt install ./k9s_linux_amd64.deb
rm ./k9s_linux_amd64.deb
```

```bash
# lazyazure
brew install matsest/tap/lazyazure
```

```tilt
# Tilt
curl -fsSL https://raw.githubusercontent.com/tilt-dev/tilt/master/scripts/install.sh | bash
```