# Override GO_IMAGE for local builds without a dhi.io login (see .env.example).

# Define a build-time variable for the base Go image. 
# Defaults to Docker Hardened Images (dhi.io), but can be overridden locally via --build-arg.
ARG GO_IMAGE=dhi.io/golang:1-alpine

# --- STAGE 1: BUILDER ---
# Start the first stage using the specified Go image to compile the application.
FROM ${GO_IMAGE} AS builder

# Set the working directory inside the builder container to /app.
WORKDIR /app

# Copy only the dependency manifest files first. 
# This allows Docker to cache the downloaded dependencies unless go.mod or go.sum changes.
COPY go.mod go.sum ./

# Download all required Go modules into the container's cache.
RUN go mod download

# Copy the rest of your backend source code into the /app directory.
COPY . .

# Compile the Go code into a single, standalone binary named 'devboard-backend'.
# CGO_ENABLED=0 disables C bindings so the binary is statically linked and runs cleanly on minimal Alpine/hardened images.
RUN CGO_ENABLED=0 go build -o devboard-backend .


# --- STAGE 2: RUNTIME ---
# Start a fresh, clean stage using the same base image to discard source code and build caches.
FROM ${GO_IMAGE}

# Set the working directory in the final runtime container.
WORKDIR /app

# Copy only the compiled binary from the 'builder' stage into this clean stage.
COPY --from=builder /app/devboard-backend ./devboard-backend

# Ensure the compiled binary has execute permissions.
RUN chmod +x ./devboard-backend

# Switch from root to a standard non-root user (UID/GID 65532) for container security.
USER 65532:65532

# Document that the containerized application listens on port 8080 at runtime.
EXPOSE 8080

# Set the compiled binary as the main executable that runs when the container starts.
ENTRYPOINT ["./devboard-backend"]
