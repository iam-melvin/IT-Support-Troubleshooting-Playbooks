# IT-Support-Troubleshooting-Playbooks
Structured troubleshooting guides for real-world IT support scenarios.
# IT Support Troubleshooting Playbooks

## 📌 Overview
This repository contains structured troubleshooting guides for common IT support issues. 

The goal is to document problems using a systematic, repeatable methodology that can be applied in real-world enterprise environments.

# 🔧 Troubleshooting Methodology Used

1. Identify Symptoms
2. Gather Information
3. Identify Possible Causes
4. Test Hypotheses
5. Apply Fix
6. Verify Resolution
7. Document & Prevent Recurrence

# 🖥 1. External Hard Drive Shows Empty but Not Empty

## Symptoms
- Drive opens but shows no files found or drive empty
- Disk space allocation indicates used storage

## Possible Causes
- Hidden files
- Corrupted file system
- Virus infection
- Damaged partition table

## Step-by-Step Fix

### Step 1: Enable Hidden Files
- Open File Explorer
- Click View → Show → Hidden Items

### Step 2: Run CHKDSK
Open Command Prompt as Administrator:

```
chkdsk E: /f
```

(Replace E with drive letter)

### Step 3: Scan for Malware
Run Windows Defender full scan.

### Step 4: Use Data Recovery Tool (If Necessary)


## Prevention Tips
- Always eject safely and properly
- Avoid sudden power removal
- Maintain antivirus protection
- Regular backups


# 🔥 2. Laptop Overheating

## Symptoms
- Fan running constantly
- System shutdown
- Lagging performance

## Possible Causes
- Dust buildup
- Poor ventilation
- High CPU usage
- Failing thermal paste

## Fix Steps
1. Clean air vents
2. Check Task Manager for heavy processes
3. Update drivers
4. Replace thermal paste (This is advanced and should be left for a professional to handle)


# 🖥 3. Keyboard Not Working in Windows
## Symptoms
- Keyboard does not respond in windows
- Keyboard works in BIOS or external OS(like LInux boot USB)
- Device manager may show warning icons
  
## Possible Causes
- Corrupted keyboard driver
- Windows update conflict
- Disabled keyboard service
- Hardware driver mismatch


## Fix Steps
1. Restart Windows. (This is simple but often very effective)
2. Check Device Manager
   -Press Window + X.
   -Open Device Manager
   -Expand Keyboards
   -Look for warning icons
3. Reinstall Keyboard Driver
  -Right-click keyboard device
   -Select Uninstall device 
    -Restart the computer
   Windows will reinstall the driver automatically.
4. Run Windows Troubleshooter
Settings → Update & Security → Troubleshoot → Keyboard
5. Check for Windows Updates
Sometimes driver fixes are included.

## Prevention Tips
- Keep drivers updated
- Avoid sudden power removal or forced shutdown during updates.

More playbooks will be added to this repository weekly
