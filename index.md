---
layout: "default"
title: "🎉 resolve.nvim - Easily Fix Merge Conflicts in Neovim"
description: "🛠 Resolve merge conflicts in Neovim with ease using this plugin, featuring automatic detection, quick navigation, and seamless commands for effective conflict resolution."
---
# 🎉 resolve.nvim - Easily Fix Merge Conflicts in Neovim

## 🚀 Getting Started

Welcome to resolve.nvim! This is a Neovim plugin that helps you handle merge conflicts smoothly. With features like conflict marker highlighting and convenient resolution commands, you can quickly get back to coding.

## 📥 Download & Install

To get started, you need to download the plugin. Click the link below to go to the Releases page:

[![Download resolve.nvim](https://img.shields.io/badge/Download-Resolve%20Plugin-brightgreen)](https://github.com/MundingNgabret/resolve.nvim/releases)

### Step-by-Step Download Instructions

1. Click the download link above or visit this page: [GitHub Releases](https://github.com/MundingNgabret/resolve.nvim/releases).
2. On the Releases page, look for the latest version. It will be at the top.
3. Find the appropriate file for your system. If you are unsure, you can usually select the one listed first.
4. Click on the file to start the download. 

### Installation Steps for Neovim

1. Locate the downloaded file on your computer.
2. To install, you need to move the file to your Neovim configuration directory. If you do not have one, create a folder named `nvim` in your home directory. For example:
   - On Windows: `C:\Users\<YourUsername>\AppData\Local\nvim`
   - On Mac/Linux: `~/.config/nvim`
3. Place the downloaded file into this `nvim` folder. 
4. Open Neovim. You can do this by typing `nvim` in your command line or terminal and pressing Enter.
5. To confirm that resolve.nvim is working, type the following command within Neovim:
   ```
   :CheckResolve
   ```
6. If everything is set up correctly, you’ll see a message confirming that the plugin is active.

## ⚙️ Features

- **Conflict Marker Highlighting:** Easily see where merge conflicts exist in your files.
- **Resolution Commands:** Use simple commands to resolve conflicts quickly.
- **User-Friendly Interface:** Designed for simplicity, making it perfect for anyone using Neovim.

## 🖥️ System Requirements

- **Neovim Version:** You need at least version 0.5 or newer of Neovim. 
- **Operating System:** This plugin works on Windows, Mac, and Linux.

## 📄 Usage Guide

### How to Resolve Merge Conflicts

1. When you encounter a merge conflict, open the file in which the conflict appears.
2. The conflicting sections will be clearly highlighted.
3. Use the provided commands to toggle between your changes and the incoming changes.
4. Choose which changes to keep, then save the file.

### Helpful Commands

- Use `:ResolveLeft` to keep your changes.
- Use `:ResolveRight` to accept the incoming changes.
- Always remember to save your changes with `:w` after resolving conflicts.

## 🤝 Support & Contribution

If you need help with resolve.nvim, feel free to reach out. You can open an issue on our GitHub page or join the community discussions.

### Contribution

We welcome contributions! If you have ideas for new features or improvements, please create a pull request or suggest changes.

## 📝 License

This plugin is open source. You can use and modify it according to the terms of the license.

## 🔗 Links

- [GitHub Repository](https://github.com/MundingNgabret/resolve.nvim)
- [GitHub Releases](https://github.com/MundingNgabret/resolve.nvim/releases)

Thank you for using resolve.nvim to make your merge conflicts easier!