# docker-network-project
Docker Networking (Custom Network) Project

# Docker Networking Project (Custom Network)

## Description
This project demonstrates how to create a custom Docker network and enable communication between containers.

---

## Goal
- Create custom network
- Connect containers
- Test communication

---

## Key Concept
Containers in a custom network can communicate using container names (DNS-based communication).

---

## Steps Performed

### 1 Create Project
```bash
mkdir docker-network-project
cd docker-network-project
```

### 2 Create Custom Network
```bash
docker network create my-network
docker network ls
```

### 3 Run Containers
```bash
docker run -dit --name container1 --network my-network ubuntu
docker run -dit --name container2 --network my-network ubuntu
```

### 4 Test Communication
```bash
docker exec -it container2 bash
apt update
apt install iputils-ping -y
ping container1
```

### 5 Inspect Network
```bash
docker network inspect my-network
```

### 6 Test Without Network
```bash
docker run -dit --name container3 ubuntu
```
- Ping will fail

# Screenshots

<img width="1439" height="800" alt="Screenshot 2026-04-02 154300" src="https://github.com/user-attachments/assets/73704c35-34df-400d-9429-ac27bb54a165" />

<img width="1421" height="358" alt="Screenshot 2026-04-02 154315" src="https://github.com/user-attachments/assets/960c27c7-e4c4-46d0-b74f-ca38f006da52" />

<img width="1141" height="261" alt="Screenshot 2026-04-02 154334" src="https://github.com/user-attachments/assets/2593501e-467c-4278-b8f2-08270e9e5fa1" />

<img width="1174" height="398" alt="Screenshot 2026-04-02 154418" src="https://github.com/user-attachments/assets/460033c7-2cc6-4205-8468-c3a679d18e6a" />

#Author
Dhinakar M
