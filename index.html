from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer
import urllib.request
import urllib.error

API_HOST = "https://www.thecardapi.com"

class ProxyHandler(SimpleHTTPRequestHandler):
    def do_GET(self):
        if self.path.startswith("/api/"):
            target_url = API_HOST + self.path
            req = urllib.request.Request(target_url)
            for header in ("Authorization", "X-API-Key"):
                if header in self.headers:
                    req.add_header(header, self.headers[header])
            try:
                with urllib.request.urlopen(req) as resp:
                    body = resp.read()
                    self.send_response(resp.status)
                    self.send_header("Content-Type", resp.headers.get("Content-Type", "application/json"))
                    self.end_headers()
                    self.wfile.write(body)
            except urllib.error.HTTPError as e:
                body = e.read()
                self.send_response(e.code)
                self.send_header("Content-Type", "application/json")
                self.end_headers()
                self.wfile.write(body)
        else:
            super().do_GET()

print("Open http://localhost:8000 in your browser")
ThreadingHTTPServer(("127.0.0.1", 8000), ProxyHandler).serve_forever()
