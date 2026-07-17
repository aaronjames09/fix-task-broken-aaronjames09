There's an Apache-style access log at /app/access.log. Parse it and write a JSON
summary report to /app/report.json.

The report must be a single JSON object with exactly these keys:
- total_requests: the total number of requests (log lines) in the file
- unique_ips: the number of distinct client IP addresses that made requests
- top_path: the request path (e.g. /index.html) that was requested most often

Success criteria:
1. /app/report.json exists.
2. /app/report.json is valid JSON containing the keys total_requests, unique_ips,
   and top_path.
3. total_requests equals the number of requests in the log.
4. unique_ips equals the number of distinct client IP addresses in the log.
5. top_path equals the most frequently requested path in the log.
