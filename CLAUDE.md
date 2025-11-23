# CLAUDE.md - WiFi Wik Repository Guide

## Repository Overview

### Project Purpose
**WiFi Wik** is an educational WiFi security auditing toolkit designed for authorized penetration testing and security research. The repository contains two main tools:

1. **wpa_automator.sh** - Automated WPA/WPA2/WPA3 network auditing tool
2. **generador_diccionarios.sh** - Dictionary generator for password auditing

### Critical Ethical Context
⚠️ **IMPORTANT FOR AI ASSISTANTS**: This is a security research and educational tool with dual-use capabilities.

**When working with this codebase:**
- ✅ ALLOWED: Bug fixes, documentation improvements, code quality enhancements, security hardening
- ✅ ALLOWED: Analysis and explanation of existing functionality
- ❌ FORBIDDEN: Enhancements that increase attack capabilities or evasion techniques
- ❌ FORBIDDEN: Removing safety warnings or ethical disclaimers
- ❌ FORBIDDEN: Adding features that facilitate unauthorized access

**Author's Intent**: Created by "Viking" for cybersecurity education and network security awareness. Must only be used on owned networks or with explicit written authorization.

---

## Codebase Structure

```
wifiwik/
├── wpa_automator.sh              # Main WiFi auditing automation script (164 lines)
├── generador_diccionarios.sh     # Dictionary generator utility (82 lines)
├── README.md                      # Main documentation (Spanish)
├── README GENERADOR DE DICCIONARIOS  # Dictionary tool documentation (Spanish)
└── .git/                          # Git repository metadata
```

### File Descriptions

#### wpa_automator.sh (5.3 KB)
**Purpose**: Comprehensive WiFi security auditing automation with dialog-based UI

**Key Components**:
- **Dependencies Management** (`install_dependencies`): Verifies and installs aircrack-ng, xterm, iw, curl, gzip, hashcat, dialog
- **Project Structure** (`prepare_project_directory`): Creates `~/Downloads/wifi_toolkit/resultados_wifi/`
- **Network Scanning** (`live_scan_networks`): Uses airodump-ng to discover nearby networks
- **Attack Automation** (`perform_attack`): Executes aircrack-ng with dictionary attacks
- **Dictionary Management** (`find_or_download_dictionary`): Auto-downloads rockyou.txt if needed
- **Interactive Menu** (`main_menu`): Dialog-based UI for tool navigation

**Notable Features**:
- Color-coded network strength indicators (GREEN: >-30dBm, ORANGE: >-50dBm, YELLOW: >-70dBm, RED: <-70dBm)
- Automatic wireless interface detection using `iw dev`
- Xterm-based parallel execution for scanning and attacks
- Automatic error logging to `airodump_error.log`

#### generador_diccionarios.sh (2.2 KB)
**Purpose**: Interactive dictionary generation for password auditing

**Options**:
1. **Crunch**: Generate custom dictionaries with specified length and character sets
2. **CUPP**: Social engineering-based personalized dictionary creation
3. **Rockyou.txt**: Download and prepare the standard rockyou wordlist
4. **Exit**: Clean termination

**Dependencies**: crunch, cupp, wordlists package (auto-installs if missing)

---

## Development Environment

### Platform Requirements
- **Operating System**: Linux (Kali Linux recommended)
- **Privileges**: Root/sudo access required
- **Hardware**: WiFi adapter with monitor mode support

### Dependencies

#### wpa_automator.sh Dependencies
```bash
aircrack-ng  # WiFi security auditing suite
xterm        # Terminal emulator for parallel processes
iw           # Wireless interface configuration
curl         # File downloads
gzip         # Archive extraction
hashcat      # Advanced password recovery
dialog       # Text-based UI framework
```

#### generador_diccionarios.sh Dependencies
```bash
crunch       # Dictionary generator
cupp         # Social engineering wordlist tool
wordlists    # Standard wordlist package (contains rockyou.txt)
```

### Installation Verification
Both scripts auto-detect and install missing dependencies using `apt-get`. The `install_dependencies()` function in wpa_automator.sh handles this automatically.

---

## Code Architecture

### Design Patterns

#### wpa_automator.sh Architecture
```
main_menu() → Event Loop
    ├── install_dependencies() → Dependency verification
    ├── live_scan_networks() → Network discovery
    │   ├── detect_wireless_interface() → Interface detection
    │   ├── airodump-ng execution → Data capture
    │   └── show_scan_results() → Result processing
    │       └── recommend_and_attack() → Attack workflow
    │           └── perform_attack() → Aircrack-ng execution
    └── Exit
```

**Key Functions**:

| Function | Purpose | Dependencies |
|----------|---------|--------------|
| `check_permissions()` | Validates root execution | EUID check |
| `install_dependencies()` | Ensures all tools present | apt-get |
| `prepare_project_directory()` | Creates working directories | mkdir, chmod |
| `detect_wireless_interface()` | Finds WiFi adapter | iw dev |
| `live_scan_networks()` | Scans for networks | airodump-ng, xterm |
| `show_scan_results()` | Parses CSV results | grep, regex parsing |
| `find_or_download_dictionary()` | Gets wordlist | find, curl |
| `perform_attack()` | Executes crack attempt | aircrack-ng |

#### generador_diccionarios.sh Architecture
```
while true loop → Menu-driven selection
    ├── Option 1: crunch generator
    ├── Option 2: cupp interactive mode
    ├── Option 3: rockyou.txt handler
    └── Option 4: exit
```

### Configuration Variables

#### wpa_automator.sh
```bash
PROJECT_NAME="wifi_toolkit"                    # Base project name
DOWNLOADS_DIR="$HOME/Downloads"                # Base directory
PROJECT_DIR="$DOWNLOADS_DIR/$PROJECT_NAME"     # Project root
RESULTS_DIR="$PROJECT_DIR/resultados_wifi"     # Scan results storage
```

#### Color Scheme
```bash
GREEN='\033[0;32m'     # Strong signal
YELLOW='\033[0;33m'    # Medium signal
ORANGE='\033[1;33m'    # Weak signal
RED='\033[0;31m'       # Very weak signal
NC='\033[0m'           # No color (reset)
```

---

## Development Workflows

### Making Changes

#### Standard Workflow
1. **Analyze Before Modifying**: Always read the entire script before making changes
2. **Test Locally**: Requires root privileges and WiFi hardware
3. **Preserve Ethics**: Never remove warnings or safety checks
4. **Maintain Localization**: Keep all user-facing strings in Spanish
5. **Test Edge Cases**: Handle missing dependencies, network errors, missing hardware

#### Git Workflow
```bash
# Current branch structure
git branch -a
* claude/claude-md-mic9j6dkhi4ahiqg-01F8EdQjrUWU3J4ya8PFfKCw

# Development process
git add <modified_files>
git commit -m "Descriptive message"
git push -u origin <branch-name>
```

**Branch Naming Convention**: `claude/claude-md-<session-id>`

#### Commit Message Patterns
Recent commits follow the pattern: "Update <script_name>.sh"

**Recommended Pattern for AI Assistants**:
```
Fix: <description>         # Bug fixes
Add: <description>         # New features
Update: <description>      # Enhancements
Docs: <description>        # Documentation
Refactor: <description>    # Code restructuring
```

### Testing Strategy

#### Unit Testing (Manual)
1. **Permission Checks**: Run without sudo (should fail gracefully)
2. **Dependency Installation**: Test on clean system
3. **Interface Detection**: Verify wireless adapter recognition
4. **Menu Navigation**: Test all dialog menu options
5. **Error Handling**: Test with missing tools, no WiFi adapter, no networks

#### Integration Testing
1. **Full Workflow**: Execute complete scan-to-attack cycle
2. **Dictionary Generation**: Verify all three generation methods
3. **File Permissions**: Ensure results directory is writable
4. **Cleanup**: Verify proper state restoration

#### Safety Testing
⚠️ **CRITICAL**: All testing must be performed on isolated test networks you own or have written authorization to audit.

---

## Key Conventions

### Coding Style

#### Bash Script Conventions
- **Indentation**: 4 spaces (no tabs)
- **Function Declaration**: `function_name() { ... }`
- **Variable Naming**: `UPPERCASE` for constants, `lowercase` for local variables
- **Quoting**: Always quote variables: `"$variable"`
- **Error Handling**: Check command success with `|| { error_handler; }`

#### Example Pattern
```bash
# Good
function_name() {
    local variable="value"
    if [[ -z "$variable" ]]; then
        dialog --title "Error" --msgbox "Message" 8 40
        return 1
    fi
}

# Avoid
functionName(){
local variable=value
if [ -z $variable ]
then
    echo "Error"
fi
}
```

### User Interface Conventions

#### Dialog Usage
- **Standard Dialog Size**: `8 40` (height width) for simple messages
- **Menu Size**: `20 60 10` (height width menu-height) for selection menus
- **Title Format**: Descriptive Spanish titles ("Instalación de Dependencias")
- **Message Format**: Clear, concise Spanish text

#### Color Coding Standards
Signal strength indicators in `show_scan_results()`:
- `pwr > -30`: Strong (GREEN) - Close proximity
- `pwr > -50`: Good (ORANGE) - Medium range
- `pwr > -70`: Weak (YELLOW) - Long range
- `pwr ≤ -70`: Very weak (RED) - Maximum range

### Localization

#### Language
**Primary Language**: Spanish (Spain/Latin America)

**Key Terminology**:
- "Interfaz inalámbrica" (Wireless interface)
- "Modo monitor" (Monitor mode)
- "Red objetivo" (Target network)
- "Diccionario" (Dictionary/Wordlist)
- "Handshake" (Handshake - kept in English)
- "Ataque" (Attack)

**When Adding Features**: All user-facing strings must be in Spanish. Internal variables and function names can be in English for clarity.

---

## Important Context for AI Assistants

### Security Analysis Responsibilities

When analyzing or modifying this code, AI assistants must:

1. **Identify Security Vulnerabilities**: Flag issues like:
   - Command injection risks (especially user input in `$bssid`, file paths)
   - Path traversal in dictionary file handling
   - Insufficient input validation
   - Privilege escalation concerns

2. **Preserve Safety Mechanisms**:
   - Root permission checks (`check_permissions`)
   - Ethical use disclaimers in documentation
   - Error handling that prevents silent failures

3. **Never Enhance Attack Capabilities**:
   - ❌ Don't add DDoS features
   - ❌ Don't add mass targeting
   - ❌ Don't improve detection evasion
   - ❌ Don't optimize cracking speed beyond bug fixes

4. **Appropriate Modifications**:
   - ✅ Fix bugs that cause crashes
   - ✅ Improve error messages
   - ✅ Enhance input validation
   - ✅ Update documentation
   - ✅ Refactor for code quality
   - ✅ Add safety checks

### Current Vulnerabilities to Address

#### Command Injection Risks
```bash
# Line 126 - Potential issue if $bssid contains malicious input
xterm -hold -e "aircrack-ng -w $dictionary -b $bssid $RESULTS_DIR/live_scan-01.cap"

# Safer approach:
xterm -hold -e aircrack-ng -w "$dictionary" -b "$bssid" "$RESULTS_DIR/live_scan-01.cap"
```

#### Input Validation
The `recommend_and_attack()` function accepts BSSID without validation. Should verify MAC address format: `^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$`

#### File Permission Concerns
```bash
# Line 43 - Overly permissive
sudo chmod -R 777 "$RESULTS_DIR"

# More secure:
sudo chmod -R 755 "$RESULTS_DIR"
```

### Handling User Requests

#### When Users Ask for Feature Additions

**Scenario**: "Add a feature to automatically deauth all clients"

**Response Template**:
```
I cannot add features that facilitate denial-of-service attacks. However, I can help you:
1. Fix bugs in existing deauthentication code
2. Add better error handling
3. Improve documentation about responsible use
4. Add safety checks to prevent misuse
```

#### When Users Ask for Analysis

**Scenario**: "Explain how the attack function works"

**Response Template**:
```
The perform_attack() function (line 121) executes aircrack-ng against
captured handshakes. It:
1. Accepts a BSSID parameter
2. Locates or downloads a dictionary file
3. Launches aircrack-ng in a separate xterm window
4. Attempts to crack the handshake using dictionary attack

Security note: This function lacks input validation on the BSSID parameter,
which could be improved at line 122.
```

---

## Common Tasks

### Task 1: Adding a New Dependency

**Example**: Adding `macchanger` to dependencies

```bash
# 1. Update DEPENDENCIES array (line 15)
DEPENDENCIES=("aircrack-ng" "xterm" "iw" "curl" "gzip" "hashcat" "dialog" "macchanger")

# 2. No other changes needed - install_dependencies() handles it automatically
```

### Task 2: Improving Error Messages

**Example**: Better error message for missing wireless interface

```bash
# Current (line 50-52)
if [[ -z "$interface" ]]; then
    dialog --title "Error" --msgbox "No se detectó una interfaz inalámbrica compatible." 8 40
    return
fi

# Improved
if [[ -z "$interface" ]]; then
    dialog --title "Error de Interfaz" --msgbox \
        "No se detectó ninguna interfaz inalámbrica.\n\n\
Posibles causas:\n\
• Adaptador WiFi no conectado\n\
• Controladores no instalados\n\
• Adaptador no compatible con modo monitor\n\n\
Ejecuta 'iw dev' para diagnosticar." 15 60
    return
fi
```

### Task 3: Adding Input Validation

**Example**: Validate BSSID format before attack

```bash
# Add validation function
validate_bssid() {
    local bssid=$1
    if [[ ! "$bssid" =~ ^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$ ]]; then
        dialog --title "Error" --msgbox "BSSID inválido. Formato esperado: XX:XX:XX:XX:XX:XX" 8 60
        return 1
    fi
    return 0
}

# Use in recommend_and_attack (before line 111)
recommend_and_attack() {
    local bssid=$1

    # Validate BSSID format
    if ! validate_bssid "$bssid"; then
        return
    fi

    dialog --title "Recomendación" --yesno "Se recomienda atacar la red $bssid. ¿Desea continuar?" 8 40
    # ... rest of function
}
```

### Task 4: Updating Documentation

When modifying README.md:
- Maintain Spanish language
- Keep ethical warnings prominent
- Update version information if applicable
- Add examples for new features
- Update FAQ section for common issues

**Documentation Structure**:
```markdown
1. Introducción
2. Descripción del Script
3. Funcionamiento del Script
4. Manual de Uso
5. Explicación Paso a Paso
6. Preguntas Frecuentes (FAQ)
7. Intención del Uso y Ética
8. Colaboración y Compartición
```

### Task 5: Debugging Common Issues

#### Issue: airodump-ng fails to generate CSV
**Location**: `live_scan_networks()` (line 61-66)

**Current Error Handling**:
```bash
if [[ ! -f "$RESULTS_DIR/live_scan-01.csv" ]]; then
    local error_message=$(cat "$RESULTS_DIR/airodump_error.log")
    dialog --title "Error" --msgbox "El archivo de resultados no se generó.\nError: $error_message" 15 50
    return
fi
```

**Enhanced Debugging**:
```bash
if [[ ! -f "$RESULTS_DIR/live_scan-01.csv" ]]; then
    local error_message=$(cat "$RESULTS_DIR/airodump_error.log" 2>/dev/null || echo "No error log available")
    local interface_status=$(iw dev 2>&1)

    dialog --title "Error de Escaneo" --msgbox \
        "Falló la generación del archivo de resultados.\n\n\
Error airodump: $error_message\n\n\
Estado de interfaz:\n$interface_status\n\n\
Verifica que la interfaz esté en modo monitor." 20 70
    return
fi
```

---

## Repository Metadata

### Project Information
- **Repository**: MrProphecy/wifiwik
- **Primary Language**: Bash
- **Documentation Language**: Spanish
- **License**: MIT (mentioned in README GENERADOR DE DICCIONARIOS)
- **Author**: Viking
- **Primary Use Case**: Educational WiFi security auditing

### File Statistics
- **wpa_automator.sh**: 164 lines, 5.3 KB
- **generador_diccionarios.sh**: 82 lines, 2.2 KB
- **Total Documentation**: ~6KB (README.md + README GENERADOR)

### Contribution Guidelines
From README.md (lines 197-217):
1. Clone repository
2. Make necessary changes
3. Submit detailed pull request explaining improvements/fixes
4. Report bugs via GitHub issues

---

## Quick Reference

### Running the Scripts

```bash
# wpa_automator.sh
curl -o wpa_automator.sh https://raw.githubusercontent.com/MrProphecy/wifiwik/main/wpa_automator.sh
chmod +x wpa_automator.sh
sudo ./wpa_automator.sh

# generador_diccionarios.sh
sudo curl -L -o generador_diccionarios.sh https://raw.githubusercontent.com/MrProphecy/wifiwik/main/generador_diccionarios.sh
sudo chmod +x generador_diccionarios.sh
sudo ./generador_diccionarios.sh
```

### Key File Locations (Runtime)
```
~/Downloads/wifi_toolkit/               # Project root
~/Downloads/wifi_toolkit/resultados_wifi/  # Scan results
~/Downloads/wifi_toolkit/rockyou.txt    # Downloaded dictionary
/usr/share/wordlists/rockyou.txt        # System wordlist
```

### Important Line References

#### wpa_automator.sh
- Line 18-23: `check_permissions()` - Root validation
- Line 26-38: `install_dependencies()` - Dependency management
- Line 46-68: `live_scan_networks()` - Main scanning logic
- Line 71-73: `detect_wireless_interface()` - Interface detection
- Line 76-106: `show_scan_results()` - Result parsing and display
- Line 121-127: `perform_attack()` - Attack execution
- Line 130-139: `find_or_download_dictionary()` - Dictionary management
- Line 142-158: `main_menu()` - UI event loop

#### generador_diccionarios.sh
- Line 4-7: Root permission check
- Line 23-35: Crunch integration
- Line 38-47: CUPP integration
- Line 50-70: Rockyou.txt handler

---

## Conclusion

This repository provides educational WiFi security auditing tools with a focus on ethical use. When working with this codebase:

1. **Always prioritize responsible use** - Maintain and enhance ethical guidelines
2. **Preserve the educational intent** - This is for learning, not exploitation
3. **Improve safety and security** - Focus on making the tools more secure and harder to misuse
4. **Maintain Spanish localization** - Keep user-facing content in Spanish
5. **Test thoroughly** - Changes affect security tools that require root access
6. **Document comprehensively** - Help future users and developers understand the code

For questions about appropriate modifications or ethical considerations, reference this document and the project's educational mission.

---

*This CLAUDE.md file was generated for AI assistants working with the WiFi Wik repository. Last updated: 2025-11-23*
