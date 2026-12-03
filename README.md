# FUTURE_CS_02: Phishing Email Detection & Awareness Report

Task 2 of the Future Interns Cyber Security internship.

## What this project is
I analysed seven emails (six real phishing-related samples and one genuine email) and classified each as **Safe**, **Suspicious** or **Phishing**. I explain the tricks used in plain business language and give prevention guidelines for staff and IT teams.

## Full report
[Read the full report (PDF)](Phishing%20Email%20Detection%20%26%20Awareness%20Report.pdf)

## Results at a glance

| Sample | Claims to be | Verdict |
|---|---|---|
| sample-10 | OKX (crypto exchange) | Phishing |
| sample-10003 | Ledger (crypto wallet maker) | Phishing |
| sample-10004 | Unnamed cloud storage provider | Phishing |
| sample-10006 | Facebook | Phishing |
| sample-1000 | Brazilian DETRAN (traffic department) | Phishing |
| sample-10011 | Bitcoin Knots | Suspicious |
| University ICT notice | University of Limpopo ICT | Safe |

## Key findings
1. A "pass" in email authentication (SPF, DKIM, DMARC) does not mean an email is safe.
2. Attackers copy trusted names and use look-alike characters and misleading links.
3. The danger is usually in the click or the reply.

## What the report covers
- Method and scoring rubric
- Detailed findings for each email
- Common phishing techniques explained
- Why it matters for a business
- Prevention and awareness guidelines
- A one-page "How to spot a phish" guide

## How I handled the samples
I viewed the phishing samples as plain text only and did not click any link or open any attachment. All web addresses are defanged. The email files are not included in this repository, to keep it safe and to protect personal details.

## Sources and tools
- Phishing samples: the public phishing_pot collection on GitHub
- Viewing: Visual Studio Code (plain text)
- Report: written and exported as PDF
