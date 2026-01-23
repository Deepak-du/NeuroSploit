# Custom Agent Creation Guide for NeuroSploit

## What Agents Can You Make?

NeuroSploit is a flexible AI-powered penetration testing framework that allows you to create custom security agents tailored to your specific needs. This guide will show you **what types of agents you can create** and **how to build them**.

---

## 🎯 Types of Agents You Can Create

### 1. **Code Security Review Agent**
Analyzes source code for security vulnerabilities, coding standards violations, and best practices.

**Use Cases:**
- Pre-commit security checks
- Code review automation
- Dependency vulnerability scanning
- Static analysis augmentation

### 2. **Social Engineering Agent**
Plans and documents social engineering campaigns for security awareness training.

**Use Cases:**
- Phishing simulation campaigns
- Pretexting scenario generation
- Social media reconnaissance
- Human attack surface mapping

### 3. **Cloud Security Agent**
Assesses cloud infrastructure security across AWS, Azure, GCP, and other platforms.

**Use Cases:**
- Cloud configuration auditing
- IAM policy analysis
- S3 bucket security checks
- Container security assessment

### 4. **IoT Security Agent**
Tests Internet of Things devices and embedded systems for vulnerabilities.

**Use Cases:**
- Firmware analysis
- Protocol fuzzing
- Hardware interface testing
- Wireless security assessment

### 5. **Mobile App Security Agent**
Performs security testing on mobile applications (iOS/Android).

**Use Cases:**
- APK/IPA analysis
- API endpoint testing
- Data storage security
- Certificate pinning checks

### 6. **API Security Agent**
Specialized testing for REST APIs, GraphQL, and other web services.

**Use Cases:**
- API endpoint enumeration
- Authentication/authorization testing
- Rate limiting checks
- Data exposure analysis

### 7. **Wireless Security Agent**
Tests wireless networks and protocols for vulnerabilities.

**Use Cases:**
- WiFi security assessment
- Bluetooth vulnerability testing
- Rogue access point detection
- WPA/WPA2/WPA3 security analysis

### 8. **Ransomware Simulation Agent**
Simulates ransomware attack patterns for defensive testing.

**Use Cases:**
- File encryption behavior analysis
- Lateral movement patterns
- C2 communication simulation
- Recovery procedure testing

### 9. **Container Security Agent**
Tests Docker, Kubernetes, and container environments.

**Use Cases:**
- Container image scanning
- Kubernetes cluster security
- Docker daemon configuration
- Container escape techniques

### 10. **Compliance Audit Agent**
Checks systems against compliance frameworks (PCI-DSS, HIPAA, SOC2, etc.).

**Use Cases:**
- Compliance gap analysis
- Control validation
- Policy enforcement checking
- Audit report generation

---

## 🛠️ How to Create a Custom Agent

### Step 1: Create Agent File

Create a new Python file in `custom_agents/` directory:

```bash
custom_agents/your_agent_name.py
```

### Step 2: Define Agent Class

Use this template structure:

```python
#!/usr/bin/env python3
"""
Your Custom Agent - Description of what it does
"""

import logging
from typing import Dict, List
from core.llm_manager import LLMManager

logger = logging.getLogger(__name__)


class YourCustomAgent:
    """Your custom agent description"""
    
    def __init__(self, config: Dict):
        """Initialize your custom agent"""
        self.config = config
        self.llm = LLMManager(config)
        self.name = "YourAgentName"
        logger.info(f"{self.name} initialized")
    
    def execute(self, target: str, context: Dict) -> Dict:
        """Execute custom agent logic"""
        logger.info(f"Running {self.name} on {target}")
        
        results = {
            "agent": self.name,
            "target": target,
            "status": "running",
            "findings": []
        }
        
        try:
            # Phase 1: Your custom reconnaissance
            recon_results = self._reconnaissance(target)
            results["reconnaissance"] = recon_results
            
            # Phase 2: Your custom analysis
            analysis_results = self._analyze(recon_results)
            results["analysis"] = analysis_results
            
            # Phase 3: AI-powered insights
            ai_analysis = self._ai_analyze(analysis_results)
            results["ai_analysis"] = ai_analysis
            
            results["status"] = "completed"
            
        except Exception as e:
            logger.error(f"Error in {self.name}: {e}")
            results["status"] = "error"
            results["error"] = str(e)
        
        return results
    
    def _reconnaissance(self, target: str) -> Dict:
        """Your custom reconnaissance logic"""
        # Implement your scanning/recon logic here
        return {"data": "collected"}
    
    def _analyze(self, recon_data: Dict) -> Dict:
        """Your custom analysis logic"""
        # Implement your analysis logic here
        return {"findings": []}
    
    def _ai_analyze(self, analysis_data: Dict) -> Dict:
        """Use AI to enhance analysis"""
        prompt = f"""
Analyze the following security findings:

{analysis_data}

Provide:
1. Risk assessment
2. Prioritization
3. Exploitation guidance
4. Remediation recommendations

Response in structured format.
"""
        
        system_prompt = "You are a security expert analyzing findings."
        
        try:
            response = self.llm.generate(prompt, system_prompt)
            return {"analysis": response}
        except Exception as e:
            return {"error": str(e)}
```

### Step 3: Create Agent Prompt File

Create a Markdown prompt file in `prompts/md_library/`:

```bash
prompts/md_library/your_agent_name.md
```

Example prompt structure:

```markdown
# Your Agent Name Prompt

## User Prompt
Execute your specific security testing task against the target.

**Target Information:**
{target_info_json}

**Testing Parameters:**
{testing_params_json}

Conduct comprehensive testing following this methodology...

## System Prompt
You are an expert in [your domain]. 

Your capabilities include:
- Capability 1
- Capability 2
- Capability 3

For each finding, document:
- Severity
- Impact
- Proof of concept
- Remediation steps

IMPORTANT:
1. Only report actual findings from tool outputs
2. Do not hallucinate vulnerabilities
3. Provide actionable recommendations
4. Include proof for all claims
```

### Step 4: Register Agent in Config

Add your agent to `config/config.json`:

```json
{
  "agent_roles": {
    "your_agent_name": {
      "enabled": true,
      "llm_profile": "gemini_pro_default",
      "tools_allowed": ["nmap", "nuclei", "custom_tool"],
      "description": "Your agent description"
    }
  }
}
```

### Step 5: Test Your Agent

```bash
# Test in interactive mode
python neurosploit.py -i
> run_agent your_agent_name "test target"

# Or command line
python neurosploit.py --agent-role your_agent_name --input "target info"
```

---

## 📚 Real-World Agent Examples

### Example 1: Code Review Agent

```python
#!/usr/bin/env python3
"""
Code Security Review Agent - Analyzes source code for security issues
"""

import logging
import os
import subprocess
from typing import Dict, List
from core.llm_manager import LLMManager

logger = logging.getLogger(__name__)


class CodeReviewAgent:
    """Analyzes source code for security vulnerabilities"""
    
    def __init__(self, config: Dict):
        self.config = config
        self.llm = LLMManager(config)
        self.name = "CodeReviewAgent"
        self.supported_languages = ['python', 'javascript', 'java', 'php', 'ruby']
        logger.info(f"{self.name} initialized")
    
    def execute(self, target: str, context: Dict) -> Dict:
        """Execute code security review"""
        logger.info(f"Reviewing code at: {target}")
        
        results = {
            "agent": self.name,
            "target": target,
            "status": "running",
            "findings": [],
            "metrics": {}
        }
        
        try:
            # Phase 1: Code scanning
            scan_results = self._scan_code(target)
            results["scan_results"] = scan_results
            
            # Phase 2: Pattern matching
            patterns = self._detect_patterns(target)
            results["security_patterns"] = patterns
            
            # Phase 3: Dependency analysis
            dependencies = self._analyze_dependencies(target)
            results["dependency_issues"] = dependencies
            
            # Phase 4: AI-powered review
            ai_review = self._ai_code_review(scan_results, patterns, dependencies)
            results["ai_review"] = ai_review
            
            results["status"] = "completed"
            
        except Exception as e:
            logger.error(f"Error in {self.name}: {e}")
            results["status"] = "error"
            results["error"] = str(e)
        
        return results
    
    def _scan_code(self, target: str) -> Dict:
        """Scan code files for security issues"""
        findings = {
            "hardcoded_secrets": [],
            "sql_injection_risks": [],
            "xss_risks": [],
            "command_injection_risks": []
        }
        
        # Scan for hardcoded secrets
        secret_patterns = [
            (r'password\s*=\s*["\'][^"\']+["\']', 'Hardcoded Password'),
            (r'api[_-]?key\s*=\s*["\'][^"\']+["\']', 'Hardcoded API Key'),
            (r'secret\s*=\s*["\'][^"\']+["\']', 'Hardcoded Secret'),
        ]
        
        if os.path.isfile(target):
            files = [target]
        else:
            files = self._get_code_files(target)
        
        for file_path in files:
            try:
                with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
                    content = f.read()
                    lines = content.split('\n')
                    
                    for i, line in enumerate(lines, 1):
                        # Check for secrets
                        for pattern, issue_type in secret_patterns:
                            import re
                            if re.search(pattern, line, re.IGNORECASE):
                                findings["hardcoded_secrets"].append({
                                    "file": file_path,
                                    "line": i,
                                    "issue": issue_type,
                                    "code": line.strip()
                                })
            except Exception as e:
                logger.warning(f"Could not scan {file_path}: {e}")
        
        return findings
    
    def _detect_patterns(self, target: str) -> List[Dict]:
        """Detect security anti-patterns"""
        patterns = []
        
        # Common security anti-patterns
        anti_patterns = {
            'eval(': 'Code Injection Risk',
            'exec(': 'Command Execution Risk',
            'pickle.loads': 'Unsafe Deserialization',
            'yaml.load(': 'YAML Injection Risk',
            'shell=True': 'Command Injection Risk',
            'md5(': 'Weak Cryptography',
        }
        
        files = self._get_code_files(target) if os.path.isdir(target) else [target]
        
        for file_path in files:
            try:
                with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
                    content = f.read()
                    lines = content.split('\n')
                    
                    for i, line in enumerate(lines, 1):
                        for pattern, risk in anti_patterns.items():
                            if pattern in line:
                                patterns.append({
                                    "file": file_path,
                                    "line": i,
                                    "pattern": pattern,
                                    "risk": risk,
                                    "code": line.strip()
                                })
            except Exception as e:
                logger.warning(f"Could not analyze {file_path}: {e}")
        
        return patterns
    
    def _analyze_dependencies(self, target: str) -> Dict:
        """Analyze project dependencies for vulnerabilities"""
        dependency_issues = {
            "outdated": [],
            "vulnerable": [],
            "recommendations": []
        }
        
        # Check for requirements.txt (Python)
        req_file = os.path.join(target, 'requirements.txt') if os.path.isdir(target) else None
        if req_file and os.path.exists(req_file):
            dependency_issues["type"] = "Python (pip)"
            dependency_issues["file"] = req_file
            # In a real implementation, you would use safety or pip-audit here
            dependency_issues["recommendations"].append("Run 'pip-audit' to check dependencies")
        
        # Check for package.json (Node.js)
        pkg_file = os.path.join(target, 'package.json') if os.path.isdir(target) else None
        if pkg_file and os.path.exists(pkg_file):
            dependency_issues["type"] = "Node.js (npm)"
            dependency_issues["file"] = pkg_file
            dependency_issues["recommendations"].append("Run 'npm audit' to check dependencies")
        
        return dependency_issues
    
    def _get_code_files(self, target: str) -> List[str]:
        """Get all code files in target directory"""
        code_files = []
        extensions = ['.py', '.js', '.java', '.php', '.rb', '.go', '.c', '.cpp']
        
        if os.path.isdir(target):
            for root, dirs, files in os.walk(target):
                # Skip common non-code directories
                dirs[:] = [d for d in dirs if d not in ['.git', 'node_modules', '__pycache__', 'venv']]
                
                for file in files:
                    if any(file.endswith(ext) for ext in extensions):
                        code_files.append(os.path.join(root, file))
        
        return code_files[:100]  # Limit to 100 files for performance
    
    def _ai_code_review(self, scan_results: Dict, patterns: List[Dict], dependencies: Dict) -> Dict:
        """Use AI to provide comprehensive code review"""
        prompt = f"""
Analyze the following code security scan results:

**Scan Results:**
{scan_results}

**Security Anti-Patterns:**
{patterns}

**Dependency Analysis:**
{dependencies}

Provide a comprehensive security code review with:

1. **Critical Issues**: Most severe problems that need immediate attention
2. **Security Risks**: Potential vulnerabilities and their exploitation scenarios
3. **Code Quality**: Security-impacting code quality issues
4. **Recommendations**: Prioritized list of fixes with code examples
5. **Best Practices**: What the code is doing well and should continue

Format as a professional security code review report.
"""
        
        system_prompt = """You are an expert security code reviewer with deep knowledge of:
- OWASP Top 10
- Secure coding practices
- Common vulnerability patterns
- Security best practices for multiple languages

Provide actionable, specific recommendations with code examples where applicable."""
        
        try:
            response = self.llm.generate(prompt, system_prompt)
            return {"review": response}
        except Exception as e:
            return {"error": str(e)}
```

---

### Example 2: Cloud Security Agent

```python
#!/usr/bin/env python3
"""
Cloud Security Agent - Assesses cloud infrastructure security
"""

import logging
import json
from typing import Dict, List
from core.llm_manager import LLMManager

logger = logging.getLogger(__name__)


class CloudSecurityAgent:
    """Assesses cloud infrastructure security across multiple platforms"""
    
    def __init__(self, config: Dict):
        self.config = config
        self.llm = LLMManager(config)
        self.name = "CloudSecurityAgent"
        self.supported_platforms = ['aws', 'azure', 'gcp']
        logger.info(f"{self.name} initialized")
    
    def execute(self, target: str, context: Dict) -> Dict:
        """Execute cloud security assessment"""
        logger.info(f"Assessing cloud environment: {target}")
        
        platform = context.get('platform', 'aws').lower()
        
        results = {
            "agent": self.name,
            "target": target,
            "platform": platform,
            "status": "running",
            "findings": []
        }
        
        try:
            # Phase 1: Configuration audit
            config_audit = self._audit_configuration(target, platform)
            results["configuration_audit"] = config_audit
            
            # Phase 2: IAM analysis
            iam_analysis = self._analyze_iam(target, platform)
            results["iam_analysis"] = iam_analysis
            
            # Phase 3: Network security
            network_security = self._check_network_security(target, platform)
            results["network_security"] = network_security
            
            # Phase 4: Data security
            data_security = self._check_data_security(target, platform)
            results["data_security"] = data_security
            
            # Phase 5: AI-powered assessment
            ai_assessment = self._ai_cloud_assessment(results)
            results["ai_assessment"] = ai_assessment
            
            results["status"] = "completed"
            
        except Exception as e:
            logger.error(f"Error in {self.name}: {e}")
            results["status"] = "error"
            results["error"] = str(e)
        
        return results
    
    def _audit_configuration(self, target: str, platform: str) -> Dict:
        """Audit cloud configuration"""
        audit_results = {
            "encryption_status": "unknown",
            "logging_enabled": False,
            "monitoring_enabled": False,
            "backup_configured": False,
            "issues": []
        }
        
        # This would integrate with cloud APIs
        # For demonstration, showing what would be checked
        
        checks = {
            "aws": [
                "S3 bucket encryption",
                "CloudTrail logging",
                "CloudWatch monitoring",
                "RDS encryption",
                "EBS volume encryption"
            ],
            "azure": [
                "Storage encryption",
                "Azure Monitor",
                "Security Center",
                "Key Vault usage",
                "Resource locks"
            ],
            "gcp": [
                "Storage encryption",
                "Cloud Logging",
                "Cloud Monitoring",
                "KMS usage",
                "Resource policies"
            ]
        }
        
        audit_results["checks_performed"] = checks.get(platform, [])
        audit_results["recommendation"] = f"Integrate with {platform.upper()} API for live assessment"
        
        return audit_results
    
    def _analyze_iam(self, target: str, platform: str) -> Dict:
        """Analyze IAM configuration"""
        iam_findings = {
            "overly_permissive_policies": [],
            "unused_credentials": [],
            "mfa_status": "unknown",
            "password_policy": {},
            "recommendations": []
        }
        
        # Common IAM security checks
        iam_findings["recommendations"] = [
            "Enable MFA for all users",
            "Remove unused IAM users and roles",
            "Apply least privilege principle",
            "Rotate access keys regularly",
            "Use temporary credentials (STS) where possible"
        ]
        
        return iam_findings
    
    def _check_network_security(self, target: str, platform: str) -> Dict:
        """Check network security configuration"""
        network_findings = {
            "open_ports": [],
            "security_groups": [],
            "vpc_configuration": {},
            "issues": []
        }
        
        # Common network security checks
        common_issues = [
            "Check for 0.0.0.0/0 in security group rules",
            "Verify VPC flow logs enabled",
            "Ensure network segmentation",
            "Check for public access to private resources"
        ]
        
        network_findings["checks_to_perform"] = common_issues
        
        return network_findings
    
    def _check_data_security(self, target: str, platform: str) -> Dict:
        """Check data security measures"""
        data_findings = {
            "encryption_at_rest": "unknown",
            "encryption_in_transit": "unknown",
            "data_classification": [],
            "backup_status": "unknown",
            "recommendations": []
        }
        
        data_findings["recommendations"] = [
            "Enable encryption at rest for all storage",
            "Enforce TLS/SSL for data in transit",
            "Implement data classification",
            "Configure automated backups",
            "Test disaster recovery procedures"
        ]
        
        return data_findings
    
    def _ai_cloud_assessment(self, results: Dict) -> Dict:
        """Use AI to provide cloud security assessment"""
        prompt = f"""
Analyze the following cloud security assessment results:

**Platform**: {results['platform'].upper()}
**Configuration Audit**: {json.dumps(results['configuration_audit'], indent=2)}
**IAM Analysis**: {json.dumps(results['iam_analysis'], indent=2)}
**Network Security**: {json.dumps(results['network_security'], indent=2)}
**Data Security**: {json.dumps(results['data_security'], indent=2)}

Provide a comprehensive cloud security assessment with:

1. **Critical Findings**: Most severe security issues
2. **Compliance Gaps**: Common compliance framework gaps (CIS, NIST, etc.)
3. **Risk Assessment**: Overall security posture and risk level
4. **Prioritized Recommendations**: Step-by-step remediation plan
5. **Best Practices**: What is configured correctly

Focus on {results['platform'].upper()}-specific security best practices.
"""
        
        system_prompt = f"""You are a cloud security expert specializing in {results['platform'].upper()}.

Your expertise includes:
- Cloud security architecture
- Compliance frameworks (CIS Benchmarks, NIST, PCI-DSS)
- IAM and access control
- Network security in cloud environments
- Data protection and encryption
- Incident response in the cloud

Provide specific, actionable recommendations for the platform."""
        
        try:
            response = self.llm.generate(prompt, system_prompt)
            return {"assessment": response}
        except Exception as e:
            return {"error": str(e)}
```

---

### Example 3: API Security Agent

```python
#!/usr/bin/env python3
"""
API Security Agent - Tests REST APIs, GraphQL, and web services for vulnerabilities
"""

import logging
import json
import requests
from typing import Dict, List
from core.llm_manager import LLMManager

logger = logging.getLogger(__name__)


class APISecurityAgent:
    """Specialized agent for API security testing"""
    
    def __init__(self, config: Dict):
        self.config = config
        self.llm = LLMManager(config)
        self.name = "APISecurityAgent"
        logger.info(f"{self.name} initialized")
    
    def execute(self, target: str, context: Dict) -> Dict:
        """Execute API security assessment"""
        logger.info(f"Testing API: {target}")
        
        results = {
            "agent": self.name,
            "target": target,
            "status": "running",
            "endpoints_tested": 0,
            "vulnerabilities": []
        }
        
        try:
            # Phase 1: API discovery
            endpoints = self._discover_endpoints(target, context)
            results["endpoints"] = endpoints
            results["endpoints_tested"] = len(endpoints)
            
            # Phase 2: Authentication testing
            auth_results = self._test_authentication(target, endpoints)
            results["authentication"] = auth_results
            
            # Phase 3: Authorization testing
            authz_results = self._test_authorization(target, endpoints)
            results["authorization"] = authz_results
            
            # Phase 4: Input validation testing
            input_validation = self._test_input_validation(target, endpoints)
            results["input_validation"] = input_validation
            
            # Phase 5: Rate limiting and security headers
            security_controls = self._test_security_controls(target)
            results["security_controls"] = security_controls
            
            # Phase 6: AI-powered analysis
            ai_analysis = self._ai_api_analysis(results)
            results["ai_analysis"] = ai_analysis
            
            results["status"] = "completed"
            
        except Exception as e:
            logger.error(f"Error in {self.name}: {e}")
            results["status"] = "error"
            results["error"] = str(e)
        
        return results
    
    def _discover_endpoints(self, target: str, context: Dict) -> List[Dict]:
        """Discover API endpoints"""
        endpoints = []
        
        # Common API paths to check
        common_paths = [
            '/api/v1/',
            '/api/v2/',
            '/api/',
            '/graphql',
            '/rest/',
            '/v1/',
            '/v2/'
        ]
        
        # Try to discover endpoints
        for path in common_paths:
            url = f"{target.rstrip('/')}{path}"
            try:
                response = requests.get(url, timeout=5, verify=False, allow_redirects=False)
                if response.status_code != 404:
                    endpoints.append({
                        "path": path,
                        "method": "GET",
                        "status": response.status_code,
                        "discovered": True
                    })
            except Exception as e:
                logger.debug(f"Could not reach {url}: {e}")
        
        # Add any user-provided endpoints
        if 'endpoints' in context:
            endpoints.extend(context['endpoints'])
        
        # If no endpoints found, use base URL
        if not endpoints:
            endpoints.append({
                "path": "/",
                "method": "GET",
                "discovered": False
            })
        
        return endpoints
    
    def _test_authentication(self, target: str, endpoints: List[Dict]) -> Dict:
        """Test authentication mechanisms"""
        findings = {
            "auth_type": "unknown",
            "issues": [],
            "recommendations": []
        }
        
        # Test for authentication
        test_endpoint = endpoints[0] if endpoints else {"path": "/"}
        url = f"{target.rstrip('/')}{test_endpoint['path']}"
        
        try:
            # Test without auth
            response = requests.get(url, timeout=5, verify=False)
            
            # Check for authentication headers
            if 'WWW-Authenticate' in response.headers:
                findings["auth_type"] = response.headers['WWW-Authenticate']
            
            # Check if authentication is required
            if response.status_code == 200:
                findings["issues"].append("Endpoint accessible without authentication")
            elif response.status_code == 401:
                findings["status"] = "Authentication required (good)"
            
            # Test common weak credentials
            weak_creds = [
                ('admin', 'admin'),
                ('admin', 'password'),
                ('test', 'test')
            ]
            
            for username, password in weak_creds:
                test_response = requests.get(
                    url, 
                    auth=(username, password),
                    timeout=5,
                    verify=False
                )
                if test_response.status_code == 200:
                    findings["issues"].append(f"Weak credentials accepted: {username}:{password}")
            
        except Exception as e:
            findings["error"] = str(e)
        
        findings["recommendations"] = [
            "Enforce strong authentication on all endpoints",
            "Implement OAuth 2.0 or JWT tokens",
            "Use API keys with proper rotation",
            "Enable MFA for sensitive operations"
        ]
        
        return findings
    
    def _test_authorization(self, target: str, endpoints: List[Dict]) -> Dict:
        """Test authorization and access control"""
        findings = {
            "idor_risk": False,
            "privilege_escalation": False,
            "issues": []
        }
        
        # Test for IDOR (Insecure Direct Object Reference)
        test_ids = ['1', '2', '999', '../', '..%2F']
        
        for endpoint in endpoints[:5]:  # Test first 5 endpoints
            url = f"{target.rstrip('/')}{endpoint['path']}"
            
            for test_id in test_ids:
                test_url = f"{url}/{test_id}"
                try:
                    response = requests.get(test_url, timeout=5, verify=False)
                    if response.status_code == 200:
                        findings["issues"].append(f"Possible IDOR: {test_url}")
                        findings["idor_risk"] = True
                except:
                    pass
        
        findings["recommendations"] = [
            "Implement proper authorization checks",
            "Use UUIDs instead of sequential IDs",
            "Validate user permissions on every request",
            "Implement RBAC (Role-Based Access Control)"
        ]
        
        return findings
    
    def _test_input_validation(self, target: str, endpoints: List[Dict]) -> Dict:
        """Test input validation and injection vulnerabilities"""
        findings = {
            "sql_injection": [],
            "xss": [],
            "command_injection": [],
            "xxe": []
        }
        
        # SQL Injection payloads
        sql_payloads = ["' OR '1'='1", "1' OR '1'='1' --", "admin'--"]
        
        # XSS payloads
        xss_payloads = ["<script>alert(1)</script>", "'><script>alert(1)</script>"]
        
        # Command injection payloads
        cmd_payloads = ["; ls", "| whoami", "`whoami`"]
        
        for endpoint in endpoints[:3]:  # Test first 3 endpoints
            url = f"{target.rstrip('/')}{endpoint['path']}"
            
            # Test SQL injection
            for payload in sql_payloads:
                test_url = f"{url}?id={payload}"
                try:
                    response = requests.get(test_url, timeout=5, verify=False)
                    if any(indicator in response.text.lower() for indicator in ['sql', 'mysql', 'syntax error']):
                        findings["sql_injection"].append({
                            "url": test_url,
                            "payload": payload,
                            "response_snippet": response.text[:200]
                        })
                except:
                    pass
        
        findings["recommendations"] = [
            "Use parameterized queries to prevent SQL injection",
            "Implement input validation and sanitization",
            "Use Content Security Policy headers",
            "Encode output to prevent XSS"
        ]
        
        return findings
    
    def _test_security_controls(self, target: str) -> Dict:
        """Test rate limiting and security headers"""
        findings = {
            "rate_limiting": "not tested",
            "security_headers": {},
            "issues": []
        }
        
        try:
            response = requests.get(target, timeout=5, verify=False)
            
            # Check security headers
            security_headers = [
                'X-Frame-Options',
                'X-Content-Type-Options',
                'Strict-Transport-Security',
                'Content-Security-Policy',
                'X-XSS-Protection'
            ]
            
            for header in security_headers:
                if header in response.headers:
                    findings["security_headers"][header] = response.headers[header]
                else:
                    findings["issues"].append(f"Missing security header: {header}")
            
            # Test rate limiting (simple test)
            rate_limit_responses = []
            for i in range(10):
                r = requests.get(target, timeout=2, verify=False)
                rate_limit_responses.append(r.status_code)
            
            if 429 in rate_limit_responses:
                findings["rate_limiting"] = "enabled"
            else:
                findings["rate_limiting"] = "not detected"
                findings["issues"].append("Rate limiting not detected")
        
        except Exception as e:
            findings["error"] = str(e)
        
        findings["recommendations"] = [
            "Implement rate limiting on all endpoints",
            "Add all recommended security headers",
            "Use HTTPS/TLS for all communications",
            "Implement API versioning"
        ]
        
        return findings
    
    def _ai_api_analysis(self, results: Dict) -> Dict:
        """Use AI to analyze API security findings"""
        prompt = f"""
Analyze the following API security assessment results:

**API Target**: {results['target']}
**Endpoints Tested**: {results['endpoints_tested']}
**Authentication Findings**: {json.dumps(results.get('authentication', {}), indent=2)}
**Authorization Findings**: {json.dumps(results.get('authorization', {}), indent=2)}
**Input Validation**: {json.dumps(results.get('input_validation', {}), indent=2)}
**Security Controls**: {json.dumps(results.get('security_controls', {}), indent=2)}

Provide a comprehensive API security assessment with:

1. **Critical Vulnerabilities**: Most severe issues requiring immediate attention
2. **OWASP API Security Top 10 Analysis**: Map findings to OWASP API Security categories
3. **Risk Assessment**: Overall API security posture and risk level
4. **Exploitation Scenarios**: How attackers could exploit identified issues
5. **Remediation Plan**: Prioritized, step-by-step fixes with code examples
6. **Security Best Practices**: Recommendations for secure API development

Format as a professional API security assessment report.
"""
        
        system_prompt = """You are an API security expert with deep knowledge of:
- OWASP API Security Top 10
- REST API security
- GraphQL security
- OAuth 2.0 and authentication mechanisms
- API gateway security
- Microservices security

Provide specific, actionable recommendations with examples."""
        
        try:
            response = self.llm.generate(prompt, system_prompt)
            return {"analysis": response}
        except Exception as e:
            return {"error": str(e)}
```

---

## 🎓 Best Practices

### 1. **Agent Design Principles**
- **Single Responsibility**: Each agent should focus on one specific security domain
- **Modularity**: Break complex tasks into smaller, reusable methods
- **Error Handling**: Always implement comprehensive error handling
- **Logging**: Use logging extensively for debugging and audit trails

### 2. **AI Integration**
- **Grounding**: Always provide actual tool output to the AI
- **Structured Prompts**: Use clear, structured prompts with specific instructions
- **Validation**: Validate AI-generated responses for hallucinations
- **Context**: Provide sufficient context for accurate AI analysis

### 3. **Tool Integration**
- **Safe Execution**: Use `subprocess` with proper input validation
- **Timeouts**: Always set timeouts on external tool calls
- **Error Recovery**: Handle tool failures gracefully
- **Output Parsing**: Parse tool output systematically

### 4. **Security Considerations**
- **Input Validation**: Validate all inputs before processing
- **Least Privilege**: Request only necessary permissions
- **Safe Defaults**: Use secure defaults for all configurations
- **Audit Logging**: Log all security-relevant actions

---

## 📊 Testing Your Agent

### Manual Testing
```bash
# Interactive mode
python neurosploit.py -i
> run_agent your_agent_name "test.example.com"

# Command line
python neurosploit.py \
  --agent-role your_agent_name \
  --input "target information"

# With specific LLM profile
python neurosploit.py \
  --agent-role your_agent_name \
  --llm-profile claude_opus_default \
  --input "target information"
```

### Automated Testing
Create test scripts:

```python
#!/usr/bin/env python3
"""Test script for your custom agent"""

from custom_agents.your_agent import YourCustomAgent

def test_agent():
    config = {
        "llm": {"default_profile": "ollama_llama3_default"},
        # ... other config
    }
    
    agent = YourCustomAgent(config)
    results = agent.execute("test-target.com", {})
    
    assert results["status"] == "completed"
    assert len(results["findings"]) > 0
    print("✓ Agent test passed")

if __name__ == "__main__":
    test_agent()
```

---

## 🔗 Integration with NeuroSploit

### Adding Tools
If your agent needs custom tools:

```python
# In your agent
def _use_custom_tool(self, target: str) -> Dict:
    """Use a custom security tool"""
    try:
        # Execute tool
        result = subprocess.run(
            ['custom-tool', target],
            capture_output=True,
            text=True,
            timeout=60
        )
        return {"output": result.stdout}
    except Exception as e:
        logger.error(f"Tool error: {e}")
        return {"error": str(e)}
```

### Chain with Other Agents
```python
# In neurosploit.py or a meta-agent
def multi_agent_workflow(target):
    # Step 1: OSINT
    osint_results = run_agent("bug_bounty_hunter", target)
    
    # Step 2: Custom Analysis
    custom_results = run_agent("your_custom_agent", target, osint_results)
    
    # Step 3: Exploitation
    exploit_results = run_agent("exploit_expert", target, custom_results)
    
    return {
        "osint": osint_results,
        "custom": custom_results,
        "exploitation": exploit_results
    }
```

---

## 📚 Additional Resources

### NeuroSploit Documentation
- `README.md` - Framework overview and features
- `QUICKSTART.md` - Getting started guide
- `config/config.json` - Configuration examples

### Example Agents
- `custom_agents/example_agent.py` - Basic template
- `agents/web_pentest_agent.py` - Web security agent
- `agents/network_recon_agent.py` - Network reconnaissance

### Prompt Examples
- `prompts/md_library/` - All agent prompts
- Study existing prompts to understand patterns

---

## 🤝 Contributing Your Agent

If you create a useful agent, consider contributing it back:

1. **Test thoroughly** - Ensure it works across different scenarios
2. **Document well** - Add comments and docstrings
3. **Follow conventions** - Match existing code style
4. **Add examples** - Include usage examples
5. **Submit PR** - Share with the community!

---

## 💡 Agent Ideas for Inspiration

Here are more ideas for agents you could create:

- **Blockchain Security Agent** - Smart contract auditing
- **Email Security Agent** - Email header analysis, phishing detection
- **OSINT Aggregator Agent** - Advanced intelligence gathering
- **Supply Chain Security Agent** - Dependency and build pipeline analysis
- **Gaming Security Agent** - Game client/server security testing
- **Password Policy Agent** - Password policy auditing
- **SSL/TLS Security Agent** - Certificate and configuration testing
- **Database Security Agent** - Database security assessment
- **DevOps Security Agent** - CI/CD pipeline security
- **Privacy Compliance Agent** - GDPR/CCPA compliance checking

---

## 🎯 Next Steps

1. **Choose your domain** - Pick a security area you're passionate about
2. **Study examples** - Review the example agents in this guide
3. **Start simple** - Begin with basic reconnaissance and analysis
4. **Iterate** - Add complexity and AI features gradually
5. **Test thoroughly** - Ensure reliability and accuracy
6. **Share** - Contribute back to the community!

---

**Happy Agent Building! 🚀**

For questions or support, refer to the main README or open an issue on GitHub.
