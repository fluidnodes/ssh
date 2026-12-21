🔐 Secure SSH FIXER

A Simple Bash Script to Configure and Fix SSH Login Settings on Linux Servers.

Secure SSH FIXER is a lightweight Bash utility designed to automatically update SSH server configuration, enable password-based authentication, configure root login, and restart the SSH service.

✨ Features
🔐 Enables SSH password authentication.
👑 Enables root login through SSH.
🔑 Disables public key authentication.
🛡️ Disables X11 forwarding.
🌐 Configures TCP forwarding.
📂 Configures the SFTP subsystem.
⚙️ Automatically updates /etc/ssh/sshd_config.
🔄 Restarts the SSH service.
🔑 Provides an option to set the root password.
🎨 Colorful terminal interface.
📋 Requirements
Linux operating system
Bash shell
OpenSSH server installed
Root or sudo privileges
systemd or compatible service manager
🚀 Installation

Clone the repository:

bash
git clone https://github.com/ArainCloud07/ssh


Navigate into the project directory:

bash
cd SSH-FIXER


Give execution permission:

bash
chmod +x ssh-fixer.sh


Run the script:

bash
sudo ./ssh-fixer.sh

⚙️ SSH Configuration

The script applies the following SSH settings:

Configuration	Value
PasswordAuthentication	yes
PermitRootLogin	yes
PubkeyAuthentication	no
ChallengeResponseAuthentication	no
UsePAM	yes
X11Forwarding	no
AllowTcpForwarding	yes

It also configures the SFTP subsystem.

🔑 Root Password Setup

After updating the SSH configuration, the script prompts you to set a root password using:

bash
sudo passwd root

⚠️ Security Warning

This tool enables root password authentication over SSH and disables public key authentication.

This can significantly increase the risk of unauthorized access, brute-force attacks, and server compromise.

Recommended precautions:

Use only in isolated testing environments.
Never expose root password SSH login to the public internet.
Prefer SSH public key authentication.
Keep root SSH login disabled on production servers.
Maintain an existing SSH session while testing configuration changes.
Validate configuration before restarting SSH:
bash
sudo sshd -t

🖥️ Supported Systems

Designed for Linux distributions using OpenSSH, including:

Ubuntu
Debian
Kali Linux
Linux Mint
Other compatible distributions

Note: SSH service names and SFTP server paths may differ between distributions.

📌 Disclaimer

This project is provided for educational and authorized system administration purposes only.

The author is not responsible for security incidents, unauthorized access, data loss, or system damage resulting from the use or modification of this script.

Use responsibly and only on systems you own or have permission to administer.

⭐ Support

If you find this project useful, consider giving it a star on GitHub.

Made with ❤️ for Linux System Administration.
