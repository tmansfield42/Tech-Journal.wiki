# How to configure github on a computer to pull/push/commit to a repo



### Install Git

```sudo apt install git```

### Download repo to computer
```git clone https://github.com/YourRepoHere/```

### Configure git so you can edit repo
```
git config --global user.name "username"
git config --global user.email "your.email@example.com"
```
if you want to authenticate through browser try this:
```
sudo apt install gh
gh auth login
gh auth setup-git

```

### Basic git commands

```git pull```

```git add .```

```git commit -m "input message here"```

```git push```