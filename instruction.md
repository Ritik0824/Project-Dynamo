Analyze the Apache-style access log at `/app/access.log` and write a traffic summary to `/app/report.json`.

Success criteria:

1. `/app/report.json` is a valid JSON object containing exactly `total_requests`, `unique_ips`, and `top_path`; the first two values are integers and `top_path` is a string.
2. `total_requests` is the number of non-empty request records in the access log.
3. `unique_ips` is the number of distinct client IP addresses in the first field of the request records.
4. `top_path` is the request path that occurs most frequently in the quoted HTTP request lines.
