# Burp Suite – Web Application Security Testing

## Objective
To understand HTTP requests and responses and practise basic web application security testing.

## Introduction
Burp Suite is a web application security testing platform. It acts as an intercepting proxy between a browser and a web server, allowing requests and responses to be inspected.

## Main Features

| Feature | Purpose |
|---|---|
| Proxy | Intercept and inspect HTTP/HTTPS traffic |
| Repeater | Manually modify and resend requests |
| Intruder | Automate customised request testing |
| Decoder | Encode and decode data |
| HTTP History | Review captured requests and responses |

## Practical Steps
1. Open Burp Suite.
2. Start a temporary project.
3. Open the Proxy tab.
4. Configure a browser to use Burp's proxy listener.
5. Visit the authorised lab web application.
6. Enable interception and inspect the HTTP request.
7. Forward the request and observe the response.
8. Send a request to Repeater to practise modifying and resending it.

## Observations
Record:
- Request method (GET/POST)
- Request URL
- HTTP status code
- Request headers
- Response headers
- Parameters and response content

## Security Note
Use Burp Suite only against your own lab applications or systems for which you have permission to test. Do not test public websites without authorisation.

## Conclusion
Burp Suite provides practical exposure to HTTP traffic inspection and web application security testing.