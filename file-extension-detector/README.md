<img width="2171" height="1000" alt="Screenshot 2026-03-17 160413" src="https://github.com/user-attachments/assets/c692d7c6-6b64-4aa6-a35c-b3498d350abe" />

## 📌 Overview
This n8n workflow automatically detects potentially malicious files by analyzing their filenames. It flags files with **double extensions** (e.g., `invoice.pdf.exe`) or **dangerous executable extensions** (e.g., `.exe`, `.scr`, `.js`).



### Step-by-Step Logic
1. **Webhook** receives a filename via URL parameter (`?filename=`)
2. **Set Node** extracts:
   - File extension (e.g., `.exe`, `.pdf`)
   - Double extension detection (e.g., `file.pdf.exe`)
3. **IF Node** applies security rules:
   - **Rule 1:** Double extension detected? → SUSPICIOUS
   - **Rule 2:** Extension in dangerous list? → SUSPICIOUS
4. **Output Nodes** return verdict with reason

## ⚠️ Dangerous Extensions Detected
| Extension | Risk |
|-----------|------|
| .exe, .scr, .bat, .cmd | High - Executable files |
| .vbs, .ps1 | High - Script files |
| .jar, .js | Medium - Can execute code |

## 🧪 Test Cases

| Test | URL | Expected Result |
|------|-----|-----------------|
| Double extension | `?filename=invoice.pdf.exe` | 🚨 SUSPICIOUS - Double extension |
| Executable | `?filename=setup.exe` | 🚨 SUSPICIOUS - Dangerous extension |
| Safe document | `?filename=report.pdf` | ✅ SAFE |
| Safe image | `?filename=photo.jpg` | ✅ SAFE |
| Script file | `?filename=malware.js` | 🚨 SUSPICIOUS - Dangerous extension |

## 🚀 How to Use

### Prerequisites
- n8n installed (self-hosted or cloud)
- No API keys required

### Installation
1. Download `workflow.json` from this repository
2. In n8n, go to **Workflows** → **Import from File**
3. Select the downloaded JSON file
4. Copy your **Webhook URL** from the first node

### Testing
```bash
# Replace YOUR-WEBHOOK-URL with your actual webhook URL
curl "YOUR-WEBHOOK-URL?filename=test.exe"
# Or visit in browser: http://localhost:5678/webhook/your-id?filename=test.exe
```

### Example Outputs

**Unsafe File:**
```json
{
  "verdict": "🚨 SUSPICIOUS FILE",
  "reason": "Double extension detected",
  "filename": "invoice.pdf.exe"
}
```

**Safe File:**
```json
{
  "verdict": "✅ SAFE FILE",
  "filename": "document.pdf",
  "extension": "pdf"
}
```
