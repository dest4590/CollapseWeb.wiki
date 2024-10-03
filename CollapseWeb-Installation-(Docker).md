1. Clone the CollapseWeb repository: 
```
git clone https://github.com/dest4590/CollapseWeb
```
2. Generate a secret key:
```
./create_secretkey.sh
```

3. Edit `docker-compose.yml` with your preferred editor:
 
  - Change the ADMIN_USERNAME, ADMIN_PASSWORD, and ADMIN_EMAIL with your credentials.
 
  - Edit the port by changing the first value in the file (optional):
```yaml
    ports:
      - 8001:8000
```

4. Build the container image with: 
```
docker compose build
```

5. Run the container with:
```
docker compose up -d
```