 📧 Phishing Email Analysis — Email Threat Investigation Task

 📝 Objective
This project analyzes a phishing email sample to identify social engineering characteristics and technical header anomalies. The email in question is a classic "Advance Fee Fraud" (419 Scam), impersonating a Nigerian bank official offering a fake fund transfer.

 🛠️ Tools Used
- Online Email Header Analyzers (Google Toolbox, MXToolbox)
- Manual phishing content inspection
- IP Geolocation & Threat Intelligence Lookup
- Basic text analysis tools

 📄 Deliverables
| File                         | Description                                |
|------------------------------|--------------------------------------------|
| sample-1194.eml              | Raw phishing email sample (.eml file)      |
| phishing_analysis_report.pdf | Detailed phishing analysis report          |
| README.md                    | This documentation file                    |

 🕵️ Phishing Indicators Identified
| Indicator                      | Observation                                                  |
|--------------------------------|--------------------------------------------------------------|
| Spoofed Sender                 | Impersonates a Nigerian bank official using Gmail            |
| Urgency/Threat Tone            | "Please answer me its very urgent" — Deadline pressure tactic|
| Advance Fee Fraud Tactic       | Claims user is owed $2.5 million — classic 419 scam          |
| No Hyperlinks but Bank Details | Fake bank account info provided to lure victim               |
| Grammar & Spelling Errors      | Multiple structural errors in email body                     |
| Lack of Branding               | No legitimate corporate styling or official signatures       |

 🛡️ Defensive Recommendations
- Educate users on phishing scams (Advance Fee Fraud awareness)
- Block sender IPs/domains at the mail gateway level
- Enable inbound email content filtering for scam patterns
- Conduct regular phishing simulation drills for employees

 ⚠️ Disclaimer
This analysis was conducted in a controlled environment using a publicly available phishing sample for cybersecurity research and educational purposes.

 🎯 Outcome
- Demonstrated ability to analyze phishing emails technically and socially.
- Developed a comprehensive report highlighting phishing indicators.
- Practiced email header analysis and threat mitigation strategies.
