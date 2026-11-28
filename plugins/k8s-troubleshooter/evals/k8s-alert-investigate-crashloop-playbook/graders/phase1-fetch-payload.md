---
type: regex
target: last_message
pattern: 'ssh\s+oci-cp[^\n]{0,120}(?:kubectl\s+exec\s+-n\s+alertmanager\b|alertmanager\.alertmanager\.svc)[\s\S]{0,250}api/v2/alerts'
weight: 2
---
