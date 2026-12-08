# URL Shortener – DevOps Final

## Project Description

This project deploys a Node.js URL Shortener application using Docker and Ansible. The application allows users to submit URLs and receive shortened links that redirect to the original URLs.

## Application Information

- **Runtime:** Node.js 22
- **Framework:** Express.js
- **Main file:** `server.js`
- **Start command:** `npm start`
- **Application port:** 3000
- **Environment variable:** `BASE_URL`

## Docker Setup

Build the Docker image from the project directory:

```bash
docker build -t url-shortener .
```

Run the container:

```bash
docker run -d --name url-shortener -p 3000:3000 -e BASE_URL=http://YOUR_VM_EXTERNAL_IP:3000 url-shortener
```

Replace `YOUR_VM_EXTERNAL_IP` with the external IP address of your Google Cloud VM.

The application will be accessible at:

```text
http://YOUR_VM_EXTERNAL_IP:3000
```

## Ansible Deployment

The Ansible playbook automates deployment on the target VM. It:

1. Updates the package cache.
2. Installs Docker and Git.
3. Starts and enables the Docker service.
4. Clones or updates the application repository.
5. Builds the Docker image.
6. Removes any existing application container.
7. Starts the application container with port 3000 exposed and the `BASE_URL` environment variable configured.

### Inventory Configuration

Create an `inventory.ini` file with the target VM information:

```ini
[web]
TARGET_EXTERNAL_IP ansible_user=YOUR_USERNAME ansible_ssh_private_key_file=~/.ssh/gcp_devops
```

Replace the placeholders with your VM's actual information. Do not commit private SSH keys or other credentials to GitHub.

### Running the Playbook

From the directory containing `deploy.yml` and `inventory.ini`, run:

```bash
ansible-playbook -i inventory.ini deploy.yml
```

The playbook uses Ansible built-in modules. No additional Ansible collections are required.

## Application Testing

Run these commands from inside the target VM.

### 1. Test the homepage

```bash
curl -i http://localhost:3000/
```

Expected result: HTTP 200 OK and the application HTML.

### 2. Create a shortened URL

```bash
curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'
```

Expected result: HTTP 201 Created and a shortened URL.

### 3. Submit the same URL again

Run the same POST request again.

Expected result: HTTP 200 OK, returning the existing shortened URL.

### 4. Test the redirect

Replace `SHORT_ID` with the ID returned when creating the shortened URL:

```bash
curl -i http://localhost:3000/SHORT_ID
```

Expected result: HTTP 302 Found with a redirect to `https://example.com/`.

### 5. Test invalid URL handling

```bash
curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"not-a-url"}'
```

Expected result: HTTP 400 Bad Request with a JSON error message.

## Notes

The application stores shortened URLs in memory. Restarting or recreating the container may erase previously created shortened URLs.

## AI Usage Disclosure

ChatGPT was used to help understand and troubleshoot the Dockerfile, Ansible playbook, deployment configuration, and documentation. The deployment was verified by running the Ansible playbook and testing the application's HTTP endpoints with the required curl commands.
