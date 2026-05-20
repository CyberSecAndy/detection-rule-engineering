# Detection Rule Engineering

A comprehensive guide to creating, testing, and validating detection rules for modern security operations. This repository demonstrates production-grade detection rule engineering across multiple SIEM platforms and analysis tools.

## 🎯 Project Overview

**Detection Rule Engineering** is the art and science of translating security knowledge into actionable detection logic. This project teaches you how to:

- ✅ Understand attack behaviors and translate them into rules
- ✅ Write Sigma rules (vendor-agnostic detection rules)
- ✅ Convert rules to Splunk SPL, Elastic KQL, and other SIEM languages
- ✅ Test rules against real attack data
- ✅ Manage false positives and tune alert thresholds
- ✅ Document rules professionally
- ✅ Map detections to MITRE ATT&CK framework

## 📚 What You'll Learn

### Core Concepts (4-6 hours)
- Detection rule anatomy and structure
- Sigma rule format and syntax
- Query language fundamentals
- MITRE ATT&CK framework
- False positive analysis and tuning
- Alert tuning and threshold optimization

### Detection Categories (20-25 hours)
This project covers 6 critical detection rule categories:

#### 1. **Credential Dumping Detection** (3-4 hours)
- Mimikatz and similar tool detection
- LSASS process access monitoring
- Registry access detection
- Memory dump prevention
- **Rules Included**:
  - Sigma rules with multiple detection methods
  - Splunk SPL queries
  - Elastic KQL queries
  - YARA signatures for memory patterns

#### 2. **PowerShell Abuse Detection** (3-4 hours)
- Encoded command detection
- Suspicious parameter detection
- Reverse shell patterns
- Obfuscation techniques
- **Rules Included**:
  - Base64 decoding detection
  - Suspicious ExecutionPolicy changes
  - Remote execution detection
  - Script block logging analysis

#### 3. **Lateral Movement Detection** (3-4 hours)
- Pass-the-hash detection
- Kerberoasting identification
- PsExec and WMI detection
- Administrative share access
- **Rules Included**:
  - Abnormal logon patterns
  - Service creation detection
  - Scheduled task abuse
  - SMB reconnaissance

#### 4. **Persistence Detection** (3-4 hours)
- Registry run key modification
- Scheduled task creation
- Service installation
- Startup folder abuse
- **Rules Included**:
  - Registry persistence mechanisms
  - Auto-start extension detection
  - WMI event subscription abuse
  - Logon script modification

#### 5. **Data Exfiltration Detection** (3-4 hours)
- Unusual network connections
- DNS tunneling
- Cloud upload detection
- Large data transfers
- **Rules Included**:
  - Outbound connection anomalies
  - DNS query pattern analysis
  - File upload detection
  - Bandwidth anomaly detection

#### 6. **Ransomware Detection** (3-4 hours)
- File encryption patterns
- Master boot record modification
- Shadow copy deletion
- Ransom note creation
- **Rules Included**:
  - Bulk file rename detection
  - Filesystem encryption signatures
  - Volume shadow copy deletion
  - Boot sector modification

## 🏗️ Repository Structure

```
detection-rule-engineering/
│
├── README.md                          (This file)
├── RULE-GUIDE.md                      (How to write rules)
├── TESTING-GUIDE.md                   (How to test rules)
├── LICENSE
├── .gitignore
│
├── detections/                        (All detection rules)
│   ├── 001-credential-dumping/
│   │   ├── README.md                 (Attack explanation)
│   │   ├── sigma-rules.yml           (Sigma format)
│   │   ├── splunk-spl.txt            (Splunk SPL)
│   │   ├── elastic-kql.txt           (Elastic KQL)
│   │   ├── yara-rules.yar            (YARA signatures)
│   │   └── notes.md                  (Tuning & FP info)
│   │
│   ├── 002-powershell-abuse/
│   │   ├── README.md
│   │   ├── sigma-rules.yml
│   │   ├── splunk-spl.txt
│   │   ├── elastic-kql.txt
│   │   └── notes.md
│   │
│   ├── 003-lateral-movement/
│   │   ├── README.md
│   │   ├── sigma-rules.yml
│   │   ├── splunk-spl.txt
│   │   ├── elastic-kql.txt
│   │   └── notes.md
│   │
│   ├── 004-persistence/
│   │   ├── README.md
│   │   ├── sigma-rules.yml
│   │   ├── splunk-spl.txt
│   │   ├── elastic-kql.txt
│   │   └── notes.md
│   │
│   ├── 005-exfiltration/
│   │   ├── README.md
│   │   ├── sigma-rules.yml
│   │   ├── splunk-spl.txt
│   │   ├── elastic-kql.txt
│   │   └── notes.md
│   │
│   └── 006-ransomware/
│       ├── README.md
│       ├── sigma-rules.yml
│       ├── splunk-spl.txt
│       ├── elastic-kql.txt
│       └── notes.md
│
├── resources/                         (Reference materials)
│   ├── sigma-syntax-guide.md         (Sigma rule format)
│   ├── splunk-query-syntax.md        (SPL reference)
│   ├── elastic-query-syntax.md       (KQL reference)
│   ├── mitre-attack-mapping.md       (MITRE ATT&CK reference)
│   ├── false-positive-guide.md       (FP analysis)
│   └── testing-checklist.md          (Rule validation)
│
└── examples/                          (Real-world examples)
    ├── sigma-to-splunk-conversion.md
    ├── sigma-to-elastic-conversion.md
    └── rule-tuning-example.md
```

## 🚀 Quick Start (15 minutes)

### 1. Choose a Detection Category
Start with **Credential Dumping** (001-credential-dumping):
- Most common attack
- Well-documented patterns
- Clear IOCs

### 2. Read the Attack Explanation
Open `detections/001-credential-dumping/README.md` to understand:
- What Mimikatz does
- How it attacks the system
- What evidence it leaves behind
- Why we need to detect it

### 3. Review the Sigma Rule
Open `detections/001-credential-dumping/sigma-rules.yml`:
- See vendor-agnostic rule format
- Understand detection logic
- Learn the structure

### 4. Convert to Your SIEM
Choose your platform:
- **Splunk Users**: Review `splunk-spl.txt`
- **Elastic Users**: Review `elastic-kql.txt`
- **Other**: Use Sigma converter tool

### 5. Test Against Data
Load the rule into your SIEM:
- Follow TESTING-GUIDE.md
- Import the rule
- Run it against sample data
- Verify it detects attacks
- Tune false positives

## 📖 Learning Path

### Beginner (First Week)
1. Read RULE-GUIDE.md (understand detection philosophy)
2. Study 001-credential-dumping (complete category)
3. Practice: Convert Sigma rule to your SIEM language
4. Test: Run rule against attack data
5. Document: Write findings and tuning notes

### Intermediate (Second Week)
1. Study 002-powershell-abuse (complex rule patterns)
2. Learn false positive analysis (resources/false-positive-guide.md)
3. Create your own rule for PowerShell detection
4. Test against clean system baseline
5. Validate false positive rate

### Advanced (Third+ Weeks)
1. Study remaining categories (003-006)
2. Understand correlations between rules
3. Create multi-step detection logic
4. Build rule sets for complete attack chains
5. Implement automated testing

## 🎯 Key Metrics & Success Criteria

### Rule Quality Metrics
- **Accuracy**: Rule detects intended behavior
- **False Positive Rate**: < 5% is good, < 1% is excellent
- **Detection Latency**: How quickly rule triggers
- **Coverage**: How many attack variations detected

### Learning Outcomes
After completing this project, you should:
- ✅ Understand detection rule fundamentals
- ✅ Write production-grade Sigma rules
- ✅ Convert rules between SIEM platforms
- ✅ Analyze and reduce false positives
- ✅ Map detections to attack frameworks
- ✅ Test and validate rules professionally

## 🔗 Integration with Other Projects

This project builds on and integrates with:

**Requires**:
- 🔴 **Home SOC Lab** - Provides attack data and logs to test against
- 🔴 **SIEM Detection & Threat Hunting** - Uses these rules operationally

**Feeds Into**:
- 🟢 **Incident Response Case Studies** - Documents findings from rule detections
- 🟢 **SOC Automation Scripts** - Automates rule deployment and updates

## 📋 Detection Rule Categories Summary

| Category | Threat Actor | MITRE Tactic | Difficulty | Time |
|----------|--------------|--------------|-----------|------|
| **001: Credential Dumping** | APT, Ransomware | Credential Access | Medium | 3-4h |
| **002: PowerShell Abuse** | APT, Malware | Execution, Obfuscation | Medium | 3-4h |
| **003: Lateral Movement** | APT, Insider | Lateral Movement | Hard | 3-4h |
| **004: Persistence** | APT, Backdoor | Persistence | Hard | 3-4h |
| **005: Exfiltration** | Espionage, Insider | Exfiltration | Hard | 3-4h |
| **006: Ransomware** | Ransomware Gang | Impact | Medium | 3-4h |

## 🛠️ Tools & Technologies

### Rule Writing
- **Sigma** - https://sigma.readthedocs.io/ - Vendor-agnostic rule format
- **Splunk SPL** - https://docs.splunk.com/Documentation/SplunkCloud/latest/SearchReference/
- **Elastic KQL** - https://www.elastic.co/guide/en/kibana/current/kuery-query.html
- **YARA** - https://yara.readthedocs.io/ - Malware analysis rules

### Rule Testing
- **Sigma Converter** - https://github.com/SigmaHQ/sigma
- **Splunk Search** - SPL query interface
- **Kibana Lens** - KQL query interface
- **YARA CLI** - yara command-line tool

### Attack Simulation
- **Atomic Red Team** - https://atomicredteam.io/ - Threat emulation
- **Caldera** - https://caldera.mitre.org/ - Adversary emulation

## 📚 Resources & References

### Sigma Rules Community
- **SigmaHQ** - https://github.com/SigmaHQ/sigma
- **Public Rules** - https://github.com/SigmaHQ/sigma/tree/master/rules
- **Documentation** - https://sigma.readthedocs.io/

### MITRE ATT&CK Framework
- **Main Framework** - https://attack.mitre.org/
- **Mapping Tool** - https://mitre-attack.github.io/attack-navigator/
- **Techniques** - All techniques referenced in this project

### Detection Engineering Resources
- **Detection Engineering Guide** - Industry best practices
- **Sigma Rules Library** - Pre-built rules for common attacks
- **SIEM Documentation** - Splunk and Elastic official docs
- **OSQuery** - https://osquery.io/ - System monitoring

## ❓ Frequently Asked Questions

### Q: What's the difference between Sigma, SPL, and KQL?
**A**: 
- **Sigma** = Vendor-agnostic rule format (describes detection logic)
- **SPL** = Splunk's query language (platform-specific)
- **KQL** = Elastic's query language (platform-specific)

You write rules in Sigma, then convert them to platform-specific languages.

### Q: How do I test rules against real attacks?
**A**: Use Home SOC Lab:
1. Deploy attack scenario (e.g., run Mimikatz)
2. Logs flow to SIEM
3. Load detection rule
4. Verify rule triggers
5. Analyze events detected

### Q: What false positive rate is acceptable?
**A**: 
- **Initial**: 5-10% is normal
- **After Tuning**: < 5% is good
- **Mature**: < 1% is excellent
- **Depends on**: Alert severity and business impact

### Q: How do I reduce false positives?
**A**: 
1. Add more specific conditions (AND clauses)
2. Exclude known-good applications
3. Require multiple indicators
4. Build baseline of normal behavior
5. Use whitelists for known processes

### Q: Can I contribute rules?
**A**: Yes! See CONTRIBUTING.md for guidelines on submitting new rules.

## 🎓 Advanced Topics (Optional)

### Correlation Rules
Create multi-step detection logic that:
- Correlates events across time
- Links multiple IOCs together
- Detects attack chains
- Reduces false positives through context

### Behavioral Detection
Move beyond signature-based detection:
- Baseline normal behavior
- Detect anomalies
- User/entity behavior analytics
- Machine learning integration

### Threat Intelligence Integration
Enhance rules with threat data:
- IOC matching (IPs, domains, hashes)
- Threat feeds
- Reputation scoring
- Dynamic whitelisting

## 📈 Portfolio Impact

This project demonstrates:
- 🔴 **Deep Technical Skills** - Understanding of Windows internals and attack patterns
- 🔴 **SIEM Expertise** - Proficiency with Splunk, Elastic, and Sigma
- 🔴 **Detection Engineering** - Ability to translate threats into detections
- 🔴 **Critical Thinking** - Analysis of false positives and tuning
- 🔴 **Documentation** - Professional rule documentation and testing

## 📞 Support & Troubleshooting

### Common Issues

**Rule not detecting attacks?**
- Verify data is being collected (check logs exist)
- Review rule logic (print rule to console)
- Check event field names match data
- Test with simpler rule first

**High false positive rate?**
- Review false positive sources (see false-positive-guide.md)
- Add exclusions for known-good processes
- Increase specificity (add AND conditions)
- Baseline normal behavior first

**Rule syntax errors?**
- Validate Sigma YAML syntax
- Check SIEM-specific query syntax
- Use online query validators
- Review examples in this repo

## 🤝 Contributing

To contribute detection rules:

1. Fork the repository
2. Create a new rule following the template
3. Test against real attack data
4. Document false positives and tuning
5. Submit pull request with:
   - Rule files
   - README.md with attack explanation
   - Test results
   - MITRE ATT&CK mapping

See **CONTRIBUTING.md** for detailed guidelines.

## 📄 License

This project is licensed under the **MIT License** - see LICENSE file for details.

## 🚀 Next Steps

1. **Read RULE-GUIDE.md** - Understand detection rule fundamentals
2. **Start with 001-credential-dumping** - Learn by example
3. **Follow TESTING-GUIDE.md** - Test rules properly
4. **Create your own rule** - Apply what you've learned
5. **Share your rules** - Contribute back to the community

---

## 📊 Project Statistics

- **Total Rules**: 30+ detection rules
- **Coverage**: 6 critical attack categories
- **Rule Formats**: Sigma, Splunk SPL, Elastic KQL, YARA
- **Estimated Learning Time**: 20-30 hours for complete mastery
- **Difficulty Level**: Intermediate to Advanced
- **Prerequisites**: Basic understanding of Windows/Linux and SIEM concepts

---

**Status**: 🟢 Production Ready  
**Last Updated**: 2026-05-20  
**Maintained By**: CyberSecAndy  

**Build Your Detection Engineering Skills! 🚀**