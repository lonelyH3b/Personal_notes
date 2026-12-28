
# Docker fundamentals: Dockerfile, Image & Container

### 1. Dockerfile — The Blueprint
A text file containing instructions for building a Docker image.

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

### 2. Docker Image — The Package
A read-only template built from a Dockerfile. It contains the application code, dependencies, runtime and configuration needed to create containers.

Build an image:

```bash
docker build -t django-diy-blog .
```

### 3. Docker Container — The Instance
A container is an isolated, runnable instance created from a Docker image.

Run a container:

```bash
docker run -p 8000:8000 django-diy-blog
```

### 4. Image–Container Relationship

- One image can create multiple containers.
- Each container is an independent instance based on the same image.
- Containers share the image's underlying read-only layers.
- Each container has its own writable layer for changes made while it runs.
- Changes made inside one container do not automatically modify the original image or other containers.
- Removing a container does not remove its image.

**Example:**

```bash
docker run -d --name django-web-1 django-diy-blog
docker run -d --name django-web-2 django-diy-blog
```

Both containers use the same `django-diy-blog` image but have separate container instances and writable layers.

<text color="secondary" size="xs">Conceptual relationship</text>

```text
          Docker Image
         django-diy-blog
                |
        +-------+-------+
        |               |
        v               v
   Container 1     Container 2
   django-web-1    django-web-2
   Writable layer  Writable layer
```

### 5. Docker Compose — The Orchestrator
A tool for defining and running multiple interconnected services using a YAML configuration file.

```yaml
services:
  web:
    build: .
  db:
    image: postgres:18
```

Here:
- `web` and `db` are service names.
- `build: .` builds an image using the Dockerfile in the current directory.
- `image: postgres:18` specifies an existing PostgreSQL image.

### 6. Interactive Terminal

```bash
docker compose exec -it web bash
```

| Component | Meaning |
|---|---|
| `exec` | Execute a command in an existing container |
| `-i` | Keep standard input open |
| `-t` | Allocate a pseudo-terminal |
| `web` | Target the Compose service |
| `bash` | Open a Bash shell |

### Remember

**Dockerfile → Image → Container**

- Dockerfile: Instructions
- Image: Packaged template
- Container: Instance of an image
- Compose: Defines and manages multiple services and their containers
