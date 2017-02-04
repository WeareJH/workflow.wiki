Stops the containers running


```
Usage:
    workflow start [-p]

Options:
    -p      Production mode
```

Under the hood this will run the following command

```
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```
