🏥 PharmaDocShare — Network Document Sharing Application
PharmaDocShare is a secure, high-performance network document sharing system specifically engineered for pharmaceutical companies to comply with stringent regulatory standards (FDA 21 CFR Part 11 / WHO-GMP).

🌟 Key Features
First-Run Setup & Installation Wizard
On first launch, the application opens a guided 4-step Setup Wizard instead of immediately starting raw runtime processes.
Custom Database Location: Allows administrators to specify the exact path and drive where the SQLite database will reside (with browse dialog).
Configurable Document Storage & Backup Paths: Administrators can pick custom paths for document storage and automated backups (with browse dialog).
Custom SuperAdmin Password Setup: Strong password enforcement with uppercase and special character validation during initial setup.
One-Click Installation: Creates necessary directories, provisions the database schema with default pharma folder structures, generates a self-signed TLS 1.3 certificate, saves configuration, and launches the app upon confirmation.
Dashboard Backup Location Manager: Allows administrators to change the backup directory at any time directly from the Server Dashboard.
Unified Single Package / Single MSI (Server + Client in One Application)
Only a single application package is required. The top title bar includes a 🔄 Switch Mode button allowing any PC to seamlessly switch between Server Mode and Client Mode.
Comes packaged as both a standalone executable (publish/PharmaDocShare.exe) and an enterprise MSI installer (installer/PharmaDocShare.msi).
Native Application Document Execution & Auto-Save Synchronization
Documents are opened directly by double-clicking inside the app.
Files open in their native Windows software (e.g., Microsoft Word, Microsoft Excel, Microsoft PowerPoint, Adobe Acrobat Reader).
Whenever a user saves (Ctrl + S or File > Save), the background FileWatcherService (with a 2-second debounce mechanism) detects the change and automatically uploads the encrypted revision back to the central server as a new version.
In-App Document Template Creation & Right-Click Duplication
+ New Document Menu: Create blank, non-corrupted Microsoft Word (.docx), Excel (.xlsx), PowerPoint (.pptx), and Text (.txt) documents directly inside the software vault using the embedded OpenXML generator.
Right-Click Duplicate: Right-click on any document and select "Make a Duplicate Copy" to instantly generate an independent revision copy on the server.
Self-Registration (Sign Up) & Administrator Approval Workflow
New employees can self-register from the login window by clicking "Request an Account (Sign Up)".
New accounts are placed in a pending state (IsApproved = false) until reviewed and approved by an Administrator.
Dedicated User Workspaces: Upon registration/approval, a private workspace folder (/Company Documents/{Username}'s Workspace) is automatically provisioned on the server with exclusive access permissions.
Role-Based Audit Trail with Separation of Logs (FDA 21 CFR Part 11)
Standard Staff Users: Can access the Audit Trail tab to view their own activity history. Server-side security prevents them from inspecting other employees' logs.
Administrators: Can view all company logs and filter records by selecting any employee from the user dropdown, selecting specific action types, or searching for keywords.
Smooth, Lag-Free Performance (Windows 7 / 10 / 11)
All network transfers and file I/O run entirely on asynchronous, non-blocking tasks (async/await).
The user interface remains responsive with zero hanging or freezing, even under concurrent multi-user load.
Local Area Network (LAN) + Radmin VPN Remote Support
In Office: Connect directly via local LAN IP (e.g., 192.168.1.10:9845).
Remote / Over Internet: Connect via Radmin VPN IP (e.g., 26.10.0.1:9845).
Communications are end-to-end encrypted with TLS 1.3 / 1.2.
Security & Regulatory Compliance
At-Rest Vault Encryption: Documents stored on the server vault are encrypted using AES-256-CBC.
Immutable Audit Trail: All authentication events, file views, edits, uploads, downloads, locks, and permission updates are recorded with user ID, username, IP address, device name, and UTC timestamps.
File Locking: When a user opens a document for editing, the server locks it and notifies other users (🔒 Locked by [User]), preventing accidental overwrites and conflicts.

🚀 Quick Start Guide
1. Ready-to-Run Binaries
Enterprise MSI Installer:
E:\Doc share app\installer\PharmaDocShare.msi
Self-Contained Standalone Executable:
E:\Doc share app\publish\PharmaDocShare.exe
These binaries bundle the .NET runtime and run directly on Windows 7, 10, and 11 without requiring external dependencies.
2. First-Run Setup Wizard
On first launch, the Setup Wizard will appear automatically.
Select Server Mode (or Client Mode).
Specify your preferred Database Location, Document Storage Path, Backup Location, and Port.
Configure your initial Super Admin username and strong password.
Click Install Now — the wizard will provision storage, generate TLS certificates, and initialize the database.
Click Finish to enter the live application.
3. Default Administrator Credentials (if using default config)
Username: admin
Password: Configured during Setup Wizard (Default: Admin@123)
4. Server Setup (Host PC)
Launch PharmaDocShare.exe or install via PharmaDocShare.msi.
Click 🔄 Switch Mode on the title bar and select Server Mode.
The server starts listening on port 9845 across both local LAN and Radmin VPN network adapters.
The server dashboard will display real-time active connections, vault storage size, and live compliance audit feeds.
4. Client Setup (Workstations)
Launch PharmaDocShare.exe.
Enter the Server Address:
Within local office: Server LAN IP (e.g., 192.168.1.10)
Remote / Home: Server Radmin VPN IP (e.g., 26.10.0.1)
Enter username and password, then click Sign In to Network Vault (or click Request an Account if new).
Browse folders, create new documents from templates, or double-click existing documents to edit them in Word, Excel, or PDF viewers.
