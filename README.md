Tera Term

A powerful, open-source terminal emulator and SSH client for Windows.
Tera Term is a reliable, lightweight communication program that supports multiple connection protocols, advanced scripting, and extensive customization. Originally created by Takashi Teranishi, it remains an essential tool for network engineers, embedded developers, and system administrators.

Key Features

• Multi-Protocol Support: Connect seamlessly via SSH (SSH1 & SSH2), Telnet, Serial Port (COM), and named pipes.
• Built-in Automation (TTL): Automate repetitive tasks, device provisioning, and automated testing using the native Tera Term Language (TTL) macro engine.
• Terminal Emulation: Full support for DEC VT100 through VT382, as well as TEK4010 graphics emulation.
• File Transfers: Built-in support for standard transfer protocols including Kermit, XMODEM, YMODEM, ZMODEM, B-PLUS, and Quick-VAN.
• Character Encoding: Comprehensive UTF-8 support alongside legacy encodings (Japanese, Korean, Russian, and European character sets).
• Customizable Interface: Configure fonts, color schemes, transparency, keyboard shortcuts, and window layouts via TERATERM.INI.
• IPv6 Ready: Full compatibility with modern IPv6 network environments.

Supported Protocols & Connections


Protocol	Description	Common Use Cases
SSH2 / SSH1
	Encrypted remote shell and port forwarding	Linux/Unix server administration, secure tunneling
Serial (COM)
	Direct hardware UART/RS-232 communication	Embedded systems, routers, switches, microcontrollers
Telnet
	Unencrypted TCP/IP terminal connection	Legacy network hardware, local lab environments
Named Pipe
	Inter-process communication on Windows	Virtual machine serial consoles (VMware, VirtualBox)


Quick Start


1. Installation

1. Download the latest Windows installer or portable archive.
2. Run the setup wizard and select your preferred components (such as TTSSH for SSH support and LogMeTT / TeraTerm Menu utilities).
3. Launch Tera Term from the Start Menu or desktop shortcut.

2. Establishing a Connection

• For SSH/Telnet: Select TCP/IP, enter the target Host IP address or hostname, choose the service (SSH or Telnet), and click OK.
• For Serial Devices: Select Serial, pick the active Port (e.g., COM3) from the dropdown menu, and click OK. Configure baud rate and parity under Setup -> Serial port....

Automation with Tera Term Macros (TTL)

Tera Term includes its own scripting language (.ttl files) to automate logins, send commands, and log outputs.

Example Macro (auto_login.ttl)

ttl
; Connect to a remote host via SSH
connect '192.168.1.10:22 /ssh /2 /auth=password /user=admin /passwd=secret'

; Wait for the shell prompt
wait '$' '#'

; Execute diagnostic commands
sendln 'uname -a'
wait '$' '#'
sendln 'uptime'

; End macro execution
end
Use code with caution.
To run a macro, navigate to Control -> Macro in the top menu bar and select your .ttl script.

Configuration & Logging

• Configuration File: All visual, keyboard, and connection preferences are stored in TERATERM.INI. You can back up or share this file across machines to replicate your exact setup.
• Session Logging: Record terminal sessions automatically or manually via File -> Log..., with options to include timestamps and binary output.

License

Tera Term is distributed under the Modified BSD License (3-Clause BSD License), allowing free use, modification, and distribution for both personal and commercial projects.
