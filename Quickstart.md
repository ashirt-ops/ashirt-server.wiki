## Quickstart

The recommended way to try out ashirt-server is with the provided docker-compose.yml files. 

Clone the repository  
```
git clone https://github.com/theparanoids/ashirt-server.git
cd ashirt-server
```

Run development environment
```
docker-compose up -d
```

To tail logs
```
docker-compose logs -f
```

The development environment includes seed data to demonstrate application features.

Navigate to [http://localhost:8080](http://localhost:8080) and login with email `albus` password `albus`