Wallchemy can be installed on Linux, macOS, and Windows systems. Choose the method appropriate for your operating system below.

### Linux/macOS Installation

#### Method 1: Using install script (recommended)
```sh
curl -sSL https://raw.githubusercontent.com/davenicholson-xyz/wallchemy/main/install.sh | bash
```

#### Method 2: Manual installation

Visit the [releases page](https://github.com/davenicholson-xyz/wallchemy/releases) and download the appropriate binary for your system

Make the binary executable:

```sh
chmod +x wallchemy
sudo mv wallchemy /usr/local/bin/
```

After installation, verify it works by running: `wallchemy --version`

### Windows Installation

#### Method 1: Using install script (recommended)

Run in PowerShell as Administrator:

```powershell
irm https://raw.githubusercontent.com/davenicholson-xyz/wallchemy/main/install.ps1 | iex
```

#### Method 2: Manual installation

Visit the [releases page](https://github.com/davenicholson-xyz/wallchemy/releases) and download the appropriate .exe file

After installation, verify it works by running in PowerShell: `wallchemy --version`


## Troubleshooting

### Common Issues

#### macOS

You may have permission issues running unsigned apps. If this is the case run the following command to allow wallchemy to run.

```sh
xattr -d com.apple.quarantine wallmancy
```

## Updating

To update Wallchemy, simply run the installation script again. It will automatically detect and replace any existing version.

#### Need Help?
If you encounter any issues during installation, please [open an issue](https://github.com/davenicholson-xyz/wallchemy/issues) on GitHub with details about your system and the error message.

