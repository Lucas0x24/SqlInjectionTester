# SqlInjectionTester

This tool automates basic SQL injection tests by sending a set of common payloads to a URL parameter and comparing the response length with a baseline. It demonstrates how to audit applications for one of the most common classes of web vulnerabilities.

## Installation

```
git clone https://github.com/YOUR-USERNAME/SqlInjectionTester.git
cd SqlInjectionTester
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

Run the tool against a target URL that contains a query parameter. The URL should point to a page you own or have permission to test:

```
python sql_injection_tester.py --url "https://example.com/search.php?q="
```

The script sends a series of SQL injection payloads appended to the base URL and prints whether the response length differs from the baseline. A change in response length may indicate a potential vulnerability.

## Disclaimer

Use this tool only on systems you own or have explicit permission to test. Unauthorized testing of systems without consent is illegal and unethical.
