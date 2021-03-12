## Quickstart

The recommended way to try out ashirt-server is with the provided docker-compose.yml files. This development environment includes seed data to demonstrate application features.

Clone the repository  
```
git clone https://github.com/theparanoids/ashirt-server.git
cd ashirt-server
```

Run development environment
```
docker-compose up -d
```

Tail logs (optional)
```
docker-compose logs -f
```

Navigate to [http://localhost:8080](http://localhost:8080) and login with email `albus` password `albus`

[[https://github.com/theparanoids/ashirt-server/blob/main/imgage/operation.png|alt=operation_view]]

See [Usage](usage) to explore ashirt-server, or take a look at [ashirt](https://github.com/theparanoids/ashirt/wiki/Quickstart), the client application.