# Windows 10/11 Offline Account Installation via Audit Mode

A comprehensive guide for installing Windows 10 or 11 with a local (offline) account using Audit Mode, effectively nulling the Microsoft account requirement during the Out-of-Box Experience (OOBE).

## 🎯 Overview

This method allows you to:
- Install Windows without a Microsoft account
- Create a local administrator account during installation
- Skip the online account requirement in OOBE
- Maintain full control over your system from the start

## 📋 Prerequisites

Before you begin, ensure you have:

- [ ] Windows 10 or 11 installation media (USB drive or ISO file)
- [ ] Basic familiarity with Windows installation process
- [ ] Administrative privileges during setup

## 🚀 Installation Steps

### Step 1: Enter Audit Mode

1. **Start the installation** process normally until you reach the OOBE screen
2. **At the "Welcome" or "Let's start" screen**, press:
   ```
   Ctrl + Shift + F3
   ```
3. The system will automatically **restart** and enter Audit Mode with the built-in Administrator account

> ⚠️ **Important**: A System Preparation Tool (Sysprep) window will appear automatically. **Do NOT close this window** - minimize it if necessary.

### Step 2: Create Local Account

1. **Open Control Panel**:
   - Press `Win + R`
   - Type `control` and press Enter

2. **Navigate to User Accounts**:
   ```
   User Accounts → User Accounts → Manage another account
   ```

3. **Add new user**:
   - **Windows 10**: Click "Add a new user in PC settings"
   - **Windows 11**: Click "Family & other users"

4. **Configure account**:
   - Select "Add another person to this PC"
   - Choose "I don't have this person's sign-in information"
   - Select "Add a user without a Microsoft account"

5. **Fill in details**:
   - **Username**: Enter your desired username
   - **Password**: Leave blank (or set if preferred)
   - **Security questions**: Must be completed even without password

6. **Set permissions** (optional):
   - Click on the newly created account
   - Set as Administrator if desired

### Step 3: Complete Setup with Sysprep

1. **Return to Sysprep window** (or open `C:\Windows\System32\Sysprep\Sysprep.exe`)

2. **Configure Sysprep options**:
   - ✅ **Enter System Out-of-Box Experience (OOBE)**: Checked
   - ❌ **Generalize**: Unchecked (unless creating system image)
   - **Shutdown Options**: Select "Reboot"

3. **Execute**:
   - Click "OK"
   - System will restart and enter OOBE
   - Complete initial setup - it will skip account creation
   - System will automatically log into your local account

## 📝 Important Notes

- **No Microsoft Account Required**: This method completely bypasses the need for an online Microsoft account
- **Sysprep Window**: Never close the Sysprep window prematurely - this can cause setup issues
- **Generalize Option**: Only enable if you're creating a system image for deployment across multiple devices
- **Security Questions**: Must be completed even when no password is set

## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| Sysprep won't start | Manually run `C:\Windows\System32\Sysprep\Sysprep.exe` |
| Can't access Control Panel | Try `Windows Settings` → `Accounts` instead |
| Setup loops back to OOBE | Ensure Sysprep was configured correctly before clicking OK |


## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request with improvements or additional troubleshooting steps.

**Made with ❤️ for the Windows community**
