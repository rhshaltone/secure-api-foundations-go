# Secure API Foundations with Go 🚀

## Overview
This project is a beginner-friendly toolkit for setting up a simple secure HTTP API using Go (Golang) on Ubuntu.

It demonstrates:
- Creating an HTTP server with security headers
- Returning JSON responses with proper error handling
- Structuring endpoints with middleware
- Request logging and graceful shutdown
- Environment-based configuration
- Secure coding practices

This project was built using AI-assisted learning as part of the Moringa AI Capstone.

---

## System Requirements

- Ubuntu (or Linux)
- Go installed (1.20+ recommended)
- Terminal access

---

## Installation

1. Install Go:

```bash
sudo apt update
sudo apt install golang-go
```

2. Verify installation:

```bash
go version
```

3. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/secure-api-foundations-go.git
cd secure-api-foundations-go
```

---

## Running the Project

Run the server:

```bash
go run main.go
```

**Optional:** Set custom port:

```bash
PORT=9000 go run main.go
```

Server will start at:

http://localhost:8080 (default) or http://localhost:YOUR_PORT

---

## Available Endpoints

### Home
**GET** `/`  
Returns welcome message and timestamp.

**Example:**
```bash
curl http://localhost:8080/
```

### Health Check
**GET** `/health`  
Returns API health status.

**Example:**
```bash
curl http://localhost:8080/health
```

### Info
**GET** `/info`  
Returns hostname and timestamp.

**Example:**
```bash
curl http://localhost:8080/info
```

---

## Security Features

This API includes built-in security headers and protections:

- **X-Content-Type-Options**: Prevents MIME type sniffing
- **X-Frame-Options**: Protects against clickjacking attacks
- **X-XSS-Protection**: Enables browser XSS filtering
- **Strict-Transport-Security**: Enforces HTTPS (when deployed)
- **Cache-Control**: Prevents sensitive data caching
- **Request Logging**: Logs all incoming requests for auditing
- **Graceful Shutdown**: Properly closes connections on termination
- **Error Handling**: Proper HTTP status codes and error messages
- **Method Validation**: Only allows GET requests on endpoints

---

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `8080` | Server port |

**Example:**
```bash
PORT=3000 go run main.go
```

---

## Testing

Test all endpoints:

```bash
# Home endpoint
curl -v http://localhost:8080/

# Health check
curl -v http://localhost:8080/health

# Server info
curl -v http://localhost:8080/info
```

Test invalid requests:

```bash
# Test POST method (should fail)
curl -X POST http://localhost:8080/
```

View request logs in the terminal where server is running.

---

## Deployment

### Building for Production

```bash
go build -o api
./api
```

### Docker Deployment

```dockerfile
FROM golang:1.22-alpine
WORKDIR /app
COPY . .
RUN go build -o api
EXPOSE 8080
CMD ["./api"]
```

### Common Ports
- Development: `:8080`
- Production: `:443` (with HTTPS) or `:80` with reverse proxy

---

## Troubleshooting

**Port already in use:**
```bash
sudo lsof -i :8080
kill -9 PID
```

**Go command not found:**
Reinstall Go and verify PATH is set correctly.

**Connection refused:**
Ensure server is running with `go run main.go`

---

## Author
Shaltone Rhimba

---

## License
MIT