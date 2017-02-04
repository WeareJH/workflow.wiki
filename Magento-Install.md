Runs the magento install script


```
Aliases:
    - mi

Usage:
    workflow magento-install
```

Under the hood this will run the following command

```
docker exec -u www-data container-name magento-install
```
