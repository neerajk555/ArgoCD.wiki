## Prerequisites
- Ubuntu operating system (any recent version)
- Terminal access
- Sudo privileges

## Step-by-Step Installation

### 1. Update Package Repository
First, update your package repository to ensure you get the latest version:
```bash
sudo apt update
```

### 2. Install Git
Install Git using the apt package manager:
```bash
sudo apt install git -y
```

### 3. Verify Installation
After installation is complete, verify that Git was installed correctly:
```bash
git --version
```
You should see output similar to: `git version 2.x.x`

### 4. Configure Git
Configure your Git identity with your name and email:
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 5. Verify Configuration
Check your configuration settings:
```bash
git config --list
```

## Optional Configuration Steps

### 6. Set Default Branch Name
Set the default branch name for new repositories (recommended):
```bash
git config --global init.defaultBranch main
```

### 7. Configure Default Text Editor
Set your preferred text editor (example using nano):
```bash
git config --global core.editor nano
```

## Troubleshooting

If you encounter any issues:

1. Ensure you have proper permissions:
```bash
sudo chown -R $USER:$USER ~/.git
```

2. If git command not found, try reinstalling:
```bash
sudo apt remove git
sudo apt install git
```

## Verification Exercise

1. Create a test repository:
```bash
mkdir git-test
cd git-test
git init
```

2. Check repository status:
```bash
git status
```

You should see output indicating you're in a new Git repository.

## Additional Resources

- [Official Git Documentation](https://git-scm.com/doc)
- [Git Book](https://git-scm.com/book/en/v2)
- [GitHub Git Cheat Sheet](https://training.github.com/downloads/github-git-cheat-sheet/)
