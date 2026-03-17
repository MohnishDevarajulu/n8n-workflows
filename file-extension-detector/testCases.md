# Test Cases - File Extension Detector

| Test | URL to Visit | Expected Result |
|------|--------------|-----------------|
| 1 | `?filename=invoice.pdf.exe` | SUSPICIOUS (double extension) |
| 2 | `?filename=setup.exe` | SUSPICIOUS (bad extension) |
| 3 | `?filename=photo.jpg` | SAFE |
| 4 | `?filename=script.js` | SUSPICIOUS (bad extension) |
| 5 | `?filename=report.pdf` | SAFE |

## How to Test
1. Copy your webhook URL: `http://localhost:5678/webhook/your-id`
2. Add the filename parameter: `?filename=test.pdf`
3. Visit the full URL in your browser
4. Check n8n to see which branch executed
